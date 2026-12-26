# InkCraft System Architecture & Roadmap

## Core Design Principle

**Build a handwriting synthesis engine, not a handwriting font.**
Keep handwriting generation (strokes, geometry, variation) completely decoupled from document composition (ink physics, paper texture, lighting, perspective, and corrections).

---

## 1. Six-Component Architecture

```
[User Handwriting Samples]
        │
        ▼
1. Asset Collection & Glyph/Stroke Extraction (OpenCV -> SVG / Strokes)
        │
        ▼
2. Handwriting Asset Database (SVG/Stroke files + JSON/PostgreSQL metadata)
        │
        ├───────────────────────────────────────────┐
        ▼                                           ▼
[Typed Text] ──▶ 3. Text & Linguistic Processor ──▶ 4. Layout & Variation Engine
                                                    │
                                                    ▼
                                            5. Stroke / SVG Renderer
                                                    │
                                                    ▼
[Paper Photo] ───────────────────────────▶ 6. Paper & Ink Compositor (+ Mistakes Layer)
                                                    │
                                                    ▼
                                        [Final Handwritten Document]
```

| Component | Responsibility |
| :--- | :--- |
| **Asset Collection & Extraction** | Upload paper samples, remove background, extract glyphs/strokes, align baselines & entry/exit points. |
| **Asset Database** | Store raw samples, SVG/stroke files, and metadata (bounding box, baseline, ascender, descender, connected vs. disconnected). |
| **Text Processor** | Tokenize text into paragraphs, lines, words, ligature candidates, characters, and punctuation. |
| **Layout & Variation Engine** | Compute ruled-line placement, correlated baseline drift, context-aware variant selection, and spacing. |
| **Stroke / SVG Renderer** | Render strokes with variable width/pressure; supports both glyph assembly (Phase 1–2) and neural stroke synthesis (Phase 3+). |
| **Paper & Ink Compositor** | Simulate ink density/bleed, Multiply-blend onto real scanned/photographed paper, apply perspective warp, and render user-directed mistakes. |

---

## 2. Internal Data Model (Stroke-First)

Do not make static SVG strings your only internal representation. Use a stroke-first model that can export to SVG or rasterize directly:

```python
class Stroke:
    points: list[tuple[float, float]]
    pressure: list[float]
    pen_state: str  # "down" | "up"

class Glyph:
    character: str
    variant_id: str
    strokes: list[Stroke]
    baseline: float
    ascender: float
    descender: float
    entry_point: tuple[float, float]
    exit_point: tuple[float, float]
    style: str  # "connected" | "disconnected" | "initial" | "final"
```

> **Important:** Always preserve the original raw handwriting sample images so extraction can be re-run and improved later without re-collecting samples.

---

## 3. Three Levels of Variation

1. **Level 1 — Context-Aware Glyph/Stroke Selection:** Weight selection by previous/next character, word position, and exit-to-entry point compatibility (not pure `random.choice`).
2. **Level 2 — Correlated Positional Variation:** Apply smooth, correlated drift to baseline height, slant, scaling, and word spacing so a line rises or tilts naturally instead of jittering per character.
3. **Level 3 — Connection & Pen-Lift Modeling:** Model whether consecutive letters connect via compatible stroke geometry or lift the pen.

---

## 4. Paper, Ink, and Mistake Rendering

- **Ink Simulation:** Avoid pure `#000000`. Use muted charcoal (`#222225`) or dark navy (`#142038`), variable stroke thickness at curves/pen-downs, subtle Perlin/opacity jitter for ink pooling, and ~0.5px Gaussian blur for paper fiber bleed.
- **Paper Compositing:** Composite ink onto real high-res paper photos using **Multiply** blend mode, aligning text baselines to the paper's ruled lines (with optional perspective warp).
- **Mistakes & Cancellations (Optional Layer):** Keep errors user-directed (crossed-out words, above-line insertions, rewritten characters, underlining, margin notes) rather than injecting random typos.

---

## 5. Development Roadmap

- **Phase 1 — Asset Collection & Alignment UI:** Sample uploader, background removal, SVG extraction, baseline/ascender/descender guides, variant storage (15–25 lowercase, 10–15 uppercase, 5–10 numbers, punctuation, common ligatures).
- **Phase 2 — Variation & Layout Engine:** Context-aware variant selection, correlated baseline/spacing drift, connected/disconnected handling, character-pair preview.
- **Phase 3 — Stroke Engine & Neural Synthesis:** Stroke-level representation, pen-up/pen-down interpolation, variable stroke width, and integration/benchmarking of RNN/style-decoupled stroke synthesis.
- **Phase 4 — Paper & Ink Compositor:** Ruled-paper alignment, ink pooling/bleed, Multiply compositing, perspective correction, 300 DPI PDF/JPG export.
- **Phase 5 — Editing & Refinement:** Mistake/cancellation layer, margin annotations, multiple paper/pen presets, and visual regression benchmarks against genuine handwriting samples.
