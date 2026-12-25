# Native Platform Matrix

Feature support per backend and operating system. ✓ = functional, ✗ =
stub/unavailable.

## Consolidated Feature Matrix

| Feature        | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| -------------- | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| Open file      |       ✓       |     ✓      |      ✓       |     ✓      |    ✗    |  ✗  |
| Save file      |       ✓       |     ✓      |      ✓       |     ✓¹     |    ✗    |  ✗  |
| Folder dialog  |       ✓       |     ✓      |      ✓       |     ✓²     |    ✗    |  ✗  |
| Message dialog |       ✓       |     ✓      |      ✓       |     ✓      |    ✗    |  ✗  |
| Confirm dialog |       ✓       |     ✓      |      ✓       |     ✓      |    ✗    |  ✗  |
| Save/discard   |       ✓       |     ✓      |      ✓       |     ✗      |    ✗    |  ✗  |
| Print dialog   |       ✓       |     ✓⁴     |      ✓⁵      |     ✓⁶     |    ✗    |  ✗  |
| Notifications  |      ✓⁷       |     ✓⁸     |      ✓⁹      |    ✓¹⁰     |    ✓    |  ✗  |
| A11y tree sync |      ✓¹¹      |    ✓¹²     |     ✓²¹      |    ✓¹³     |    ✓    |  ✗  |
| IME input      |       ✓       |     ✓      |      ✓       |     ✓      |    ✓    | ✓²⁰ |
| Native menubar |      ✓¹⁴      |     ✗      |      ✗       |     ✗      |    ✗    |  ✗  |
| System tray    |      ✓¹⁵      |    ✓¹⁶     |     ✓¹⁶      |     ✗      |    ✗    |  ✗  |
| Spell check    |      ✓¹⁷      |    ✓¹⁸     |      ✗       |     ✗      |    ✗    |  ✗  |
| Open URI       |       ✓       |     ✓      |      ✓       |     ✓      |    ✓    | ✗¹⁹ |
| Dark titlebar  |      ✓²⁵      |    ✓²⁶     |     ✓²⁷      |     ✗      |    ✗    |  ✗  |
| Bookmarks      |       ✗       |     ✗      |      ✗       |     ✗      |    ✗    |  ✗  |
| Keep awake     |       ✓       |    ✓²²     |      ✓       |    ✓²³     |   ✓²⁴   |  ✓  |
| Screen, frame  |       ✓       |    ✓²⁸     |      ✓       |     ✗      |    ✗    |  ✗  |

