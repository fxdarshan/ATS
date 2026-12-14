# Edge Cases: ATS (Art-to-Spine)

*Draft v4, 14 Dec 2026: updated with Darshan's answers (standard JSON + atlas export, premultiplied alpha on, clip masks ignored) and his standard animation sets. Symbols: `idle`, `anticipation`, `win`, `explosion`, `transition`, `big_in/loop/out`, `fg_intro_in/loop/out`. Characters: `idle_1`, `idle_2`, `win_1`, `win_2`, `celebration`, `random`. Built from [`problem_statement-ATS.md`](problem_statement-ATS.md) and [`implementation-plan-ATS.md`](implementation-plan-ATS.md) (v5, Spine 3.7.91 target). It lists the inputs and situations that are most likely to break the pipeline or produce a rig an animator would reject, and says what ATS should do in each case.*

---

## How to read this

Each case has:

- **ID**: stage prefix + number (e.g. `PSD-03`). Tests and issues reference these IDs.
- **Expected behaviour**: what ATS does. There are four standard responses:
  - **Handle:** ATS fixes or works around it automatically and notes it in the build report.
  - **Warn:** the build succeeds, with a warning in `budget.md` / the UI.
  - **Ask:** the UI stops and asks the artist to choose (flat-art and review flows only; the CLI falls back to the default and warns).
  - **Fail:** the build stops with a clear message that names the layer, part or field.
- **Test**: the fixture or check that proves it. Synthetic fixtures live in `tests/fixtures/` (plan §8).
- **Pri** (priority):
  - **P0:** must be handled by M1 (PSD → idle + win, 3.7 output).
  - **P1:** by M2–M3 (meshes, full state pack, budgets, AI prep).
  - **P2:** later, or only if it shows up in real art.

The rule behind every choice: **never emit a file that loads with errors or looks wrong without saying so.** A loud failure is better than a quiet bad rig (problem statement, design constraint 1 and the "100% open with no errors" criterion).

---

## 1. Runtime renderer and premultiplied alpha

