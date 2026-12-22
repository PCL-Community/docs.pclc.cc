---
order: 15
---

# 加载任务

`PCL.Launcher.Core` 中的 `PCL.Loading` 用于组织现有启动、下载和安装流程中的后台任务。本文介绍如何维护这些流程，以及如何从异步代码等待加载器完成。新增业务逻辑优先放在 `PCL.Core`，由现有流程调用。

## 核心类型

| 类型                                  | 职责                                                 |
|---------------------------------------|------------------------------------------------------|
| `Loading.LoaderBase`                  | 提供状态、进度、错误、启动、中止和等待接口           |
| `Loading.LoaderTask<TInput, TOutput>` | 在后台执行一个同步委托，读取 `input` 并设置 `output` |
| `Loading.LoaderCombo`                 | 调度多个子任务，汇总进度并传递结果                   |
| `ILoadingTrigger`                     | 向加载控件提供显示状态和进度通知                     |

`LoaderTask` 等类型嵌套在静态类 `Loading` 中。使用 `using static PCL.Loading;` 后可以直接引用这些类型。

## 创建并等待任务

以下示例统计指定目录下的 JAR 文件。`WaitForExitAsync` 会先调用 `Start`，因此直接传入输入值即可。示例中的加载器仅由当前方法使用，调用方取消等待时也会中止任务。

```cs
using PCL;
using static PCL.Loading;

public static class JarCounter
{
    public static async Task<int> CountAsync(
        string directory, string taskName, CancellationToken token)
    {
        token.ThrowIfCancellationRequested();
        var loader = new LoaderTask<string, int>(taskName, task =>
        {
            var path = task.input ?? throw new ArgumentNullException(nameof(directory));
            var count = 0;
            var aborted = task.AbortedToken;
            foreach (var file in Directory.EnumerateFiles(path, "*.jar"))
            {
                if (aborted.IsCancellationRequested) throw new CancelledException();
                count++;
            }
            task.output = count;
        });

        try
        {
            await loader.WaitForExitAsync(directory, cancellationToken: token);
            return loader.output;
        }
        catch (OperationCanceledException) when (token.IsCancellationRequested)
        {
            loader.Abort();
            throw;
        }
    }
}
```

::: warning
`loadDelegate` 的类型是 `Action<LoaderTask<TInput, TOutput>>`。直接传入 `async` Lambda 会产生 `async void` 委托。加载器可能在第一次异步等待时就标记为完成，后续异常也无法通过 `Error` 正常传递。已有异步服务可以直接由 [ViewModel](./view-model) 等异步调用方等待。
:::

## 输入与重新加载

`Start(input, isForceRestart)` 会通过 `ShouldStart` 判断是否需要执行。再次请求同一资源时，可能复用正在运行的任务或已经完成的结果。

* 输入等于该类型的默认值且设置了 `inputDelegate` 时，加载器会在界面线程调用该委托获取输入。若 0 等默认值也是有效输入，需避免误用此机制。
* 输入变化、任务尚未运行、上次失败或中止时，通常会重新启动。输入比较使用 `Equals`，原地修改同一个可变对象可能无法触发重新加载。
* `reloadTimeout` 以毫秒为单位，默认值 -1 表示不按时间重新加载。到期后仍需再次调用启动方法。
* `isForceRestart: true` 可强制单个任务重新执行。正在运行的 `LoaderCombo` 收到新的启动请求时会直接返回。

## 组合任务与传递结果

以下示例先列出文件，再统计文件数量。第一项任务的输出类型和第二项任务的输入类型都是 `string[]`。

```cs
using static PCL.Loading;

public static class DirectorySummary
{
    public static async Task<int> ReadAsync(
        string path, string groupName, string listName, string countName)
    {
        var list = new LoaderTask<string, string[]>(listName, task =>
        {
            task.output = Directory.GetFiles(task.input!);
        }) { ProgressWeight = 4 };

        var count = new LoaderTask<string[], int>(countName, task =>
        {
            task.output = task.input?.Length ?? throw new InvalidDataException();
        }) { ProgressWeight = 1 };

        var group = new LoaderCombo(groupName, [list, count]);
        await group.WaitForExitAsync(path);
        return count.output;
    }
}
```

`LoaderCombo` 按声明顺序检查子任务。已完成的 `LoaderTask` 会将 `output` 作为后续输入。匹配时会比较输入对象的实际类型与下一个任务的泛型输入类型。若前者是 `string[]`，后者是 `IEnumerable<string>`，即使可以赋值，加载器也会传入 `null`。

`block` 默认为 `true`，启动该任务后，后续任务需等待。设为 `false` 时，同一轮调度可以继续启动后续任务。仅在后续任务无需等待该项结果时使用。组合本身没有泛型输出，需要从相应的子任务读取结果。

### 进度与显示名称

子任务通过 `Progress` 报告 0 到 1 之间的进度。组合按 `ProgressWeight` 计算加权平均值，权重可参考预计耗时。上例中，第一项完成时，它对总进度的贡献为 80%。直接设置组合的 `Progress` 会抛出异常。

`name` 可用于默认显示。需要随语言切换更新时，设置 `DisplayNameFactory` 并读取 `DisplayName`。需要固定标识时使用 `Identifier`，避免依赖翻译后的名称。

## 状态、事件与异常

| `LoadState` | 对应的 `LoadingState` | 等待结果                          |
|-------------|-----------------------|-----------------------------------|
| `Waiting`   | `Stop`                | 尚未执行                          |
| `Loading`   | `Run`                 | 等待执行完成                      |
| `Finished`  | `Stop`                | 正常返回，可读取结果              |
| `Failed`    | `Error`               | 抛出记录在 `Error` 中的异常       |
| `Aborted`   | `Stop`                | 抛出 `OperationCanceledException` |

`LoadingState` 供界面显示。失败和中止时进度也可以为 1，判断是否成功应检查 `LoadState.Finished`。`OnStateChangedUi` 在界面线程通知状态变化。使用 `OnStateChangedThread` 还需开启 `hasOnStateChangedThread`。`PreviewFinish` 在状态改为 `Finished` 前触发。

### 取消与超时

* `WaitForExitAsync` 的令牌用于取消等待。`WaitForExitTimeAsync` 另接受毫秒数，超时抛出 `TimeoutException`。两者都不会自动中止底层任务。共享加载器的调用方通常只需停止自己的等待。
* `Abort()` 请求中止。耗时操作应检查本次执行的 `AbortedToken`。`IsAborted` 依赖当前任务编号，只适合在加载器自身的工作委托中判断。
* 工作委托可抛出 `CancelledException` 表示主动取消。`UserAlreadyNotifiedException` 表示失败原因已告知用户，任务仍会失败。组合会包装子任务的异常并中止其他任务，处理时应检查内部异常，避免重复[提示用户](./dialogs)。
