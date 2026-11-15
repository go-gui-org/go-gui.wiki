# Testing your app

`NewTestWindow` builds a window with no backend, no platform, and no run loop,
and the `Test*` methods drive it the way a user would. Widgets are addressed by
`ID`.

```go
func TestIncrement(t *testing.T) {
    w := gui.NewTestWindow(t, gui.WindowCfg{State: &App{}})
    w.TestRender(view)

    if err := w.TestClick("increment"); err != nil {
        t.Fatal(err)
    }
    if got := gui.State[App](w).Count; got != 1 {
        t.Fatalf("Count = %d, want 1", got)
    }
}

func TestMain(m *testing.M) {
    os.Exit(gui.RunTestsCheckingLeaks(m)) // fails the package on leaked windows
}
```

`NewTestWindow` takes the test and registers window cleanup on it, so a test
window's animation loop stops when the test ends. `RunTestsCheckingLeaks` waits
for animations to settle after the suite and fails the run if any window still
ticks. Each `Test*` helper runs `QueueCommand` callbacks queued by the handler
before settling (repeating to quiet, up to 8 passes) — flows that queue
`SetFocus` or `SetView` under the frame lock are testable.

| Method                   | Does                                                |
| ------------------------ | --------------------------------------------------- |
| `TestRender(view)`       | Runs one frame; returns the root `*Layout`          |
| `TestClick(id)`          | Left press + release at the widget's visible center |
| `TestFocus(id)`          | Moves keyboard focus                                |
| `TestKey(id, key, mods)` | Focuses, then presses and releases a key            |
| `TestType(id, text)`     | Focuses, then types the text one rune at a time     |
| `TestTab(dir)`           | Tab / Shift-Tab; returns the newly focused `ID`     |
| `TestScroll(id, dx, dy)` | Scrolls over the widget                             |
| `TestScrollOffset(id)`   | Reads a scroll container's current offset           |
| `TestStep(dt)`           | Moves the window clock by `dt`; runs one frame      |

Each method synthesizes a real `Event` and pushes it through the same dispatch
the backend uses, then settles a frame. That is deliberate: it means a test sees
the widget never joining the tab order, an overlay swallowing the click, or a
container clamping the scroll — the failures that only exist between the widget
and the event system. It also means the tree is rebuilt after every action, so a
`*Layout` captured before one must not be read after it; call `TestRender(nil)`
to get the current tree.

Failures are returned as errors, not panics — an unknown `ID`, a disabled
widget, a widget with no matching handler, or an event nothing handled. Match
them with `errors.Is` against `gui.ErrTestNoSuchID` and friends.

Two behaviors worth knowing before writing assertions:

- **A nil return from `TestClick` does not prove the target fired.** Dispatch
  does not report which shape it delivered to, so a click absorbed by an overlay
  is indistinguishable from one the target handled. Assert on the state the
  click was supposed to change.
- **`TestScroll` sends a precise/trackpad scroll, not a wheel notch.** The
  discrete-wheel path eases the offset over later frames via the animation
  goroutine, which a headless test does not run. The precise path writes the
  offset synchronously, which is the only thing a test can assert on.

## Animation time

The `Test*` actions do not move animation time. To play animations, call
`w.TestStep(dt)`. The first call switches the window to a manual clock and stops
the animation goroutine. Each call adds `dt` to the clock, ticks every animation
once and runs one frame. Tweens, springs, `Animate` delays, the caret blink,
tooltip delays and SVG animations all read this clock, so a test needs no sleep.

```go
w.TestStep(0) // switch to the manual clock
w.AnimationAdd(tween)
for range 20 {
    w.TestStep(time.Second / 60)
}
```

A caret blinks only in a window the OS has focused: send
`w.EventFn(&gui.Event{Type: gui.EventFocused})` first. The switch is one-way;
never call `TestStep` on a window a backend runs.

`tools/soak` uses `TestStep` to act as a user on a whole app for simulated
minutes and to measure allocations per frame and heap growth. See
`tools/soak/README.md` in the repo.

Injected interfaces (`TextMeasurer`, `SvgParser`, `NativePlatform`) stay nil, so
text extents are approximations. Assert on structure, state and focus — not on
pixel widths.

For the full dev audit — duplicate IDs, ID-less focus/scroll widgets, and
unconsumed events — see [Debugging](Debugging).
