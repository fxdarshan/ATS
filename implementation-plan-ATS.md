# Implementation Plan: ATS (Art-to-Spine)

*Draft v1, 14 Dec 2026. Companion to [`problem_statement-ATS.md`](problem_statement-ATS.md). Version numbers, file formats and licenses below were checked against primary sources on 14 Dec 2026 (see [Sources](#sources)). Anything marked **verify** still needs a check before we depend on it.*

---

## 1. Summary

ATS is a pipeline that turns 2D art into a **native, editable, performance-budgeted Spine project** with a first-pass animation set. It answers the problem statement's product question: get the animator to roughly 70% done, in under 30 minutes, without taking control away from them.

The pipeline has five stages:

| # | Stage | What it does | AI or rules |
|---|---|---|---|
| 1 | **Art prep** | Read a layered PSD, or split flat art into parts and inpaint the hidden areas | AI only for flat art |
| 2 | **Auto-rig** | Place bones from part positions and per-symbol-class rules | Rules |
| 3 | **Mesh and weights** | Build meshes from part outlines, weight them by distance to bones | Rules (geometry) |
| 4 | **State packs** | Apply animation templates: `idle`, `land`, `win`, `bigwin_start/loop/end`, plus fast variants | Rules (parametric templates) |
| 5 | **Export and check** | Write Spine JSON and atlas, check budgets, preview in the browser | Rules |

AI is used in **one place only**: splitting flat art into parts and filling in what's hidden. Everything after that is deterministic, so the same input always gives the same rig, every output is editable in Spine, and every AI step can be logged.

**First milestone (the wedge):** slot symbol state packs. A layered PSD of a slot symbol goes in. A Spine skeleton with `idle` and `win` animations, a packed atlas and a browser preview come out. It is built so it can drop straight into the existing HTML5 slot prototype work.

---

## 2. Goals and non-goals

### Goals

1. Output that opens in the Spine Editor and loads in the target runtime **with zero errors, 100% of the time**.
2. Output an animator would rig the same way: sparse bones, clean mesh topology, named slots, setup pose that matches the art exactly.
3. A full slot state pack per symbol, where loops close with no visible seam and the first and last frames of `land`, `win` and `bigwin_end` match the static reel still.
4. A budget report (bones, vertices, weighted influences, draw-call breaks, atlas memory) before export, for a single symbol and for a full 5×3 grid.
5. A provenance record of every AI step and every human override.

### Non-goals (for now)

- Generating art from prompts. ATS starts from art someone already has.
- Full character rigs (humanoid walk cycles, turnarounds). These come after the slot wedge works.
- Replacing the Spine Editor. ATS hands off to it.
- Training models on client art. Never.
- Writing `.spine` project files directly. The format is undocumented. We write JSON and let the Spine CLI import it when a licensed editor is available (see §5.4).

---

## 3. Architecture

### 3.1 Data flow

```
             ┌──────────────┐
 layered PSD │  1. Ingest   │  psd-tools: layers, names, tags, z-order, pivots
 ───────────►│              │──┐
             └──────────────┘  │
             ┌──────────────┐  │   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
 flat PNG    │ 1b. AI prep  │  ├──►│  ATS IR      │──►│ 2. Auto-rig  │──►│ 3. Mesh +    │──►│ 4. State     │
 ───────────►│ segment +    │──┘   │ (parts.json) │   │ (rules)      │   │    weights   │   │    packs     │
             │ inpaint      │      └──────────────┘   └──────────────┘   └──────────────┘   └──────┬───────┘
             └──────────────┘             ▲  human edits at every arrow (UI)                         │
                                          │                                                          ▼
                                   ┌──────┴───────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
                                   │ provenance   │◄──│ 5c. Preview  │◄──│ 5b. Budget   │◄──│ 5a. Writers  │
                                   │ manifest     │   │ spine-player │   │ check        │   │ JSON + atlas │
                                   └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘
```

### 3.2 Key design decision: a version-neutral intermediate representation (IR)

Every stage reads and writes one internal model, the **ATS IR**, rather than Spine JSON. The Spine writers sit at the very end.

Why:

- Spine's JSON format **changed between 4.2 and 4.3** (see §5.1). With an IR, supporting both is one writer each, not a fork of the whole pipeline.
- Stages can be re-run independently. Changing a mesh density doesn't redo segmentation.
- Human edits (moved pivot, merged parts, re-drawn mask) are stored as overrides on the IR, so they survive re-runs.

IR objects (Python dataclasses, serialized as JSON with a schema version):

| Object | Key fields |
|---|---|
| `Project` | `ir_version`, `source` (hash, path), `symbol_class`, `canvas` (w, h), `target` (spine version, budget profile) |
| `Part` | `id`, `name`, `image` (RGBA path), `bbox`, `z`, `pivot`, `tags` (from PSD or UI), `origin` (`psd`, `ai`, `human`), `hidden_area_mask` |
| `Bone` | `id`, `parent`, `x`, `y`, `rotation`, `length`, `role` (e.g. `root`, `body`, `squash`, `fx`) |
| `Slot` | `id`, `bone`, `part`, `blend` (`normal`, `additive`, `multiply`, `screen`), `color` |
| `Mesh` | `part`, `hull` (polygon), `vertices`, `triangles`, `uvs`, `weights` (per vertex: list of `(bone, weight)`) |
| `Animation` | `name`, `duration`, `loop`, `tracks` (bone, slot, deform), `template` + `params` it came from |
| `Override` | `target`, `field`, `value`, `author`, `timestamp` |

### 3.3 Components and repository layout

```
ats/
├── pyproject.toml              # Python 3.12, uv-managed
├── ats/                        # core pipeline (Python package)
│   ├── cli.py                  # `ats build`, `ats check`, `ats preview`
│   ├── ir/                     # dataclasses, JSON schema, override merge
│   ├── ingest/
│   │   ├── psd.py              # psd-tools reader, tag parser
│   │   └── image.py            # flat PNG/WebP input
│   ├── prep/                   # AI stage (optional extra: `pip install ats[ai]`)
│   │   ├── matte.py            # background removal
│   │   ├── segment.py          # part masks (auto + click prompts)
│   │   ├── decompose.py        # layer-decomposition model adapters
│   │   ├── inpaint.py          # fill hidden areas
│   │   └── overlap.py          # joint overlap suggestions
│   ├── rig/
│   │   ├── rules/              # one module per symbol class
│   │   └── builder.py
│   ├── mesh/
│   │   ├── contour.py          # alpha → polygon, simplify
│   │   ├── triangulate.py      # constrained triangulation with interior points
│   │   └── weights.py          # bone-distance weights, smoothing, pruning
│   ├── anim/
│   │   ├── templates/*.yaml    # state-pack recipes
│   │   └── engine.py           # template → keyframes
│   ├── spine/
│   │   ├── writer_42.py        # IR → Spine 4.2 JSON
│   │   ├── writer_43.py        # IR → Spine 4.3 JSON
│   │   ├── atlas.py            # atlas text writer
│   │   └── packer.py           # MaxRects packing, trimming, PMA
│   ├── budget/                 # counters, profiles, report
│   └── provenance.py           # manifest writer
├── web/                        # preview + review UI (Vite + TypeScript)
│   ├── src/player/             # spine-player / spine-webgl wrapper, 5×3 grid view
│   ├── src/review/             # part/mask/pivot editing, template sliders
│   └── server/                 # thin FastAPI app that calls the core
├── tools/validate/             # Node script: loads output with spine-core, fails on any error
├── templates/                  # shared budget profiles, symbol-class configs
├── samples/                    # test assets (see §8)
├── tests/
└── docs/
```

---

## 4. Tech stack and rationale

| Layer | Choice | Why | Alternatives considered |
|---|---|---|---|
| Core pipeline | **Python 3.12** | The AI models, image libraries and geometry tools all live in Python. One language for prep, rig and export keeps the IR simple | Node: better for the web UI, weak for image/ML work |
| Packaging | **uv**, `pyproject.toml`, optional extra `[ai]` | Rule stages install in seconds with no GPU. AI stage is opt-in | Poetry, conda |
| PSD read/write | **psd-tools** (MIT) | Reads layer trees, names, blend modes, offsets; writes layered PSDs for the AI-prep handoff | Photoshop scripting (needs Photoshop), ag-psd (Node) |
| Images | **Pillow**, **NumPy**, **OpenCV** (Apache-2.0) | Alpha handling, contours (`findContours`), simplification (`approxPolyDP`), morphology | scikit-image |
| Geometry | **Shapely** (BSD), **SciPy** `Delaunay` (BSD) plus our own constrained step | Polygon ops, offsets, point-in-polygon; Delaunay on hull + interior points, then clip | **Not** Shewchuk's Triangle (the `triangle` package): its license forbids commercial use without permission |
| Atlas packing | Own **MaxRects** packer (small), or **rectpack** (Apache-2.0) | We need Spine-specific trimming, padding, PMA and the atlas text format, so the packer stays thin | Spine CLI packer (needs licensed editor) |
| Animation templates | **YAML** recipes + Python engine | Readable by animators, diffable, versioned | Hand-written Spine JSON snippets (not parametric) |
| Spine JSON | Hand-written writers per version, validated by Spine's own runtime | Full control, no runtime dependency in Python | spine-animation-ai's writer (noncommercial license, humanoid-only) |
| Validation | **Node + `@esotericsoftware/spine-core`** loading the output | Uses Esoteric's own parser as the source of truth; runs headless in CI | Schema-only checks (miss semantic errors) |
| Preview | **Vite + TypeScript + `@esotericsoftware/spine-player`** (or `spine-webgl` for the grid) | Official web runtime, same family as the Pixi runtimes used in HTML5 slots | Pixi + `spine-pixi-v8` (use in M4 for slot-prototype parity) |
| UI server | **FastAPI** | Thin wrapper around the CLI; easy file uploads; async jobs for AI steps | Flask |
| Render tests | **Playwright** + headless Chromium | Screenshot setup pose vs. first/last frames; loop-seam diffs; grid FPS smoke test | Puppeteer |
| AI models | See §6 | Permissive licenses first; every model behind an adapter so it can be swapped | — |
| CI | GitHub Actions | Unit + golden-file + validator + Playwright on every PR; AI tests on a manual GPU job | — |

---

## 5. Spine format details we build against

### 5.1 Versions (checked 14 Dec 2026)

| Thing | Current | Notes |
|---|---|---|
| Spine Editor | **4.3.26** (7 Sep 2026); 4.3.27 unreleased | Latest 4.2 editor build: 4.2.43 (May 2025) |
| Web runtimes on npm | **4.3.13** (`latest`), **4.2.120** (`v4.2-latest`) | `@esotericsoftware/spine-player`, `spine-core`, `spine-webgl`, `spine-pixi-v8`, etc. |
| Version rule | Runtime **major.minor must match** the editor that exported the data | So a 4.2 JSON needs a 4.2 runtime, a 4.3 JSON a 4.3 runtime |

**Default target: Spine 4.2**, with 4.3 as a selectable target from M2.

- 4.2 has been stable for longer and is likely what existing HTML5 slot projects run (an assumption to confirm). The 4.3 runtime has breaking API changes (pose objects, unified constraint lookup, new mixing parameters, automatic PMA), so slot studios will move over slowly.
- Our M1 rigs use only bones, slots, region and mesh attachments, and bone/slot timelines. Those are almost identical across 4.2 and 4.3, so the second writer is cheap.
- **Open question:** which runtime and version does Darshan's HTML5 slot prototype use? If it is already on 4.3, we flip the default.

### 5.2 Skeleton JSON: what the writers emit

Ground truth is Esoteric's own loader, `spine-ts/spine-core/src/SkeletonJson.ts`, on the `4.2` and `4.3` branches. The public JSON format page still shows 3.8-era fields (`"transform"` inheritance, separate constraint arrays, old curve format), so **we do not write from the docs page; we write to what the loader reads**, and the CI validator enforces it.

Top-level keys:

| Key | 4.2 | 4.3 |
|---|---|---|
| `skeleton` | `hash`, `spine` (version string, e.g. `"4.2.43"`), `x`, `y`, `width`, `height`, `images`, `audio`, `fps` | same, plus `referenceScale` |
| `bones` | array, parents before children; `name`, `parent`, `length`, `x`, `y`, `rotation`, `scaleX/Y`, `shearX/Y`, **`inherit`** (`normal`, `onlyTranslation`, …) | same, plus optional `icon` |
| `slots` | `name`, `bone`, `attachment`, `color` (RRGGBBAA), `dark`, `blend` | same, plus `visible` |
| Constraints | **separate arrays**: `ik`, `transform`, `path`, `physics` | **one `constraints` array**, each with a `type` (`ik`, `transform`, `path`, `physics`, `slider`) |
| `skins` | array of `{ name, bones?, ik?, …, attachments: { slot: { key: attachment } } }` | same, constraint lists unified |
| `events` | name → defaults | same |
| `animations` | name → `bones`, `slots`, `ik`, `transform`, `path`, `physics`, `attachments` (deform/sequence), `drawOrder`, `events` | same, plus `slider` timelines |

Attachments we generate:

- **`region`**: `path`, `x`, `y`, `rotation`, `width`, `height` (relative to the slot's bone).
- **`mesh`**: `path`, `uvs` (0–1 within the region), `triangles` (indices), `vertices`, `hull` (count of hull vertices, which come first), `edges` and `width/height` (nonessential, for the editor).
  - **Unweighted:** `vertices` is flat `x, y` pairs in the slot bone's space.
  - **Weighted:** the array is longer than `uvs`, and each vertex is `boneCount, then (boneIndex, bindX, bindY, weight) × boneCount`, with bind positions in each bone's local space.

Animation keyframes (4.x style):

- Bone timelines: `rotate` keys carry `value`; `translate`, `scale`, `shear` keys carry `x`, `y`. `time` defaults to 0.
- Slot timelines: `rgba`, `rgb`, `alpha`, `rgba2`, `rgb2`, `attachment`.
- **Curves:** `"stepped"`, omitted (linear), or a flat array of Bézier control points **in absolute time and value units**, 4 numbers per animated value (`cx1, cy1, cx2, cy2`). A `translate` key therefore has 8 numbers. The engine computes these from normalized easing presets.

Example of what M1 emits (4.2, abridged):

```json
{
  "skeleton": { "hash": "…", "spine": "4.2.43", "x": -128, "y": -128, "width": 256, "height": 256, "images": "./images/" },
  "bones": [
    { "name": "root" },
    { "name": "symbol", "parent": "root" },
    { "name": "squash", "parent": "symbol", "y": -110 },
    { "name": "fx", "parent": "root" }
  ],
  "slots": [
    { "name": "glow", "bone": "fx", "attachment": "glow", "color": "ffffff00", "blend": "additive" },
    { "name": "body", "bone": "squash", "attachment": "body" }
  ],
  "skins": [{ "name": "default", "attachments": {
    "glow": { "glow": { "x": 0, "y": 0, "width": 300, "height": 300 } },
    "body": { "body": { "x": 0, "y": 110, "width": 240, "height": 240 } }
  }}],
  "animations": {
    "win": { "bones": { "symbol": { "scale": [
      { "x": 1, "y": 1, "curve": [0.08, 1, 0.12, 1.18, 0.08, 1, 0.12, 1.18] },
      { "time": 0.2, "x": 1.18, "y": 1.18 },
      { "time": 1.2, "x": 1, "y": 1 }
    ]}}}
  }
}
```

### 5.3 Atlas format

Written by `spine/atlas.py`, in the current (non-legacy) text format:

```
symbol_wild.png
	size: 1024, 512
	filter: Linear, Linear
	pma: true
body
	bounds: 2, 2, 240, 240
glow
	bounds: 244, 2, 300, 300
	offsets: 0, 0, 320, 320
```

- Page header: `size`, `format` (default `RGBA8888`), `filter`, `repeat`, `pma`.
- Region: `bounds`, `offsets` (when whitespace is stripped), `rotate` (we disable rotation at first, for simpler debugging), `index` (frame sequences, later).
- **Defaults:** 2048×2048 maximum page, 2 px padding, whitespace stripping on, power-of-two pages, premultiplied alpha on (4.3 runtimes handle PMA automatically; 4.2 runtimes read the `pma` flag).
- One atlas per symbol by default, plus a `--shared-atlas` mode that packs a whole symbol set onto shared pages, which is what a slot game actually ships.

### 5.4 Spine CLI (optional, licensed machines only)

The Spine Editor's command line can do the steps we can't do ourselves:

- **Import JSON into a `.spine` project:** `Spine -u 4.2.43 -i symbol.json -o symbol.spine -r symbol`
- **Export JSON/binary and pack:** `Spine -i symbol.spine -o out/ -e binary+pack`
- **Pack textures with Spine's own packer:** `Spine -i images/ -o out/ -p symbol`
- `-u` pins the editor version. Most commands run headless; image/video export needs a windowing system.

ATS treats this as an **optional final step** (`ats build --spine-cli`). It is the strongest proof that the output opens in the editor, so we run it in a manual or self-hosted CI job on a machine with a Spine license. It is never required to use ATS.

---

## 6. AI art prep (stage 1b): models and licenses

Only flat art goes through this stage. Every model sits behind an adapter (`prep/*.py`) so we can swap one out if its license or quality changes.

| Task | Primary model | License (checked Dec 2026) | Fallback / notes |
|---|---|---|---|
| Background removal / matte | **BiRefNet** | MIT | Fast, runs on CPU for small symbols |
| Click-to-segment parts | **SAM 2** | Apache-2.0 | **SAM 3** adds text prompts ("crown", "gem"), but uses Meta's custom SAM License: commercial use OK, with use restrictions, attribution, and terms Meta can change. Use only if SAM 2 isn't enough |
| Graphic-design layer split (flat UI-style symbols, letters, frames) | **LayerD** | Apache-2.0 (weights; BiRefNet-based) | Good fit for flat, design-like slot symbols |
| General RGBA layer decomposition | **Qwen-Image-Layered** | Apache-2.0 | ~20B parameters, BF16, needs a large GPU; 640 or 1024 px buckets; variable layer count. **Cloud/GPU-only** option |
| Anime character decomposition | **See-through** | Code Apache-2.0; **weights license not stated: verify** before use | ~23 semantic layers to PSD; 8–16 GB VRAM. Only for anime-style high symbols |
| Inpainting hidden areas | **LaMa (big-lama)** | Apache-2.0 | Good for plain fills behind parts. For painterly fills, a diffusion inpainter, **but not FLUX.1 [dev]/Fill [dev]** (noncommercial) |
| Meshes from sprites (research) | **SpriteToMesh** | Paper only; **verify** code/weights availability | Our rule-based mesher comes first; evaluate this as a later upgrade |

Rules for this stage:

1. **Human in the loop by default.** The model proposes masks; the UI lets the artist accept, re-click, merge or redraw before rigging.
2. **The output of stage 1b is a layered PSD**, the same format as stage 1's input. Artists can fix it in Photoshop, Krita or Photopea and feed it back in. This also gives a clean handoff spec for studios ("rig-ready PSD").
3. **Overlap suggestions:** for parts that rotate at a joint, extend the inpainted region under the neighbor by a margin (default 8% of the part size) so rotation doesn't open a gap.
4. **Local first.** BiRefNet, SAM 2, LayerD and LaMa all run on a consumer GPU or CPU. Qwen-Image-Layered is a cloud option with a clear notice that art leaves the machine.
5. **No training on client art**, and no telemetry that includes images.

---

## 7. The rule-based stages in detail

### 7.1 Ingest (stage 1)

- Read the PSD layer tree with psd-tools. Each visible pixel layer becomes a `Part`, in PSD order (top layer = front).
- Groups map to bone hierarchy hints. Layer names are kept as part names (sanitized for Spine).
- **Tags:** support the bracket tags of Esoteric's PhotoshopToSpine script (such as `[bone]`, `[slot]`, `[skin]`, `[mesh]`, `[ignore]`, `[merge]`), so artists who already use that script get the same result. **Verify** the exact current tag list against the latest script in M1.
- ATS-specific tags (also bracketed, so Spine's script ignores them): `[fx]` (additive FX layer), `[pivot]` (a small layer whose center sets a pivot), `[static]` (never animated), `[class:wild]` (symbol class override).
- Blend modes map: Normal, Linear Dodge (Add) → `additive`, Multiply → `multiply`, Screen → `screen`. Others are flagged in the report.

### 7.2 Auto-rig rules (stage 2)

The skeleton is deliberately sparse: an animator should recognize it as "how I'd set it up".

| Symbol class | Typical art | Bones |
|---|---|---|
| **Low** (royals: A K Q J 10, gems) | 1–3 layers: glyph, frame, shine | `root → symbol → squash` (pivot at the bottom center for squash and bounce), `fx` for shine |
| **High** (characters, objects) | 4–12 layers: body, head, arms, props | `root → symbol → body → {head, arm_l, arm_r, prop…}`, pivots at joint estimates (overlap centroid between parent and child parts), plus `squash` |
| **Wild / scatter / bonus** | Logo text, frame, character, FX | High-class rig, plus `text` bone (for pop and stretch) and an `fx` bone tree for glow, rays and sparkles (additive slots) |

How a joint is found: for each pair of overlapping parts, the pivot is placed at the centroid of their overlap region, snapped to the part's medial axis. With a `[pivot]` layer or a UI drag, the human wins.

Bone `length` is set from the part's principal axis so bones look sensible in the editor.

### 7.3 Mesh and weights (stage 3)

Only parts that need to bend get a mesh (default: `high` and `wild` body parts, anything tagged `[mesh]`). Everything else stays a region attachment, which is cheaper.

1. **Contour:** threshold alpha at 1–8 (configurable), dilate by 2 px so the hull doesn't clip soft edges, take the outer contour.
2. **Simplify:** Douglas-Peucker to a target hull count (default 12–24 vertices, scaled by perimeter).
3. **Interior points:** a jittered grid inside the hull, density set by the budget profile, with extra points along the bone axes and around joints so bends deform smoothly.
4. **Triangulate:** SciPy Delaunay on hull + interior points, then drop triangles whose centroid falls outside the polygon, then check the hull edges are all kept (insert points if not).
5. **Weights:** for each vertex and each nearby bone, distance to the bone *segment*; weight ∝ 1 / (d + ε)^p (default p = 2); keep at most 2 influences (4 max, configurable); prune weights under 0.05; renormalize; one Laplacian smoothing pass over the mesh graph. Vertices near a part's own root get weight 1 to that bone so the setup pose stays exact.
6. **Self-check:** the setup pose rendered from the mesh must match the source part pixel-for-pixel (within resampling tolerance).

Target: under 5 seconds per part on a laptop CPU.

### 7.4 State-pack templates (stage 4)

Each animation is a YAML recipe of keyframes in **normalized units** (fractions of the symbol's height, degrees, scale factors) so the same recipe fits any symbol size. The engine turns recipes into Spine timelines and Bézier curves.

```yaml
# anim/templates/win.yaml
name: win
duration: 1.2          # seconds, scaled by `tempo`
loop: false
params: { punch: 0.18, wobble_deg: 6, glow: 1.0, tempo: 1.0 }
tracks:
  - bone: symbol
    scale: [[0, 1, ease_out_back], [0.2, "1+punch", ease_in_out], [1.2, 1]]
  - bone: symbol
    rotate: [[0.2, 0], [0.4, "wobble_deg"], [0.6, "-wobble_deg*0.6"], [0.8, 0]]
  - slot: glow
    alpha:  [[0, 0], [0.15, "glow"], [1.0, 0]]
rules: [ends_at_setup_pose]
```

The default pack:

| Animation | Length | Loop | Shape |
|---|---|---|---|
| `idle` | 2.0 s | yes | Subtle breathe (scale 1.00–1.02), shine sweep for low symbols |
| `land` | 0.35 s | no | Drop in, squash 0.9 / stretch 1.05, settle to the setup pose |
| `win` | 1.2 s | no | Punch scale, wobble, glow in and out, ends at the setup pose |
| `bigwin_start` | 0.6 s | no | Scale up to the big-win pose, glow on |
| `bigwin_loop` | 1.0 s | yes | Held big-win pose with pulse; first frame = last frame of `bigwin_start` |
| `bigwin_end` | 0.5 s | no | Back to the setup pose |
| `*_fast` | 0.5× | — | Time-scaled copies for turbo mode |

Hard rules the engine enforces (and tests check):

- **Loops close:** every keyed value at `t = duration` equals its value at `t = 0`, and curves leave and enter with matching tangents.
- **Setup pose match:** `land`, `win` and `bigwin_end` start and end on the setup pose, so the symbol never pops when it swaps between the static reel image and the animation.
- **Chains line up:** `bigwin_start` end pose = `bigwin_loop` start pose = `bigwin_end` start pose.
- **No hidden keys:** animations only key bones and slots the template names, which keeps them easy to tweak.

Templates are tweakable in the UI with sliders (`punch`, `wobble_deg`, `tempo`, …); the values are saved in the IR as params, not baked keyframes.

### 7.5 Export, budget check and preview (stage 5)

**Budget profiles** (`templates/budgets/*.yaml`), starting with `mobile-mid`:

| Metric | Per symbol (default limit) | Per 5×3 grid |
|---|---|---|
| Bones | ≤ 20 | ≤ 300 |
| Slots | ≤ 12 | — |
| Mesh vertices (sum) | ≤ 300 | ≤ 4,500 |
| Max influences per vertex | ≤ 2 (warn), 4 (error) | — |
| Deform keys | 0 by default (warn if any) | — |
| Clipping attachments | 0 (warn) | — |
| Blend-mode batch breaks | ≤ 2 | ≤ 30 |
| Atlas pages | 1 at ≤ 2048² | shared atlas ≤ 2 pages |
| Texture memory | reported (w × h × 4 bytes per page) | reported |

These numbers are **starting guesses**, to be tuned against real devices in M2. The checker writes `budget.json` and a readable `budget.md`, and `ats build` fails on errors unless `--allow-over-budget` is given.

**Preview** (web UI):

- Single symbol: play any animation, scrub, loop, toggle bones/mesh overlay, compare against the source still (onion-skin diff).
- **5×3 grid:** 15 instances, random animation offsets, FPS counter. This is the main performance check before a device test.
- Matching runtime: the preview loads the same major.minor runtime as the export target.

---

## 8. Data and test assets

| Set | What | Source | Used for |
|---|---|---|---|
| **Synthetic symbols** | Programmatically generated layered PSDs (shapes, text glyphs, fake gems, jointed "characters") with known ground-truth pivots | Generated in `tests/fixtures/gen.py` | Unit and golden-file tests; fully redistributable |
| **Slot prototype art** | Symbols from Darshan's HTML5 slot prototypes, layered where available | Darshan's own projects | Real-world M1–M4 benchmark (kept out of the public repo if client art) |
| **CC0 game art** | Flat symbols, gems, icons | e.g. Kenney, OpenGameArt (CC0 only) | Flat-art path (M3), public examples |
| **Esoteric example skeletons** | `spineboy`, etc. from `spine-runtimes/examples` | Spine Runtimes license | Validator self-test only (proves the validator works); not shipped |
| **AI-generated flat art** | Symbol illustrations made with an image model | Generated by us, provenance recorded | Stress test for the flat-art path and the "AI art in" scenario |

**Benchmark set for acceptance:** 12 symbols covering a full slot set: 5 low, 4 high, wild, scatter, bonus. Half layered PSDs, half flat art.

Test layers:

- **Unit:** geometry (contours, triangulation, weights sum to 1), curve math, template engine rules.
- **Golden files:** IR and Spine JSON for each synthetic fixture, compared on every PR.
- **Runtime validation:** `tools/validate` loads every output with `spine-core` 4.2 and 4.3, applies every animation at 30 sample times, and fails on any exception or NaN.
- **Render tests (Playwright):** setup pose vs. first/last frame pixel diff (threshold ≤ 0.5% pixels), loop-seam diff, grid FPS smoke test.
- **Editor round-trip (manual/self-hosted job):** Spine CLI import → export → re-validate.

---

## 9. Milestones

Estimates assume one developer working with Claude, part-time on the AI parts. Each milestone ends with a demo in the browser and a tagged release.

### M0: Foundations (week 1)

**Deliverables**
- Repo scaffold (§3.3), `uv` setup, CI on GitHub Actions, lint/format.
- IR dataclasses + JSON schema v0.
- `tools/validate` (Node, `spine-core` 4.2 and 4.3) and its self-test on Esoteric example data.
- Synthetic fixture generator, first 5 fixtures.

**Acceptance**
- CI runs green on a PR.
- The validator loads the Esoteric examples and **rejects** a deliberately broken JSON.

### M1: PSD → rigged symbol with idle + win (weeks 2–4) — *the first working prototype*

**Deliverables**
- PSD ingest with tags (§7.1).
- Rig rules for `low` and `high` classes (region attachments only).
- Template engine with `idle` and `win`.
- Spine 4.2 writer, atlas writer, MaxRects packer.
- `ats build symbol.psd -o out/` → `symbol.json`, `symbol.atlas`, `symbol.png`, `manifest.json`.
- Web preview: single symbol, animation picker.

**Acceptance**
- 3 real symbols from the slot prototype + all synthetic fixtures: **100% load and play** in the validator and in spine-player, with no console errors.
- `idle` loop seam and `win` first/last-frame diffs pass the render test.
- Atlas fits one 2048² page; end-to-end build under 10 seconds per symbol on a laptop CPU.
- Darshan can drop one exported symbol into the slot prototype by hand and it plays.

### M2: Meshes, full state pack, budgets, 4.3 (weeks 5–7)

**Deliverables**
- Mesh and weights (§7.3) for parts that need to bend.
- `land`, `bigwin_start/loop/end`, `*_fast` templates; `wild`/`scatter` rig class with FX slots.
- Budget checker and report; `mobile-mid` profile.
- 5×3 grid preview with FPS counter.
- Spine 4.3 writer; target picked with `--spine 4.2|4.3`.
- Optional Spine CLI step (`--spine-cli`).

**Acceptance**
- All 12 benchmark symbols (layered ones) build, validate on both 4.2 and 4.3 runtimes, and pass the render tests.
- Auto-mesh under 5 seconds per part; meshes need only minor edits in the editor (Darshan's call on 3 samples).
- When run on a licensed machine, the Spine CLI imports the JSON into a `.spine` project with no warnings.
- 5×3 grid holds 60 fps on a mid-range Android phone (device named in the test notes) and a 2020-era iPhone.

### M3: AI art prep for flat art (weeks 8–11)

**Deliverables**
- `ats prep flat.png -o layered.psd`: matte (BiRefNet), auto/click segmentation (SAM 2), optional LayerD / Qwen-Image-Layered / See-through adapters, inpainting (LaMa), overlap margins.
- Review UI: accept/re-click/merge masks, drag pivots, before rigging.
- Provenance manifest: model name, version, weights hash, seed, prompts/clicks, timestamps, human overrides.
- GPU job in CI (manual trigger) with fixed seeds.

**Acceptance**
- Flat art → animatable rig in **under 30 minutes** including human fixes, on 6 flat benchmark symbols (timed).
- Output PSD opens in Photoshop, Krita and Photopea with layers intact.
- No hidden-area holes visible when parts rotate ±15° at joints (render test).
- License check passes: every model used is on the approved list in `docs/licenses.md`.

### M4: Tweak UI, slot-prototype integration, review (weeks 12–14)

**Deliverables**
- Template sliders in the UI, re-export in under 2 seconds.
- Shared-atlas mode for a full symbol set.
- Export preset for the HTML5 slot prototype (runtime, folder layout, naming), and a Pixi (`spine-pixi-v8`) preview mode to match it.
- Blind review kit: ATS output vs. hand-made rigs, rated by animators.

**Acceptance** (the problem statement's validation criteria)
- 100% of exported projects open in Spine and play in the target runtime with no errors.
- Flat art → animatable rig under 30 minutes; layered PSD → full state pack under 5 minutes.
- A full 5×3 grid at 60 fps on a mid-range phone.
- At least 3 animators rate the output a "useful starting point" in blind review.

### Later (not scheduled)

- Character rigs beyond symbols (IK limbs, physics constraints for hair and cloth, skins).
- Spine 4.3 sliders for parametric state blending.
- Form factors: Spine Editor bridge, agent skill, hosted web tool (see open questions).
- Learned upgrades where rules fall short: SpriteToMesh-style meshing, learned pivot prediction.

---

## 10. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Spine Runtimes license.** The runtimes (including spine-player used in our preview) may only be integrated if each user of the integrating product holds their own Spine Editor license | Certain (it's the license) | High for a public tool | Fine for internal use by licensed animators. For any public/hosted version: require users to confirm a Spine license, or render previews without Esoteric's runtime. **Get a written answer from Esoteric before any public release** |
| **Spine Editor license / pricing.** Editor costs $379 (Professional, current sale price) or Enterprise ($2,499 + $379/user) for businesses at ≥ $500k revenue. The purchase page no longer lists the cheaper Essential tier, which historically lacked meshes and weights | Certain | Medium | ATS itself needs no editor. Editor only for the optional CLI step and for animators who edit the output (they already own it) |
| **Format drift** between 4.2 and 4.3 (unified `constraints`, sliders) and future 4.4 | High | Medium | Version-neutral IR + one writer per version; validator runs Esoteric's own loader per version in CI; pin runtime versions |
| **Docs lag the format** (official JSON page still shows 3.8-style fields) | Certain | Medium | Write to the loader source, not the docs page; validator is the source of truth |
| **Model licenses** change or are unclear (See-through weights unstated; SAM 3 custom license Meta can amend; FLUX dev noncommercial; spine-animation-ai noncommercial) | Medium | High | Approved-model list in `docs/licenses.md`, adapters to swap models, prefer Apache/MIT, clean-room: we read no code from spine-animation-ai |
| **AI segmentation quality on painterly slot art** (models are strongest on anime and flat design) | High | Medium | Layered PSD path works without AI; human-in-the-loop mask fixes; measure on the benchmark before investing more |
| **GPU cost/availability** for large models (Qwen-Image-Layered ~20B) | Medium | Medium | Small local models by default; big models optional and cloud-only |
| **Client IP** (art leaving the machine, provenance disputes) | Medium | High | Local-first, explicit cloud opt-in, no training on client art, provenance manifest |
| **Rule-based rigs look generic** | Medium | Medium | Parametric templates with sliders; animator review in M2 and M4; style presets per studio |
| **Performance numbers don't transfer from desktop preview to phones** | High | Medium | Budget numbers checked statically; device tests named in M2/M4 acceptance |
| **Artist backlash** against AI-touched assets | Medium | Medium | AI only in prep; every AI step logged and visible; the animator does all creative work |

---

## 11. Open questions

1. **Runtime target:** which Spine runtime and version does the HTML5 slot prototype use (spine-pixi v7/v8, spine-webgl, Phaser)? This sets the default export version.
2. **First user:** Darshan's own prototypes only, or outside Spine freelancers from M2? This decides how soon we need the license answer from Esoteric.
3. **Form factor after M4:** web tool, CLI in an existing pipeline, Spine Editor bridge, or agent skill?
4. **Model hosting:** is a local GPU available for M3, or should we plan on a cloud GPU (cost, IP terms)?
5. **Art style first:** painterly slot art (our real use case, weaker models) or anime-style (stronger models)? Plan assumes painterly slot art, with anime as a bonus.
6. **Spine license for CI:** can we run the optional Spine CLI step on a machine with Darshan's license, and is that allowed under the editor license for automated use? (**verify** with Esoteric.)
7. **Budget numbers:** which phones are the real targets, and are there studio-specific limits we should start from instead of our guesses?
8. **Repo visibility:** keep the repo private while client art is in `samples/`, or split private assets into a separate repo?

---

## 12. Immediate next steps

1. Confirm the runtime used by the slot prototype (open question 1).
2. Build M0: scaffold, IR schema, Node validator, synthetic fixtures.
3. Pick 3 real symbols from the slot prototype as the first M1 targets.

---

## Sources

- Spine: [Changelog](https://esotericsoftware.com/spine-changelog) · [Spine 4.3 released](https://en.esotericsoftware.com/blog/Spine-4.3-released) · [Runtimes 4.3 CHANGELOG](https://raw.githubusercontent.com/EsotericSoftware/spine-runtimes/4.3/CHANGELOG.md) · [JSON format](https://esotericsoftware.com/spine-json-format) · [Atlas format](https://en.esotericsoftware.com/spine-atlas-format) · [Command line interface](https://esotericsoftware.com/spine-command-line-interface) · [Runtimes license](https://raw.githubusercontent.com/EsotericSoftware/spine-runtimes/master/LICENSE) · [Editor license](https://en.esotericsoftware.com/spine-editor-license) · [Purchase](https://esotericsoftware.com/spine-purchase)
- Loader source used as format ground truth: `spine-ts/spine-core/src/SkeletonJson.ts` on the [`4.2`](https://github.com/EsotericSoftware/spine-runtimes/tree/4.2) and [`4.3`](https://github.com/EsotericSoftware/spine-runtimes/tree/4.3) branches
- npm: [@esotericsoftware/spine-player](https://www.npmjs.com/package/@esotericsoftware/spine-player) (dist-tags checked on the npm registry: `latest` 4.3.13, `v4.2-latest` 4.2.120)
- Models: [Qwen-Image-Layered](https://huggingface.co/Qwen/Qwen-Image-Layered) · [See-through](https://github.com/shitagaki-lab/see-through) · [LayerD weights](https://huggingface.co/cyberagent/layerd-birefnet) · [SAM 3 license summary](https://roboflow.com/model-licenses/segment-anything-3) · [SAM 3 repo](https://github.com/facebookresearch/sam3) · [big-lama](https://huggingface.co/smartywu/big-lama) · [BiRefNet](https://huggingface.co/ZhengPeng7/BiRefNet) · [SpriteToMesh](https://arxiv.org/abs/2602.21153)
- Related: [GenielabsOpenSource/spine-animation-ai](https://github.com/GenielabsOpenSource/spine-animation-ai) (noncommercial; not used)
