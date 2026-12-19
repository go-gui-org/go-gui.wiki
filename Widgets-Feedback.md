# Feedback Widgets

Feedback widgets communicate status, progress, and transient information to the
user.

---

## ProgressBar

`gui.ProgressBar(gui.ProgressBarCfg{...})` renders a horizontal progress bar. It
supports both determinate (percentage-based) and indeterminate (animated) modes.

```go
// Determinate
gui.ProgressBar(gui.ProgressBarCfg{
    ID:       "upload",
    Percent:  app.UploadProgress, // 0.0–1.0
    TextShow: true,
    Sizing:   gui.FillFit,
})

// Indeterminate — animated "loading" state
gui.ProgressBar(gui.ProgressBarCfg{
    ID:         "loading",
    Indefinite: true,
    Sizing:     gui.FillFit,
})
```

`TextShow` adds a "NN%" readout after the bar (below it when `Vertical`); it is
off by default and not drawn when `Indefinite`. `Text` is not drawn: it is the
accessible label. `Percent` is clamped to 0–1 and jumps to a new value without
animation. An `Indefinite` bar starts its animation when it first shows, so use
another `ID` to switch between modes.

---

## Pulsar

`gui.Pulsar(gui.PulsarCfg{...}, w)` swaps between two texts, such as icon
glyphs, on the blink clock of the input cursor. The swap is at once, with no
fade. All pulsars in a window blink together. It is a lightweight way to show
ongoing activity without a full progress bar.

```go
gui.Row(gui.ContainerCfg{
    Sizing:  gui.FillFit,
    Padding: gui.NoPadding,
    Spacing: gui.SpacingSmall,
    VAlign:  gui.VAlignMiddle,
    Content: []gui.View{
        gui.Text(gui.TextCfg{Text: "Processing", TextStyle: t.TextStyleBody}),
        gui.Pulsar(gui.PulsarCfg{
            Text1:     gui.IconSmile,
            Text2:     gui.IconSmileAlt,
            TextStyle: gui.CurrentTheme().TextStyleIconMedium,
        }, w),
    },
})
```

Note the `w` argument — Pulsar needs access to the animation subsystem.

---

## Toast

`w.Toast(gui.ToastCfg{...})` queues a transient notification that appears at the
bottom of the window and dismisses automatically after a timeout.

```go
gui.Button(gui.ButtonCfg{
    Content: []gui.View{
        gui.Text(gui.TextCfg{Text: "Save"}),
    },
    OnClick: func(ctx gui.EventCtx) {
        saveData(ctx.Window)
        ctx.Window.Toast(gui.ToastCfg{
            Title:    "Saved",
            Body:     "Your changes were saved successfully.",
            Duration: 3 * time.Second,
        })
        ctx.Consume()
    },
})
```

Multiple toasts queue and display sequentially.

---

## Dialog

`w.Dialog(gui.DialogCfg{...})` shows a modal dialog over the window. Built-in
dialog types cover the common patterns. `CustomView` handles anything else — it
builds the body on every frame while the dialog shows, so content that reads
`State[T](w)` stays current:

```go
// Message dialog
w.Dialog(gui.DialogCfg{
    Title:      "Information",
    Body:       "Export complete.",
    DialogType: gui.DialogMessage,
    OnOkYes: func(w *gui.Window) {
        gui.State[App](w).DialogResult = "OK"
    },
})

// Confirm dialog
w.Dialog(gui.DialogCfg{
    Title:      "Delete item?",
    Body:       "This cannot be undone.",
    DialogType: gui.DialogConfirm,
    OnOkYes: func(w *gui.Window) {
        deleteSelected(w)
    },
    OnCancelNo: func(w *gui.Window) {
        // user cancelled — nothing to do
    },
})
```

| `DialogType`    | Buttons shown       |
| --------------- | ------------------- |
| `DialogMessage` | OK                  |
| `DialogConfirm` | Yes / No            |
| `DialogPrompt`  | OK / Cancel + input |
| `DialogCustom`  | `CustomView` body   |
| `DialogAlert`   | Icon + OK           |

