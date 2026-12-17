# Graphics

Go-gui exposes two paths to custom rendering. `DrawCanvas` handles
immediate-mode procedural 2D drawing. A set of container-level visual effects
(gradients, shadows, blur, color filters, custom GPU shaders) applies to
containers. The SVG widget sits between the two — it is a widget like any other,
but it renders full vector assets through a built-in pipeline.

---

## DrawCanvas

`gui.DrawCanvas` is a fixed-size drawing surface with a `func(*DrawContext)`
callback. `OnDraw` runs when the cached vertex buffer is stale — a cache hit
skips it entirely. Redraw happens on `Version`/`VersionFn` change,
`AlwaysRedraw`, or a size/scale change — not unconditionally every frame. The
framework tessellates geometry on the CPU and uploads batched vertex buffers to
the GPU.

```go
type DrawCanvasCfg struct {
    ID        string
    Focusable bool
    Version   uint64              // increment to force a redraw
    VersionFn func() uint64      // or: recomputed key (render-only refresh path)
    AlwaysRedraw bool            // skip the version test (animated canvases)
    Width     float32
    Height    float32
    MinWidth  float32
    MaxWidth  float32
    MinHeight float32
    MaxHeight float32
    Padding   gui.Padding         // shrinks the draw area
    Color     gui.Color           // background fill (unset = transparent)
    Radius    float32             // corner radius (plain float; 0 = sharp)
    Clip      bool                // clip drawing to bounds minus Padding
    Sizing    gui.Sizing          // unset = FixedFixed
    OnDraw    func(dc *gui.DrawContext)
    OnClick   func(ctx gui.EventCtx) // left press only
    OnAnyClick func(ctx gui.EventCtx) // any mouse button (replaces OnClick)
    // ... event callbacks (OnHover, OnMouseMove, OnMouseUp, OnMouseLeave,
    // OnGesture, OnMouseScroll, OnFileDrop, OnKeyDown)
}
```

`Version` is a cache key. When `Version` is unchanged from the previous frame
the framework reuses the cached vertex buffer. Increment it whenever the drawing
data changes:

```go
gui.DrawCanvas(gui.DrawCanvasCfg{
    ID:      "my-canvas",
    Version: uint64(app.Tick),      // drives redraw from state
    Width:   480,
    Height:  300,
    Color:   gui.RGBA(20, 20, 30, 255),
    Radius:  8,
    Clip:    true,
    OnDraw: func(dc *gui.DrawContext) {
        // draw crosshair guides
        guide := gui.RGBA(80, 80, 100, 255)
        dc.DashedLine(0, app.MarkerY, dc.Width, app.MarkerY, guide, 1, 6, 4)
        dc.DashedLine(app.MarkerX, 0, app.MarkerX, dc.Height, guide, 1, 6, 4)

        // draw marker
        dc.FilledCircle(app.MarkerX, app.MarkerY, 10, gui.RGBA(255, 200, 80, 255))
        dc.Circle(app.MarkerX, app.MarkerY, 10, gui.White, 1.5)
    },
})
```

The `DrawContext` also exposes `dc.Width` and `dc.Height` — the canvas
dimensions after padding — so drawing code does not need to hard-code sizes.

An empty `ID` skips the cache: `OnDraw` runs on every render pass and
`Version` has no effect. `Version` is stamped during view generation, so on
a render-only refresh (`InvalidateRender`, `AnimationRefreshRenderOnly`),
which never re-runs the view function, a between-frames bump does not reach
the cache. `VersionFn` is read by the render pass instead: it runs under
the window lock, so keep it cheap (an atomic load), and `OnDraw` must read
the same live state it does. `AlwaysRedraw` re-runs `OnDraw` every pass.
A panic in `OnDraw` drops the canvas for that pass — one warning per
window — and nothing retries until the version moves.

`Focusable: true` opts the canvas into focus and tab order (focus also
needs a non-empty `ID`); a focusable canvas advertises a button role to
assistive tech, a non-focusable one an image. Mouse coordinates in the
event callbacks are shape-local, except in `OnHover`, which gets window
coordinates. `OnMouseLeave` needs a non-empty `ID` to
be tracked, and `OnFileDrop` carries the dropped path in
`ctx.Event.FilePath`.

