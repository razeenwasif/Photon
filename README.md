<div align="center">

<img src="App/Assets.xcassets/AppIcon.appiconset/icon_256.png" width="112" height="112" alt="Photon app icon" />

<h1>Photon</h1>

<p><strong>A native macOS creative studio built in Swift 6, SwiftUI, Metal, and Rust.</strong></p>

<p>
Six creative workspaces — <strong>Design</strong>, <strong>Model</strong>, <strong>Game</strong>, <strong>Canvas</strong>, <strong>Diffuse</strong>, and <strong>Video</strong> — unified by one project graph, live cross-workspace asset links, deterministic Rust cores, and zero web views.
</p>

<p>
  <img src="https://img.shields.io/badge/macOS-26%2B%20(Apple%20Silicon)-000000?style=flat-square&logo=apple&logoColor=F4F4F6" alt="macOS 26+ Apple Silicon" />
  <img src="https://img.shields.io/badge/Swift-6.2-000000?style=flat-square&logo=swift&logoColor=F4F4F6" alt="Swift 6.2" />
  <img src="https://img.shields.io/badge/Rust-UniFFI%20Cores-000000?style=flat-square&logo=rust&logoColor=F4F4F6" alt="Rust UniFFI Cores" />
  <img src="https://img.shields.io/badge/Metal%204-Raster%20%26%20Ray%20Tracing-000000?style=flat-square" alt="Metal 4 Raster and Ray Tracing" />
  <img src="https://img.shields.io/badge/Swift%20Tests-251%20Passing-34D399?style=flat-square" alt="251 Swift Tests Passing" />
</p>

<p>
  <a href="#why-photon">Why Photon</a> ·
  <a href="#workspaces">Workspaces</a> ·
  <a href="#how-photon-compares">Comparison</a> ·
  <a href="#benchmarks--performance">Benchmarks</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#workspace-guides">Workspace Guides</a> ·
  <a href="#repository-layout">Layout</a>
</p>

</div>

---

## Why Photon

Most creative pipelines shatter across five disconnected apps: a web view for UI design, a 3D DCC for blocking, a pixel editor for sprites, a browser tab for image generation, and a separate engine to playtest. Moving an asset from one to another means exporting, re-importing, losing history, and managing copies by hand.

Photon brings the entire loop into one native macOS application:

- **Six studios, one native macOS app** — Written in Swift 6, SwiftUI, AppKit, and Metal with zero embedded web views or Electron shells.
- **Live cross-workspace asset graph (`ProjectGraph`)** — Render a 3D scene and depth pass in **Model**, drive a workflow in **Diffuse** or paint over it in **Canvas**, and stream the result straight into **Game** or **Design**. Every asset is content-addressed in `blobs/`, versioned, and either **live** (mint dot, auto-updating downstream) or **pinned** (grey dot) with an inline version picker.
- **One unified history (`⌘Z`)** — Atomic whole-or-nothing transactions span both document edits and project links. Undo placing a linked layer and its asset link reverses cleanly with it.
- **Deterministic, Git-friendly Rust cores** — Integer raster math (`proton-raster`), fixed-point replay-verified game physics (`proton-game`), and readable JSON, CSS, and OBJ files inside `~/Pictures/Photon` or portable `Name.photon` packages.
- **Hardware Metal + Apple Silicon AI** — On-demand Metal viewports (0 ms GPU when idle), hardware ray-traced path tracing with SVGF spatial denoising, and hybrid **Diffuse** runs supporting offline Core ML SDXL on GPU/Neural Engine as well as remote GPU execution via Nexus (`forge`).
- **Pitch-black obsidian chrome** — Stratus-inspired minimal dark UI (`#000000` ground, borderless tonal elevation, slide-out floating panels) and a sub-2 ms `⌘K` omnibar across every tool, node, action, and asset.

---

## Workspaces