For fully custom content pass `DialogType: gui.DialogCustom` with
`CustomView: func(w *gui.Window) gui.View { return myBody(w) }` instead of
`Body`. (`CustomContent` was removed in v0.81 — it built views once and never
saw later state changes.)

The dialog closes before its callback runs. `OnOkYes` is the OK of a message
dialog and the Yes of a confirm dialog; `OnCancelNo` is No, a prompt's Cancel,
and Escape for every type unless `EscapeDisabled` is set. A prompt's `OnReply`
gets the text, and its OK is disabled while the text is empty. A confirm dialog
starts on No; `DefaultButton: gui.DialogButtonYes` starts on Yes. A second
`w.Dialog` replaces the first.

`DialogCfg.CurtainColor` dims the window behind a dialog. It is unset by
default, so a dialog paints no curtain. The curtain only paints: clicks outside
the dialog stay blocked either way.

`w.Alert(gui.AlertCfg{Title, Body, Level, CurtainColor, OnDismiss})` shows a
`DialogAlert`: a severity icon (`AlertInfo`, `AlertWarning` or `AlertCritical`,
the levels the native message dialog uses) beside the title, the body, one OK
button and the theme curtain. Escape and OK both call `OnDismiss`.

`w.Drawer(gui.DrawerCfg{Edge, Size, Title, Content, CurtainColor, ClickOutsideDisabled, EscapeDisabled, OnDismiss})`
shows a modal panel that fills one window edge (`DrawerStart`, `DrawerEnd`,
`DrawerTop` or `DrawerBottom`) with the window dimmed behind it. It uses the
dialog slot, so the one-dialog rule, Escape, the focus trap and focus return are
the dialog's own. `Content` is called on every frame. `Size` is the width (left,
right) or height (top, bottom), 360 when zero, and never above the window.
Content taller than the panel scrolls inside it.

The panel slides in from its edge over 200 ms while the curtain fades, and
slides out again on Escape or a click on the dimmed window. It keeps its size
while it moves, so the content does not reflow. `OnDismiss` runs when the close
starts, with `DismissEscape` or `DismissOutside`. `w.DialogDismiss()` closes it
at once. A window that asks for reduced motion gets no slide.

Select, Combobox, menus, and drags work inside a dialog, and the Inspector stays
usable while a dialog is open.

---

## WithTooltip

`gui.WithTooltip(w, gui.WithTooltipCfg{...})` wraps any view and shows a tooltip
on hover. It is a container: the widget it wraps goes in `Content`.

```go
gui.WithTooltip(w, gui.WithTooltipCfg{
    ID:   "save-btn-tip",
    Text: "Save the current document (Ctrl+S)",
    Content: []gui.View{
        gui.Button(gui.ButtonCfg{
            Content: []gui.View{
                gui.Text(gui.TextCfg{Text: "Save"}),
            },
            OnClick: onSave,
        }),
    },
})
```

Tooltips inherit the current theme's tooltip style. The card hangs below the
wrapped widget, centred, and flips to the other side at a screen edge. `Anchor`
and `TieOff` change that. `Delay` is how long the pointer rests before it shows.
`ID` defaults to `Text`, so give each tooltip an `ID` when two share one text in
a scope. A dialog or dropdown over the widget keeps its tooltip shut.

---

## ThinkingOrb

`gui.ThinkingOrb(gui.ThinkingOrbCfg{...})` shows one of nine dotted 3D loading
states for AI and agent interfaces: working, searching, solving, listening,
connecting, weaving, composing, breathing, and shaping (v0.80). Each design is a
tuned motion, not a generic spin, so "searching the web" reads differently from
"writing a reply":

```go
gui.ThinkingOrb(gui.ThinkingOrbCfg{
    Design: gui.ThinkingOrbSearching,
    Size:   gui.ThinkingOrbSmall, // 20pt inline; ThinkingOrbRegular is 64pt hero
    Speed:  1.0,
})
```

