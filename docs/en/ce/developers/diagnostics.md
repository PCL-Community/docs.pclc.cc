---
order: 6
---

# Compiler Diagnostics

Find the `PCL` code from your build log or IDE below. If the compiler points to generated code, check the attributes and signatures in the original declaration first.

`PCL1008`, `PCL5001`, and `PCL5003` are warnings by default. All other diagnostics are errors. The `CI` configuration treats warnings as errors.

## Platform access

See [platform abstractions](./api/platform) for the services and capabilities available on each platform.

### PCL1001 — Direct process operations in UI code {#pcl1001}

In `PCL.Core.UI`, do not construct `Process`, call or reference `Process.Start`, or use `ProcessStartInfo`. Inject `IExternalCommandRunner` to run external commands. You can still inspect the current process with `Process.GetCurrentProcess()`.

### PCL1002 — Direct OS detection in business logic {#pcl1002}

In `PCL.Core` and `PCL.Launcher.Core`, avoid calls and method references to OS detection methods such as `OperatingSystem.IsWindows()` and `RuntimeInformation.IsOSPlatform(...)`. For example, check `IPlatformCapabilities.SupportsGpuPreference` to decide whether to offer a GPU preference.

### PCL1003 — Direct use of PlatformKind {#pcl1003}

Explicit references to `PlatformKind` and inferred values such as a property read assigned to `var` can both trigger this error in the two business projects. Pass only the data the operation needs, such as a list of extensions or a path comparison rule.

### PCL1004 — Invalid platform exception {#pcl1004}

An exception in `PCL.Core` applies only to the annotated member and requires a reason. For `[AllowPlatformApi]`, specify the declaring type, method name, and exact parameter types. The following declaration permits only the overload that takes one `OSPlatform`.

```cs
[AllowPlatformApi(typeof(RuntimeInformation), nameof(RuntimeInformation.IsOSPlatform),
    "Select path comparison rules for the host OS.", typeof(OSPlatform))]
```

`[AllowPlatformKind]` permits using the enum. `[AllowNativeImport]` permits declaring a native import. Neither permits calling an OS detection method.

### PCL1005 — Suppressed platform error {#pcl1005}

Remove any `SuppressMessage` or `UnconditionalSuppressMessage` targeting a platform error. Move OS operations to a platform service. If direct access is essential in the core library, declare the appropriate exception on the member.

### PCL1006 — Platform detection through OS version {#pcl1006}

In either business project, use a capability or platform service instead of branching on `Environment.OSVersion.Platform`. You can still read `Environment.OSVersion.Version` for version reporting.

### PCL1007 — Native import in business logic {#pcl1007}

Move the `DllImport` or `LibraryImport` declaration and its calls to `PCL.Platform` and expose the operation through an interface. For a low-level import that must remain in `PCL.Core`, document the reason with `[AllowNativeImport]` on that method.

### PCL1008 — Unused platform exception (warning) {#pcl1008}

Remove an exception when the member no longer uses the permitted operation. For conditional calls, apply the same compilation conditions to the exception.

### PCL1009 — Duplicate platform exception {#pcl1009}

Declare an exception for a particular overload only once per member. Combine the reasons into one declaration even if they differ.

## Configuration

The [configuration generator](./api/config) produces accessors and registration code from attributes.

### PCL2001 — Duplicate configuration key {#pcl2001}

Keys are shared across groups and storage locations. The diagnostic includes the location of the first declaration. Choose a unique key for a new setting. When renaming an existing property, keep the stored key and remove the duplicate declaration.

### PCL2002 — Empty configuration key {#pcl2002}

Specify a nonempty key for `[ConfigItem<T>]` or `[AnyConfigItem<T>]`. Whitespace alone is invalid.

### PCL2003 — Configuration value type mismatch {#pcl2003}

The attribute type argument must match the setting's value type. For `ArgConfig<T>`, use the inner type `T`.

```cs
[ConfigItem<int>("ExampleCount", 0)]
public static partial ArgConfig<int> Count { get; }
```

### PCL2004 — Missing partial declaration {#pcl2004}

Declare the property and each enclosing class as `partial`. The generator supplies the property implementation.

### PCL2005 — Cannot construct a default value {#pcl2005}

`[AnyConfigItem<T>]` uses `new T()`. Choose a concrete type with a public parameterless constructor. Use `[ConfigItem<T>]` for defaults that can be expressed as attribute arguments.

