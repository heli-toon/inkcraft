# InkCraft Build Phases

A working plan for building InkCraft one phase at a time. Each phase ends with something usable and testable, so the project never depends on finishing the whole vision at once.

- **Current focus:** Phase 0 — Foundation & Walking Skeleton
- **Last updated:** 2026-12-30
- **Related docs:** [Architecture](docs/ARCHITECTURE.md) · [Approaches](docs/APPROACHES.md) · [README](README.md)

---

## How to use this plan

1. Work from top to bottom. Finish the current phase before making the next one the main focus.
2. Check a box only when the task actually works, not when it has merely been started.
3. Each phase has an **Exit criteria** section. The phase is complete only when every exit criterion is demonstrated and the phase-level checkbox is ticked.
4. Keep the app runnable after each work session. Prefer a small end-to-end improvement over a large unfinished feature.
5. If a task is not needed, mark it `[x]` with a short reason beside it instead of deleting it silently.
6. Update the **Progress log** at the bottom whenever a phase or subphase is completed.
7. Prototype ahead only when it helps answer a question. Do not mark a later phase complete before its dependencies are ready.

If a session is short: pick one unchecked task, finish it, verify it, and stop at a clean state.

---

## Rules for every phase

These apply throughout the build:

- **Keep raw samples untouched.** Every derivative must be reproducible from the original scan or photo.
- **Keep generation and composition separate.** Handwriting geometry must not depend on paper, ink, or export code.
- **Be stroke-first internally.** SVG outlines are an import/export format, not the permanent core model.
- **Make randomness reproducible.** Every random choice comes from a stored seed.
- **Mistakes are user-directed.** Never inject random spelling errors just to look human.
- **Personal data stays local by default.** Do not commit samples, generated pages, model weights, or user text.
- **Do not claim realism early.** Phase 2 output is a layout preview, not the final lifelike result.
- **Test the important path.** Every phase adds or updates automated tests for its core behavior.

---

## Phase check-off

Tick a phase's box only after all of its tasks and exit criteria are ticked.

- [ ] **Phase 0 — Foundation & Walking Skeleton:** Repo, stack, and an end-to-end placeholder render.
- [ ] **Phase 1 — Asset Collection, Extraction & Alignment:** Uploaded handwriting becomes aligned, reusable glyph variants.
- [ ] **Phase 2 — Text Processing, Layout & Variation:** Typed text becomes a varied, wrapped page of glyphs.
- [ ] **Phase 3 — Stroke Engine & Neural Synthesis:** Stroke-based rendering and optional neural synthesis.
- [ ] **Phase 4 — Paper & Ink Compositor:** Realistic ink composited onto real paper, with print-ready export.
- [ ] **Phase 5 — Editing, Mistakes, Presets & Quality Refinement:** Corrections, annotations, reusable presets, and measured quality.
- [ ] **Phase 6 — Hardening, Documentation & Release:** Reliable local setup, documentation, and v1.0 release.

**Mapping to the original roadmap in `docs/ARCHITECTURE.md`:** Phases 1–5 match the five architecture phases, Phase 3 is split into 3A (stroke engine) and 3B (neural synthesis), and Phases 0 and 6 add the foundation and release work.

---

## Phase 0 — Foundation & Walking Skeleton

**Goal:** A fresh checkout runs locally and can send typed text through the backend to produce a placeholder page. No handwriting realism yet.

### Tasks

- [ ] Confirm and record the default stack: Python 3.12+, Django + Django REST Framework, React + TypeScript + Vite, SQLite for local development with PostgreSQL-compatible models, OpenCV + Pillow + NumPy, and an SVG rasterizer chosen in this phase.
- [ ] Create the repository layout (`backend/`, `frontend/`, `storage/`, tests) and document what belongs where.
- [ ] Add a sample `.env` file and keep real secrets out of git.
- [ ] Add simple commands for install, dev server, migrations, lint, and tests (`Makefile` or documented scripts).
- [ ] Set up formatting, linting, type checks, and a minimal backend/frontend test each.
- [ ] Add lint/test/build checks to CI if the repo has a remote host.
- [ ] Define ignored local storage folders for raw samples, derived assets, exports, and models. Keep only `.gitkeep` files in git.
- [ ] Create a small synthetic test fixture (for example, a clean ruled grid with no personal handwriting) for repeatable tests.
- [ ] Define the first API contract: health check plus a preview-render endpoint with a typed request and response.
- [ ] Build the walking skeleton: a text box in the browser calls the backend, receives a placeholder PNG, and can download it. Label the output clearly as a placeholder.
- [ ] Add basic input validation and readable error responses for empty text and invalid requests.
- [ ] Write the quickstart section in the README and confirm it works from a clean checkout.

