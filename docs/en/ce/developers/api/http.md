---
order: 12
---

# HTTP Requests and Responses

`PCL.Core.IO.Net.NetworkService` configures HTTP clients for the launcher. The `PCL.Core.IO.Net.Http` namespace provides request builders and extension methods for setting headers, sending requests, and reading responses.

## Fetching a Version Manifest

The example uses the default client to fetch JSON from an absolute manifest URL. It returns a result only after checking the HTTP status and verifying that the manifest contains an array of versions.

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

`HttpRequest.GetStringAsync(url)` and `GetJsonAsync<T>(url)` read the body and dispose of the response. Both read the body regardless of the status code. Use the longer form above to handle error responses, inspect headers, or pass a cancellation token.

## Choosing a Client

`NetworkService` creates its client factory during the `Loading` phase of the [application lifecycle](./lifecycle). Calling `GetClient` before initialization throws `InvalidOperationException`. The default handler uses the launcher’s proxy settings, supports automatic decompression, redirects, and optional DNS over HTTPS, and disables cookie storage.

| `NetworkService` constant              | Purpose                                                           |
|----------------------------------------|-------------------------------------------------------------------|
| `Default`                              | General requests. Used by `SendAsync` when no client is supplied. |
| `MojangPistonMeta`, `MojangSession`    | Version metadata and session services.                            |
| `MicrosoftEntraId`, `MinecraftService` | Microsoft authentication and Minecraft services.                  |
| `ModrinthApi`, `CurseForgeApi`         | APIs for the respective content platforms.                        |
| `Cache`                                | Requests handled by `HttpCacheHandler`.                           |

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

Named clients can set a base address and service-specific headers. Use each client only with its intended service, particularly when its headers include an API key. Direct calls to `HttpClient` bypass the retries and logging provided by `HttpSenderExtension.SendAsync`.

## Building a Request

`HttpRequest.Create` builds a GET request. Use `CreateHead`, `CreatePost`, `CreatePut`, or `CreateDelete` for the other verbs. All return an `HttpRequestMessage` that supports the following extension methods.

| Method                                  | Purpose                                               |
|-----------------------------------------|-------------------------------------------------------|
| `WithHeader`, `WithHeaders`             | Set one or more request headers.                      |
| `WithAuthentication`, `WithBearerToken` | Supply authentication credentials.                    |
| `WithJsonContent`                       | Serialize an object as `application/json` by default. |
| `WithFormContent`                       | Submit form data, optionally as key-value pairs.      |
| `WithContent`, `WithBinaryContent`      | Set text, `HttpContent`, or binary data.              |

### Submitting a Non-Idempotent Request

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

A server can complete a write even if the client never receives the response. Disable retries if submitting twice would create duplicate records, or use the server’s idempotency mechanism. The `HttpRequest.PostJsonAsync` shortcut returns a response that the caller must dispose of.

## Send Options and Retries

| Parameter              | Default               | Description                                                   |
|------------------------|-----------------------|---------------------------------------------------------------|
| `httpClient`           | `null`                | Use the default client or supply a named client.              |
| `addMetedata`          | `true`                | Add launcher-specific `User-Agent` and `Referer` headers.     |
| `enableLogging`        | `true`                | Log the URL, method, request ID, and status.                  |
| `httpCompletionOption` | `ResponseContentRead` | Buffer the body or select `ResponseHeadersRead` to stream it. |
| `retryTimes`           | `3`                   | Maximum retries after the initial attempt.                    |
| `cancellationToken`    | `default`             | Cancel the request and retry delays.                          |

The default policy handles `HttpRequestException` during transmission. The first three retries wait 1, 2, and 4 seconds. Receiving a 404 or 503 completes the send operation. An exception subsequently thrown by `EnsureSuccessStatusCode` falls outside the retry policy.

### Streaming a Download with a Timeout

This example copies the response to a writable stream supplied by the caller. The request and the copy share a 30-second deadline. The caller owns the destination stream and should discard partial output on failure.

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

With `ResponseHeadersRead`, the send method can return as soon as the headers arrive. Its retry policy does not cover read failures during the copy. To retry, create a fresh request and reset the destination to the appropriate position.

## Reading Responses and Handling Failures

* `AsStringAsync` and `AsByteArrayAsync` read the full body. For large files, use `ResponseHeadersRead` with `AsStreamAsync` and finish copying before disposing of the response.
* `AsJsonAsync<T>` uses `JsonCompat.SerializerOptions` by default and wraps a deserialization `JsonException` in `InvalidDataException`. Check the result for null and validate required fields.
* `TryGetFirstHeaderValue` searches response and content headers. Inspect `StatusCode` before throwing if different statuses require different actions. `EnsureSuccessStatusCodeWithContentAsync` includes the body in its exception message. Avoid logging it for sensitive responses such as authentication results.

The `SendAsync` extension disposes of the original request. The caller owns the response. To limit the duration of the whole operation, create a linked `CancellationTokenSource`, call `CancelAfter`, and pass its token to both the send and read methods.

::: tip
`AsStringAsync`, `AsStreamAsync`, and `AsByteArrayAsync` convert cancellation exceptions caught during reads to `TimeoutException`. Check `IsCancellationRequested` on the caller’s token to distinguish user cancellation from a timeout.
:::
