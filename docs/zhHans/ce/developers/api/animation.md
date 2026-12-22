---
order: 13
---

# 动画系统

`PCL.Core.UI.Animation.Core.AnimationService` 负责在界面线程上调度动画并更新控件属性。`PCL.Core.UI.Animation` 提供透明度、尺寸、位移、缩放等常用动画。本文以 Avalonia 控件为例，介绍如何播放、组合和取消动画。

## 淡入与淡出

需要在过渡结束后继续执行时，可等待 `AnimationService.FadeAsync`。参数依次为目标控件、起始透明度、结束透明度和基准时长，时长以毫秒为单位。

```cs
using Avalonia.Controls;
using PCL.Core.UI.Animation.Core;

public static class PanelTransition
{
    public static async Task HideAsync(Control panel)
    {
        panel.IsHitTestVisible = false;
        await AnimationService.FadeAsync(panel, panel.Opacity, 0, 160);
        panel.IsVisible = false;
    }
}
```

透明度为 0 的控件仍可能响应指针事件。示例先关闭命中测试，淡出完成后再隐藏控件。复用该控件时，应恢复可见性、透明度和命中测试。频繁反向切换的场景更适合使用下文的命名动画。

## 动画预设

以下预设的 `value` 表示相对变化量。若控件当前透明度为 0.4，目标为 1，应传入 `1 - control.Opacity`，即 0.6。`FadeAsync` 的 `from` 和 `to` 则是绝对值。

| 预设                                         | 作用                                     |
|----------------------------------------------|------------------------------------------|
| `OpacityAnimation`                           | 改变透明度，控件的结果限制在 0 到 1 之间 |
| `WidthAnimation`、`HeightAnimation`          | 改变控件的布局尺寸                       |
| `TranslateXAnimation`、`TranslateYAnimation` | 沿水平或垂直方向平移                     |
| `ScaleTransformAnimation`                    | 改变缩放比例                             |

这些预设的 `time` 默认为 400 毫秒，`delay` 默认为 0。`ease` 控制缓动曲线，省略时使用线性缓动。`after` 用于划分播放阶段。

## 组合动画

`AnimationService.Run` 接受单个 `IAnimation` 或包含多个动画的列表，调用后立即返回。传入列表时，服务将同一阶段的动画放入 `ParallelAnimationGroup`，再通过 `SequentialAnimationGroup` 按顺序播放各阶段。

```cs
using Avalonia.Controls;
using PCL.Core.UI.Animation;
using PCL.Core.UI.Animation.Core;

public static class CardEntrance
{
    public static void Show(Control card, string name)
    {
        card.IsVisible = true;
        card.IsHitTestVisible = false;
        card.Opacity = 0;
        AnimationService.Run(
            new IAnimation[]
            {
                new OpacityAnimation(card, 1, time: 180),
                new TranslateYAnimation(card, -8, time: 220),
                new ActionAnimation(() => card.IsHitTestVisible = true, after: true)
            },
            name);
    }
}
```

示例假定卡片初始位置比目标位置低 8 个单位。淡入和平移同时开始，两者都完成后才恢复命中测试。`after: true` 会让该项及其后续项进入下一组。`delay` 只推迟当前动画的开始时间。

::: tip
若动画被取消，尚未执行的 `ActionAnimation` 可能不会运行。负责中断动画的代码应根据当前界面状态恢复命中测试、可见性等属性。
:::

## 命名与取消

非空名称在动画服务内共享。启动同名动画会取消原有动画。列表中的每个控件应有独立名称，同一控件上互相替代的动画则应复用名称。

```cs
using Avalonia.Controls;
using PCL.Core.UI.Animation;
using PCL.Core.UI.Animation.Core;

public sealed class HoverEffect(Control target)
{
    private readonly string _name = $"Hover.{Guid.NewGuid():N}";

    public void SetHovered(bool hovered)
    {
        AnimationService.CancelAnimationByName(_name);
        var opacity = hovered ? 1d : 0.65d;
        if (AnimationService.IsInstant || AnimationService.IsSuspended)
        {
            target.Opacity = opacity;
            return;
        }

        AnimationService.Run(
            new OpacityAnimation(target, opacity - target.Opacity, time: 120),
            _name);
    }

    public void Reset()
    {
        AnimationService.CancelAnimationByName(_name);
        target.Opacity = 0.65d;
    }
}
```

每个控件保留一个 `HoverEffect` 实例。指针快速移入、移出时，下一次过渡从当前透明度开始。控件离开可视树或被复用时调用 `Reset`。`IsAnimationRunning(name)` 可用于检查命名动画是否仍在运行。`CancelAll` 会影响其他页面的命名动画。

## 速度与临时停用

* `Speed` 为速度倍率。`ScaleDuration` 按倍率换算时长，速度为 2 时实际时长减半。预设会自行换算，传入基准时长即可。
* `Speed` 小于等于 0 或大于等于 200 时，`IsInstant` 为 `true`，`ScaleDuration` 返回零。`ResetSpeed()` 清除手动指定的倍率，恢复使用配置。
* `using (AnimationService.SuspendControl())` 可在批量初始化期间设置暂停标志，支持嵌套。自定义控件应主动检查 `IsSuspended`，直接设置最终状态。该标志不会自动暂停所有正在播放的动画。

## 移除控件

`DisposeControl` 会关闭命中测试并播放退出动画。`removeFromChildren` 为 `true` 时会尝试从父容器移除控件，否则隐藏控件。设置 `collapseHeight` 可在退出时收起占用的高度。控件未加载、未连接到顶层窗口或过渡已停用时，移除或隐藏操作和 `callBack` 可能同步执行。

在[界面线程](./view-model)上读取和修改控件属性。移除控件后，仍需按该控件的生命周期取消事件订阅并释放自身持有的资源。
