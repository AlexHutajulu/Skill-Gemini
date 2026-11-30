# Skill Gemini — Unified 17-Skill Specialist Ecosystem

A synchronized collection of **17 cutting-edge specialist skills** for **Google Antigravity / Gemini CLI & IDE**, spanning 3D film animation, cinema & 9:16 commercial editing, IMAX & Dolby Vision HDR mastering, audio production, creative & UI/UX design, perceptual OKLCH color science, deterministic video export engines, pure & applied mathematics, physics & astrophysics, primary-source deep research & AI evaluation, software release auditing, and cross-session Markdown memory.

---

## Ecosystem Architecture & Synchronization Graph

```mermaid
flowchart TD
    MEM["memory<br/>(Persistent Context & Project Rules)"]
    RES["deep-research<br/>(Primary Sources & Frontier AI)"]

    subgraph SCIENCE["Science & Mathematical Foundations"]
        MATH["math"]
        PHYS["physics"]
    end

    subgraph DESIGN["Design, UX & Color Science"]
        DES["design"]
        UIUX["ui-ux"]
        COL["color (OKLCH / P3)"]
    end

    subgraph CINEMA["Cinema, 3D Animation, Audio & Post-Production"]
        LOG["film-logic"]
        ANIM["3d-animation"]
        NLE["video-editor"]
        FILM["film-editor"]
        PROMO["promo-editor (9:16)"]
        AUD["audio"]
        HDR["imax-hdr"]
        REND["video-render"]
        EXP["video-export (WebCodecs / FFmpeg)"]
    end

    AUD_SW["code-audit<br/>(Security, QA & Release Gate)"]

    MEM -.-> DESIGN
    MEM -.-> CINEMA
    MEM -.-> SCIENCE
    MEM -.-> AUD_SW

    RES --> SCIENCE
    RES --> UIUX
    RES --> HDR
    RES --> AUD_SW

    MATH <--> PHYS
    MATH --> ANIM
    MATH --> COL
    PHYS --> ANIM
    PHYS --> REND
    PHYS --> AUD

    DES <--> UIUX
    COL --> DES
    COL --> UIUX
    COL --> FILM
    COL --> PROMO
    COL --> HDR

    LOG --> ANIM
    LOG --> NLE
    LOG --> FILM
    LOG --> PROMO
    ANIM --> REND
    NLE --> HDR
    NLE --> AUD
    NLE --> REND
    FILM --> EXP
    PROMO --> EXP
    AUD --> REND
    AUD --> EXP
    HDR --> REND

    UIUX --> AUD_SW
    EXP --> AUD_SW
```

---

## Skill Directory (Short IDs)

| # | Skill ID (`name`) | Path | Primary Focus |
|---:|---|---|---|
| 1 | `3d-animation` | [`3d-animation/SKILL.md`](./3d-animation/SKILL.md) | End-to-end 3D animation studio: OpenUSD, modeling, rigging, 12-principle animation, FX simulations, MaterialX/OpenPBR, ACEScg lighting |
| 2 | `audio` | [`audio/SKILL.md`](./audio/SKILL.md) | Recording, sound design, dialogue post, mixing, mastering, ITU-R BS.1770-5 / EBU R128 loudness, Dolby Atmos ADM / IAMF spatial audio |
| 3 | `code-audit` | [`code-audit/SKILL.md`](./code-audit/SKILL.md) | Architecture & security audit (OWASP Web/API/Mobile/LLM, ASVS v5), root-cause remediation, regression verification, release gates |
| 4 | `color` | [`color/SKILL.md`](./color/SKILL.md) | Perceptual color science (OKLCH, Display P3, WCAG 2.2 & APCA), atmospheric lighting, colorblind-safe data-viz, cross-medium tokens |
| 5 | `deep-research` | [`deep-research/SKILL.md`](./deep-research/SKILL.md) | Primary-source deep research, independent cross-verification, academic/CVE synthesis, and frontier AI / deep-learning evaluation |
| 6 | `design` | [`design/SKILL.md`](./design/SKILL.md) | Brand identity, art direction, graphic/editorial/print/spatial design, variable typography, W3C DTCG design tokens |
| 7 | `film-editor` | [`film-editor/SKILL.md`](./film-editor/SKILL.md) | Emotional cinematic cutting (Walter Murch), ASL pacing curves, color grading recipes, FFmpeg finishing, code-driven video (Remotion/GSAP/Canvas) |
| 8 | `film-logic` | [`film-logic/SKILL.md`](./film-logic/SKILL.md) | Narrative causality, character knowledge maps, 180° camera geography, continuity matrices, generative AI multi-shot continuity |
| 9 | `imax-hdr` | [`imax-hdr/SKILL.md`](./imax-hdr/SKILL.md) | Large-format cinematography (1.43:1 / 1.90:1 / 2.39:1), ACES 2.0, SMPTE ST 2084 PQ / HLG, Dolby Vision CMv4.0 & SDR trims |
| 10 | `math` | [`math/SKILL.md`](./math/SKILL.md) | Foundational-to-frontier mathematics, rigorous proofs, Lean 4 / SymPy / SciPy / JAX verification, applied modeling |
| 11 | `memory` | [`memory/SKILL.md`](./memory/SKILL.md) | Cross-session & cross-skill Markdown memory hub (`/profile.md`, `/preferences.md`, `/areas/`, `/topics/`, `/people/`) with `[stated]` tags |
| 12 | `physics` | [`physics/SKILL.md`](./physics/SKILL.md) | Classical, relativistic, quantum, and modern astrophysics/cosmology (JWST, LVK, PTA, EHT, DESI), plus PBR/fluid/acoustic simulation physics |
| 13 | `promo-editor` | [`promo-editor/SKILL.md`](./promo-editor/SKILL.md) | 9:16 vertical commercial Creative Director (TikTok, Reels, Shorts): 0–3s hooks, safe-zone matrix, kinetic captions, CTA conversion |
| 14 | `ui-ux` | [`ui-ux/SKILL.md`](./ui-ux/SKILL.md) | Qualitative/quantitative UX research, behavioral analytics, 10-state UI components, WCAG 2.2 + APCA, Core Web Vitals, dev handoff |
| 15 | `video-editor` | [`video-editor/SKILL.md`](./video-editor/SKILL.md) | Long-form & documentary NLE supervision: ingest, multicam sync, documentary ethics, picture lock, OTIO/AAF/EDL turnovers |
| 16 | `video-export` | [`video-export/SKILL.md`](./video-export/SKILL.md) | Deterministic offline video export (`t = frame / fps`): WebCodecs, Mediabunny, Worker `OffscreenCanvas`, FFmpeg pipe, `file://` HTML export |
| 17 | `video-render` | [`video-render/SKILL.md`](./video-render/SKILL.md) | Offline/GPU path-tracing, OpenEXR/AOV/Cryptomatte, OCIO v2, ProRes/AV1/HEVC encoding, objective `ffprobe`/VMAF QC |

---

## Automatic Discovery & Installation

### 1. Workspace Discovery
This repository includes [`.agents/skills.json`](./.agents/skills.json) and [`GEMINI.md`](./GEMINI.md). Opening the workspace in Antigravity / Gemini CLI automatically discovers all 17 skills and applies the shared synchronization contracts.

### 2. Global Registration
Add this repository path to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/path/to/Skill-Gemini",
      "exclude": ["^\\..*"]
    }
  ]
}
```
