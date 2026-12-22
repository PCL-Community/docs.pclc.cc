---
order: 6
---

# 编译诊断

在构建日志或 IDE 的问题列表中找到 `PCL` 开头的编号，即可在本页查阅对应的原因和修复方法。若错误出现在生成的代码中，请先检查原始声明上的特性和方法签名。

`PCL1008`、`PCL5001` 和 `PCL5003` 默认为警告，其余诊断均为错误。使用 `CI` 配置构建时，警告也会导致构建失败。

## 平台访问

[跨平台抽象](./api/platform)介绍了各平台提供的服务和能力。处理平台差异时，优先使用已有接口。

### PCL1001　界面层直接操作进程 {#pcl1001}

`PCL.Core.UI` 中禁止创建 `Process`、调用或引用 `Process.Start`，也不能直接使用 `ProcessStartInfo`。执行外部命令请注入 `IExternalCommandRunner`。读取当前进程信息可以使用 `Process.GetCurrentProcess()`。

### PCL1002　业务代码直接检测操作系统 {#pcl1002}

`PCL.Core` 和 `PCL.Launcher.Core` 不得直接调用或引用 `OperatingSystem.IsWindows()` 等系统检测方法或 `RuntimeInformation.IsOSPlatform(...)`。例如，判断能否设置独立显卡偏好时，应读取 `IPlatformCapabilities.SupportsGpuPreference`。

### PCL1003　业务代码直接使用 PlatformKind {#pcl1003}

在两个业务项目中，显式使用 `PlatformKind` 或通过 `var` 读取返回该枚举的属性都可能触发此错误。只传入业务所需的值，例如文件扩展名列表或路径比较规则。

### PCL1004　平台访问例外无效 {#pcl1004}

`PCL.Core` 中的例外只对标注的成员生效。必须说明原因。`[AllowPlatformApi]` 还要准确指定声明类型、方法名和各参数类型。以下声明仅允许调用接收一个 `OSPlatform` 参数的重载。

```cs
[AllowPlatformApi(typeof(RuntimeInformation), nameof(RuntimeInformation.IsOSPlatform),
    "按宿主系统选择路径比较规则。", typeof(OSPlatform))]
```

`[AllowPlatformKind]` 允许使用平台枚举，`[AllowNativeImport]` 允许声明原生接口。两者都不授予直接调用系统检测方法的权限。

### PCL1005　直接抑制平台访问错误 {#pcl1005}

删除针对平台访问错误的 `SuppressMessage` 或 `UnconditionalSuppressMessage`。将系统操作移至对应的平台服务。仅在核心库必须直接访问平台时，使用与操作匹配的成员级例外。

### PCL1006　通过系统版本判断平台 {#pcl1006}

在两个业务项目中，不要通过 `Environment.OSVersion.Platform` 选择平台分支。改用能力标志或平台服务。记录版本号时仍可读取 `Environment.OSVersion.Version`。

### PCL1007　业务层声明原生接口 {#pcl1007}

将 `DllImport` 或 `LibraryImport` 声明及调用移至 `PCL.Platform`，由业务代码通过接口访问。若底层实现必须留在 `PCL.Core`，在对应的外部方法上用 `[AllowNativeImport]` 说明原因。

### PCL1008　未使用的平台访问例外（警告） {#pcl1008}

成员不再执行获准的操作时，删除对应特性。如果该调用只在某些构建配置下生效，请让例外声明与调用使用相同的编译条件。

### PCL1009　平台访问例外重复 {#pcl1009}

同一成员对同一个方法重载只需声明一次例外。理由不同的重复声明也会触发此错误。请合并理由，保留一条声明。

## 应用配置

[配置生成器](./api/config)根据配置特性生成访问器和注册代码。

### PCL2001　配置键重复 {#pcl2001}

不同配置组和存储位置共用同一套键名。诊断同时给出首次声明的位置。新增配置项应使用唯一键名。若只是重命名已有属性，请保留原键名并移除重复声明。

### PCL2002　配置键为空 {#pcl2002}

为 `[ConfigItem<T>]` 或 `[AnyConfigItem<T>]` 指定非空键名。仅包含空白字符的键名无效。

### PCL2003　配置值类型不一致 {#pcl2003}

特性的泛型参数必须与配置值类型一致。对于 `ArgConfig<T>`，应使用内部的值类型 `T`。

```cs
[ConfigItem<int>("ExampleCount", 0)]
public static partial ArgConfig<int> Count { get; }
```

### PCL2004　配置声明缺少 partial {#pcl2004}

配置属性、所属类及外层类都要声明为 `partial`。属性的实现由源生成器提供。

### PCL2005　无法构造配置默认值 {#pcl2005}

