# Focus and Scrolling

Go-gui uses string IDs — not object references — to track focus and scroll state
across frames. This is the right design for an immediate-mode system: widget
objects do not persist between frames, so there is nothing to hold a reference
to. The IDs are the stable handles.

---

## Why IDs?

Each frame the view function runs from scratch and returns a new tree. The
framework has no way to identify "the same Input as last frame" by pointer.
Instead, the widget registers a string ID, and the framework uses that ID as a
key into per-window state maps for focus position, scroll offsets, cursor state,
and so on.

---

## Focus

Twenty input Cfgs are focusable by default — set a non-empty `ID` and the widget
joins the tab order. Opt out with `FocusDisabled: true`, never
`Focusable: false`. Everything else opts in with `Focusable: true`. Tab order
follows layout order (depth-first), subject to `FocusSkip` opt-out.

```go
gui.Input(gui.InputCfg{
    ID: "search",
    // ...
})

gui.Button(gui.ButtonCfg{
    ID: "submit", // focusable by default when ID is set
    // ...
})
```

Default-on controls include `Button`, `Input`, `InputDate`, `NumericInput`,
`Select`, `Slider`, `Toggle`, `Switch`, `Radio`, `RadioButtonGroup`, `Combobox`,
`DatePicker`, `ListBox`, `Tree`, `ColorPicker`, `ColorChannelSlider`,
`ColorPlane`, `ColorWheel`, `ExpandPanel`, and `VirtualList`. Only `ThemePicker`
(and non-input opt-ins) keeps `Focusable bool`. Without an `ID` a default-on
control is inert — it renders but never takes focus.

**Reading and setting focus programmatically:**

```go
// Read which widget currently has focus
current := w.FocusID()

// Move focus to a specific widget
w.SetFocus("search")

// Remove focus
w.ClearFocus()
```

Focus auto-scrolls into view: if the focused widget is inside a scrollable
container, the framework scrolls it into the visible area automatically.

---

## Scrolling

Set `Scrollable: true` (and a non-empty `ID`) on a `Row`/`Column` `ContainerCfg`
to make it scrollable. The framework stores the scroll offset in a per-window
state map keyed by that ID.

```go
gui.Column(gui.ContainerCfg{
    ID:         "log-panel",
    Scrollable: true,
    Sizing:     gui.FillFixed,
    Height:     300,
    Content:    logViews,
})
```

List widgets (`ListBox`, `Tree`, `Combobox` dropdown, `Select`, `Table`,
`CommandPalette`, `VirtualList`) always scroll — the `Scrollable` opt-in was
removed. They need only a bounded height (`Height`/`MaxHeight`, or a `Fill`
sizing that resolves one).

The scroll value is negative (offset from the top/left), clamped so the content
never scrolls beyond its bounds.

---

## Scroll API

All scroll methods are on `*gui.Window` and take the container's string `ID` as
their first argument.

### Vertical

| Method                                 | Effect                                        |
| -------------------------------------- | --------------------------------------------- |
| `w.ScrollVerticalBy(id, delta)`        | Scroll by `delta` pixels                      |
| `w.ScrollVerticalTo(id, offset)`       | Scroll to `offset` (negative value, 0 = top)  |
| `w.ScrollVerticalToSmooth(id, offset)` | Smoothly animated scroll to `offset`          |
| `w.ScrollVerticalToPct(id, pct)`       | Scroll to percentage; 0.0 = top, 1.0 = bottom |
| `w.ScrollVerticalOffset(id)`           | Read current vertical offset in pixels        |
| `w.ScrollVerticalPct(id)`              | Read current vertical position as percentage  |

### Horizontal

| Method                                   | Effect                                         |
| ---------------------------------------- | ---------------------------------------------- |
| `w.ScrollHorizontalBy(id, delta)`        | Scroll by `delta` pixels                       |
| `w.ScrollHorizontalTo(id, offset)`       | Scroll to `offset` (negative, 0 = left)        |
| `w.ScrollHorizontalToSmooth(id, offset)` | Smoothly animated scroll to `offset`           |
| `w.ScrollHorizontalToPct(id, pct)`       | Scroll to percentage; 0.0 = left, 1.0 = right  |
| `w.ScrollHorizontalPct(id)`              | Read current horizontal position as percentage |

### Scroll to a widget

`w.ScrollToView(id string)` finds the layout node with the given `ID` string,
walks its parent chain to the nearest scrollable container, and adjusts the
vertical offset to bring the node into view:

```go
w.ScrollToView("row-42")
```

---

## Practical example — scroll to a selected item

```go
gui.Column(gui.ContainerCfg{
    ID:         "item-list",
    Scrollable: true,
    Sizing:     gui.FillFixed,
    Height:     400,
    Content:    itemViews,
})

// In a callback that selects item 42:
OnClick: func(ctx gui.EventCtx) {
    a := gui.State[App](ctx.Window)
    a.SelectedIndex = 42
    ctx.Window.ScrollToView("row-42")   // bring it into view
    ctx.Consume()
},
```

---

## Auto-scroll behavior

The framework scrolls automatically in two situations:

1. **Focus**: when `w.SetFocus(id)` targets a widget inside a scroll container,
   the container scrolls to make it visible.
2. **Text cursor**: in a multiline `Input`, the cursor position is tracked and
   the inner scroll container adjusts each keystroke so the cursor stays
   visible.

Both use the same parent-chain walk as `ScrollToView`.

---

## Effective IDs

`Shape.ID` is the leaf; identity is the effective ID. During generation the
framework stamps each shape's `effID` by joining the leaf with ID-bearing
ancestors (`panel:ok`). A leaf containing `:` is absolute and passes through
unchanged (the `ScopeID` compatibility path).

Widgets that read state during `GenerateLayout` use `w.EffID(cfg.ID)` — the
generation-time scope — because their own shape is not stamped yet. Handlers
read it back with `ctx.EffID(leaf)` (which keeps its argument) or
`shape.idKey()`, never the bare `Shape.ID`. `w.EffectiveIDs()` lists every
identity in the frame; more than one answer for a leaf means it is reused under
more than one scope, which is legal.
