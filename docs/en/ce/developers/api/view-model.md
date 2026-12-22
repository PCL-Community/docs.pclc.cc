---
order: 11
---

# ViewModels and Asynchronous Operations

`LocalizedObservableObject` and `ViewModelBase` in `PCL.Core.ViewModel` support property notifications, language changes, and asynchronous operations. For new pages, keep the view and ViewModel in `PCL.Core.UI` and reusable business logic in `PCL.Core`.

## Choosing a Base Class

| Base class                  | Features                                                                            | Typical use                             |
|-----------------------------|-------------------------------------------------------------------------------------|-----------------------------------------|
| `LocalizedObservableObject` | Extends `ObservableObject` and refreshes bindings when the language changes         | List items and localized labels         |
| `ViewModelBase`             | Extends `LocalizedObservableObject` with `RunAsync`, state properties, and `Dialog` | Pages that load data or prompt the user |

Expose translated text as a computed property that calls `Lang.Text`. When overriding `OnLanguageChanged`, call the base implementation to keep the default refresh of all bindings. See [Localization](./localization).

## Using `RunAsync`

`RunAsync` is a protected instance method. One overload accepts a `Func<CancellationToken, Task>` and the generic overload takes a `Func<CancellationToken, Task<T>>`. Both pass the optional `external` token directly to the delegate.

| Stage                        | `State`   | `IsBusy` | `Error`           | Generic result  |
|------------------------------|-----------|----------|-------------------|-----------------|
| Started                      | `Loading` | `true`   | Cleared           | Pending         |
| Completed                    | `Ready`   | `false`  | Empty             | Delegate result |
| `OperationCanceledException` | `Idle`    | `false`  | Empty             | `default`       |
| Other exception              | `Failed`  | `false`  | Exception message | `default`       |

The initial state is `Idle`. A change to `State` also raises a notification for `IsBusy`. On failure, the base class calls [`LogWrapper.Error`](./logging). Check `State` after awaiting `RunAsync` to distinguish success, cancellation, and failure. The default value of a numeric type can be a valid result.

## Refreshing the Java List

This ViewModel uses an asynchronous command from CommunityToolkit.Mvvm. It replaces the list after a successful scan and preserves the previous entries on failure or cancellation.

```cs
using CommunityToolkit.Mvvm.Input;
using PCL.Core.Minecraft.Java;
using PCL.Core.ViewModel;

namespace PCL.Core.UI.ViewModels;

public sealed class JavaListViewModel : ViewModelBase
{
    private IReadOnlyList<JavaEntry> _entries = [];

    public IReadOnlyList<JavaEntry> Entries
    {
        get => _entries;
        private set => SetProperty(ref _entries, value);
    }

    public IAsyncRelayCommand RefreshCommand { get; }
    public IRelayCommand CancelCommand { get; }

    public JavaListViewModel(JavaManager manager)
    {
        RefreshCommand = new AsyncRelayCommand(token => RefreshAsync(manager, token));
        CancelCommand = new RelayCommand(RefreshCommand.Cancel);
    }

    private async Task RefreshAsync(JavaManager manager, CancellationToken token)
    {
        var entries = await RunAsync(async ct =>
        {
            ct.ThrowIfCancellationRequested();
            await manager.ScanJavaAsync(force: true);
            ct.ThrowIfCancellationRequested();
            return manager.GetSortedJavaList();
        }, token);

        if (State == AsyncState.Ready && entries is not null)
            Entries = entries;
    }
}
```

`ScanJavaAsync` has no cancellation token parameter. Canceling during a scan allows the scan to finish, then the second token check prevents the page from applying its results. Pass `ct` directly to services that support cancellation.

Once the page uses this ViewModel as its `DataContext`, bind the commands, state, and results in AXAML. The buttons use the `Loc` markup extension to look up translated action labels.

```xml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:loc="using:PCL.Core.UI"
             xmlns:vm="using:PCL.Core.UI.ViewModels"
             xmlns:java="using:PCL.Core.Minecraft.Java"
             x:DataType="vm:JavaListViewModel">
    <StackPanel>
        <Button Command="{Binding RefreshCommand}" Content="{loc:Loc Common.Action.Refresh}" />
        <Button Command="{Binding CancelCommand}" Content="{loc:Loc Common.Action.Cancel}"
                IsEnabled="{Binding IsBusy}" />
        <ProgressBar IsVisible="{Binding IsBusy}" IsIndeterminate="True" />
        <ItemsControl ItemsSource="{Binding Entries}">
            <ItemsControl.ItemTemplate>
                <DataTemplate x:DataType="java:JavaEntry">
                    <TextBlock Text="{Binding Installation.JavaFolder}" />
                </DataTemplate>
            </ItemsControl.ItemTemplate>
        </ItemsControl>
    </StackPanel>
</UserControl>
```

Each `ViewModelBase` instance has a single `State` and `Error`. If two operations call `RunAsync` concurrently, the first to finish can clear the busy indicator too early. Use separate child ViewModels for operations that need independent progress indicators.

## Dispatching to the UI Thread

`RunAsync` starts the delegate on the calling thread. Expensive synchronous work still blocks that thread. When a background callback needs to update the UI, use `PCL.Core.UI.Threading.UiDispatcher` or inject the [platform service](./platform) `IUiDispatcher`.

| Member                | Purpose                                                             |
|-----------------------|---------------------------------------------------------------------|
| `IsAvailable`         | Check that a dispatcher is registered and shutdown has not started. |
| `CheckAccess()`       | Check whether the current thread can access the UI directly.        |
| `Post(action)`        | Schedule an action without waiting for completion.                  |
| `Invoke(action)`      | Run synchronously, potentially blocking the caller.                 |
| `InvokeAsync(action)` | Await completion of a UI update.                                    |

```cs
using PCL.Core.UI.Threading;

public static class ProgressDisplay
{
    public static Task UpdateAsync(Action<double> update, double value)
    {
        if (!UiDispatcher.IsAvailable) return Task.CompletedTask;
        return UiDispatcher.InvokeAsync(() => update(value));
    }
}
```

Without a dispatcher, `InvokeAsync` can return a completed task and the generic overload supplies a default value. Passing a task-returning delegate to `InvokeAsync<T>(Func<T>)` can produce a `Task<Task>`. Finish the asynchronous work first, then dispatch the synchronous property update. See [PCL5002](../diagnostics#pcl5002) and [PCL5003](../diagnostics#pcl5003).

## Substituting a Dialog Service in Tests

`Dialog` defaults to `DialogService.Instance`. When a page uses `Dialog.ShowAsync` to [prompt the user](./dialogs), a test can assign an `IDialogService` that returns a predetermined response and verify the page state after confirmation or cancellation.