¹ Web save uses File System Access API (`showSaveFilePicker`); falls back to
suggested filename.  
² Web folder uses `showDirectoryPicker`.  
⁴ Linux: PDF rendered to temp file, opened via `lpr` or `xdg-open`.  
⁵ Windows: PDF rendered to temp file, opened via `ShellExecuteW "print"`.  
⁶ Web: renders canvas to PNG in hidden iframe, calls `window.print()`.  
⁷ macOS: `osascript` display notification.  
⁸ Linux: `notify-send` via D-Bus.  
⁹ Windows: native WinRT notifications bound to the source executable (no
PowerShell, no temp tray icons); registration reuses developer identities across
`go run` builds.  
¹⁰ Web: `Notification` API with permission request.  
¹¹ macOS: NSAccessibility protocol via C bridge (VoiceOver).  
¹² Linux: AT-SPI D-Bus via `atspi` bridge.  
¹³ Web: DOM ARIA attributes on canvas-adjacent elements.  
¹⁴ macOS: `NSMenu`/`NSMenuItem` via C bridge. Native menubar is an AppKit-only
concept.  
¹⁵ macOS: `NSStatusBar` via C bridge.  
¹⁶ Linux: StatusNotifierItem D-Bus (`sni` package). Windows: `Shell_NotifyIconW`
(`sni` package).  
¹⁷ macOS: NSSpellChecker via C bridge.  
¹⁸ Linux requires `hunspell` build tag and `libhunspell-dev` at build time.  
¹⁹ iOS validates URI scheme but returns "not implemented". ²⁰ iOS text input and
soft keyboard ship since v0.81: tapped fields open the `Keyboard` kind asked
for, hardware keyboards type (arrows, Tab, Escape, ⌘ shortcuts). Autocorrect
off, marked text (CJK conversion) not yet supported, clipboard not wired. ²¹
Windows: UI Automation provider for Narrator and NVDA, amd64 and arm64 only.
Announce needs Windows 10 1709 or later. ²² Linux: Wayland idle-inhibit protocol
(KWin, sway, Hyprland, GNOME 45+); X11, weston and GNOME before 45 use the
desktop's ScreenSaver D-Bus service. ²³ Web: HTTPS or localhost only. ²⁴
Android: the app's host applies it; see `examples/android_demo`. Details under
[Keep Display Awake](#keep-display-awake).  
²⁵ macOS: `w.TitlebarDark` pins the window appearance (frame, title, buttons,
vibrancy backdrop); dialogs and the menu bar keep the system's.  
²⁶ Wayland only: switches a frame drawn by libdecor's GTK plugin (GNOME).
Per-process — the last call sets it for every window's frame. X11: no-op.  
²⁷ Windows 10 version 1809 or later: sets the window caption. A call before
`Run` applies before the window shows; a call while shown animates from the old
variant.  
²⁸ X11 only: `Window.Screen`, `Window.Screens`, `Window.FrameInsets` and
`EventScreensChanged`. Wayland reports `ok` false and a `nil` list, and sends no
event.

## Dialogs

| Feature             | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| ------------------- | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| Open file           |       ✓       |     ✓      |      ✓       |     ✓      |    ✗    |  ✗  |
| Save file           |       ✓       |     ✓      |      ✓       |     ✓¹     |    ✗    |  ✗  |
| Open folder         |       ✓       |     ✓      |      ✓       |     ✓²     |    ✗    |  ✗  |
| Message (alert)     |       ✓       |     ✓      |      ✓       |     ✓      |    ✗    |  ✗  |
| Confirm (OK/Cancel) |       ✓       |     ✓      |      ✓       |     ✓      |    ✗    |  ✗  |
| Save/Discard/Cancel |       ✓       |     ✓      |      ✓       |     ✗      |    ✗    |  ✗  |

¹ Web save uses File System Access API (`showSaveFilePicker`); falls back to
suggested filename.  
² Web folder uses `showDirectoryPicker`.

## Printing

| Feature      | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| ------------ | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| Print dialog |       ✓       |     ✓¹     |      ✓²      |     ✓³     |    ✗    |  ✗  |

¹ Linux: PDF rendered to temp file, opened via `lpr` or `xdg-open`.  
² Windows: PDF rendered to temp file, opened via `ShellExecuteW "print"`.  
³ Web: renders canvas to PNG in hidden iframe, calls `window.print()`.

## Notifications

| Feature         | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| --------------- | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| OS notification |      ✓¹       |     ✓²     |      ✓³      |     ✓⁴     |    ✓    |  ✗  |

¹ macOS: `osascript` display notification.  
² Linux: `notify-send` via D-Bus.  
³ Windows: native WinRT notifications bound to the source executable.  
⁴ Web: `Notification` API with permission request.

## Accessibility

| Feature        | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| -------------- | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| Init/Sync      |      ✓¹       |     ✓²     |      ✓⁴      |     ✓³     |    ✓    |  ✗  |
| Announce       |       ✓       |     ✓      |      ✓⁵      |     ✓      |    ✓    |  ✗  |
| Full tree sync |       ✓       |     ✓      |      ✓⁴      |     ✓      |    ✓    |  ✗  |

¹ macOS: NSAccessibility protocol via C bridge (VoiceOver).  
² Linux: AT-SPI D-Bus via `atspi` bridge.  
³ Web: DOM ARIA attributes on canvas-adjacent elements.  
⁴ Windows: UI Automation provider (Narrator, NVDA). amd64 and arm64 only; other
Windows architectures get no accessibility.  
⁵ Windows: `UiaRaiseNotificationEvent`, Windows 10 1709 or later.

## IME / Text Input

| Feature                                           | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| ------------------------------------------------- | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| Start/Stop                                        |       ✓       |     ✓      |      ✓       |     ✓      |    ✓    |  ✓  |
| Cursor rect                                       |       ✓       |     ✓      |      ✓       |     ✓      |    ✓    |  ✓  |
| Soft keyboard (`Keyboard` kind, show/hide, inset) |   ✗ (no-op)   | ✗ (no-op)  |  ✗ (no-op)   |     ✓      |    ✓    | ✓¹  |

macOS: native IME via AppKit. Linux/Windows: native IME via platform input APIs.
Android: native Kotlin bridge. Web: hidden `<input>` element. iOS: UIKit soft
keyboard; hardware keyboards type. Desktop backends ignore the soft-keyboard
API. The framework lays the view out above the keyboard: a `FillFill` root and
dialogs fit the area above it, and the focused field scrolls into view (#1109).
`Window.SoftKeyboardInset` (`EventSoftKeyboard`) still reports the height. Set
`WindowCfg.SoftKeyboardOverlays` to place content yourself.

¹ iOS: autocorrect off, no marked-text (CJK) conversion yet, clipboard not
wired.

## Native Menubar

| Feature           | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| ----------------- | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| Set/Clear menubar |      ✓¹       |     ✗      |      ✗       |     ✗      |    ✗    |  ✗  |

¹ macOS: `NSMenu`/`NSMenuItem` via C bridge. Native menubar is an AppKit-only
concept.

A click on an item runs the command whose ID equals the item's `ID`, if the
command registry holds one, else calls `NativeMenubarCfg.OnAction`.
`NativeMenuItemCfg.CommandID` is not read: give the item the command's ID as its
`ID`.

The menus that go-gui adds (the app menu, Edit and Window) have the texts of the
app's locale and follow `gui.SetLocale`. The app's own menus keep the texts it
gave them: after a change of locale, call `App.SetNativeMenubar` again with the
new ones.

macOS names Undo and Redo and adds entries of its own, such as Start Dictation.
go-gui does not translate those. macOS shows them in the user's language if the
app's `Info.plist` lists that language under `CFBundleLocalizations`, and in
English if the app lists none. It picks the language when the app starts.
`buildapp` writes that list from the `languages` key of `appinfo.toml`, or from
`-languages`. `NativeMenubarCfg.SuppressSystemEditItems` removes AutoFill,
Writing Tools and Dictation from the Edit menu in any language.

## System Tray

| Feature              | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| -------------------- | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| Create/Update/Remove |      ✓¹       |     ✓²     |      ✓²      |     ✗      |    ✗    |  ✗  |

¹ macOS: `NSStatusBar` via C bridge.  
² Linux: StatusNotifierItem D-Bus (`sni` package). Windows: `Shell_NotifyIconW`
(`sni` package).

On Linux the desktop must show StatusNotifierItem icons. Stock GNOME does not:
it needs the "AppIndicator and KStatusNotifierItem Support" extension. Without a
tray host `SetSystemTray` returns an error, so check it and do not hide a window
that only the tray could bring back.

## Window Visibility

| Feature                  | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| ------------------------ | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| `Hide` / `Show`          |       ✓       |     ✓¹     |      ✓       |     ✗      |    ✗    |  ✗  |
| `IsOccluded`: minimized  |       ✓       |     ✓      |      ✓       |     ✓²     |    —    |  —  |
| `IsOccluded`: covered    |       ✓       |     ✗³     |      ✗       |     ✗⁴     |    —    |  —  |
| `IsOccluded`: background |       —       |     —      |      —       |     ✓²     |   ✓⁵    | ✓⁶  |
| `EventVisibilityChanged` |       ✓       |     ✓      |      ✓       |     ✓      |   ✓⁵    |  ✓  |

Where `Hide` is ✗ it does nothing and `IsVisible` stays true.

¹ X11 only. Native Wayland cannot hide a window yet. ² Web: the page is hidden,
by another tab or a minimized browser. ³ Wayland reports a fully covered window
about a second late, and a window on another workspace or behind a locked
screen. X11 reports minimize only. Under GNOME on Wayland, opening the
Activities overview right after minimizing counts as showing the window for a
moment. ⁴ Web: depends on browser and OS. ⁵ Android: the activity is stopped.
The app's host must call `VisibilityChanged` from `onStart` / `onStop`; see
`examples/android_demo`. A paused activity in multi-window mode is still on
screen and does not count. ⁶ iOS: Control Center, the notification pull-down and
a system alert do not count.

## Keep Display Awake

`Window.KeepAwake` holds one OS request for the whole app while some window with
a request is on screen.

| Platform | Request                                                           | Where to see it                 |
| -------- | ----------------------------------------------------------------- | ------------------------------- |
| macOS    | `NSProcessInfo` activity, `NSActivityIdleDisplaySleepDisabled`    | `pmset -g assertions`           |
| Linux    | Wayland: an idle inhibitor per window, X11: ScreenSaver via D-Bus | `gnome-session-inhibit --list`  |
| Windows  | power request for the display and the system                      | `powercfg /requests` (as admin) |
| Web      | Screen Wake Lock                                                  | the browser's developer tools   |
| Android  | `FLAG_KEEP_SCREEN_ON`, set by the app's host                      |                                 |
| iOS      | `UIApplication.idleTimerDisabled`                                 |                                 |

- Linux: on Wayland every window carries an idle inhibitor; sway shows it as
  `inhibit_idle` in `swaymsg -t get_tree`, and GNOME lists it under "mutter". A
  compositor without the protocol (weston, GNOME before 45) gets the D-Bus
  request, and an X11 desktop without the ScreenSaver service ignores it;
  `gui.Debug` says so once.
- Windows: on a Modern Standby PC running on battery, Windows ends the system
  part five minutes after the sleep timeout.
- Web: the page must be HTTPS or localhost. The browser may refuse, for example
  in power saver mode; the reason goes to the browser console. A lock the
  browser drops while the page stays visible is asked for again.
- Android: the host polls `PendingKeepAwake()` each frame and sets the flag on
  the activity's window; `examples/android_demo` shows it.
- iOS: works under a Swift host too.

## Spell Check

| Feature       | macOS (Metal) | Linux (GL)¹ | Windows (GL) | Web (WASM) | Android | iOS |
| ------------- | :-----------: | :---------: | :----------: | :--------: | :-----: | :-: |
| Check/Suggest |       ✓       |      ✓      |      ✗       |     ✗²     |    ✗    |  ✗  |
| Learn word    |       ✓       |      ✓      |      ✗       |     ✗      |    ✗    |  ✗  |

¹ Linux requires `hunspell` build tag and `libhunspell-dev` at build time.
Without the tag, falls to `spellcheck_other.go` stub.  
² Web: "no browser JS API exposes spell results" — upstream limitation.

## Security-Scoped Bookmarks

| Feature           | All platforms |
| ----------------- | :-----------: |
| Load/Persist/Stop |       ✗       |

Bookmark support (macOS security-scoped URLs for sandboxed file access) is
unimplemented on all backends. The macOS C dialog layer parses `bookmarkData`
from `NSOpenPanel`, but the Go side does not consume it.

## Titlebar Dark

| Feature       | macOS (Metal) | Linux | Windows (GL) | Web (WASM) | Android | iOS |
| ------------- | :-----------: | :---: | :----------: | :--------: | :-----: | :-: |
| Dark titlebar |      ✓²⁵      |  ✓²⁶  |     ✓²⁷      |     ✗      |    ✗    |  ✗  |

²⁵ macOS: `w.TitlebarDark` pins the window appearance.  
²⁶ Wayland only (libdecor GTK frame); X11 is a no-op.  
²⁷ Windows 10 version 1809 or later.

## URI Opening

| Feature | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| ------- | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| OpenURI |      ✓¹       |     ✓²     |      ✓²      |     ✓³     |    ✓    | ✗⁴  |

¹ macOS: `open` command with scheme validation (http, https, mailto).  
² Linux: `xdg-open`. Windows: `rundll32 url.dll,FileProtocolHandler`.  
³ Web: `window.open(uri, '_blank')`.  
⁴ iOS validates URI scheme but returns "not implemented".

## Backend Selection Summary

| OS      |          Default Backend          | Build constraint             |
| ------- | :-------------------------------: | ---------------------------- |
| macOS   |               Metal               | `darwin && arm64 && !ios`    |
| Linux   | GL (Wayland-first¹, X11 fallback) | `linux && !js && !android`   |
| Windows |                GL                 | `windows && !js && !android` |
| Web     |            Web (WASM)             | `js && wasm`                 |
| Android |              Android              | `android`                    |
| iOS     |                iOS                | `ios`                        |

¹ On Linux the backend tries native Wayland first (`GOGUI_WAYLAND=0` keeps X11,
`GOGUI_WAYLAND=1` forces Wayland). Renderer selection is a runtime choice, not a
build tag: `GOGUI_RENDERER=soft` asks for the CPU renderer (no EGL),
`GOGUI_RENDERER=gl` pins OpenGL, unset auto-picks (software rasterizer gets the
CPU renderer, and so does a transparent X11 window when GL has no alpha visual
and a compositing manager runs). macOS always uses Metal, through purego with no
cgo. darwin/amd64 (Intel) stops at link
(`macOS_requires_arm64__Intel_Macs_are_not_supported`).
