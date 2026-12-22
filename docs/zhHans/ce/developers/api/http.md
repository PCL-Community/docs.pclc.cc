---
order: 12
---

# HTTP 请求与响应处理

`PCL.Core.IO.Net.NetworkService` 统一配置 HTTP 客户端。`PCL.Core.IO.Net.Http` 提供创建请求、设置请求头、发送请求及读取响应的扩展方法。

## 获取版本清单

下面的示例使用默认客户端获取 JSON 数据。调用方传入完整的清单地址和取消令牌。只有在 HTTP 状态码表示成功且清单包含版本数组时，方法才返回结果。

```cs
using System.Text.Json;
using PCL.Core.IO.Net.Http;

public static class VersionCatalog
{
    public static async Task<JsonElement> FetchAsync(string url, CancellationToken token)
    {
        using var response = await HttpRequest.Create(url)
            .WithHeader("Accept", "application/json")
            .SendAsync(cancellationToken: token);

        response.EnsureSuccessStatusCode();
        var root = await response.AsJsonAsync<JsonElement>(cancellationToken: token);
        if (root.ValueKind != JsonValueKind.Object ||
            !root.TryGetProperty("versions", out var versions) ||
            versions.ValueKind != JsonValueKind.Array)
            throw new InvalidDataException("Missing versions array");

        return versions;
    }
}
```

`HttpRequest.GetStringAsync(url)` 和 `GetJsonAsync<T>(url)` 会自行释放响应并返回正文。两者直接读取内容，未检查 HTTP 状态码。需要处理错误响应、读取响应头或传递取消令牌时，使用上面的写法。

## 选择客户端

`NetworkService` 在[生命周期](./lifecycle)的 `Loading` 阶段创建客户端工厂。在初始化完成前调用 `GetClient` 会抛出 `InvalidOperationException`。默认处理程序使用启动器的代理设置，支持自动解压、重定向和可选的 DNS over HTTPS，默认不保存 Cookie。

| `NetworkService` 常量                  | 用途                                           |
|----------------------------------------|------------------------------------------------|
| `Default`                              | 通用 HTTP 请求，`SendAsync` 未指定客户端时使用 |
| `MojangPistonMeta`、`MojangSession`    | 版本元数据和会话服务                           |
| `MicrosoftEntraId`、`MinecraftService` | Microsoft 身份认证和 Minecraft 服务            |
| `ModrinthApi`、`CurseForgeApi`         | 对应资源平台的 API                             |
| `Cache`                                | 通过 `HttpCacheHandler` 处理请求               |

```cs
using PCL.Core.IO.Net;

public static class MojangCatalog
{
    public static async Task<string> ReadAsync(CancellationToken token)
    {
        using var client = NetworkService.GetClient(NetworkService.MojangPistonMeta);
        return await client.GetStringAsync("/mc/game/version_manifest_v2.json", token);
    }
}
```

命名客户端可以设置基地址和专用请求头。请将每个客户端用于对应的服务，以免向其他服务器发送 API 密钥。直接调用 `HttpClient` 的方法时，`HttpSenderExtension.SendAsync` 提供的重试和日志设置不会生效。

## 构造请求

`HttpRequest.Create` 创建 GET 请求。其他方法分别为 `CreateHead`、`CreatePost`、`CreatePut` 和 `CreateDelete`。这些方法返回 `HttpRequestMessage`，可以继续调用扩展方法。

| 方法                                    | 用途                                    |
|-----------------------------------------|-----------------------------------------|
| `WithHeader`、`WithHeaders`             | 设置单个或多个请求头                    |
| `WithAuthentication`、`WithBearerToken` | 指定认证方案和凭据                      |
| `WithJsonContent`                       | 序列化对象，默认使用 `application/json` |
| `WithFormContent`                       | 提交表单，可传入键值对                  |
| `WithContent`、`WithBinaryContent`      | 设置文本、`HttpContent` 或二进制内容    |

### 提交无法安全重复执行的请求

