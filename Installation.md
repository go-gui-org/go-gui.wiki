# Installation

## Requirements

- **Go 1.26 or later**
- **CGo-free everywhere except macOS** — the Metal backend is Objective-C, so
  macOS needs a C compiler. The Xcode Command Line Tools provide one (`clang`,
  see below). Linux and Windows build fully cgo-free
  (`CGO_ENABLED=0 go build ./...`). The desktop backends are native: Metal on
  macOS, X11 + EGL on Linux, Win32 + WGL on Windows. Text shaping and
  rasterization are pure Go via
  [go-glyph](https://github.com/go-gui-org/go-glyph) — no FreeType, HarfBuzz,
  Pango, CoreText, or DirectWrite libraries are required.

---

## macOS

Install the Xcode Command Line Tools (provides clang for CGo) and Go:

```bash
xcode-select --install
brew install go
```

Metal, QuartzCore, AppKit, and Cocoa are system frameworks — nothing else to
install.

---

## Ubuntu / Debian

```bash
sudo apt-get update
sudo apt-get install -y golang
```

No C toolchain or development headers are needed — X11 and the OpenGL context
come from pure-Go X11 and a dlopen'd `libEGL.so.1` (Mesa, usually already
installed by the graphics drivers). If it is missing, install `libegl1`.

Optional features pull in extra libraries (these are the cgo exceptions):

| Feature                               | Extra packages    |
| ------------------------------------- | ----------------- |
| Audio (`-tags otoaudio`, ALSA output) | `libasound2-dev`  |
| Spell checking (`-tags hunspell`)     | `libhunspell-dev` |

Default audio on Linux needs no packages — the default output sink is a pure-Go
PulseAudio client (requires a running PulseAudio/PipeWire server).

---

## Fedora / RHEL

```bash
sudo dnf install -y golang
```

The EGL runtime (`mesa-libEGL`) is usually already present via the graphics
drivers. Optional: `alsa-lib-devel` (`-tags otoaudio`), `hunspell-devel`
(`-tags hunspell`).

---

## Arch Linux

```bash
sudo pacman -Syu --noconfirm go
```

The EGL runtime (`mesa`) is usually already present via the graphics drivers.
Optional: `alsa-lib` (`-tags otoaudio`), `hunspell` (`-tags hunspell`).

---

## Windows

Nothing to install — the standard Go toolchain alone is sufficient. The backend
talks to Win32 + WGL directly through `golang.org/x/sys` syscalls, so no
mingw-w64, MSVC, or third-party DLLs are needed. Build and run with the standard
Go toolchain as usual.

---

## Get the module

```bash
go get github.com/go-gui-org/go-gui
```

---

## Verify the install

Run the minimal example to verify the installation:

```bash
go run github.com/go-gui-org/go-gui/examples/get_started@latest
```

Or, after cloning the repository:

```bash
go run ./examples/get_started/
```

A small window with a click counter appears. If you see it, the installation
works.

For a full tour of the widget library, run the showcase:

```bash
go run ./examples/showcase/
```

---

## Backend selection

`backend.Run(w)` automatically selects the native backend per platform — Metal
on macOS, X11 + EGL on Linux, Win32 + WGL on Windows. To force the portable
OpenGL path on Linux/Windows, use the `gl` build tag (macOS always uses Metal).
To target a specific backend explicitly:

```go
import "github.com/go-gui-org/go-gui/gui/backend/metal" // macOS, Metal
import "github.com/go-gui-org/go-gui/gui/backend/gl"    // cross-platform, OpenGL
import "github.com/go-gui-org/go-gui/gui/backend/web"   // WASM / browser
import "github.com/go-gui-org/go-gui/gui/backend/ios"   // iOS, Metal + UIKit
import "github.com/go-gui-org/go-gui/gui/backend/android" // Android
```

Web pages with a strict Content-Security-Policy (no `'unsafe-eval'`) must load
`gui/backend/web/gogui.js` with a `<script>` tag; without it triangle meshes
fall back to a slow path. See [Native Platform Matrix](Native-Platform-Matrix)
for per-backend feature support.

For headless testing (CI, unit tests) no backend is needed at all — the injected
backend interfaces are nil in tests, and all layout and widget logic runs
without a display server.