### Exit criteria

- [ ] A fresh checkout can be set up and run using only the README instructions.
- [ ] A user can type text in the browser and preview/download a placeholder page.
- [ ] Backend tests, frontend tests, lint, and build pass locally and in CI (if configured).
- [ ] Raw sample and output directories are ignored by git and the synthetic test fixture is present.
- [ ] The chosen stack and commands are documented.

---

## Phase 1 — Asset Collection, Extraction & Alignment

**Goal:** Turn scanned or photographed handwriting into a clean, aligned, queryable library of reusable glyph variants while preserving the original samples.

### Phase 1A — Sample intake and preprocessing

- [ ] Create data models for a handwriting sample and its derived files: ID, original path, content hash, image metadata, status, notes, and timestamps.
- [ ] Build an upload screen for single or multiple images (PNG, JPEG, WebP first) with a preview.
- [ ] Validate file type, size, and dimensions; store the original in `storage/raw/` without modification and record its SHA-256 hash.
- [ ] Store normalized derivatives separately: apply EXIF orientation, convert to grayscale, and preserve the untouched original.
- [ ] Add a configurable ink-isolation step using OpenCV (foreground mask for dark ink on light paper) with a preview.
- [ ] Show basic quality warnings for very low resolution, low contrast, or likely background contamination.
- [ ] Allow the user to adjust thresholds or retry processing without re-uploading the original.

### Phase 1B — Glyph extraction

- [ ] Add a crop/region selector over a sample where the user marks one glyph or ligature and labels its character.
- [ ] Clean the extracted mask: remove tiny specks, fill small holes, keep smooth edges, and crop to the ink bounding box.
- [ ] Vectorize the cleaned glyph to normalized SVG paths and store the raster mask as a fallback/preview asset.
- [ ] Create data models for glyph variants and their metadata: character/ligature key, variant ID, source sample, geometry, baseline, ascender, descender, entry point, exit point, style tags, and active/archived state.
- [ ] Store the extraction parameters alongside the result so extraction can be rerun later.
- [ ] Validate that a saved variant has usable geometry and metadata before it can be used in rendering.
- [ ] Add API endpoints to list, create, update, archive, and re-extract variants. Prefer archiving over destructive deletion.

### Phase 1C — Alignment workspace

- [ ] Build a zoomable, pannable alignment view with draggable guides for baseline, x-height, cap height, ascender, and descender.
- [ ] Let the user position a glyph relative to its guides and preview it on a checkerboard or plain background.
- [ ] Let the user set entry and exit points directly on the glyph.
- [ ] Add tags for connected vs. disconnected forms and initial/medial/final/isolated position, plus an optional free-form style label.
- [ ] Add duplicate, save, archive, and keyboard-assisted navigation in the workspace.
- [ ] Show a variant preview beside the source sample so extraction mistakes are easy to spot.

### Phase 1D — Coverage and catalog

- [ ] Add a coverage dashboard showing variant counts per character and drawing attention to gaps.
- [ ] Export a contact sheet per character showing all variants against their guides for visual review.
- [ ] Reach the agreed catalog coverage. Starting targets from the architecture doc:
  - [ ] Lowercase `a–z`: 15–25 variants each.
  - [ ] Uppercase `A–Z`: 10–15 variants each.
  - [ ] Digits `0–9`: 5–10 variants each.
  - [ ] Required punctuation set (for example `. , ! ? : ; ' " - ( )`): at least 1–3 variants each.
  - [ ] Common ligatures/digraphs for the supported language(s): 5–10 entries where the handwriting actually connects.
- [ ] Record any revised coverage targets in the progress log before checking this phase complete.

