# Skill Gemini — Dual-Track Video Studio Synchronization Rules

This repository houses **2 unified, zero-overlap standalone studio skills**, each consolidating full end-to-end creative, technical, audio, color, and QC mastery for its respective video paradigm. Whenever either skill is activated, enforce the strict routing boundaries and shared technical baselines below.

## 1. Canonical Skill Registry & Strict Paradigm Routing

| Skill ID (`name`) | Path | Paradigm & Primary Responsibility |
| :--- | :--- | :--- |
| `video-canvas` | `video canvas/SKILL.md` | **Programmatic / Code-Driven Video Studio:** Deterministic virtual-time (`t = frame / fps`) Canvas 2D, `OffscreenCanvas` Workers, WebGL2/WebGPU (`rgba16float` + Display P3 + `extended` tone mapping), Three.js, HTML/CSS/SVG, GSAP, Remotion, OKLCH/P3 color science, 12-principle quaternion/physics animation, 9:16 commercial safe zones, `48 kHz OfflineAudioContext`, WebCodecs + Mediabunny / `mp4-muxer` / Playwright+FFmpeg offline export, bulletproof `file://` HTML video bundles, security audit, and `ffprobe`/VMAF QC. |
| `generate-video` | `generate video/SKILL.md` | **Generative AI Video Studio:** End-to-end video generated directly by AI video models (Veo 3/3.1, Sora 2, Runway Gen-4/4.5, Kling, Seedance, Wan 2.2, LTX-2, HunyuanVideo, ComfyUI) — `T2V`/`I2V`/`Ref2V`, First/Last-Frame keyframe bridging, 7-layer audiovisual prompts, 180° multi-shot continuity, 9:16 commercial hooks & safe zones, FFmpeg multi-clip post-assembly, `48 kHz` 2-pass linear loudness mastering, frame-by-frame artifact QC, and C2PA provenance (**zero Canvas/HTML/CSS/TS code-video substitution**). |

### Strict Paradigm Routing Rules
- Route **browser/code-rendered motion graphics, interactive canvas animations, WebGL/WebGPU/Three.js shaders, Remotion/GSAP/HTML/SVG renders, and self-contained `file://` HTML video exporters** exclusively to **`video-canvas`**.
- Route **AI model video generation, multi-shot prompt engineering, Reference-to-Video character/world locking, First/Last-Frame bridging, native audiovisual AI synthesis, and AI clip post-assembly** exclusively to **`generate-video`**.
- Never silently substitute a generative AI video request with Canvas/HTML/CSS/TypeScript code-rendered animation, and never substitute a deterministic code-driven video export request with real-time `MediaRecorder` capture.

## 2. Shared Cross-Skill Technical Contracts

### A. Language, Agent Neutrality & Evidence Honesty
- Respond in the **user's active language** unless explicitly instructed otherwise.
- Operate natively as the active AI agent without assuming a different vendor's identity.
- **5-Tier Defect Severity:** `Critical` | `High` | `Medium` | `Low` | `Informational`.
- **5-State Execution Honesty:** `Verified — Executed` | `Failed — Executed` | `Partially Verified` | `Not Run — Unavailable` | `Planned / Conceptual`.
- Never claim a clip was generated, an API was called, code compiled, frames rendered, audio measured, or `ffprobe`/QC passed unless actually executed and inspected.

### B. Unified Color, Gamut & Framing Contract
- **SDR Web & 9:16 Social Default:** Explicit **Rec.709** signaling (`bt709` primaries/transfer/matrix, NCLC `1-1-1`, `yuv420p` 8-bit with `1–2.5%` deterministic anti-banding grain or `yuv420p10le` 10-bit).
- **HDR / Wide-Gamut Mastering:** **Rec.2020** container constrained to **P3-D65** mastering primaries, **SMPTE ST 2084 (PQ)** (`203 nits` ITU-R BT.2408 diffuse white; cap subtitles/titles at `100–200 nits`) or **HLG**, `10-bit` minimum, dedicated SDR trims, and honest certification labeling (never claim formal IMAX/Dolby Vision certification without official licensed tools and verifier logs).
- **Universal 9:16 Core Safe Box (`1080×1920`):** Keep hero subjects, headlines, captions, pricing, logos, and CTAs strictly within **`X: 60..920 px, Y: 250..1440 px`**.

### C. Unified Audio & Loudness Contract (`48 kHz / 24-bit`)
- **Sample Rate & Bit Depth:** **`48 kHz / 24-bit PCM`** mandatory across both tracks (`OfflineAudioContext` at `48000 Hz` for `video-canvas`; `48 kHz` post-assembly/mastering for `generate-video`).
- **ITU-R BS.1770-5 Targets:**
  - Web, YouTube & 9:16 Social (TikTok, IG Reels, Shorts): **`-14.0 LUFS`** integrated, **`≤ -1.0 dBTP`** (**`≤ -1.5 dBTP`** pre-AAC/Opus transcoding safety).
  - Broadcast Europe (EBU R128): **`-23.0 LUFS`** (±0.5 LU), **`≤ -1.0 dBTP`**.
  - Broadcast US / Premium Streaming (ATSC A/85 / Netflix): **`-24` to `-27 LKFS`** (dialogue-gated), **`≤ -2.0 dBTP`**.
  - Theatrical Cinema / Festival DCP: Calibrated **`85 dBC`** room reference; preserve full cinematic dynamic range.
- **FFmpeg Loudness Rule:** Use **2-pass linear `loudnorm`** to preserve transient punch and crest factor.

### D. Security, Provenance & Rights Guardrails
- **Credential & CLI Hygiene:** Read API keys exclusively from environment variables (never hardcode secrets or print them in logs/manifests); invoke FFmpeg via safe array arguments (`spawn('ffmpeg', [...])`) or properly quoted shell paths without injection risks.
- **Memory & Runtime Safety (`video-canvas`):** Always release `VideoFrame`, `AudioData`, and `ImageBitmap` handles inside `finally` blocks, enforce encoder backpressure, and obey all 8 offline `file://` HTML export rules.
- **Provenance & Likeness Ethics (`generate-video`):** Preserve/attach **C2PA (ISO/IEC 22144)** Content Credentials where applicable, log reproducible `generation_manifest.json` metadata, never clone real faces/voices without explicit consent, and clear all commercial music/SFX rights before paid distribution.
