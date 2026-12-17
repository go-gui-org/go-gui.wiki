# Theming

Go-gui's theme system controls every visual dimension of the framework: colors,
typography, spacing, border radius, scrollbar size, and more. Themes are values,
not classes — you can build, swap, and generate them at runtime.

---

## Built-in themes

Two preset themes are exported. Border/padding variants are derived with
`WithBorders` and `WithPadding`:

| Variable         | Description                           |
| ---------------- | ------------------------------------- |
| `gui.ThemeDark`  | Dark background, borderless (default) |
| `gui.ThemeLight` | Light background, borderless          |

```go
gui.SetTheme(gui.ThemeDark.WithBorders(true))  // dark bordered
gui.SetTheme(gui.ThemeLight.WithPadding(false)) // light, no padding
```

Eight presets are registered by name in the theme registry — `dark`, `light`,
`macos`, `macos-dark`, `gnome`, `gnome-dark`, `windows`, `windows-dark`.
(`WithBorders`/`WithPadding` derive variants in memory; they do not register new
names.)

```go
if theme, ok := gui.ThemeGet("macos-dark"); ok {
    gui.SetTheme(theme)
}
```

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

The `Theme` struct exposes named text styles by purpose (see
`docs/typography.md` in the framework repo). The numbered rungs (`N1`–`N6`,
`B1`–`B6`, …) were removed in v0.78; `.Roman()` is now `.Regular()`:

| Token                                           | Purpose                                |
| ----------------------------------------------- | -------------------------------------- |
| `TextStyleDisplay`                              | Largest heading                        |
| `TextStyleTitle`                                | Section title                          |
| `TextStyleTitleSmall`                           | Small title                            |
| `TextStyleBodyLarge`                            | Large body                             |
| `TextStyleBody`                                 | Default body text                      |
| `TextStyleBodySmall`                            | Small body                             |
| `TextStyleCaption`                              | Caption / helper text                  |
| `TextStyleCaptionSmall`                         | Smallest caption                       |
| `TextStyleCode` (+ Small/Tiny)                  | Monospace                              |
| `TextStyleIcon*`                                | Icon glyphs (XLarge → Tiny)            |
| `TextStyleSecondary/Label/Disabled/Placeholder` | De-emphasis roles                      |
| `TextStyleLink`                                 | Underlined body text for links (v0.82) |
| `TextStyleError/Success/Warning`                | Status lines at body size (v0.82)      |

Use them on any `Text` or `Input`:

```go
t := gui.CurrentTheme()

gui.Label("Section header", t.TextStyleTitle)
gui.Label("Body paragraph", t.TextStyleBody)
gui.Label("Caption",        t.TextStyleBodySmall)
```

Face modifiers are methods on `TextStyle`: `.Bold()`, `.Italic()`, `.Regular()`
(order-independent, idempotent). `theme.Mono(style)` applies the monospace
family with optical compensation.

---

## The `Opt[T]` pattern — and the `Spacing` / `Radius` / `Border` roles

Widget config structs use `Opt[T]` for plain numeric fields. A zero value means
"use the theme default". `gui.SomeF(v)` or `gui.Some(v)` provides an explicit
override.

Spacing, corner radius, and border width are different: they use self-flagging
role types that follow the theme (v0.82). A role resolves against the active
theme at build time, so a custom `ThemeCfg` moves every widget that names a
role:

```go
gui.Button(gui.ButtonCfg{
    // padding, radius, and border from theme — no override needed
    Padding: gui.NewPadding(8, 20, 8, 20), // explicit padding
    Radius:  gui.RadiusMedium,             // theme role, not a number
    Spacing: gui.SpacingMedium,            // theme role, not a number
})
```

| Type          | Roles (follow theme)                                                              | Fixed (ignore theme)        |
| ------------- | --------------------------------------------------------------------------------- | --------------------------- |
| `gui.Spacing` | `SpacingTight` (2), `SpacingSmall` (6), `SpacingMedium` (14), `SpacingLarge` (28) | `SpacingPx(n)`, `NoSpacing` |
| `gui.Radius`  | `RadiusSmall`, `RadiusMedium`, `RadiusLarge`                                      | `RadiusPx(n)`, `NoRadius`   |
| `gui.Border`  | `BorderThin` (theme `SizeBorder`)                                                 | `BorderPx(n)`, `NoBorder`   |

