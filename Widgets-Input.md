# Input Widgets

Input widgets collect text, numbers, dates, and colors from the user. All are
keyboard accessible and IME-aware. All are focusable by default — widgets take
an auto-generated ID when `ID` is empty (see
[Focus and Scrolling](Focus-and-Scrolling)); `FocusDisabled: true` opts out.

For an interactive reference run `go run ./examples/showcase/` and select any
input entry from the sidebar.

---

## Button

`gui.Button(gui.ButtonCfg{...})` is a clickable container — it holds arbitrary
child views (text, icons, rows). Thin wrappers `gui.TextButton` /
`gui.TextButtonVariant` cover the common label-button case.

```go
gui.Button(gui.ButtonCfg{
    Content: []gui.View{
        gui.Text(gui.TextCfg{Text: "Save"}),
    },
    Loading: app.Saving, // spinner while the work runs; clicks suppressed
    OnClick: func(ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Saving = true
        ctx.Consume()
    },
})
```

**Loading** — when `Loading` is true the button draws a spinner in the label's
color in place of its content (the content is still laid out, so the button
keeps its size). `OnClick` does not fire and the click sound does not play.
Unlike `Disabled`, the button keeps its normal colors and stays focusable, so
focus does not jump while the work runs.

**HoldDuration** — a positive `HoldDuration` makes a hold-to-action button.
`OnClick` fires only after the user presses and holds for that long. The fill
sweeps from left to right while it is held. Releasing early, moving off the
button or losing focus cancels it, and the fill drains back in about 150 ms.
Holding Space on a focused button works the same way; Enter does nothing. A
screen reader's press fires `OnClick` at once. See `examples/hold_button`.

**OnHover** — runs in each layout pass while the pointer is over the button,
so a move inside the button runs it again. It runs only on an enabled button
that has `OnClick` (or is `Loading`); a button without `OnClick` is a styled
label and never calls it. There is no leave callback. Its `MouseX`/`MouseY` are
window coordinates. `Invisible` drops the button from the layout: it takes no
space. `BlurRadius` is a backdrop blur behind the fill, not the shadow's blur.

**Icon** — `Icon` (an `IconCfg`) draws an icon before the label. By default it
takes the label's size and color; `IconCfg.Size` and `IconCfg.Color` override
them. The icon is hidden from assistive technology. With no `Label` and no
`Content` the button is icon-only; set `A11YLabel` on it, because an icon font
glyph gives a screen reader no name.

```go
gui.Button(gui.ButtonCfg{
    Label:   "Apply",
    Icon:    gui.IconCfg{Glyph: gui.IconCheck},
    Variant: gui.ButtonPrimary,
    OnClick: apply,
})
```

---

## Input (text field)

`gui.Input(gui.InputCfg{...})` is the text field. It handles plain text, masked
input, and multiline editing.

```go
gui.Input(gui.InputCfg{
    ID:          "search",
    Sizing:      gui.FillFit,
    Placeholder: "Enter text...",
    Text:        app.Query,
    SpellCheck:  true,
    OnTextChanged: func(text string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Query = text
    },
})
```

Key fields:

| Field           | Description                                                                                              |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| `Text`          | Current string value                                                                                     |
| `Placeholder`   | Hint text shown when empty                                                                               |
| `IsPassword`    | Masks characters                                                                                         |
| `SpellCheck`    | Enables OS spell checking                                                                                |
| `Mode`          | `InputSingleLine` (default) or `InputMultiline`; multiline grows vertically                              |
| `Keyboard`      | Soft-keyboard layout on touch platforms (`KeyboardNumber`, `KeyboardEmail`, …, `KeyboardNone`)           |
| `OnTextChanged` | Called on every keystroke                                                                                |
| `OnTextCommit`  | Called on Enter (single-line) or focus loss: `func(text string, reason InputCommitReason, ctx EventCtx)` |
| `OnEnter`       | Called on Enter in a single-line field, after `OnTextCommit` (order below)                               |
| `Label`         | Built-in label above the field; also fills `A11YLabel`                                                   |
| `MaxLength`     | Rune budget; 0 means 1,048,576. An edit past it is refused whole                                         |
| `ReadOnly`      | Blocks edits; focus, selection and copy still work. Not the same as `Disabled`                           |

