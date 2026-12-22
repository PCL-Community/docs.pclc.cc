---
order: 8
---

# 日志与异常处理

`PCL.Core.Logging` 提供日志记录、异常信息整理和错误提示等功能。普通业务代码通过 `LogWrapper` 写入日志。[生命周期服务](./lifecycle)可以直接使用自己的 `LifecycleContext`，由上下文标明日志来源。

## 记录日志

```cs
using PCL.Core.Logging;

public static class ImportLog
{
    private const string Module = "Import";

    public static void Started(int count)
    {
        LogWrapper.Info(Module, $"Importing {count} files");
    }

    public static void Failed(Exception error, string message)
    {
        LogWrapper.Error(error, Module, message);
    }
}
```

同一功能使用固定的模块名，便于在日志中查找一次操作的完整记录。将文件数、请求编号等随操作变化的信息写入消息正文。可能显示给用户的正文应使用[本地化文本](./localization)。

`Warn`、`Error` 和 `Fatal` 均接受 `(message)`、`(module, message)`、`(exception, message)` 和 `(exception, module, message)` 四种形式。`Debug` 也提供接收异常、模块名和消息的重载。保留原始异常，便于查看调用堆栈及内部异常。

## 日志等级与默认行为

`LogLevel` 表示事件的严重程度，`ActionLevel` 决定记录日志时是否向用户显示消息。默认行为取决于编译时是否定义了 `TRACE`。

| 方法    | 适用场景                 | 已定义 `TRACE` | 未定义 `TRACE` |
|---------|--------------------------|----------------|----------------|
| `Trace` | 逐步跟踪执行过程         | `TraceLog`     | `TraceLog`     |
| `Debug` | 诊断信息、重试过程       | `NormalLog`    | `NormalLog`    |
| `Info`  | 操作开始、完成及统计信息 | `NormalLog`    | `NormalLog`    |
| `Warn`  | 发生异常后仍可继续执行   | `HintErr`      | `NormalLog`    |
| `Error` | 当前操作失败             | `MsgBoxErr`    | `HintErr`      |
| `Fatal` | 应用无法继续运行         | `MsgBoxFatal`  | `MsgBoxFatal`  |

`TraceLog` 和 `NormalLog` 只记录日志。`Hint` 和 `HintErr` 显示短暂提示，`MsgBox` 和 `MsgBoxErr` 显示通知对话框，`MsgBoxFatal` 调用平台的致命错误对话框服务。调用方仍需自行决定是否返回、抛出异常或请求退出。

::: warning
`MinLogLevel` 只控制日志输出。即使某条日志被过滤，关联的提示或对话框仍可能出现。调用 `LogWrapper.Error` 后再手动显示错误对话框，用户可能会收到两次通知。
:::

## 在生命周期服务中处理异常

如果页面负责显示错误，服务可以保留错误等级并指定 `ActionLevel.NormalLog`。下面的示例尝试读取可选的配置文件，读取失败时将错误交给调用方处理。

```cs
using PCL.Core.App.IoC;
using PCL.Core.Logging;

public static class SettingsReader
{
    public static async Task<string?> TryReadAsync(
        LifecycleContext context, string path, CancellationToken token)
    {
        try
        {
            return await File.ReadAllTextAsync(path, token);
        }
        catch (Exception ex) when (ex is IOException or UnauthorizedAccessException)
        {
            context.Error("Could not read settings", ex, ActionLevel.NormalLog);
            return null;
        }
    }
}
```

这里用 `null` 表示读取失败，空文件仍返回空字符串。取消操作引发的 `OperationCanceledException` 由调用方处理。若使用 [`ViewModelBase.RunAsync`](./view-model)，还应考虑基类对未处理异常的记录方式。

### 整理异常信息

| 方法                                             | 用途                         |
|--------------------------------------------------|------------------------------|
| `ExceptionDetails.GetUserReason(ex)`             | 提取适合向用户说明的失败原因 |
| `ExceptionDetails.GetDebugDetails(ex)`           | 获取排查问题所需的详细信息   |
| `ExceptionDetails.Compose(summary, ex)`          | 将操作说明与异常信息合并     |
| `ExceptionDetails.ComposeForDialog(summary, ex)` | 生成适合在对话框中显示的正文 |

`LogService` 处理带异常的日志时还会调用异常报告服务。避免在正文、异常消息和请求地址中包含密码、访问令牌或完整的认证响应。

## 启动与调试

`LogService` 在 `Loading` 阶段初始化，将日志写入 `Paths.Data` 下的 `Log` 目录。`LogWrapper` 通过 `OnLog` 转发消息，尚无订阅者时消息会被丢弃。需要直接使用 `LogWrapper.CurrentLogger` 或 `LogWrapper.LoggerFactory` 时，应等到日志服务启动完成。服务停止时会取消订阅并尝试写完队列中的日志。

* 使用 `--verbose` 启动可将最低等级设为 `Trace`。
* 未指定 `--verbose` 时，可通过 `PCL_LOG_LEVEL` 指定等级，例如 `Debug` 或 `Warning`。显式设置优先于调试模式。
* 使用 `--console` 或设置 `PCL_LOG_CONSOLE=1` 可启用控制台输出。
