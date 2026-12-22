---
order: 10
---

# Data Directories and File Operations

`PCL.Core.App.Paths` exposes the directories used by the launcher. `Files` and `Directories` in `PCL.Core.IO` provide helpers for comparing paths, reading and writing files, checking directories, and extracting archives.

## Choosing a Directory

| Property                 | Purpose                                                                        | Example                         |
|--------------------------|--------------------------------------------------------------------------------|---------------------------------|
| `Paths.DefaultDirectory` | Executable directory and base for relative paths passed to `Files.GetFullPath` | Files shipped with the launcher |
| `Paths.Data`             | Data for this launcher instance                                                | Instance logs                   |
| `Paths.SharedData`       | Shared data suitable for synchronization                                       | User preferences                |
| `Paths.SharedLocalData`  | Shared local data that can be downloaded or regenerated                        | Cached assets                   |
| `Paths.State`            | State that must persist while the launcher runs                                | Service state files             |
| `Paths.Temp`             | Working files that can be removed when a task ends                             | Extracted temporary files       |

Choose a storage scope through [Configuration](./config) for application settings. Reserve `OldSharedData` for migration. On systems where `State` and `SharedLocalData` share a directory, restrict cleanup to the cache files owned by the feature.

### How Paths Are Resolved

By default, `Data` points to the `PCL` subdirectory beside the executable. Set `PCL_DATA_DIR` to override it. Without an override, a recognized package installation or a read-only executable directory causes the launcher to use a per-user data directory.

On Linux, the per-user data, configuration, cache, and state paths follow the XDG data, config, cache, and state homes respectively. Other platforms use system special folders for shared data. Debug builds can use different directory names. Read the properties on `Paths` directly.

## Building and Comparing Paths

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

* `Files.GetFullPath` preserves rooted paths and combines relative paths with `Paths.DefaultDirectory`. The default base of `Path.GetFullPath` is the process working directory, which can differ.
* `Files.ArePathsEqual` compares full paths after trimming trailing separators. It ignores case on Windows and macOS.
* `Files.IsPathWithinDirectory(childPath, baseDirectory)` checks a directory prefix and ignores case only on Windows. It does not resolve symbolic links. Use the extraction APIs for archive entries.

## Checking Write Access

`Directories.CanWrite` and `CanWriteAsync` return a Boolean. Use `EnsureWritable` or `EnsureWritableAsync` when you need the reason for a failure. These methods attempt to write a temporary file in an existing directory. `EnsureWritableAsync` throws `DirectoryNotFoundException` if the directory is missing.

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

Use this check to give early feedback when a user picks an export directory. A later write can still fail. For a single file, handling the write exception directly is often sufficient.

## Reading and Writing Files

| Method                                            | Behavior                                                                             |
|---------------------------------------------------|--------------------------------------------------------------------------------------|
| `ReadAllTextOrEmpty`, `ReadAllTextOrEmptyAsync`   | Return an empty string on failure when given a file path.                            |
| `ReadAllBytesOrEmpty`, `ReadAllBytesOrEmptyAsync` | Return an empty array on failure.                                                    |
| `WriteFileAsync(path, text, ...)`                 | Create parent directories and overwrite by default. Accepts `append` and `encoding`. |
| `WriteFileAsync(path, bytes, ...)`                | Write or append bytes.                                                               |
| `WriteFileAsync(path, stream, ...)`               | Copy from the current stream position and return `false` on failure.                 |

::: tip
Use `File.ReadAllTextAsync(path, token)` to distinguish an empty file from a failed or canceled read. The path overload of `Files.ReadAllTextOrEmptyAsync` also catches cancellation exceptions. The stream overload of `WriteFileAsync` can return `false` on cancellation, so check its result.
:::

### Text Encoding and Appending

This example creates an export file and then appends a line. The text overload of `WriteFileAsync` overwrites using UTF-8 without a BOM by default. With `append: true`, it first opens the existing file for reading and detects its encoding if none was supplied. Appending to a missing file throws `FileNotFoundException`.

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

`ReadAllTextOrEmpty(path)` detects the encoding and skips the byte order mark. The asynchronous path overload calls `File.ReadAllTextAsync` when no encoding is supplied. Pass `encoding` explicitly when it is known. The synchronous `ReadAllTextOrEmpty(Stream)` closes the supplied stream after reading and propagates read exceptions.

## Extracting Archives and Cleaning Up

`Files.ExtractFileAsync` chooses an extractor by extension. It supports `.zip`, `.jar`, `.tar`, `.gz`, `.tgz`, and `.bz2`. The optional `progressIncrementHandler` receives the current fraction complete. Use the value directly without accumulating it.

This example extracts a [downloaded](./http) resource pack into a separate temporary directory, reads its manifest, and removes the directory.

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

For custom entry processing, open an `ExtractionDirectory` with `using` and write entries through `CreateDirectory` and `CreateFile`. `Files.GetExtractionPath` rejects paths that escape the destination or pass through symbolic links. Disposing the directory releases its handles. The caller remains responsible for removing temporary files.

`Directories.DeleteDirectory` recursively removes a directory and returns if it is missing. Handle cleanup failures separately when an exception from `finally` could hide the original extraction error.
