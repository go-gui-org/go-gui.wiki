# Display Widgets

Display widgets render read-only content. They have no edit state. Output
depends only on the data passed in each frame.

---

## Text

`gui.Text(gui.TextCfg{...})` is the primary text widget. It supports wrapping,
multiple text styles, and advanced rendering via the `go-glyph` engine:
gradients, outlines, rotation, and arbitrary affine transforms. For a plain
string and style, `gui.Label(text, style)` is the thin wrapper (zero `TextStyle`
takes the theme default).

### Basic usage

```go
gui.Text(gui.TextCfg{
    Text:      "Hello, world!",
    TextStyle: gui.CurrentTheme().TextStyleBody,
})
```

### Wrapping

```go
gui.Text(gui.TextCfg{
    Text:      longParagraph,
    Mode:      gui.TextModeWrap,
    TextStyle: gui.CurrentTheme().TextStyleBody,
})
```

### Gradient text

```go
gui.Text(gui.TextCfg{
    Text: "Rainbow",
    TextStyle: gui.TextStyle{
        Size: 28,
        Gradient: &glyph.GradientConfig{
            Kind:   glyph.GradientHorizontal,
            Colors: []glyph.GradientStop{
                {Color: gui.RGBA(255, 0, 0, 255), Position: 0},
                {Color: gui.RGBA(0, 0, 255, 255), Position: 1},
            },
        },
    },
})
```

### Rotated text

```go
gui.Text(gui.TextCfg{
    Text: "Rotated",
    TextStyle: gui.TextStyle{
        Size:            18,
        RotationRadians: 0.35,
    },
})
```

### Typography tokens

Themes expose text styles by purpose — see [Theming](Theming) for the full
table:

- **Display / Title / TitleSmall** — headings
- **BodyLarge / Body / BodySmall** — readable content
- **Caption / CaptionSmall** — helper text
- **Code (+ Small/Tiny), Icon (XLarge → Tiny)** — monospace and icon glyphs
- **Secondary / Label / Disabled / Placeholder** — de-emphasis roles
- **Link / Error / Success / Warning** — purpose roles at body size

Access them via `gui.CurrentTheme().TextStyleBody`. Face modifiers are methods:
`.Bold()`, `.Italic()`, `.Regular()`.

---

## Image

`gui.Image(gui.ImageCfg{...})` renders a raster image loaded from a file or byte
slice.

```go
gui.Image(gui.ImageCfg{
    Path:   "assets/logo.png",
    Width:  120,
    Height: 120,
    Sizing: gui.FixedFixed,
})
```

---

## Svg

`gui.Svg(gui.SvgCfg{...})` renders an SVG file using go-gui's full SVG pipeline:
CSS cascade, path tessellation, and GPU rendering. The pipeline is
security-hardened (external entity loading and recursive `<use>` loops are
disabled).

```go
gui.Svg(gui.SvgCfg{
    Path:   "assets/icon.svg",
    Width:  48,
    Height: 48,
    Sizing: gui.FixedFixed,
})
```

For drawing SVG-like shapes procedurally at runtime, see `DrawCanvas` in
[Graphics](Graphics).

---

## Markdown

`w.Markdown(gui.MarkdownCfg{...})` renders a Markdown string using the current
theme's typography. Headings, emphasis, code spans, and lists are all supported.

```go
w.Markdown(gui.MarkdownCfg{
    Text:   readmeContent,
    Sizing: gui.FillFit,
})
```

Note the method is on `*gui.Window` (`w.Markdown`) rather than a package-level
function. This gives the widget access to the theme and text measurement
services.

**Custom block rendering** — `MarkdownCfg.RenderBlock(w, el)` overrides
rendering per block: return a `View` and `true` to replace the block (or nil to
drop it), `false` to keep the default. The hook runs every frame over cached
blocks, so it must be cheap and pure — build `View` structs, do not fetch or
parse. It runs during `GenerateLayout` under the frame lock: no window-mutating
calls, `QueueCommand` for those. Hook writers own their IDs: compose with
`ScopeID(el.DocID, …)`.

---

## RTF

`gui.RTF(gui.RtfCfg{...})` renders Rich Text Format content, useful when
displaying content from external sources that produce RTF.

```go
gui.RTF(gui.RtfCfg{
    Text:   rtfString,
    Sizing: gui.FillFit,
})
```

---

## Badge

`gui.Badge(gui.BadgeCfg{...})` renders a small count indicator typically
overlaid on another widget (an icon or avatar).

```go
gui.Badge(gui.BadgeCfg{
    Count: app.UnreadCount,
    Content: []gui.View{
        gui.Svg(gui.SvgCfg{Path: "assets/bell.svg", Width: 24, Height: 24}),
    },
})
```

The badge floats in the top-right corner of its `Content` children.

---

## DrawCanvas

`gui.DrawCanvas(gui.DrawCanvasCfg{...})` gives you a surface for custom
procedural drawing: polylines, filled polygons, arcs, circles, and text. The
canvas is rendered via the same GPU pipeline as the rest of the framework and
can receive keyboard focus.

```go
gui.DrawCanvas(gui.DrawCanvasCfg{
    ID:       "chart",
    Focusable:  true,
    Width:    400,
    Height:   300,
    Sizing:   gui.FixedFixed,
    Draw: func(dc *gui.DrawContext) {
        dc.Polyline([]float32{10, 10, 100, 80, 200, 30},
            gui.RGBA(100, 180, 255, 255), 2)
    },
})
```

For a deeper treatment of canvas drawing, gradients, shaders, and visual effects
see [Graphics](Graphics).

---

## Rectangle

`gui.Rectangle(gui.RectangleCfg{...})` draws a solid or outlined decorative
shape. Supports gradients, box shadows, and custom shaders. Useful for color
swatches, separator bars, and background panels.

```go
// Filled rectangle
gui.Rectangle(gui.RectangleCfg{
    Width:  200,
    Height: 4,
    Color:  gui.RGBA(100, 180, 255, 255),
})

// Rectangle with gradient and shadow
gui.Rectangle(gui.RectangleCfg{
    Width:    200,
    Height:   80,
    Radius:   8,
    Gradient: &gui.GradientDef{
        Direction: gui.GradientToRight,
        Stops: []gui.GradientStop{
            {Color: gui.RGBA(100, 100, 255, 255), Pos: 0},
            {Color: gui.RGBA(255, 100, 100, 255), Pos: 1},
        },
    },
    Shadow:   &gui.BoxShadow{BlurRadius: 8, Color: gui.RGBA(0, 0, 0, 40)},
})
```

---

## Image helpers

`gui.ValidateImagePath(fileName string) error` checks that an image path is safe
(no parent traversal) and has a supported extension (`.png`, `.jpg`, `.jpeg`).
Call it before you load a user-supplied image path.

`gui.ValidateImageExtension(fileName string) error` checks only the extension —
useful after already sanitizing the path separately.

```go
if err := gui.ValidateImagePath(userFile); err != nil {
    w.Notify("Invalid image", err.Error())
    return
}
img := gui.Image(gui.ImageCfg{Path: userFile, Width: 128, Height: 128})
```