`gui.ThinkingOrbLabel` pairs an orb with a shimmering status line that reads as
one accessibility element. Ink is monochrome and follows the theme. `Speed`,
`Paused`, and `Design` apply live. Paused, Reduce Motion, and headless captures
pin a still frame. `Speed` of 0, a negative value or NaN is 1. `Width` and
`Height` replace the side length (64 or 20) and clip the drawing, they do not
scale it. `OnClick` runs on a click; the orb takes no focus. See the showcase
Thinking Orb page for all nine designs in both sizes.

---

## SvgSpinner

Both spinner widgets are animation-driven loading indicators.

`gui.SvgSpinner(gui.SvgSpinnerCfg{...})` renders one of the 106 built-in
animated SVG spinners embedded in the library, selected by `Kind` constant (for
example, `SvgSpinnerRingResize`, `SvgSpinner3DotsBounce`). Kinds are
iota-assigned in sorted-filename order, so always use the named constants, never
numeric values. `SvgSpinnerCount()` returns the number of built-in kinds, and
`SvgSpinnerName(k)` returns the asset basename (e.g. `"ring-resize"`) for
labels.

```go
gui.SvgSpinner(gui.SvgSpinnerCfg{
    Kind:   gui.SvgSpinnerRingResize,
    Width:  48,
    Height: 48,
    Color:  gui.CurrentTheme().ColorAccent,
})
```

`Color` recolors monochrome assets via the SVG `fill="currentColor"` convention;
when unset it defaults to the theme's text color. Spinner animations use SMIL
(`<animate>`, `<animateTransform>`, `<animateMotion>`) and CSS `@keyframes`
covering transforms and opacity. Run the `svg_spinners` example to preview all
106 variants.

---

## MathSpinner

`gui.MathSpinner(gui.MathSpinnerCfg{...}, w)` renders an animated spinner traced
from a parametric mathematical curve — epitrochoids, roses, Lissajous curves,
lemniscates, and spirograph-like hypotrochoids. A particle trail travels the
curve over a faint ghost path of the full shape.

```go
gui.MathSpinner(gui.MathSpinnerCfg{
    ID:          "curve-loader",
    CurveType:   gui.CurveRose,
    Width:       64,
    Height:      64,
    Color:       gui.CurrentTheme().ColorSelect,
    StrokeWidth: 3,
}, w)
```

Note the `w` argument — the signature keeps it so callers keep compiling; the
window is otherwise unused. `CurveType` selects one of 21 built-in curves:
`CurveOriginalThinking`, `CurveThinkingFive`, `CurveThinkingNine`,
`CurveRoseOrbit`, `CurveRose` through `CurveRoseFour`, `CurveLissajous`,
`CurveLemniscate`, `CurveHypotrochoid`, `CurveThreePetalSpiral` through
`CurveSixPetalSpiral`, `CurveButterfly`, `CurveCardioid`, `CurveCardioidHeart`,
`CurveHeartWave`, `CurveSpiral`, and `CurveFourier`. Override `ParamA`,
`ParamB`, and `ParamD` to customize the generating curve parameters; `Speed`,
`Size`, `TrailLength`, `Particles`, and `Rotate` tune the animation. Parameters
are sampled once on first render — use a different widget ID to change them.
`Speed` sets the orbit time to 5/`Speed` seconds (default 1); `Size`
(default 48) is the side of a square spinner that `Width` and `Height` override.

---

## Skeleton

`gui.Skeleton(gui.SkeletonCfg{...})` renders a shimmer loading placeholder
before content arrives. Supports two variants — `SkeletonRect` and
`SkeletonCircle` — with configurable animation colors.

```go
// Text placeholder row
gui.Skeleton(gui.SkeletonCfg{
    Width:  300,
    Height: 16,
    Radius: gui.RadiusPx(4),
    Sizing: gui.FillFit,
})

// Avatar placeholder
gui.Skeleton(gui.SkeletonCfg{
    Width:   48,
    Height:  48,
    Variant: gui.SkeletonCircle,
})
```

The shimmer uses the theme's skeleton colors by default. To override, set
`Color` and `ColorHighlight` in the config. A skeleton has no content to fit, so
give it a `Width` and `Height` or a Fill sizing. `Disabled` does not stop the
shimmer.