> **Starter-bank exception:** Phase 2 prototyping may begin once there is a usable starter bank (for example, all 26 lowercase letters with several variants). Do not mark Phase 1 complete until the catalog target or an explicitly revised target is met.

### Exit criteria

- [ ] A new user can upload a sample, extract a glyph, align it, tag it, save it, and see it in the library without touching the filesystem.
- [ ] The original upload is byte-for-byte unchanged and the stored hash proves it.
- [ ] Archived variants disappear from selection but remain recoverable.
- [ ] At least one complete upload → extraction → alignment → save flow is covered by an automated test.
- [ ] The coverage dashboard and a contact sheet work for a populated library.
- [ ] Catalog coverage meets the agreed target.

---

## Phase 2 — Text Processing, Layout & Variation Engine

**Goal:** Typed text becomes a multi-line page of glyphs with natural, seeded variation. Output is still flat glyphs on a blank background; paper and ink physics come later.

### Tasks

- [ ] Define a document specification: text, page size, margins, line height, text size, alignment, seed, and later paper/pen/style references.
- [ ] Tokenize input into paragraphs, lines, words, characters, and punctuation while preserving explicit line breaks and whitespace.
- [ ] Handle common punctuation, quotes, contractions, and repeated characters correctly. Declare the initial supported script/language scope.
- [ ] Implement line wrapping from glyph advance widths and margins, with page breaks for long documents. Handle overlong words explicitly (split or report) rather than clipping them.
- [ ] Compute spacing from aligned glyph bounding boxes, word spaces, and punctuation spacing; add a pair-adjustment table that can be populated later.
- [ ] Build context-aware variant selection using neighboring characters, word position, connectedness needs, recent-use avoidance, and weighted randomness.
- [ ] Make selection deterministic from the document seed and expose a debug view of chosen variant IDs and selection reasons.
- [ ] Handle missing variants with an explicit error or visible fallback, never a silent empty gap.
- [ ] Add Level 2 variation: smooth, correlated drift for baseline, slant, scale, and spacing across a line and word. Clamp ranges so text stays readable and inside margins.
- [ ] Add a seed control and “regenerate” action so the user can reroll variation without changing the text.
- [ ] Render glyph transforms into page coordinates and export an SVG page plus a raster preview.
- [ ] Build the preview UI: text input, page settings, seed, regenerate, zoom, and a debug overlay toggle for baselines/bounding boxes.
- [ ] Add tests for wrapping, punctuation, determinism, recent-use avoidance, bounds, and missing variants.
- [ ] Measure and record a baseline preview render time on a typical full page.

### Exit criteria

- [ ] A multi-paragraph sample renders in the UI as both SVG and PNG, with page breaks where needed.
- [ ] The same seed produces the same page; a new seed changes variant choices and drift in a visible but natural way.
- [ ] Debug mode demonstrates that selection depends on context, not pure random choice.
- [ ] Line wrapping stays within margins and fails visibly on unsupported or missing characters.
- [ ] Core layout and selection tests pass.
- [ ] The limitation “this is not yet realistic paper/ink output” is stated in the UI or README.

---

## Phase 3 — Stroke Engine & Neural Synthesis

**Goal:** Move from placed outlines to real pen strokes with pressure, width, pen lifts, and optional neural generation. Keep the Phase 2 renderer as a fallback so the project stays usable throughout.

### Phase 3A — Stroke representation and rendering

- [ ] Define the stroke data model: ordered points, pressure, pen state/lift, and optional timing; keep coordinates normalized to the glyph guides.
- [ ] Add a way to create stroke data from existing glyphs: assisted centerline extraction from masks with manual ordering/correction, plus optional direct stylus/pointer capture.
- [ ] Build a simple stroke inspection/editing view showing order, direction, and start/end points.
- [ ] Validate stroke data on save (ordered points, valid pressure range, no empty strokes).
- [ ] Implement stroke resampling and smoothing so spacing is independent of capture resolution.
- [ ] Implement a variable-width stroke renderer driven by pressure, with round caps/joins and configurable taper, width, and smoothing.
- [ ] Keep per-glyph outline rendering as a fallback for variants that do not have strokes yet.
- [ ] Integrate the stroke renderer into the layout engine without changing selection or wrapping behavior unnecessarily.
- [ ] Model connections and pen lifts explicitly: use compatible entry/exit points and ligatures where available, define whether the pen stays down or lifts between glyphs, and render connected words from one stroke plan.
- [ ] Add tests for stroke validation, deterministic rendering, pen-up vs. pen-down output, and mixed outline/stroke pages.

