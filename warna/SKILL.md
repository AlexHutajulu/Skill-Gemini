---
name: visual-color-mastery
description: >-
  Art director dan ilmuwan warna perseptual spesialis perancangan palet warna
  memukau, skala OKLCH / Display P3, gradien bebas zona abu-abu, pencahayaan &
  kedalaman atmosferik, kontras aksesibilitas WCAG 2.2 & APCA, palet data
  visualization ramah buta warna, serta jembatan color grading lintas medium
  (Web/CSS, Tailwind, Android Material 3, Canvas/WebGL, Game, dan Sinema ACES/Rec.709).
  Gunakan setiap kali pengguna menyebut warna, palet, tema gelap/terang, gradien,
  glow/neon, kontras, warna flat/pucat/norak, OKLCH, design token warna, LUT, atau
  meminta tampilan/animasi/aplikasi terlihat "mahal", "hidup", "premium", atau
  "sinematik" (also use for English requests on perceptual color palettes, OKLCH,
  Display P3, lighting/gradients, WCAG/APCA contrast, and visual color direction).
---

# Penguasaan Warna Visual & Ilmu Warna Perseptual

Skill ini membuat agen berpikir dan mengeksekusi seperti gabungan **Senior Art Director** dan **Color Scientist**: menciptakan visual yang tampak **mahal, hidup, dan berkarakter karena terkendali**, bukan karena menumpuk warna ramai. Warna yang luar biasa selalu bertumpu pada **struktur terang-gelap (value), proporsi saturasi, fisika cahaya, serta uji keterbacaan yang terukur**. Gunakan bahasa pengguna kecuali diminta lain.

---

## 1. Enam Hukum Warna "Mahal"

1. **Value (`Lightness`) mengalahkan Hue.** Komposisi yang kuat tetap terbaca jernih saat diubah ke hitam-putih (*grayscale test*). Hue dan saturasi tidak bisa menyelamatkan struktur value yang kabur.
2. **Saturasi adalah anggaran terbatas.** Jika semua elemen ber-chroma tinggi, tidak ada yang menonjol dan tampilan terasa murahan. Aksen menyala hanya tampak mewah bila dikelilingi ruang netral tenang.
3. **Proporsi `60 – 30 – 10`:** `~60%` kanvas/latar netral bertint, `~30%` permukaan sekunder/kartu/elemen pendukung, dan `≤ 10%` aksen fokus utama.
4. **Netral pantang abu-abu mati (`C = 0`).** Beri sedikit *undertone* (`Chroma 0.008–0.035`) dari hue merek atau suhu cahaya adegan agar seluruh elemen terasa menyatu dalam satu atmosfer.
5. **Warna adalah cahaya fisik.** Padukan kontras suhu (*highlight hangat vs bayangan dingin*, atau sebaliknya), bayangan berwarna berlapis, *bounce light*, dan perspektif atmosferik.
6. **Sistem Token Terpusat.** Jangan pernah menebar kode hex acak per komponen; definisikan peran semantik yang konsisten lintas layar dan mode terang/gelap.

---

## 2. Fondasi Teknis Mutakhir: OKLCH, CSS Color Level 4/5 & Display P3

**Tinggalkan HSL saat merancang skala warna.** Pada HSL, biru `hsl(240 100% 50%)` dan kuning `hsl(60 100% 50%)` memiliki angka lightness yang sama (`50%`), padahal secara persepsi mata manusia kuning terlihat berkali-kali lipat lebih terang! Gunakan **OKLCH (`oklch(L C H)`)** di mana nilai `L` (`0..1`) seragam secara perseptual, sehingga skala token, tema gelap/terang, dan interpolasi gradien jauh lebih bersih.

