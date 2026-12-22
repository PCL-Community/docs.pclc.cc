---
order: 16
---

# Page Navigation

The `PCL.Navigation` namespace in `PCL.Launcher` provides page locations, navigation parameters, and history. Existing pages and ViewModels use `INavigationService` to request navigation. The launcher window uses `PageRouter` to manage hosts, panes, and transitions.

## Opening a Page

Construct a `PageLocation` using the identifiers in `PageIds` and `SubPageIds`. A subpage ID includes its parent page. Use `null` for the second argument when no subpage is needed.

```cs
using PCL.Navigation;

public sealed class SettingsLinks(INavigationService navigation)
{
    public bool IsJavaPage =>
        navigation.Current == new PageLocation(PageIds.Setup, SubPageIds.SetupJava);

    public void OpenJava() =>
        navigation.GoTo(new PageLocation(PageIds.Setup, SubPageIds.SetupJava));

    public void OpenTasks() =>
        navigation.GoTo(new PageLocation(PageIds.TaskManager, null));

    public void Return() => navigation.GoBack();
}
```

Supply `NavigationService.Instance` when constructing a page. Constructor injection lets tests capture requests without creating a window. This interface belongs to the launcher project. Reusable controls in `PCL.Core.UI` can expose a command or event and let the host handle navigation.

## Locations, Routes, and Parameters

| Type            | Contents                                          | Purpose                                             |
|-----------------|---------------------------------------------------|-----------------------------------------------------|
| `PageId`        | Stable page identifier                            | Locate a page host.                                 |
| `SubPageId`     | Parent page and subpage identifier                | Select a view within a host.                        |
| `PageLocation`  | `Page` and `SubPage`                              | Compare locations.                                  |
| `PageParameter` | Context accepted by the destination               | Pass an instance, project details, or help content. |
| `PageRoute`     | Location, optional parameter, and `TitleOverride` | Retain a full request for routing and history.      |

`PageRoute.IsSameLocation` compares only the page and subpage. Two requests for the same location can carry different parameters. `PageRouter` ignores a repeated request equal to the entire current route. Use the page’s refresh operation to reload its content.

### Opening a Help Article from a List

`PageParameter` is a union of `McInstance`, `Comp.CompProject`, `CompDetailParameter`, `CompSearchContext`, `PageHelpDetail.HelpContent`, `JsonObject`, and `string`. Each destination handles a subset of these types.

```cs
using PCL.Navigation;
using PCL.Views.Pages;

public sealed class HelpLinks(INavigationService navigation)
{
    private static readonly PageLocation Detail = new(PageIds.HelpDetail, null);

    public void OpenFile(string path)
    {
        if (!File.Exists(path)) throw new FileNotFoundException(null, path);
        navigation.GoTo(Detail, path);
    }

    public void OpenArticle(PageHelpDetail.HelpContent content) =>
        navigation.GoTo(Detail, content);

    public void BackToList() => navigation.GoBack();
}
```

`PageHelpDetail.OnNavigatedTo` applies a `HelpContent` object directly or loads an existing file path asynchronously. Both requests point to `HelpDetail`. Handle the parameter on entry because `INavigationService.Current` alone cannot identify the article.

## Back Navigation and Main Tabs

`PageNavigationStateMachine` maintains a back stack for secondary pages and remembers the last route for each main tab. By default, a host with a null `IPageHost.Tab` represents a secondary page.

* Entering a secondary page saves the previous route. Switching only the subpage with the same parameters adds no entry.
* Revisiting a route on the stack removes that entry and the newer entries above it, preventing loops.
* Entering a primary page clears the secondary back stack. Navigating by `MainTab` restores the last location for that tab when available.
* `PageRouter.CanGoBack` indicates whether history remains. With an empty stack, `GoBack()` requests the launch page. Check the property first to stay on the current page instead.

## Page Lifetime and Caching

`PageRegistry` creates and caches an `IPageHost` for each `PageId`. The host decides how to reuse views. For example, `PageSetupHost` caches right-hand views by `SubPageId`, while `HelpDetailHost` reuses a single detail view for different articles.

| Hook                                 | Recommended work                                                                    |
|--------------------------------------|-------------------------------------------------------------------------------------|
| Constructor                          | Initialize controls, assign `DataContext`, and receive dependencies.                |
| `IPageView.OnNavigatedTo(parameter)` | Read the current parameter, load the corresponding data, and restore subscriptions. |
| `IPageView.OnNavigatedFrom()`        | Cancel work specific to this visit and unsubscribe from events.                     |

::: tip
`INavigationService.Navigated` publishes the location. A call to `PageRouter.RefreshState()` can also raise it when the title changes. During a [transition](./animation), the notification can precede page entry. Use the appropriate page or control lifecycle callback for operations that require a mounted control.
:::

## Registering a Page

The launcher groups page descriptors into implementations of `IPageModule`. Use `SetupPageModule` as a reference when adding a subpage to an existing module.

1. Declare an ID in `SubPageIds` with the correct parent. A new top-level page also needs a `PageId` and a host factory.
2. Use `PageDescriptorFactory.Sub` to supply the title resource key, icon, group, order, and view factory. Use `visible` to control visibility. See [Localization](./localization) for title resources.
3. Add the descriptor to the parent’s subpage list. Register a new module in the `PageCatalog` module collection. Supply a `MainTabDescriptor` if the page needs a main tab.
4. Check validation by `PageCatalogBuilder.Build`. Page IDs must be unique, subpages must belong to their parent, and referenced groups must exist. A page with children needs a valid default subpage. Two main tabs cannot share a default page.

### Example Subpage Descriptor

This method illustrates how `SetupPageModule` describes the Java settings page. The module already defines the `game` group. The descriptor represents an existing page. Registering `SetupJava` twice would fail catalog validation.

```cs
using Microsoft.Extensions.DependencyInjection;
using PCL.Core.App;
using PCL.Navigation;
using PCL.Views.Pages.Setup;

public static class JavaPageRegistration
{
    public static SubPageDescriptor Describe() =>
        PageDescriptorFactory.Sub(
            PageIds.Setup,
            SubPageIds.SetupJava,
            "Setup.Left.Item.Java",
            "lucide/coffee",
            "game",
            1,
            (services, _) => ActivatorUtilities.CreateInstance<PageSetupJava>(services),
            visible: () => !Config.Preference.Hide.SetupJava,
            refresh: true);
}
```

`PageViewFactory` calls the view factory when the host needs a page instance. `visible` can read current settings, and `refresh` marks the subpage as refreshable. The factory receives the `PageRoute` as its second argument. Account for host reuse when the content depends on a particular request.

## Troubleshooting Navigation

Request navigation on the [UI thread](./view-model). The router can ignore requests while the window has no attached host or another navigation is in progress. Passing a subpage belonging to another parent throws `ArgumentException`.