### Phase 3B — Neural stroke synthesis

- [ ] Define a generator interface that accepts text or word input, a style profile, and a seed, and returns stroke sequences.
- [ ] Add optional stylus capture (pointer events with pressure when available) to record online handwriting samples for priming or fine-tuning.
- [ ] Review candidate models/implementations against the architecture, licenses, dependencies, and available hardware; record the choice in the progress log.
- [ ] Keep model weights and datasets outside git and document how to download or train them.
- [ ] Implement writer-style priming or conditioning from recorded samples, with a clear setup flow.
- [ ] Expose a control for neatness or sampling bias and validate output stays inside the layout bounds.
- [ ] Integrate neural generation behind a feature flag, word by word or line by line, with automatic fallback to stroke assembly when unavailable or invalid.
- [ ] Evaluate outputs against the stroke-assembly path for character correctness, legibility, style match, spacing, and natural connections. Document when neural output should be used.

### Exit criteria

- [ ] At least one glyph can be extracted, stored, and rendered end-to-end as strokes with variable width.
- [ ] A connected word shows pen-down connections and explicit pen lifts where appropriate.
- [ ] A page can mix stroke-rendered glyphs with outline fallbacks without breaking.
- [ ] The neural backend produces valid stroke sequences behind a flag and falls back cleanly.
- [ ] Same-seed rendering is reproducible where the backend supports it.
- [ ] A short evaluation report records quality results, limitations, and the default backend choice.

---

## Phase 4 — Paper & Ink Compositor

**Goal:** Composite rendered handwriting onto real paper photos with believable ink and export print-ready files.

### Tasks

- [ ] Create models for paper assets and pen presets. Paper assets store the original image, DPI, dimensions, and calibration; pen presets store color and ink-rendering parameters.
- [ ] Build a paper library upload flow that preserves the original image and records source/lighting notes.
- [ ] Add paper calibration: detect or manually mark page corners, ruled lines, margins, and line spacing; store the page-to-paper transform.
- [ ] Support an optional four-corner perspective transform so text aligns to paper photographed at an angle.
- [ ] Implement pen presets with non-pure-black defaults such as charcoal or dark navy, plus width scale, density, and bleed controls.
- [ ] Add natural ink variation: pressure-driven width, subtle density/pooling noise, slightly heavier pooling at starts, ends, and slow points, and a small Gaussian bleed at fiber edges.
- [ ] Composite the ink layer onto the selected paper using Multiply blending so paper texture, shadows, and highlights show through.
- [ ] Ensure ink is clipped to the page area and never spills outside the intended paper bounds.
- [ ] Build a composite preview with zoom and toggles for paper only, ink only, and final result.
- [ ] Export single pages at 300 DPI as PNG and JPEG, and multi-page documents as PDF. Write exports to ignored storage with predictable filenames.
- [ ] Add tests using the synthetic paper fixture: output dimensions/DPI, deterministic seed, bounds clipping, and ink alignment against known guides.
- [ ] Benchmark a full 300 DPI composite and record memory/time; optimize only if the interaction feels blocked.

### Exit criteria

- [ ] A user can select a paper and pen preset, render a page from Phase 2/3, and see ink aligned to the paper’s ruled lines.
- [ ] A skewed paper photo can be calibrated and shows text in the right perspective and position.
- [ ] Ink uses the paper texture through Multiply blending and never defaults to pure black.
- [ ] A single page exports as 300 DPI PNG/JPEG and a multi-page document exports as PDF.
- [ ] Synthetic-fixture tests pass and original paper images remain untouched.

---

## Phase 5 — Editing, Mistakes, Presets & Quality Refinement

**Goal:** Make the output feel authored: user-directed corrections, annotations, reusable presets, and measured visual quality.

### Tasks