| Workspace | Status | Engine & Rendering | Highlights |
|---|---|---|---|
| **Diffuse** | Built | `proton-diffuse` + Apple Core ML (SDXL) / Nexus (`forge`) | Node-based image generation, local offline or remote GPU, Touch ID/Keychain `.sealed` encryption, PNG `proton-flow` metadata inspection, mask painting, Gallery |
| **Canvas** | Built | `proton-raster` (64×64 integer tiles) | Pixel (`16–256 px`) & Paint (`1024–4096 px`) presets, pressure-sensitive brushes, selections, palette ramps & recolour, timeline animation + onion skin, PSD/Aseprite/PNG import & export |
| **Model** | Built | `proton-scene`, `proton-mesh`, `photon-poly`, `photon-layers` + Metal | Metal viewport, outliner, non-destructive modifiers (`mirror`, `array`, `subdivide`), polygon Edit mode (`extrude`, `inset`, `loop cut`, `bevel`), layered PBR materials, `2048²` MSAA 4× raster + depth renders, Metal ray-traced path tracer + SVGF denoiser |
| **Game** | Built (Side-on + Isometric v1) | `proton-game` (fixed-point) + Metal stage | Hand-drawn Metroidvanias, pixel-art Roguelites (`nearest` crisp scaling), and Isometric action; parallax planes, normal-mapped 2D lighting, DragonBones skeletons, particles, audio, instant Play with deterministic replay hash verification |
| **Design** | Built | `photon-design`, `proton-design` + native flexbox layout | Multi-breakpoint side-by-side artboards (Desktop/Mobile), Light/Dark `theme.css` tokens, components with variants & states, deterministic WCAG/layout Review (Pagepilot), two-way live folder sync as **HTML/CSS**, **React (`.tsx`)**, or **Tailwind** |
| **Video** | Planned (M5) | AVFoundation + VideoToolbox + Metal | Native NLE with programme monitor, magnetic storyline, CMX3600 EDL/SRT round-trip, GPU-cached thumbnails & waveforms (currently displays a placeholder) |

---

## How Photon Compares

| Capability | Photon | Fragmented Stack (Figma + Blender + Aseprite + ComfyUI + Godot) | Web-View / Electron Studios |
|---|---|---|---|
| **Native macOS UI & Metal GPU** | Swift 6, SwiftUI, Metal — zero web views | Mixed toolkits (Electron, Qt, OpenGL, browser tabs) | Chromium / WebKit web-view overhead |
| **Cross-discipline live links** | Built-in (`ProjectGraph` + content-addressed `blobs/`) | Manual export & re-import between apps | Typically isolated per mode or tab |
| **Unified undo (`⌘Z`) across links** | Single atomic history across documents & project links | Per-app undo only | Separate history per workspace |
| **AI generation (local & remote)** | Hybrid: offline Core ML SDXL + remote Nexus GPU (`forge`) | Separate local/browser workflow (e.g. ComfyUI) | Typically remote-only inside web UI |
| **3D viewport & path tracing** | Metal MSAA 4× viewport + hardware ray tracing + SVGF denoiser | Dedicated 3D DCC (Blender) | Limited to WebGL / WebGPU |
| **Web design to production code** | Native flexbox artboards + two-way HTML / React / Tailwind sync | One-way handoff or third-party plugins | Embedded browser DOM |
| **Deterministic pixel & game cores** | Whole-number 64×64 raster tiles & fixed-point replay-checked sim | Engine-dependent | JS / Wasm serialization overhead |
| **Project storage format** | Plaintext JSON / CSS / OBJ + deduplicated `blobs/` (Git-friendly) | Binary/proprietary files per tool | Mixed |

---

## Benchmarks & Performance

