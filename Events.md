# Events

Go-gui's event system routes input events through the layout tree to the correct
widget. The routing rules are simple and deterministic — no hidden event bus, no
observer subscriptions, no lifecycle hooks.

---

## The Event struct

Every event callback receives a `*gui.Event`. The fields relevant to a given
callback depend on the event type. Unused fields are zero.

```go
type Event struct {
    // Mouse
    MouseX      float32     // cursor X relative to the receiving shape
    MouseY      float32     // cursor Y relative to the receiving shape
    MouseDX     float32     // horizontal movement delta
    MouseDY     float32     // vertical movement delta
    MouseButton MouseButton // MouseLeft, MouseRight, MouseMiddle

    // Scroll
    ScrollX float32
    ScrollY float32

    // Keyboard
    KeyCode   KeyCode
    Modifiers Modifier    // Shift, Ctrl, Alt, Super
    CharCode  uint32      // Unicode code point (EventChar only)

    // Touch
    NumTouches int
    Touches    [8]TouchPoint

    // Gesture
    GestureType  GestureType
    GesturePhase GesturePhase // Began, Changed, Ended, Cancelled

    // Misc
    Type         EventType
    FilePath     string   // EventFileDropped
    FrameCount   uint64
    KeyRepeat    bool     // key auto-repeat
    ScrollPrecise bool    // high-resolution scroll device
    WindowWidth  int      // EventResized
    WindowHeight int      // EventResized
    SoftKeyboardInset float32 // EventSoftKeyboard: keyboard height in px

    // Propagation
    IsHandled bool
}
```

`TouchPoint` is `{Identifier, PosX, PosY, ToolType, Changed}`. IME events carry
`IMEText`/`IMEStart`/`IMELength`; every event carries its `WindowID`.

---

## Event types

| Constant                 | When it fires                                             |
| ------------------------ | --------------------------------------------------------- |
| `EventKeyDown`           | Key pressed (repeats while held)                          |
| `EventKeyUp`             | Key released                                              |
| `EventChar`              | Printable character typed (after OS key mapping)          |
| `EventMouseDown`         | Mouse button pressed                                      |
| `EventMouseUp`           | Mouse button released                                     |
| `EventMouseMove`         | Cursor moved                                              |
| `EventMouseScroll`       | Mouse wheel or trackpad scroll                            |
| `EventMouseEnter`        | Cursor entered a shape's bounds                           |
| `EventMouseLeave`        | Cursor left a shape's bounds                              |
| `EventTouchesBegan`      | Touch contact started                                     |
| `EventTouchesMoved`      | Touch contact moved                                       |
| `EventTouchesEnded`      | Touch contact lifted                                      |
| `EventTouchesCancelled`  | Touch contact canceled by the system                      |
| `EventGesture`           | Recognized gesture (tap, pan, pinch, and more)            |
| `EventResized`           | Window resized                                            |
| `EventIconified`         | Reserved, never sent. Use `EventVisibilityChanged`        |
| `EventRestored`          | Reserved, never sent. Use `EventVisibilityChanged`        |
| `EventFocused`           | Window gained focus                                       |
| `EventUnfocused`         | Window lost focus                                         |
| `EventSuspended`         | Reserved, never sent. Use `EventVisibilityChanged`        |
| `EventResumed`           | Reserved, never sent. Use `EventVisibilityChanged`        |
| `EventQuitRequested`     | OS requested app quit                                     |
| `EventFileDropped`       | File dragged onto the window                              |
| `EventClipboardPasted`   | Clipboard paste                                           |
| `EventIMEComposition`    | IME composition update (preedit, commit)                  |
| `EventScrollBegan`       | Trackpad scroll phase began (zero-delta)                  |
| `EventSoftKeyboard`      | Soft keyboard shown/hidden; height in `SoftKeyboardInset` |
| `EventVisibilityChanged` | Window stopped being shown, or is shown again             |
| `EventScreensChanged`    | The monitors or a work area changed                       |

---

## Routing rules

The routing logic is built into the framework and runs automatically each frame.

**Mouse events** route to the topmost (last-drawn) shape whose bounds contain
the cursor. The tree is traversed in reverse child order so later children
occlude earlier ones:

```
Mouse click at (x, y)
  → walk children in reverse
  → first child containing (x, y)
  → deliver OnClick
  → a handler that calls ctx.Consume() stops the event
```

`OnMouseDown` fires on press; a mouse press dispatches to `OnClick` when the
button is released inside the shape. Left-click-only widgets (`Button`,
`Checkbox`, `Radio`, `Switch`, `Select`/`Combobox` triggers, and plain
containers without `OnAnyClick`) ignore right and middle clicks. Space presses a
focused `ClickOnSpace` widget on key down and clicks it on key up (Enter clicks
on key down); `OnAnyClick` fires for any button.