### PCL2006 — Invalid configuration event property {#pcl2006}

Apply `[RegisterConfigEvent]` to a `public static` property of type `ConfigEventRegistry` with a public getter.

## Lifecycle and dependency injection

The generator collects startup, shutdown, and injection callbacks for [lifecycle services](./api/lifecycle).

### PCL3001 — Invalid callback signature or containing type {#pcl3001}

Automatically invoked callbacks belong in a partial class annotated with `[LifecycleScope]`. Start and stop callbacks must be parameterless, non-generic methods returning `void` or `Task`. Use a non-generic `Task` for asynchronous work.

Command names and dependency identifiers must be nonblank. An identifier on `[DependencyInjectionPoint]` becomes part of a generated method name. Use hyphens to separate words, as in `rpc-property`.

### PCL3002 — Asynchronous command handler {#pcl3002}

`[LifecycleCommandHandler]` requires a synchronous `void` method. Delegate asynchronous work to a service that can track its completion.

### PCL3003 — Injection parameter mismatch {#pcl3003}

`[DependencyInjectionPoint]` receives one dependency at a time, followed by the collector attribute's constructor arguments. `[LifecycleDependencyInjection]` takes a single `ImmutableList<T>`. For example, a batch of named RPC functions requires `ImmutableList<(RpcFunction func, string name)>`. The parameter is required even when there are no registered items.

### PCL3004 — Conflicting callback attributes {#pcl3004}

Assign one lifecycle role per method. To share logic between startup and shutdown, declare separate callbacks that call a common helper.

A method can have multiple `[DependencyInjectionPoint]` attributes if their identifiers produce distinct method names. For example, `on-open` and `OnOpen` both produce the suffix `OnOpen` and therefore conflict.

### PCL3005 — Async void lifecycle callback {#pcl3005}

Return `async Task` from asynchronous start, stop, and injection methods so the lifecycle service can await completion and handle exceptions.

## Localization

The compiler checks statically known keys and format arguments against the [base dictionary](./api/localization) for `zh-CN`. Use `dotnet run --project tools/PCL.Checks -c CI` for dictionary completeness and AXAML references.

### PCL4001 — Invalid localized property {#pcl4001}

`[LocalizedProperty]` requires a public, read-only instance property in a partial class. Use a partial `string` property with only a getter.

```cs
[LocalizedProperty("Common.Action.Confirm")]
public partial string ConfirmText { get; }
```

### PCL4002 — Key missing from the base dictionary {#pcl4002}

Check spelling and case. For new text, update both `zh-CN.axaml` and `en-US.axaml`. Verify dynamically constructed keys in the UI.

### PCL4003 — Too few format arguments {#pcl4003}

The highest placeholder index plus one determines the required count. For example, `{1:N2}` needs two arguments, while repeated `{0}` needs only one. Double braces escape literal braces. Use `Lang.Template` to keep placeholders for later formatting.

```cs
var text = Lang.Text("Common.Format.DownloadCount", 1234);
var template = Lang.Template("Common.Format.DownloadCount");
```

### PCL4004 — Empty resource key {#pcl4004}

Keys passed to `Lang.Text`, `Lang.Template`, or `[LocalizedProperty]` cannot be null, empty, or whitespace-only. Handle conditional visibility before looking up the text.

## Subscriptions and asynchronous dispatch

### PCL5001 — Discarded subscription (warning) {#pcl5001}

[Event bus](./api/eventbus) subscriptions return an `IDisposable`. Use `using var` for a scoped subscription. Store longer-lived subscriptions in a field and dispose them when the subscriber shuts down. Assigning to `_` still discards the handle.

### PCL5002 — Async void delegate passed to a UI dispatcher {#pcl5002}

`InvokeAsync(Action)` cannot await an asynchronous delegate. Return a `Task` from the delegate and await the inner task as shown below.

### PCL5003 — Discarded inner task (warning) {#pcl5003}

When `T` in `InvokeAsync<T>` is `Task` or `Task<TResult>`, awaiting only the outer task discards the inner one. Use `Unwrap()` to combine both tasks. If shutdown can cause the dispatcher to skip the operation, check the result first.

```cs
var work = await dispatcher.InvokeAsync<Task>(() => SaveAsync());
if (work is not null)
    await work;
```
