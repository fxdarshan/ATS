# Problem Statement: The Generative-to-Runtime Gap in 2D Skeletal Game Animation

*ATS: Spine animation tool. Draft v2, 14 Dec 2026. Built on a Gemini draft, with its figures checked against primary sources and merged with Claude's research. Fact-check notes are at the end.*

---

## Core problem statement

Real-time 2D game studios and Spine animators face a growing **generative-to-runtime gap**. Generative AI now produces flat character art and pixel-based motion references quickly and in volume, especially in mobile, free-to-play and iGaming pipelines. It cannot reliably produce what a game runtime actually consumes:

- editable 2D skeletal rigs that rely on 2.5D "cheats"
- body parts split into layers, with the hidden areas painted in
- meshes and weights
- memory-bounded texture atlases (Spine `.json`/`.skel` + `.atlas`)

As a result, Spine animators absorb a growing pile of **mechanical translation work**: slicing art, inpainting hidden areas, meshing, weighting, and rebuilding the same state animations. This is usually high-volume, deadline-driven work, and it is the least creative part of the job. Junior roles are also under pressure in a contracting job market.

**For ATS specifically:** the opportunity is an artist-controlled tool that turns flat art (hand-drawn or AI-generated) into a **native, editable, performance-budgeted Spine project**, with a first-pass animation set. The animator then starts at roughly 70% done and spends their time on timing, acting and polish.

---

## Key context and evidence (verified December 2026)

- **The technical moat: memory and interactivity.** Engines cannot use AI video or baked sprite sheets the way they use skeletal data. Esoteric's own demo page compares 0.18 MB of Spine data (all animations, any frame rate) with 3.39 MB for one second of a 30 fps sprite sheet, which it calls 18× larger. That is vendor marketing with no named test asset, but it matches field reports. Blightbound needed a full 4096×4096 sheet for one sprite-sheet character before switching to rigged parts. Sprite sheets also give up runtime interpolation, state blending, skins and physics.
- **Why current AI stalls on 2D rigging.** Professional 2D rigs depend on non-physical cheats: mesh warping, draw-order swaps and faked perspective turns. Image models used for sprite frames swap left and right limbs, drift in style and spacing, and often need 2 to 3 retries per pose (OpenAI developer forum). Spine users report poor results asking general LLMs to edit Spine JSON. On the Esoteric forum, Spine staff have said they won't add AI without a clear benefit, that suitable models don't exist yet, and that hosting models is costly and outside their business. Spine 4.3, released in 2026, adds sliders, multi-mesh editing, smarter tracing and a Problems view, but no AI.
- **Cracks at the upstream frontier.** Several research models now attack parts of the prep work:
  - **See-through** (SIGGRAPH 2026) splits one anime image into a PSD of about 23 depth-ordered layers, with hidden areas inpainted. It is aimed at Live2D. It still needs manual re-merging, extra drawn parts and mesh design, and it struggles with ponytails, frills and hands over the face.
  - **Qwen-Image-Layered** (Dec 2025, CVPR 2026), **LayerD** (2025) and **OmniPSD** (Dec 2025) do general RGBA layer decomposition and generation.
  - **SpriteToMesh** (2026) produces Spine-style meshes in under 3 seconds, against the 15 to 60 minutes per sprite that artists spend by hand.
  - **Spiritus** (2025) goes from a text prompt to a segmented, rigged character that can be exported to Spine, but calls its animation "not fully stable".

  Two names in the Gemini draft are **3D-mesh methods, not 2D**: **ASMR** (Eurographics 2025) and **ViP-Rig** (2026). They show where rigging research is going, but they don't rig 2D art. None of the above delivers production-ready 2.5D game rigs.
- **Adoption meets the workforce squeeze.** These figures come from the GDC State of the Game Industry report of November 2026, with more than 2,600 respondents:
  - 40% of developers use generative AI at work, rising to 70% at mobile-only studios and 58% on free-to-play titles. Those are Spine's core commercial markets.
  - 57% of AI users use it daily.
  - 34% of respondents were laid off in the past 24 months (39% in the US).
  - 54% of laid-off respondents have not found new work.
  - 21% of all respondents are unemployed, up from 13%.

  In the January 2026 edition, 74% of students were worried about their job prospects.
