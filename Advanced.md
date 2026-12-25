# Advanced

This page covers multi-window applications, the command/shortcut system, touch
gestures, native OS integration, audio, and accessibility.

---

## Multi-window

Applications with more than one window use `gui.NewApp()` and `backend.RunApp`.

```go
app := gui.NewApp()
app.ExitMode = gui.ExitOnMainClose   // quit when the first window closes

w1 := gui.NewWindow(gui.WindowCfg{State: &Main{}, Title: "Main"})
w2 := gui.NewWindow(gui.WindowCfg{State: &Inspector{}, Title: "Inspector"})

backend.RunApp(app, w1, w2)
```

Open additional windows at runtime:

```go
app.OpenWindow(gui.WindowCfg{State: &Detail{}, Title: "Detail"})
```

**Cross-window communication:**

```go
// Call fn in every open window's render goroutine.
app.Broadcast(func(w *gui.Window) {
    gui.State[Main](w).NotifyCount++
})

// Target a specific window.
w2.QueueCommand(func(w *gui.Window) {
    gui.State[Inspector](w).SelectedID = newID
})
```

`QueueCommand` defers the callback to the next frame — it is safe to call from
any goroutine.

---

## Commands and keyboard shortcuts

The command system centralizes actions with keyboard shortcuts, enable/disable
logic, and automatic integration with the `CommandPalette` widget.

### Registering commands

```go
w.RegisterCommand(gui.Command{
    ID:       "file.save",
    Label:    "Save",
    Group:    "File",
    Icon:     gui.IconRocket,
    Shortcut: gui.Shortcut{Key: gui.KeyS, Modifiers: gui.ModCtrl},
    Execute: func(e *gui.Event, w *gui.Window) {
        save(gui.State[App](w))
    },
    CanExecute: func(w *gui.Window) bool {
        return gui.State[App](w).HasUnsavedChanges
    },
    Global: true,   // fires before focus dispatch
})
```

`Global: true` means the shortcut fires even when a text input has focus. Use
`false` (the default) for commands that must yield to the focused widget's own
key handling.

When `CanExecute` returns false, the shortcut is skipped and any button bound to
the command disables itself automatically.

**Dispatch order per key event:**

1. Global commands (`Global: true`)
2. Focused widget's `OnKeyDown`
3. Tab / Shift+Tab focus cycling
4. Non-global commands (`Global: false`)

### CommandButton

`gui.CommandButton` creates a button that is automatically labelled and disabled
from a registered command:

```go
gui.CommandButton("file.save", gui.ButtonCfg{ID: "btn-save"})
```

The button shows the command's `Label` and shortcut hint, and is disabled
whenever `CanExecute` returns false — no manual wiring needed.

### Modifier constants

| Constant   | Key                        |
| ---------- | -------------------------- |
| `ModCtrl`  | Ctrl                       |
| `ModShift` | Shift                      |
| `ModAlt`   | Alt / Option               |
| `ModSuper` | ⌘ on macOS, Win on Windows |

Combine: `gui.ModCtrl | gui.ModShift`.

Pre-combined constants cover the common pairs: `ModCtrlShift`, `ModCtrlAlt`,
`ModCtrlAltShift`, `ModCtrlSuper`, `ModAltShift`, `ModAltSuper`,
`ModSuperShift`. `Modifier.Has(mod)` tests one flag; `HasAny(mods...)` tests any
of several.

### Core types

```go
type Shortcut struct {
    Key       KeyCode
    Modifiers Modifier
}
```

| Method     | Description                                                  |
| ---------- | ------------------------------------------------------------ |
| `IsSet()`  | Returns true if a key is assigned (not KeyInvalid)           |
| `String()` | Human-readable label: macOS glyphs (`⌘S`) or text (`Ctrl+S`) |

```go
type Command struct {
    ID         string                  // unique identifier
    Label      string                  // display name (menus, palette, buttons)
    Icon       string                  // optional icon reference
    Group      string                  // grouping for palette organization
    Shortcut   Shortcut                // keyboard binding
    Execute    func(*Event, *Window)   // action callback
    CanExecute func(*Window) bool      // nil = always enabled
    Global     bool                    // dispatch priority (see above)
}
```

### Batch registration and constraints

