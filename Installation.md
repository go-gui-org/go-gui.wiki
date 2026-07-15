# Installation

## Requirements

- **Go 1.26 or later**
- **A C toolchain (CGo)** — the desktop backends are native and SDL2-free:
  Metal on macOS, X11 + EGL on Linux, Win32 + WGL on Windows. Text shaping and
  rasterization are pure Go via [go-glyph](https://github.com/go-gui-org/go-glyph) —
  no FreeType, HarfBuzz, Pango, CoreText, or DirectWrite libraries are required.

---

## macOS

Install the Xcode Command Line Tools (provides clang for CGo) and Go:

```bash
xcode-select --install
brew install go
```

Metal, QuartzCore, AppKit, and Cocoa are system frameworks — nothing else to install.

---

## Ubuntu / Debian

```bash
sudo apt-get update
sudo apt-get install -y golang gcc pkg-config libgl1-mesa-dev libx11-dev
```

Optional features pull in extra libraries:

| Feature                            | Extra packages    |
| ---------------------------------- | ----------------- |
| Audio (apps importing `gui/audio`) | `libasound2-dev`  |
| Spell checking (`-tags hunspell`)  | `libhunspell-dev` |

---

## Fedora / RHEL

```bash
sudo dnf install -y golang gcc pkgconf-pkg-config mesa-libGL-devel libX11-devel
```

Optional: `alsa-lib-devel` (audio), `hunspell-devel` (`-tags hunspell`).

---

## Arch Linux

```bash
sudo pacman -Syu --noconfirm go gcc pkgconf mesa libx11
```

Optional: `alsa-lib` (audio), `hunspell` (`-tags hunspell`).

---

## Windows

CGo requires a **mingw-w64** GCC toolchain (MSVC is not supported). MSYS2 is the
recommended way to get one — install [MSYS2](https://www.msys2.org/), then from the
**MSYS2 MinGW x64** shell:

```bash
pacman -S --needed mingw-w64-x86_64-go mingw-w64-x86_64-gcc
```

Use the **MSYS2 MinGW x64** shell for `go build` and `go run`. Any other mingw-w64
distribution (w64devkit, WinLibs) also works, as does cross-compiling from
Linux/macOS with `CC=x86_64-w64-mingw32-gcc`. The backend links only system
libraries (`opengl32`, `gdi32`) — no third-party DLLs are needed.

---

## Get the module

```bash
go get github.com/go-gui-org/go-gui
```

---

## Verify the install

Run the minimal example to confirm the toolchain is wired up correctly:

```bash
go run github.com/go-gui-org/go-gui/examples/get_started@latest
```

Or, after cloning the repository:

```bash
go run ./examples/get_started/
```

A small window with a click counter should appear. If you see it, everything is working.

For a full tour of the widget library, run the showcase:

```bash
go run ./examples/showcase/
```

---

## Backend selection

`backend.Run(w)` automatically selects the native backend per platform — Metal on macOS,
X11 + EGL on Linux, Win32 + WGL on Windows (force the portable OpenGL path with the `gl`
build tag). To target a specific backend explicitly:

```go
import "github.com/go-gui-org/go-gui/gui/backend/metal" // macOS, Metal
import "github.com/go-gui-org/go-gui/gui/backend/gl"    // cross-platform, OpenGL
import "github.com/go-gui-org/go-gui/gui/backend/web"   // WASM / browser
import "github.com/go-gui-org/go-gui/gui/backend/ios"   // iOS, Metal + UIKit
```

For headless testing (CI, unit tests) no backend is needed at all — the injected
backend interfaces are nil in tests, and all layout and widget logic runs without
a display server.