- [ ] Define an annotation/correction schema attached to ranges of the clean text: crossed-out word, above-line insertion, replacement/rewrite, underline, and margin note.
- [ ] Validate annotations (valid ranges, no impossible combinations) and show clear errors.
- [ ] Plan space for corrections before rendering so insertions and rewrites do not collide with surrounding lines.
- [ ] Render corrections with the same pen, ink, and stroke model as the base text, including natural strike-through and caret geometry.
- [ ] Build UI controls to add, edit, preview, and remove annotations without altering the underlying clean text.
- [ ] Add reusable style/page presets for neatness, slant, baseline drift, scale, spacing, paper, and pen.
- [ ] Add a few sensible defaults (for example: neat notes, everyday handwriting, hurried draft) that are easy to tune.
- [ ] Create a blind-review checklist comparing generated pages against genuine handwriting samples for legibility, style match, connections, spacing, ink, paper integration, and corrections.
- [ ] Collect findings from at least one review pass, fix the highest-impact issues, and record what still looks artificial.
- [ ] Add edge-case tests: empty input, punctuation only, very long words, multi-page overflow, missing variants, unsupported characters, and annotation near page edges.
- [ ] Add small visual regression fixtures or perceptual checks for key pages.

### Exit criteria

- [ ] A page can include a crossed-out word, an insertion, and a margin note that share the base handwriting style without overlapping awkwardly.
- [ ] Clean text remains editable and is stored separately from correction directives.
- [ ] Presets save, reload, and reproduce the same page with the same seed.
- [ ] A written review pass and the resulting fixes are recorded in the progress log.
- [ ] Core edge cases and visual regression checks pass.
- [ ] Known limitations are documented for users.

---

## Phase 6 — Hardening, Documentation & Release

**Goal:** Make InkCraft reliable, private, understandable, and easy to run from a clean machine.

### Tasks

- [ ] Add unit, integration, and end-to-end tests for the complete path: upload sample → catalog variant → type text → composite → export.
- [ ] Harden uploads: enforce size/type/dimension limits, handle corrupt files gracefully, prevent path traversal, and clean up failed imports.
- [ ] Add deletion flows for samples and derived assets, including confirmation and cleanup of orphaned files.
- [ ] Verify migrations from an empty database and add a backup/restore path for the local asset library.
- [ ] Review privacy: local-first by default, no telemetry, clear statement of where files live, and no personal data committed.
- [ ] Set and verify performance budgets for preview and 300 DPI export on a realistic page.
- [ ] Add setup/packaging help (scripts, or Docker Compose if it genuinely simplifies installation) and pin required system dependencies.
- [ ] Update the README with install, quickstart, main workflows, troubleshooting, and screenshots that use synthetic/demo data.
- [ ] Update the architecture and approach docs wherever implementation decisions changed the plan.
- [ ] Add third-party notices and verify licenses for libraries, fonts, datasets, and model weights.
- [ ] Run the full test/lint/build suite on a clean checkout and tag the release.

### Exit criteria

- [ ] A clean machine can install, run, and complete the full demo using only the documentation.
- [ ] The end-to-end test covers the main workflow and passes in CI.
- [ ] Upload, deletion, migration, and backup/restore paths work and are documented.
- [ ] No secrets, personal samples, generated outputs, datasets, or model weights are tracked in git.
- [ ] Privacy, performance, and known limitations are documented.
- [ ] All previous phase gates are checked and a `v1.0` tag (or equivalent) is created.

---

## After v1.0 (parking lot)

Do not pull these into the main build unless they are needed to satisfy an earlier phase:

- Additional languages and non-Latin scripts.
- More neural architectures or larger style-transfer experiments.
- Cloud sync, accounts, or multi-user collaboration.
- Mobile capture app or browser extension.
- Animated stroke playback or SVG animation export.
- Automatic segmentation of full scanned pages into glyphs.
- Advanced paper finishing such as folds, staples, creases, or lighting effects.

---

## Progress log

Add one row when a phase or subphase is completed. Include the evidence: a commit, demo, test, or note.

| Date | Phase | What was completed | Evidence |
| :--- | :--- | :--- | :--- |
| 2026-12-30 | — | Plan created | `Build-Phases.md` |
