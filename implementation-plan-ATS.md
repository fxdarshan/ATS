# Implementation Plan: ATS (Art-to-Spine)

*Draft v5, 14 Dec 2026: targets Spine 3.7.91, the version the slot prototype uses, with a standard JSON + atlas export, premultiplied alpha on, and Darshan's standard animation sets for symbols and characters. Companion to [`problem_statement-ATS.md`](problem_statement-ATS.md). Version numbers, file formats and licenses below were checked against primary sources on 14 Dec 2026 (see [Sources](#sources)). Anything marked **verify** still needs a check before we depend on it.*

---

## 1. Summary

ATS is a pipeline that turns 2D art into a **native, editable, performance-budgeted Spine project** with a first-pass animation set. It answers the problem statement's product question: get the animator to roughly 70% done, in under 30 minutes, without taking control away from them.

The pipeline has five stages:

| # | Stage | What it does | AI or rules |
|---|---|---|---|
| 1 | **Art prep** | Read a layered PSD, or split flat art into parts and inpaint the hidden areas | AI only for flat art |
| 2 | **Auto-rig** | Place bones from part positions and per-symbol-class rules | Rules |
| 3 | **Mesh and weights** | Build meshes from part outlines, weight them by distance to bones | Rules (geometry) |
| 4 | **State packs** | Apply animation templates. Symbols: `idle`, `anticipation`, `win`, `explosion`, `transition`, `big_in/loop/out`, `fg_intro_in/loop/out`. Characters: `idle_1`, `idle_2`, `win_1`, `win_2`, `celebration`, `random` | Rules (parametric templates) |
| 5 | **Export and check** | Write Spine JSON and atlas, check budgets, preview in the browser | Rules |

AI is used in **one place only**: splitting flat art into parts and filling in what's hidden. Everything after that is deterministic, so the same input always gives the same rig, every output is editable in Spine, and every AI step can be logged.

**First milestone (the wedge):** slot symbol state packs. A layered PSD of a slot symbol goes in. A Spine skeleton with `idle` and `win` animations, a packed atlas and a browser preview come out. Output targets **Spine 3.7** (data version 3.7.91), the version the existing HTML5 slot prototype runs, so symbols drop straight into it.

---

## 2. Goals and non-goals

### Goals

1. Output that opens in the Spine Editor and loads in the target runtime **with zero errors, 100% of the time**.
2. Output an animator would rig the same way: sparse bones, clean mesh topology, named slots, setup pose that matches the art exactly.
3. A full slot state pack per symbol, where loops close with no visible seam and the first and last frames of `win`, `transition`, `big_out` and `fg_intro_out` match the static reel still.
4. A budget report (bones, vertices, weighted influences, draw-call breaks, atlas memory) before export, for a single symbol and for a full 5×3 grid.
5. A provenance record of every AI step and every human override.

### Non-goals (for now)

- Generating art from prompts. ATS starts from art someone already has.
- Locomotion rigs (walk and run cycles, turnarounds). Slot characters (mascots and presenters) are in scope from M5; characters that walk around are not.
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

- We target Spine 3.7 now, and Spine's JSON format changed a lot from 3.7 to 4.2 and again for 4.3 (see §5.2). With an IR, each version is one writer, not a fork of the whole pipeline, so moving the slot prototype to 4.x later is cheap.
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
│   │   ├── writer_37.py        # IR → Spine 3.7 JSON (default)
│   │   ├── writer_42.py        # IR → Spine 4.2 JSON (later)
│   │   ├── writer_43.py        # IR → Spine 4.3 JSON (later)
│   │   ├── atlas.py            # atlas writer: legacy (3.7) and current (4.x) layouts
│   │   └── packer.py           # MaxRects packing, trimming, PMA
│   ├── budget/                 # counters, profiles, report
│   └── provenance.py           # manifest writer
├── web/                        # preview + review UI (Vite + TypeScript)
│   ├── src/player/             # spine-player / spine-webgl wrapper, 5×3 grid view
│   ├── src/review/             # part/mask/pivot editing, template sliders
│   └── server/                 # thin FastAPI app that calls the core
├── tools/validate/             # Node script: loads output with the matching spine-core, fails on any error
├── vendor/spine-ts-3.7/        # pinned 3.7 runtime builds (core, webgl, player)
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
| Validation | **Node + Spine's own core runtime**: vendored 3.7 `spine-core.js` for the target, `@esotericsoftware/spine-core` 4.2/4.3 for later targets | Uses Esoteric's own parser as the source of truth; runs headless in CI | Schema-only checks (miss semantic errors) |
| Preview | **Vite + TypeScript + the 3.7 `spine-player.js`** (vendored from the `3.7` branch), `spine-webgl.js` for the grid | Official web runtime at the same version the slot prototype runs | The slot prototype's own renderer (M4, for exact parity) |
| UI server | **FastAPI** | Thin wrapper around the CLI; easy file uploads; async jobs for AI steps | Flask |
| Render tests | **Playwright** + headless Chromium | Screenshot setup pose vs. first/last frames; loop-seam diffs; grid FPS smoke test | Puppeteer |
| AI models | See §6 | Permissive licenses first; every model behind an adapter so it can be swapped | — |
| CI | GitHub Actions | Unit + golden-file + validator + Playwright on every PR; AI tests on a manual GPU job | — |

