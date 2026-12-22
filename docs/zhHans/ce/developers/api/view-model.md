---
order: 11
---

# ViewModel 与异步操作

`PCL.Core.ViewModel` 中的 `LocalizedObservableObject` 和 `ViewModelBase` 为界面提供属性变更通知、语言切换和异步操作状态。新页面的视图和 ViewModel 优先放在 `PCL.Core.UI`，可独立使用的业务逻辑放在 `PCL.Core`。

## 选择基类

| 基类                        | 提供的功能                                                             | 适用场景                       |
|-----------------------------|------------------------------------------------------------------------|--------------------------------|
| `LocalizedObservableObject` | 继承 `ObservableObject`，语言变化时通知绑定重新求值                    | 列表项、显示本地化文本的对象   |
| `ViewModelBase`             | 继承 `LocalizedObservableObject`，提供 `RunAsync`、状态属性和 `Dialog` | 需要加载数据或与用户交互的页面 |

需要随语言变化更新的文本应写成调用 `Lang.Text` 的计算属性。重写 `OnLanguageChanged` 时，若仍需刷新全部绑定，请调用基类的同名方法。详见[国际化与本地化](./localization)。

## 使用 `RunAsync`

`RunAsync` 是受保护的实例方法。返回 `Task` 的重载接受 `Func<CancellationToken, Task>`，泛型重载接受 `Func<CancellationToken, Task<T>>`。第二个参数 `external` 会原样传给委托。

| 执行阶段                          | `State`   | `IsBusy` | `Error`  | 泛型重载的结果 |
|-----------------------------------|-----------|----------|----------|----------------|
| 开始执行                          | `Loading` | `true`   | 清空     | 等待中         |
| 正常完成                          | `Ready`   | `false`  | 空       | 委托的返回值   |
| 抛出 `OperationCanceledException` | `Idle`    | `false`  | 空       | `default`      |
| 抛出其他异常                      | `Failed`  | `false`  | 异常消息 | `default`      |

初始状态为 `Idle`。`State` 改变时，基类会一并通知 `IsBusy` 发生变化。失败时基类还会调用 [`LogWrapper.Error`](./logging)。等待 `RunAsync` 完成后，通过 `State` 区分成功、取消和失败。数值类型的 `default` 也可能是有效结果。

## 刷新 Java 列表

下面的 ViewModel 使用 CommunityToolkit.Mvvm 的异步命令。扫描完成后才替换列表，扫描失败或取消时保留原有内容。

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

`ScanJavaAsync` 没有取消令牌参数。若用户在扫描期间取消操作，扫描仍会继续。扫描结束后再次检查令牌，页面便可丢弃本次结果。对于接受令牌的服务，应将 `ct` 直接传给相应的异步方法。

将页面的 `DataContext` 设为该 ViewModel 后，可在 AXAML 中绑定命令、状态和结果。按钮通过 `Loc` 标记扩展读取通用操作的译文。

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

一个 `ViewModelBase` 实例只有一组 `State` 和 `Error`。两个独立任务并发调用 `RunAsync` 时，先完成的任务可能提前清除忙碌状态。需要分别展示进度时，可为各项操作设置独立的子 ViewModel。

## 界面线程调度

`RunAsync` 在调用线程上开始执行委托。耗时的同步计算仍会阻塞该线程。后台回调需要更新界面时，可使用 `PCL.Core.UI.Threading.UiDispatcher` 或注入[平台服务](./platform)中的 `IUiDispatcher`。

| 成员                  | 用途                                   |
|-----------------------|----------------------------------------|
| `IsAvailable`         | 检查调度器是否已注册且应用尚未开始退出 |
| `CheckAccess()`       | 判断当前线程能否直接访问界面           |
| `Post(action)`        | 安排执行，无需等待结果                 |
| `Invoke(action)`      | 同步等待操作完成，调用方可能阻塞       |
| `InvokeAsync(action)` | 异步等待界面更新完成                   |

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

未注册调度器时，`InvokeAsync` 可以直接返回已完成的任务，泛型重载会返回默认值。传入返回 `Task` 的委托时，`InvokeAsync<T>(Func<T>)` 可能产生 `Task<Task>`。建议先完成异步工作，再调度同步的属性更新。相关诊断见 [PCL5002](../diagnostics#pcl5002) 和 [PCL5003](../diagnostics#pcl5003)。

## 在测试中替换对话框服务

`Dialog` 的默认值为 `DialogService.Instance`。页面通过 `Dialog.ShowAsync` 获取[用户选择](./dialogs)时，测试可以为该实例指定一个返回预设结果的 `IDialogService`，分别验证确认和取消后的页面状态。