- **Artist distrust and provenance.** In the November 2026 report, 55% of developers say generative AI is hurting the industry, 35% are mixed and 8% are positive. The January 2026 edition broke this down by discipline: visual and technical art was 64% negative, against 52% overall and about 7% positive. Player backlash against visible AI art raises the value of tools that keep the human artist in control and the edit trail visible.
- **Economics: unverified.** The Gemini draft quoted €800 to €1,700 a month net for junior and mid-level Spine animators, and more than €3,000 for strong freelancers. **I could not find a source for these figures**, so they are left out of the claims above. The pattern itself is well established: slot, iGaming and mobile live-ops work is high-volume and repetitive. One slot game typically needs 10 to 13 symbols, each with a set of states. Darshan's standard set is idle, anticipation, win, explosion, transition, Big Win in/loop/out and free-games intro in/loop/out. Slot characters (mascots and presenters) have their own set: idle 1, idle 2, win 1, win 2, celebration and one random animation.

---

## Who has the problem

| Stakeholder | Pain | Today's workaround |
|---|---|---|
| **Spine animators** (freelance and in-house) | Hours of art cutting, inpainting, meshing and weighting before any animating starts | Hand-cut PSDs, the PSD-to-Spine script, built-in trace and auto-weights, template skeletons |
| **Mobile, F2P and slot studios** | More AI concept art coming in, but rig prep doesn't scale. Performance problems surface late, on devices | Outsourced art separation (a Fiverr niche of its own), budget reviews done late |
| **Prototypers and non-riggers** (indie and tech teams) | Have the art but no Spine skills. AI video can't be shipped | Sprite sheets, with their memory cost and no editability |

---

## Why existing tools fall short

| Tool or approach | Strength | Gap |
|---|---|---|
| **Spine 4.3** | Industry standard, strong automation for the editor | No AI-assisted prep or rigging, and Esoteric is publicly cautious about adding it |
| **AI video and image models** (Sora, Runway, GPT Image, sprite generators) | Fast first look | Raster frames only: no rig, inconsistent, limb swaps, can't branch on game state, heavy on memory |
| **spine-animation-ai** (open-source Claude skill, about 870 GitHub stars) | Body-part PNGs or one image become Spine 4.2 JSON with preset moves | Humanoids only, weak occlusion handling, noncommercial license, the image split depends on Gemini |
| **Research** (See-through, SpriteToMesh, Spiritus) | Each solves one slice: layers, meshes or rough rigs | Not joined up, mostly aimed at anime or Live2D, needs a GPU, no game-budget awareness |
| **Live2D, DragonBones, After Effects with Duik** | Alternative rigging tools | The same manual setup, and no Spine runtime output |

**The common gap:** no tool goes from art to a clean, editable, performance-budgeted Spine project that an animator would accept as a starting point.

---

## Three problem lenses

| Lens | Core problem | Root cause | Measurable symptom |
|---|---|---|---|
| **1. Technical and tooling** *(ATS focus)* | AI and flat art can't enter a Spine pipeline without manual rebuilding | The gap between pixel generation and 2D rig structure (layers, hidden areas, meshes, weights, atlas limits) | 15 to 60 minutes per sprite for meshing alone; manual slicing and inpainting; sprite sheets about 18× larger (vendor figure) |
| **2. Studio pipeline** | More AI-assisted art, but no standard handoff from concept to an engine-ready rig | No agreed spec for "rig-ready art", and budgets checked late | 70% of mobile-only and 58% of F2P studios use AI, against 55% negative developer sentiment |
| **3. Workforce** | The entry rung is squeezed while skilled riggers stay in demand | Basic loops and prep turn into commodity work, in a contracting market | 34% laid off in 24 months, 21% unemployed, 74% of students worried (January 2026) |