**Keyboard events** (EventKeyDown, EventChar) route to the currently focused
element. Focus is tracked by widget `ID`s — input Cfgs are focusable by default
with auto-generated IDs when `ID` is empty (`FocusDisabled: true` opts out);
everything else opts in with `Focusable: true`. See
[Focus and Scrolling](Focus-and-Scrolling).

**Scroll events** route to the innermost `Scrollable` container whose bounds
contain the cursor. A handler that does not consume the event lets it cascade to
the enclosing scroll container. A wheel or trackpad stream stays with the
container that took its first event, even when that container reaches its end; a
new gesture after a 150 ms pause cascades. A `Float` scrollable, such as a
dropdown, keeps the wheel at its end for every gesture.

---

## One rule

Nothing is marked handled for you, and `Consume` is optional. A callback that
calls `ctx.Consume()` stops the event from travelling to ancestors; one that
does not lets it travel on. This holds for every callback — `OnClick` and
`OnChar` no differently from `OnKeyDown` and `OnHover`. Most leaf handlers omit
it. Call it when an ancestor also handles the event and must not act on it.

There is no `ctx.Bubble()`. Declining is what silence already means.

```go
OnClick: func(ctx gui.EventCtx) {
    doSomething(ctx.Window)
    ctx.Consume() // only needed to stop an ancestor handling it too
},
```

Letting the event travel on is intentional for a scrollable list inside a
scrollable panel. The inner list handles vertical scroll. Horizontal scroll
travels to the outer container. At the end of the inner list, a new wheel
gesture travels on too; the rest of the current stream does not.

---

## Callback signature

Every event callback receives `gui.EventCtx`. It is a small struct passed by
value with three fields:

| Field        | Meaning                                                  |
| ------------ | -------------------------------------------------------- |
| `ctx.Layout` | The layout node that received the event                  |
| `ctx.Event`  | The event data. Nil for `OnScroll` and `AmendLayout`     |
| `ctx.Window` | The window — the same `w` available in the view function |

Callbacks that carry data keep the data as leading arguments, with `EventCtx`
last:

| Callback        | Signature                                        |
| --------------- | ------------------------------------------------ |
| `OnTextChanged` | `func(string, gui.EventCtx)`                     |
| `OnValueCommit` | `func(gui.Opt[float64], string, gui.EventCtx)`   |
| `OnSelect`      | `func(string, gui.EventCtx)` or the payload type |
| `OnIMECommit`   | `func(string, gui.EventCtx)`                     |

The callbacks a shape can receive:

| Callback        | Trigger                                                                  |
| --------------- | ------------------------------------------------------------------------ |
| `OnClick`       | Left mouse button pressed on the shape                                   |
| `OnAnyClick`    | Press of any mouse button (replaces `OnClick` when both are set)         |
| `OnMouseDown`   | Mouse button pressed over the shape                                      |
| `OnChar`        | Printable character while the shape is focused                           |
| `OnMouseUp`     | Mouse button released                                                    |
| `OnGesture`     | Recognized gesture (tap, pan, pinch, rotate)                             |
| `OnFileDrop`    | Files dropped onto the shape; path in `ctx.Event.FilePath`               |
| `OnKeyDown`     | Key pressed while the shape is focused                                   |
| `OnKeyUp`       | Key released while the shape is focused                                  |
| `OnMouseMove`   | Cursor moved over the shape                                              |
| `OnMouseScroll` | Mouse wheel or trackpad scroll over the shape (no `Scrollable` needed)   |
| `OnScroll`      | The shape scrolled — `ctx.Event` is nil (needs `Scrollable`)             |
| `OnHover`       | Each layout pass while the cursor is over the shape (shape-local coords) |
| `OnMouseLeave`  | Cursor left the shape                                                    |
| `OnIMECommit`   | IME commit — carries the text                                            |
| `AmendLayout`   | After layout arrangement — `ctx.Event` is nil                            |
| `OnDraw`        | Custom drawing — takes `*gui.DrawContext`                                |

Custom looks read live state without a named view type:
`gui.Interactive(id, func(gui.InteractionState) gui.View)` passes `Hovered`,
`Pressed`, `Armed`, `Focused`, and `FocusWithin` (true when a descendant holds
focus — for wrappers around an `Input`). Keyboard-activatable roots also set
`ClickOnSpace` / `ClickOnEnter`. `gui.ViewFunc(func(w) View)` defers subtree
construction to layout-generation time so it sees live state. See
`examples/custom_controls/`.

Not every callback takes `EventCtx`. Callbacks that fire without an event keep
their `*gui.Window`: `OnInit`, `OnCloseRequest`, dialog callbacks (`OnOkYes`,
`OnCancelNo`, `OnDone`), and animation `OnDone`/`OnValue`. `Window.OnEvent` and
`Command.Execute` keep `func(*gui.Event, *gui.Window)`.

