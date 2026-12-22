---
order: 15
---

# Loaders

`PCL.Loading` in `PCL.Launcher.Core` coordinates background work in existing launch, download, and installation workflows. This page covers maintaining those workflows and awaiting loaders from asynchronous code. Prefer implementing new business logic in `PCL.Core` and calling it from the existing workflow.

## Core Types

| Type                                  | Responsibility                                                                               |
|---------------------------------------|----------------------------------------------------------------------------------------------|
| `Loading.LoaderBase`                  | Provides state, progress, errors, and methods for starting, aborting, and waiting.           |
| `Loading.LoaderTask<TInput, TOutput>` | Runs a synchronous delegate in the background. The delegate reads `input` and sets `output`. |
| `Loading.LoaderCombo`                 | Schedules child loaders, combines progress, and passes results between stages.               |
| `ILoadingTrigger`                     | Exposes display state and progress notifications to loading controls.                        |

The loader types are nested in the static `Loading` class. Import them with `using static PCL.Loading;`.

## Creating and Awaiting a Loader

This example counts JAR files in a directory. `WaitForExitAsync` calls `Start`, so pass the input directly to the wait method. Only this method uses the loader, so it can safely abort the work when the caller cancels the wait.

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
`loadDelegate` is an `Action<LoaderTask<TInput, TOutput>>`. An `async` lambda here creates an `async void` delegate. The loader can report completion at the first asynchronous suspension and lose subsequent exceptions from its `Error` path. Await asynchronous services directly from an asynchronous caller such as a [ViewModel](./view-model).
:::

## Inputs and Reloading

`Start(input, isForceRestart)` uses `ShouldStart` to decide whether to run. A request for the same resource can reuse work in progress or a previous result.

* If the input equals the type’s default value and an `inputDelegate` is present, the loader obtains the input from that delegate on the UI thread. Take care when a default such as zero is meaningful.
* A changed input or a waiting, failed, or aborted task normally starts a new run. Inputs are compared using `Equals`. Mutating an object in place can leave a change undetected.
* `reloadTimeout` is measured in milliseconds. The default of −1 disables time-based reloads. Expiry takes effect on the next start request.
* `isForceRestart: true` forces an individual task to run again. A running `LoaderCombo` ignores another start request.

## Combining Tasks and Passing Results

This example lists files and then counts them. The first task’s output and the second task’s input both have the type `string[]`.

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

`LoaderCombo` examines children in declaration order. A completed `LoaderTask` supplies its `output` as the next input. The loader compares the runtime type with the next task’s generic input type. For example, a `string[]` passed to an `IEnumerable<string>` input becomes `null` despite being assignable in C#.

By default, `block` is `true` and starting the task delays subsequent tasks. With `block` set to `false`, the same scheduling pass can start further tasks. Use this only for independent work. Read a result from the appropriate child because the group has no generic output.

### Progress and Display Names

Children report `Progress` between 0 and 1. A group computes a weighted average using `ProgressWeight`, typically based on expected duration. In the example, completing the first task accounts for 80% of the work. Assigning `Progress` directly on a group throws.

`name` supplies the default label. Set `DisplayNameFactory` and read `DisplayName` for labels that follow language changes. Use `Identifier` when a stable key is needed.

## State, Events, and Exceptions

| `LoadState` | Display state (`LoadingState`) | Wait behavior                                    |
|-------------|--------------------------------|--------------------------------------------------|
| `Waiting`   | `Stop`                         | Work has not started.                            |
| `Loading`   | `Run`                          | The wait remains pending.                        |
| `Finished`  | `Stop`                         | The wait completes and the result is available.  |
| `Failed`    | `Error`                        | The wait throws the exception stored in `Error`. |
| `Aborted`   | `Stop`                         | The wait throws `OperationCanceledException`.    |

Use `LoadingState` for display. Failed and aborted tasks can also report a progress of 1, so check `LoadState.Finished` for success. `OnStateChangedUi` reports changes on the UI thread. `OnStateChangedThread` requires `hasOnStateChangedThread` to be enabled. `PreviewFinish` runs before the state changes to `Finished`.

### Cancellation and Timeouts

* The token on `WaitForExitAsync` cancels the wait. `WaitForExitTimeAsync` also takes a timeout in milliseconds and throws `TimeoutException` on expiry. Neither automatically aborts the loader. A caller sharing a loader generally cancels only its own wait.
* `Abort()` requests termination. Long-running work should observe the current run’s `AbortedToken`. `IsAborted` depends on the current task ID and is intended for the loader’s own worker delegate.
* A worker can throw `CancelledException` to signal cancellation. `UserAlreadyNotifiedException` indicates a failure the user has already seen. The task still fails. A group wraps the child exception and aborts its remaining tasks. Inspect inner exceptions before [notifying the user](./dialogs) again.
