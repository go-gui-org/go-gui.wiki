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

`gui.Radio(gui.RadioCfg{...})` is a single radio button. Typically you use
several in a column with a shared `GroupID` so only one can be selected at a
time.

```go
for _, opt := range []struct{ label, value string }{
    {"Small", "sm"},
    {"Medium", "md"},
    {"Large", "lg"},
} {
    gui.Radio(gui.RadioCfg{
        ID:       "size-" + opt.value,
            GroupID:  "size-group",
        Label:    opt.label,
        Selected: app.Size == opt.value,
        Value:    opt.value,
        OnSelect: func(value string, ctx gui.EventCtx) {
            gui.State[App](ctx.Window).Size = value
        },
    })
}
```

`gui.RadioButtonGroup(gui.RadioButtonGroupCfg{...})` wraps this pattern into a
single widget when you want horizontal button-style radio controls.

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
    Options:     []string{"Go", "Rust", "Zig", "C", "Python"},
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
    Options:        []string{"backend", "frontend", "mobile", "data"},
    OnSelect: func(sel []string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Tags = sel
    },
})
```

`Selected` is `[]string` in both cases. For single-select, the slice has at most
one element.

---

## Combobox

`gui.Combobox(gui.ComboboxCfg{...})` combines a text input with a dropdown list.
The user can type to filter options or enter a value not in the list.

```go
gui.Combobox(gui.ComboboxCfg{
    ID:       "city",
    Text:     app.City,
    Options: []string{"New York", "London", "Tokyo", "Sydney"},
    OnSelect: func(value string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).City = value
    },
})
```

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
