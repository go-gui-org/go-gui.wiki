# Widgets

Go-Gui ships 50+ built-in widgets organized into seven categories. Every widget
factory returns a `View`. Widgets compose freely — a button can contain an icon,
a row, or a whole sub-layout.

Most config fields inherit the theme default when left at their zero value.
`Padding`, `Color`, `Sizing`, `Spacing`, `Radius` and `Border` carry their own
"set" mark, so build them with their constructors or roles (`gui.PadAll`,
`gui.RGB`, `gui.FillFit`, `gui.SpacingMedium`, `gui.RadiusMedium`,
`gui.BorderThin`), never with a struct literal. `Opt[T]` is only for a primitive
whose zero is a real choice: pass `gui.SomeF(v)` there. The
[Common Types](https://github.com/go-gui-org/go-gui/blob/main/docs/common-types.md)
page explains each of these types; see also [Theming](Theming) and
[Architecture](Architecture).

Thin wrappers cover the common cases: `gui.SimpleWindow` for window setup,
`gui.Label` for `Text`, `gui.TextButton` / `gui.TextButtonVariant` for `Button`,
`gui.LabeledCheckbox` / `gui.LabeledSwitch` for booleans. The tables below show
the full-form factories.

For a live, interactive reference run the showcase:

```bash
go run ./examples/showcase/
```

---

## Input

Text fields, date pickers, numeric inputs, and anything the user types into or
activates directly.

| Widget       | Factory                         | Description                                                        |
| ------------ | ------------------------------- | ------------------------------------------------------------------ |
| Button       | `Button(ButtonCfg)`             | Clickable container — holds arbitrary child views                  |
| Input        | `Input(InputCfg)`               | Single-line text field; password, phone, expiry masking, multiline |
| NumericInput | `NumericInput(NumericInputCfg)` | Numeric field with locale, currency/percent modes, min/max         |
| Slider       | `Slider(SliderCfg)`             | Min/max range picker (custom `Look` supported)                     |
| InputDate    | `InputDate(InputDateCfg)`       | Typed date field with embedded picker                              |
| ColorPicker  | `ColorPicker(ColorPickerCfg)`   | RGBA color picker with optional HSL view                           |
| Form         | `Form(FormCfg)`                 | Validates its fields on edit, blur and submit; submits on Enter    |
| ThemePicker  | `ThemePicker(ThemePickerCfg)`   | Runtime theme switcher                                             |
| InputGroup   | `InputGroup(InputGroupCfg)`     | Joined Input/Select/Button/text segments, one border               |

→ [Input widgets in depth](Widgets-Input)

---

## Selection

Controls for choosing one or more values from a set.

| Widget           | Factory                                           | Description                                                                   |
| ---------------- | ------------------------------------------------- | ----------------------------------------------------------------------------- |
| Checkbox         | `Checkbox(CheckboxCfg)`                           | Boolean checkbox                                                              |
| Switch           | `Switch(SwitchCfg)`                               | On/off toggle switch                                                          |
| ToggleButton     | `ToggleButton(ToggleButtonCfg)`                   | Button that stays pressed while on (toolbar toggles)                          |
| Radio            | `Radio(RadioCfg)`                                 | Single-choice radio button                                                    |
| RadioButtonGroup | `RadioButtonGroupColumn/Row(RadioButtonGroupCfg)` | Coordinated radio group (vertical / horizontal)                               |
| ToggleGroup      | `ToggleGroupColumn/Row(ToggleGroupCfg)`           | Options sharing one selection: radios, checkboxes, switches or toggle buttons |
| SegmentedControl | `SegmentedControl(SegmentedControlCfg)`           | Compact 2–6 option track, one tab stop                                        |
| Select           | `Select(SelectCfg)`                               | Single or multi-select dropdown (`Items` or label/value `Options`)            |
| Combobox         | `Combobox(ComboboxCfg)`                           | Editable dropdown with typeahead                                              |
| Listbox          | `Listbox(ListboxCfg)`                             | Virtualized list, reorderable                                                 |

→ [Selection widgets in depth](Widgets-Selection)

---

## Display

Read-only content rendering.

| Widget     | Factory                     | Description                                                    |
| ---------- | --------------------------- | -------------------------------------------------------------- |
| Text       | `Text(TextCfg)`             | Styled text — wrapping, gradients, rotation, affine transforms |
| Image      | `Image(ImageCfg)`           | Raster image                                                   |
| Svg        | `Svg(SvgCfg)`               | SVG vector image                                               |
| Markdown   | `w.Markdown(MarkdownCfg)`   | Rendered Markdown                                              |
| RTF        | `RTF(RTFCfg)`               | Rendered RTF                                                   |
| Badge      | `Badge(BadgeCfg)`           | Notification count badge                                       |
| DrawCanvas | `DrawCanvas(DrawCanvasCfg)` | Custom-draw surface (shapes, text, images)                     |
| Rectangle  | `Rectangle(RectangleCfg)`   | Styled rectangle (gradient, shadow, shader)                    |

→ [Display widgets in depth](Widgets-Display)

---

## Data

Structured data views.

| Widget           | Factory                                 | Description                                                      |
| ---------------- | --------------------------------------- | ---------------------------------------------------------------- |
| Table            | `Table(TableCfg)`                       | Static data table (no sorting; use DataGrid for sort/filter)     |
| DataGrid         | `datagrid.New(w, DataGridCfg)`          | Virtualized grid with sorting, filtering, inline editing, export |
| Tree             | `Tree(TreeCfg)`                         | Hierarchical tree view with lazy-load support                    |
| DatePicker       | `DatePicker(DatePickerCfg)`             | Calendar date picker; single or multi-select                     |
| DatePickerRoller | `DatePickerRoller(DatePickerRollerCfg)` | Drum-style date roller                                           |

→ [Data widgets in depth](Widgets-Data)

---

## Navigation

Structural navigation controls.

| Widget         | Factory                             | Description                   |
| -------------- | ----------------------------------- | ----------------------------- |
| TabBar         | `TabBar(TabBarCfg)`                 | Strip of tabs; reorderable    |
| Breadcrumb     | `Breadcrumb(BreadcrumbCfg)`         | Navigational breadcrumb trail |
| Menubar        | `Menubar(w, MenubarCfg)`            | Application menu bar          |
| ContextMenu    | `ContextMenu(w, ContextMenuCfg)`    | Right-click context menu      |
| Popover        | `Popover(w, PopoverCfg)`            | Floating panel by a trigger   |
| MenuButton     | `MenuButton(w, MenuButtonCfg)`      | Button that opens a menu      |
| SidePanel      | `SidePanel(SidePanelCfg)`           | Animated slide-out panel      |
| CommandPalette | `CommandPalette(CommandPaletteCfg)` | Fuzzy-search command palette  |

→ [Navigation widgets in depth](Widgets-Navigation)

---

## Feedback

Status indicators, notifications, and overlays.

| Widget      | Factory                          | Description                                             |
| ----------- | -------------------------------- | ------------------------------------------------------- |
| ProgressBar | `ProgressBar(ProgressBarCfg)`    | Determinate or indeterminate progress bar               |
| Pulsar      | `Pulsar(PulsarCfg, w)`           | Animated icon pulse for loading states                  |
| ThinkingOrb | `ThinkingOrb(ThinkingOrbCfg)`    | Nine dotted 3D AI loading states (+ `ThinkingOrbLabel`) |
| SvgSpinner  | `SvgSpinner(SvgSpinnerCfg)`      | 106 built-in animated SVG spinners                      |
| MathSpinner | `MathSpinner(MathSpinnerCfg, w)` | Parametric-curve animated spinner                       |
| Skeleton    | `Skeleton(SkeletonCfg)`          | Shimmer loading placeholder                             |
| Toast       | `w.Toast(ToastCfg)`              | Transient notification                                  |
| Dialog      | `w.Dialog(DialogCfg)`            | Modal dialog (`CustomView` for live bodies)             |
| WithTooltip | `WithTooltip(w, WithTooltipCfg)` | Hover tooltip wrapper                                   |

→ [Feedback widgets in depth](Widgets-Feedback)

---

## Layout containers

See [Layouts](Layouts) for the full layout system documentation.

| Container     | Factory                           | Description                      |
| ------------- | --------------------------------- | -------------------------------- |
| Row           | `Row(ContainerCfg)`               | Horizontal flex container        |
| Column        | `Column(ContainerCfg)`            | Vertical flex container          |
| Wrap          | `Wrap(ContainerCfg)`              | Flow-wrap container              |
| Canvas        | `Canvas(ContainerCfg)`            | Absolute-position canvas         |
| Circle        | `Circle(ContainerCfg)`            | Circular clipping container      |
| Rectangle     | `Rectangle(RectangleCfg)`         | Styled rectangle                 |
| ExpandPanel   | `ExpandPanel(ExpandPanelCfg)`     | Collapsible accordion section    |
| Splitter      | `Splitter(SplitterCfg)`           | Resizable two-pane split         |
| DockPanel     | `DockPanel(DockPanelCfg)`         | Drag-and-drop dock areas         |
| OverflowPanel | `OverflowPanel(OverflowPanelCfg)` | Overflowing children with scroll |
| RotatePanel   | `RotatePanel(RotatePanelCfg)`     | Quarter-turn rotation            |

→ [Layouts in depth](Layouts)
