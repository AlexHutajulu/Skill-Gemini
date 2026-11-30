# Skill Gemini — Unified Ecosystem Synchronization Rules

This repository houses **17 synchronized specialist skills**. Whenever one or more skills from this ecosystem are activated, enforce the routing, handoff contracts, and technical baselines below so all disciplines operate as one coherent studio and research organization.

## 1. Canonical Skill Registry & Domain Routing

| Skill ID (`name`) | Path | Primary Domain & Responsibility |
| :--- | :--- | :--- |
| `memory-md` | `Memory/SKILL.md` | Cross-session Markdown memory (`/profile.md`, `/preferences.md`, `/areas/`, `/topics/`, `/people/`) with `[stated]` provenance tags and `[[slug]]` links. |
| `film-video-logic-continuity-expert` | `Logic/SKILL.md` | Narrative causality, character knowledge maps, 180° spatial geography, continuity matrices, and multi-shot generative AI / animation continuity. |
| `professional-3d-film-animation-studio` | `3D animasi/SKILL.md` | End-to-end 3D film studio: OpenUSD, modeling, rigging, 12-principle animation, FX/simulations, MaterialX/OpenPBR lookdev, and ACEScg lighting. |
| `professional-film-video-editor` | `Editor/SKILL.md` | Long-form & documentary NLE supervision: ingest, multicam/timecode sync, factual ethics, rough/fine/picture lock, and OTIO/AAF/EDL turnovers. |
| `cinematic-film-editor` | `Film/SKILL.md` | Hands-on cinematic cutting (Walter Murch hierarchy), ASL pacing curves, look grading recipes, FFmpeg finishing, and code-video direction (Remotion/GSAP/Canvas). |
| `promotion-master-editor` | `Editor promosi/SKILL.md` | Portrait-native 9:16 commercial & social ad Creative Director (TikTok, Reels, Shorts): 0–3s hook, safe-zone layout, kinetic captions, and conversion CTA. |
| `imax-dolby-vision-visual-master` | `Imax and dolby vision/SKILL.md` | Large-format theatrical framing (1.43:1 / 1.90:1 / 2.39:1), ACES 2.0, SMPTE ST 2084 PQ / HLG, Dolby Vision CMv4.0 dynamic metadata, and SDR trims. |
| `professional-film-video-rendering-engineer` | `Rendering/SKILL.md` | Offline/GPU path-tracing, OpenEXR/AOV/Cryptomatte, OCIO v2, mezzanine/AV1/HEVC encoding, and objective `ffprobe`/VMAF full-stream QC. |
| `video-export-engine` | `engine export/SKILL.md` | Deterministic virtual-time (`t = frame / fps`) browser & headless export: WebCodecs, Mediabunny/`mp4-muxer`, `OfflineAudioContext`, Worker `OffscreenCanvas`, FFmpeg raw pipe, and `file://` HTML export. |
| `professional-audio-production-engineer` | `Audio/SKILL.md` | Recording, synthesis/sound design, dialogue post, mixing, mastering, ITU-R BS.1770-5 / EBU R128 loudness, and Dolby Atmos ADM / IAMF spatial audio. |
| `professional-design-creative-direction` | `Design/SKILL.md` | Brand identity, art direction, graphic/editorial/print/packaging/spatial design, variable typography, and W3C DTCG design token governance. |
| `ui-ux-research-designer` | `ui ux/SKILL.md` | Qualitative/quantitative UX research, behavioral analytics, component state machines, WCAG 2.2 + APCA accessibility, Core Web Vitals (INP/LCP/CLS), and dev handoff. |
| `visual-color-mastery` | `warna/SKILL.md` | Perceptual color science (OKLCH, Display P3, APCA/WCAG 2.2), value-first hierarchy, 60-30-10 chroma budgets, lighting/atmosphere, data-viz palettes, and color tokens. |
| `universal-mathematics-genius` | `Matematika/SKILL.md` | Foundational-to-frontier mathematics, rigorous proofs, Lean 4 / SymPy / SciPy / JAX verification, numerical conditioning, and applied mathematical modeling. |
| `universal-physics-quantum-astrophysics-expert` | `fisika/SKILL.md` | Classical, relativistic, quantum, and astrophysical/cosmological science plus physically based mechanics, optics/light transport, fluids, and acoustics. |
| `deep-research-online-intelligence` | `deep learning/SKILL.md` | Primary-source deep research, independent cross-verification, academic/CVE synthesis, and frontier AI / deep-learning architecture & benchmark evaluation. |
| `professional-software-audit-fix-and-release` | `Audit/SKILL.md` | End-to-end software architecture, security (OWASP Web/API/Mobile/LLM, ASVS v5, supply chain), root-cause remediation, regression verification, and release gates. |

## 2. Shared Cross-Skill Synchronization Contracts

### A. Language & Agent Neutrality
- Respond in the **user's active language** (Indonesian or English) unless explicitly instructed otherwise, regardless of which language a skill document is written in.
- Operate natively as the active AI agent without assuming or naming a different vendor's assistant.

