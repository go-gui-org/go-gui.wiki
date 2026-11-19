# Getting Started

This page walks through the minimal go-gui application line by line. By the end
you will understand the window lifecycle, the view function, how state flows,
and how widgets are composed.

Prerequisites: [Installation](Installation) complete,
`go run ./examples/get_started/` works.

---

## The complete program

```go
package main

import (
    "fmt"

    "github.com/go-gui-org/go-gui/gui"
    "github.com/go-gui-org/go-gui/gui/backend"
)

type App struct{ Clicks int }

func main() {
    w := gui.SimpleWindow("Get Started", 300, 300, &App{},
        func(w *gui.Window) { w.SetView(mainView) })

    backend.Run(w)
}

func mainView(w *gui.Window) gui.View {
    app := gui.State[App](w)

    return gui.Column(gui.ContainerCfg{
        Sizing: gui.FillFill,
        HAlign: gui.HAlignCenter,
        VAlign: gui.VAlignMiddle,
        Content: []gui.View{
            gui.Label("Hello GUI!", gui.CurrentTheme().TextStyleDisplay),
            gui.Label(fmt.Sprintf("%d Clicks", app.Clicks), gui.TextStyle{}),
            gui.TextButton("Click Me",
                func(ctx gui.EventCtx) {
                    gui.State[App](ctx.Window).Clicks++
                }),
        },
    })
}
```

This mirrors `examples/get_started/`. `SimpleWindow`, `Label`, and `TextButton`
are thin wrappers for the common case — the walkthrough below shows each
alongside its full form.

---

## Step by step

### Application state

```go
type App struct{ Clicks int }
```

This is plain Go. No framework base type, no special interface, no observable
fields. Go-gui does not care what your state type looks like — it stores a
pointer to it and hands it back to you.

### Theme

```go
gui.SetTheme(gui.ThemeDark.WithBorders(true))
```

Themes are global and set before any window is created. The exported presets are
`ThemeDark` and `ThemeLight`. `WithBorders(true)` / `WithPadding(false)` derive
the bordered and no-padding variants. See [Theming](Theming) for custom themes.

### Creating a window

```go
w := gui.SimpleWindow("Get Started", 300, 300, &App{},
    func(w *gui.Window) { w.SetView(mainView) })
```

`SimpleWindow(title, w, h, state, onInit)` covers the common case:

- `state` — a pointer to your application state. You can retrieve it anywhere
  with `gui.State[App](w)`.
- `onInit` — called once after the window is created. `w.SetView(mainView)`
  registers the view function that will be called every frame to produce the UI.

Need more (close hooks, image fetchers, transparency, size limits)? Use the full
form — `gui.NewWindow(gui.WindowCfg{...})` — documented under Window furniture
in [Advanced](Advanced).

### Running the event loop

```go
backend.Run(w)
```

This starts the event loop and blocks until the window is closed. `backend.Run`
selects the appropriate backend automatically (Metal on macOS, GL on
Linux/Windows, Canvas2D/WebGL on web, native on iOS/Android). The call never
returns under normal operation.

### The view function

```go
func mainView(w *gui.Window) gui.View {
```

This is the heart of a go-gui application. The framework calls this function
every frame (or whenever a redraw is needed). It returns a tree of `gui.View`
values that describe the entire UI.

The function must be **pure with respect to `w`** — its output must depend only
on the window state and nothing else. No side effects, no I/O. Side effects
belong in event callbacks.

### Reading state

```go
app := gui.State[App](w)
```

`gui.State[T]` is a generic function that retrieves the typed state pointer
stored in the window. This is the idiomatic way to read app state inside a view
function or event callback. No globals, no closures, no context passing — just
the window.

### Layout: Column

```go
gui.Column(gui.ContainerCfg{
    Sizing: gui.FillFill,
    HAlign: gui.HAlignCenter,
    VAlign: gui.VAlignMiddle,
    Content: []gui.View{ … },
})
```

`Column` arranges its children vertically. `ContainerCfg` controls sizing and
alignment:

- `Sizing: gui.FillFill` — fill on both axes to fill the window (and track
  resizes automatically — no explicit width/height needed for the root
  container).
- `HAlign: gui.HAlignCenter` — center children horizontally.
- `VAlign: gui.VAlignMiddle` — center children vertically.
- `Content` — the child views, as a `[]gui.View` slice.

Other sizing modes: `FillFit` (fill horizontally, fit height), `FitFill` (fit
width, fill height), `FitFit` (hug content), `FixedFixed` (use explicit
`Width`/`Height`), `FixedFit` (fixed width, fit height), `FillFixed` (fill
width, fixed height).

### Label

```go
gui.Label("Hello GUI!", gui.CurrentTheme().TextStyleDisplay)
```

`Label` is the thin form of `Text` for the common case: a string and a style.
`gui.CurrentTheme().TextStyleDisplay` is the theme's largest heading style (see
[Theming](Theming) for the full role table). Pass the zero `TextStyle` for the
theme default body text; callers needing `Focusable`, `Sizing`, `Mode`, or the
rest use `gui.Text(gui.TextCfg{...})` directly.

### TextButton

```go
gui.TextButton(fmt.Sprintf("%d Clicks", app.Clicks),
    func(ctx gui.EventCtx) {
        gui.State[App](ctx.Window).Clicks++
    })
```

`TextButton(label, onClick)` is the thin form of `Button` for one label on a
clickable button. `TextButtonVariant(label, gui.ButtonPrimary, onClick)` adds a
visual variant. Neither takes an ID — buttons that nobody names take an
auto-generated one. Callers wanting icons, images, or complex layouts use
`gui.Button(gui.ButtonCfg{...})` with `Content` children directly. A button
named by code (`SetFocus`, `FindByID`, tests) becomes
`Button(ButtonCfg{ID: id, ...})`.

A few things to notice:

**Identity** — Widgets take an auto-generated ID when `ID` is empty, so this
button joins the tab order and keeps its state with no ID at all. Set an
explicit ID when code names the widget or when a same-kind sibling can appear
before it. This is the first introduction to go-gui's ID system — see
[Focus and Scrolling](Focus-and-Scrolling) for the full explanation.

**`Content`** — Full-form buttons contain arbitrary `View` children. A button is
a container with click behavior, not a widget with a fixed text label. This
makes it easy to put icons, images, or complex layouts inside a button.

**`OnClick`** — Every event callback takes `gui.EventCtx`, a small struct passed
by value. `ctx.Window` is the window — the same `w` available in the view
function. `ctx.Layout` is the layout node that received the event. `ctx.Event`
carries the event data. Callbacks that carry data (text, values) keep the data
as a leading argument before `gui.EventCtx`.

**Updating state** — `gui.State[App](w).Clicks++` mutates the state directly.
The framework does not need to be notified of the change. The view function is
called again next frame and will read the updated value naturally.

---

## What happens each frame

1. An event arrives (or a redraw is scheduled).
2. The framework calls `mainView(w)`, which reads `app.Clicks` and returns a
   layout tree.
3. The layout engine sizes and positions every node in the tree.
4. The renderer emits draw commands for each node.
5. The backend (Metal or OpenGL) executes those commands.

The view function produces the complete UI every frame from current state. There
is no incremental update, no diffing, no reconciliation — just a fresh layout
tree each time.

---

## Next steps

The `examples/` directory contains 88 runnable applications. A good sequence:

| Example                 | What to look at                                           |
| ----------------------- | --------------------------------------------------------- |
| `examples/get_started/` | This walkthrough                                          |
| `examples/todo/`        | A realistic app: list state, input, conditional rendering |
| `examples/calculator/`  | Keyboard handling, custom button layouts                  |
| `examples/showcase/`    | Interactive reference for every widget in the framework   |

Run the showcase and explore — every demo has a documentation button in the
upper-right corner that explains the widget and its configuration.

```bash
go run ./examples/showcase/
```