### 1. Technical and product statement (for ATS)

> **How might we build an artist-controlled pipeline that turns flat 2D character art (human-drawn or AI-generated) into cleanly layered, inpainted, atlas-aware Spine skeletons with a first-pass animation set, exported as native, editable Spine projects, without losing 2.5D rigging flexibility or breaking mobile memory budgets?**

### 2. Studio operations statement

> **How might mobile, F2P and iGaming studios standardise the handoff from AI-assisted concepts to runtime-ready skeletal animation, so that animators stop absorbing unbudgeted art-repair work while keeping a traceable record of who made what and staying within performance budgets?**

### 3. Workforce statement

> **How might studios and training programs move junior technical-animator work away from repetitive slicing and idle loops toward optimisation, VFX, rig design and pipeline tooling, so that new animators stay employable in a market where AI absorbs the routine work?**

ATS addresses lens 1 directly. It eases lens 2 by defining a rig-ready handoff, and lens 3 by removing the commodity prep work.

---

## Proposed wedge: slot symbol state packs

Start where shapes are narrow, states are standard and volume is high. Slot symbols fit, and they match the team's existing HTML5 slot prototype work.

1. **Input:** a symbol illustration, flat or as a PSD.
2. **Prep:** split it into parts, inpaint the hidden areas and suggest the overlaps at joints.
3. **Rig:** a template skeleton for each symbol class (low symbol, high symbol, wild or scatter), with an auto-mesh and weights.
4. **Animate:** generate `idle`, `anticipation`, `win`, `explosion`, `transition`, `big_in`/`big_loop`/`big_out` and `fg_intro_in`/`fg_intro_loop`/`fg_intro_out`. Loops close cleanly, and the rest pose matches the reel still exactly.
5. **Check budgets:** bones, vertices, mesh keys, clipping and blend-mode batch breaks, measured against a target device and a full 5×3 grid.
6. **Export:** Spine JSON and atlas pinned to the runtime version (4.2 or 4.3), plus an HTML preview.

---

## Design constraints and validation criteria

1. **Editable output, not a black box.** The output must be a clean, layered PSD that works with the PSD-to-Spine import tags, a sparse bone hierarchy, clean mesh topology and valid Spine JSON. The animator keeps full control of cheats, timing and silhouettes.
2. **Engine and atlas budgets.** Keep vertex counts and texture binds low, and pack into 2048 px atlas pages by default. Report the budget before export.
3. **Fits the existing workflow.** It runs as a desktop prep utility, a Photoshop or Spine bridge, or a CLI step, with no move away from the Spine Editor. Heavy models run locally where possible, with an optional cloud mode.
4. **Provenance and IP.** Every AI step is logged, human edits are kept, and client art is never used for training.
5. **Proof in numbers, not demos.** Measure against these:
   - 100% of exported projects open in Spine and play in the target runtime with no errors.
   - Flat art to an animatable rig in **under 30 minutes**, against hours by hand.
   - Auto-meshes take under 5 seconds per part and need only minor edits.
   - Loops have no visible seam, and the first and last win frames match the static symbol.
   - A full 5×3 grid animates at 60 fps on a mid-range phone.
   - Animators rate the output a "useful starting point" in blind review.

---

## Open questions

- **First user:** the team's own slot prototypes, outside Spine freelancers, or non-animators?
- **Form factor:** a standalone desktop or web tool, a Spine CLI or plugin step, or an agent skill?
- **Model hosting:** local GPU, cloud, or a mix? This affects price and IP guarantees.
- **Art styles first:** anime-style art, where research models are strongest, or the painterly slot style?

---

## Fact-check notes on the Gemini draft