---

## 5. Spine format details we build against

### 5.1 Versions and the target (updated 14 Dec 2026)

**Target: Spine 3.7**, because Darshan's HTML5 slot prototype runs on **Spine 3.7.91** data. Spine 4.2 and 4.3 writers are kept as later, optional targets.

| Thing | Version | Notes |
|---|---|---|
| **Our export target** | **3.7** (skeleton `"spine": "3.7.91"`) | Matches the slot prototype |
| Spine Editor for 3.7 work | Any 3.7.x build; the launcher lists **3.7.94** as "Latest 3.7" | Pick it in the launcher's version box or with `Spine -u 3.7.94` |
| Current Spine Editor | **4.3.26** (7 Sep 2026) | Can still export **JSON for 3.7** by setting the export `Version` to 3.7; features 3.7 lacks are dropped |
| 3.7 web runtime | `spine-ts` on the [`3.7` branch](https://github.com/EsotericSoftware/spine-runtimes/tree/3.7/spine-ts): prebuilt `build/spine-core.js`, `spine-webgl.js`, `spine-player.js` | **Not** on npm under `@esotericsoftware/*` (those start at 4.0). We vendor the files, pinned to a commit |
| Current web runtimes on npm | 4.3.13 (`latest`), 4.2.120 (`v4.2-latest`) | For the later 4.x targets only |
| Version rule | Runtime **major.minor must match** the data; patch doesn't matter | So 3.7.91 data loads in any 3.7 runtime. Newer editors open older projects, older editors can't open newer ones |

What 3.7 means for ATS:

- **What 3.7 has and we use:** bones, slots, region and weighted mesh attachments, clipping, two-color tint, IK, transform and path constraints, bone/slot/deform/draw-order/event timelines, skins. That covers everything the slot state packs need.
- **What 3.7 lacks:** physics constraints (added in 4.2), sliders (4.3), image sequences (4.1), the `inherit` key (3.7 calls it `transform`), per-value Bézier curves. So hair, cloth and chain sway must be **keyed** or driven by transform constraints, not physics. Templates are written with that limit.
- **3.7 is old and unmaintained**: it gets no runtime fixes. See §10.

### 5.2 Skeleton JSON: what the writers emit

Ground truth is Esoteric's own loader, `spine-ts/core/src/SkeletonJson.ts` on the `3.7` branch (and `spine-ts/spine-core/src/SkeletonJson.ts` on `4.2` and `4.3` for the later writers). **We write to what the loader reads**, not to the docs page, and the CI validator enforces it.

Top-level keys, 3.7 against 4.x:

| Key | **3.7 (target)** | 4.2 | 4.3 |
|---|---|---|---|
| `skeleton` | `hash`, `spine` (`"3.7.91"`), `width`, `height`, `fps`, `images` (the 3.7 loader reads only these) | adds `x`, `y`, `audio` | adds `referenceScale` |
| `bones` | array, parents first; `name`, `parent`, `length`, `x`, `y`, `rotation`, `scaleX/Y`, `shearX/Y`, **`transform`** (`normal`, `onlyTranslation`, `noRotationOrReflection`, `noScale`, `noScaleOrReflection`) | `transform` renamed **`inherit`** | same as 4.2 |
| `slots` | `name`, `bone`, `attachment`, `color` (RRGGBBAA), `dark`, `blend` | same | adds `visible` |
| Constraints | separate `ik`, `transform`, `path` arrays; mixes are `rotateMix`, `translateMix`, `scaleMix`, `shearMix` | adds `physics`; mixes renamed `mixRotate`, `mixX`, … | **one `constraints` array** with a `type` |
| `skins` | **an object**: `{ "default": { slot: { key: attachment } } }` | an array of `{ name, attachments }` | same as 4.2 |
| `events` | name → `int`, `float`, `string`, `audio`, `volume`, `balance` | same | same |
| `animations` | name → `bones`, `slots`, `ik`, `transform`, `paths`, `deform`, `drawOrder`, `events` | `deform` moved under `attachments`; adds `physics` | adds `slider` |

Attachments (same shape in 3.7 and 4.x):

- **`region`**: `path`, `x`, `y`, `scaleX`, `scaleY`, `rotation`, `width`, `height`, `color`.
- **`mesh`**: `path`, `uvs` (0–1 within the region), `triangles`, `vertices`, `hull` (count of hull vertices, which come first), and the nonessential `edges`, `width`, `height` for the editor.
  - **Unweighted:** `vertices` is flat `x, y` pairs in the slot bone's space.
  - **Weighted:** the array is longer than `uvs`; each vertex is `boneCount`, then `(boneIndex, bindX, bindY, weight) × boneCount`, bind positions in each bone's local space.

Keyframes, where 3.7 differs most from 4.x:

| | **3.7 (target)** | 4.x |
|---|---|---|
| `time` | **must be written on every key**, including 0 (the 3.7 loader doesn't default it) | defaults to 0 |
| Rotate value | `angle` | `value` |
| Translate / scale / shear | `x`, `y` | `x`, `y` |
| Slot color | `color` timeline, keys `{ time, color: "RRGGBBAA" }`; `twoColor` with `light`, `dark` | `rgba`, `rgb`, `alpha`, `rgba2`, `rgb2` |
| Curves | `"stepped"`, omitted (linear), or **one** `[cx1, cy1, cx2, cy2]` array **normalized to 0–1**, shared by every value on the key (x and y ease together) | Bézier points in absolute time/value units, 4 numbers **per value** |
| Deform | `animations.<name>.deform.<skin>.<slot>.<mesh>` | under `attachments` |

The template engine stores easing as normalized presets, so the 3.7 writer writes them nearly as-is. The 4.x writers convert to absolute units.

Example of what M1 emits (3.7, abridged):

```json
{
  "skeleton": { "hash": "…", "spine": "3.7.91", "width": 256, "height": 256, "images": "./images/" },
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
  "skins": { "default": {
    "glow": { "glow": { "x": 0, "y": 0, "width": 300, "height": 300 } },
    "body": { "body": { "x": 0, "y": 110, "width": 240, "height": 240 } }
  }},
  "animations": {
    "win": {
      "bones": { "symbol": { "scale": [
        { "time": 0, "x": 1, "y": 1, "curve": [0.25, 0, 0.3, 1] },
        { "time": 0.2, "x": 1.18, "y": 1.18, "curve": [0.4, 0, 0.6, 1] },
        { "time": 1.2, "x": 1, "y": 1 }
      ]}},
      "slots": { "glow": { "color": [
        { "time": 0, "color": "ffffff00" },
        { "time": 0.15, "color": "ffffffff" },
        { "time": 1, "color": "ffffff00" }
      ]}}
    }
  }
}
```

### 5.3 Atlas format

3.7 runtimes read only the **legacy atlas format**, and the 3.7 reader is strict: it reads fields **in a fixed order** and doesn't skip unknown ones. So `spine/atlas.py` writes exactly this layout for 3.7 (and the newer `bounds`/`offsets` format for 4.x targets):

```

symbol_wild.png
size: 1024,512
format: RGBA8888
filter: Linear,Linear
repeat: none
body
  rotate: false
  xy: 2, 2
  size: 240, 240
  orig: 240, 240
  offset: 0, 0
  index: -1
glow
  rotate: false
  xy: 244, 2
  size: 300, 300
  orig: 320, 320
  offset: 10, 10
  index: -1
```

- Page block: a blank line, the image name, then `size`, `format`, `filter`, `repeat`, in that order.
- Region block: `rotate`, `xy`, `size`, optional `split` (and `pad` after it, nine-patch only), `orig`, `offset`, `index`, in that order. All required.
- **Premultiplied alpha is on** (confirmed by Darshan). 3.7 atlases have no `pma` line, so the packer premultiplies the PNG pages, the preview player runs with `premultipliedAlpha: true`, and `manifest.json` records `"pma": true`. Straight alpha stays available as a preset option but isn't used.
- **Export shape** (confirmed): the standard Spine export of skeleton `.json` + `.atlas` + PNG spritesheet page(s), the same files the Spine Editor would produce.
- **Defaults:** 2048×2048 maximum page, 2 px padding, whitespace stripping on, power-of-two pages, rotation off at first.
- One atlas per symbol by default, plus a `--shared-atlas` mode that packs a whole symbol set onto shared pages, which is what a slot game actually ships.
- The golden test for the writer: an atlas Spine 3.7.94 packed itself must round-trip byte-for-byte through our reader and writer.

### 5.4 Spine CLI (optional, licensed machines only)

The Spine Editor's command line can do the steps we can't do ourselves. `-u` picks the editor version, so 3.7 stays reachable:

- **Import JSON into a `.spine` project:** `Spine -u 3.7.94 -i symbol.json -o symbol.spine -r symbol`
- **Export JSON/binary and pack:** `Spine -u 3.7.94 -i symbol.spine -o out/ -e json+pack`
- **Pack textures with Spine's own packer:** `Spine -u 3.7.94 -i images/ -o out/ -p symbol`
- Most commands run headless; image/video export needs a windowing system. **Verify** that every flag above existed in the 3.7 CLI (the current CLI docs describe 4.x).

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
| **Character** (mascots, presenters; M5) | 10–40 layers: body, head, face parts, limbs, hair, props | `root → hips → torso → {head → {eyes, mouth, hair}, arms, legs}`, 2-bone IK on limbs, eye/mouth slots with swap attachments (see §7.4 character pack) |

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

The state pack (Darshan's standard set):

| Animation | Length | Loop | Shape | Default symbol classes |
|---|---|---|---|---|
| `idle` | 2.0 s | yes | Subtle breathe (scale 1.00–1.02), shine sweep for low symbols | all |
| `anticipation` | 1.0 s | yes | Suspense while the remaining reels spin: pulse, shake, glow build | scatter, bonus, wild |
| `win` | 1.2 s | no | Punch scale, wobble, glow in and out, ends at the setup pose | all |
| `explosion` | 0.6 s | no | Swell, then burst: parts fly outward and fade, additive sparks; **ends hidden** so the game can remove or replace the symbol | all (for cascade/removal features) |
| `transition` | 0.8 s | no | Flash-cover swap: shrink and flash to white at the midpoint (where the game swaps the symbol), then settle back to the setup pose | mystery, wild, upgradable symbols |
| `big_in` | 0.6 s | no | Scale up to the big-win pose, glow on | high, wild, scatter |
| `big_loop` | 1.0 s | yes | Held big-win pose with pulse; first frame = last frame of `big_in` | high, wild, scatter |
| `big_out` | 0.5 s | no | Back to the setup pose | high, wild, scatter |
| `fg_intro_in` | 0.8 s | no | Free-games intro: the triggering symbol rises and grows to centre-stage, rays and glow on | scatter, bonus |
| `fg_intro_loop` | 1.5 s | yes | Held intro pose with rays rotating and pulse | scatter, bonus |
| `fg_intro_out` | 0.6 s | no | Back to the setup pose | scatter, bonus |

The class mapping is a default in `templates/` and can be changed per project. **Assumptions to confirm:** "big" means the Big Win in/loop/out sequence (not an oversized 2×2/3×3 symbol); `explosion` is the removal burst used by cascade/tumble features; `transition` covers a symbol turning into another (mystery reveal, upgrade); FG intro plays on the symbol that triggers free games.

Hard rules the engine enforces (and tests check):

- **Loops close:** every keyed value at `t = duration` equals its value at `t = 0`, and curves leave and enter with matching tangents (`idle`, `anticipation`, `big_loop`, `fg_intro_loop`).
- **Setup pose match:** `win`, `transition`, `big_out` and `fg_intro_out` start and end on the setup pose, and `anticipation`, `big_in` and `fg_intro_in` start on it, so the symbol never pops when it swaps between the static reel image and the animation.
- **Explosion is the one exception:** it starts on the setup pose and ends with every slot at alpha 0. The next animation's reset keys (below) bring the symbol back if the game reuses it.
- **Chains line up:** `big_in` end pose = `big_loop` start pose = `big_out` start pose, and the same for `fg_intro_in/loop/out`.
- **No hidden keys:** animations only key bones and slots the template names, which keeps them easy to tweak. The one exception is **reset keys**: each animation keys every bone and slot the pack uses at its start (and end, for non-loops other than `explosion`), at setup values, so nothing carries over from the previous state. They're marked as reset keys in the IR and the UI.
- **No overflow limit:** symbols may grow past their reel cell during `win`, big win and FG intro (reel clip masks are out of scope, per Darshan). The budget report still lists the animated bounds for information.
- **Events:** `explosion` fires `burst` at its peak and `transition` fires `swap` at the flash midpoint, so game code knows when to remove or replace the symbol.

**Crossfades.** A crossfade ("mix") is how long the runtime blends one state into the next when the game switches, set in game code, not in the skeleton. Defaults, written to the export preset and used by the preview:

| From → to | Mix | Why |
|---|---|---|
| any → `idle` | 0.15 s | Soft settle back to rest |
| `idle` → `anticipation` | 0.1 s | Quick but not a snap |
| `anticipation` → `idle` | 0.2 s | Suspense fades out when the feature doesn't trigger |
| `idle` or `anticipation` → `win` | 0.1 s | Win should land almost instantly |
| `win` → `idle` | 0.2 s | |
| `idle` or `win` → `explosion` | 0.05 s | Burst should feel instant |
| `explosion` → anything | 0 s | Symbol is hidden; the game swaps or resets it |
| `idle` → `transition`, `transition` → `idle` | 0 s | Transition already starts and ends on the setup pose |
| `idle` or `win` → `big_in` | 0.1 s | |
| `big_in` → `big_loop` → `big_out` | 0 s | Poses already match |
| `idle` or `anticipation` → `fg_intro_in` | 0.1 s | |
| `fg_intro_in` → `fg_intro_loop` → `fg_intro_out` | 0 s | Poses already match |
| `big_out` or `fg_intro_out` → `idle` | 0 s | Both end on the setup pose |

Turbo-mode `*_fast` copies (0.5× duration) are off by default and can be turned on per project. A name map in the export preset can rename states if a project uses different names.

**Character state pack.** Slot games also have characters (mascots beside the reels, presenters in intros and big wins). They get their own set, from Darshan's standard list:

| Animation | Length | Loop | Shape |
|---|---|---|---|
| `idle_1` | 3.0 s | yes | Main idle: breathe, slight sway, blink |
| `idle_2` | 3.0 s | yes | Alternate idle with a different rhythm (weight shift, look around), so the character doesn't look mechanical over a long session |
| `win_1` | 1.5 s | no | Small reaction for normal wins: nod, fist pump, smile swap |
| `win_2` | 2.0 s | no | Bigger reaction for bigger wins: jump, arms up |
| `celebration` | 3.0 s | no | Full celebration for Big Win and feature wins: dance or cheer, FX |
| `random` | 2.0 s | no | One-off fidget played now and then during idle (yawn, spin a coin, wave), so idle doesn't repeat visibly |

Rules for the character pack:

- **One shared neutral pose.** Every character animation starts and ends on the setup (neutral) pose, and `idle_1`/`idle_2` loop on it. Any sequence the game picks (idle → random → idle → win_2 → celebration) then works without pops.
- **The game picks, not the skeleton.** Spine has no "random" or "which win" logic. Game code chooses `idle_1` or `idle_2`, when to play `random`, and which win reaction to use. The export preset documents a default: alternate idles every 2–3 loops, `random` every 15–30 s, `win_1` below the big-win threshold, `win_2` above it, `celebration` for Big Win and features.
- **Blinks and face swaps** use attachment keys on eye and mouth slots (e.g. `eyes_open`/`eyes_closed`), which needs those drawings in the PSD as separate layers.
- **Secondary motion is keyed**, since 3.7 has no physics: hair, tails and cloth follow with a delay curve generated by the template engine.
- **Rig class `character`:** `root → hips → torso → {head → {eyes, mouth, hair}, arm_l, arm_r} + legs` where the art has them, with 2-bone IK on limbs when both segments are separate layers. Meshes on torso, head and hair by default.

Character crossfades (defaults, in the export preset):

| From → to | Mix |
|---|---|
| `idle_1` ↔ `idle_2` | 0.3 s |
| idle → `random`, `random` → idle | 0.2 s |
| idle → `win_1` or `win_2` | 0.15 s |
| `win_1`/`win_2` → idle | 0.3 s |
| idle or `win_*` → `celebration` | 0.2 s |
| `celebration` → idle | 0.4 s |

**Assumptions to confirm:** the lengths above, that `celebration` plays once (not looping for the length of the big-win count-up), and that `random` is a single animation (not a pool of several).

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
- Matching runtime: the preview loads the same major.minor runtime as the export target (3.7 by default).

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
- **Runtime validation:** `tools/validate` loads every output with the 3.7 `spine-core` (plus 4.2/4.3 when those targets are on), applies every animation at 30 sample times, and fails on any exception or NaN. The 3.7 loader doesn't complain about a missing `time` and quietly makes NaN, so the NaN check matters.
- **Render tests (Playwright):** setup pose vs. first/last frame pixel diff (threshold ≤ 0.5% pixels), loop-seam diff, grid FPS smoke test.
- **Editor round-trip (manual/self-hosted job):** Spine CLI import → export → re-validate.

---

## 9. Milestones

Estimates assume one developer working with Claude, part-time on the AI parts. Each milestone ends with a demo in the browser and a tagged release.

### M0: Foundations (week 1)

**Deliverables**
- Repo scaffold (§3.3), `uv` setup, CI on GitHub Actions, lint/format.
- IR dataclasses + JSON schema v0.
- Vendored 3.7 runtime builds, pinned to a commit on the `3.7` branch.
- `tools/validate` (Node, 3.7 `spine-core`) and its self-test on Esoteric's 3.7 example data.
- Synthetic fixture generator, first 5 fixtures.

**Acceptance**
- CI runs green on a PR.
- The validator loads the Esoteric examples and **rejects** a deliberately broken JSON.

### M1: PSD → rigged symbol with idle + win (weeks 2–4) — *the first working prototype*

**Deliverables**
- PSD ingest with tags (§7.1).
- Rig rules for `low` and `high` classes (region attachments only).
- Template engine with `idle` and `win`.
- Spine 3.7 writer, legacy atlas writer, MaxRects packer.
- `ats build symbol.psd -o out/` → `symbol.json`, `symbol.atlas`, `symbol.png`, `manifest.json`.
- Web preview: single symbol, animation picker.

**Acceptance**
- 3 real symbols from the slot prototype + all synthetic fixtures: **100% load and play** in the 3.7 validator and the 3.7 spine-player, with no console errors.
- `idle` loop seam and `win` first/last-frame diffs pass the render test.
- Atlas fits one 2048² page; end-to-end build under 10 seconds per symbol on a laptop CPU.
- Darshan can drop one exported symbol into the slot prototype by hand and it plays.

### M2: Meshes, full state pack, budgets (weeks 5–7)

**Deliverables**
- Mesh and weights (§7.3) for parts that need to bend.
- `anticipation`, `explosion`, `transition`, `big_in/loop/out` and `fg_intro_in/loop/out` templates, with `burst`/`swap` events; `wild`/`scatter`/`bonus` rig classes with FX slots.
- Budget checker and report; `mobile-mid` profile.
- 5×3 grid preview with FPS counter.
- Optional Spine 3.7 editor round-trip.
- Optional Spine CLI step (`--spine-cli`).

**Acceptance**
- All 12 benchmark symbols (layered ones) build, validate on the 3.7 runtime, and pass the render tests.
- Auto-mesh under 5 seconds per part; meshes need only minor edits in the editor (Darshan's call on 3 samples).
- When run on a licensed machine, the Spine 3.7.94 CLI imports the JSON into a `.spine` project with no warnings.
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
- Export preset for the HTML5 slot prototype (3.7 runtime, PMA on, folder layout, state names and mixes), and a preview mode that uses the prototype's own renderer.
- Spine 4.2 and 4.3 writers behind `--spine 3.7|4.2|4.3`, ready for when the prototype upgrades.
- Blind review kit: ATS output vs. hand-made rigs, rated by animators.

**Acceptance** (the problem statement's validation criteria)
- 100% of exported projects open in Spine and play in the target runtime with no errors.
- Flat art → animatable rig under 30 minutes; layered PSD → full state pack under 5 minutes.
- A full 5×3 grid at 60 fps on a mid-range phone.
- At least 3 animators rate the output a "useful starting point" in blind review.

### M5: Character state pack (weeks 15–18)

**Deliverables**
- `character` rig class with limb IK, face slots and keyed secondary motion.
- Templates for `idle_1`, `idle_2`, `win_1`, `win_2`, `celebration`, `random`, with the character mix table and the game-side selection defaults in the export preset.
- Preview mode that runs the default selection logic (alternating idles, periodic `random`), so reviewers see the character as players would.

**Acceptance**
- 2 real slot characters (layered PSDs) build, validate on the 3.7 runtime, and play every animation with no console errors.
- Every character animation starts and ends on the neutral pose (render test), and any pair of animations mixes without a pop.
- Darshan rates both characters a "useful starting point" for a character animator.

### Later (not scheduled)

- Locomotion and turnaround rigs; physics for hair and cloth once the target is 4.2 or later.
- Spine 4.3 sliders for parametric state blending, after a move to 4.3.
- Form factors: Spine Editor bridge, agent skill, hosted web tool (see open questions).
- Learned upgrades where rules fall short: SpriteToMesh-style meshing, learned pivot prediction.

---

## 10. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Spine Runtimes license.** The runtimes (including the spine-player used in our preview) may only be integrated if each user of the integrating product holds their own Spine Editor license. The 3.7 branch carries the May 2019 version of this license, with the same condition | Certain (it's the license) | High for a public tool | Fine for internal use by licensed animators. For any public/hosted version: require users to confirm a Spine license, or render previews without Esoteric's runtime. **Get a written answer from Esoteric before any public release** |
| **Spine Editor license / pricing.** Editor costs $379 (Professional, current sale price) or Enterprise ($2,499 + $379/user) for businesses at ≥ $500k revenue. The purchase page no longer lists the cheaper Essential tier, which historically lacked meshes and weights | Certain | Medium | ATS itself needs no editor. Editor only for the optional CLI step and for animators who edit the output (they already own it) |
| **Spine 3.7 is old.** It is four minor versions behind, gets no runtime fixes, isn't on npm's scoped packages, and lacks physics, sequences and sliders | Certain | Medium | Vendor and pin the 3.7 runtime; keep templates to 3.7 features; IR + 4.x writers ready so the prototype can upgrade without redoing ATS. Ask Darshan whether an upgrade is planned |
| **Format drift** between 3.7, 4.2 and 4.3 (renamed keys, skins as array, absolute curves, unified `constraints`) | High | Medium | Version-neutral IR + one writer per version; validator runs Esoteric's own loader per version in CI; pin runtime versions |
| **Strict 3.7 atlas reader** fails on a missing or out-of-order field | Medium | High | Fixed-order writer, golden round-trip test against an atlas packed by Spine 3.7.94 |
| **Docs lag the format** (the official JSON page shows 3.8-era fields, matching neither 3.7 nor 4.x exactly) | Certain | Medium | Write to the loader source, not the docs page; validator is the source of truth |
| **Model licenses** change or are unclear (See-through weights unstated; SAM 3 custom license Meta can amend; FLUX dev noncommercial; spine-animation-ai noncommercial) | Medium | High | Approved-model list in `docs/licenses.md`, adapters to swap models, prefer Apache/MIT, clean-room: we read no code from spine-animation-ai |
| **AI segmentation quality on painterly slot art** (models are strongest on anime and flat design) | High | Medium | Layered PSD path works without AI; human-in-the-loop mask fixes; measure on the benchmark before investing more |
| **GPU cost/availability** for large models (Qwen-Image-Layered ~20B) | Medium | Medium | Small local models by default; big models optional and cloud-only |
| **Client IP** (art leaving the machine, provenance disputes) | Medium | High | Local-first, explicit cloud opt-in, no training on client art, provenance manifest |
| **Rule-based rigs look generic** | Medium | Medium | Parametric templates with sliders; animator review in M2 and M4; style presets per studio |
| **Performance numbers don't transfer from desktop preview to phones** | High | Medium | Budget numbers checked statically; device tests named in M2/M4 acceptance |
| **Artist backlash** against AI-touched assets | Medium | Medium | AI only in prep; every AI step logged and visible; the animator does all creative work |

---

## 11. Open questions

1. **Runtime details:** answered so far: Spine **3.7.91**, standard JSON + atlas/spritesheet export, premultiplied alpha on, reel clip masks ignored, default state names and mixes for now. Still open: which 3.7 renderer the prototype draws with (spine-ts WebGL/canvas, pixi-spine, Phaser; preview assumes spine-ts WebGL), and whether moving to 4.2 or 4.3 is planned.
2. **First user:** Darshan's own prototypes only, or outside Spine freelancers from M2? This decides how soon we need the license answer from Esoteric.
3. **Form factor after M4:** web tool, CLI in an existing pipeline, Spine Editor bridge, or agent skill?
4. **Model hosting:** is a local GPU available for M3, or should we plan on a cloud GPU (cost, IP terms)?
5. **Art style first:** painterly slot art (our real use case, weaker models) or anime-style (stronger models)? Plan assumes painterly slot art, with anime as a bonus.
6. **Spine license for CI:** can we run the optional Spine CLI step on a machine with Darshan's license, and is that allowed under the editor license for automated use? (**verify** with Esoteric.)
7. **Budget numbers:** which phones are the real targets, and are there studio-specific limits we should start from instead of our guesses?
8. **Repo visibility:** keep the repo private while client art is in `samples/`, or split private assets into a separate repo?

---

## 12. Immediate next steps

1. Confirm which 3.7 renderer the slot prototype draws with (open question 1). Until then the preview uses spine-ts WebGL 3.7.
2. Build M0: scaffold, IR schema, Node validator, synthetic fixtures.
3. Pick 3 real symbols from the slot prototype as the first M1 targets.

---

## Sources

- Spine: [Changelog](https://esotericsoftware.com/spine-changelog) · [Spine 4.3 released](https://en.esotericsoftware.com/blog/Spine-4.3-released) · [Runtimes 4.3 CHANGELOG](https://raw.githubusercontent.com/EsotericSoftware/spine-runtimes/4.3/CHANGELOG.md) · [JSON format](https://esotericsoftware.com/spine-json-format) · [Atlas format](https://en.esotericsoftware.com/spine-atlas-format) · [Command line interface](https://esotericsoftware.com/spine-command-line-interface) · [Versioning](https://en.esotericsoftware.com/spine-versioning) · [Forum: Spine 3.7.93 / launcher "Latest 3.7"](https://hi.esotericsoftware.com/forum/d/16509-spine-3793) · [Runtimes license](https://raw.githubusercontent.com/EsotericSoftware/spine-runtimes/master/LICENSE) · [Editor license](https://en.esotericsoftware.com/spine-editor-license) · [Purchase](https://esotericsoftware.com/spine-purchase)
- Loader source used as format ground truth: `spine-ts/core/src/SkeletonJson.ts` and `TextureAtlas.ts` on the [`3.7`](https://github.com/EsotericSoftware/spine-runtimes/tree/3.7) branch; `spine-ts/spine-core/src/SkeletonJson.ts` on the [`4.2`](https://github.com/EsotericSoftware/spine-runtimes/tree/4.2) and [`4.3`](https://github.com/EsotericSoftware/spine-runtimes/tree/4.3) branches
- npm: [@esotericsoftware/spine-player](https://www.npmjs.com/package/@esotericsoftware/spine-player) (dist-tags checked on the npm registry: `latest` 4.3.13, `v4.2-latest` 4.2.120)
- Models: [Qwen-Image-Layered](https://huggingface.co/Qwen/Qwen-Image-Layered) · [See-through](https://github.com/shitagaki-lab/see-through) · [LayerD weights](https://huggingface.co/cyberagent/layerd-birefnet) · [SAM 3 license summary](https://roboflow.com/model-licenses/segment-anything-3) · [SAM 3 repo](https://github.com/facebookresearch/sam3) · [big-lama](https://huggingface.co/smartywu/big-lama) · [BiRefNet](https://huggingface.co/ZhengPeng7/BiRefNet) · [SpriteToMesh](https://arxiv.org/abs/2602.21153)
- Related: [GenielabsOpenSource/spine-animation-ai](https://github.com/GenielabsOpenSource/spine-animation-ai) (noncommercial; not used)
