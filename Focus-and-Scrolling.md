# Focus and Scrolling

Go-gui uses string IDs — not object references — to track focus and scroll state
across frames. This is the right design for an immediate-mode system: widget
objects do not persist between frames, so there is nothing to hold a reference
to. The IDs are the stable handles.

---

## Why IDs?

Each frame the view function runs from scratch and returns a new tree. The
framework has no way to identify "the same TextInput as last frame" by pointer.
Instead, the widget registers a string ID, and the framework uses that ID as a
key into per-window state maps for focus position, scroll offsets, cursor state,
and so on.

---

## Focus

Set a non-empty `ID` and `Focusable: true` to make a widget keyboard-accessible.
Tab order follows DOM order (depth-first), subject to `FocusSkip` opt-out.

```go
gui.TextInput(gui.InputCfg{
    ID:        "search",
    Focusable:  true,
    // ...
})

gui.Button(gui.ButtonCfg{
    ID: "submit",    // Buttons are focusable by default when ID is set
    // ...
})
```

Buttons are focusable by default. Set `FocusDisabled: true` to opt out.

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

Set `Scrollable: true` (and a non-empty `ID`) on a container to make it
scrollable. The framework stores the scroll offset in a per-window state map
keyed by that ID.

```go
gui.OverflowPanel(gui.OverflowPanelCfg{
    ID:         "log-panel",
    Scrollable: true,
    Sizing:     gui.FillFixed,
    Height:     300,
    Content:    logViews,
})
```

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
gui.OverflowPanel(gui.OverflowPanelCfg{
    ID:         "item-list",
    Scrollable: true,
    Sizing:     gui.FillFixed,
    Height:     400,
    Content:    itemViews,
})

// In a callback that selects item 42:
OnClick: func(_ *gui.Layout, e *gui.Event, w *gui.Window) {
    a := gui.State[App](w)
    a.SelectedIndex = 42
    w.ScrollToView("row-42")   // bring it into view
    e.IsHandled = true
},
```

---

## Auto-scroll behavior

The framework scrolls automatically in two situations:

1. **Focus**: when `w.SetFocus(id)` targets a widget inside a scroll container,
   the container scrolls to make it visible.
2. **Text cursor**: in a multiline `TextInput`, the cursor position is tracked
   and the inner scroll container adjusts each keystroke so the cursor stays
   visible.

Both use the same parent-chain walk as `ScrollToView`.