All timings below were measured on an **Apple M2 Pro (16 GB, 120 Hz Liquid Retina XDR)** using Release builds, Xcode Instruments (`xctrace` Animation Hitches and Metal System Trace with `os_signpost`), and `photon-local-bench` (full traces and methodology in [`RESEARCH_PLAN.md`](RESEARCH_PLAN.md#L436-L555)).

> Photon targets a strict **8.33 ms** frame budget for 120 Hz ProMotion: **< 2 ms** UI chrome on the main thread, **< 5 ms** GPU viewport work, leaving headroom for window compositing.

### Core Engine, Omnibar & GPU Throughput

| Benchmark | Measured Result | Notes / Gate |
|---|---|---|
| `ProjectGraph` 1,000-op atomic transaction | **~0.9 ms** | Release build; test suite fails past `50 ms` |
| `ProjectGraph` single op (1,000-node graph) | **0.08–0.21 ms** | Full state-copy integrity check; test suite fails past `5 ms` |
| `⌘K` Omnibar fuzzy filter (2,000 items) | **1.3 ms** | Release build (down from `2.7 ms` via pre-indexed snapshot); typical lists are ~80 items |
| Model Metal viewport frame GPU time | **0.2–2.6 ms** | MSAA 4× + lighting + grid (`5.8 ms` initial frame on open; **0 ms** when idle) |
| Model offscreen render (`2048²` MSAA 4× + shadow + depth) | **~2.0 ms GPU** | 3 render encoders (shadow map, scene, depth) into a shared resolve texture |
| Metal Path Tracer + SVGF spatial denoiser | **16–32 spp ≈ 512 spp** | Edge-aware filter using albedo, normal, and depth buffers |

### 120 Hz UI Animation Optimization (`xctrace` Animation Hitches)

*Scenario: 16 consecutive outliner & inspector toggles sliding over Model's active Metal viewport.*

| Metric | Initial | Pre-mounted Panels | Final Pass (`fullSizeContentView` + GPU Stroke) | Change |
|---|---|---|---|---|
| **Total hitch time during slides** | 1,083 ms | 633 ms | **221 ms** | **−80%** |
| **Worst single hitch** | 200 ms | 92 ms | **21 ms** | **−89.5%** |
| **Total hitches during slides** | 46 | 54 | **25** | **−46%** |
| **Main-thread hotspot samples** *(drag-margin / CPU gradient / focus walk)* | — | 366 / 214 / 166 | **0 / 0 / 6** | **−99.2%** |

### Live Cross-Workspace Asset Pipeline (Main-Thread Cost)

*Scenario: `⌘↩` Render in Model (`1024²` color + `1024²` depth) → APFS blob clone → live layer update in Canvas.*

| Pipeline Stage | Before Optimization | After Async + GPU Scale Pass |
|---|---|---|
| Waiting for GPU render | 66–105 ms (blocking) | **0 ms** (async awaited) |
| Texture readback & downscale (×2 images) | 20–31 ms each (CPU Core Graphics) | **1.7–6.7 ms each** (GPU `MPSImageLanczosScale`) |
| PNG encode & file write | 55–59 ms (main thread) | **0 ms main thread** (detached + APFS clone to `blobs/`) |
| PNG decode & 64×64 tile preparation | 32–43 ms (with layer apply) | **0 ms main thread** (detached `canvas_prepare_picture`, 5–17 ms off-thread) |
| Apply prepared tiles to Canvas | 32–43 ms (single burst) | **1.5–1.7 ms** (`layInSteps` paced across frames) |

<details>
<summary><strong>Additional launch & on-device Core ML SDXL timings (Apple M2 Pro, 16 GB)</strong></summary>

- **App Launch (`xctrace` App Launch):** `589–644 ms` to first rendered frame on Release builds (~200 ms above an empty SwiftUI `WindowGroup` baseline of `350–450 ms` measured identically on the same machine).
- **On-Device Core ML SDXL (`1024 × 1024`, 4.5-bit Apple weights, `3.36 GB`):**
  - **One-time GPU shader compilation (first run / post-rebuild):** `~2 min`
  - **10-step SDXL inference:** `~70 s` (`~3.7 s/step`)
  - **30-step SDXL inference:** `~2.5–3 min` (`~3.7 s/step`)
  - **Seed-only re-run:** skips text encoder pass automatically
  - Reproduce locally: `swift run --package-path Packages/PhotonKit -c release photon-local-bench`

</details>

---

## Architecture

Photon pairs native Apple frameworks at the presentation, GPU, and ML layers with Proton's deterministic Rust document cores through UniFFI (`PhotonDiffuseFFI.xcframework`):

```mermaid
flowchart TB
    subgraph UI["Native macOS Layer (Swift 6 · SwiftUI · AppKit · Metal · Core ML)"]
        Shell["PhotonShell & PhotonDesign<br/>Rail · Floating Panels · ⌘K Omnibar"]
        W1["DiffuseUI / DiffuseLocal<br/>Core ML SDXL & Nexus Forge"]
        W2["CanvasUI<br/>CALayer Tiles & Pen Input"]
        W3["ModelUI<br/>Metal Viewport · Path Tracer · SVGF"]
        W4["GameUI<br/>Metal 2D/Iso Stage · Audio · Replay"]
        W5["DesignUI<br/>Flexbox Artboards · Code Sync"]
    end

    subgraph Graph["Cross-Workspace Coordination"]
        PG["ProjectGraph<br/>Atomic Transactions · Unified ⌘Z History"]
        AP["AssetPool<br/>Content-Addressed blobs/ · Live & Pinned Links"]
    end

    subgraph Bridge["UniFFI C ABI Boundary"]
        FFI["PhotonDiffuseFFI.xcframework / DiffuseBridge"]
    end

    subgraph Rust["Deterministic Rust Cores (cores/)"]
        R1["proton-diffuse"]
        R2["proton-raster"]
        R3["proton-scene · proton-mesh · photon-poly · photon-layers"]
        R4["proton-game"]
        R5["proton-design · photon-design"]
    end

    UI --> Graph
    W1 & W2 & W3 & W4 & W5 --> FFI
    FFI --> Rust
```

**Storage & Compatibility:** Every workspace reads one project. The default location is `~/Pictures/Photon` (containing `Canvases/`, `Flows/`, `Models/`, `Games/`, and `Designs/`, with fallback compatibility for legacy `~/Documents/Photon` and `~/Documents/Aether`), while custom projects are stored as self-contained `Name.photon` packages that Finder presents as single documents. Cross-workspace links live in `project.json` alongside deduplicated `blobs/`, while individual documents keep Proton's native `.flow.json`, `.canvas/`, `.scene.json`, `.obj`, `game.json`, `design.json`, and `theme.css` formats so Photon and Proton remain mutually compatible.

---

## Quick Start

### Prerequisites

- **macOS 26+** (Apple Silicon recommended for Metal ray tracing and local Core ML inference)
- **Xcode 26+**
- **Rust** (stable toolchain)
- **[XcodeGen](https://github.com/yonaskolb/XcodeGen)** (`brew install xcodegen`)
- *Optional:* Node.js (only needed if regenerating icons from [`design/photon-icon.svg`](design/photon-icon.svg))

> All Rust document cores live directly under `cores/`, so Proton is **not** required to build Photon.

### Build & Run

```bash
# 1. Build Rust cores into Packages/PhotonKit/Frameworks and generate Swift UniFFI bindings
./scripts/build-cores.sh

# 2. Generate Photon.xcodeproj from project.yml
xcodegen generate

# 3. Build Photon
xcodebuild -project Photon.xcodeproj -scheme Photon -derivedDataPath build/DerivedData build

# 4. Launch
open build/DerivedData/Build/Products/Debug/Photon.app
```

Every successful Xcode build also mirrors the app bundle to `~/Applications/Photon.app` via [`scripts/keep-app.sh`](scripts/keep-app.sh).

- **After editing Rust crates under `cores/`:** re-run `./scripts/build-cores.sh`.
- **After editing [`design/photon-icon.svg`](design/photon-icon.svg):** run `node scripts/render-icon.mjs`.

### Run Tests & Benchmarks

```bash
# Rust cores & UniFFI bridge tests
cargo test --manifest-path cores/Cargo.toml

# Swift package test suite (251 tests across 9 targets: Graph, Diffuse, Canvas, Model, Game, Design, Shell)
swift test --package-path Packages/PhotonKit

# Local Core ML SDXL encoder & inference benchmark
swift run --package-path Packages/PhotonKit -c release photon-local-bench --help
```

### Offline SDXL & Stand-In Image Gateway

```bash
# Optional: download Apple's 4.5-bit Core ML SDXL weights (3.36 GB) to ~/Library/Application Support/Photon/Models
./scripts/download-sdxl.sh

# Optional: test Diffuse runs locally without a forge server using the mock gateway
python3 scripts/fake-gateway.py --image build/fake/output.png --preview build/fake/preview.jpg
PHOTON_GATEWAY=http://127.0.0.1:7421/img/v1 NEXUS_KEY=dev build/DerivedData/Build/Products/Debug/Photon.app/Contents/MacOS/Photon
```

---

## Workspace Guides

<details>
<summary><strong>1. The Project, Live Links, Unified Undo & Omnibar (<code>⌘K</code>)</strong></summary>

Every workspace views one project. The default is `~/Pictures/Photon`, which holds `Canvases/`, `Flows/`, `Models/`, `Games/`, and `Designs/`; any other project is a `Name.photon` package shown by Finder as one document.

- **Making and opening:** `File ▸ New Project…` creates a project, `Open Project…` (`⌥⌘O`) opens one, and double-clicking a `.photon` (or legacy `.aether`) package opens it directly. The rail's top slot names the active project and opens a switcher with recent projects.
- **Switching** checks for unsaved changes first, and each project remembers its own last flow. The last open project reopens automatically on launch.
- **`project.json` & `blobs/`:** Stores what crosses workspaces once assets are linked — published **assets**, immutable content-addressed **versions** inside `blobs/`, and downstream **links**. Rules are specified in [`RESEARCH_PLAN.md`](RESEARCH_PLAN.md) §6.4a.
- **Live links:** A link either tracks its asset's newest version (mint dot) or pins a specific version (grey dot), with a version picker, **Unlink**, and **Show the Source**. After undo restores an older version, the UI flags it and offers **Take vN**.
  - **Send to Canvas** in Diffuse's Gallery creates a canvas whose layer follows the flow's newest output; re-running replaces the layer in one undo step (linked layers lock painting until unlinked).
  - In **Diffuse**, `Load Image ▸ From a Canvas` tracks a canvas live on every save even when the flow is closed.
  - In **Canvas**, **Publish as an Asset** (via omnibar) lets another canvas embed it as a live layer.
  - Sealed files are never linked live so plaintext blobs are never written; they transfer as copies.
- **One history (`⌘Z`):** Undoes the newest step in the active document, whether internal to the core or a cross-workspace project step. Creating and linking an asset undo atomically together; Edit menu items display the exact step name. Closing without saving rolls back unsaved links created since the last save.
- **Safe quitting:** Prompts for unsaved documents in any workspace (`Save`, `Cancel`, `Don't Save`), and asks before aborting an active Diffuse run (signaling the backend with a 3-second graceful timeout). Failed saves keep the window open and report the error.
- **Window & Omnibar (`⌘K`):** Drag empty rail space to move the window (double-click zooms per macOS appearance settings). Press `⌘K` (or Search in the rail) to fuzzy-filter tools, actions, assets, and workspaces (`↑`/`↓` choose, `↩` runs once typed/selected, `⇥` scopes to one group, `⎋` closes).

</details>

<details>
<summary><strong>2. Diffuse — Node-Based AI Image Generation & Encrypted Gallery</strong></summary>

Flows use Proton's `.flow.json` format and live in `~/Pictures/Photon/Flows`. Every graph edit executes through `proton-diffuse` as an atomic undoable batch of ops.

- **Remote & offline execution:** Runs go to Nexus's image server on `forge` via `atlas` (address read from Photon settings, `~/.config/proton/settings.json`, or `http://atlas:7420/img/v1`; API key via `NEXUS_KEY` from environment or login shell). `Save Image` outputs land in `outputs/<flow name>/<prefix>_<nnnn>.png`; `Preview Image` uses a hidden cache. Away from `atlas`, flows edit offline against the cached server catalogue.
- **Gallery (`⇧⌘G`):** Browse outputs by flow, newest first. Selecting an image parses embedded `proton-flow` PNG metadata (seed, steps, CFG, sampler, model, prompts) and offers **Open its graph**, **Open flow**, **Show in Finder**, **Copy path**, **Use as input**, **Send to Canvas**, **Send to Game**, and **Move to Trash** (`⌫` / `⌘⌫`). Touch ID / password lock is enabled by default (`defaults write dev.razeen.photon diffuse.galleryLock -bool NO` disables it).
- **Sealed files:** Encrypted `.flow.json.sealed` and `.png.sealed` files unlock with Proton's Keychain key after Touch ID. Sealed workflows always save sealed outputs while plain flows stay plain (`Flow ▸ Lock Sealed Files`). For testing without personal keys, debug builds read `PHOTON_SEAL_KEY_FILE` (`cargo run --example seal -- <key-file> <file>…` in `cores/`).
- **On This Mac (Core ML SDXL):** Per-flow inspector toggle **Automatic / This Mac / forge**. Automatic prefers `forge` (re-checking every 30 s) and seamlessly falls back to local 4.5-bit Apple Core ML SDXL (`1024×1024`, txt2img & img2img) whenever offline; LoRAs, inpainting, upscaling, and Hires fix route to `forge`.
- **Masks & inputs:** Built-in mask sheet under `Load Image` (`b` brush, `e` eraser, `x` swap, `i` invert, `[` `]` size, `⌘Z` undo, saved alongside the flow as `<flow>.<node>.mask.png` and uploaded as alpha). Dropping a PNG containing a `proton-flow` chunk onto the graph opens that graph; any other image inserts a `Load Image` node into `inputs/`.

**Keys:** `⌘↩` generate · `⇧⌘↩` run to selected node · `⇧⌘G` graph / gallery · `⌘`-drag box-select (`⇧`-drag adds) · `⇥` add node · `⌫` delete · `⌘D` duplicate · `⌘B` bypass · `⌘Z` / `⇧⌘Z` undo / redo · `⌘S` save · `⇧1` fit · `⌘0` / `⌘\` panels · pinch or `⌘`-scroll zoom · two-finger pan

</details>

<details>
<summary><strong>3. Model — Metal 3D Viewport, Edit Mode, Material Stacks & Path Tracing</strong></summary>

Scenes use Proton's `scene.proton.json` format in `~/Pictures/Photon/Models` with `.obj` meshes and auto-save 300 ms after every edit.

- **On-demand Metal viewport:** Renders the grid, PBR-lit meshes, edge selection tints, lights, camera frustums, and empty gizmos strictly when something changes. Status bar displays object count, triangle count, and exact GPU frame duration. Orbit with drag / two fingers, pan with `⇧`-drag / right/middle drag, zoom with pinch or wheel.
- **Outliner (`⌘0`) & Inspector (`⌘\`):** Parent/child hierarchy, double-click rename, primitives (`Cube`, `Sphere`, `Cylinder`, `Cone`, `Torus`, `Plane`), lights (`point` / `sun`), cameras, and empties. Non-destructive modifier stack (**Mirror**, **Array**, **Subdivide**) stays cleanly separated from `.obj` files (scenes capped at 500,000 triangles).
- **Edit Mode (`⇥`):** Quads-preserved mesh editing directly on vertices, edges, and faces (`1` / `2` / `3`) with drag-along-normal handles (`⌥`-drag duplicates/extrudes out): **Extrude** (`e`), **Inset** (`i`), **Loop Cut** (`⌘R`), **Bevel** (`b`), and **Delete** (`⌫`). Editing external `.obj` files (e.g. from Blender with UVs/normals/materials) automatically forks a safe editable copy (`meshes/<name> mesh.obj`) so source files are never overwritten.
- **Material Layer Stacks & Graph Drawer:** Stack up to 8 layers (**Solid**, **Noise**, **Checker**) over a PBR base surface — shader parameters live in GPU buffers so slider/colour scrubs never recompile Metal pipelines. Compiles directly to Proton's standard material node graph, inspectable via the **Graph** drawer.
- **Offscreen Render & Depth Pass (`⌘↩`):** Renders `1024×1024`, `1536×1024`, `1024×1536`, or `2048×2048` at 2× supersampled MSAA 4× scaled on GPU, alongside a normalized camera-span **Depth** map ready for ControlNet/Diffuse pipelines. Both publish automatically as versioned project assets (`<Scene> Render` and `<Scene> Depth`).
- **Metal Ray-Traced Path Tracer & SVGF Denoise:** Progressive 32–2048 spp path tracing on Apple Silicon GPUs with global bounce lighting, area soft shadows, reflections, live accumulation preview, and an edge-aware SVGF denoiser (16–32 spp matching ~512 spp smoothness).

**Keys:** `f` frame selection/all · `⇧A` frame all · `⌫` remove · `⎋` clear selection · `⇥` Edit mode · `⌘N` new · `⌘O` open · `⇧⌘W` all scenes · Edit mode: `1` `2` `3` vertices/edges/faces · `e` extrude · `i` inset · `b` bevel · `⌘R` loop cut · `a` select all

*Not yet:* multi-segment bevels, interactive graph-node editing, omnidirectional inside-mesh point shadows in quick raster renders, and textures/glass in the path tracer.

</details>

<details>
<summary><strong>4. Game — Deterministic Metroidvania, Pixel Roguelite & Isometric Engine</strong></summary>

Proton's fixed-point game engine (`game.json`, `world.json`, room & prefab JSONs) under `Games/`. Both Photon and Proton open and replay identical simulation hashes.

- **Side-on & Isometric templates:** Start from Proton's side-on Metroidvania (multi-room parallax world, player, crawler, bench, gate) or the Isometric courtyard (2:1 flagged floor, pit hazards, occluding pillar, brazier, crawler). Switch `niche` seamlessly in the inspector.
- **Metal stage & tools:** Live depth parallax planes, atmospheric fog, ambient + dynamic light halos, normal-mapped 2D lighting, `⇧P` live post-processing preview (bloom, color-grade LUT, vignette), plus tools to move entities (`v`), draw typed collision geometry (`p`: solid, one-way, hazard, no-wall), and place dynamic lights (`l`).
- **Art pipeline:** Drop `.psd` files to auto-slice named groups into parallax planes (`Far hills [800]`, `[play]`, `[still]`) with optional normal maps, `.png` backgrounds, Aseprite / sprite-sheet JSON animations, or DragonBones skeletal armatures (`_ske.json`). Supports direct **Send to Game** from **Canvas** and **Diffuse**.
- **Atmosphere, Feel & Audio:** Per-room weather/air particles (motes, rain, snow, leaves, embers, dust) plus deterministic clock-driven combat bursts; squash-and-stretch curves, hit-stop/camera shake, sound effects per combat/movement event, and crossfading area music.
- **Instant Play (`⌘↩`) & Replay Proof:** Runs the unsaved in-memory world instantaneously in the same viewport (`WASD`/Arrows, `Z`/`Space` jump, `X` swing, `C`/`Shift` dash; `⎋` stops and verifies replay hash parity). Pixel-art games (`filter: nearest`) render on an integer grid scaled crisply by whole multiples.
- **Isometric slice:** 8-direction ground movement normalized across 2:1 projection (`ground.depth`), wall-sliding collisions, pit hazards, Y-sorted sprite depth rendering, and an angled 2:1 snap grid (`⇧`-constrained axis/diagonal drawing).

*Not yet:* 8-way directional character sprites, isometric drop shadows, multi-elevation stairs/ramps, and low-poly 3D (`niche: lowpoly`) orthographic camera rooms.

</details>

<details>
<summary><strong>5. Design — Native Multi-Breakpoint Web Builder & Two-Way Code Sync</strong></summary>

Readable diff-friendly web design system (`design.json`, `theme.css`, `pages/<id>.page.json`, `components/<id>.component.json`, `images/`) stored in `Designs/`. Renders layout natively via flexbox in SwiftUI/CoreGraphics without an embedded browser.

- **Multi-breakpoint & Light/Dark artboards:** Edit Desktop (`1280`) and Mobile (`390`) artboards side by side (`a` frame, `t` text, `r` rectangle, double-click inline text edit). Breakpoint overrides flow downward cleanly into CSS `@media (max-width: ...)` queries; toggle **As written · Light · Dark** in the status bar to preview and splice `@media (prefers-color-scheme: ...)` token blocks directly inside `theme.css`.
- **Pagepilot Layout & Accessibility Review:** Deterministic layout audit across every breakpoint and color scheme — flags frame overflows, clipped text heights, WCAG contrast failures, <44 pt mobile tap targets, <12 pt body copy, heading-hierarchy issues (`h1` missing/duplicate/skipped), missing `alt` text, and un-tokenized raw colors. Click any finding to jump directly to the offending layer, breakpoint, and scheme.
- **Components, Variants & Interaction States (`⌥⌘K`):** Promote frames into reusable components with configurable props/options and built-in **Hover**, **Focus**, **Pressed**, and **Disabled** state artboards (`:hover`, `:focus-visible`, `:active`, `aria-disabled="true"`). Supports nested components and lossless **Detach**.
- **Two-Way Live Folder Sync (HTML · React · Tailwind):** Sync directly to a codebase directory (e.g. `src/components`). Edits made in an external IDE reload into Photon within a second as named undoable transactions (`From button.css`), supporting:
  - **HTML/CSS:** Shared component classes (`.button`, `.button__label`, `.button--variant-secondary`) + media queries
  - **React (`.tsx`):** Typed props (`variant`, `state`, text props) + CSS imports or stylesheets
  - **Tailwind:** Pure utility classes mapped deterministically to `theme.css` `@theme static` tokens, variant maps (`byVariant.*`), `group-…` state selectors, and `max-[...]:` responsive utilities
- **Code Drawer (`⌘/`) & Browser Preview (`⌘↩`):** Live CSS/HTML inspection per layer with `var(--token)` bindings and one-click browser export preview.

*Not yet:* Tailwind modifier collision handling across two distinct props mutating the same CSS property simultaneously.

</details>

<details>
<summary><strong>6. Canvas — Deterministic 64×64 Integer Tile Raster, Pixel Art & Animation</strong></summary>

Proton's `.canvas` folder format (`canvas.json` + per-layer PNGs) in `~/Pictures/Photon/Canvases`, powered by `proton-raster`'s whole-number arithmetic for bit-exact reproducibility across machines and runs.

- **Pixel & Paint Presets:** Pixel canvases (`16–256 px`) with optional pixel grid (`⇧G`), crisp nearest-neighbor transforms, and pixel-perfect (`p`) drawing; Paint canvases (`1024–4096 px`) with smooth brushes and Apple Pencil / tablet pressure + eraser support. Import PNG, PSD, or Aseprite files with layers intact (`⇧⌘O` or drag-and-drop).
- **64×64 Tile Compositor & Layers:** Strokes dirty and recomposite only touched `64×64` tiles. Full layer controls: reorder, lock, alpha-lock, visibility, blend mode, opacity, and double-click rename.
- **Selections & Non-destructive Transforms:** Rectangle/Ellipse/Lasso (`s`), Magic Wand (`w`), feathering, boolean modifiers (`⇧` add, `⌥` subtract, `⇧⌥` intersect), Move (`v`), Free Transform (`⌘T` scale & rotate with `15°` snapping), clipboard copy/cut/paste (`⌘C`/`⌘X`/`⌘V`), crop, flip, and resize.
- **Palettes & Generators:** Swatches with automatic 5-shade **Ramp** generation, one-step global **Recolour** across all matching pixels, horizontal/vertical mirror (`m` / `⇧M`), live **Make** panel generators (sprite, noise, caves) & filters (outline, shadow, pixelate, color reduction), and **Grow ×2 / ×3** (`Scale2x` / `Scale3x`).
- **Animation Timeline & Export (`⌘E`):** Multi-frame timeline with millisecond frame durations, frame duplication (`⇧N`), color-tinted **Onion Skin** (`⇧O`), playback tags (`idle`, `walk`, forward/reverse/ping-pong), and export to single PNG, square/row sprite sheet + Aseprite JSON (`×1`–`×8`), or layered PSD.

**Keys:** `b` brush/pencil · `n` secondary · `e` eraser · `g` fill · `i` / `⌥`-click eyedropper · `l` `r` `o` shapes · `s` select · `w` wand · `v` move · `⌘T` transform · `⌫` clear · `[` `]` size · `p` pixel-perfect · `m` `⇧M` mirror · `⇧G` grid · `,` `.` prev/next frame · `↩` play · `⇧O` onion skin · `f` fit · `1` 100% · `⌘E` export · `⇧⌘N` new layer

</details>

---

## Repository Layout

| Path | Description |
|---|---|
| `cores/photon-diffuse` | UniFFI bridge over `proton-diffuse`, `proton-raster`, `proton-scene`, `proton-mesh`, `proton-game`, `proton-design`, `photon-poly`, `photon-layers`, and `photon-design` — flows, checks, sealed I/O, Nexus HTTP client, `CanvasEditor`, `SceneEditor`, `MeshEditor`, `GameDoc`, `DesignDoc` |
| `cores/photon-poly` | Photon polygon mesh engine: quad-preserving `.obj` I/O and Edit mode ops (extrude, inset, loop cut, bevel, delete) |
| `cores/photon-layers` | Photon PBR material layer stack compiler and reader mapping layers to/from Proton material graphs |
| `cores/photon-design` | Photon Design document engine: JSON/CSS page management, atomic ops with undo, HTML/CSS code emission |
| `cores/proton-design` | Proton `theme.css` token splicer and markup layer parser (ported from Proton `9111812^`) |
| `cores/proton-diffuse`, `cores/proton-raster`, `cores/proton-scene`, `cores/proton-mesh`, `cores/proton-game` | Proton core engines (ported from Proton `1e1aeb7` / `a551530~1`) with shared file formats |
| `Packages/PhotonKit` | Swift 6 modular package: `PhotonGraph`, `PhotonDesign`, `PhotonShell`, `DiffuseCore`, `DiffuseLocal`, `DiffuseUI`, `CanvasCore`, `CanvasUI`, `ModelCore`, `ModelUI`, `GameCore`, `GameUI`, `DesignCore`, `DesignUI`, and `photon-local-bench` |
| `App/` | Application entry point (`PhotonApp.swift`), `Info.plist`, and asset catalog (`Assets.xcassets`) |
| `design/` | Source vector icon (`photon-icon.svg`) |
| `docs/` | Architecture & API specs ([`docs/DIFFUSE.md`](docs/DIFFUSE.md), interactive [`docs/status-and-plan.html`](docs/status-and-plan.html)) |
| `scripts/` | Rust/UniFFI builder (`build-cores.sh`), icon renderer (`render-icon.mjs`), SDXL downloader (`download-sdxl.sh`), app mirror hook (`keep-app.sh`), mock gateway (`fake-gateway.py`) |
| `RESEARCH_PLAN.md` | Full engineering specification, M0–M5 milestone plan, Instruments traces, and design rationale |
| `project.yml` | XcodeGen project definition generating `Photon.xcodeproj` |

---

## Documentation & Links

- **[`RESEARCH_PLAN.md`](RESEARCH_PLAN.md)** — Full technical specification, milestone architecture, Instruments benchmarks, and game engine roadmap
- **[`docs/status-and-plan.html`](docs/status-and-plan.html)** — Live milestone & build status board
- **[`docs/DIFFUSE.md`](docs/DIFFUSE.md)** — Diffuse node graph design & `/img/v1` gateway contract
- **[Interactive Design Canvas](https://claude.ai/artifact/Ho2LB6Q7GrnBXMc8jwfaEv)** — Original design board reference