Read a role with `.Or(default)` instead of `.Get(default)`. The
`ergonomics-audit -mode spacing` gate flags raw numbers in these fields — use a
role unless the geometry is fixed (a circle, a hairline).

`0` is a real choice for scrollbar insets, so `ScrollbarCfg.GapEdge`/`GapEnd`
stay `Opt[float32]` — write `gui.SomeF(0)` for "none". (`Table` is the
exception: its `SizeBorder` is a plain `float32` applied as-is.)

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

`ColorSet` has eight slots — `Base`, `Hover`, `Click`, `Focus`, `Selected`,
`Disabled`, `Border`, `BorderFocus`. `Base` backs the interactive states when
they are unset, so `ColorSet{Base: c}` gives a widget that does not react to the
pointer while keeping its themed border. `Flat(c)` additionally pins both
borders, which is what makes it visually inert rather than merely uniform — and
it leaves `Selected`/`Disabled` unset by design.

A selected row fills from `Selected` (hover/press derive one OKLCH lightness
step from it, like every other state). A disabled fill paints `Disabled`
as-given with no half-alpha dim. Pick one state programmatically with
`Colors.Pick(state)` after `Colors.Resolved(theme)`.

Anything left unset falls through to the theme, and an unassigned `ColorSet`
changes nothing.

Two rules worth knowing:

- **`Colors` is the only spelling.** The flat per-state `Cfg` fields
  (`ColorHover`, `ColorFocus`, `ColorBorder`, …) were deleted across twelve
  widgets in v0.78 — set `Colors.Hover`, `Colors.BorderFocus`, etc. directly.
  `Color` stays, but it sets only the resting fill: hover, press and focus come
  from `Colors.Base` when set, else the theme. When both are set, `Color` wins
  for the resting fill.
- **Colors are plain `Color`, not `Opt[Color]`.** `Color` already tracks whether
  it was set, so `gui.ColorTransparent` is a real choice and `Color{}` means
  "unspecified".

`ColorSet` is on eighteen widgets — `Button`, `Switch`, `Checkbox`, `Radio`,
`DatePicker`, `InputDate`, `Input`, `NumericInput`, `Select`, `Combobox`,
`Listbox`, `VirtualList`, `Tree`, `Slider`, `ContextMenu`, `Menubar`, `Table`,
`ExpandPanel` — plus the secondary sets (`ColorsTab`, `ColorsCrumb`,
`ColorsRow`, `ColorsHeader`, …). `Color` sets the resting color and leaves
hover, click and focus to the theme — it does **not** pin them. Only `Flat(c)`
does that, which is the point of having it.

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

`ThemePickerCfg.Icon` (`gui.IconCfg`) replaces the palette glyph, for example
`Icon: gui.IconCfg{Glyph: gui.IconMoon}`. A plain `Combobox` also makes a theme
switcher: set `Items` to `gui.ThemeRegisteredNames()` and, in `OnSelect`, call
`gui.ThemeGet` and `ctx.Window.SetTheme`.

---

## Custom themes with `ThemeMaker`

`gui.ThemeMaker(cfg gui.ThemeCfg) gui.Theme` builds a complete theme from a
config struct. Every sizing, color, and typography decision is derived from a
small set of seed values:

```go
cfg := gui.ThemeDark.Cfg             // start from a known baseline
cfg.ColorSelect = gui.Hex("#7C5CFF") // accent colour
cfg.SizeBorder  = 1.5
cfg.RadiusMedium = 6
myTheme := gui.ThemeMaker(cfg)
gui.SetTheme(myTheme)
```

Per-widget geometry patches apply one override to a whole widget class
(`ButtonPatch`, `InputPatch`, `SelectPatch`, `DialogPatch`, `ContainerPatch`,
and `MenuPatch` for every menu surface):

