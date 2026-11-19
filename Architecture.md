# Architecture

Go-gui is a hybrid immediate-mode GUI framework. Understanding what that means —
and how it differs from retained-mode toolkits — explains most of the design
decisions in the API.

---

## Immediate-mode, explained

In a **retained-mode** framework, the UI is a tree of persistent objects. A
button is an object with properties. You update those properties and the
framework detects changes and re-renders the affected parts. The framework
"retains" the widget tree and owns its state.

In an **immediate-mode** framework, there are no persistent widget objects.
Every frame, a function runs and describes the entire UI from scratch. The
framework renders what the function returns. Nothing persists between calls.

Go-gui takes the immediate-mode approach for the user-facing API:

```go
func myView(w *gui.Window) gui.View {
    app := gui.State[App](w)      // read current state
    return gui.Button(gui.ButtonCfg{
        Content: []gui.View{
            gui.Text(gui.TextCfg{Text: fmt.Sprintf("%d clicks", app.Clicks)}),
        },
        OnClick: func(ctx gui.EventCtx) {
            gui.State[App](ctx.Window).Clicks++
            ctx.Consume()
        },
    })
}
```

`myView` is called every frame. It reads state, constructs a layout tree, and
returns it. There are no widget objects, no change detection, no lifecycle
hooks.

The "hybrid" part: beneath the immediate-mode surface, a retained layout engine
handles sizing, scroll state, focus tracking, and animations using stable IDs
assigned by the programmer. This gives you the simplicity of immediate mode and
the capability of a retained system. See
[Focus and Scrolling](Focus-and-Scrolling) for how IDs work.

---

## Frame pipeline

Each frame follows this sequence:

```
View function (user code)
  │
  ▼
generateViewLayout (internal)
  │  Calls the view function, walks the returned View tree,
  │  builds a Layout tree (Layout + Shape nodes),
  │  and stamps each shape's effID (leaf joined with ID-bearing ancestors;
  │  empty leaves take an auto-generated ID).
  │
  ▼
layoutArrange (internal)
  │  Walks the Layout tree, resolves sizing (Fit / Fixed / Fill),
  │  fills widths and heights, calculates spacing, resolves focus owners,
  │  and sets absolute X/Y coordinates on every Shape.
  │  (Identity is stamped earlier, during generation — see below.)
  │
  ▼
renderLayout → []RenderCmd
  │  Walks the arranged tree and emits one RenderCmd per Shape:
  │  rect, text, circle, image, SVG, custom shader, clip, etc.
  │  Applies effects (color filters, blur, shadows).
  │
  ▼
Backend dispatch
     Metal (macOS/iOS), OpenGL X11/EGL (Linux) / Win32/WGL (Windows),
     Canvas2D/WebGL (web), or native Android executes the RenderCmd list.
```

There is no diffing, no virtual DOM, no incremental update. The full tree is
rebuilt and re-rendered each frame. Performance comes from keeping the pipeline
fast — value-type layout nodes, tessellation caches for SVG, GPU-accelerated
rendering — not from avoiding work.

---

## Core types

### Window

The top-level container. Holds:

- **State slot** — a single typed pointer to your application state
  (`gui.State[T](w)`)
- **StateMap** — per-widget internal state keyed by framework namespaces and
  user IDs
- **Layout tree** — the arranged tree from the current frame
- **Animation registry** — active animations, updated each frame
- **Command registry** — keyboard shortcuts

```go
w := gui.NewWindow(gui.WindowCfg{
    State:  &App{},
    OnInit: func(w *gui.Window) { w.SetView(myView) },
})
```

### Layout

A node in the layout tree. Wraps a `Shape` and carries parent/child references:

```go
type Layout struct {
    Shape    *Shape    // renderable properties
    Parent   *Layout
    Children []Layout
}
```

The tree is rebuilt every frame from `View` values. Layout nodes are value types
— no heap allocation per node, no GC pressure from the view tree itself.

### Shape

The concrete renderable. Carries all positional, visual, and behavioral
properties:

- **Position and size** — `X`, `Y`, `Width`, `Height`, `MinWidth`, `MaxWidth`,
  and more (absolute window coordinates after arrangement)
- **Appearance** — `Color`, `ColorBorder`, `SizeBorder`, `Radius`, `Opacity`
  (resolved plain floats; the `Cfg` side spells roles — `SpacingMedium`,
  `RadiusMedium`, `BorderThin`)
- **Layout** — `Axis` (row or column), `Spacing`, `HAlign`, `VAlign`, `Sizing`,
  `Overflow`, `Clip`, `DragScroll`
- **IDs** — `ID` (stable leaf; identity is the stamped effective ID covering
  focus + scroll + per-widget state — empty leaves auto-generate), `Focusable`,
  `Scrollable`
- **Text** — `TC *ShapeTextConfig` for text and rich content
- **Events** — `Events *EventHandlers` for callback wiring (`OnClick`,
  `OnMouseDown`, `OnAnyClick`, `OnMouseScroll`, `OnScroll`, …)
- **Effects** — internal effect state for shadows, blur, filters (resolved from
  the `Cfg` side; not a public config field)
- **Accessibility** — `A11Y*` role, value, and state fields

### View

The interface that widget factories return:

```go
type View interface {
    Content() []View
    GenerateLayout(w *Window) Layout
}
```

Widget factories like `gui.Button(...)` and `gui.Column(...)` return `*Layout`,
which satisfies `View`. You compose views by nesting them in `Content` slices.
`gui.ViewFunc(func(w *Window) View)` adapts a builder to a `View`, deferring
construction to layout-generation time so it sees live state.
`gui.Interactive(id, func(InteractionState) View)` defers a custom look and
passes hover/press/focus state.

### RenderCmd

A single draw operation emitted by `renderLayout`. The backend executes these as
GPU draw calls. Users do not interact with `RenderCmd` directly except when
writing custom backends.

---

## State lives in the window, not widgets

This is a design principle worth internalizing. Because view functions are
called every frame and widget objects do not persist, state cannot live in
widgets. It lives in two places:

**Per-window user state** — your application data:

```go
app := gui.State[App](w)   // retrieve
app.Count++                 // mutate in place — no notification needed
```

**Per-window framework state (StateMap)** — internal widget state (scroll
offsets, input buffers, checkbox toggles). Keyed by IDs assigned in the view
function. You do not manage this directly. Widgets manage their own entries
transparently.

This separation keeps the mental model clean: your application data is yours,
the framework's bookkeeping is the framework's.

---

## Package map