```go
w.RegisterCommands(cmd1, cmd2, cmd3)
```

- Duplicate command ID → panic
- Duplicate shortcut (same key + modifiers on two commands) → panic

### Menu items

Set `CommandID` on `MenuItemCfg` to auto-resolve from the registry:

```go
gui.MenuItemCfg{
    ID:        "edit.undo",
    CommandID: "edit.undo",
}
```

Auto behaviors:

- **Text** — fills from `Command.Label` if `Text` is empty
- **Shortcut hint** — displays `Command.Shortcut.String()` right-aligned
- **Disabled** — auto-disables when `CanExecute` returns false
- **Action** — wired to `Command.Execute` if `Action` is nil

### Command palette

A searchable, filterable overlay that lists all labeled commands. Include the
palette view in the view tree (hidden by default):

```go
gui.CommandPalette(gui.CommandPaletteCfg{
    ID:       "palette",
    Items:    w.CommandPaletteItems(),
    OnAction: paletteAction,
})
```

The card opens at the place the palette has in the layout, over a backdrop that
covers the whole window. A left click on the backdrop closes the palette and
does not reach the widgets under it. To open the card under a trigger button,
put the palette right after the button in a column with no spacing.

Register a command to toggle it:

```go
gui.Command{
    ID:       "view.palette",
    Label:    "Command Palette",
    Shortcut: gui.Shortcut{Key: gui.KeyP, Modifiers: gui.ModSuperShift},
    Global:   true,
    Execute: func(_ *gui.Event, w *gui.Window) {
        gui.CommandPaletteToggle("palette", w)
    },
}
```

`OnAction` runs with the chosen item's ID, then the palette closes, then
`OnDismiss` runs. Escape and a backdrop click run `OnDismiss` only. Disabled
items are listed but cannot be chosen.

Handle palette selection:

```go
func paletteAction(id string, ctx gui.EventCtx) {
    cmd, ok := ctx.Window.CommandByID(id)
    if ok && cmd.Execute != nil {
        cmd.Execute(ctx.Event, ctx.Window)
    }
}
```

Four package-level functions control a palette by its `id`:

| Function                         | Description                 |
| -------------------------------- | --------------------------- |
| `CommandPaletteToggle(id, w)`    | Toggle visibility           |
| `CommandPaletteShow(id, w)`      | Open the palette            |
| `CommandPaletteDismiss(id, w)`   | Close the palette           |
| `CommandPaletteIsVisible(id, w)` | Whether the palette is open |

The palette derives its internal focus and scroll identities from `id`
(`id + ".input"` and `id + ":scroll"`).

Palette keyboard navigation:

| Key     | Action                                  |
| ------- | --------------------------------------- |
| Up/Down | Move highlight through filtered items   |
| Enter   | Execute highlighted command and dismiss |
| Escape  | Dismiss palette                         |

Typing in the input field filters items by fuzzy match and ignores case. The
highlight resets to the first item on each keystroke.

### Key code reference

The `keyName()` function provides display names for all supported keys:

| Category    | Keys                                                                                                                                                             |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Letters     | `KeyA` – `KeyZ` → `"A"` – `"Z"`                                                                                                                                  |
| Numbers     | `Key0` – `Key9` → `"0"` – `"9"`                                                                                                                                  |
| Function    | `KeyF1` – `KeyF25` → `"F1"` – `"F25"`                                                                                                                            |
| Keypad      | `KeyKP0` – `KeyKP9` → `"KP0"` – `"KP9"`                                                                                                                          |
| Navigation  | `KeyUp`, `KeyDown`, `KeyLeft`, `KeyRight`                                                                                                                        |
| Page        | `KeyHome`, `KeyEnd`, `KeyPageUp`, `KeyPageDown`                                                                                                                  |
| Editing     | `KeyBackspace`, `KeyDelete`, `KeyInsert`, `KeyTab`                                                                                                               |
| Special     | `KeySpace`, `KeyEnter`, `KeyEscape`                                                                                                                              |
| Punctuation | `KeyMinus`, `KeyEqual`, `KeyComma`, `KeyPeriod`, `KeySlash`, `KeyBackslash`,`KeyLeftBracket`, `KeyRightBracket`, `KeyApostrophe`, `KeySemicolon`,`KeyGraveAccen` |

