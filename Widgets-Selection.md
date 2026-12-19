# Selection Widgets

Selection widgets let users choose one or more values from a fixed set. They all
follow the same callback pattern: `OnClick` or `OnSelect` receives the new value
through the window. The callback mutates state directly. The view function reads
it on the next frame.

All selection controls are focusable by default (`FocusDisabled: true` opts
out). List widgets always scroll — give them a bounded height, not a
`Scrollable` flag (removed).

---

## Checkbox

`gui.Checkbox(gui.CheckboxCfg{...})` draws a labelled checkbox. Before #1483 it
was called `Toggle` / `ToggleCfg`; those names still compile as deprecated
aliases for one release. `OnKeyDown` gets every key but Space, which toggles the
checkbox. The checkbox does not flip itself: `OnClick` runs on a left click and
on Space, and the app changes the state that feeds `Selected`. Without `OnClick`
it ignores input.

```go
gui.Checkbox(gui.CheckboxCfg{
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

The switch does not flip itself: `OnClick` runs on a left click and on Space,
and you change the state behind `Selected`. Without `OnClick` it ignores input.
The track keeps one fill; on and off show in the thumb's place and color
(`ColorSelect`, `ColorUnselect`).

---

## ToggleButton

`gui.ToggleButton(gui.ToggleButtonCfg{...})` is a button that stays pressed
while `Selected` is true. Use it where each button keeps its own on/off state,
such as Bold and Italic on a toolbar. For one choice out of several, use
SegmentedControl or a radio group.

```go
gui.ToggleButton(gui.ToggleButtonCfg{
    ID:       "bold",
    Icon:     gui.IconCfg{Glyph: gui.IconBold},
    Variant:  gui.ButtonGhost,
    Selected: app.Bold,
    A11YCfg:  gui.A11YCfg{A11YLabel: "Bold"},
    OnClick: func(ctx gui.EventCtx) {
        s := gui.State[App](ctx.Window)
        s.Bold = !s.Bold
        ctx.Consume()
    },
})
```

A selected toggle button paints `Colors.Selected` (unset takes the theme's
subtle accent), reports `AccessRoleToggleButton` with `AccessStateChecked` while
pressed, and plays the theme's `ToggleOn` / `ToggleOff` cue. See
`examples/toggle_button`.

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
differ. The group keeps no selection: `OnSelect` runs with the clicked option's
value, also when it is already selected, and you set `Value` from it. `Disabled`
stops every option; use `ToggleGroupColumn` to disable one. A lone `gui.Radio`
is not grouped by any `GroupID` — grouping only comes from the group widgets.

---

## ToggleGroup

`gui.ToggleGroupColumn` and `gui.ToggleGroupRow` give a set of options one
selection state. `Kind` picks the control each option draws:
`gui.ToggleGroupRadio` (the zero value), `gui.ToggleGroupCheckbox`,
`gui.ToggleGroupSwitch` or `gui.ToggleGroupButton`. The group owns the option
IDs (`gui.ScopeIDN(groupID, "opt", i)` from the resolved group ID), the a11y
group role and each option's selected state.

```go
gui.ToggleGroupColumn(gui.ToggleGroupCfg{
    ID:       "notify",
    Title:    "Notifications",
    Kind:     gui.ToggleGroupSwitch,
    Multiple: true,
    Values:   app.Notify,
    Items:    []string{"Email", "Push", "SMS"},
    OnSelect: func(v string, ctx gui.EventCtx) {
        s := gui.State[App](ctx.Window)
        if i := slices.Index(s.Notify, v); i >= 0 {
            s.Notify = slices.Delete(s.Notify, i, i+1)
        } else {
            s.Notify = append(s.Notify, v)
        }
        ctx.Consume()
    },
})
```

`OnSelect` reports the clicked value. Single selection reads `Value`; with
`Multiple` the group reads `Values` and the app adds or removes the value. A
radio group is always single-select. `gui.ToggleOption` adds an `Icon` (Button
kind), an `A11YCfg` and a per-option `Disabled`.
`Layout func([]gui.View) gui.View` arranges the option views inside the group
box, for a grid or a wrapping row. `RadioButtonGroup` is a `ToggleGroup` of kind
`ToggleGroupRadio`. See `examples/toggle_group`.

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
multi-selection. It has type-ahead: typed letters move the highlight to the next
option whose label starts with them, and a pause of one second starts a new
search. On a closed select, a matching letter opens the list. Type-ahead does
not filter the list and does not select anything; Enter or a click picks the
option. To filter the list as the user types, use a [Combobox](#combobox).
`OnKeyDown` gets the keys the select does not use: Space and Enter open the list
and pick from it, and the first Escape closes an open list.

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

The select keeps no selection: `OnSelect` runs with the new list of values when
an option is picked, and you pass it back as `Selected`. A single select closes
the list; with `SelectMultiple` a pick toggles the option and the list stays
open. Without `OnSelect` a pick does nothing.

---

## Combobox

`gui.Combobox(gui.ComboboxCfg{...})` combines a text input with a dropdown list.
The user types to filter the options, and picks one of them. `OnSelect` gets the
`Value` of the picked option; a typed value that is not in the list is not
accepted.

```go
gui.Combobox(gui.ComboboxCfg{
    ID:    "city",
    Value: app.City,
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

## Listbox

`gui.Listbox(gui.ListboxCfg{...})` renders a scrollable list with optional
multi-select and drag-to-reorder. Rows are `ListboxOption` values (`ID`, `Name`,
`Value`); `Items []string` is the shorthand where each string becomes all three.

```go
gui.Listbox(gui.ListboxCfg{
    ID:          "files",
    Sizing:      gui.FillFit,
    MaxHeight:   300,
    Data:        app.Files,    // []ListboxOption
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

The list keeps no selection: `OnSelect` runs with the new list of IDs on a click
and on Enter or Space, and you pass it back as `SelectedIDs`. With `Multiple` a
click toggles the row. Without `OnSelect`, rows ignore clicks and keys. `Value`
is for the app; the list does not read it.

### Custom rows

`ItemView` builds the content of each selectable row, so a row can hold an icon,
a title and a second line of text. The list still owns the fill, hover, focus
ring, click, drag, keys and the accessibility label.

```go
gui.Listbox(gui.ListboxCfg{
    ID:   "folders",
    Data: app.Folders,
    ItemView: func(opt gui.ListboxOption, st gui.ListboxRowState) gui.View {
        return gui.Column(gui.ContainerCfg{
            Sizing: gui.FillFit, Padding: gui.NoPadding, SizeBorder: gui.NoBorder,
            Content: []gui.View{
                gui.Text(gui.TextCfg{Text: opt.Name}),
                gui.Text(gui.TextCfg{Text: opt.Value, TextStyle: gui.CurrentTheme().TextStyleSecondary}),
            },
        })
    },
})
```

Set no row height: the list measures each row it builds, so rows may differ in
height. `ListboxRowState` gives `Selected`, `Focused` and `Index` (position in
`Data`). Subheadings never call `ItemView`. Keep the content non-interactive; a
child that consumes a click stops the row from selecting. `VirtualList` has no
selection, so use this when you need it.
