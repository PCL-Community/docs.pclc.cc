---
order: 14
---

# 账户管理

`PCL.Core.Minecraft.Profile.ProfileService` 管理启动器保存的账户档案，包括加载、认证、更新、选择和删除。有关 OAuth、OpenID Connect 和 Yggdrasil 客户端的用法，参见[身份认证](./identity)。

## 账户档案

`PCL.Core.Minecraft.Profile.Models.McProfile` 表示一份本地账户档案。一个玩家在不同认证服务器上可能拥有同名角色，界面保存选择时应使用 `ProfileId`。

| 属性                     | 含义                                                    |
|--------------------------|---------------------------------------------------------|
| `ProfileId`              | 启动器内的稳定标识，更新档案时应保留                    |
| `Uuid`                   | Minecraft 角色的 UUID                                   |
| `UserName`               | 游戏内的角色名，可能与登录名不同                        |
| `ProfileType`            | `Offline`、`Microsoft`、`Authlib` 或 `YggdrasilConnect` |
| `Server`、`ServerName`   | 第三方认证服务器的地址和显示名称                        |
| `ExpiresAt`、`IsExpired` | 过期时间及判断结果，提前一分钟视为过期                  |

未提供 `ExpiresAt` 时，`IsExpired` 返回 `false`。此时仍可能需要在启动游戏前验证凭据。

::: warning
`McProfile` 可能包含密码、访问令牌和刷新令牌。其基类 `SafeProfile` 也包含 `AccessToken`。显示账户列表、记录日志或生成诊断信息时，只提取实际需要的字段，避免序列化整个对象。
:::

## 加载与查询

服务在[生命周期](./lifecycle)的 `Loaded` 阶段启动后台加载。页面首次打开时可能仍在读取配置。通过 `IsLoaded` 区分“尚未加载”和“没有已保存的账户”。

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

`Profiles` 返回当前列表的快照，列表中的对象仍是原有档案。`Current` 可为空，`LastUsedProfile` 是列表索引，未选择时为 -1。`HasMicrosoftProfile` 只检查列表中是否有 Microsoft 档案。

## 登录与重新认证

`ProfileService.AuthenticateAsync` 接受账户类型、`AuthenticationRequest`、已有档案、是否选中结果及取消令牌。首次登录时将 `existing` 设为 `null`。重新认证时应传入要更新的档案。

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

调用方根据账户类型构造请求。离线档案直接使用 `Add`，无需调用远程认证接口。

| 账户类型           | 请求参数与处理方式                                                            |
|--------------------|-------------------------------------------------------------------------------|
| `Microsoft`        | 提供 `AuthorizationPrompt` 或 `DeviceCodeHandler` 处理交互式授权，前者优先    |
| `Authlib`          | 提供 `Server`，按需传入 `Username`、`Password` 和选择角色的 `ProfileSelector` |
| `YggdrasilConnect` | 指定 `DiscoveryAddress` 和所需的 `ClientId`，已有档案可以提供发现地址         |

### 复用与刷新

1. 若类型相同且未要求强制刷新，Microsoft 和 Yggdrasil Connect 档案的访问令牌非空、有效期还剩一分钟以上时，可以直接复用。Authlib 档案可先向服务器验证。
2. 需要刷新时，服务尝试调用认证提供程序的 `RefreshAsync`。`ForceRefresh` 跳过直接复用，仍可使用刷新令牌。Authlib 的 `ForceReselectProfile` 会跳过已有角色的验证和刷新。
3. 需要重新登录时，服务使用请求提供的交互方式完成认证。取消异常会向调用方传播。刷新失败时，部分错误会交给 `RefreshFailureHandler`，返回 `true` 表示继续使用已有档案。

认证成功后，`AuthenticateAsync` 会自行应用结果。没有指定同类型档案时，服务按账户类型和角色 UUID 查找匹配项，非 Microsoft 账户还会比较服务器地址。调用方应使用返回的档案，避免再次调用 `Add`。

直接使用认证提供程序取得 `AuthenticationResult` 时，可调用 `ApplyAuthenticationResult(result, existing, select)`。该方法会复制并更新已有档案。若 `existing` 为 `null`，则直接新建档案。

## 更新、切换与移除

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

| 方法                         | 行为                                                            |
|------------------------------|-----------------------------------------------------------------|
| `Add(profile, select: true)` | 添加并默认选中。缺少 `ProfileId` 时自动生成，标识重复时抛出异常 |
| `Update(origin, current)`    | 替换原档案，若原档案已选中，当前账户随之更新                    |
| `Select(profile)`            | 选择已保存的档案，传入 `null` 取消选择                          |
| `SelectAt(index)`            | 按原列表索引选择，越界时取消选择                                |
| `Remove(profile)`            | 删除本地档案。删除当前档案后 `Current` 为空                     |
| `Clear()`                    | 清空所有本地档案和当前选择                                      |

列表经过筛选或排序后，显示位置可能与原始索引不同。此时应根据 `ProfileId` 找到档案并调用 `Select`。仅切换账户时无需重新认证。

## 持久化

上述修改方法都会调用 `Save()`，通过[配置系统](./config)保存档案和当前选择。读取失败、格式无效或迁移失败时，服务可能暂时使用空列表并停止保存，以免覆盖原有凭据。此时应检查加载阶段的[日志](./logging)，避免直接改写配置。
