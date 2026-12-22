---
order: 9
---

# Dialogs and Hints

Use `PCL.Core.UI.Hints` for brief feedback and `PCL.Core.UI.Dialogs` when the user needs to read a message, enter text, or make a choice. For files and folders, `PCL.Core.UI.SystemDialogs` opens the platform’s picker.

## Choosing an API

| API                               | Use case                                    | Return value         |
|-----------------------------------|---------------------------------------------|----------------------|
| `HintService.Show`                | Confirm completion or show a brief warning  | `void`               |
| `IDialogService.ShowNotification` | Show a notice and let the caller continue   | `void`               |
| `IDialogService.ShowAsync`        | Wait for confirmation, text, or a selection | `Task<DialogResult>` |
| `SystemDialogs.SelectFilesAsync`  | Pick one or more files                      | `Task<string[]>`     |

## Showing Hints

```cs
using PCL.Core.UI.Hints;

public static class ImportFeedback
{
    public static void ShowResult(bool succeeded, string message)
    {
        var hint = succeeded
            ? Hints.Success(message)
            : Hints.Error(message, log: false);
        HintService.Show(hint);
    }
}
```

`Hints.Info`, `Success`, `Warning`, and `Error` create a `HintRequest` of the corresponding kind. Pass a [localized](./localization) message. By default, displaying a hint also writes an informational log entry. The example disables this for errors because the original failure has already been logged.

The service merges queued hints with the same message and kind. Repeating a visible hint draws attention to the existing one. Up to five hints can appear at once. `HintService.HideAll()` clears the queue and dismisses all visible hints, including those from other pages.

## Building a Dialog Request

Every request requires a `Title`. `Buttons` defaults to `DialogButtons.Ok`. Set `IsWarn` to use the warning style.

| Request                 | Main properties                             | Purpose                     |
|-------------------------|---------------------------------------------|-----------------------------|
| `TextDialogRequest`     | `Content`                                   | Display plain text.         |
| `MarkdownDialogRequest` | `Content`                                   | Display Markdown content.   |
| `InputDialogRequest`    | `DefaultValue`, `HintText`, `ValidateRules` | Collect and validate text.  |
| `SelectDialogRequest`   | `Options`, `MultiSelect`                    | Select one or more options. |

Presets such as `DialogButtons.ConfirmCancel` use the current language. `DialogButtons.Create` takes resource keys. `DialogButtons.From` accepts translated labels. Supply up to three consecutive buttons without leaving gaps.

### Confirming an Overwrite

```cs
using PCL.Core.UI;
using PCL.Core.UI.Dialogs;

public static class ExportDialog
{
    public static async Task<string?> ChooseTargetAsync(
        IDialogService dialogs, string title, string warning, CancellationToken token)
    {
        var path = await SystemDialogs.SelectSaveFileAsync(
            title,
            "settings.json",
            cancellationToken: token);
        if (string.IsNullOrEmpty(path)) return null;
        if (!File.Exists(path)) return path;

        var result = await dialogs.ShowAsync(
            new TextDialogRequest
            {
                Title = title,
                Content = warning + Environment.NewLine + path,
                Buttons = DialogButtons.ConfirmCancel,
                IsWarn = true
            },
            token);
        return result.IsConfirmed ? path : null;
    }
}
```

Pass `DialogService.Instance` or the `Dialog` property of a [ViewModel](./view-model). The example returns a path only after any required confirmation. The write can still fail if another process opens the file or the directory permissions change.

### Reading the Result

`DialogButtons` uses zero-based indices. `DialogResult.Button` numbers buttons from 1. `IsConfirmed` is true for button 1 and `IsCanceled` is true for every other value. Check `Button` directly when the third button has its own action.

| Result                | Meaning                                                      |
|-----------------------|--------------------------------------------------------------|
| `DialogResult.None`   | Button 0. No button was pressed.                             |
| `DialogResult.Cancel` | Button 2. Treat as cancellation.                             |
| `InputText`           | Text entered in an input dialog.                             |
| `SelectedIndex`       | Single selection. Check for a missing or out-of-range index. |
| `SelectedIndices`     | Indices of the selected options.                             |

```cs
using PCL.Core.UI;
using PCL.Core.UI.Dialogs;

public static class OptionPicker
{
    public static async Task<DialogOption?> PickAsync(
        IDialogService dialogs, string title, DialogOption[] options)
    {
        var result = await dialogs.ShowAsync(new SelectDialogRequest
        {
            Title = title,
            Options = options,
            Buttons = DialogButtons.OkCancel
        });
        return result.IsConfirmed && result.SelectedIndex is int i
            && i >= 0 && i < options.Length ? options[i] : null;
    }
}
```

### Text Input and Multiple Selection

Input and selection dialogs include text or selection indices in the result only when the user presses the first button. This example returns `null` for an unconfirmed edit and preserves an empty string when the user clears the text.

```cs
using PCL.Core.UI;
using PCL.Core.UI.Dialogs;

public static class DescriptionEditor
{
    public static async Task<string?> EditAsync(
        IDialogService dialogs, string title, string description, CancellationToken token)
    {
        var result = await dialogs.ShowAsync(new InputDialogRequest
        {
            Title = title,
            DefaultValue = description,
            Buttons = DialogButtons.ConfirmCancel
        }, token);

        return result.IsConfirmed ? result.InputText : null;
    }
}
```

Set `MultiSelect` on a `SelectDialogRequest` to enable multiple selection. Use `DialogOption.IsChecked` to preselect options. `SelectedIndices` contains zero-based indices into the original `Options` list. If the underlying data can change while the dialog is open, keep the original list and resolve the indices against it.

## Queuing, Cancellation, and Threading

`DialogService` presents queued requests one at a time. `ShowAsync` checks the token before queuing and throws `OperationCanceledException` if it is already canceled. Once queued, cancellation attempts to close a pending or visible dialog with `DialogResult.Cancel`. If the UI is unavailable, the request can complete immediately with `DialogResult.None`.

System pickers use [platform services](./platform). When the user cancels or the service is unavailable, `SelectFileAsync`, `SelectSaveFileAsync`, and `SelectFolderAsync` return an empty string. `SelectFilesAsync` returns an empty array. Check `SystemDialogs.IsAvailable` first if the distinction matters.

::: warning
`ShowBlockingOnWorkerThread` supports legacy synchronous callbacks. It throws `InvalidOperationException` on the UI thread. In new code, await `ShowAsync` or use `ShowNotification` when the result is irrelevant.
:::
