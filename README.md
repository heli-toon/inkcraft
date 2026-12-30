# InkCraft

**Personal, lifelike handwriting synthesis on realistic paper.**

InkCraft is a project aimed at generating handwritten notes that are visually indistinguishable from real pen-on-paper writing—preserving your personal handwriting style, natural letter connections and pen lifts, subtle baseline/spacing drift, realistic ink physics, real notebook paper textures, and optional human-like corrections (crossed-out words, insertions, margin notes).

## Why Not Just a Font?

Fonts place rigid glyphs on a fixed grid. Even with random rotation or baseline jitter, a font cannot decide on the fly to connect an `o` to an `n` in one word and lift the pen between them in the next, nor can it vary stroke speed, pressure, and letterform geometry naturally across a page.

## Documentation

- **[Approach Comparison & Rankings](docs/APPROACHES.md)** — Detailed breakdown of all viable paths (Font + Jitter, Multi-Variant SVG Assembly, Stroke-Trajectory RNNs, Diffusion/Transformer Style Transfer, and the Recommended Hybrid Engine), ranked by **Difficulty**, **Time**, and **Output Quality**.
- **[System Architecture & Roadmap](docs/ARCHITECTURE.md)** — The modular 6-component architecture, internal stroke/glyph data model, paper/ink rendering pipeline, mistake/cancellation layer, and 5-phase development roadmap.
- **[Build Phases](Build-Phases.md)** — Step-by-step, checkable build plan from repo foundation through asset extraction, layout, strokes, paper/ink compositing, corrections, and release.

## Recommended Path (TL;DR)

Start with the **Hybrid Stroke-First Engine**:
1. Build a **realistic Ink & Paper Compositor** + **Multi-Variant SVG Asset & Alignment UI** first for a working, controllable baseline.
2. Design the internal representation around **pen strokes** (not static SVG outlines) so you can seamlessly transition to **neural stroke-trajectory synthesis** (e.g., Graves RNN priming / Decoupled Style Descriptors) for true organic connections and lifelike flow.
