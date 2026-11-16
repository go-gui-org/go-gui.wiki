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
| Dark titlebar  |       ✗       |     ✗      |      ✗       |     ✗      |    ✗    |  ✗  |
| Bookmarks      |       ✗       |     ✗      |      ✗       |     ✗      |    ✗    |  ✗  |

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
Announce needs Windows 10 1709 or later.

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
API. The framework moves no layout for the keyboard — read
`Window.SoftKeyboardInset` (`EventSoftKeyboard`) and adjust your own layout.

¹ iOS: autocorrect off, no marked-text (CJK) conversion yet, clipboard not
wired.

## Native Menubar

| Feature           | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| ----------------- | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| Set/Clear menubar |      ✓¹       |     ✗      |      ✗       |     ✗      |    ✗    |  ✗  |

¹ macOS: `NSMenu`/`NSMenuItem` via C bridge. Native menubar is an AppKit-only
concept.

## System Tray

| Feature              | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| -------------------- | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| Create/Update/Remove |      ✓¹       |     ✓²     |      ✓²      |     ✗      |    ✗    |  ✗  |

¹ macOS: `NSStatusBar` via C bridge.  
² Linux: StatusNotifierItem D-Bus (`sni` package). Windows: `Shell_NotifyIconW`
(`sni` package).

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

| Feature       | All platforms |
| ------------- | :-----------: |
| Dark titlebar |       ✗       |

No-op on all backends. Requires platform-specific window manager calls (macOS
`NSWindow.appearance`, Windows `DwmSetWindowAttribute`, Linux `GTK_CSD`).

## URI Opening

| Feature | macOS (Metal) | Linux (GL) | Windows (GL) | Web (WASM) | Android | iOS |
| ------- | :-----------: | :--------: | :----------: | :--------: | :-----: | :-: |
| OpenURI |      ✓¹       |     ✓²     |      ✓²      |     ✓³     |    ✓    | ✗⁴  |

¹ macOS: `open` command with scheme validation (http, https, mailto).  
² Linux: `xdg-open`. Windows: `rundll32 url.dll,FileProtocolHandler`.  
³ Web: `window.open(uri, '_blank')`.  
⁴ iOS validates URI scheme but returns "not implemented".

## Backend Selection Summary

| OS      | Default Backend | Alt Backend |              Build Tag              |
| ------- | :-------------: | :---------: | :---------------------------------: |
| macOS   |      Metal      |      —      |          `darwin && !ios`           |
| Linux   |       GL        |      —      |  `linux && !js && !android && !gl`  |
| Windows |       GL        |      —      | `windows && !js && !android && !gl` |
| Web     |   Web (WASM)    |      —      |            `js && wasm`             |
| Android |     Android     |      —      |              `android`              |
| iOS     |       iOS       |      —      |                `ios`                |

The GL backend can be forced on non-Apple desktop platforms with `-tags gl`
(build tag `!darwin && !js && !android && gl`). macOS always uses Metal —
`run_darwin.go` matches `darwin && !ios` unconditionally.
