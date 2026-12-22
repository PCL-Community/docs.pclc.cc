---
order: 5
---

# RPC API Reference

PCL CE uses named pipes for local interprocess communication. Use `ping` to check whether the service is ready and `activate` to request activation of the main window.

## Service Information

`RpcService` starts at the `Loaded` lifecycle stage. The pipe name combines a fixed prefix with the launcher process ID. For example, process `1234` uses `PCLCE_RPC@1234`.

If the connection fails, check that the target process is running, the service has started, the process ID in the pipe name is correct, and the client has permission to access the pipe.

## Communication Format

Each connection handles one request. Requests and responses use UTF-8. If you read raw bytes, skip the UTF-8 byte order mark (BOM) at the start of the response. The first line is the header, followed by a newline and an optional body. A single ESC character (`0x1B`) terminates the message. The examples use `\x1B` to represent this character. Write the actual control character to the stream.

Keep the newline after the header even when the body is empty. Flush the request, read the response through ESC, and close the connection. Waiting for the server to close the pipe first can block the client.

## Request Format

Separate the request type and argument with a single space.

```text
TYPE argument
```

| Field      | Description      |
|------------|------------------|
| `TYPE`     | Request type     |
| `argument` | Request argument |

### Request Types

| Type  | Description                                  |
|-------|----------------------------------------------|
| `GET` | Gets the value of the specified property     |
| `SET` | Modifies the value of the specified property |
| `REQ` | Calls the specified RPC function             |

### `GET` and `SET`

`GET` reads a registered property. `SET` writes the body to a property. Property names are case-insensitive. The current version registers no built-in properties. An unknown property returns `ERR`. Writing to a read-only property returns `FAILURE`.

### `REQ`

`REQ` calls a function. The server splits `argument` at the first space into a case-insensitive function name and an optional argument string. The string retains its original case and internal spaces. The body is passed separately.

See [`ping`](#ping) for a complete exchange.

## Response Format

The response header contains a status, a content type, and an optional name.

```text
STATUS type [name]
```

| Field    | Description            |
|----------|------------------------|
| `STATUS` | Response status        |
| `type`   | Response content type  |
| `name`   | Optional response name |

### Response Status

| Status    | Description                                                  |
|-----------|--------------------------------------------------------------|
| `SUCCESS` | The request was processed successfully                       |
| `FAILURE` | The request was processed, but the operation did not succeed |
| `ERR`     | An error occurred while processing the request               |

### Response Content Types

| Type     | Description                         |
|----------|-------------------------------------|
| `empty`  | Empty response with no body content |
| `text`   | Text content                        |
| `json`   | JSON content                        |
| `base64` | Base64-encoded content              |

For an `empty` response, ESC immediately follows the header newline.

## Functions

| Function   | Purpose                                                                                                      | Success response |
|------------|--------------------------------------------------------------------------------------------------------------|------------------|
| `ping`     | Checks whether the RPC service is ready                                                                      | `SUCCESS empty`  |
| `activate` | Requests activation of the main window, deferring the action until the window exists if necessary            | `SUCCESS empty`  |
| `cli`      | Forwards command-line arguments between launcher instances using a serialized command dictionary as the body | `SUCCESS empty`  |

### `ping`

Request

```text
REQ ping
\x1B
```

Response

```text
SUCCESS empty
\x1B
```

### `activate` and `cli`

Both functions can return before the requested action completes. A `SUCCESS empty` response confirms that the launcher accepted the request. The internal `cli` function expects a JSON representation of `Dictionary<string, CommandLine>` and returns `ERR text` for a missing body or invalid JSON.