**Enter order** — Enter in a single-line field runs `PostCommitNormalize`, then
`OnTextCommit` with `InputCommitEnter`, then `OnEnter`, then submits the `Form`
around the field. If `OnEnter` calls `ctx.Consume()`, the form is not submitted.
In `InputMultiline` mode Enter puts in a newline and does not commit. On focus
loss, `OnTextCommit` gets `InputCommitBlur` and then `OnBlur` fires. Both run
after the frame, so `ctx.Layout` is nil in them.

**Masking modes** — `MaskPreset` selects a built-in mask (`MaskPhoneUS`,
`MaskCreditCard16`, `MaskCreditCardAmex`, `MaskExpiryMMYY`, `MaskCVC`).
Characters are formatted automatically as the user types. For custom patterns,
set `Mask` (for example, `"AA-999"`) with `MaskTokens` defining the matcher
functions — see [Advanced — Input masks](Advanced#input-masks).

---

## NumericInput

`gui.NumericInput(gui.NumericInputCfg{...})` restricts entry to numbers, with
locale-aware formatting, configurable decimal places, and optional min/max
bounds.

```go
gui.NumericInput(gui.NumericInputCfg{
    ID:       "price",
    Mode:     gui.NumericCurrency,
    Decimals: 2,
    Min:      gui.Some(0.0),
    Max:      gui.Some(10000.0),
    Text:     app.PriceText,
    Value:    app.PriceValue,
    Width:    220,
    Sizing:   gui.FixedFit,
    OnTextChanged: func(text string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).PriceText = text
    },
    OnValueCommit: func(value gui.Opt[float64], text string, ctx gui.EventCtx) {
        a := gui.State[App](ctx.Window)
        a.PriceValue = value
        a.PriceText = text
    },
})
```

Key fields:

| Field           | Description                                             |
| --------------- | ------------------------------------------------------- |
| `Mode`          | `NumericNumber`, `NumericCurrency`, `NumericPercent`    |
| `Decimals`      | Number of decimal places                                |
| `Min` / `Max`   | Optional bounds (`gui.Some(v)` to set)                  |
| `Number`        | Fixed number format; unset follows the locale           |
| `OnTextChanged` | Called on every keystroke (raw text)                    |
| `OnValueCommit` | Enter, blur or a step; clamped, rounded `Opt[float64]`  |

Two callbacks serve different purposes: `OnTextChanged` keeps the display text
in sync while the user is typing. `OnValueCommit` fires when the user
finalizes the value (Enter or blur) and on every step, and gives you the number
clamped to `Min`/`Max` and rounded to `Decimals`, with its formatted text. Empty
text commits an unset value; text that does not parse commits `Value`. A
`ReadOnly` field never commits. `Min > Max` panics — pass bounds in order (NaN
counts as unset on its side).

In `NumericPercent` mode the value is a fraction: `Value` 0.25 shows as `25%`,
and typing `25` commits 0.25.

The field reads and writes numbers as the app's locale does: `1,234.50` in
English, `1.234,50` in German. To put a stored number into the field, write it
when you show the field:
`app.PriceText = gui.CurrentLocale().FormatNumber(price, 2, 2)`. When the locale
changes, a field that has been shown converts its text, and the number stays.
The currency symbol does not follow the locale.

**Stepping** — Up/Down stepping is on by default (`KeyboardDisabled: true`
opts out); `StepCfg.Step` sets the size, and zero is 1. The mouse wheel steps
only when `MouseWheel: true` is set, and `ShowButtons: true` adds step buttons.
A step starts from `Value` when it is set, else from the text. Shift scales the step 10x, Alt 0.1x;
`ShiftMultiplier`/`AltMultiplier` override each (zero takes the default):

```go
gui.NumericInput(gui.NumericInputCfg{
    ID:      "qty",
    Text:    app.QtyText,
    StepCfg: gui.NumericStepCfg{Step: 1, MouseWheel: true},
})
```

---

## Slider

`gui.Slider(gui.SliderCfg{...})` renders a draggable track for selecting a value
within a range.

```go
gui.Slider(gui.SliderCfg{
    ID:       "volume",
    Min:     0,
    Max:     100,
    Value:   app.Volume,
    Sizing:  gui.FillFit,
    OnChange: func(value float32, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Volume = value
    },
})
```

The `OnChange` callback fires continuously while dragging. The mouse wheel moves
the value by one `Step` per event, like an arrow key. The slider keeps no value:
set `Value` from `OnChange`, or the thumb snaps back. With `Min` and `Max` both
0 the range is 0 to 100. `Step` (default 1) applies to keys and the wheel only;
a drag gives any value, or whole numbers with `RoundValue`.

**Thumb styling** — `ColorThumbBorder`, `SizeBorderThumb` and `RadiusThumb` set
the thumb's border color, border width and corner radius. Each falls back to the
slider's own values when unset, so the default thumb stays a full circle
carrying the track's border. Keyboard focus draws the focus ring around the
thumb, not around the whole control.

**Thumb travel** — The thumb stays inside the slider. Its center travels the
track less half a thumb at each end. A press maps to a value over the same span,
so a press on the center of the thumb gives the value that the thumb shows.

**Custom looks** — `SliderCfg.Look` draws the slider from app-built parts
(`SliderParts{Track, Fill, Handle}`) given hover/press/focus state and the value
fraction. Drag, keys, wheel, and screen-reader value stay the stock slider's.
`ScrollbarCfg.Thumb` / `Track` do the same for scrollbars. Custom range controls
report their value to screen readers with `ContainerCfg.A11YValue`. See
`examples/custom_controls/`.

---

## DatePicker

`gui.DatePicker(gui.DatePickerCfg{...})` renders an inline calendar widget. It
supports single and multi-date selection.

```go
gui.DatePicker(gui.DatePickerCfg{
    ID:             "cal",
    Dates:          app.SelectedDates,
    SelectMultiple: true,
    OnSelect: func(dates []time.Time, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).SelectedDates = append([]time.Time(nil), dates...)
    },
})
```

The picker keeps no selection: `OnSelect` runs on a click, and on Enter or Space
for the focused day, with the new list of days. Pass it back as `Dates`. Copy
the slice before you keep it, as it can share memory with `Dates`. The calendar
first shows the month of `Dates[0]`, else the current month. With focus, Left
and Right move the focused day by one, Up and Down by a week, and Home and End
to the ends of the month.

`DatePicker` is self-sized: `Height` is deliberately not pinned. A cell's height
comes from the theme font, and the month grid keeps a stable height across
months internally. `HideTodayIndicator` opts out of the today ring;
`ShowAdjacentMonths` opts into filling the edge cells with the previous/next
month's days.

To limit the days that can be picked, set `MinDate` and `MaxDate`. Both are
inclusive and compare the calendar day only. A zero value leaves that side open.
The prev/next arrows disable at a bound, and the month/year roller and the arrow
keys stop there. `DateDisabled` disables each day for which it returns true, for
holidays or booked days. It runs once per visible day each frame, so keep it
cheap. A day is disabled when any rule disables it: the `Allowed*` lists, the
bounds or the predicate.

```go
gui.DatePicker(gui.DatePickerCfg{
    ID:      "booking",
    MinDate: time.Now(), // no past days
    DateDisabled: func(d time.Time) bool {
        return app.Booked[d.Format(time.DateOnly)]
    },
})
```

Saturdays and Sundays draw in the theme's weekend text color. To restyle single
days, set `DayStyle`. It gets each day of the view month and its state (`Today`,
`Selected`, `Weekend`, `Disabled`) and returns `Fill`, `Text` and `Border`
colors. An unset color keeps the default. A disabled day still dims, and the
focus ring still wins over `Border`.

```go
gui.DatePicker(gui.DatePickerCfg{
    ID: "holidays",
    DayStyle: func(d time.Time, st gui.DatePickerDayState) gui.DatePickerDayStyle {
        if app.Holidays[d.Format(time.DateOnly)] {
            return gui.DatePickerDayStyle{Text: gui.Red}
        }
        return gui.DatePickerDayStyle{}
    },
})
```

For a compact inline entry use **InputDate** instead:

```go
gui.InputDate(gui.InputDateCfg{
    ID:          "due-date",
    Date:        app.DueDate,
    Placeholder: "Pick a date",
    Sizing:      gui.FillFit,
})
```

**DatePickerRoller** provides a drum/slot-machine style date entry suited to
touch interfaces:

```go
gui.DatePickerRoller(gui.DatePickerRollerCfg{
    ID:           "roller",
    Focusable:    true, // Roller stays opt-in
    SelectedDate: app.RollerDate,
    OnChange: func(date time.Time, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).RollerDate = date
    },
})
```

The roller keeps no date: `OnChange` reports the new one and you pass it back as
`SelectedDate`. Its context has no `Layout` and a nil `Event`. With `Focusable`
and an `ID`, Up and Down change the day, Shift the year and Alt the month. A
click on a row moves the drum by that many rows.

---

## ColorPicker

`gui.ColorPicker(gui.ColorPickerCfg{...})` provides RGBA color selection. An
optional HSL view can be toggled at runtime.

```go
gui.ColorPicker(gui.ColorPickerCfg{
    ID:      "fill-color",
    Color:   app.SelectedColor,
    ShowHSL: app.ShowHSL,
    OnColorChange: func(color gui.Color, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).SelectedColor = color
    },
})
```

---

## ThemePicker

`gui.ThemePicker(gui.ThemePickerCfg{...})` is a specialized selector for
switching between registered themes at runtime. The showcase uses it in the
top-right corner.

```go
gui.ThemePicker(gui.ThemePickerCfg{
    ID:          "app-theme",
    Focusable:   true, // ThemePicker stays opt-in
    FloatAnchor: gui.FloatTopRight,
    FloatTieOff: gui.FloatBottomRight,
    OnSelect: func(name string, ctx gui.EventCtx) {
        if theme, ok := gui.ThemeGet(name); ok {
            gui.SetTheme(theme)
        }
    },
})
```

See [Theming](Theming) for how themes are defined and registered.

---

## InputDate

`gui.InputDate(gui.InputDateCfg{...})` combines a text field for date entry with
an attached dropdown calendar. Accepts direct keyboard input (parsed per the
current locale's date format) or selection from the DatePicker.

```go
gui.InputDate(gui.InputDateCfg{
    ID:           "birth-date",
    Date:         app.BirthDate,
    OnSelect: func(dates []time.Time, ctx gui.EventCtx) {
        if len(dates) > 0 {
            gui.State[App](ctx.Window).BirthDate = dates[0]
        }
    },
})
```

Constraints (`AllowedWeekdays`, `AllowedMonths`, `AllowedYears`, `AllowedDates`,
`MinDate`, `MaxDate`, `DateDisabled`) and `DayStyle` carry through to the
embedded DatePicker. Typed text that names a disabled day is refused, as a
malformed date is. When a constraint list is non-empty, a day must match
every stated list.

The value is controlled: `Dates` wins over the single `Date` (used while
`Dates` is empty), and `OnSelect` reports every pick and typed commit for
the app to store and pass back. Changing `Date` or `Dates` replaces the
field text, and clearing them clears the field. With `SelectMultiple` and
several dates selected, the field shows a localized count ("3 dates
selected") instead of date text. `ReadOnly` keeps the field focusable and
selectable but blocks typing and never opens the calendar; `Disabled`
removes interaction entirely. `NoMinWidthFloor` drops the theme's field
minimum width for fields that must fit a narrow box, such as grid cell
editors.

Keyboard: the field is one tab stop. Down or Alt+Down in the text field opens
the calendar on the field's date (today when empty) and moves focus to its days.
Arrows and Home/End move, Enter or Space picks, and Escape closes. A keyboard
pick or Escape gives focus back to the text field. A multi-date field has no
text field, so Tab stops on its calendar icon, and Enter or Space opens it. In
the text field, Enter commits a typed date and then calls `OnEnter`; Escape,
with the calendar closed, drops a typed date that was not committed. `OnKeyDown`
gets the keys the field does not use.

---

## InputGroup

`gui.InputGroup(gui.InputGroupCfg{...})` joins form controls into one shape — an
`Input`, `Select`, `Button`, or text addon side by side with a single rounded
border and a 1px divider at each seam:

```go
gui.InputGroup(gui.InputGroupCfg{
    ID: "price",
    Segments: []gui.InputGroupSegment{
        gui.InputGroupText(gui.InputGroupTextCfg{Text: "$"}),
        gui.InputGroupInput(gui.InputCfg{Text: app.Amount}),
        gui.InputGroupButton(gui.ButtonCfg{Content: []gui.View{
            gui.Text(gui.TextCfg{Text: "Pay"}),
        }, OnClick: onPay}),
    },
})
```

Segments keep their own tab stops; the group shows the focus border and ring
while any segment holds focus. The group `ID` scopes segment IDs
(`price:amount`). `InputGroupCfg.ID` is still required.
