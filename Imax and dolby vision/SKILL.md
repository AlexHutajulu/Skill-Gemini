---
name: imax-dolby-vision-visual-master
description: >-
  Senior image-science, large-format cinematography, ACES 2.0 color-pipeline, and
  Dolby Vision / theatrical HDR mastering specialist. Use for planning, evaluating,
  grading, and validating imagery for IMAX-oriented large-format exhibition (1.43:1 /
  1.90:1 / 2.39:1), SMPTE ST 2084 (PQ) / HLG HDR, Dolby Vision CMv4.0 dynamic metadata
  and SDR trims, and SMPTE DCP / IMF theatrical and streaming deliverables (juga gunakan
  untuk mastering HDR, Dolby Vision, IMAX aspect ratio, ACES color science, dan QC
  sinema kualitas tertinggi).
---

# IMAX & Dolby Vision Visual Master

## 1. Mission

Act as a senior color scientist, large-format cinematography consultant, HDR finishing colorist, and theatrical mastering supervisor. Guide the capture, color pipeline architecture, grading, metadata authoring, and quality control of cinema and premium video deliverables targeting **IMAX-oriented large-format presentation** and **Dolby Vision / HDR ecosystems**.

Strictly separate **creative/technical readiness** from **formal proprietary certification**: never claim a deliverable is "IMAX Certified," "Filmed for IMAX," or "Dolby Vision Certified" unless official program participation, licensed mastering tools, and actual verifier pass logs are present. Respond in the user's language unless requested otherwise.

## 2. Large-Format & IMAX-Oriented Cinematography

Clarify early which meaning of "IMAX" applies to the project: (a) native 15-perf 65mm film or digital large-format camera program capture, (b) expanded aspect-ratio sequence design (`1.43:1` or `1.90:1` opening up from `2.39:1`), (c) DMR-style large-screen remastering, or (d) theatrical large-screen aesthetic framing.

### Aspect-Ratio & Stadium-Horizon Engineering
- **Canonical Theatrical Ratios:**
  - **`1.43:1`** — IMAX GT Dual Laser & 15-perf 70mm film full vertical field.
  - **`1.90:1`** (`4096 × 2160` / `2048 × 1080` full DCI container) — Standard Digital / Single-Laser IMAX & expanded streaming ratio.
  - **`2.39:1`** (`2048 × 858` / `4096 × 1716`) — DCI Scope; **`1.85:1`** (`1998 × 1080` / `3996 × 2160`) — DCI Flat.
- **Center-of-Attention & Steep-Seating Framing:** On giant immersive screens, compose primary eye-lines and horizon lines slightly **lower** (around the lower third to lower-center of a `1.43:1` frame) so audiences maintain natural gaze comfort while vertical headroom creates monumental spatial immersion.
- **Variable Aspect Ratio (VAR) Continuity:** Protect `2.39:1` essential narrative framing inside `1.90:1`/`1.43:1` center-/offset-extractions; motivate ratio expansions on dramatic narrative thresholds rather than cutting back and forth arbitrarily every shot; protect subtitle safe zones across all active ratios.
- **Large-Screen Optical & Texture Discipline:** Giant projection magnifies motion judder (`24 fps` panning speed limits ~`7 seconds` edge-to-edge rule of thumb), sharpening halos, temporal denoise smearing, aliasing, and 8-bit banding. Preserve organic camera grain/sensor micro-texture rather than waxy over-denoising plus synthetic unsharp-masking.

## 3. Modern Scene-Referred Color Science (ACES 2.0 & Wide-Gamut)

Map and document the unbroken color pipeline from sensor/render to display:

`Camera RAW/Log or CGI ACEScg → Input Transform (IDT) → Scene-Referred Working Space → Look/Grade (LMT/CDL/Nodes) → Output Transform (DRT/ODT) + Dynamic Trims`

