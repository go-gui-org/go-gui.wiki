# State Management

Go-gui's state model has two layers: a per-window typed slot for application
state, and an internal per-widget state map used by the framework itself. Both
live in the `Window` — there are no globals, no singletons, and no hidden shared
mutable state.

---

## Application state — `gui.State[T]`

Each window holds exactly one typed state slot. Declare the struct that
represents your application's state, pass a pointer to it when creating the
window, and retrieve it anywhere with a generic accessor:

```go
type App struct {
    Count   int
    Query   string
    Results []string
}

w := gui.NewWindow(gui.WindowCfg{
    Title: "My App",
    State: &App{},
})
```

Inside any view function or event callback:

```go
a := gui.State[App](w)
a.Count++
```

`gui.State[T](w)` is a type-assertion — it panics if the wrong type is passed.
This is intentional: it catches mismatches at startup during development, not
silently at runtime.

**Rules:**

- One type per window. All state for that window goes into that struct.
- The view function reads from the struct. Callbacks write to it. The next frame
  reflects the new values. No notify/subscribe step is needed.
- Multiple windows each have their own independent slot — no cross-window shared
  state unless you manage it yourself (a shared pointer in the structs is fine).

---

## Why no global state?

Each window is self-contained. Tests can create windows with different state
without interfering with each other. Multi-window applications are
straightforward: each window has its own `State[T]` slot and the two can
communicate only through explicit shared pointers, channels, or callbacks —
never through hidden framework machinery.

---

## Framework state — `StateMap[K, V]`

The framework uses a keyed map per window to store widget-internal state that
persists across frames: scroll offsets, input cursor positions, animation
progress, and so on.

```go
// Internal framework usage (illustration):
sm := gui.StateMap[string, float32](w, "my-namespace", 256)
offset, ok := sm.Get(widgetID)
sm.Set(widgetID, newOffset)
```

`StateMap[K, V](w, namespace, capacity)` returns a bounded map scoped to a
string namespace. The capacity is a hard ceiling (a non-positive capacity leaves
the map unbounded). When the map is full, it evicts the oldest entry that was
not used (`Get`, `GetOr` or `Set`) in the current frame. State that a widget on
screen reads every frame stays. If every entry was used in this frame, the
oldest entry goes. This prevents unbounded memory growth in long-running
applications with dynamically-created widget IDs.

Framework namespaces are internal and unexported. You can use `StateMap` in your
own code with your own namespace strings:

```go
type HoverState struct{ HoverTime float32 }

// Per-row hover tracking in a list:
hm := gui.StateMap[string, HoverState](w, "my-hover", 256)
hs, _ := hm.Get(rowID)
```

In practice, most application code never touches `StateMap` directly —
`gui.State[T]` covers nearly all use cases. `StateMap` is useful when you need
per-widget-instance state that is indexed by a dynamic key (row IDs, tab IDs,
and more) rather than a single top-level struct.