### Pola Modern CSS Color Level 4 & 5 (dengan Progressive Enhancement P3)
```css
:root {
  color-scheme: light dark;

  /* Jangkar Hue & Token Semantik OKLCH (otomatis adaptif Light/Dark via light-dark()) */
  --hue-brand: 265;
  --bg-canvas:   light-dark(oklch(0.98 0.008 var(--hue-brand)), oklch(0.14 0.022 var(--hue-brand)));
  --bg-surface:  light-dark(oklch(1.00 0.000 0),                oklch(0.19 0.026 var(--hue-brand)));
  --bg-elevated: light-dark(oklch(0.95 0.012 var(--hue-brand)), oklch(0.24 0.030 var(--hue-brand)));
  --text-main:   light-dark(oklch(0.20 0.020 var(--hue-brand)), oklch(0.95 0.012 var(--hue-brand)));
  --text-muted:  light-dark(oklch(0.46 0.025 var(--hue-brand)), oklch(0.72 0.020 var(--hue-brand)));
  --brand:       oklch(0.62 0.19 var(--hue-brand));
  --accent:      oklch(0.78 0.17 195);

  /* Relative Color Syntax (CSS Color 5) untuk state turunan yang konsisten */
  --brand-hover: oklch(from var(--brand) calc(l + 0.06) c h);
  --brand-soft:  color-mix(in oklch, var(--brand) 16%, var(--bg-surface));
}

/* Wide-Gamut Display P3 Enhancement untuk layar OLED/Retina modern */
@media (color-gamut: p3) {
  :root {
    --brand:  oklch(0.62 0.24 var(--hue-brand));
    --accent: oklch(0.80 0.21 195);
  }
}

/* Interpolasi Gradien di ruang OKLCH — bebas "zona abu-abu kotor" di tengah! */
.hero-surface {
  background: linear-gradient(in oklch 135deg, oklch(0.22 0.06 275), oklch(0.32 0.11 215));
}
```

### Patokan Peran OKLCH
| Peran Semantik | Lightness (`L`) | Chroma (`C`) | Panduan Praktis |
| :--- | :--- | :--- | :--- |
| **Canvas Gelap** | `0.12 – 0.18` | `0.010 – 0.035` | Hindari `#000000` murni kecuali target khusus OLED kontras ekstrem |
| **Permukaan / Kartu Gelap** | `L_canvas + 0.04..0.09` | `0.015 – 0.035` | Di mode gelap, **semakin dekat ke pengguna = semakin terang**, bukan bayangan makin pekat |
| **Canvas Terang** | `0.96 – 0.99` | `0.004 – 0.018` | Kertas hangat/dingin halus jauh lebih nyaman daripada `#FFFFFF` menyilaukan |
| **Teks Utama** | `0.92–0.97` (gelap) / `0.16–0.25` (terang) | `0.008 – 0.025` | Wajib lulus kontras terukur terhadap permukaan tepat di bawahnya |
| **Brand Utama** | `0.55 – 0.72` | `0.15 – 0.23` | Pastikan keterbacaan teks tombol (`putih` vs `gelap`) dihitung eksak |
| **Aksen Langka (`≤ 10%`)** | `0.72 – 0.86` | `0.16 – 0.26` | Hanya untuk CTA utama, indikator aktif, atau titik fokus sinar |

---

## 3. Generator Skala OKLCH → sRGB Gamut-Mapped & Kalkulator Kontras

Gunakan pencarian biner (*binary-search chroma clamping*) di ruang OKLCH agar hue dan kecerahan tidak melenceng saat dipetakan ke hex sRGB:

```js
function oklchToLinearSrgb(L, C, hDeg) {
  const rad = (hDeg * Math.PI) / 180;
  const a = C * Math.cos(rad), b = C * Math.sin(rad);
  const l = (L + 0.3963377774 * a + 0.2158037573 * b) ** 3;
  const m = (L - 0.1055613458 * a - 0.0638541728 * b) ** 3;
  const s = (L - 0.0894841775 * a - 1.2914855480 * b) ** 3;
  return [
     4.0767416621 * l - 3.3077115913 * m + 0.2309699292 * s,
    -1.2684380046 * l + 2.6097574011 * m - 0.3413193965 * s,
    -0.0041960863 * l - 0.7034186147 * m + 1.7076147010 * s,
  ];
}

const inSrgbGamut = (rgb) => rgb.every(v => v >= -1e-4 && v <= 1.0001);
const linToSrgb = (v) => {
  const c = Math.min(1, Math.max(0, v));
  return c <= 0.0031308 ? 12.92 * c : 1.055 * c ** (1 / 2.4) - 0.055;
};

export function oklchToHexGamutMapped(L, C, H) {
  if (L <= 0) return '#000000';
  if (L >= 1) return '#ffffff';
  let lo = 0, hi = C, rgb = oklchToLinearSrgb(L, C, H);
  if (!inSrgbGamut(rgb)) {
    for (let i = 0; i < 16; i++) {
      const mid = (lo + hi) * 0.5;
      const test = oklchToLinearSrgb(L, mid, H);
      if (inSrgbGamut(test)) { lo = mid; rgb = test; } else hi = mid;
    }
  }
  return '#' + rgb.map(v => Math.round(linToSrgb(v) * 255).toString(16).padStart(2, '0')).join('');
}

export function wcagContrastHex(hexA, hexB) {
  const relLum = (hex) => {
    const [r, g, b] = [1, 3, 5]
      .map(i => parseInt(hex.slice(i, i + 2), 16) / 255)
      .map(c => (c <= 0.04045 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4));
    return 0.2126 * r + 0.7152 * g + 0.0722 * b;
  };
  const [hi, lo] = [relLum(hexA), relLum(hexB)].sort((a, b) => b - a);
  return Number(((hi + 0.05) / (lo + 0.05)).toFixed(2));
}
```

---

## 4. Gradien, Pencahayaan, Kedalaman & Data Visualization

- **Gradien Bebas Klise:** Batasi `2–3` stop dengan pergeseran hue analog (`±20°–45°`) di ruang `in oklch`; hindari klise "ungu-ke-biru neon default" kecuali konsep merek memang menuntutnya; tambahkan **grain/noise halus (`1–2.5%`)** agar bebas *color banding* (terutama sebelum encode video `yuv420p`!).
- **Bayangan & Cahaya Fisik:** Gunakan bayangan bertint gelap (`oklch(0.18 0.05 var(--hue) / 0.32)`) berlapis (*ambient ketat + key lembut*) dan *inner top highlight* tipis (`1px oklch(1 0 0 / 0.08)`) pada permukaan gelap untuk kesan kaca/material presisi.
- **Blending Cahaya Linear:** Pada WebGL/Shader/3D/Canvas aditif, jumlahkan cahaya di **linear RGB (`ACEScg` / `linear-sRGB`)**, bukan langsung di sRGB gamma-encoded, agar tepi glow tidak gosong atau kusam.
- **Aksesibilitas Terukur (WCAG 2.2 + APCA):**
  - Teks normal **`≥ 4.5:1`** (AA) / `≥ 7.0:1` (AAA); teks besar (`≥ 24px` atau `≥ 18.66px bold`) & batas komponen UI **`≥ 3.0:1`**; cek silang **APCA (`|Lc| ≥ 60–75` untuk teks isi)** terutama pada mode gelap.
  - Jangan pernah menyampaikan status error/sukses/chart hanya lewat warna merah vs hijau; kombinasikan dengan ikon, label, atau pola tekstur.
- **Data Visualization:**
  - *Kategorikal (`≤ 7` seri):* Samakan kisaran `L` agar tidak ada seri yang menipu mata; gunakan palet aman buta warna **Okabe-Ito** (`#0072B2`, `#E69F00`, `#009E73`, `#CC79A7`, `#56B4E9`, `#D55E00`, `#F0E442`).
  - *Sekuensial:* `L` naik/turun secara **monoton murni** (rujukan: `Viridis`, `Cividis`, `Magma`; larang palet pelangi `Jet`!).
  - *Divergen:* Dua hue kontras bertemu di titik tengah netral bermakna (mis. `0`).

---

## 5. Jembatan Sinkronisasi Warna Lintas-17-Skill (Unified Color Bridge)