```
github.com/go-gui-org/go-gui/
│
├── gui/                          Core framework
│   ├── view*.go                  View interface, GenerateViewLayout — one file per widget (50+)
│   ├── layout*.go                Layout tree, arrangement, sizing
│   ├── shape*.go                 Shape type, ShapeTextConfig
│   ├── render*.go                renderLayout, RenderCmd, gradients, filters
│   ├── window*.go                Window, lifecycle, state
│   ├── event*.go                 Event types, dispatch, handlers
│   ├── animation*.go             Animation subsystem (easing, keyframe, spring, tween, hero)
│   ├── command*.go               Keyboard shortcuts, command registry
│   ├── a11y*.go                  Accessibility tree
│   ├── theme*.go                 Theme, theme registry, seed-color generation
│   ├── styles*.go                Per-widget style defaults
│   ├── locale*.go                Locale detection, number/date/currency formatting
│   ├── inspector*.go             Live layout tree debugger
│   ├── time_travel*.go           Frame-level state replay
│   ├── gesture.go                Touch gesture recognition
│   ├── input_mask.go             Text input masking
│   ├── interactive.go            Interactive custom-look helper + InteractionState
│   ├── spacing.go / radius.go / border.go  Theme-following Spacing/Radius/Border roles
│   ├── appearance.go             FollowSystemAppearance, OS light/dark
│   ├── settings.go               LoadSettings / SaveSettings app store
│   ├── soft_keyboard.go          Keyboard kinds, show/hide, inset
│   ├── appinfo/                  appinfo.toml manifest
│   ├── spell_check.go            OS-level spell check integration
│   ├── shader.go                 Custom fragment shader support (Metal + GLSL)
│   ├── markdown*.go              Markdown rendering (math, Mermaid, highlight)
│   ├── print*.go                 PDF generation, print pipeline
│   ├── system_tray.go            System tray icon and menu
│   ├── titlebar.go               Dark/light titlebar control
│   ├── opt.go                    Opt[T] — optional numeric config values
│   └── ...
│
├── gui/svg/                      SVG parse, tessellation, animation, hit test
├── gui/audio/                    Audio playback (sound effects, music)
├── gui/datagrid/                 DataGrid data source contracts, CSV/XLSX/PDF export
├── gui/highlight/                Syntax highlighting (Chroma integration)
├── gui/locales/                  Built-in locale presets (de, en, es, fr, ja, etc.)
├── gui/markdown/                 Markdown parser, fetcher, style
├── gui/shader/                   Custom shader types and cache
├── gui/assets/                   Embedded assets and default icon
│
├── gui/backend/
│   ├── metal/                    Metal renderer (macOS)
│   ├── gl/                       OpenGL renderer (native X11/Win32 windowing)
│   ├── web/                      WASM/Canvas2D renderer
│   ├── ios/                      Metal + UIKit (iOS)
│   ├── android/                  Android backend
│   ├── filedialog/               Native file dialogs
│   ├── printdialog/              Native print dialogs
│   ├── nativemenu/               OS-native menu bar
│   ├── atspi/                    AT-SPI accessibility (Linux)
│   ├── sni/                      System tray (StatusNotifierItem)
│   └── spellcheck/               Spell checking
│
└── examples/                     50+ runnable applications
    ├── get_started/              Minimal stateful app
    ├── showcase/                 Interactive widget reference
    ├── todo/                     Classic todo app
    ├── calculator/               Styled calculator
    └── ...
```

### Backend interface

The core package does not import any backend. Instead, backend interfaces are
injected at startup by the platform backend:

- **TextMeasurer** — font metrics, line wrapping
- **SvgParser** — SVG parse, tessellation, hit testing
- **NativePlatform** — composes dialogs, notifications, accessibility, IME,
  system tray, spell checking, native menubar, printing, bookmarks, URI opening,
  window opacity, frameless drag/resize, and soft-keyboard show/hide

This separation means the `gui/` package compiles without any C dependencies and
can run headlessly in tests.

---

## The Opt[T] pattern — and the role types

Widget config structs use `Opt[T]` for plain numeric fields:

```go
type ButtonCfg struct {
    Padding    Padding     // theme role or PadAll/NewPadding; zero = theme default
    SizeBorder Border      // BorderThin or BorderPx(n); zero = theme default
    // ...
}
```

`Opt[T]` is a simple optional: a zero value means "use the theme default".
`gui.SomeF(v)` sets an explicit override. Spacing, radius, and border widths use
their own role types instead (`gui.Spacing`, `gui.Radius`, `gui.Border`) so they
can follow a custom theme — see [Theming](Theming). `0` is a real choice for
scrollbar insets, so `ScrollbarCfg.GapEdge`/`GapEnd` stay `Opt[float32]` —
`gui.SomeF(0)` means "no gap". (`Table` is the exception: its `SizeBorder` is a
plain `float32` applied as-is.) `Color` and `Padding` carry their own set flag
and stay plain.

---

## Further reading

- [Getting Started](Getting-Started) — first app walkthrough
- [Focus and Scrolling](Focus-and-Scrolling) — the ID system in depth
- [Events](Events) — event routing and dispatch rules
- [Layouts](Layouts) — sizing modes, flex model, container types
- [`docs/architecture.md`](https://github.com/go-gui-org/go-gui/blob/master/docs/architecture.md)
  in the source repository — additional pipeline diagrams