| Claim in the draft | Status |
|---|---|
| 0.18 MB vs 3.39 MB, 18× | ✅ Esoteric's Spine demos page. It is vendor marketing and names no test asset |
| 70% mobile-only / 58% F2P AI use, 40% overall, 57% daily | ✅ GDC report, November 2026 |
| 34% laid off (39% in the US), 54% not rehired, 21% unemployed | ✅ GDC report, November 2026 |
| 74% of students anxious | ⚠️ From the **January 2026** GDC report, not the November one |
| 55% negative overall, 64% visual and technical art, 7% positive | ⚠️ Mixes two reports. 55% (with 8% positive) is from November 2026. 64% and about 7% are from January 2026, when the overall figure was 52% |
| €800–1,700 a month net, €3,000+ for freelancers | ❌ No source found. Removed from the claims |
| Qwen-Image-Layered, LayerD, OmniPSD, See-through | ✅ Real, but general layer-decomposition research. See-through targets anime and Live2D |
| LayerDiffuse as a 2025–2026 decomposition model | ⚠️ It dates from 2024 and generates transparent layers rather than decomposing existing art |
| ASMR and ViP-Rig as 2D mesh-rigging models | ❌ Both rig **3D meshes**. Relabelled above |
| "Esoteric views server-hosted AI as commercially unviable" | ⚠️ Softened. These were staff opinions on the forum, not an official position |

## Sources

- Original video: [Armanimation, "Spine animators are safe"](https://www.youtube.com/shorts/-oJCytZftxs) (only the metadata could be read)
- [GDC State of the Game Industry, November 2026 (Yahoo Finance)](https://finance.yahoo.com/technology/ai/articles/gdc-festival-gaming-15th-state-181100358.html) · [Tech Times summary](https://www.techtimes.com/articles/330877/20261117/game-industry-layoffs-54-laid-off-gdc-survey-respondents-still-jobless-ai-use-climbs.htm) · [80.lv](https://80.lv/articles/gdc-2026-survey-55-of-developers-consider-ai-s-impact-on-games-negative/)
- [GDC 2026 State of the Game Industry, January 2026 (gdconf.com)](https://gdconf.com/article/gdc-2026-state-of-the-game-industry-reveals-impact-of-layoffs-generative-ai-and-more/)
- [Esoteric: Spine demos (Spine versus sprite sheets)](https://en.esotericsoftware.com/spine-demos) · [Spine 4.3 released](https://en.esotericsoftware.com/blog/Spine-4.3-released) · [Forum: AI and Spine](https://it.esotericsoftware.com/forum/d/25605-ai-and-spine) · [How to cut your assets](https://eu.esotericsoftware.com/blog/How-to-cut-your-assets-for-animation)
- [See-through (arXiv 2602.03749)](https://arxiv.org/abs/2602.03749) · [See-through hands-on](https://lilting.ch/en/articles/see-through-anime-layer-decomposition) · [Qwen-Image-Layered (arXiv 2512.15603)](https://arxiv.org/abs/2512.15603) · [LayerD (arXiv 2509.25134)](https://arxiv.org/pdf/2509.25134) · [OmniPSD (arXiv 2512.09247)](https://arxiv.org/html/2512.09247v1)
- [SpriteToMesh (arXiv 2602.21153)](https://arxiv.org/pdf/2602.21153) · [Spiritus (arXiv 2503.09127)](https://arxiv.org/html/2503.09127v1) · [ASMR (Eurographics 2025)](https://diglib.eg.org/items/963da1d5-0d40-4e57-bbf4-bbc139cc29df/full) · [ViP-Rig (arXiv 2607.27982)](https://arxiv.org/pdf/2607.27982)
- [GenielabsOpenSource/spine-animation-ai](https://github.com/GenielabsOpenSource/spine-animation-ai) · [OpenAI forum: sprite sheets with gpt-image-2](https://community.openai.com/t/developing-sprite-sheets-with-gpt-image-2/1379831) · [Blightbound toolchain (Game Developer)](https://www.gamedeveloper.com/programming/finding-a-suitable-toolchain-for-animating-blightbound-s-2d-characters) · [Gamix Labs: slot symbol animation in Spine](https://gamixlabs.com/blog/creating-symbol-animations-in-spine-for-slot-games)