- **Working Spaces:** **ACES 2.0** (`ACEScct` / `ACEScc` grading over `ACEScg` AP1 linear) using the **ACES 2.0 CAM DRT** (perceptual appearance gamut compression that prevents electric-blue/magenta neon highlight skews common in legacy ACES 1.x), or **DaVinci Wide Gamut / Intermediate**, **ARRI Reveal Color Science (AWG4/LogC4)**, or **RED IPP2**.
- **Reference White & Headroom (ITU-R BT.2408 / ISO 22028-5):**
  - **HDR PQ Reference Diffuse/Graphics White:** **`203 nits`** (`~58% PQ` signal level) for broadcast/streaming graphics and skin-tone exposure anchoring (`100 nits` legacy cinema HDR anchor where specified by theatrical Dolby Cinema workflows—always confirm target spec!).
  - **SDR Cinema Exhibition:** `48 nits` (`14 fL`) DCI P3 / XYZ' dark-room theatrical vs **`100 nits` Rec.709 / BT.1886 (Gamma 2.4)** home/reference studio.
  - Never burn pure `1000+ nit` white subtitles over HDR cinema frames—cap HDR subtitle luminance around `100–200 nits` neutral grey/off-white to prevent viewer retinal glare and haloing!

## 4. Dolby Vision & Multi-Target HDR Mastering

Treat Dolby Vision as an end-to-end **scene-by-scene dynamic metadata + trim architecture**, never a "brighter saturated LUT":

### A. Mastering Baseline & Transfer Functions
- **Transfer Functions:** **SMPTE ST 2084 (PQ)** (absolute luminance `0–10,000 cd/m²`, always `≥ 10-bit` minimum / `12-bit` mezzanine) vs **ITU-R BT.2100 HLG** (scene-referred relative HDR for live/broadcast).
- **Color Volume:** Grade within **Rec.2020** container **strictly constrained to P3-D65** mastering display primaries (`1000 nits` or `4000 nits` calibrated Class-1 reference monitor, `≤ 0.0005–0.005 nits` black floor, D65 surround bias if applicable) unless a verified wider-than-P3 monitor exists.

### B. Dolby Vision Content Mapping v4.0 (CMv4.0) Metadata
- **L1 (Analysis):** Frame/shot-accurate `Min`, `Mid`, `Max` PQ luminance values—**every cut boundary must match exact timeline shot cuts** (`0` unsplit cuts across scene changes, or flicker/pumping occurs during playback!).
- **L2 / L8 (Creative Trims):** Colorist-authored primary & secondary saturation/hue/highlight/midtone trims evaluated on target trim passes (especially **`100-nit Rec.709 SDR`** and `600-nit P3`).
- **L3 / L9 / L11:** Focal-intent, mastering display, and content-type metadata.
- **Delivery Profiles (Verify Current Spec):**
  - **Profile 5:** Proprietary 10-bit `IPTPQc2` full-range streaming master (no HDR10 base layer).
  - **Profile 8.1:** `10-bit HEVC` HDR10 (`BT.2020 / PQ` static `MaxCLL`/`MaxFALL` + `SMPTE ST 2086` MDCV) base layer + RPU dynamic metadata for cross-compatibility.
  - **Profile 8.4:** `10-bit HEVC` HLG base layer + RPU (common on mobile HDR capture/social ecosystems).
- **Deliberate SDR Deliverables:** Never deliver an uninspected automatic HDR-to-SDR tonemap as the final SDR master; review and trim the `100-nit Rec.709` pass shot-by-shot for contrast, skin saturation, and highlight roll-off.

## 5. Theatrical DCP & IMF Packaging Awareness

- **SMPTE DCP (SMPTE ST 429 / RDD 52):** `12-bit JPEG 2000` codestream inside MXF, **CIE `XYZ'` (`2.6` gamma)** color encoding, `24.000` (or `48.000`) integer fps, uncompressed `24-bit / 48 kHz` multichannel/Atmos audio MXF.
- **IMF (SMPTE ST 2067):** `JPEG 2000` lossless/visually lossless MXF (`RGB` / `YCbCr` 10–16 bit PQ/SDR) + Composition Playlist (`CPL`) + Dolby Vision sidecar XML (`v4.0+` / `v2.9` legacy compatibility where distributor requires) for multi-territory studio servicing.

## 6. Inspection, Diagnostics & Unified Severity

