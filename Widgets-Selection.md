# Selection Widgets

Selection widgets let users choose one or more values from a fixed set. They all
follow the same callback pattern: `OnClick` or `OnSelect` receives the new value
through the window. The callback mutates state directly. The view function reads
it on the next frame.

All selection controls are focusable by default (`FocusDisabled: true` opts
out). List widgets always scroll — give them a bounded height, not a
`Scrollable` flag (removed).

---

## Toggle

`gui.Toggle(gui.ToggleCfg{...})` is a latching button — it stays visually
pressed when `Selected` is true.

```go
gui.Toggle(gui.ToggleCfg{
    ID:       "bold",
    Label:    "Bold",
    Selected: app.Bold,
    OnClick: func(ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Bold = !gui.State[App](ctx.Window).Bold
        ctx.Consume()
    },
})
```

---

## Checkbox

`gui.Checkbox(gui.ToggleCfg{...})` uses the same config struct as Toggle but
renders as a traditional labelled checkbox.

```go
gui.Checkbox(gui.ToggleCfg{
    ID:       "agree",
    Label:    "I agree to the terms",
    Selected: app.Agreed,
    OnClick: func(ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Agreed = !gui.State[App](ctx.Window).Agreed
        ctx.Consume()
    },
})
```

---

## Switch

`gui.Switch(gui.SwitchCfg{...})` renders as an iOS-style on/off toggle.

```go
gui.Switch(gui.SwitchCfg{
    ID:       "notifications",
    Label:    "Enable notifications",
    Selected: app.Notifications,
    OnClick: func(ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Notifications = !gui.State[App](ctx.Window).Notifications
        ctx.Consume()
    },
})
```

---

## Radio and RadioButtonGroup

`gui.Radio(gui.RadioCfg{...})` is a single radio button, selected via the
`Selected` field and reporting clicks through `OnClick`. For a coordinated
group, use `gui.RadioButtonGroupColumn` (vertical) or `gui.RadioButtonGroupRow`
(horizontal button-style) with `gui.RadioButtonGroupCfg{...}`:

```go
gui.RadioButtonGroupColumn(gui.RadioButtonGroupCfg{
    ID:    "size-group",
    Items: []string{"Small", "Medium", "Large"},
    Value: app.Size,
    OnSelect: func(value string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Size = value
        ctx.Consume()
    },
})
```

`Items` is the shorthand where each string becomes both label and value; use
`Options []gui.RadioOption` (`gui.NewRadioOption(label, value)`) when they
differ. A lone `gui.Radio` is not grouped by any `GroupID` — grouping only comes
from the group widgets.

---

## SegmentedControl

`gui.SegmentedControl(gui.SegmentedControlCfg{...})` shows a row of segments in
one shared track with one segment selected — a compact choice of two to six
short options such as a view mode or time range (v0.80):

```go
gui.SegmentedControl(gui.SegmentedControlCfg{
    ID:    "view-mode",
    Value: app.ViewMode,
    Items: []string{"List", "Grid", "Map"},
    OnSelect: func(value string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).ViewMode = value
    },
})
```

The API mirrors `RadioButtonGroupCfg` (`Value`, `Items`, `Options`, `OnSelect`).
The control is one tab stop: arrow keys and Home/End move the selection and skip
disabled segments. It is as high as an `Input`, so the two share a row.
`Sizing: FillFit` gives the segments equal widths.

---

## Select

`gui.Select(gui.SelectCfg{...})` is a dropdown that supports single and
multi-selection. It has built-in typeahead filtering.

```go
// Single select
gui.Select(gui.SelectCfg{
    ID:          "language",
    Placeholder: "Pick a language",
    Selected:    app.Language,
    Items:       []string{"Go", "Rust", "Zig", "C", "Python"},
    OnSelect: func(sel []string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Language = sel
    },
})

// Multi-select — just add SelectMultiple: true
gui.Select(gui.SelectCfg{
    ID:             "tags",
    Placeholder:    "Pick tags",
    Selected:       app.Tags,
    SelectMultiple: true,
    Items:          []string{"backend", "frontend", "mobile", "data"},
    OnSelect: func(sel []string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Tags = sel
    },
})

// Label/value pairs — stable key in state, friendly text on screen
gui.Select(gui.SelectCfg{
    ID:       "stack",
    Selected: app.Stack,
    Options: []gui.SelectOption{
        gui.NewSelectOption("TypeScript (Node.js)", "typescript_node"),
        gui.NewSelectSubheading("Other"),
        gui.NewSelectOption("Go", "go"),
    },
    OnSelect: func(sel []string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Stack = sel
    },
})
```

`Selected` is `[]string` in both cases. For single-select, the slice has at most
one element. `Items` is the shorthand where each string is both label and value;
`Options` carries `Label`/`Value` pairs (`Selected`, `Value`, and `OnSelect` all
carry the value). `Items` wins when both are set.

---

## Combobox

`gui.Combobox(gui.ComboboxCfg{...})` combines a text input with a dropdown list.
The user can type to filter options or enter a value not in the list.

```go
gui.Combobox(gui.ComboboxCfg{
    ID:    "city",
    Text:  app.City,
    Items: []string{"New York", "London", "Tokyo", "Sydney"},
    OnSelect: func(value string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).City = value
    },
})
```

Like `Select`, a Combobox takes `Items` for plain strings or `Options` for
`Label`/`Value` pairs (`gui.NewSelectOption`). A Combobox has no subheadings.
`SelectOption.Icon` (`gui.IconCfg`) draws an icon before the label in the
dropdown rows of a Select or a Combobox.

The label clips so the dropdown arrow stays inside the field, and the dropdown
scrolls unconditionally.

---

## ListBox

`gui.ListBox(gui.ListBoxCfg{...})` renders a scrollable list with optional
multi-select and drag-to-reorder. Rows are `ListBoxOption` values (`ID`, `Name`,
`Value`); `Items []string` is the shorthand where each string becomes all three.

```go
gui.ListBox(gui.ListBoxCfg{
    ID:          "files",
    Sizing:      gui.FillFit,
    MaxHeight:   300,
    Data:        app.Files,    // []ListBoxOption
    SelectedIDs: app.SelectedFiles,
    Multiple:    true,
    Reorderable: true,
    OnSelect: func(selected []string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).SelectedFiles = selected
    },
    OnReorder: func(movedID, beforeID string, ctx gui.EventCtx) {
        a := gui.State[App](ctx.Window)
        from, to := gui.ReorderIndices(itemIDs(a.Files), movedID, beforeID)
        if from >= 0 {
            sliceMove(&a.Files, from, to)
        }
    },
})
```

A bounded height (`Height`/`MaxHeight`, or a resolving `Fill` sizing) is the
whole scrolling requirement — no opt-in flag. See
[Focus and Scrolling](Focus-and-Scrolling) for details.