---

## DrawContext methods

All coordinates are in canvas-local pixels (origin = top-left of the padded
area).

| Method                                                            | Description                                                                                                                                           |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `FilledRect(x, y, w, h, color)`                                   | Solid filled rectangle                                                                                                                                |
| `Line(x0, y0, x1, y1, color, width)`                              | Single stroked line segment                                                                                                                           |
| `Polyline(points, color, width)`                                  | Stroked open path; `points` is `[]float32{x0,y0,x1,y1,...}`                                                                                           |
| `FilledPolygon(points, color)`                                    | Filled closed polygon                                                                                                                                 |
| `Circle(cx, cy, r, color, width)`                                 | Stroked circle                                                                                                                                        |
| `FilledCircle(cx, cy, r, color)`                                  | Solid filled circle                                                                                                                                   |
| `Arc(cx, cy, rx, ry, start, sweep, color, width)`                 | Stroked elliptic arc; angles in radians                                                                                                               |
| `FilledArc(cx, cy, rx, ry, start, sweep, color)`                  | Filled arc sector                                                                                                                                     |
| `CubicBezier(x0,y0, c1x,c1y, c2x,c2y, x1,y1, color, width)`       | Stroked cubic Bézier                                                                                                                                  |
| `QuadBezier(...)`                                                 | Stroked quadratic Bézier                                                                                                                              |
| `DashedLine(x0, y0, x1, y1, color, width, dashLen, gapLen)`       | Dashed line segment                                                                                                                                   |
| `DashedPolyline(points, color, width, dashLen, gapLen)`           | Dashed open path                                                                                                                                      |
| `Text(x, y, text, style)`                                         | Text at top-left `(x, y)` using `gui.TextStyle`                                                                                                       |
| `TextWidth(text, style) float32`                                  | Measured text width                                                                                                                                   |
| `FontHeight(style) float32`                                       | Line height for the style                                                                                                                             |
| `Image(x, y, w, h, src, bgOpacity, bgColor)`                      | Stretch image to rect; `src` is a file path, `http(s)` URL, or data URL (per-call fetcher override available; see `ImageWithFetcher`, `ImageClipped`) |
| `Rotate(angle)` / `Rect` / `FilledRoundedRect` / `RoundedRect`    | Rotation transform; rect helpers (stroked/filled, rounded variants)                                                                                   |
| `PolylineJoined` / `FillPath` / `StrokePath` / `FillPathGradient` | Joined polylines; path fills/strokes incl. gradient fills                                                                                             |
| `FillTrianglesGradient(colors)` / `FillTrianglesColors`           | Per-vertex-color triangle fills                                                                                                                       |
| `SetImageFilter`                                                  | Image filtering for subsequent `Image` draws                                                                                                          |
| `Translate(dx, dy)`                                               | Shift subsequent drawing by (`dx`, `dy`)                                                                                                              |
| `ScaleBy(sx, sy)`                                                 | Scale subsequent drawing (named `ScaleBy` — `Scale` is taken)                                                                                         |
| `Save()` / `Restore()`                                            | Push/pop the transform stack                                                                                                                          |

The transform stack is batch-stamped, so a transform between two fills does not
merge them. Gradient fills and per-vertex-color fills are supported on
`DrawContext`; `NormalizeGradientStops` keeps every stop (the silent-resample
limit reported by `gui.Debug` applies to container gradients, not `DrawContext`
fills).

---

## SVG

`gui.Svg` renders an SVG asset into a fixed-size widget. The framework parses
SVG, applies CSS cascading, tessellates curves, and uploads to the GPU — all
without a browser engine.

```go
gui.Svg(gui.SvgCfg{
    ID:     "logo",
    Width:  100,
    Height: 100,
    Sizing: gui.FixedFixed,
    SvgData: `<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50" cy="50" r="40" fill="#3b82f6" opacity="0.8"/>
  <circle cx="50" cy="50" r="10" fill="#ec4899"/>
</svg>`,
})
```

Authoring tips:

- Use `fill="currentColor"` so the widget's `Color` config tints monochrome
  assets at render time.
- Omit `width`/`height` from the root element and rely on `viewBox` — the layout
  decides the display size.
- CSS `@keyframes` animations, `var()` custom properties, and `calc()` are
  broadly supported, with carve-outs: keyframes targeting
  stroke-dasharray/dashoffset/width, 3D rotate, `calc()` in transform-origin,
  and `:is()`/`:where()` render as a static first frame.

The SVG pipeline is documented in the source at `gui/svg/`. The widget is also
used by `gui.SvgSpinner` for the 106 built-in spinner animations.

---

## Gradients

Set `Gradient` (or `BorderGradient`) on any `ContainerCfg`. The framework
renders content into an FBO and composites the gradient over it.

```go
gui.Column(gui.ContainerCfg{
    Width:  200,
    Height: 80,
    Sizing: gui.FixedFixed,
    Radius: gui.RadiusMedium,
    Gradient: &gui.GradientDef{
        Direction: gui.GradientToRight,
        Stops: []gui.GradientStop{
            {Pos: 0, Color: gui.ColorFromString("#3b82f6")},
            {Pos: 1, Color: gui.ColorFromString("#8b5cf6")},
        },
    },
    Content: headerViews,
})
```

**Linear gradient directions:**

| Constant                | Direction    |
| ----------------------- | ------------ |
| `GradientToRight`       | Left → right |
| `GradientToLeft`        | Right → left |
| `GradientToBottom`      | Top → bottom |
| `GradientToTop`         | Bottom → top |
| `GradientToTopRight`    | Diagonal     |
| `GradientToBottomRight` | Diagonal     |
| `GradientToBottomLeft`  | Diagonal     |
| `GradientToTopLeft`     | Diagonal     |

For a **radial** gradient, set `Type: gui.GradientRadial` (direction is
ignored):

```go
Gradient: &gui.GradientDef{
    Type: gui.GradientRadial,
    Stops: []gui.GradientStop{
        {Pos: 0, Color: gui.RGBA(255, 200, 80, 255)},
        {Pos: 1, Color: gui.RGBA(30, 30, 40, 0)},
    },
},
```

`BorderGradient` works the same way but applies to the border stroke instead of
the fill.

---

## Box shadows

Set `Shadow` on any container to paint a drop shadow behind it.

```go
gui.Column(gui.ContainerCfg{
    Width:  200,
    Height: 80,
    Sizing: gui.FixedFixed,
    Color:  t.ColorBackground,
    Radius: gui.RadiusMedium,
    Shadow: &gui.BoxShadow{
        Color:      gui.RGBA(0, 0, 0, 55),
        OffsetX:    0,
        OffsetY:    10,
        BlurRadius: 22,
    },
    Content: cardViews,
})
```

The shadow renders outside the container's bounds. No extra padding is needed in
the parent. Colored shadows (for example, `RGBA(80, 120, 255, 85)`) produce glow
effects.

---

## Gaussian blur

`BlurRadius float32` on `ContainerCfg` renders the container's content into an
off-screen buffer and applies a Gaussian blur before compositing. Used for
frosted-glass backgrounds and bloom glows:

```go
gui.Column(gui.ContainerCfg{
    Width:       100,
    Height:      100,
    Sizing:      gui.FixedFixed,
    Color:       gui.RGBA(0, 255, 128, 255),
    BlurRadius:  15,
    ColorFilter: gui.ColorFilterBrightness(1.3),
    Radius:      gui.RadiusLarge,
    Content:     []gui.View{label},
})
```

Combining `BlurRadius` with `ColorFilterBrightness` replicates a bloom glow.

---

## Color filters

`ColorFilter *ColorFilter` on `ContainerCfg` applies a 4×4 color matrix
transform as a post-processing pass on the container's rendered content.

| Constructor                    | Effect                            |
| ------------------------------ | --------------------------------- |
| `gui.ColorFilterGrayscale()`   | Desaturate to greyscale           |
| `gui.ColorFilterSepia()`       | Warm sepia tone                   |
| `gui.ColorFilterContrast(v)`   | Scale contrast; 1.0 = unchanged   |
| `gui.ColorFilterBrightness(v)` | Scale brightness; 1.0 = unchanged |