---

## Keyboard modifiers

`ctx.Event.Modifiers` is a bitmask. Test individual modifiers:

```go
OnKeyDown: func(ctx gui.EventCtx) {
    if ctx.Event.KeyCode == gui.KeyS && ctx.Event.Modifiers.Has(gui.ModCtrl) {
        save(ctx.Window)
        ctx.Consume()
    }
},
```

Modifier constants: `ModShift`, `ModCtrl`, `ModAlt`, `ModSuper` (⌘ on macOS).

---

## Window-level event handling

`Window.OnEvent` is the last-resort hook. It fires only when no widget handled
the event. A handler that calls `ctx.Consume()` stops the event from reaching
it. For events not tied to a specific shape — file drops, window focus changes —
attach a handler to the window directly:

```go
w.OnEvent = func(e *gui.Event, w *gui.Window) {
    switch e.Type {
    case gui.EventFileDropped:
        loadFile(w, e.FilePath)
    }
}
```

### When nobody sees the window

`EventVisibilityChanged` tells the app that the window stopped being shown or is
shown again: it was minimized, the app called `Hide`, or the app went to the
background on Android, iOS or the web. A media player stops decoding and pauses
its audio there. The event carries no state; two getters do:

```go
w.OnEvent = func(e *gui.Event, w *gui.Window) {
    if e.Type == gui.EventVisibilityChanged {
        shown := w.IsVisible() && !w.IsOccluded()
        player.SetPaused(!shown)
    }
}
```

- `IsVisible` is false after the app's own `Hide`, until `Show`.
- `IsOccluded` is true while the OS shows the window nowhere.
- There is one event per change, also while the window has no focus. The handler
  runs at once, not with the next frame: on Android, iOS and the web no frame is
  drawn while the app is hidden.
- On Android, iOS and the web, animations stop while the app is hidden and go on
  at the right phase when it returns. On the desktop they keep running.
- A request from `w.KeepAwake` follows the same state by itself: the display may
  sleep while the window is not shown, with no code here. See
  [Advanced](Advanced#keep-the-display-awake).

What counts as occluded differs by platform; see the
[Native Platform Matrix](Native-Platform-Matrix#window-visibility). An Android
app's host must report the change itself; `examples/android_demo` shows how. See
`examples/visibility/` for a runnable example.

### When the monitors change

`EventScreensChanged` tells the app that the result of `w.Screens()` changed: a
monitor was added, removed, moved or rescaled, or a work area changed. A window
that moves to another monitor sends nothing. The event carries no data:

```go
w.OnEvent = func(e *gui.Event, w *gui.Window) {
    if e.Type == gui.EventScreensChanged {
        for _, s := range w.Screens() {
            log.Println(s.Bounds, s.WorkArea, s.Primary)
        }
    }
}
```

Windows, macOS and X11 send it. On X11 under a bare window manager with several
monitors, a new panel that changes no root window property sends nothing.

---

## Finding unconsumed events

`gui.Debug(true)` reports handlers that act without consuming while an ancestor
also handles the event. `TestUnconsumedEvents` sweeps a whole window for them in
tests:

```go
w := gui.NewTestWindow(t, gui.WindowCfg{State: &App{}})
w.TestRender(mainView)
for _, f := range w.TestUnconsumedEvents() {
    t.Log(f)
}
```

Read each finding before you fix it. A handler that inspects an event, decides
it is not its own, and passes it on now looks exactly like one that forgot to
consume.

Close and quit requests are handled by the `OnCloseRequest` hook in `WindowCfg`,
which runs when the OS reports a window-close (titlebar button, ⌘Q, and more).
Call `w.Close()` to proceed after vetoing. If no hook is set, the window closes
immediately:

```go
w := gui.NewWindow(gui.WindowCfg{
    State: &App{},
    OnCloseRequest: func(w *gui.Window) {
        if !gui.State[App](w).Saved {
            w.Dialog(gui.DialogCfg{
                Title:      "Unsaved changes",
                Body:       "Save before closing?",
                DialogType: gui.DialogConfirm,
                OnOkYes:    func(w *gui.Window) { w.Close() },
                OnCancelNo: func(w *gui.Window) { /* stay open */ },
            })
            return
        }
        w.Close()
    },
})
```

While a dialog is showing, repeated close requests are ignored rather than
stacking duplicate dialogs.

---

## Coordinate system

Mouse coordinates in callbacks are relative to the receiving shape's top-left
corner after the framework applies any rotation (via `RotatePanel`). If you need
window-absolute coordinates, read `ctx.Layout.Shape.X` and `ctx.Layout.Shape.Y`
and add the relative offset.
