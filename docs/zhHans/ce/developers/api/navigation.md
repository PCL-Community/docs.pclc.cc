---
order: 16
---

# 页面导航

`PCL.Launcher` 的 `PCL.Navigation` 命名空间提供页面定位、参数传递和返回历史等功能。现有页面和 ViewModel 通过 `INavigationService` 发起导航。启动器窗口通过 `PageRouter` 管理页面宿主、左右两栏及转场。

## 打开页面

使用 `PageIds` 和 `SubPageIds` 中定义的标识构造 `PageLocation`。子页面标识包含所属页面。没有子页面时，第二个参数传入 `null`。

```cs
using PCL.Navigation;

public sealed class SettingsLinks(INavigationService navigation)
{
    public bool IsJavaPage =>
        navigation.Current == new PageLocation(PageIds.Setup, SubPageIds.SetupJava);

    public void OpenJava() =>
        navigation.GoTo(new PageLocation(PageIds.Setup, SubPageIds.SetupJava));

    public void OpenTasks() =>
        navigation.GoTo(new PageLocation(PageIds.TaskManager, null));

    public void Return() => navigation.GoBack();
}
```

页面构造时可以传入 `NavigationService.Instance`。使用构造函数接收 `INavigationService` 后，测试可以记录导航请求，无需创建窗口。该接口位于启动器项目中。为 `PCL.Core.UI` 编写可复用控件时，可通过命令或事件将导航意图交给宿主处理。

## 位置、路由与参数

| 类型            | 内容                             | 用途                                   |
|-----------------|----------------------------------|----------------------------------------|
| `PageId`        | 稳定的页面标识                   | 定位页面宿主                           |
| `SubPageId`     | 父页面和子页面标识               | 选择宿主中的具体页面                   |
| `PageLocation`  | `Page`、`SubPage`                | 判断是否位于同一页面                   |
| `PageParameter` | 目标页面接受的上下文             | 传递实例、资源详情、帮助内容等数据     |
| `PageRoute`     | 位置、可选参数和 `TitleOverride` | 保存完整导航请求，供路由和返回历史使用 |

`PageRoute.IsSameLocation` 只比较页面和子页面。两次请求即使位置相同，也可能携带不同参数。`PageRouter` 会忽略与当前完整路由相同的重复请求。需要刷新当前页面时应调用页面自身的刷新操作。

### 从列表打开帮助详情

`PageParameter` 是联合类型，支持 `McInstance`、`Comp.CompProject`、`CompDetailParameter`、`CompSearchContext`、`PageHelpDetail.HelpContent`、`JsonObject` 和 `string`。具体可用的类型取决于目标页面。

```cs
using PCL.Navigation;
using PCL.Views.Pages;

public sealed class HelpLinks(INavigationService navigation)
{
    private static readonly PageLocation Detail = new(PageIds.HelpDetail, null);

    public void OpenFile(string path)
    {
        if (!File.Exists(path)) throw new FileNotFoundException(null, path);
        navigation.GoTo(Detail, path);
    }

    public void OpenArticle(PageHelpDetail.HelpContent content) =>
        navigation.GoTo(Detail, content);

    public void BackToList() => navigation.GoBack();
}
```

`PageHelpDetail.OnNavigatedTo` 收到 `HelpContent` 时直接显示内容，收到已有文件的路径时异步读取。两次请求都指向 `HelpDetail`。只读取 `INavigationService.Current` 无法区分正在显示哪篇文章，应在页面入口处理参数。

## 返回历史与主入口

`PageNavigationStateMachine` 分别保存二级页面的返回历史和每个主入口最近访问的路由。默认情况下，若宿主的 `IPageHost.Tab` 为空，路由会将该页面视为二级页面。

* 进入二级页面时，路由会保存先前位置。在同一页面内切换子页且参数未变时，不会新增返回记录。
* 目标已经在返回栈中时，路由会移除该目标及其之后的记录，避免反复在相同页面间跳转。
* 进入主页面时会清空二级页面的返回栈。按 `MainTab` 导航时优先恢复该入口上次访问的位置。
* `PageRouter.CanGoBack` 表示是否还有历史记录。历史为空时，`GoBack()` 会请求打开启动页。若希望此时停留在当前页，先检查该属性。

## 页面生命周期与缓存

`PageRegistry` 按 `PageId` 创建并缓存 `IPageHost`。具体页面的复用方式由宿主决定。例如，`PageSetupHost` 按 `SubPageId` 缓存右侧控件，`HelpDetailHost` 则复用同一个详情页显示不同内容。

| 时机                                 | 建议操作                                 |
|--------------------------------------|------------------------------------------|
| 构造函数                             | 初始化控件、设置 `DataContext`、接收依赖 |
| `IPageView.OnNavigatedTo(parameter)` | 解析本次参数，加载对应内容，恢复页面订阅 |
| `IPageView.OnNavigatedFrom()`        | 取消仅对本次访问有效的请求，解除订阅     |

::: tip
`INavigationService.Navigated` 传递新位置。`PageRouter.RefreshState()` 更新标题等状态时也会触发该事件。发生[转场动画](./animation)时，收到事件后页面可能尚未进入。依赖控件已挂载的操作应放在相应的页面或控件生命周期回调中。
:::

## 注册页面

现有页面目录按功能划分为多个 `IPageModule`。在已有模块中添加子页面时，可以参考 `SetupPageModule`。

1. 在 `SubPageIds` 中声明标识并指定正确的父页面。新增顶级页面时还需声明 `PageId` 和宿主工厂。
2. 通过 `PageDescriptorFactory.Sub` 指定标题资源键、图标、分组、顺序和控件工厂。可用 `visible` 控制可见性。标题资源的维护方式见[国际化与本地化](./localization)。
3. 将描述加入父页面的子页面列表。若创建独立模块，将其加入 `PageCatalog` 的模块集合。需要主入口时还需提供 `MainTabDescriptor`。
4. 检查 `PageCatalogBuilder.Build` 的校验结果。页面标识必须唯一，子页面必须属于当前父页面，引用的分组必须存在。有子页面时必须指定有效的默认子页面。不同主入口不能共用一个默认页面。

### 子页面描述示例

以下方法演示 `SetupPageModule` 中 Java 设置页的注册方式。`game` 是该模块已有的分组键。重复注册相同的 `SetupJava` 标识会导致目录校验失败。

```cs
using Microsoft.Extensions.DependencyInjection;
using PCL.Core.App;
using PCL.Navigation;
using PCL.Views.Pages.Setup;

public static class JavaPageRegistration
{
    public static SubPageDescriptor Describe() =>
        PageDescriptorFactory.Sub(
            PageIds.Setup,
            SubPageIds.SetupJava,
            "Setup.Left.Item.Java",
            "lucide/coffee",
            "game",
            1,
            (services, _) => ActivatorUtilities.CreateInstance<PageSetupJava>(services),
            visible: () => !Config.Preference.Hide.SetupJava,
            refresh: true);
}
```

`PageViewFactory` 在宿主需要页面实例时调用控件工厂。`visible` 可以读取当前配置，`refresh` 指示该子页面支持刷新。需要根据本次请求构造内容时，可使用工厂的第二个参数 `PageRoute`，并考虑宿主复用控件的情况。

## 导航未生效时的检查方法

在[界面线程](./view-model)上发起导航。窗口尚未挂载页面宿主或正在处理其他导航请求时，路由可能忽略当前请求。子页面与父页面不匹配时会抛出 `ArgumentException`。