```go
gui.SetTheme(gui.ThemeDark.With(gui.ButtonPatch{Radius: gui.RadiusPx(2)}))
```

Patches hold padding, border, and radius (`MenuPatch` also item padding, item
radius and item spacing); colors stay with `WithColors`. An unknown patch type
panics. Sibling packages store their own style values with `gui.WithExt` /
`gui.Ext`, and custom themes register by name with `gui.ThemeRegister` so
`ThemePicker` lists them.

Read resolved colors from the built `Theme` (`theme.ColorSeparator`), not
from `Theme.Cfg`: the Cfg holds only what the theme stated, and `ThemeMaker`
fills the derived slots in. Unset `ColorBorderFocus` resolves to
`ColorSelect`, and unset `ColorSeparator` resolves to `ColorBorder` (or
transparent when neither is set). The other surface fields —
`ColorBackground`, `ColorPanel`, `ColorInterior` (the inset fill),
`ColorHover`, `ColorFocus`, `ColorActive` (the pressed/active fill) — have
no fallback: a theme that does not state them leaves them unset. The
status colors `ColorSuccess`, `ColorWarning` and `ColorError` are tuned as
fills, near 3:1; status text uses the derived `TextStyleSuccess`,
`TextStyleWarning` and `TextStyleError` roles, moved to readable contrast.
`ThemeCfg.Name` is a display name only: names are not unique, so never key
behaviour on it. The full token map is `docs/theme-tokens.md` in the
go-gui repo.

Sizing tokens work the same way: built-in themes seed every rung, so state
only the rung you move. The padding ladder (`Padding`, `PaddingSmall` to
`PaddingLarge`) sizes the inside of things and the spacing ladder
(`SpacingTight` to `SpacingLarge`) the gap between them; `SizeBorder` is a
plain pixel width where zero legitimately means no border. The text size
ladder is the exception: an unset rung derives from `TextStyleDef.Size`,
so setting the body size alone completes it. `TitlebarDark` asks the
native platform for a dark (or, when false, light) titlebar appearance;
platforms without titlebar styling ignore it.

---

## System appearance and transitions

```go
w.FollowSystemAppearance(gui.ThemeLight, gui.ThemeDark) // pin to OS setting
w.StopFollowSystemAppearance()                          // explicit SetTheme ends it
w.SetThemeTransition(300 * time.Millisecond)            // fade colors on switch
```

`FollowSystemAppearance(light, dark)` re-pins on every OS light/dark change
until an explicit `SetTheme` ends following. The transition fades only colors —
sizes and radii switch on the first frame so layout never re-runs mid-fade.
Backends report `PrefersReducedMotion`; the fade snaps when the OS asks for
reduced motion. See `docs/theme-tokens.md` for the stable text-role contract.

---

## Seed-color theme generation

The showcase demonstrates runtime theme generation from a single seed color.
Pick a color and a palette strategy. The framework derives all accent,
background, and text colors:

| Strategy     | Palette rule                   |
| ------------ | ------------------------------ |
| `complement` | Seed + complementary hue       |
| `analogous`  | Seed + one adjacent hue (+30°) |
| `triadic`    | Three evenly-spaced hues       |
| `warm`       | Seed shifted toward warm tones |
| `cool`       | Seed shifted toward cool tones |

(`mono` — variations of the seed hue — is the showcase's default when no other
strategy is picked.)

```go
// Showcase helper (examples/showcase/demo_theme.go), not part of gui:
cfg := generateThemeCfg(
    seedColor, // gui.Color — the starting hue
    "complement",
    true,      // isDark
    0,         // tint factor (0–100)
    textColor, // override text colour (or zero gui.Color)
    sizes,     // themeGenSizes — corner radius, border width, …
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
if c, ok := gui.ColorFromHex("#3a86ff"); ok {
    // use c
}
gui.ColorFromHSV(h, s, v)
gui.White
gui.Black
```

Colors combine with `Add`/`Sub`/`Over`, fade with `WithOpacity`, and convert
to/from HSV with `ToHSV`/`FromHSV` — useful when deriving palette variants
programmatically.