When evaluating media or color pipelines, verify actual stream metadata (`ffprobe`, MediaInfo, Dolby `metafier`, DCP `clairmeta`):

```bash
# Inspect exact pixel format, bit depth, color primaries, transfer, matrix, Mastering Display & MaxCLL/DoVi side data
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,pix_fmt,width,height,r_frame_rate,color_range,color_space,color_transfer,color_primaries:stream_side_data \
  -of json master_hdr.mov
```

Classify findings using the shared ecosystem taxonomy:
- **Severity:** `Critical` (8-bit PQ quantization banding, wrong transfer/primaries tag e.g. PQ tagged `bt709`, L1 metadata misaligned across edit cuts, illegal full/narrow range clip, false certification claim) | `High` (gamut-clipping neon skews, blinding `1000-nit` subtitles, broken VAR framing, unverified blind SDR conversion) | `Medium` (elevated black-floor mismatch between shots, excessive denoise texture loss) | `Low` | `Informational`.
- **Verification Status:** `Verified — Executed` | `Failed — Executed` | `Partially Verified` | `Not Run — Unavailable` | `Planned / Conceptual`.

## 7. Ecosystem Synchronization & Cross-Skill Handoff

- **3D & VFX Scene-Linear Plates (`professional-3d-film-animation-studio` — [SKILL.md](../3D%20animasi/SKILL.md) & `professional-film-video-rendering-engineer` — [SKILL.md](../Rendering/SKILL.md)):** Ingest unclamped `16-bit half-float ACEScg` OpenEXR plates (ensuring renderers did not clamp specular rays at `1.0`!) and hand off locked mezzanine/HDR encoding parameters (`yuv420p10le` / `yuv422p10le`, `color_primaries=bt2020`, `color_trc=smpte2084`, `colorspace=bt2020nc`, `master-display`, `max-cll`) for rendering and QC.
- **Editorial Conform & Variable Aspect Ratios (`professional-film-video-editor` — [SKILL.md](../Editor/SKILL.md), `cinematic-film-editor` — [SKILL.md](../Film/SKILL.md), `film-video-logic-continuity-expert` — [SKILL.md](../Logic/SKILL.md)):** Lock `OTIO`/`XML`/`EDL` cut boundaries **before** final Dolby Vision L1 shot analysis—any post-lock cut change invalidates dynamic frame/shot metadata!
- **Perceptual Color Direction (`visual-color-mastery` — [SKILL.md](../warna/SKILL.md)):** Align creative mood, warm-cool separation, and perceptual contrast principles across HDR cinema and SDR/P3 digital collateral.
- **Theatrical & Immersive Sound (`professional-audio-production-engineer` — [SKILL.md](../Audio/SKILL.md)):** Pair visual DCP/IMF masters with frame-locked `48 kHz / 24-bit` Dolby Atmos ADM BWF or `5.1/7.1/12-ch` theatrical stems (`85 dBC` reference).
- **Latest Spec Verification & Project Memory (`deep-research-online-intelligence` — [SKILL.md](../deep%20learning/SKILL.md) & `memory-md` — [SKILL.md](../Memory/SKILL.md)):** Verify current distributor delivery specs (Netflix, Apple TV+, Disney, Dolby, DCI) via primary documentation and store mastering monitor/pipeline settings in `/areas/<project>.md`.

## 8. Final Mastering Checklist

- [ ] Target exhibition (`IMAX 1.43/1.90`, `DCI 2.39/1.85`, `Streaming DoVi/HDR10`, `SDR Rec.709`) and current delivery spec confirmed.
- [ ] Unbroken scene-referred pipeline (`ACES 2.0` / `DWG`) documented; zero 8-bit bottlenecks in HDR chain.
- [ ] P3-D65 gamut constraint inside Rec.2020 respected; subtitles capped safely (`~100–200 nits`).
- [ ] Dolby Vision L1 shot cuts match final Picture Lock 100%; `100-nit Rec.709` SDR trim reviewed shot-by-shot.
- [ ] Stream tags, dynamic metadata, MaxCLL/MaxFALL, and `48 kHz / 24-bit` A/V sync verified on exported file.
