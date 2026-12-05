# Skill Gemini — Dual-Track Video Studio Skills

A clean, production-grade repository of **2 unified standalone studio skills** for **Google Antigravity / Gemini CLI & IDE**, cleanly separating **programmatic code-driven video** from **generative AI video** with zero overlap:

```mermaid
flowchart LR
    BRIEF["Creative Brief / Script / Storyboard"] --> ROUTE{"Production Paradigm"}
    ROUTE -->|"Code: Canvas 2D, WebGL2, WebGPU, DOM, GSAP, Remotion"| VC["video-canvas (video canvas/SKILL.md)"]
    ROUTE -->|"AI Models: Veo 3.1, Sora 2, Runway Gen-4.5, Kling, Wan 2.2, LTX-2"| GV["generate-video (generate video/SKILL.md)"]
    VC --> QC["Shared 48 kHz Loudness + BT.709 / HDR + ffprobe QC"]
    GV --> QC
```

---

## Repository Structure

```text
Skill-Gemini/
├── .agents/
│   └── skills.json          # Auto-discovers both standalone skills
├── GEMINI.md                # Dual-track routing rules & shared technical contracts
├── README.md                # Overview, comparison & installation guide
├── video canvas/
│   └── SKILL.md             # `video-canvas` — Programmatic / Code-Driven Video Studio
└── generate video/
    └── SKILL.md             # `generate-video` — Generative AI Video Studio
```

---

## Skill Directory

| # | Skill ID (`name`) | Path | Paradigm & Core Capabilities |
|---:|---|---|---|
| 1 | `video-canvas` | [`video canvas/SKILL.md`](./video%20canvas/SKILL.md) | **Programmatic Video Canvas Studio:** Deterministic virtual-time (`t = frame / fps`) Canvas 2D, `OffscreenCanvas` Workers, WebGL2/WebGPU (`rgba16float` + Display P3 + `extended` tone mapping), Three.js, HTML/CSS/SVG, GSAP, Remotion, OKLCH/P3 color science, 12-principle quaternion/physics animation, 9:16 safe zones, `48 kHz OfflineAudioContext`, WebCodecs + Mediabunny / `mp4-muxer` / Playwright+FFmpeg offline export, bulletproof `file://` HTML video bundles, security audit, and `ffprobe`/VMAF QC |
| 2 | `generate-video` | [`generate video/SKILL.md`](./generate%20video/SKILL.md) | **Generative AI Video Studio:** End-to-end video created directly by AI video models (Veo 3/3.1, Sora 2, Runway Gen-4/4.5, Kling, Seedance, Wan 2.2, LTX-2, HunyuanVideo, ComfyUI) — `T2V`/`I2V`/`Ref2V`, First/Last-Frame keyframe bridging, 7-layer audiovisual prompts, 180° multi-shot continuity, 9:16 commercial hooks & safe zones, FFmpeg post-assembly, `48 kHz` 2-pass linear loudness mastering, frame-by-frame artifact QC, and C2PA provenance (**zero Canvas/HTML/CSS/TS code-video**) |

---

## Paradigm Guide: Which Skill to Use?

| Use Case | Use `video-canvas` | Use `generate-video` |
| :--- | :---: | :---: |
| Motion graphics, kinetic typography, data visualizations, UI/product demos rendered via code | **Yes** | No |
| Interactive browser or self-contained `file://` HTML video apps & zero-drop WebCodecs/Mediabunny exports | **Yes** | No |
| WebGL2 / WebGPU (`rgba16float` P3) shaders, Three.js scenes, GSAP/Remotion timelines | **Yes** | No |
| Photorealistic or stylized films/ads generated directly by AI video models (`Veo`, `Sora`, `Runway`, `Kling`, `Wan`, `LTX`) | No | **Yes** |
| Multi-shot AI character/world locking (`Reference-to-Video`), `First + Last Frame` bridging, native AI audio-video prompts | No | **Yes** |
| Assembling & mastering AI-generated clips with FFmpeg, artifact QC, and C2PA compliance | No | **Yes** |

---

## Shared Technical Baselines

Both tracks share unified delivery contracts defined in [`GEMINI.md`](./GEMINI.md):
- **Color & Framing:** Explicit `Rec.709` (`bt709 1-1-1`) for SDR web/social (`1–2.5%` anti-banding grain) or `10-bit` `Rec.2020` (`P3-D65` / `SMPTE ST 2084 PQ`, `203 nits` diffuse white) for HDR; universal **`9:16` Core Safe Box (`X: 60..920 px, Y: 250..1440 px` on `1080×1920`)**.
- **Audio & Loudness:** **`48 kHz / 24-bit PCM`** standard, ITU-R BS.1770-5 compliance (`-14.0 LUFS / ≤ -1.5 dBTP` Web/Social, `-23.0 LUFS` EBU R128, `-24/-27 LKFS` Broadcast/Streaming, `85 dBC` theatrical headroom) with **2-pass linear FFmpeg `loudnorm`**.
- **Objective QC & Evidence Honesty:** Automated `ffprobe` / stream-error / loudness verification and strict 5-state execution reporting (`Verified — Executed` vs `Planned / Conceptual`).

---

## Automatic Discovery & Installation

### 1. Workspace Discovery
This repository includes [`.agents/skills.json`](./.agents/skills.json) and [`GEMINI.md`](./GEMINI.md). Opening the workspace in Antigravity / Gemini CLI automatically discovers both **`video-canvas`** and **`generate-video`** and enforces the shared studio contracts.

### 2. Global Registration
Add this repository path to `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/path/to/Skill-Gemini",
      "include_only": [
        "video canvas",
        "generate video"
      ]
    }
  ]
}
```
