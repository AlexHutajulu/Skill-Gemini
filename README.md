# Skill Gemini — Unified 17-Skill Specialist Ecosystem

Koleksi **17 skill spesialis tingkat lanjut** yang terstandarisasi, mutakhir, dan tersinkronisasi penuh satu sama lain untuk **Google Antigravity / Gemini CLI & IDE**. Mencakup pipeline sinema & animasi 3D, editing film & iklan vertikal 9:16, mastering IMAX & Dolby Vision, audio engineering, desain kreatif & UI/UX, ilmu warna OKLCH, engine export video deterministik, matematika, fisika & astrofisika, riset mendalam & AI/deep learning, audit rilis perangkat lunak, serta manajemen memori lintas-sesi.

---

## Arsitektur Ekosistem & Alur Sinkronisasi

```mermaid
flowchart TD
    MEM["memory-md<br/>(Persistent Context & Project Rules)"]
    RES["deep-research-online-intelligence<br/>(Primary Sources & Frontier AI Research)"]

    subgraph SCIENCE["Sains & Fondasi Matematis"]
        MATH["universal-mathematics-genius"]
        PHYS["universal-physics-quantum-astrophysics-expert"]
    end

    subgraph DESIGN["Desain, UX & Ilmu Warna"]
        DES["professional-design-creative-direction"]
        UIUX["ui-ux-research-designer"]
        COL["visual-color-mastery (OKLCH / P3)"]
    end

    subgraph CINEMA["Sinema, Animasi 3D, Audio & Post-Production"]
        LOG["film-video-logic-continuity-expert"]
        ANIM["professional-3d-film-animation-studio"]
        NLE["professional-film-video-editor"]
        FILM["cinematic-film-editor"]
        PROMO["promotion-master-editor (9:16)"]
        AUD["professional-audio-production-engineer"]
        HDR["imax-dolby-vision-visual-master"]
        REND["professional-film-video-rendering-engineer"]
        EXP["video-export-engine (WebCodecs / FFmpeg)"]
    end

    AUD_SW["professional-software-audit-fix-and-release<br/>(Security, QA & Release Gate)"]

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

## Daftar 17 Skill

| # | Folder | Skill ID (`name`) | Fokus Utama |
|---:|---|---|---|
| 1 | [`3D animasi`](./3D%20animasi/SKILL.md) | `professional-3d-film-animation-studio` | Studio film animasi 3D end-to-end: OpenUSD, modeling, rigging, 12 prinsip animasi, simulasi FX, MaterialX/OpenPBR, ACEScg lighting, compositing |
| 2 | [`Audio`](./Audio/SKILL.md) | `professional-audio-production-engineer` | Recording, sound design, dialogue post, mixing, mastering, ITU-R BS.1770-5 / EBU R128, Dolby Atmos ADM / IAMF spatial audio |
| 3 | [`Audit`](./Audit/SKILL.md) | `professional-software-audit-fix-and-release` | Audit arsitektur, keamanan (OWASP Web/API/Mobile/LLM, ASVS v5), perbaikan root-cause, regresi, dan release gate |
| 4 | [`Design`](./Design/SKILL.md) | `professional-design-creative-direction` | Brand identity, art direction, desain grafis/editorial/cetak/spasial, variable typography, W3C DTCG design tokens |
| 5 | [`Editor`](./Editor/SKILL.md) | `professional-film-video-editor` | Supervisi NLE film panjang & dokumenter: media management, multicam sync, etika faktual, picture lock, turnover OTIO/AAF/EDL |
| 6 | [`Editor promosi`](./Editor%20promosi/SKILL.md) | `promotion-master-editor` | Creative Director iklan vertikal 9:16 (TikTok, Reels, Shorts): hook 0–3 dtk, matriks safe-zone, kinetic typography, CTA konversi |
| 7 | [`Film`](./Film/SKILL.md) | `cinematic-film-editor` | Seni cutting emosional (Walter Murch), kurva ASL pacing, resep color look, FFmpeg finishing, dan direksi video berbasis kode (Remotion/GSAP/Canvas) |
| 8 | [`Imax and dolby vision`](./Imax%20and%20dolby%20vision/SKILL.md) | `imax-dolby-vision-visual-master` | Sinematografi format besar (1.43:1 / 1.90:1 / 2.39:1), ACES 2.0, SMPTE ST 2084 PQ / HLG, Dolby Vision CMv4.0 & SDR trims |
| 9 | [`Logic`](./Logic/SKILL.md) | `film-video-logic-continuity-expert` | Kausalitas naratif, peta pengetahuan karakter, geografi kamera 180°, matriks kontinuitas, dan konsistensi multi-shot video AI/animasi |
| 10 | [`Matematika`](./Matematika/SKILL.md) | `universal-mathematics-genius` | Matematika fondasional hingga riset mutakhir, pembuktian ketat, verifikasi Lean 4 / SymPy / SciPy / JAX, pemodelan terapan |
| 11 | [`Memory`](./Memory/SKILL.md) | `memory-md` | Hub memori Markdown lintas-sesi & lintas-skill (`/profile.md`, `/preferences.md`, `/areas/`, `/topics/`, `/people/`) bertag `[stated]` |
| 12 | [`Rendering`](./Rendering/SKILL.md) | `professional-film-video-rendering-engineer` | Pipeline rendering offline/GPU, OpenEXR/AOV/Cryptomatte, OCIO v2, encoding ProRes/AV1/HEVC, dan QC objektif `ffprobe`/VMAF |
| 13 | [`deep learning`](./deep%20learning/SKILL.md) | `deep-research-online-intelligence` | Deep research sumber primer, verifikasi silang independen, sintesis ilmiah/CVE, serta evaluasi arsitektur & benchmark AI / Deep Learning |
| 14 | [`engine export`](./engine%20export/SKILL.md) | `video-export-engine` | Engine export video offline deterministik (`t = frame / fps`): WebCodecs, Mediabunny, Worker `OffscreenCanvas`, FFmpeg pipe, HTML mandiri `file://` |
| 15 | [`fisika`](./fisika/SKILL.md) | `universal-physics-quantum-astrophysics-expert` | Fisika klasik, relativitas, kuantum, astrofisika & kosmologi modern (JWST, LVK, PTA, EHT, DESI), serta fisika simulasi cahaya/fluida/akustik |
| 16 | [`ui ux`](./ui%20ux/SKILL.md) | `ui-ux-research-designer` | Riset UX kualitatif/kuantitatif, analitik perilaku, state komponen lengkap, WCAG 2.2 + APCA, Core Web Vitals (INP/LCP/CLS), developer handoff |
| 17 | [`warna`](./warna/SKILL.md) | `visual-color-mastery` | Ilmu warna perseptual (OKLCH, Display P3, APCA/WCAG 2.2), pencahayaan atmosferik, palet data-viz, dan token warna lintas platform |

---

## Cara Instalasi & Aktivasi Otomatis

### 1. Sebagai Workspace Langsung
Repositori ini sudah dilengkapi [`.agents/skills.json`](./.agents/skills.json) dan [`GEMINI.md`](./GEMINI.md). Saat dibuka di Antigravity / Gemini CLI, ke-17 skill dan kontrak sinkronisasinya langsung terdeteksi otomatis.

### 2. Registrasi Global ke Antigravity / Gemini CLI
Tambahkan path repositori ini ke `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "/path/ke/Skill-Gemini",
      "exclude": ["^\\..*"]
    }
  ]
}
```
