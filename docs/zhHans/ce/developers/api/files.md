---
order: 10
---

# 数据目录与文件操作

`PCL.Core.App.Paths` 提供启动器使用的各类目录。`PCL.Core.IO` 中的 `Files` 和 `Directories` 提供路径比较、文件读写、目录检查和解压等操作。

## 选择数据目录

| 属性                     | 用途                                                            | 示例             |
|--------------------------|-----------------------------------------------------------------|------------------|
| `Paths.DefaultDirectory` | 可执行文件所在目录，也是 `Files.GetFullPath` 解析相对路径的起点 | 随程序分发的文件 |
| `Paths.Data`             | 当前启动器实例的数据                                            | 实例日志         |
| `Paths.SharedData`       | 多个实例共享、适合同步的数据                                    | 用户偏好设置     |
| `Paths.SharedLocalData`  | 多个实例共享、可重新生成或下载的本地数据                        | 资源缓存         |
| `Paths.State`            | 运行期间必须保留的状态                                          | 服务运行状态文件 |
| `Paths.Temp`             | 任务结束后可清理的数据                                          | 解压中间文件     |

配置项应优先通过[应用配置](./config)选择存储范围。`OldSharedData` 仅用于迁移旧数据。即使 `State` 与 `SharedLocalData` 指向同一目录，也只能清理当前功能拥有的缓存文件。

### 目录的确定方式

通常，`Data` 指向可执行文件所在目录下的 `PCL` 文件夹。设置 `PCL_DATA_DIR` 可指定其他位置。未显式指定时，若检测到安装包类型或程序目录不可写，启动器会改用用户数据目录。

Linux 上的数据、配置、缓存和状态目录分别遵循 XDG 的 `DataHome`、`ConfigHome`、`CacheHome` 和 `StateHome`。其他平台通过系统特殊文件夹确定共享目录。调试构建可能使用不同的目录名。代码应直接读取 `Paths` 的属性。

## 拼接与比较路径

```cs
using PCL.Core.App;
using PCL.Core.IO;

public static class CatalogPaths
{
    public static string DirectoryPath => Path.Combine(Paths.SharedLocalData, "Catalog");
    public static string IndexPath => Path.Combine(DirectoryPath, "index.json");

    public static bool IsIndex(string absolutePath) =>
        Files.ArePathsEqual(absolutePath, IndexPath);
}
```

* `Files.GetFullPath` 原样返回带根目录的路径，将相对路径与 `Paths.DefaultDirectory` 拼接。`Path.GetFullPath` 默认以进程当前工作目录为基准，两者可能不同。
* `Files.ArePathsEqual` 对完整路径移除末尾的分隔符后再比较，在 Windows 和 macOS 上忽略大小写。
* `Files.IsPathWithinDirectory(childPath, baseDirectory)` 按路径前缀判断从属关系。它只在 Windows 上忽略大小写，也不会解析符号链接。处理压缩包条目时应使用专用的解压接口。

## 检查目录是否可写

`Directories.CanWrite` 和 `CanWriteAsync` 返回布尔值。需要向用户说明失败原因时，使用 `EnsureWritable` 或 `EnsureWritableAsync`。这些方法会尝试在已有目录中写入临时文件。目录不存在时，`EnsureWritableAsync` 会抛出 `DirectoryNotFoundException`。

```cs
using PCL.Core.IO;

public static class ExportDirectory
{
    public static async Task PrepareAsync(string path, CancellationToken token)
    {
        token.ThrowIfCancellationRequested();
        Directory.CreateDirectory(path);
        await Directories.EnsureWritableAsync(path, token);
    }
}
```

这类检查适合在用户选择导出位置时提前报告错误。实际写入仍可能失败。仅需写入单个文件时，可以直接处理写入异常。

## 读写文件

| 方法                                              | 行为                                                |
|---------------------------------------------------|-----------------------------------------------------|
| `ReadAllTextOrEmpty`、`ReadAllTextOrEmptyAsync`   | 传入文件路径时，读取失败会返回空字符串              |
| `ReadAllBytesOrEmpty`、`ReadAllBytesOrEmptyAsync` | 读取失败时返回空数组                                |
| `WriteFileAsync(path, text, ...)`                 | 创建父目录，默认覆盖，可指定 `append` 和 `encoding` |
| `WriteFileAsync(path, bytes, ...)`                | 写入或追加字节数组                                  |
| `WriteFileAsync(path, stream, ...)`               | 从流的当前位置复制，失败时返回 `false`              |

::: tip
需要区分空文件、读取失败和用户取消时，使用 `File.ReadAllTextAsync(path, token)`。`Files.ReadAllTextOrEmptyAsync` 的路径重载还会捕获取消异常。写入流的重载也可能在取消时返回 `false`，调用方应检查结果。
:::

### 文本编码与追加写入

下面的示例先创建导出文件，再追加一行文本。`WriteFileAsync` 的文本重载在覆盖时默认使用不带 BOM 的 UTF-8。设置 `append: true` 时，它会先以读取方式打开已有文件，未指定编码时还会检测文件编码。若文件尚未创建，直接追加会抛出 `FileNotFoundException`。

```cs
using PCL.Core.IO;

public static class TextExport
{
    public static async Task ExportAsync(
        string path, string header, string row, CancellationToken token)
    {
        await Files.WriteFileAsync(path, header + Environment.NewLine, cancelToken: token);
        await Files.WriteFileAsync(path, row + Environment.NewLine,
            append: true, cancelToken: token);
    }
}
```

`ReadAllTextOrEmpty(path)` 会检测编码并跳过文件开头的字节顺序标记。异步路径重载在没有指定编码时调用 `File.ReadAllTextAsync`。已知编码的文件建议显式传入 `encoding`。同步的 `ReadAllTextOrEmpty(Stream)` 会在读取结束后关闭传入的流，读取异常会向外传播。

## 解压与清理临时文件

`Files.ExtractFileAsync` 根据扩展名选择解压方式，支持 `.zip`、`.jar`、`.tar`、`.gz`、`.tgz` 和 `.bz2`。可传入 `progressIncrementHandler` 接收进度值。回调收到的是当前进度，无需累加。

以下示例在独立的临时目录中解压[下载](./http)的资源包，读取清单后清理该目录。

```cs
using PCL.Core.App;
using PCL.Core.IO;

public static class PackReader
{
    public static async Task<string> ReadManifestAsync(string archive, CancellationToken token)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(archive);
        var work = Path.Combine(Paths.Temp, Guid.NewGuid().ToString("N"));
        try
        {
            await Files.ExtractFileAsync(archive, work, cancellationToken: token);
            return await File.ReadAllTextAsync(Path.Combine(work, "pack.mcmeta"), token);
        }
        finally
        {
            Directories.DeleteDirectory(work);
        }
    }
}
```

自行遍历条目时，用 `using` 创建 `ExtractionDirectory`，通过 `CreateDirectory` 和 `CreateFile` 写入条目。`Files.GetExtractionPath` 会拒绝越出目标目录或经过符号链接的路径。释放 `ExtractionDirectory` 只会关闭持有的句柄，清理临时文件仍由调用方负责。

`Directories.DeleteDirectory` 会递归删除目录，目录不存在时直接返回。若需要保留原始异常，应单独处理清理失败的情况，避免 `finally` 中的异常覆盖解压错误。
