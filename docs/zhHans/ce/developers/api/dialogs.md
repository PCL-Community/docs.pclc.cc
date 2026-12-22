---
order: 9
---

# 对话框与消息提示

在 PCL CE 中，短暂显示的消息由 `PCL.Core.UI.Hints` 提供。需要用户阅读、输入或作出选择时，使用 `PCL.Core.UI.Dialogs` 中的对话框。选择文件和文件夹时，使用 `PCL.Core.UI.SystemDialogs` 调用系统对话框。

## 选择调用方式

| 调用方式                          | 适用场景                                 | 返回值               |
|-----------------------------------|------------------------------------------|----------------------|
| `HintService.Show`                | 提示操作完成、显示简短警告               | `void`               |
| `IDialogService.ShowNotification` | 显示需要用户阅读的通知，调用方可继续执行 | `void`               |
| `IDialogService.ShowAsync`        | 等待确认、输入或选择                     | `Task<DialogResult>` |
| `SystemDialogs.SelectFilesAsync`  | 选择一个或多个文件                       | `Task<string[]>`     |

## 消息提示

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

`Hints.Info`、`Success`、`Warning` 和 `Error` 创建不同类型的 `HintRequest`。传入已[本地化](./localization)的正文。默认情况下，显示提示时还会写入一条信息日志。示例假定失败原因已单独记录，因此关闭了错误提示的日志输出。

正文和类型均相同的提示在排队时会合并。若提示已经显示，再次调用会强调现有提示。界面最多同时显示五条提示。`HintService.HideAll()` 会清空等待队列并关闭所有提示，单个页面退出时应避免影响其他页面的消息。

## 构造对话框请求

所有请求都需要 `Title`。`Buttons` 默认为 `DialogButtons.Ok`。可通过 `IsWarn` 使用警告样式。

| 请求类型                | 主要属性                                    | 用途               |
|-------------------------|---------------------------------------------|--------------------|
| `TextDialogRequest`     | `Content`                                   | 显示纯文本         |
| `MarkdownDialogRequest` | `Content`                                   | 显示 Markdown 内容 |
| `InputDialogRequest`    | `DefaultValue`、`HintText`、`ValidateRules` | 输入并验证文本     |
| `SelectDialogRequest`   | `Options`、`MultiSelect`                    | 单选或多选         |

`DialogButtons.ConfirmCancel` 等预设按当前语言生成按钮。`DialogButtons.Create` 接受语言资源键，`DialogButtons.From` 可以接受已经翻译好的文本。最多设置三个按钮，按顺序填写，中间不要留空。

### 选择保存位置并确认覆盖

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

调用方可以传入 `DialogService.Instance`，也可以传入 [ViewModel](./view-model) 的 `Dialog` 属性。示例只返回用户确认过的目标路径。实际写入时仍需处理文件已被占用或目录权限发生变化等情况。

### 读取返回值

`DialogButtons` 的索引从 0 开始，`DialogResult.Button` 的按钮编号从 1 开始。`IsConfirmed` 判断编号是否为 1，`IsCanceled` 则在编号不为 1 时返回 `true`。第三个按钮有独立含义时，应直接判断 `Button`。

| 结果                  | 含义                                 |
|-----------------------|--------------------------------------|
| `DialogResult.None`   | 编号为 0，未点击任何按钮             |
| `DialogResult.Cancel` | 编号为 2，按取消处理                 |
| `InputText`           | 用户确认时输入框中的文本             |
| `SelectedIndex`       | 单选项索引，使用前检查是否为空或越界 |
| `SelectedIndices`     | 多选项索引列表                       |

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

### 输入文本与选择多个选项

输入框和选择框在用户点击第一个按钮时才会将输入内容或选项索引写入结果。以下示例用 `null` 表示用户未确认，保留用户主动清空文本时返回的空字符串。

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

使用 `SelectDialogRequest` 时，将 `MultiSelect` 设为 `true` 即可启用多选。通过 `DialogOption.IsChecked` 指定初始选中项。返回的 `SelectedIndices` 对应请求中 `Options` 的顺序，索引从 0 开始。若列表会在对话框打开期间更新，应保留原始选项列表，按该列表解析结果。

## 排队、取消与线程限制

`DialogService` 依次显示排队的请求。`ShowAsync` 在入队前检查取消令牌，若已取消则抛出 `OperationCanceledException`。请求入队后，取消回调会尝试以 `DialogResult.Cancel` 关闭尚未完成的对话框。界面不可用时，请求可以直接返回 `DialogResult.None`。

系统对话框通过[平台服务](./platform)提供。`SelectFileAsync`、`SelectSaveFileAsync` 和 `SelectFolderAsync` 在用户取消选择或服务缺失时返回空字符串，`SelectFilesAsync` 返回空数组。若需要区分服务缺失和用户取消，可先检查 `SystemDialogs.IsAvailable`。

::: warning
`ShowBlockingOnWorkerThread` 仅供无法等待异步操作的旧回调使用。在界面线程调用会抛出 `InvalidOperationException`。新代码应等待 `ShowAsync`，无需返回结果时使用 `ShowNotification`。
:::
