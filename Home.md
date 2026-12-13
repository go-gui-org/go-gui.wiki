# go-gui

**Cross-platform, hybrid immediate-mode GUI framework for Go — no virtual DOM,
no diffing, just fast, composable UI.**

Go-gui is built on a simple premise: every frame, a plain Go function returns a
layout tree that gets sized, positioned, and rendered directly to the screen.
State lives in a single typed slot per window. No widget objects to manage, no
lifecycle hooks to wire up, no hidden machinery keeping views and models in
sync. You write a function. The framework calls it.

That simplicity does not come at the cost of capability. Go-gui ships with 50+
widgets, a full animation subsystem, GPU-accelerated rendering, production-grade
accessibility, and native platform integration — all available from day one,
without additional configuration.

---

## Why go-gui

Most Go GUI toolkits ask you to accept a tradeoff: either the simplicity of an
immediate-mode approach or the power of a retained-mode system. The
immediate-mode path keeps code simple but struggles at scale — state management
becomes manual, large datasets require hand-rolled virtualization, and
accessibility is typically absent. The retained-mode path solves those problems
but introduces widget ownership models, observable-property wiring, and
framework magic that grows increasingly opaque as apps get larger.

Go-gui takes a different approach. The surface API is immediate-mode — plain Go
functions, minimal boilerplate, predictable data flow. Beneath it, a retained
layout engine handles sizing, scrolling, focus, and animation with a stable
identity system. You get the clarity of immediate mode and the capability of a
retained framework, without managing either one directly.

A few specific points:

- **No allocation pressure from the view model.** The layout tree is rebuilt
  each frame from value types. The framework does not allocate per-widget heap
  objects that the GC must track.
- **Virtualization is built in.** DataGrid renders large datasets with no manual
  tuning. The framework handles which rows are in view.
- **Accessibility is not optional.** Semantic ARIA roles, IME support, and
  platform accessibility trees (AT-SPI on Linux, NSAccessibility on macOS) are
  part of the core, not an afterthought.
- **Time-travel debugging ships with the framework.** Opt in with one flag. A
  scrubber window lets you rewind app state frame by frame.

---

## Capabilities at a glance

| Area                | Details                                                                                                                                                                                              |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Widgets**         | 50+ built-in: inputs, selectors, tables, trees, tabs, menus, dialogs, toasts, breadcrumbs, date pickers, color pickers, spinners, segmented controls, ThinkingOrb AI loaders, input groups, and more |
| **Layouts**         | Row, Column, Wrap, Canvas, Splitter, DockPanel, ExpandPanel, OverflowPanel, RotatePanel                                                                                                              |
| **Data**            | DataGrid with virtual rows, multi-column sort, per-column filters, inline editing, CSV/TSV/XLSX/PDF export                                                                                           |
| **Rendering**       | Metal (macOS/iOS); native Wayland + X11/EGL (Linux, `GOGUI_RENDERER=soft` CPU fallback) / Win32 + WGL (Windows); Web/WASM (Canvas2D/WebGL); Android; custom GPU shaders; 4x MSAA edge antialiasing   |
| **Text**            | Professional-grade shaping via go-glyph: bidi/RTL, emoji, grapheme clusters, Markdown, RTF, syntax highlighting                                                                                      |
| **Animation**       | Keyframe, spring, tween, hero transitions, layout (FLIP-style)                                                                                                                                       |
| **Effects**         | Box shadows, Gaussian blur, color filters (grayscale, sepia, contrast, brightness), SVG                                                                                                              |
| **Input**           | Touch gestures: tap, double-tap, long-press, pan, swipe, pinch, rotate                                                                                                                               |
| **Platform**        | Native file/print dialogs, OS notifications, system tray, native menus, spell check, IME, multi-window                                                                                               |
| **Accessibility**   | AT-SPI (Linux), NSAccessibility (macOS), UI Automation (Windows), full ARIA role tree                                                                                                                |
| **Developer tools** | Time-travel debugger, headless testing (no display server), layout inspector                                                                                                                         |

---

## Sibling projects

| Project                                                | Description                                         |
| ------------------------------------------------------ | --------------------------------------------------- |
| [go-charts](https://github.com/go-gui-org/go-charts)   | Interactive chart widgets                           |
| [go-edit](https://github.com/go-gui-org/go-edit)       | Code editor widget                                  |
| [go-kite](https://github.com/go-gui-org/go-kite)       | Desktop Bluesky client                              |
| [go-map](https://github.com/go-gui-org/go-map)         | SMIL map widgets                                    |
| [go-term](https://github.com/go-gui-org/go-term)       | Embeddable terminal emulator                        |
| [go-webview](https://github.com/go-gui-org/go-webview) | Web pages in a native window beside a go-gui window |
| [go-video](https://github.com/go-gui-org/go-video)     | Video playback for Go-Gui apps                      |
| [go-glyph](https://github.com/go-gui-org/go-glyph)     | Text rendering engine                               |

---

## Wiki

| Page                                             | What it covers                                                            |
| ------------------------------------------------ | ------------------------------------------------------------------------- |
| [Installation](Installation)                     | System requirements, per-OS dependency setup, getting the module          |
| [Getting Started](Getting-Started)               | First app walkthrough — window, state, view function, widgets             |
| [Architecture](Architecture)                     | Immediate-mode paradigm, frame pipeline, core types, package map          |
| [Widgets](Widgets)                               | Widget catalogue by category                                              |
| [Layouts](Layouts)                               | Layout system, sizing modes, containers                                   |
| [Events](Events)                                 | Event types, routing, handlers, propagation                               |
| [Focus and Scrolling](Focus-and-Scrolling)       | The ID system — auto-generated IDs, focus, scroll API                     |
| [State Management](State-Management)             | Per-window typed state, StateMap                                          |
| [Theming](Theming)                               | Built-in themes, role types, ColorSets, custom themes, system appearance  |
| [Custom Shaders](Custom-Shaders)                 | Writing custom GPU shaders                                                |
| [Animations](Animations)                         | Tween, spring, keyframe, hero, layout transitions                         |
| [Graphics](Graphics)                             | DrawCanvas, SVG, gradients, shaders, visual effects                       |
| [Debugging](Debugging)                           | Time-travel debugger, layout inspector                                    |
| [Testing](Testing)                               | Headless testing, TestStep soak harness                                   |
| [Advanced](Advanced)                             | Multi-window, keyboard commands, gestures, native integration, audio      |
| [Locales](Locales)                               | Locale system — number, date, currency formatting; built-in presets; i18n |
| [Native Platform Matrix](Native-Platform-Matrix) | Per-backend feature support (dialogs, IME, tray, a11y, soft keyboard)     |
