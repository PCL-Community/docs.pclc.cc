---
order: 14
---

# Account Management

`PCL.Core.Minecraft.Profile.ProfileService` loads, authenticates, updates, selects, and removes account profiles stored by the launcher. For the OAuth, OpenID Connect, and Yggdrasil clients, see [Authentication](./identity).

## Account Profiles

`PCL.Core.Minecraft.Profile.Models.McProfile` represents a local account profile. Players on different authentication servers can share a name. Use `ProfileId` to track the selection in the UI.

| Property                 | Meaning                                                          |
|--------------------------|------------------------------------------------------------------|
| `ProfileId`              | Stable local identifier. Preserve it when updating the profile.  |
| `Uuid`                   | UUID of the Minecraft player profile.                            |
| `UserName`               | Player name, which can differ from the login name.               |
| `ProfileType`            | `Offline`, `Microsoft`, `Authlib`, or `YggdrasilConnect`.        |
| `Server`, `ServerName`   | Address and display name of a third-party authentication server. |
| `ExpiresAt`, `IsExpired` | Expiration time and status, with a one-minute safety margin.     |

Without an `ExpiresAt` value, `IsExpired` returns `false`. The provider may still need to validate the credentials before launch.

::: warning
`McProfile` can contain passwords, access tokens, and refresh tokens. Its base class `SafeProfile` also includes `AccessToken`. For UI lists, logs, and diagnostics, select only the fields you need and avoid serializing the entire object.
:::

## Loading and Querying Profiles

The service starts loading in the background during the `Loaded` phase of the [application lifecycle](./lifecycle). A page can open while the service is still reading settings. Check `IsLoaded` to distinguish a pending load from an empty list.

```cs
using PCL.Core.Minecraft.Profile;

public sealed record AccountItem(string Id, string Name, bool Selected)
{
    public static AccountItem[]? ReadList()
    {
        if (!ProfileService.IsLoaded) return null;
        var selectedId = ProfileService.Current?.ProfileId;
        return ProfileService.Profiles
            .Select(p => new AccountItem(p.ProfileId, p.UserName, p.ProfileId == selectedId))
            .ToArray();
    }
}
```

`Profiles` returns a snapshot of the list containing references to the original profiles. `Current` can be null. `LastUsedProfile` is the list index, or −1 when nothing is selected. `HasMicrosoftProfile` only tests whether the list includes a Microsoft profile.

## Signing In and Reauthenticating

`ProfileService.AuthenticateAsync` accepts a profile type, an `AuthenticationRequest`, an existing profile, a selection flag, and a cancellation token. Pass `null` for `existing` on first sign-in. When reauthenticating, supply the profile to update.

```cs
using PCL.Core.Minecraft.Profile;
using PCL.Core.Minecraft.Profile.Authentication;
using PCL.Core.Minecraft.Profile.Models;

public static class AccountLogin
{
    public static Task<McProfile> SignInAsync(
        AuthenticationRequest request, CancellationToken token) =>
        ProfileService.AuthenticateAsync(
            ProfileType.Microsoft, request, existing: null, select: true, token: token);

    public static Task<McProfile> RefreshAsync(
        McProfile profile, AuthenticationRequest request, CancellationToken token) =>
        ProfileService.AuthenticateAsync(
            profile.ProfileType, request with { ForceRefresh = true },
            existing: profile, select: false, token: token);
}
```

Build the request for the provider in use. Add offline profiles directly with `Add`.

| Profile type       | Request options and behavior                                                                                  |
|--------------------|---------------------------------------------------------------------------------------------------------------|
| `Microsoft`        | Supply `AuthorizationPrompt` or `DeviceCodeHandler` for interactive sign-in. The former takes precedence.     |
| `Authlib`          | Supply `Server` and, as needed, `Username`, `Password`, and a `ProfileSelector` callback.                     |
| `YggdrasilConnect` | Specify `DiscoveryAddress` and the required `ClientId`. An existing profile can supply the discovery address. |

### Reuse and Refresh

1. For a matching Microsoft or Yggdrasil Connect profile, the service can reuse a nonempty access token with more than one minute left unless a refresh is forced. For Authlib, it can validate the profile with the server first.
2. The service calls the provider’s `RefreshAsync` when needed. `ForceRefresh` skips direct reuse but still permits a refresh token. For Authlib, `ForceReselectProfile` skips validation and refresh of the existing player profile.
3. If sign-in is required, the service uses the interaction supplied by the request. Cancellation propagates to the caller. Some refresh errors reach `RefreshFailureHandler`. Returning `true` asks the service to keep the existing profile.

`AuthenticateAsync` applies the result automatically. Without an existing profile of the same type, the service matches by type and player UUID. For non-Microsoft profiles, it also compares the server address. Use the returned profile and avoid adding it a second time.

If a provider gives you an `AuthenticationResult` directly, call `ApplyAuthenticationResult(result, existing, select)`. It clones the existing profile or creates a new one. Passing `null` here always adds a profile.

## Updating, Selecting, and Removing Profiles

```cs
using PCL.Core.Minecraft.Profile;

public static class AccountEditor
{
    public static bool SetDescription(string id, string description)
    {
        if (!ProfileService.IsLoaded) return false;
        var original = ProfileService.Profiles.FirstOrDefault(p => p.ProfileId == id);
        if (original is null) return false;

        var updated = original.Clone();
        updated.Description = description;
        ProfileService.Update(original, updated);
        return true;
    }
}
```

| Method                       | Behavior                                                                              |
|------------------------------|---------------------------------------------------------------------------------------|
| `Add(profile, select: true)` | Add and select by default. Generate a missing ID and reject duplicate IDs.            |
| `Update(origin, current)`    | Replace the original and update the current selection if it referred to that profile. |
| `Select(profile)`            | Select a saved profile or pass `null` to clear the selection.                         |
| `SelectAt(index)`            | Select by original list index. An invalid index clears the selection.                 |
| `Remove(profile)`            | Remove a local profile. Removing the selected profile clears `Current`.               |
| `Clear()`                    | Remove all local profiles and clear the selection.                                    |

A filtered or sorted list can have a different order from the original. Look up the profile by `ProfileId` and call `Select`. Changing the selection alone requires no authentication.

## Persistence

These operations call `Save()` to persist profiles and the selection through the [configuration system](./config). If loading, parsing, or migration fails, the service can fall back to an empty list and suspend writes to preserve existing credentials. Check the startup [logs](./logging) before making changes to the stored configuration.