### Complete example

See
[`examples/command_demo/`](https://github.com/go-gui-org/go-gui/tree/master/examples/command_demo)
for a runnable example with global commands, `CanExecute` guards,
`CommandButton`, menubar integration, and command palette.

---

## Gestures

Touch gestures arrive through the same event callbacks as mouse events. Add
`OnGesture` to any container or `DrawCanvas`:

```go
gui.DrawCanvas(gui.DrawCanvasCfg{
    ID:     "gesture-pad",
    Width:  400,
    Height: 300,
    Color:  gui.RGBA(30, 30, 40, 255),
    OnGesture: func(ctx gui.EventCtx) {
        e := ctx.Event
        a := gui.State[App](ctx.Window)
        switch e.GestureType {
        case gui.GestureTap:
            a.Markers = append(a.Markers, Point{e.CentroidX, e.CentroidY})
        case gui.GesturePan:
            if e.GesturePhase == gui.GesturePhaseChanged {
                a.OffsetX += e.GestureDX
                a.OffsetY += e.GestureDY
            }
        case gui.GesturePinch:
            a.Scale *= e.PinchScale
        case gui.GestureRotate:
            a.Rotation += e.GestureRotation
        }
        ctx.Consume()
    },
})
```

**Gesture types:**

| Constant           | Description                        |
| ------------------ | ---------------------------------- |
| `GestureTap`       | Single finger tap                  |
| `GestureDoubleTap` | Two taps in quick succession       |
| `GestureLongPress` | Finger held without movement       |
| `GesturePan`       | Single finger drag                 |
| `GestureSwipe`     | Fast pan ending with high velocity |
| `GesturePinch`     | Two-finger spread or squeeze       |
| `GestureRotate`    | Two-finger twist                   |

**Gesture phases** (for continuous gestures: Pan, Pinch, Rotate):

| Constant                | When               |
| ----------------------- | ------------------ |
| `GesturePhaseBegan`     | First recognition  |
| `GesturePhaseChanged`   | Ongoing update     |
| `GesturePhaseEnded`     | Final event        |
| `GesturePhaseCancelled` | Canceled by system |

**Relevant event fields:**

| Field                        | Available for                              |
| ---------------------------- | ------------------------------------------ |
| `e.CentroidX`, `e.CentroidY` | All gestures — centre of active touches    |
| `e.GestureDX`, `e.GestureDY` | Pan, Swipe — delta from previous event     |
| `e.VelocityX`, `e.VelocityY` | Swipe — velocity at end                    |
| `e.PinchScale`               | Pinch — cumulative scale (1.0 = unchanged) |
| `e.GestureRotation`          | Rotate — cumulative radians                |

On desktop, the framework synthesises mouse events so gesture-enabled widgets
also respond to mouse click and drag.

---

## Native dialogs

All native dialog methods are on `*gui.Window` and are non-blocking. Results
arrive via `OnDone` callback on the main goroutine.

### File dialogs

```go
w.NativeOpenDialog(gui.NativeOpenDialogCfg{
    Title:         "Open File",
    StartDir:      "/home/user/documents",
    AllowMultiple: false,
    Filters: []gui.NativeFileFilter{
        {Name: "Go source", Extensions: []string{"go"}},
        {Name: "All files", Extensions: []string{"*"}},
    },
    OnDone: func(result gui.NativeDialogResult, w *gui.Window) {
        if result.Status != gui.DialogOK || len(result.Paths) == 0 {
            return
        }
        loadFile(w, result.Paths[0].Path)
    },
})
```

```go
w.NativeSaveDialog(gui.NativeSaveDialogCfg{
    Title:            "Save As",
    DefaultName:      "output.json",
    DefaultExtension: "json",
    ConfirmOverwrite: true,
    Filters: []gui.NativeFileFilter{
        {Name: "JSON", Extensions: []string{"json"}},
    },
    OnDone: func(result gui.NativeDialogResult, w *gui.Window) {
        if result.Status == gui.DialogOK && len(result.Paths) > 0 {
            writeFile(w, result.Paths[0].Path)
        }
    },
})
```

`w.NativeFolderDialog(cfg)` opens a folder picker with the same `OnDone`
pattern.

**File type filters.** Leave `Filters` empty to show every file. In a filter:

| You write                             | It shows                                   |
| ------------------------------------- | ------------------------------------------ |
| `"pdf"`, `".pdf"`, `"*.pdf"`, `"PDF"` | PDF files                                  |
| `"*"`, `"*.*"`                        | Every file                                 |
| No extensions in the filter           | Every file                                 |
| `"gz"`                                | Every `.gz` file, `.tar.gz` files included |
| `"tar.gz"`, `"p?f"`, `"a*b"`          | Error: no dialog opens                     |

An extension can hold the letters a to z, digits, `_`, `-` and `+`. For anything
else, no dialog opens and `OnDone` gets `DialogError` with the code
`invalid_cfg`. `DefaultExtension` is one extension: a wildcard there is an
error.

Go-Gui has two file dialogs, and they use filters differently. The **system
dialog** is the normal file window of Windows, macOS or Linux. The **in-window
browser** is Go-Gui's own file list. It shows when there is no system dialog,
for example on iOS and Android.

| Your filters                | System dialog              | In-window browser                              |
| --------------------------- | -------------------------- | ---------------------------------------------- |
| "Go source" and "Web pages" | The files of both together | The user picks one. It starts on the first one |
| "Go source" and "All files" | Every file                 | The user picks one. It starts on the first one |
| One filter with only `""`   | That filter is ignored     | That filter shows every file                   |

Use `"*"` for "All files", not `""`: `"*"` works in both.

A `"pdf"` filter also shows `REPORT.PDF`, but not in the zenity dialog on Linux,
which compares names exactly.

When the user chooses a shortcut in the Windows system dialog, the app gets the
path of the file it points to. In a save dialog, the app then overwrites that
file, not the shortcut. The in-window browser gives the path of the `.lnk` file.

The wildcards need a version after v0.102.0. Before, `"*"` was an error, and a
Windows dialog with no `Filters` gave the path of the `.lnk` file.

### Message and confirm dialogs

```go
w.NativeMessageDialog(gui.NativeMessageDialogCfg{
    Title: "Export complete",
    Body:  "The file was saved successfully.",
    Level: gui.AlertInfo,
})

w.NativeConfirmDialog(gui.NativeConfirmDialogCfg{
    Title: "Delete item?",
    Body:  "This action cannot be undone.",
    Level: gui.AlertWarning,
    OnDone: func(result gui.NativeAlertResult, w *gui.Window) {
        if result.Status == gui.DialogOK {
            deleteSelected(w)
        }
    },
})
```

`gui.NativeSaveDiscardDialog` adds a three-way Discard option, returning
`DialogDiscard` for "don't save", `DialogOK` for "save", and `DialogCancel` for
"cancel".

The buttons have the texts of the app's locale on macOS and Linux. Windows
writes them in its own language, and so do a web browser and the one button of a
kdialog message.

**Alert levels:** `AlertInfo`, `AlertWarning`, `AlertCritical`.

---

## Audio

Audio is opt-in via the `github.com/go-gui-org/go-gui/gui/audio` package, built
on beep (pure Go decoding). Output backends: a pure-Go PulseAudio client on
Linux by default (needs a running PulseAudio/PipeWire server), CoreAudio on
macOS, and WASAPI on Windows. Build with `-tags otoaudio` on Linux to select the
oto/ALSA backend instead (cgo). The package is excluded from JS, Android, and
iOS builds via a build tag.

Initialize once before loading any sounds, typically in `main`:

```go
import "github.com/go-gui-org/go-gui/gui/audio"

if err := audio.Init(); err != nil {
    log.Fatal(err)
}
defer audio.Quit()
```

### Sound effects

```go
// Load from file (WAV, OGG, MP3, FLAC, MOD).
snd, err := audio.LoadSound("click.wav")

// Or from embedded bytes.
snd, err := audio.LoadSoundBytes(clickWAV)

// Play once on the first available channel.
snd.PlayOnce()

// Per-sound volume (0.0–1.0).
snd.SetVolume(0.6)

// Free when no longer needed.
snd.Free()
```

`snd.Play(channel, loops)` targets a specific mixer channel and loops `n` times
(0 = once, -1 = infinite).

### Music

```go
mus, err := audio.LoadMusic("background.ogg")
mus.Play(-1)          // loop indefinitely
// ...
audio.HaltMusic()
audio.FadeOutMusic(500)  // fade over 500 ms
audio.PauseMusic()
audio.ResumeMusic()
mus.Free()
```

### Volume

```go
audio.SetMasterVolume(0.8)   // sound effects, 0.0–1.0
audio.SetMusicVolume(0.5)    // music track, 0.0–1.0
```

---

## Accessibility

Standard widgets (Button, Input, Slider, ProgressBar, and more) expose
accessibility metadata automatically. The framework builds an `A11yNode` tree
from the layout after each frame and hands it to the platform backend:

- **macOS** — NSAccessibility (VoiceOver)
- **Linux** — AT-SPI2 (Orca, Accerciser)
- **Windows** — UI Automation provider (Narrator, NVDA; amd64 and arm64 only)
- **Web** — ARIA attributes

For custom `DrawCanvas` widgets, set `A11YLabel` and `A11YDescription` on the
config:

```go
gui.DrawCanvas(gui.DrawCanvasCfg{
    ID:              "chart",
    A11YLabel:       "Sales chart",
    A11YDescription: "Bar chart showing monthly sales for 2025",
    OnDraw:          renderChart,
})
```

These strings are used by the a11y tree walk and surfaced to assistive
technology.

---

## Time-travel debugging

Opt-in with `DebugTimeTravel: true` on `WindowCfg`. Implement the `Snapshotter`
interface on your state struct:

```go
type App struct { Count int }

func (s *App) Snapshot() any  { c := *s; return &c }
func (s *App) Restore(v any)  { *s = *v.(*App) }

app := gui.NewApp()
main := gui.NewWindow(gui.WindowCfg{
    State:           &App{},
    DebugTimeTravel: true,
})
backend.RunApp(app, main)
```

A scrubber window opens alongside the app. Drag the slider or use
`←`/`→`/`Home`/`End` to step through captured states. `Space` freezes the app.
`Esc` resumes live.

Use `w.Now()` instead of `time.Now()` anywhere the view depends on the clock —
this lets the scrubber produce correct output when rewound. The feature is
zero-cost when the flag is off and read-only: rewinding does not undo past I/O
side effects.

---

## Inspector

The layout inspector is a live debugging overlay that shows the current layout
tree — every node's type, ID, position, size, sizing mode, padding, color, and
event handlers. Press `Ctrl+I` (or `⌘I` on macOS) to toggle it.

Set `DebugInspector: true` on `WindowCfg` to start with the inspector open:

```go
w := gui.NewWindow(gui.WindowCfg{
    State:           &App{},
    DebugInspector:  true,
})
```

The inspector renders as a resizable sidebar with a tree view on the left and a
property panel on the right. Click any node in the tree to inspect its
properties.

---

## Spell checking

Spell check integrates with OS-level spell checkers — NSSpellChecker on macOS,
and a libhunspell binding on Linux — through `NativePlatform.SpellCheck`.

```go
type NativeSpellChecker interface {
    SpellCheck(text string) []SpellRange
    SpellSuggest(text string, startByte, lenBytes int) []string
    SpellLearn(word string)
}
```

Widgets with editable text surfaces (inputs, markdown views) register themselves
with the spell check backend automatically. On Linux the hunspell backend is
opt-in: build with `-tags hunspell` and install `libhunspell-dev` (see
[Installation](Installation#ubuntu--debian)). Without the tag, or on platforms
without a native spell checker, the methods return empty results (no-op, not an
error).

---

## Input masks

`gui.InputMask` applies a character-by-character mask to text input. Six
built-in presets cover common formats:

```go
type InputMaskPreset uint8

const (
    MaskNone          InputMaskPreset = iota
    MaskPhoneUS                       // (555) 123-4567
    MaskCreditCard16                  // 1234 5678 9012 3456
    MaskCreditCardAmex                // 1234 567890 12345
    MaskExpiryMMYY                    // 12/34
    MaskCVC                           // 123
)
```

Attach a mask to any `InputCfg`:

```go
gui.Input(gui.InputCfg{
    ID:        "cc-number",
    MaskPreset: gui.MaskCreditCard16,
    OnTextChanged: func(text string, ctx gui.EventCtx) {
        gui.State[App](ctx.Window).CardNumber = text
    },
})
```

For custom masks, set `Mask: "AA-999"` and provide `MaskTokens` — a slice of
`MaskTokenDef` values, one per custom symbol:

```go
gui.Input(gui.InputCfg{
    ID:   "custom-code",
    Mask: "AA-999",
    MaskTokens: []gui.MaskTokenDef{
        {Symbol: 'A', Matcher: unicode.IsUpper},
        {Symbol: '9', Matcher: unicode.IsDigit},
    },
})
```

`MaskTokenDef` has `Symbol`, `Matcher func(rune) bool`, and an optional
`Transform func(rune) rune` for input normalization. The defaults (`9`, `a`,
`*`) are available via `gui.InputMaskDefaultTokens()`.

Literal characters in the mask (spaces, dashes, parentheses) are inserted
automatically and skipped during cursor navigation.

---

## System tray

The system tray API creates OS-native tray icons with context menus. It lives on
the `App` (created with `gui.NewApp()`), not on `gui` directly:

```go
app := gui.NewApp()
app.ExitMode = gui.ExitOnTrayRemoved   // stay alive after last window closes

// In WindowCfg.OnInit, after the first window exists:
var handle *gui.SystemTrayHandle // declared first: OnAction uses it
handle, err := app.SetSystemTray(gui.SystemTrayCfg{
    IconPNG: trayIconBytes,
    Tooltip: "My App",
    Menu: []gui.NativeMenuItemCfg{
        {ID: "show", Text: "Show Window"},
        {Separator: true},
        {ID: "quit", Text: "Quit"},
    },
    OnAction: func(id string) {
        // Callbacks fire on the render goroutine.
        switch id {
        case "show":
            gui.State[App](w).Status = "Shown from tray"
        case "quit":
            app.RemoveSystemTray(handle)
            for _, win := range app.Windows() {
                win.Close()
            }
        }
    },
})
if err != nil {
    log.Printf("tray: %v", err)
}

// Later: update the icon/menu, or remove it.
app.UpdateSystemTray(handle, newCfg)
app.RemoveSystemTray(handle)
```

`NativeMenuItemCfg` supports `ID`, `Text`, `Submenu` (nested items), `Shortcut`,
and `Separator`. `OnAction` callbacks fire on the main window's render
goroutine. With `ExitOnTrayRemoved` the app keeps running after its windows
close. To quit from the tray, remove the tray and close every window with
`Close`: the app exits when no window and no tray remain. Do not send a quit
request there. It asks each window's `OnCloseRequest`, and a hook that hides the
window keeps the app running. Support varies by platform: full menu support on
Linux (StatusNotifierItem), basic icon + menu on Windows, and limited support on
macOS.

---

## Titlebar appearance

Set the window titlebar to dark or light mode independently of the app theme:

```go
w.TitlebarDark(true)  // dark titlebar (macOS NSAppearance, Windows DWM, Wayland libdecor)
w.TitlebarDark(false) // light / system default
```

The change takes effect immediately. Works on macOS, Windows 10 1809+, and
Wayland (libdecor GTK frame, per-process); a no-op elsewhere — the frame keeps
the variant the system gives it.

---

## Window furniture

`WindowCfg` carries the frame:

- `Transparent` (creation-time only) + `BgColor` alpha (read every frame) for
  see-through windows. On X11 a running compositing manager is required —
  without one the window renders black, which `gui.Debug` reports.
- `MinWidth`/`MinHeight`/`MaxWidth`/`MaxHeight` constrain user drags
  (`FixedSize` pins both). Honored on macOS, Windows, and X11.
- `Decorations: gui.DecorationNone` drops the native frame. A frameless window
  has nothing to grab, so add an app drag handle via `w.StartWindowDrag()` /
  `w.StartWindowResize()`.
- `w.SetWindowOpacity(v)` / `w.WindowOpacity()` fades the whole window at
  runtime (refused on a transparent Windows window — reported by `gui.Debug`).

```go
w := gui.NewWindow(gui.WindowCfg{
    State:       &App{},
    Title:       "overlay",
    Width:       400,
    Height:      300,
    Transparent: true,
    BgColor:     gui.RGBA(0, 0, 0, 128),
    MinWidth:    200,
    MinHeight:   150,
    Decorations: gui.DecorationNone,
    OnInit:      func(w *gui.Window) { w.SetView(mainView) },
})
```

See `examples/frameless/` for a runnable frameless window with a custom drag
header.

---

## Window visibility, app identity, and settings

Three APIs added in v0.80–v0.82 cover the app shell around the view:

**Show and hide** — `w.Hide()` removes a window from the screen without
destroying it, `w.Show()` brings it back raised and active, `w.IsVisible()`
reports the state. Hide keeps the window registered, so with `ExitOnTrayRemoved`
the app stays alive with no window showing — pair it with an `OnCloseRequest`
hook that hides instead of closing. Let that hook close the window where hiding
cannot work, or the close button does nothing: when the tray could not be
created, and when `IsVisible` is still true after `Hide`. The system-tray
example hides on close and re-shows from its menu item. Call `Hide` before
`backend.Run` to start with no window on screen. On the web, iOS, Android and
native Wayland no window can be hidden: `Hide` does nothing there and
`IsVisible` stays true.

`IsVisible` only knows the app's own `Hide`. `w.IsOccluded()` reports what the
OS does, such as a minimized window or an app in the background, and
`EventVisibilityChanged` reports each change of the two together. See
[Events](Events#when-nobody-sees-the-window).

**App manifest** — keep the app ID, name, version, build number, and icon in one
`appinfo.toml` beside `main.go` instead of repeating buildapp flags per
platform. The app embeds the same file and passes it as `WindowCfg.AppInfo`; the
window takes its title, file-access ID, X11 `WM_CLASS`, and native menubar name
from it (a value set in Go still wins). A translated app also sets
`languages = "en;de"`, so that macOS shows its own menu entries, such as Undo,
in the user's language. See `examples/app_manifest` and `docs/deployment.md` in
the framework repo.

**Settings store** — `gui.LoadSettings(w, &cfg)` / `gui.SaveSettings(w, cfg)`
persist one JSON-encoded struct without choosing a file location. The key is the
app ID from `WindowCfg.AppInfo` (both return `gui.ErrNoAppID` without one).
`LoadSettings` decodes into a struct already filled with defaults, so new fields
need no migration. Desktop and iOS write
`os.UserConfigDir()/<app ID>/settings.json`, web uses `localStorage`, Android
uses the app files directory, and `NewTestWindow` uses an in-memory store so
tests never touch disk. See `examples/settings`.

---

## Keep the display awake

A video player keeps the display from going dark while it plays:

```go
release := w.KeepAwake("Playing a video")
// ... playback ...
release()
```

- Each call is its own request, and `release` ends only that one. Two players in
  one app never end each other's request: the display may sleep once every
  request is released. Calling `release` a second time does nothing.
- The OS gets one request for the whole app. It is held while some window with a
  request is on screen (`IsVisible() && !IsOccluded()`). A minimized or hidden
  window, or an app in the background, lets the display sleep, and showing the
  window asks again. Closing a window ends its requests. The app does not have
  to release on `EventVisibilityChanged` itself.
- `KeepAwake` and `release` are safe from any goroutine, such as a playback
  loop, and from `AmendLayout`.
- The reason is a label for people. The OS shows it where it lists what keeps
  the computer awake, such as `powercfg /requests` on Windows. It gets the
  reason of the oldest request at the moment the display starts being kept on.
  An empty reason reads "Keeping the display awake".
- While the display stays on, the computer does not go to sleep either. Audio
  that plays on with no window on screen is not covered.

Where the platform refuses (a Linux desktop with neither the Wayland
idle-inhibit protocol nor the ScreenSaver service, an `http://` page in a
browser), `gui.Debug` (category `DebugWindowDegraded`) says so once; in a
browser the refusal goes to the browser console. An Android app's host must
apply the request; `examples/android_demo` shows how. Per platform:
[Native Platform Matrix](Native-Platform-Matrix#keep-display-awake). See
`examples/keep_awake/` for a runnable example.

---

## Widget sound feedback

`Button` and `Checkbox` (and keyboard/drag paths across widgets) emit audio cues
resolved from the theme's `SoundSet` — silent until the app installs a
`SoundPlayer` via the `gui/audio` package. Override per instance with `Sound`,
or suppress with `SoundDisabled`. Passing sound config into a nested
`ButtonCfg`/`CheckboxCfg` means passing `SoundDisabled` too — those resolve
their own precedence, and a resolved `SoundNone` reads there as "unset".

---

## Platform notes

### Input methods (IME)

IME composition is supported on all desktop backends. On X11 the backend speaks
D-Bus (`gui/backend/ibus`): the IBus protocol, which also covers fcitx 5, or one
of the two fcitx interfaces, which cover fcitx 4 with or without its
`fcitx-ipcportal` module. No XIM, no build tags. If both IBus and fcitx 4 run,
Go-Gui uses IBus. When an IME is reachable, key events are forwarded to it and
preedit/commit arrive as `EventIMEComposition` events. Otherwise keys pass
straight through. The IME panel (candidate window) is drawn by the IME itself.

### X11 PRIMARY selection

On X11, selecting text publishes it to the PRIMARY selection (independent of the
CLIPBOARD buffer), so mid-click pastes the last selection. Call
`w.SetPrimary(text)` to publish programmatically. `SetPrimaryFn` overrides the
publishing mechanism.

### Mouse cursors

Cursor shapes are set per window:

```go
w.SetMouseCursorIBeam()      // text editing
w.SetMouseCursorPointingHand()
w.SetMouseCursorCrosshair()
w.SetMouseCursorNotAllowed()
w.SetMouseCursorNS()         // vertical resize
w.SetMouseCursorEW()         // horizontal resize
w.SetMouseCursorResizeNESW() // diagonal
w.SetMouseCursorResizeNWSE()
w.SetMouseCursorAll()        // move
w.SetMouseCursorArrow()
```

Typical usage: `OnHover` / `OnMouseLeave` on a widget sets a cursor while
hovered, then restores `SetMouseCursorArrow()`.

---

## Rich text

Mixed-style text is built from runs and rendered by the `RTF` widget. Run
constructors cover the common cases — plain styled text, hyperlinks, line
breaks, abbreviations, and footnotes:

```go
t := gui.CurrentTheme()

rt := gui.RichText{Runs: []gui.RichTextRun{
    gui.RichRun("Normal text. ", t.TextStyleBody),
    gui.RichRun("Bold text. ", t.TextStyleBody.Bold()),
    gui.RichRun("Italic text. ", t.TextStyleBody.Italic()),
    gui.RichBr(),
    gui.RichLink("Click here", "https://example.com", t.TextStyleBody),
    gui.RichAbbr("HTML", "HyperText Markup Language", t.TextStyleBody),
    gui.RichFootnote("1", "A footnote", t.TextStyleBody),
}}

gui.RTF(gui.RTFCfg{
    RichText:      rt,
    Mode:          gui.TextModeWrap,
    BaseTextStyle: &t.TextStyleBody,
})
```

`RichLink` underlines and recolors its run. `RichAbbr` and `RichFootnote` show
their expansion as a tooltip on hover. For full Markdown rendering, use
`w.Markdown()` instead — see [Display Widgets](Widgets-Display#markdown).

---

## Font management

Register application fonts before calling `backend.Run` / `backend.RunApp`. They
are loaded into the text system at backend init and referenced by family name in
`TextStyle`:

```go
// From a file path (e.g. a font bundled in an .app resource directory):
gui.RegisterAppFont("assets/Inter-Regular.ttf")

// Or from embedded bytes — the text system persists the data itself:
//go:embed assets/Inter-Regular.ttf
var interRegular []byte

func main() {
    gui.RegisterAppFontBytes(interRegular)
    // ...
}

// In a view:
gui.Text(gui.TextCfg{
    Text: "Custom font",
    TextStyle: gui.TextStyle{
        Family: "Inter",
        Size:   16,
    },
})
```

Registration is process-global, so any window can resolve the family name. Fonts
are loaded once at startup, not per use. A font that fails to load is logged and
skipped — one unreadable font does not stop the window from coming up. For the
themed icon styles, retarget `ThemeCfg.IconFontFamily` at a registered font.
