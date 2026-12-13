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

Input Cfgs are focusable by default — a widget with an empty `ID` takes an
auto-generated one (such as `~input3`: nearest explicit-ID-bearing ancestor +
widget kind + count — auto leaves do not open a scope) and still joins the tab
order. Opt out with `FocusDisabled: true`, never `Focusable: false`. Everything
else opts in with `Focusable: true`. Tab order follows layout order
(depth-first), subject to `FocusSkip` opt-out.

```go
gui.Input(gui.InputCfg{
    ID: "search",
    // ...
})

gui.Button(gui.ButtonCfg{
    ID: "submit", // explicit ID — needed only when code names the widget
    // ...
})
```

Set an explicit ID when code names the widget (`SetFocus`, `FindByID`, tests),
or when a widget of the same kind can appear before it and shift the
auto-generated count. `InputGroupCfg.ID`, `DataGridCfg.ID` and `FormCfg.ID` are
required. The `DebugAutoIDs` category (in `DebugAll`) reports a focused widget
whose generated key moved to another widget.

Default-on controls include `Button`, `Input`, `InputDate`, `NumericInput`,
`Select`, `Slider`, `Checkbox`, `Switch`, `Radio`, `RadioButtonGroup`,
`SegmentedControl`, `Combobox`, `DatePicker`, `Listbox`, `Tree`, `Table`,
`VirtualList`, `ColorPicker`, `ColorChannelSlider`, `ColorPlane`, `ColorWheel`,
`ExpandPanel`, `Menubar`, `ContextMenu`, `CommandPalette`, `OverflowPanel`, and
scrolling/overflowing containers. Only `ThemePicker` (and non-input opt-ins)
keeps `Focusable bool`.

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

Set `Scrollable: true` on a `Row`/`Column` `ContainerCfg` to make it scrollable.
The framework stores the scroll offset in a per-window state map keyed by the
container's ID — an empty ID takes an auto-generated one.

```go
gui.Column(gui.ContainerCfg{
    ID:         "log-panel",
    Scrollable: true,
    Sizing:     gui.FillFixed,
    Height:     300,
    Content:    logViews,
})
```

List widgets (`Listbox`, `Tree`, `Combobox` dropdown, `Select`, `Table`,
`CommandPalette`, `VirtualList`) always scroll — the `Scrollable` opt-in was
removed. They need only a bounded height (`Height`/`MaxHeight`, or a `Fill`
sizing that resolves one).

The scroll value is negative (offset from the top/left), clamped so the content
never scrolls beyond its bounds.

---

## Scroll API

All scroll methods are on `*gui.Window` and take the container's effective `ID`
as their first argument. Offsets are negative (distance from the top/left),
clamped so content never scrolls past its bounds; NaN and Inf inputs are
ignored.

### Vertical

| Method                                 | Effect                                        |
| -------------------------------------- | --------------------------------------------- |
| `w.ScrollVerticalTo(id, offset)`       | Scroll to `offset` (negative value, 0 = top)  |
| `w.ScrollVerticalToSmooth(id, offset)` | Smoothly animated scroll to `offset`          |
| `w.ScrollVerticalToPct(id, pct)`       | Scroll to percentage; 0.0 = top, 1.0 = bottom |
| `w.ScrollVerticalBy(id, delta)`        | Scroll by `delta` pixels from where it is     |
| `w.ScrollVerticalOffset(id)`           | Read current vertical offset in pixels        |
| `w.ScrollVerticalPct(id)`              | Read current vertical position as percentage  |

### Horizontal

| Method                                   | Effect                                         |
| ---------------------------------------- | ---------------------------------------------- |
| `w.ScrollHorizontalTo(id, offset)`       | Scroll to `offset` (negative, 0 = start)       |
| `w.ScrollHorizontalToSmooth(id, offset)` | Smoothly animated scroll to `offset`           |
| `w.ScrollHorizontalToPct(id, pct)`       | Scroll to percentage; 0.0 = start, 1.0 = end   |
| `w.ScrollHorizontalBy(id, delta)`        | Scroll by `delta` pixels from where it is      |
| `w.ScrollHorizontalOffset(id)`           | Read current horizontal offset in pixels       |
| `w.ScrollHorizontalPct(id)`              | Read current horizontal position as percentage |

The start is the left edge, or the right edge under a right-to-left locale.
There a wider child starts at the container's right edge, and a more negative
offset shows more of what is off the left, as on a web page with `dir="rtl"`. A
`Canvas` and a multiline `Input` count from the left edge in either direction.

```go
w.ScrollVerticalBy("log-panel", -50)
```

`w.ScrollToView(id)` scrolls the enclosing containers so that the widget with
`id` is visible.

Related helpers: `ScrollOverflowX/Y` (whether an axis overflows),
`ScrollToEnd(id)`, `ScrollToIndex` / `ScrollToIndexAt` / `ScrollIndexIntoView`
(virtualized lists), and `ScrollAnchor` / `ScrollAnchorReveal` (hold content
still across inserts).

On a DataGrid, `datagrid.ScrollRowIntoView` and `datagrid.ScrollToRowAt` take a
data row index. `datagrid.ScrollID(gridID)` gives the ID for the `Window`
helpers.

### Scroll to a widget

Setting focus auto-scrolls the widget into view — no separate call needed:

```go
w.SetFocus("row-42")
```

`SetFocus` targets a widget inside a scroll container, and the container scrolls
to make it visible (same parent-chain walk the cursor tracker uses).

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
    ctx.Window.SetFocus("row-42")   // focuses and scrolls it into view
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

Both use the same parent-chain walk from the widget to its nearest scrollable
container.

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