The slot prototype runs Spine **3.7.91**, takes the **standard Spine export** (skeleton JSON + atlas + PNG spritesheet), and uses **premultiplied alpha (PMA)**. Those are settled. Which 3.7 renderer draws it is still open, so the renderer cases stay, with spine-ts WebGL as the default.

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| RT-01 | **Renderer is spine-ts WebGL 3.7** | Default preset. Supports meshes, all blend modes and two-color tint | Preview uses the same vendored `spine-webgl.js`; render tests run on it | P0 |
| RT-02 | **Renderer is spine-ts Canvas 3.7** | The canvas renderer draws meshes only with its triangle-rendering option and has limited tint/blend support (**verify** on the 3.7 branch). Preset `canvas`: prefer region attachments, **Warn** on any mesh, two-color tint, or non-normal blend mode | Fixture with mesh + additive slot built under the `canvas` preset produces the expected warnings | P0 |
| RT-03 | **Renderer is pixi-spine** (a third-party runtime that wraps spine-ts) | Preset `pixi`: pin the pixi-spine release that reads 3.7 data (**verify** which; pixi-spine's 1.x/2.x lines map to different Pixi and Spine versions). Check that multiply/screen blend modes and two-color ("tint black") render as in the editor; **Warn** where they don't | Load each benchmark symbol in a Pixi test page with the pinned version; screenshot diff vs. spine-webgl | P1 |
| RT-04 | **Renderer is Phaser's Spine plugin** | Preset `phaser`: confirm the plugin's bundled runtime is 3.7, not 3.8 (Phaser bumped it across releases, **verify**). **Fail** the preset if the plugin is 3.8+, because 3.7 data won't load | Version probe in the test page | P2 |
| RT-05 | **PMA on (confirmed default)**: art must look right premultiplied | The packer premultiplies every PNG page; the preview player runs with `premultipliedAlpha: true`. Getting this wrong shows dark or missing soft edges and weak glows | Render test: a soft-edged gradient disc on white and on black backgrounds, compared to the source PSD | P0 |
| RT-06 | **A PMA page loaded as straight alpha** (wrong renderer setting in a game, or someone re-saves the PNG in an image editor that un-premultiplies it) | Bright or dark halos, additive glows blow out. The export README states "PMA: on" next to the files; a straight-alpha preset (with color bleeding) exists for other projects but isn't used here | Same disc test with the renderer's PMA flag off shows the halo, so the test can catch a misconfigured preview | P2 |
| RT-07 | **PMA isn't recorded in the 3.7 atlas** (the format has no `pma` line) | ATS writes `"pma": true` into `manifest.json` and the export README, so anyone loading the files knows to turn PMA on | Manifest field test | P0 |
| RT-08 | **Additive slots under PMA** | In Spine, additive with PMA works by the runtime's blend setup; slot alpha must fade additive glows. Check that alpha-keyed glows fade out (not pop) in both PMA modes | `win` glow fade-out frames compared in both modes | P1 |
| RT-09 | Renderer uses **mipmaps** / non-linear filtering | Mipmapped atlases bleed between regions at small sizes. Padding grows to 4 px when the preset turns mipmaps on; **Warn** on non-power-of-two pages | Packer unit test for padding by preset | P2 |
| RT-10 | **High-DPI screens** (devicePixelRatio 2–3) | Symbols look soft if art was exported at 1×. The build report shows the source-to-display scale; **Warn** if a symbol is shown above 1:1 at the target DPR | Report test with a 2× display setting | P2 |
| RT-11 | **WebGL context loss** on mobile (tab switch, memory pressure) | Out of ATS's control, but the preview recovers (the 3.7 runtime restores textures on context restore) so testers don't mistake it for a bad export | Manual check in the device test notes | P2 |

---

## 2. PSD input and ingest (stage 1)

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| PSD-01 | **Single flattened layer** | Treat as a `low` symbol with one region attachment and offer the flat-art path (stage 1b) for splitting | Fixture `flat_single_layer.psd` | P0 |
| PSD-02 | **Hidden layers** | Skipped by default (artists hide alternates and guides). `[skin]` groups keep hidden layers as skin variants. Report lists what was skipped | Fixture with hidden guide layer | P0 |
| PSD-03 | **Duplicate layer names** | Spine slot and attachment names must be unique. Append `_2`, `_3` and **Warn**, naming both layers | Fixture with two `shine` layers | P0 |
| PSD-04 | Names with **`/`, `\`, `:`, spaces, emoji, non-Latin text** | `/` in a Spine attachment path means a folder. Sanitize to `[a-z0-9_-]`, keep the original name in the IR, and map it 1:1 to the image file name. Keep case-only differences distinct (`Gem` vs `gem` clash on Windows and macOS file systems) | Fixture with `Crown/Gold`, `星`, `Gem` + `gem` | P0 |
| PSD-05 | **Text layers** | Rasterize from the PSD's stored preview pixels; **Warn** if the font is missing and the preview can't be trusted | Fixture with a text layer | P0 |
| PSD-06 | **Smart objects** | Use the rendered pixels; **Warn** that edits to the source won't flow through | Fixture with an embedded smart object | P1 |
| PSD-07 | **Layer effects** (outer glow, drop shadow, stroke) | psd-tools may not render effects. Default: rasterize effects into the layer if the PSD stores them, else **Warn** "effect not baked: bake in Photoshop or tag `[fx]`". Glow/shadow effects are the most common case on slot symbols | Fixture with an outer glow effect | P0 |
| PSD-08 | **Adjustment layers** (curves, hue/sat) affecting layers below | Can't be applied per part without changing the look. **Warn**, and offer to bake them into the affected layers | Fixture with a hue/sat adjustment | P1 |
| PSD-09 | **Clipping masks** (layer clipped to the one below) | Merge the clipped layer into its base before making a part (it's a shading layer, not a separate part) | Fixture: shading clipped to body | P0 |
| PSD-10 | **Layer masks** and vector masks | Apply the mask to the layer's alpha | Fixture with a soft layer mask | P0 |
| PSD-11 | **Unsupported blend modes** (overlay, soft light, color dodge…) | Spine 3.7 slots support only normal, additive, multiply and screen. Map Linear Dodge → additive; for others **Warn** and fall back to normal, showing a before/after thumbnail | Fixture with an overlay layer | P0 |
| PSD-12 | **Group blend mode "pass through"** vs a set group blend | Pass-through: use each child's own mode. Set group mode: **Warn**, since Spine can't blend a group | Fixture with both | P1 |
| PSD-13 | **Layer opacity and fill opacity** | Layer opacity → slot color alpha in the setup pose. Fill opacity (affects only pixels, not effects) gets baked into pixels | Fixture with 50% opacity layer | P0 |
| PSD-14 | **Layer pixels outside the canvas** (negative offsets, partly off-canvas) | Keep the full layer; the skeleton bounds grow. **Warn** if a part is more than 25% off canvas (probably an artist mistake) | Fixture with an off-canvas sparkle | P0 |
| PSD-15 | **Empty or fully transparent layer** | Skip with a note. Never write a 0×0 region | Fixture with an empty layer | P0 |
| PSD-16 | **Nearly invisible pixels** (alpha 1–3 "dust" from soft brushes) | Alpha threshold before trimming (default 4/255), so trims and hulls aren't inflated by noise | Fixture with a soft brush halo | P0 |
| PSD-17 | **16-bit or 32-bit per channel** | Convert to 8-bit with dithering off; **Warn** | 16-bit fixture | P1 |
| PSD-18 | **CMYK, Lab, grayscale, indexed** color modes | Convert to sRGB using the embedded profile; **Warn** that colors may shift; **Fail** if no profile and CMYK (too risky to guess) | One fixture per mode | P1 |
| PSD-19 | **Embedded color profile is not sRGB** (Display P3, Adobe RGB) | Convert to sRGB; **Warn** | P3 fixture | P1 |
| PSD-20 | **PSB** (large document format) or canvas > 8k px | psd-tools reads PSB; downscale per the target scale and **Warn** if any part exceeds the max atlas page | 10k px fixture | P2 |
| PSD-21 | **Artboards** | Treat each artboard as a separate symbol, or **Ask** | Fixture with two artboards | P2 |
| PSD-22 | **Art drawn at 2× or 4×** of the game's size | `--scale` option; region/mesh sizes and bone positions scale together. Default scale read from the export preset | Same symbol built at 1× and 0.5×, compared | P0 |
| PSD-23 | **Odd pixel sizes** and centers on half pixels | Snap pivots and region positions to whole pixels at the target scale, to avoid blurry static frames | Unit test on positions | P0 |
| PSD-24 | **Spine PhotoshopToSpine tags** used incorrectly or unknown tags | Known tags behave like Esoteric's script. Unknown bracket tags: **Warn** and ignore. Conflicting tags (`[ignore]` + `[mesh]`): **Fail** with the layer name | Fixture with typos like `[mehs]` | P1 |
| PSD-25 | **Too many layers** (painterly symbols with 50+ paint layers) | Group-level parts: by default each top-level group becomes one part; **Warn** above 20 parts with a merge suggestion | 60-layer fixture | P1 |
| PSD-26 | **Corrupt or truncated PSD** | **Fail** with a clear message; never partial output | Truncated file fixture | P0 |

---

## 3. Flat art and AI prep (stage 1b)

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| AI-01 | **Art on a solid or busy background** (common with AI art) | BiRefNet matte first; show the matte for approval; **Ask** if the matte confidence is low | Benchmark flat symbols with backgrounds | P1 |
| AI-02 | **Symbol already has its frame/tile baked in** (rounded square behind it) | Offer "frame as separate part" or "keep frame"; never silently cut it | Fixture with a framed symbol | P1 |
| AI-03 | **Glows, sparkles and soft shadows** in flat art | Mattes often cut soft glows. Segment the glow as its own `[fx]` part with additive blend, or drop it and re-create it with the template glow. **Ask** | Flat symbol with outer glow | P1 |
| AI-04 | **Model splits one object into many parts** (over-segmentation), or merges two parts | Review UI: merge/split tools; the rig only runs after approval | Manual review step timed in M3 | P1 |
| AI-05 | **Left/right mix-up** for paired parts (arms, wings) | Name parts by position (`wing_l` is the one on the image's left), never by model labels alone | Unit test on naming | P1 |
| AI-06 | **Inpainting invents detail** (wrong texture, extra fingers, text artifacts) in hidden areas | Inpaint only within the overlap margin needed for joint rotation, not the full hidden area. Show inpainted pixels highlighted; artist can redraw. Provenance marks those pixels as AI-made | Highlight overlay present in the review UI | P1 |
| AI-07 | **Nothing to inpaint** (parts don't overlap) | Skip inpainting; no model call | Fixture with separated parts | P1 |
| AI-08 | **Painterly slot art** where models do worse than on anime | Default to click-segmentation (SAM 2) over full auto layer decomposition; measure on the benchmark | Benchmark comparison in M3 | P1 |
| AI-09 | **Text or logos in the art** (WILD, SCATTER, BONUS) | Detect as one part (`text`), never split per letter unless asked; don't inpaint over text | Wild symbol fixture | P1 |
| AI-10 | **Pixel art or very small symbols** (≤ 64 px) | Models resample and blur. Use nearest-neighbour throughout, disable inpainting, **Warn** that the AI path is a poor fit | 48 px fixture | P2 |
| AI-11 | **Very large input** (8k) | Downscale for the model, upscale masks back to full resolution, so parts keep full detail | 8k fixture | P2 |
| AI-12 | **GPU not available** or out of memory | Fall back to CPU models (BiRefNet, LaMa) with a time estimate; the large models (Qwen-Image-Layered) are unavailable, not silently skipped | Run the M3 path with `CUDA_VISIBLE_DEVICES=""` | P1 |
| AI-13 | **Model weights missing / download blocked / license list changed** | **Fail** with the model name and the approved-models list; never fall back to an unapproved model | Remove weights in a test env | P1 |
| AI-14 | **Non-deterministic output** across GPUs or library versions | Fixed seeds, model version + weight hash in the manifest; golden AI tests compare masks with an IoU threshold, not byte equality | GPU CI job | P1 |
| AI-15 | **Cloud model selected with client art** | Explicit opt-in per project, shown on every run; off by default | UI and CLI flag test | P1 |

---

## 4. Auto-rig (stage 2)

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| RIG-01 | **Symbol class unknown** (no tag, odd art) | Guess from part count and names (1–3 parts → `low`, text part → `wild`); show the guess; `[class:…]` overrides | Classifier unit tests on fixtures | P0 |
| RIG-02 | **Parts don't overlap at all** (floating gem pieces) | No joints. Parent each part to `symbol`; pivots at part centres | Fixture with floating parts | P0 |
| RIG-03 | **Part overlaps several others** (a body touching head, arms and prop) | Parent by the largest overlap with the biggest part; **Warn** if the choice is close (ratio < 1.2) | Fixture with ambiguous overlaps | P1 |
| RIG-04 | **Overlap cycles** (A over B over C over A) | Hierarchy is built as a tree from the largest part down, so cycles can't happen; tested anyway | Cycle fixture | P1 |
| RIG-05 | **Pivot lands in a transparent area** (crescent or ring shapes) | Snap to the nearest opaque point on the part's medial axis | Ring-shaped part fixture | P1 |
| RIG-06 | **Symbol is very wide or very tall** (2:1 banners, tall totems) | Squash/bounce pivot at the bottom centre still, but template amplitudes scale by the shorter side so motion doesn't look extreme | Wide and tall fixtures | P0 |
| RIG-07 | **Artist-placed `[pivot]` layer conflicts with the auto pivot** | Human wins, always | Fixture with a pivot layer | P0 |
| RIG-08 | **Too many bones** for the budget | Merge leaf bones of static parts into their parent; **Warn** above the budget, **Fail** above 2× unless overridden | Budget fixture | P1 |
| RIG-09 | **Reflected parts** (mirrored layer with negative scale in the PSD) | Store as a negative-scale region, which 3.7 supports; check its bone uses `transform: normal` | Mirrored-wing fixture | P2 |
| RIG-10 | **Bone names collide with slot names** | Allowed in Spine, but confusing; suffix bones with `_bone` only when a name is ambiguous in the editor | Unit test | P2 |

---

## 5. Mesh and weights (stage 3)

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| MESH-01 | **Part with holes** (letter O, A, rings, chains) | A Spine mesh has one outer hull. Triangulate around holes with interior edges and drop triangles inside the hole, so no wasted fill | Letter-O fixture: no triangle centroid inside the hole | P1 |
| MESH-02 | **Several disconnected islands in one layer** (sparkles, scattered coins) | One hull can't cover them. Split into separate attachments, or keep as a region; never one hull around all of them (huge transparent fill) | Sparkle-scatter fixture | P1 |
| MESH-03 | **Very thin parts** (1–4 px lines, whiskers, chains) | Delaunay makes slivers. Min hull width check; below it keep a region attachment or a strip mesh along the bone; **Warn** | Thin-line fixture: no triangle with area below the threshold | P1 |
| MESH-04 | **Concave shapes that self-intersect after simplification** | Validate the simplified polygon with Shapely; if invalid, back off the simplification until valid | Star / spiky fixture | P1 |
| MESH-05 | **Hull edge lost by Delaunay** (concave corners) | Insert points along the edge until every hull edge exists in the triangulation (plan §7.3 step 4) | Unit test on concave L-shape | P1 |
| MESH-06 | **Soft edges clipped by the hull** | Dilate the alpha mask (default 2 px) before taking the contour; render test compares edges | Soft-edge fixture | P1 |
| MESH-07 | **Vertex count over budget** for a large part | Reduce interior density first, then hull points; **Warn** with the before/after count | Large-part fixture | P1 |
| MESH-08 | **Vertex equidistant from two bones** (weight ties) | Deterministic tie-break by bone order, so builds are reproducible | Unit test | P1 |
| MESH-09 | **Weights don't sum to 1** after pruning | Renormalize; assert sum = 1 ± 1e-6 for every vertex | Property test on all fixtures | P1 |
| MESH-10 | **More than 4 influences** wanted | Cap at the profile limit (default 2), drop the smallest | Unit test | P1 |
| MESH-11 | **Setup pose drift**: the weighted mesh doesn't match the source pixels at rest | Bind positions computed from the exact setup world transforms; render test at t = 0 against the PSD within resampling tolerance | Render test on every meshed fixture | P1 |
| MESH-12 | **Bone order changes after a human edit** | Weighted vertices store bone *indices*. Writer rebuilds indices from the final bone list every time; never cached | Reorder test: swap two bones, rebuild, render unchanged | P1 |
| MESH-13 | **Mesh on a part whose bone never moves** | Wasted vertices. Default: only mesh parts that a template deforms; **Warn** on static meshes | Budget report check | P2 |
| MESH-14 | **Part rotated in the atlas** | Plan keeps rotation off; if turned on later, UVs must follow the 3.7 rule (`rotate: true` = 90°; 3.7 reads only `true`/`false`, not degrees) | Atlas unit test if rotation is enabled | P2 |

---

## 6. State-pack animations (stage 4)

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| ANIM-01 | **Loop doesn't close** (`idle`, `anticipation`, `big_loop`, `fg_intro_loop`) | Engine forces the last key to equal the first and matches tangents; render test diffs t = 0 vs t = duration | Loop-seam render test | P0 |
| ANIM-02 | **Win doesn't end on the setup pose**, so the symbol pops when swapped back to the static reel image | `ends_at_setup_pose` rule on `win`, `transition`, `big_out`, `fg_intro_out`; render test diffs first/last frames vs the setup pose | First/last frame test | P0 |
| ANIM-03 | **Residue between animations**: a bone or slot keyed in `win` but not in `idle` can keep its last `win` value when the game switches back, depending on mix settings and whether the game calls `setToSetupPose` (**verify** the exact 3.7 AnimationState behaviour) | Every animation in a pack keys the **union** of bones/slots used by the pack at t = 0 (and at the end for non-loops), set to setup values where it doesn't otherwise animate them. This trades against "no hidden keys", so these keys are marked in the IR as `reset` keys and shown faded in the UI | Runtime test: play `win` → `idle` with and without mix; pose must equal idle's | P0 |
| ANIM-04 | **Mixing (crossfade) between states** in the prototype | Mix durations aren't stored in the skeleton; game code sets them. ATS uses the default mix table from plan §7.4 (e.g. `anticipation`→`idle` 0.2 s, `win`→`idle` 0.2 s, `explosion`→anything 0 s), writes it to the export preset, and the preview plays with the same values | Preview applies preset mixes | P1 |
| ANIM-05 | **Rotation over 180° between keys** (spins) | The 3.7 rotate timeline takes the shortest way between key angles, so a 360° spin needs intermediate keys every ≤ 179°. Engine inserts them | Unit test: 360° spin produces ≥ 3 keys | P1 |
| ANIM-06 | **Overshoot leaves the reel cell** (win punch scales the symbol past its cell; glow bigger than the cell) | **Allowed.** Reel clip masks are out of scope (Darshan's call), so there's no overflow limit and no warning. The budget report lists the max animated bounds for information only | Bounds listed in the report | P2 |
| ANIM-07 | **Extreme slider values** (`tempo` near 0, `punch` negative, huge `wobble_deg`) | Parameters have ranges in the template schema; values are clamped and the UI shows the clamp | Schema test | P1 |
| ANIM-08 | **Turbo copies too short** to read, if a project turns on `*_fast` (e.g. `explosion_fast` under 0.2 s) | Minimum durations per animation; **Warn** when time-scaling hits them | Unit test | P2 |
| ANIM-09 | **Keys between editor frames** (e.g. 0.2333 s at 30 fps) | Snap key times to the skeleton's `fps` (default 30) so animators editing in Spine don't see off-frame keys | Unit test: all key times are multiples of 1/fps | P0 |
| ANIM-10 | **3.7 curve limits**: one easing curve per key, shared by x and y | Templates can't ease x and y differently on the same key. If a recipe asks for it, split it onto two bones (e.g. `squash` for y) or **Fail** at template validation | Template validation test | P0 |
| ANIM-11 | **In/loop/out chain mismatch** for `big_*` and `fg_intro_*` (in's last pose ≠ loop's first pose ≠ out's first pose) | Engine derives loop and out start poses from in's last pose | Chain render test on both chains | P1 |
| ANIM-15 | **Symbol stays invisible after `explosion`** because the game reuses the skeleton without resetting it | Every other animation's reset keys restore slot alpha and bone pose at t = 0, so playing `idle` brings it back. Export README tells game code to listen for the `burst` event | Runtime test: `explosion` → `idle` with 0 s mix; symbol fully visible at frame 0 | P0 |
| ANIM-16 | **`transition` swap timing** doesn't line up with the game's symbol change | Fires a `swap` event at the white-flash peak; the flash fully covers the symbol for at least 2 frames, so the swap is hidden whatever the frame timing | Render test: symbol pixels hidden at the event frame | P1 |
| ANIM-17 | **`anticipation` interrupted** mid-loop by `win`, `idle` or `fg_intro_in` | Anticipation starts on the setup pose and keeps its motion small, so a 0.1–0.2 s mix out from any frame looks clean | Preview test: cut out of anticipation at 10 random times | P1 |
| ANIM-18 | **Assumed meanings are wrong** ("big" is an oversized 2×2/3×3 symbol, not Big Win; FG intro is a separate logo, not the trigger symbol) | Templates are data, so changing them doesn't touch the pipeline. Listed as open questions until Darshan confirms | — | P1 |
| ANIM-12 | **Animation with no keys** (static symbol, `[static]` everywhere) | Still emit each pack animation with the reset keys (ANIM-03), so the game can call any state name safely | Fixture with all-static parts | P0 |
| ANIM-13 | **Event timing** for sound and game logic (`win_peak`, `burst`, `swap`) | Optional events at template-defined times; names configurable per project; times snap to fps | Unit test | P2 |
| ANIM-14 | **Exact animation name spelling** differs from the game code (`Win` vs `win`, `bigwin_in` vs `big_in`, `FG_intro` vs `fg_intro_in`) | Default names follow Darshan's set: `idle`, `anticipation`, `win`, `explosion`, `transition`, `big_in`, `big_loop`, `big_out`, `fg_intro_in`, `fg_intro_loop`, `fg_intro_out`. A name map in the export preset handles other spellings; **Fail** export if a mapped name is missing | Preset test | P1 |

---

## 6b. Character state pack (M5)

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| CHAR-01 | **Idle switch pops** (`idle_1` → `idle_2` mid-loop, out of phase) | Both idles loop on the neutral pose and keep motion small near it; 0.3 s mix. Game switches at loop end by default (documented) | Preview: switch at 10 random times, no visible pop | P1 |
| CHAR-02 | **`random` interrupts or is interrupted** (a win arrives during `random`) | `random` starts and ends neutral; any → `win_*` mix is 0.15 s; reset keys clear props it brought out (coin, hat) | Runtime test: cut `random` at its peak into `win_1` | P1 |
| CHAR-03 | **Same `random` every time** looks repetitive | Out of ATS's control (game logic), but the preset recommends a 15–30 s random interval; if Darshan wants a pool (`random_1..n`) the template supports it | — | P2 |
| CHAR-04 | **Blink or mouth layers missing** in the PSD | No blink keys; **Warn** "no eyes_closed layer, idle won't blink". Never invent a drawing | Fixture without closed eyes | P1 |
| CHAR-05 | **Limb drawn as one layer** (whole arm, no forearm) | No IK; single bone with a mesh bend instead; **Warn** that bends will look rubbery | Fixture with one-piece arm | P1 |
| CHAR-06 | **Hidden joints** (elbow under sleeve, neck under collar) | Overlap-margin inpainting (AI-06) or **Ask** the artist to paint under the joint | Fixture with sleeve over elbow | P1 |
| CHAR-07 | **Character much larger than a symbol** (half-screen presenter) | May need 2 atlas pages or a downscale; budget profile has separate character limits (more bones and vertices, one character on screen) | Large character fixture | P1 |
| CHAR-08 | **Secondary motion without physics** (3.7) looks stiff | Engine adds delayed follow-through keys on hair and tail chains; strength is a template slider | Visual review | P2 |
| CHAR-09 | **`celebration` length doesn't match the big-win count-up** in game | Plays once by default; if the count-up is longer, the game returns to `idle_2` or loops `celebration` (needs a loop-safe version). Listed as an open question | — | P1 |
| CHAR-10 | **Character faces the wrong way** for its screen position | Mirror via negative root scaleX in game code; ATS checks the rig survives a flip (no stray `transform` modes on bones) | Runtime test with scaleX = -1 | P2 |

## 7. Spine 3.7 JSON writer

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| JSON-01 | **Missing `time` on a key** | The 3.7 loader doesn't default `time`, and a missing one becomes NaN without an error. Writer always writes `time`, including 0 | Schema check + validator NaN scan | P0 |
| JSON-02 | **Floats: NaN, Infinity, -0, locale commas** | Reject NaN/Infinity before writing (**Fail**, naming the field); write `0` for -0; always write `.` decimals regardless of system locale | Unit tests incl. a run under a `de_DE` locale | P0 |
| JSON-03 | **Float noise** (0.30000000000000004) and huge files | Round positions to 2 decimals, angles to 2, scales and weights to 4; stable key order so diffs are readable | Golden files | P0 |
| JSON-04 | **Writing 4.x shapes by mistake** (`inherit`, skins as array, `value` instead of `angle`, `rgba` timelines, absolute curves) | Writers are per version and covered by golden files; the 3.7 validator must load and sample every animation | Validator in CI | P0 |
| JSON-05 | **Bones out of order** (child before parent) | Topological sort; assert in the writer | Unit test with shuffled IR | P0 |
| JSON-06 | **Slot draw order** differs from PSD order | Slots array order = setup draw order = PSD order (bottom first). Golden test on a 10-layer fixture | Golden file | P0 |
| JSON-07 | **Attachment name vs. atlas region name mismatch** (case, folders, sanitizing) | Single name source in the IR feeds both writers; validator resolves every attachment against the atlas | Validator check: every attachment path exists in the atlas | P0 |
| JSON-08 | **Color strings** wrong length or case | Always 8-char lowercase `rrggbbaa` for `color`, 6-char for `dark` | Unit test | P0 |
| JSON-09 | **`images` path** missing or absolute | Write a relative `images` path so the Spine editor finds the PNGs on import; never an absolute path from the build machine | Golden file | P0 |
| JSON-10 | **`hash` field** | Stable hash of the content, so identical inputs give byte-identical outputs (deterministic builds) | Build twice, compare bytes | P1 |
| JSON-11 | **Very small or very large numbers** from scale (`--scale 0.01`) | **Warn** if any region is under 2 px or over the page size after scaling | Scale-extreme fixture | P1 |

---

## 8. Atlas and textures

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| ATL-01 | **3.7 reader is strict and positional** | Write fields in the exact legacy order (page: blank line, name, `size`, `format`, `filter`, `repeat`; region: `rotate`, `xy`, `size`, [`split`, [`pad`]], `orig`, `offset`, `index`). Any reordering silently corrupts regions | Golden round-trip against an atlas packed by Spine 3.7.94 | P0 |
| ATL-02 | **One part bigger than the max page** (2048) | Downscale that part and **Warn**, or **Fail** if `--no-downscale`; never write a page over the limit | 3000 px part fixture | P0 |
| ATL-03 | **Parts don't fit on one page** | Second page, with a **Warn** (extra texture bind and draw call per symbol) | Many-parts fixture | P1 |
| ATL-04 | **Texture bleeding** between neighbouring regions under linear filtering or scaling | 2 px padding (4 px with mipmaps) and edge extrusion | Render test at 0.5× scale | P0 |
| ATL-05 | **Whitespace stripping** changes region size | `orig` and `offset` written correctly so the attachment stays in place; render test vs. unstripped | Strip on/off comparison | P0 |
| ATL-06 | **Identical images** in several layers (repeated sparkles) | Deduplicate by content hash; several attachments point to one region | Fixture with duplicated sparkles | P1 |
| ATL-07 | **Shared atlas across a symbol set** and name clashes between symbols | Prefix region names with the symbol id in shared mode | Shared-atlas test with two symbols both having `body` | P1 |
| ATL-08 | **Device max texture size** below 2048 (very old phones) | Budget profile carries the limit; **Warn** if pages exceed it | Profile test | P2 |
| ATL-09 | **PNG file names** collide on case-insensitive file systems | Lowercase page names; check for clashes | Unit test | P0 |
| ATL-10 | **Texture memory** over budget for a full set | Report per page (w × h × 4 bytes, ×1.33 with mipmaps) and total for the symbol set | Budget report test | P1 |

---

## 9. Budgets and performance

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| BUD-01 | **One symbol is fine, the 5×3 grid isn't** | Grid totals computed separately (plan §7.5); fail on grid errors too | Budget test with 15 of the heaviest symbol | P1 |
| BUD-02 | **Mixed grid**: every visible symbol plays `win` at the same time | Worst case = all 15 cells running the heaviest animation; that's what the grid preview and the budget use | Grid preview preset "all win" | P1 |
| BUD-03 | **Blend-mode switches break batching** (normal → additive → normal in draw order) | Count breaks per symbol and grid; suggest moving additive slots to the top of the draw order when it doesn't change the look | Draw-order fixture | P1 |
| BUD-04 | **Clipping attachments** (expensive in 3.7) | ATS never creates them, and reel clip masks are out of scope. If an artist tags one, **Warn** about cost | Fixture with a clipping layer tag | P2 |
| BUD-05 | **Desktop preview is smooth, the phone isn't** | Static budgets are the gate; device runs (named phones) are the proof, as in the plan's M2/M4 acceptance | Device test notes | P1 |
| BUD-06 | **Budget numbers are guesses** | Profiles are files; the report names the profile and version used | Report test | P1 |

---

## 10. Review UI, overrides and re-runs

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| UI-01 | **Artist edits the PSD after making overrides** (renamed or deleted layers) | Overrides are keyed by a stable part id (layer id + name); orphaned overrides are listed and kept, not silently dropped | Rename-a-layer test | P1 |
| UI-02 | **Artist edits the output in Spine** and then re-runs ATS | ATS doesn't merge back from Spine (non-goal). The UI warns that re-export overwrites `out/` and offers a new versioned folder | Re-run test checks the warning | P1 |
| UI-03 | **Two builds write the same output folder** at once | Build to a temp folder, then swap in atomically; lock file per output folder | Concurrency test | P2 |
| UI-04 | **Build fails halfway** | No partial output; previous output stays intact | Kill-mid-build test | P0 |
| UI-05 | **Preview runtime differs from the prototype's renderer** | Preview shows its runtime and PMA mode on screen; M4 adds the prototype's own renderer | UI check | P1 |

---

## 11. Spine editor round-trip

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| ED-01 | **Animator opens the JSON in Spine 4.x** and saves the project | The project now can't be opened in 3.7 (newer editors save newer projects). Docs tell animators to export JSON with `Version: 3.7` from 4.x, or work in 3.7.94 | Documented in the export README | P0 |
| ED-02 | **Exporting 3.7 data from a 4.x editor drops features** (physics, sliders added by the animator) | Out of ATS's control; the validator can be run on the animator's re-export to catch it before it reaches the game | `ats check file.json` on any JSON | P1 |
| ED-03 | **Nonessential data missing** (`edges`, mesh `width/height`, `images`) | Always write nonessential data so the editor shows meshes and finds images | Golden file | P1 |
| ED-04 | **CLI flags differ in 3.7** from the current docs | The optional `--spine-cli` step checks the editor version and **Fails** with a clear message if a flag isn't supported | Self-hosted CLI job | P2 |

---

## 12. Licensing, provenance and IP

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| LIC-01 | **Someone without a Spine Editor license** uses the ATS preview (which embeds the Spine Runtimes) | Allowed only for licensed users under the runtime license. Internal use only until Esoteric confirms otherwise; the UI shows a notice | Notice present | P0 |
| LIC-02 | **Client art committed to the repo** | `samples/private/` is git-ignored; CI fails if a file in it is tracked | CI check | P0 |
| LIC-03 | **Input art is AI-generated** with unclear rights | Provenance records "input: AI-generated, tool unknown" when declared; ATS doesn't judge rights but keeps the record | Manifest field test | P1 |
| LIC-04 | **A model's license changes** (SAM 3's license can be amended by Meta; See-through weights unclear) | Approved-model list with the license version checked and a date; CI fails if an adapter for an unapproved model is enabled | License-list test | P1 |
| LIC-05 | **Telemetry or logs contain art** | Logs store hashes and file names only, never pixels | Log scan test | P1 |

---

## 13. Environment and operations

| ID | Edge case | Expected behaviour | Test | Pri |
|---|---|---|---|---|
| OPS-01 | **Windows paths**, spaces, long paths, non-ASCII folder names | `pathlib` everywhere; CI runs on Windows and Linux | Windows CI job | P1 |
| OPS-02 | **Same input, different machine → different output** | Deterministic rule stages (sorted iteration, fixed rounding, no time in output except the manifest) | Byte-compare builds on two OSes | P1 |
| OPS-03 | **Batch of a whole symbol set** where one symbol fails | Others still build; summary lists the failure; exit code is non-zero | Batch test with one corrupt PSD | P1 |
| OPS-04 | **Vendored 3.7 runtime drifts** (someone updates it) | Pinned commit hash and checksum checked in CI | Checksum test | P0 |

---

## 14. What M1 must cover

The **P0** cases define M1's done-ness alongside the plan's acceptance criteria. In short, M1 is not done until:

1. PMA output is correct and recorded (RT-05, RT-07), on the spine-ts WebGL 3.7 runtime, with the canvas preset warning correctly (RT-01, RT-02).
2. The common PSD features slot artists use are handled or warned: effects, clipping masks, masks, opacity, unsupported blends, duplicate and unsafe names, empty layers, off-canvas pixels, scale (PSD-01 to PSD-16, PSD-22, PSD-23, PSD-26).
3. The animation rules hold: loops close, wins end on the setup pose, no residue between states, symbols come back after `explosion`, frame-snapped keys, 3.7 curve limits respected (ANIM-01 to ANIM-03, ANIM-09, ANIM-10, ANIM-12, ANIM-15).
4. The 3.7 JSON and the strict legacy atlas are always valid and deterministic (JSON-01 to JSON-09, ATL-01, ATL-02, ATL-04, ATL-05, ATL-09).
5. Failures are clean and the license and IP guards are on (UI-04, LIC-01, LIC-02, OPS-04).

## 15. Fixtures to add

New synthetic fixtures this list calls for, beyond plan §8:

- `flat_single_layer`, `hidden_guide`, `dup_names`, `unsafe_names` (`/`, emoji, CJK, case clash), `text_layer`, `outer_glow_effect`, `clipping_mask`, `soft_layer_mask`, `overlay_blend`, `half_opacity`, `off_canvas`, `empty_layer`, `brush_dust`, `truncated.psd`
- `letter_o` (holes), `sparkle_scatter` (islands), `thin_line`, `star_concave`, `ring_pivot`, `wide_banner`, `tall_totem`, `mirrored_wing`
- `soft_disc` (PMA test, rendered on white and black), `big_part_3000px`, `dup_sparkles`, `two_symbols_same_part_names`
- 16-bit, CMYK, Display P3 and 60-layer variants for P1

## Open questions this raises

Answered: standard JSON + atlas/spritesheet export, PMA on, clip masks ignored (no overflow limit), default state names and mixes for now.

1. **Renderer** (RT-01 to RT-04): which 3.7 renderer draws the prototype? Preview assumes spine-ts WebGL until we know.
2. **Character set** (CHAR-03, CHAR-09): should `celebration` loop for the length of the big-win count-up, and is `random` one animation or a pool?
3. **Animation set meanings** (ANIM-18): confirm that "big" is Big Win in/loop/out, that `explosion` is the cascade removal burst, what `transition` changes a symbol into, and whether FG intro plays on the trigger symbol. Exact name spellings and crossfade times can be swapped in through the preset (ANIM-04, ANIM-14).
4. **Display scale** (PSD-22, RT-10): what size are symbols on screen, and at what device pixel ratio?
