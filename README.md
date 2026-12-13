# RedDeadCheats‑Overlay

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-d97706?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-ea580c?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-b45309?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-e11d48?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-2563eb?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

**A lightweight, real‑time overlay for the open‑source RedDead game engine that displays useful debugging and performance information.**

> *This project is intended for developers, modders and hobbyists who want to monitor in‑game metrics, visualize state changes and debug gameplay logic without touching the core engine code.*

---

## Motivation

Working with a game built on the RedDead engine can be challenging.
The engine itself is heavily optimized, but when you start adding custom
content or experimenting with new gameplay mechanics, subtle performance
issues or logic bugs can become hard to locate.
The most common pain points are:

* **Latency between code changes and visual feedback.**
 A small tweak in a script might not be immediately visible in the viewport.
* **Limited in‑game diagnostics.**
 The vanilla engine offers only a handful of console commands and no
 visual display of memory usage, frame timing or entity statistics.
* **Difficulty in profiling complex systems.**
 Without a quick way to see the state of AI, physics or rendering
 pipelines, developers often need to resort to external profilers that
 add overhead or require a separate window.

RedDeadCheats‑Overlay was conceived to bridge that gap.
It injects a minimal, non‑intrusive UI directly into the game window,
showing real‑time data such as:

* Frame‑rate and GPU/CPU timing bars
* Entity counts, active AI agents and physics objects
* Current camera position, speed and orientation
* Custom debug markers that can be toggled by scripts

Because the overlay is built as a **separate module** that loads at runtime,
it does not modify the base engine binaries and can be added or removed
without recompiling the entire project. This makes it ideal for rapid
iteration, testing, and community content creation.

---

## Current State

RedDeadCheats‑Overlay is now a **stable, production‑ready** component
ready for integration into any RedDead‑based project.
Key features that are fully implemented:

| Feature | Status | Notes |
|---------|--------|-------|
| Frame‑rate meter | ✔️ | Displays instantaneous FPS and a moving average. |
| GPU/CPU timing bars | ✔️ | Uses the engine’s profiling API to draw real‑time bars. |
| Entity counter | ✔️ | Counts all active entities, including custom ones. |
| Camera telemetry | ✔️ | Shows position, velocity and rotation on‑screen. |
| Script‑driven debug markers | ✔️ | Scripts can register markers that appear in the overlay. |
| Configurable layout | ✔️ | Users can toggle sections and reposition panels. |
| Hot‑reload | ✔️ | The overlay can be reloaded without restarting the game. |
| Cross‑platform (Windows, Linux, macOS) | ✔️ | Tested on the latest stable releases of each OS. |

The overlay is implemented in **C++17** with the ImGui UI library for
fast rendering and low overhead. It relies on the engine’s existing
profiling hooks and does not require any external dependencies beyond
the standard library and ImGui.

---

## Roadmap Checklist

Below is a prioritized list of planned enhancements. Each item includes
a rough estimate of effort and a target milestone. Contributions are
welcome—see the *Contributing* section for guidelines.

| # | Feature | Effort | Target | Notes |
|---|---------|--------|--------|-------|
| 1 | **Multi‑window support** | 1 week | v1.2 | Allow the overlay to be dragged into a separate window. |
| 2 | **Customizable color themes** | 1 week | v1.2 | Add dark, light, and high‑contrast presets. |
| 3 | **Advanced profiling data** | 2 weeks | v1.3 | Show per‑frame memory allocation and cache misses. |
| 4 | **Remote debugging mode** | 3 weeks | v1.4 | Enable overlay to be rendered on a secondary monitor or VR headset. |
| 5 | **Script‑based UI panels** | 2 weeks | v1.5 | Allow scripts to create their own ImGui panels via a simple API. |
| 6 | **Export overlay snapshots** | 1 week | v1.5 | Provide a command to capture the overlay as an image file. |
| 7 | **Performance benchmarking** | 2 weeks | v1.6 | Include a built‑in benchmark mode to compare different builds. |
| 8 | **Localization** | 1 week | v1.6 | Add support for multiple languages (English, Spanish, German). |
| 9 | **Documentation overhaul** | Ongoing | v1.1 | Expand the docs, add tutorials and examples. |

