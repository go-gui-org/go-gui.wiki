# Theming

Go-gui's theme system controls every visual dimension of the framework: colors,
typography, spacing, border radius, scrollbar size, and more. Themes are values,
not classes — you can build, swap, and generate them at runtime.

---

## Built-in themes

Three preset themes are exported. Border/padding variants are derived with
`WithBorders` and `WithPadding`:

| Variable         | Description                           |
| ---------------- | ------------------------------------- |
| `gui.ThemeDark`  | Dark background, borderless (default) |
| `gui.ThemeLight` | Light background, borderless          |
| `gui.ThemeBlue`  | Blue-dark background, borderless      |

```go
gui.SetTheme(gui.ThemeDark.WithBorders(true))  // dark bordered
gui.SetTheme(gui.ThemeLight.WithPadding(false)) // light, no padding
```

All variants — `dark`, `dark-bordered`, `dark-no-padding`, `light`,
`light-bordered`, `light-no-padding`, `blue`, `blue-dark-bordered` — are also
registered by name in the theme registry (`gui.ThemeGet("dark-bordered")`).

Set the theme once before creating windows — or swap it at runtime per window:

```go
// At startup (global)
gui.SetTheme(gui.ThemeDark.WithBorders(true))

// Per-window, from any callback
w.SetTheme(gui.ThemeLight)

// Read the active theme anywhere
t := gui.CurrentTheme()
```

---

## Typography tokens

The `Theme` struct exposes named text styles in six sizes (1 = largest, 6 =
smallest):

| Token             | Weight      | Size          |
| ----------------- | ----------- | ------------- |
| `N1` … `N6`       | Normal      | XLarge → Tiny |
| `B1` … `B6`       | Bold        | XLarge → Tiny |
| `I1` … `I6`       | Italic      | XLarge → Tiny |
| `BI1` … `BI6`     | Bold italic | XLarge → Tiny |
| `M1` … `M6`       | Monospace   | XLarge → Tiny |
| `Icon1` … `Icon6` | Icon glyphs | XLarge → Tiny |

Use them on any `Text` or `Input`:

```go
t := gui.CurrentTheme()

gui.Text(gui.TextCfg{Text: "Section header",  TextStyle: t.B2})
gui.Text(gui.TextCfg{Text: "Body paragraph",  TextStyle: t.N3})
gui.Text(gui.TextCfg{Text: "Caption",         TextStyle: t.N5})
```

---

## The `Opt[T]` pattern

Widget config structs use `Opt[T]` for all numeric and stylistic fields. A zero
value means "use the theme default". `gui.SomeF(v)` or `gui.Some(v)` provides an
explicit override:

```go
gui.Button(gui.ButtonCfg{
    // radius and border from theme — no override needed
    Padding: gui.SomeP(8, 20, 8, 20),   // explicit padding
    Radius:  gui.SomeF(4),              // explicit corner radius
})
```

This makes widgets look consistent by default without requiring every call site
to repeat spacing constants. `0` is a real choice for borders and scrollbar
insets, so `SizeBorder` and `ScrollbarCfg.GapEdge`/`GapEnd` are `Opt[float32]`
defaulting to the theme (`SizeScrollbarGap`/ `SizeScrollbarGapEnd`) — write
`gui.SomeF(0)` for "none". (`Table` is the exception: its `SizeBorder` is a
plain `float32` applied as-is.)

---

## Per-widget color sets

A widget that should keep one appearance through hover, press and focus used to
mean assigning six `Color*` fields. `ColorSet` groups them, and `Flat` covers
that case in a line:

```go
gui.Button(gui.ButtonCfg{
    ID:     "add-todo",
    Colors: gui.Flat(colorAccent),
})
```

`ColorSet` has six fields — `Base`, `Hover`, `Click`, `Focus`, `Border`,
`BorderFocus`. `Base` backs the three interactive states when they are unset, so
`ColorSet{Base: c}` gives a widget that does not react to the pointer while
keeping its themed border. `Flat(c)` additionally pins both borders, which is
what makes it visually inert rather than merely uniform.

Anything left unset falls through to the theme, and an unassigned `ColorSet`
changes nothing.

Two rules worth knowing:

- **An assigned flat `Color*` field wins over the `ColorSet`.** The direction is
  deliberate: code that sets flat fields today must keep its current appearance
  when a `ColorSet` arrives from a preset or a half-finished edit.
- **Colors are plain `Color`, not `Opt[Color]`.** `Color` already tracks whether
  it was set, so `gui.ColorTransparent` is a real choice and `Color{}` means
  "unspecified".

`ColorSet` is on the six widgets that carried the full set of state colors —
`Button`, `Switch`, `Toggle`, `Radio`, `InputDate`, `DatePicker`. On those, the
old `ColorHover` / `ColorFocus` / `ColorClick` / `ColorBorder` /
`ColorBorderFocus` fields are gone; `Color` stays. Widgets that only ever had
one or two of those fields keep them as they were.

`Color` sets the resting color and leaves hover, click and focus to the theme —
it does **not** pin them. Only `Flat(c)` does that, which is the point of having
it.

---

## ThemePicker

`gui.ThemePicker(gui.ThemePickerCfg{...})` is a built-in widget that lets users
switch between registered themes at runtime. Drop it into a settings panel:

```go
gui.ThemePicker(gui.ThemePickerCfg{
    ID:        "theme-picker",
    Focusable: true, // ThemePicker stays opt-in (other inputs are default-on)
    Sizing:    gui.FillFit,
})
```

ThemePicker automatically lists every theme registered with the framework.

---

## Custom themes with `ThemeMaker`

`gui.ThemeMaker(cfg gui.ThemeCfg) gui.Theme` builds a complete theme from a
config struct. Every sizing, color, and typography decision is derived from a
small set of seed values:

```go
cfg := gui.ThemeDarkCfg          // start from a known baseline
cfg.ColorSelect = gui.Color{...} // accent colour
cfg.SizeBorder  = 1.5
cfg.Radius       = 6
myTheme := gui.ThemeMaker(cfg)
gui.SetTheme(myTheme)
```

---

## Seed-color theme generation

The showcase demonstrates runtime theme generation from a single seed color.
Pick a color and a palette strategy. The framework derives all accent,
background, and text colors:

| Strategy     | Palette rule                   |
| ------------ | ------------------------------ |
| `mono`       | Variations of the seed hue     |
| `complement` | Seed + complementary hue       |
| `analogous`  | Seed + two adjacent hues       |
| `triadic`    | Three evenly-spaced hues       |
| `warm`       | Seed shifted toward warm tones |
| `cool`       | Seed shifted toward cool tones |

```go
cfg := generateThemeCfg(
    seedColor,      // gui.Color — the starting hue
    "complement",   // strategy string
    true,           // isDark
    0,              // tint factor (0–100)
    textColor,      // override text colour (or zero)
    6,              // corner radius
    1.5,            // border width
)
w.SetTheme(gui.ThemeMaker(cfg))
```

`generateThemeCfg` is the helper shown in the showcase (`demo_theme.go`). In
your own application you can call `gui.ThemeMaker` directly with any `ThemeCfg`
you construct.

---

## Color utilities

`gui.Color` is an RGBA struct. Useful constructors:

```go
gui.ColorFromHex("#3a86ff")
gui.ColorFromHSV(h, s, v)
gui.White
gui.Black
```

Colors can be blended, lightened, darkened, and converted to/from HSV — useful
when deriving palette variants programmatically.
