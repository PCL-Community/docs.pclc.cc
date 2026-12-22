---
order: 13
---

# Animations

`PCL.Core.UI.Animation.Core.AnimationService` schedules animations and updates control properties on the UI thread. `PCL.Core.UI.Animation` provides presets for opacity, size, translation, and scale. The examples use Avalonia controls.

## Fading a Control

Await `AnimationService.FadeAsync` when the next operation depends on the fade finishing. Pass the target, starting opacity, ending opacity, and base duration in milliseconds.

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

A fully transparent control can still receive pointer events. The example disables hit testing before the fade and hides the control afterward. Restore visibility, opacity, and hit testing before reusing it. Use a named animation for transitions that can reverse repeatedly.

## Animation Presets

The presets below take a relative change as `value`. To move from opacity 0.4 to 1, pass `1 - control.Opacity`, which is 0.6. The `from` and `to` arguments of `FadeAsync` are absolute values.

| Preset                                       | Effect                                                |
|----------------------------------------------|-------------------------------------------------------|
| `OpacityAnimation`                           | Change opacity, clamped to the range 0–1 for visuals. |
| `WidthAnimation`, `HeightAnimation`          | Change layout dimensions.                             |
| `TranslateXAnimation`, `TranslateYAnimation` | Translate horizontally or vertically.                 |
| `ScaleTransformAnimation`                    | Change the scale factor.                              |

These presets default to a `time` of 400 milliseconds and a `delay` of zero. `ease` selects an easing function and defaults to linear interpolation. `after` starts a new stage in a sequence.

## Combining Animations

`AnimationService.Run` accepts an `IAnimation` or a list of animations and returns immediately. For a list, the service collects each stage into a `ParallelAnimationGroup` and plays the stages in order through a `SequentialAnimationGroup`.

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

The card starts eight units below its destination. The fade and translation start together. Hit testing resumes once both have finished. An item with `after: true` starts a new group that includes subsequent items. A `delay` only postpones the individual animation.

::: tip
Canceling a sequence can skip a pending `ActionAnimation`. The code that interrupts the sequence should restore hit testing, visibility, and other properties as appropriate for the current UI state.
:::

## Naming and Canceling Animations

The animation service shares a registry of nonempty names. Starting another animation under the same name cancels the previous one. Give separate list items distinct names and reuse a name for transitions that replace each other on the same control.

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

Keep one `HoverEffect` per control. Rapid pointer changes start each transition at the current opacity. Call `Reset` when detaching or recycling the control. Use `IsAnimationRunning(name)` to check a named animation. `CancelAll` also affects named animations on other pages.

## Speed and Temporary Suspension

* `Speed` is a multiplier. `ScaleDuration` halves the duration at a speed of 2. Presets apply this scaling internally, so supply the base duration.
* At speeds of 0 or below, or 200 and above, `IsInstant` is true and `ScaleDuration` returns zero. `ResetSpeed()` clears a manual override and restores the configured speed.
* Use `using (AnimationService.SuspendControl())` to set the suspension flag during bulk initialization. Scopes can nest. Custom controls should check `IsSuspended` and apply the final state directly. The flag does not freeze all running animations.

## Removing a Control

`DisposeControl` disables hit testing and plays an exit transition. With `removeFromChildren` set to `true`, it attempts to detach the control from its parent. Otherwise it hides the control. Set `collapseHeight` to reclaim layout space during the exit. If the control is unloaded, detached from a top level, or transitions are disabled, cleanup and `callBack` can run synchronously.

Read and modify control properties on the [UI thread](./view-model). After removal, follow the control’s lifetime rules to unsubscribe from events and release resources it owns.
