# Muster

[![Swift](https://img.shields.io/badge/Swift-6.x-F05138.svg?logo=swift&logoColor=white)](https://swift.org/)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20FreeBSD-blue.svg)](#supported-platforms)
[![Display](https://img.shields.io/badge/Display-X11-orange.svg)](#architecture)
[![License](https://img.shields.io/badge/License-LGPL--2.1-lightgrey.svg)](LICENSE)

> **Muster** (from the German *Muster* — "pattern", "template", a synonym for "motif") is a modern **Swift** fork and rewrite of the **Motif** widget toolkit used by the **Common Desktop Environment (CDE)** on **X11**, designed for memory safety, clean modularity, and long-term maintainability.

---

## Overview

The name **Muster** comes from the German word *Muster* (meaning *pattern* or *motif*), reflecting its direct lineage from the classic **Motif** toolkit that powers the **Common Desktop Environment (CDE)**.

Legacy Motif relies heavily on C pointer arithmetic, `Xt` intrinsics, varargs resource lists, and manual memory management. **Muster** replaces those fragile layers with Swift's type safety, value semantics, and deterministic ownership while preserving the unmistakable visual identity and behavioral contracts of CDE.

### Core Goals
- **Memory & Type Safety:** Eliminate raw `XtArgVal` casting, unsafe pointer chains, and manual widget lifecycle leaks using Swift 6 concurrency and ownership guarantees.
- **Authentic CDE Fidelity:** Preserve classic Motif 3D bevel/shadow rendering, keyboard traversal (`Tab` / arrow navigation), focus rings, and geometry management rules.
- **Modular X11 Integration:** Isolate low-level Xlib/X11 calls behind a thin C/Swift interop boundary so widgets and layout engines remain pure, testable Swift.
- **Drop-In Modernization Path:** Provide clean Swift APIs and C-ABI compatibility shims to incrementally modernize CDE components (such as `dtpanel`, dialogs, and system utilities) on **FreeBSD** and **Linux**.

---

## Architecture

Muster separates low-level X11 protocol primitives from layout negotiation, theming, and concrete widget implementations:

```mermaid
graph TD
    subgraph Application["CDE & Application Layer"]
        CDE["CDE Components (dtpanel, Dialogs, Utilities)"]
        App["Swift / C X11 Applications"]
    end

    subgraph Muster["Muster Toolkit (Swift)"]
        Widgets["MusterWidgets<br/>(PushButton, Label, RowColumn, Form, BulletinBoard)"]
        Core["MusterCore<br/>(Widget Tree, Geometry Manager, Event Loop, Focus)"]
        Theme["MusterTheme<br/>(Xrm Resources, CDE Palettes, 3D Bevel Renderer)"]
    end

    subgraph System["Native / X11 Interop Layer"]
        Bridge["CX11Bridge<br/>(Thin C/Swift Module Map)"]
        X11["Xlib / X11 Server / Fontconfig / Xft"]
    end

    CDE --> Widgets
    App --> Widgets
    Widgets --> Core
    Widgets --> Theme
    Core --> Bridge
    Theme --> Bridge
    Bridge --> X11
```

### Module Breakdown

| Module | Responsibility |
| :--- | :--- |
| **`CX11Bridge`** | Thin C module map exposing `Display`, `Window`, `GC`, `XEvent`, `Xrm`, and font primitives directly to Swift without `Xt` bloat. |
| **`MusterCore`** | Base `Widget` protocol/class hierarchy, parent-child tree management, geometry negotiation (`XtGeometryManager` equivalent), input dispatch, and keyboard focus traversal. |
| **`MusterTheme`** | CDE color palette calculation (top/bottom shadow, select, and foreground auto-contrast derivation), X Resource Manager (`Xrm`) parsing, and 3D bevel drawing routines. |
| **`MusterWidgets`** | Concrete Motif primitives (`Label`, `PushButton`, `ToggleButton`, `TextField`, `Separator`) and manager containers (`BulletinBoard`, `RowColumn`, `Form`, `MainWindow`). |

---

## Event & Rendering Pipeline

When an X11 event arrives on the display connection, Muster translates the raw `XEvent` into a typed Swift event, routes it through the active widget or focus manager, and triggers damage-bounded redraws:

```mermaid
sequenceDiagram
    autonumber
    participant XServer as X11 Server
    participant Loop as MusterEventLoop
    participant Core as MusterCore (Widget Tree)
    participant Widget as MusterWidgets (e.g. PushButton)
    participant Renderer as MusterTheme (3D Bevel / GC)

    XServer->>Loop: XNextEvent (Expose / ButtonPress / KeyPress)
    Loop->>Loop: Decode XEvent into typed MusterEvent
    Loop->>Core: Dispatch to target Window / Focus owner
    Core->>Widget: handle(event: MusterEvent)
    alt State Changed (Armed / Focused / Exposed)
        Widget->>Widget: Update internal state & invoke callbacks
        Widget->>Renderer: drawBevelAndLabel(in: DrawableContext)
        Renderer->>XServer: XDrawSegments / XFillRectangle / XftDrawString
    end
```

---

## Geometry Negotiation Lifecycle

Like classic Motif, container widgets (`RowColumn`, `Form`, `BulletinBoard`) negotiate sizes dynamically with their children whenever fonts, labels, or window dimensions change:

```mermaid
flowchart LR
    A[Child Property / Label Change] --> B[Request Geometry Update]
    B --> C{Parent Manager Policy}
    C -->|Approved| D[Parent Recomputes Layout]
    C -->|Constrained| E[Parent Applies Clamped Bounds]
    D --> F[Propagate Resize to Subtree]
    E --> F
    F --> G[Invalidate & Queue Expose Redraw]
```

---

## Supported Platforms

- **FreeBSD** (14.x / 15.x on `amd64` & `arm64`, Xorg / X11)
- **Linux** (openSUSE, Fedora, Debian, AlmaLinux on `x86_64` & `aarch64`, Xorg / X11)

> **Note:** Running GUI targets requires an active X11 display (`DISPLAY=:0`) or a virtual framebuffer such as `Xvfb` for headless CI testing.

---

## Building & Running

### Prerequisites

- **Swift Toolchain:** Swift 6.0 or newer (`swift --version`)
- **X11 Development Libraries:** `libX11`, `libXft`, `fontconfig` (and optionally `libXm` / `libXt` for side-by-side compatibility testing)
- **Build Tools:** `clang`, `pkg-config`

#### Installing Dependencies

```bash
# FreeBSD
pkg install swift510 xorg-libraries libXft fontconfig pkgconf

# openSUSE
sudo zypper install libX11-devel libXft-devel fontconfig-devel pkg-config

# Debian / Ubuntu
sudo apt install libx11-dev libxft-dev libfontconfig1-dev pkg-config
```

### Build from Source

```bash
git clone https://github.com/ivanovx/muster.git
cd muster
swift build -c release
```

### Run the Demo Application

```bash
DISPLAY=:0 swift run MusterDemo
```

### Run Headless Tests with `Xvfb`

```bash
xvfb-run -a swift test
```

---

## Project Structure

```text
muster/
├── Package.swift
├── Sources/
│   ├── CX11Bridge/          # C module map and Xlib/Xft headers
│   ├── MusterCore/          # Widget base types, event loop, geometry engine
│   ├── MusterTheme/         # CDE palettes, Xrm loader, 3D shadow renderer
│   ├── MusterWidgets/       # Primitives and manager containers
│   └── MusterDemo/          # Sample CDE-styled window & widget showcase
└── Tests/
    ├── MusterCoreTests/
    └── MusterWidgetsTests/
```

---

## Roadmap

- [x] Swift Package Manager layout and `CX11Bridge` interop layer
- [x] X11 display connection, window lifecycle, and typed event loop
- [x] Motif 3D shadow/bevel renderer and automatic palette derivation
- [ ] Core primitive widgets (`Label`, `PushButton`, `ToggleButton`, `Separator`, `TextField`)
- [ ] Manager containers (`BulletinBoard`, `RowColumn`, `Form`, `ScrolledWindow`)
- [ ] Full `Xrm` resource database parsing and CDE `.dt` theme compatibility
- [ ] C ABI compatibility layer for incremental integration into CDE (`dtpanel` and system dialogs)

---

## Contributing

Contributions, bug reports, and platform test results (especially on FreeBSD and diverse Linux distributions) are welcome. When opening an issue, please include:
1. OS name, version, and CPU architecture (`amd64` / `arm64`).
2. Output of `swift --version` and X11 server details.
3. Minimal reproduction steps or stack traces.

---

## License

Muster is licensed under the **GNU Lesser General Public License v2.1 (`LGPL-2.1`)**, maintaining license compatibility with upstream **Motif** and **CDE**. See [LICENSE](LICENSE) for full terms.