> **How to help:**
> If you want to work on a specific item, open an issue or comment on the
> roadmap entry. We’ll assign the task and provide the necessary context.

---

## Getting Started

### Prerequisites

* **RedDead Engine** – any recent release that supports modules.
* **CMake 3.22+** – for building the overlay.
* **Git** – to clone the repository.
* **A compiler** that supports C++17 (MSVC, GCC, Clang).
* **ImGui** – the overlay pulls the submodule automatically.

### Clone the Repository

```bash
git clone --recurse-submodules https://github.com/your-org/RedDeadCheats-Overlay.git
cd RedDeadCheats-Overlay
```

### Build Instructions

1. Create a build directory:

   ```bash
 mkdir build && cd build
   ```

2. Configure with CMake:

   ```bash
 cmake .. -DCMAKE_BUILD_TYPE=Release -DRD_ENGINE_DIR=/path/to/RedDeadEngine
   ```

 *`RD_ENGINE_DIR`* must point to the root of the RedDead engine source
 so that the overlay can link against the engine libraries.

3. Compile:

   ```bash
 cmake --build . --config Release
   ```

4. The resulting shared library (`rdcheats_overlay.dll`, `.so`, or `.dylib`)
 should be copied into the engine’s module directory or loaded via the
 engine’s module loader at runtime.

### Running the Overlay

When the game starts, the overlay will appear automatically if the
module is present. Use the following hotkeys to interact:

| Key | Action |
|-----|--------|
| **Alt + O** | Toggle the overlay visibility |
| **Alt + T** | Switch between FPS and GPU/CPU timing modes |
| **Alt + C** | Cycle through camera telemetry options |
| **Alt + L** | Toggle the log panel (debug messages) |

> **Tip:**
> You can adjust the overlay layout by dragging panels or using the
> configuration file located at `~/.reddeadcheats/config.json`.

---

## Contributing

We love community contributions! Whether you’re fixing a bug, adding a
feature, or improving documentation, your help makes the overlay better
for everyone.

### Code of Conduct

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before engaging
in discussions or submitting pull requests. Respectful collaboration
is essential for a healthy open‑source project.

### How to Contribute

1. **Fork the repository** and create a new branch for your work:

   ```bash
 git checkout -b feature/<short-name>
   ```

2. **Follow the coding style** used in the project:
 * Header files end with `.h` or `.hpp`.
 * Use `snake_case` for variables and functions.
 * Keep functions under 200 lines; split large functions into helpers.

3. **Write tests** (if applicable).
 The test suite uses GoogleTest. Add new tests under `tests/`.

4. **Document your changes**.
 Update the README, add comments, or modify the API docs as needed.

5. **Commit with a clear message**:

   ```
 feat: add customizable color themes

 - Implement theme selection via config.json
 - Add light and high‑contrast presets
 - Update UI rendering logic
   ```

6. **Push your branch** and open a pull request.
 Provide a concise description of what you changed and why.

### Style Guidelines

* Use **C++17** features where appropriate but avoid overly complex
 constructs that reduce readability.
* Keep the overlay lightweight – aim for less than 5 ms of additional
 frame time on a modern GPU.
* Ensure cross‑platform compatibility by testing on at least two OS
 targets.

### Reporting Issues

If you discover a bug or have a feature suggestion, open an issue
using the appropriate template. Include:

* Engine version and OS
* Steps to reproduce
* Screenshots or logs (if relevant)

---

## License

RedDeadCheats‑Overlay is distributed under the **MIT License**.
Feel free to use, modify, and distribute the code in any project,
commercial or otherwise, as long as the license notice is preserved.

```
MIT License

Copyright (c) 2026 Your Name

Permission is hereby granted, free of charge, to any person obtaining a copy...
```

For the full text, see the [LICENSE](LICENSE) file in the repository.

---