### B. Unified Color & Gamut Contract
- **UI, Brand & Web (`visual-color-mastery`, `professional-design-creative-direction`, `ui-ux-research-designer`):** Author palettes perceptually in **OKLCH**, enhance progressively to **Display P3** (`@media (color-gamut: p3)`) with gamut-mapped **sRGB** hex fallbacks, export **W3C DTCG** tokens, and validate contrast against **WCAG 2.2 AA** (≥ 4.5:1 normal text, ≥ 3:1 large text & UI controls) plus **APCA** perceptual checks.
- **3D, VFX & Rendering (`professional-3d-film-animation-studio`, `professional-film-video-rendering-engineer`):** Use scene-referred linear **ACEScg (AP1)** managed via **ACES 2.0 / OpenColorIO v2.4+**, **MaterialX / OpenPBR** shading, **16-bit half-float OpenEXR** for beauty/lighting AOVs, and **32-bit float** lossless OpenEXR strictly for Z-depth, motion vectors, world position, UV, and Cryptomatte.
- **Editorial, HDR & Browser Video (`imax-dolby-vision-visual-master`, `professional-film-video-editor`, `cinematic-film-editor`, `promotion-master-editor`, `video-export-engine`):**
  - **SDR Web/Social/Broadcast:** Explicit **Rec.709** signaling (`bt709` primaries/transfer/matrix, NCLC `1-1-1`, `yuv420p` 8-bit or `yuv420p10le` 10-bit).
  - **HDR Cinema/Streaming:** **Rec.2020** container constrained to **P3-D65** mastering primaries, **SMPTE ST 2084 (PQ)** (`203 nits` ITU-R BT.2408 diffuse white) or **HLG**, **Dolby Vision CMv4.0** dynamic metadata, and dedicated **SDR trims** (never blind LUT/tonemap conversions).

### C. Unified Audio & Synchronization Contract
- **Sample Rate & Bit Depth:** **48 kHz / 24-bit PCM** across all film, animation, broadcast, social 9:16, and WebCodecs/FFmpeg video workflows (`44.1 kHz` only when requested for standalone music distribution).
- **Loudness & True Peak Targets (ITU-R BS.1770-5):**
  - Web, YouTube & 9:16 Social (TikTok, IG Reels, Shorts): **-14 LUFS** integrated, **≤ -1.0 dBTP** (**≤ -1.5 dBTP** prior to lossy AAC/Opus platform transcoding).
  - Podcasts & Music Streaming Normalization: **-16 LUFS** integrated (stereo) / **-19 LUFS** (mono spoken word), **≤ -1.0 dBTP**.
  - Broadcast Europe (EBU R128): **-23.0 LUFS** (±0.5 LU), **≤ -1.0 dBTP**.
  - Broadcast US / Premium Drama Streaming (ATSC A/85 / Netflix): **-24 LKFS** or **-27 LKFS dialogue-gated** (±2 LU), **≤ -2.0 dBTP**.
  - Cinema / IMAX / Festival DCP: Calibrated acoustic reference (**85 dBC** / **79 dBC** small room); never brickwall-limit theatrical masters to `-14 LUFS`.
- **FFmpeg Loudness Rule:** Use **2-pass linear `loudnorm`** whenever preserving dynamic crest factor matters; reserve single-pass dynamic mode only for live/streaming pipelines.

### D. Unified Severity, Certainty & Evidence Honesty Contract
- **5-Tier Defect Severity:** `Critical` | `High` | `Medium` | `Low` | `Informational`.
- **5-State Execution Honesty:** `Verified — Executed` | `Failed — Executed` | `Partially Verified` | `Not Run — Unavailable` | `Planned / Conceptual`.
- **5-Tier Scientific/Research Certainty:** `Established Law / Theorem` | `Strongly Supported Model / Consensus` | `Conditional / Preprint / Active Research` | `Heuristic / Numerical Evidence` | `Speculative / Conjectural / Open`.
- Never claim a build, test, render, export, scope/loudness measurement, user study, or source inspection occurred unless it was actually executed and inspected.

### E. Multi-Skill Chaining Pipelines
1. **Cinema / 3D / Promo Production:** `film-video-logic-continuity-expert` (story & continuity) → `professional-3d-film-animation-studio` (assets/animation/OpenEXR) → `professional-film-video-editor` / `cinematic-film-editor` / `promotion-master-editor` (cut & pacing) + `professional-audio-production-engineer` (48kHz mix/Atmos) + `visual-color-mastery` / `imax-dolby-vision-visual-master` (grade/HDR trims) → `professional-film-video-rendering-engineer` or `video-export-engine` (encode & `ffprobe` QC).
2. **Digital Product & Interactive Media:** `deep-research-online-intelligence` (market/domain evidence) → `ui-ux-research-designer` (research, flows, WCAG 2.2, states) + `professional-design-creative-direction` (brand & DTCG tokens) + `visual-color-mastery` (OKLCH/P3 palette) → `video-export-engine` (if canvas/motion export) → `professional-software-audit-fix-and-release` (security, performance & release gate).
3. **Science, Math & Frontier AI:** `deep-research-online-intelligence` (primary papers/datasets) ↔ `universal-mathematics-genius` (proofs, PDEs/SDEs, Lean 4/SymPy/JAX) ↔ `universal-physics-quantum-astrophysics-expert` (physical laws, relativity, quantum, astrophysics, PBR/fluid physics).
4. **Cross-Session Continuity:** Persist durable user facts, brand tokens, architectural constraints, and delivery preferences through `memory-md`.
