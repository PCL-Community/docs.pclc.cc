---
order: 8
---

# Logging and Exception Handling

Use `LogWrapper` in `PCL.Core.Logging` to log events and report failures. A [lifecycle service](./lifecycle) can log through its own `LifecycleContext`, which identifies the service that produced the entry.

## Writing Log Entries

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

Use a consistent module name so that a developer can find all entries for a feature. Put values that change between operations, such as file counts and request IDs, in the message. Use [localized text](./localization) for messages that may reach the user.

`Warn`, `Error`, and `Fatal` accept `(message)`, `(module, message)`, `(exception, message)`, and `(exception, module, message)`. `Debug` also accepts an exception followed by a module name and a message. Pass the original exception to preserve the stack trace and inner exceptions.

## Log Levels and Default Actions

`LogLevel` describes the severity of an event. `ActionLevel` determines how the launcher presents it to the user. The default action depends on whether the build defines `TRACE`.

| Method  | Typical use                                           | With `TRACE`  | Without `TRACE` |
|---------|-------------------------------------------------------|---------------|-----------------|
| `Trace` | Detailed execution flow                               | `TraceLog`    | `TraceLog`      |
| `Debug` | Diagnostics and retry attempts                        | `NormalLog`   | `NormalLog`     |
| `Info`  | Milestones and counts                                 | `NormalLog`   | `NormalLog`     |
| `Warn`  | Recoverable problems                                  | `HintErr`     | `NormalLog`     |
| `Error` | Failure of the current operation                      | `MsgBoxErr`   | `HintErr`       |
| `Fatal` | Failure that prevents the application from continuing | `MsgBoxFatal` | `MsgBoxFatal`   |

`TraceLog` and `NormalLog` write a log entry only. `Hint` and `HintErr` display a brief message. `MsgBox` and `MsgBoxErr` open a notification dialog. `MsgBoxFatal` uses the platform’s fatal error dialog service. The caller still decides whether to return, throw, or request shutdown.

::: warning
`MinLogLevel` only filters log output. A hint or dialog can still appear for a filtered entry. Opening an error dialog after calling `LogWrapper.Error` can notify the user twice.
:::

## Handling Exceptions in a Lifecycle Service

When a page already displays failures, a service can preserve the error level and select `ActionLevel.NormalLog`. This example reads an optional settings file and lets the caller handle a failed read.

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

A failed read returns `null`. An empty file still returns an empty string. Cancellation propagates to the caller as an `OperationCanceledException`. When using [`ViewModelBase.RunAsync`](./view-model), account for the way the base class logs unhandled exceptions.

### Formatting Exceptions

| Method                                           | Purpose                                        |
|--------------------------------------------------|------------------------------------------------|
| `ExceptionDetails.GetUserReason(ex)`             | Extract a concise reason for the user.         |
| `ExceptionDetails.GetDebugDetails(ex)`           | Collect diagnostic details.                    |
| `ExceptionDetails.Compose(summary, ex)`          | Combine a summary with exception details.      |
| `ExceptionDetails.ComposeForDialog(summary, ex)` | Format the summary and exception for a dialog. |

`LogService` also invokes the exception reporting service for entries with an exception. Keep passwords, access tokens, and complete authentication responses out of log messages, exceptions, and request URLs.

## Startup and Diagnostics

`LogService` initializes during `Loading` and writes to the `Log` directory under `Paths.Data`. `LogWrapper` forwards entries through `OnLog` and discards them if there are no subscribers. Wait for the service to start before accessing `LogWrapper.CurrentLogger` or `LogWrapper.LoggerFactory`. On shutdown, the service unsubscribes and attempts to flush pending entries.

* Start with `--verbose` to set the minimum level to `Trace`.
* Without `--verbose`, set `PCL_LOG_LEVEL` to a level such as `Debug` or `Warning`. An explicit level takes precedence over debug mode.
* Use `--console` or set `PCL_LOG_CONSOLE=1` to enable console output.