`[AnyConfigItem<T>]` 通过 `new T()` 创建默认值。请选择可实例化且具有公共无参构造函数的类型。能直接写入特性的默认值可用 `[ConfigItem<T>]` 指定。

### PCL2006　配置事件声明无效 {#pcl2006}

`[RegisterConfigEvent]` 应标注在类型为 `ConfigEventRegistry` 的 `public static` 属性上，且其 getter 必须公开。

## 生命周期与依赖注入

[生命周期服务](./api/lifecycle)的启动、停止和依赖注入入口由源生成器收集。

### PCL3001　回调签名或所属类型无效 {#pcl3001}

自动执行的回调应位于标有 `[LifecycleScope]` 的分部类中。启动和停止方法必须无参数、非泛型，返回 `void` 或 `Task`。异步方法应返回普通的 `Task`，避免返回 `Task<T>`。

命令名和依赖标识符不能为空。`[DependencyInjectionPoint]` 的标识符会转换为方法名的一部分。建议用连字符分隔单词，例如 `rpc-property`。

### PCL3002　命令处理器使用异步签名 {#pcl3002}

`[LifecycleCommandHandler]` 要求同步的 `void` 方法。若命令需要执行异步操作，应将任务交给能跟踪其执行结果的服务。

### PCL3003　注入参数不匹配 {#pcl3003}

`[DependencyInjectionPoint]` 逐项接收依赖。首个参数表示依赖，后续参数与收集器特性的构造参数对应。`[LifecycleDependencyInjection]` 一次接收一个 `ImmutableList<T>`。例如，批量接收带名称的 RPC 函数时，参数类型为 `ImmutableList<(RpcFunction func, string name)>`。集合允许为空，方法仍须声明接收参数。

### PCL3004　回调特性冲突 {#pcl3004}

一个方法只能承担一种生命周期回调职责。若启动和停止阶段需要共用逻辑，请分别声明两个回调，再调用同一个辅助方法。

同一方法可以标注多个 `[DependencyInjectionPoint]`，前提是各标识符生成的方法名互不重复。比如 `on-open` 和 `OnOpen` 都会生成后缀 `OnOpen`，两者不能同时使用。

### PCL3005　生命周期回调返回 async void {#pcl3005}

将异步启动、停止或注入方法改为 `async Task`，让生命周期服务能够等待操作完成并处理异常。

## 本地化

编译器根据 [`zh-CN` 基础字典](./api/localization)检查静态可确定的资源键和格式参数。字典完整性和 AXAML 引用由 `dotnet run --project tools/PCL.Checks -c CI` 检查。

### PCL4001　本地化属性声明无效 {#pcl4001}

`[LocalizedProperty]` 需要分部类中的公共只读实例属性。属性类型为 `string`，只声明 getter。

```cs
[LocalizedProperty("Common.Action.Confirm")]
public partial string ConfirmText { get; }
```

### PCL4002　基础字典中缺少资源键 {#pcl4002}

检查键名的拼写与大小写。若确需新增文本，请同步更新 `zh-CN.axaml` 和 `en-US.axaml`。运行时拼接的键还需在对应界面验证。

### PCL4003　格式参数不足 {#pcl4003}

所需参数个数等于最大占位符编号加一。例如，`{1:N2}` 至少需要两个参数，重复的 `{0}` 只需一个。双花括号表示字面量。若调用方稍后才填入参数，请使用 `Lang.Template` 保留占位符。

```cs
var text = Lang.Text("Common.Format.DownloadCount", 1234);
var template = Lang.Template("Common.Format.DownloadCount");
```

### PCL4004　资源键为空 {#pcl4004}

`Lang.Text`、`Lang.Template` 和 `[LocalizedProperty]` 的键不能是 `null`、空字符串或空白字符串。需要隐藏文本时，请在调用前处理显示条件。

## 订阅与异步调度

### PCL5001　丢弃事件订阅（警告） {#pcl5001}

[事件总线](./api/eventbus)的 `Subscribe` 返回用于取消订阅的 `IDisposable`。短期订阅可使用 `using var`，长期订阅应保存在字段中，并在订阅方退出时释放。赋给 `_` 仍会丢弃订阅对象。

### PCL5002　向 UI 调度器传递 async void 委托 {#pcl5002}

`InvokeAsync(Action)` 无法等待异步委托完成。让委托返回 `Task`，并按下一条说明等待内部任务。

### PCL5003　丢弃内部任务（警告） {#pcl5003}

当 `InvokeAsync<T>` 的 `T` 为 `Task` 或 `Task<TResult>` 时，只等待外层任务会丢失内部任务。可用 `Unwrap()` 合并两层任务。若调度器在应用退出时可能跳过操作，应先检查返回值。

```cs
var work = await dispatcher.InvokeAsync<Task>(() => SaveAsync());
if (work is not null)
    await work;
```