```cs
using PCL.Core.IO.Net.Http;

public static class Submission
{
    public static async Task SubmitAsync<T>(string url, T data, CancellationToken token)
    {
        using var response = await HttpRequest.CreatePost(url)
            .WithJsonContent(data)
            .SendAsync(retryTimes: 0, enableLogging: false, cancellationToken: token);
        response.EnsureSuccessStatusCode();
    }
}
```

服务器可能已完成写入，客户端却未收到响应。若重复提交会产生额外记录，应关闭自动重试，或采用服务端提供的幂等机制。简写方法 `HttpRequest.PostJsonAsync` 返回响应对象，调用方需要释放它。

## 发送选项与重试

| 参数                   | 默认值                | 说明                                       |
|------------------------|-----------------------|--------------------------------------------|
| `httpClient`           | `null`                | 使用默认客户端，也可传入命名客户端         |
| `addMetedata`          | `true`                | 添加启动器的 `User-Agent` 和 `Referer`     |
| `enableLogging`        | `true`                | 记录请求地址、方法、请求编号和状态等信息   |
| `httpCompletionOption` | `ResponseContentRead` | 等待正文读完，可改为 `ResponseHeadersRead` |
| `retryTimes`           | `3`                   | 首次尝试之外允许的重试次数                 |
| `cancellationToken`    | `default`             | 取消请求及重试等待                         |

默认策略只在发送阶段捕获 `HttpRequestException`，前三次重试分别等待 1、2、4 秒。收到 404 或 503 等响应时，发送操作已经完成。随后调用 `EnsureSuccessStatusCode` 抛出的异常在重试范围之外。

### 流式下载与超时

以下示例将响应复制到调用方提供的可写流中。请求和复制共用 30 秒的时间限制。调用方负责关闭目标流，并在下载失败时清理未写完的内容。

```cs
using System.Net.Http;
using PCL.Core.IO.Net.Http;

public static class ResourceDownload
{
    public static async Task CopyAsync(string url, Stream destination, CancellationToken token)
    {
        using var deadline = CancellationTokenSource.CreateLinkedTokenSource(token);
        deadline.CancelAfter(TimeSpan.FromSeconds(30));
        using var response = await HttpRequest.Create(url).SendAsync(
            httpCompletionOption: HttpCompletionOption.ResponseHeadersRead,
            cancellationToken: deadline.Token);
        response.EnsureSuccessStatusCode();
        await using var source = await response.AsStreamAsync(deadline.Token);
        await source.CopyToAsync(destination, deadline.Token);
    }
}
```

`ResponseHeadersRead` 使发送方法在收到响应头后即可返回。复制过程中发生的读取错误不在发送方法的重试范围内。若要重新下载，应重新创建请求，并从目标流的正确位置开始写入。

## 读取响应与处理错误

* `AsStringAsync` 和 `AsByteArrayAsync` 读取全部正文。大文件可使用 `ResponseHeadersRead` 和 `AsStreamAsync`，在释放响应前完成复制。
* `AsJsonAsync<T>` 默认使用 `JsonCompat.SerializerOptions`。反序列化引发的 `JsonException` 会包装为 `InvalidDataException`。还应检查返回值是否为空以及必需字段是否齐全。
* `TryGetFirstHeaderValue` 可以查询响应头和内容头。需要区分状态码时，先读取 `StatusCode`。`EnsureSuccessStatusCodeWithContentAsync` 的异常消息包含响应正文，处理认证等敏感数据时应避免直接记录。

`SendAsync` 扩展方法负责释放原始请求，调用方负责释放响应。需要限制整个操作的耗时时，可创建关联的 `CancellationTokenSource`，调用 `CancelAfter` 并将令牌传入发送和读取方法。

::: tip
`AsStringAsync`、`AsStreamAsync` 和 `AsByteArrayAsync` 会将读取阶段捕获的取消异常转换为 `TimeoutException`。区分用户取消和超时时，还需检查调用方令牌的 `IsCancellationRequested`。
:::