```go
gui.Column(gui.ContainerCfg{
    Width:       120,
    Sizing:      gui.FixedFit,
    Color:       t.ColorPanel,
    ColorFilter: gui.ColorFilterGrayscale(),
    Content:     photoViews,
})
```

Multiple effects can be combined by layering containers — an outer blur with an
inner contrast filter, for instance.

---

## Custom shaders

`Shader *Shader` on `ContainerCfg` replaces the backend's default fragment
shader for that container. Provide both `Metal` (macOS/iOS) and `GLSL` (other
backends) fragment bodies as **raw bodies** — each backend wraps the raw body
itself, so passing a body already wrapped with `gui.BuildGLSLFragment` nests a
full shader inside `main` and fails to compile.

The shader receives these built-in inputs:

- `uv` — interpolated coordinates spanning **-1..1** across the quad; derive
  0..1 via `uv * 0.5 + 0.5`
- `p0`–`p3` — `Params[0..15]` packed as four vec4s
- `tex` — a bound white 1×1 dummy, sampled only when the output alpha is
  negative (it is not the container's rendered content)
- `iTime`, `iTimeDelta`, `iFrame`, `iResolution`, `iMouse`, `iChannel*` — see
  [Custom Shaders](Custom-Shaders) for the full list

Animate with `Shader.Animate = true` plus the `iTime` built-in — no manual
clock, no `QueueCommand` (see `examples/custom_shader/`):

```go
gui.Column(gui.ContainerCfg{
    Width:  200,
    Height: 200,
    Sizing: gui.FixedFixed,
    Radius: gui.RadiusLarge,
    Shader: &gui.Shader{
        GLSL: `
            vec2 st = uv * 0.5 + 0.5;
            vec3 c = 0.5 + 0.5 * cos(iTime + st.xyx + vec3(0, 2, 4));
            frag_color = vec4(c, 1.0);
        `,
        Metal: `
            float2 st = in.uv * 0.5 + 0.5;
            float3 c = 0.5 + 0.5 * cos(iTime + st.xyx + float3(0, 2, 4));
            float4 frag_color = float4(c, 1.0);
        `,
        Animate: true,
    },
})
```

`Animate` keeps frames coming while the shader is drawn (render commands only —
no view rebuild, no re-arrange). Leave it false for a shader that does not
change. Extra declarations go in `MetalDecls`/`GLSLDecls`; texture inputs via
`Surface` (`iChannel*`). The soft CPU backend and PDF export draw nothing in
place of the shader fill — check `Window.RendersShaders`. For manual `Params`
clocks, `MetalDecls`/`GLSLDecls`, and the preamble reference, see
[Custom Shaders](Custom-Shaders).

---

## Markdown extensions

The `w.Markdown()` widget (see [Display Widgets](Widgets-Display#markdown))
supports two extensions beyond standard CommonMark.

### LaTeX math

Inline `$...$` and display `$$...$$` math is rendered via the codecogs API. Math
expressions are cached by hash — identical equations fetch once. Blocked TeX
commands prevent server-side command execution.

```go
w.Markdown(gui.MarkdownCfg{
    Source: "# Heat equation\n\n$$\\frac{\\partial u}{\\partial t} "
        + "= \\alpha \\nabla^2 u$$",
})
```

### Mermaid diagrams

Fenced code blocks with `mermaid` language tag are rendered as PNG diagrams via
the Kroki API. Multiple diagrams fetch concurrently (up to 8 at a time, 30 s
timeout, 10 MiB response cap). Each diagram renders asynchronously — a
placeholder displays while it loads.

````go
w.Markdown(gui.MarkdownCfg{
    Source: "```mermaid\ngraph TD;\n    A-->B;\n    B-->C;\n```",
})
````

Remote fetches are controlled per-widget: `DisableExternalAPIs` blocks math
(CodeCogs) and diagram (Kroki) fetches; custom endpoints go through
`MathFetcher` / `MermaidFetcher`.