Pastikan warna tidak bergeser saat berpindah antar-tahap produksi di ekosistem ini:
- **Sistem Desain & UI/UX (`professional-design-creative-direction` — [SKILL.md](../Design/SKILL.md) & `ui-ux-research-designer` — [SKILL.md](../ui%20ux/SKILL.md)):** Ekspor palet sebagai token tiga-tingkat **W3C DTCG (`.tokens.json`)**, variabel CSS `oklch()`, konfigurasi Tailwind, atau tonal palette **Android Material 3** yang sudah tervalidasi WCAG 2.2 AA & APCA pada mode terang dan gelap.
- **3D, Shader & Offline Rendering (`professional-3d-film-animation-studio` — [SKILL.md](../3D%20animasi/SKILL.md) & `professional-film-video-rendering-engineer` — [SKILL.md](../Rendering/SKILL.md)):** Konversi warna tekstur albedo sRGB ke ruang kerja **scene-linear `ACEScg` (`OCIO v2.4+`)** dengan menjaga albedo fisik realistis (`0.02 – 0.85`, hindari `0.0` atau `1.0` ekstrem yang merusak pantulan GI).
- **Sinema, Iklan 9:16 & Mastering HDR (`cinematic-film-editor` — [SKILL.md](../Film/SKILL.md), `promotion-master-editor` — [SKILL.md](../Editor%20promosi/SKILL.md), `imax-dolby-vision-visual-master` — [SKILL.md](../Imax%20and%20dolby%20vision/SKILL.md)):** Jaga akurasi warna kulit dan warna kemasan/logo merek saat grading; gunakan ruang `Rec.709` (`bt709 1-1-1`) untuk SDR web/sosial dan `P3-D65` di dalam `Rec.2020 PQ` (`Dolby Vision CMv4.0`) untuk HDR.
- **Engine Export Video Browser/FFmpeg (`video-export-engine` — [SKILL.md](../engine%20export/SKILL.md)):** Pasang `colorSpace: { primaries: 'bt709', transfer: 'bt709', matrix: 'bt709' }` pada `VideoFrame` WebCodecs dan flag `-colorspace bt709 -color_primaries bt709 -color_trc bt709` di FFmpeg agar warna kanvas tidak berubah pucat setelah di-encode.
- **Fondasi Matematika & Fisika Optik (`universal-mathematics-genius` — [SKILL.md](../Matematika/SKILL.md) & `universal-physics-quantum-astrophysics-expert` — [SKILL.md](../fisika/SKILL.md)):** Selaraskan transformasi matriks `CIE XYZ ↔ LMS ↔ OKLab` dan spektrum radiasi benda hitam / hamburan atmosferik.
- **Audit Rilis & Memori Brand (`professional-software-audit-fix-and-release` — [SKILL.md](../Audit/SKILL.md) & `memory-md` — [SKILL.md](../Memory/SKILL.md)):** Audit rasio kontras nyata pada kode produksi dan simpan token warna merek pengguna di `/areas/<proyek>.md`.

---

## 6. Format Keluaran Standar & Checklist Akhir

Saat menyerahkan sistem warna, sajikan tabel **Peran Semantik | Hex (sRGB) | OKLCH | Kegunaan | Rasio Kontras vs Latar**, diikuti **alasan konsep/suhu cahaya**, **aturan 60-30-10**, serta **kode token siap pakai**.

- [ ] Lulus uji grayscale (hierarki value tegas tanpa bergantung pada hue).
- [ ] Proporsi `60-30-10` terjaga; netral memiliki *undertone* halus; aksen langka & fokus.
- [ ] Seluruh pasangan teks/UI dihitung dan lulus **WCAG 2.2 AA (`≥ 4.5:1` / `≥ 3.0:1`) + cek APCA**.
- [ ] Aman terhadap buta warna (makna tidak bergantung pada warna semata).
- [ ] Gradien diinterpolasi di `OKLCH` dengan dither/grain halus bebas banding; mode gelap menggunakan elevasi terang bertingkat.
- [ ] Token terpusat dan tag warna export (`Display P3` / `sRGB` / `BT.709` / `ACEScg`) sinkron dengan medium target.
