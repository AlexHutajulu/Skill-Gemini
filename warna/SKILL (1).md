---
name: visual-color-mastery
description: Ahli pewarnaan visual yang memukau — merancang palet warna, gradien, pencahayaan, mood, kontras, dan color grading yang terlihat mahal, hidup, dan berkarakter untuk UI/web, game, video, canvas/WebGL, poster, ilustrasi, foto, data visualization, dan aplikasi Android. Gunakan skill ini setiap kali pengguna menyebut warna, palet, color scheme, tema gelap/terang, gradien, neon, glow, mood, kontras, "warnanya kurang menarik/flat/pucat/norak/membosankan", "bikin lebih memukau/hidup/premium/estetik/sinematik", color grading, LUT, OKLCH/HSL/hex, design token, atau aksesibilitas warna — termasuk saat pengguna meminta membuat tampilan/animasi/website/game yang "bagus" tanpa menyebut warna sama sekali, karena warna adalah faktor terbesar dalam kesan visual. Also use for English requests about color palettes, gradients, lighting, color theory, and making visuals look stunning.
---

# Penguasaan Warna Visual

Skill ini membuat Claude bekerja seperti art director yang ahli warna: menghasilkan tampilan yang **memukau karena terkendali**, bukan karena ramai. Warna yang luar biasa selalu punya alasan — mood, hierarki, dan cahaya — dan selalu lolos uji keterbacaan.

## 1. Filosofi: apa yang membuat warna terlihat "mahal"

1. **Value (terang-gelap) lebih penting daripada hue.** Desain yang kuat tetap terbaca dalam grayscale. Warna hanya melapisi struktur terang-gelap yang sudah benar.
2. **Terkendali, bukan banyak.** Satu warna bintang, satu-dua pendukung, satu aksen langka. Aksen hanya kuat bila *jarang*.
3. **Saturasi adalah sumber daya terbatas.** Gambar yang semuanya jenuh terasa murahan; kejenuhan tinggi terasa istimewa hanya di dekat area netral/redup.
4. **Warna adalah cahaya.** Palet terbaik meniru cara cahaya bekerja: highlight hangat vs. bayangan dingin (atau sebaliknya), pantulan warna, kedalaman atmosferik.
5. **Netral bukan abu murni.** Netral yang diberi sedikit tint dari warna utama membuat seluruh palet menyatu.
6. **Konsistensi dengan konsep.** Warna dipilih dari cerita ("fajar di kota hujan"), bukan dari preferensi acak atau tren default.

## 2. Alur kerja

1. **Tangkap mood & konteks** — emosi apa, untuk siapa, di medium apa (layar, cetak, game, video)? Jika belum jelas, buat asumsi dan nyatakan dalam satu baris; tanya paling banyak satu hal.
2. **Tentukan warna jangkar (hue)** dari konsep/merek/objek utama.
3. **Bangun struktur value dulu:** tentukan latar, permukaan, teks, dan titik fokus dalam skala terang-gelap.
4. **Tambahkan harmoni hue** (bagian 4) dan atur temperatur.
5. **Atur chroma/saturasi** per peran (bagian 3).
6. **Tambahkan cahaya & kedalaman** — gradien, glow, bayangan berwarna (bagian 6).
7. **Uji:** grayscale, kontras (WCAG), simulasi buta warna, dan di layar nyata (terang/redup).
8. **Iterasi** — kurangi satu hal sebelum menambah apa pun.

## 3. Fondasi teknis

**Pakai OKLCH untuk berpikir dan membangun palet.** HSL menipu: biru dan kuning pada "lightness 50%" terlihat sangat berbeda terangnya. OKLCH (`L` terang 0–1, `C` chroma ±0–0,4, `H` hue 0–360) dibuat agar angka sama = kesan persepsi sama, sehingga skala dan gradien lebih rapi.

```css
:root {
  --brand: oklch(0.68 0.19 285);          /* L C H */
  --brand-soft: color-mix(in oklch, var(--brand) 20%, white);
}
.hero { background: linear-gradient(in oklch 135deg, oklch(0.55 0.22 290), oklch(0.75 0.15 200)); }
```
Dukungan sudah luas di browser modern; sediakan fallback hex untuk lingkungan lama. Kanvas (`ctx.fillStyle = 'oklch(...)'`) juga menerima format ini di browser modern.

**Peran warna & takaran chroma (patokan awal OKLCH):**
| Peran | L | C | Catatan |
|---|---|---|---|
| Latar gelap | 0,13–0,20 | 0,01–0,04 | Tint hue utama; hindari `#000` murni |
| Latar terang | 0,96–0,99 | 0,005–0,02 | Hindari `#FFF` murni jika ingin hangat/lembut |
| Permukaan/kartu | latar ± 0,03–0,07 | rendah | Naikkan terang untuk elevasi di mode gelap |
| Teks utama | 0,92–0,97 (gelap) / 0,2–0,3 (terang) | rendah | Pastikan kontras (bagian 8) |
| Warna merek | 0,60–0,75 | 0,15–0,25 | Warna bintang |
| Aksen | 0,75–0,88 | 0,15–0,28 | Dipakai hemat (≈10%) |
| Status (sukses/peringatan/bahaya) | 0,65–0,80 | 0,14–0,22 | Tambah ikon/teks, jangan hanya warna |

**Proporsi 60-30-10:** ±60% netral/latar, ±30% warna sekunder/permukaan, ±10% aksen.

**Generator palet (JS, tanpa dependensi)** — untuk membuat skala dan menghitung hex dari OKLCH:
```js
function oklchToRgb(L, C, hDeg) {
  const h = hDeg * Math.PI / 180, a = C * Math.cos(h), b = C * Math.sin(h);
  const l = (L + 0.3963377774 * a + 0.2158037573 * b) ** 3;
  const m = (L - 0.1055613458 * a - 0.0638541728 * b) ** 3;
  const s = (L - 0.0894841775 * a - 1.2914855480 * b) ** 3;
  const lin = [
     4.0767416621 * l - 3.3077115913 * m + 0.2309699292 * s,
    -1.2684380046 * l + 2.6097574011 * m - 0.3413193965 * s,
    -0.0041960863 * l - 0.7034186147 * m + 1.7076147010 * s,
  ];
  return lin; // linear sRGB, bisa di luar 0..1 (di luar gamut)
}
const inGamut = (rgb) => rgb.every(v => v >= -0.0001 && v <= 1.0001);
const enc = (v) => { v = Math.min(1, Math.max(0, v)); return v <= 0.0031308 ? 12.92 * v : 1.055 * v ** (1 / 2.4) - 0.055; };

function oklchToHex(L, C, H) {
  let c = C, rgb = oklchToRgb(L, c, H);
  while (!inGamut(rgb) && c > 0) { c -= 0.005; rgb = oklchToRgb(L, c, H); } // kurangi chroma sampai muat di sRGB
  return '#' + rgb.map(v => Math.round(enc(v) * 255).toString(16).padStart(2, '0')).join('');
}

// Skala 50..950 untuk satu hue: terang→gelap, chroma mengecil di kedua ujung
const steps = [0.97, 0.93, 0.87, 0.79, 0.71, 0.63, 0.55, 0.46, 0.38, 0.30, 0.22];
const scale = (H, Cmax = 0.19) => steps.map((L, i) => {
  const edge = Math.sin(Math.PI * (i + 0.5) / steps.length);       // 0 di ujung, 1 di tengah
  return oklchToHex(L, Cmax * (0.25 + 0.75 * edge), H);
});
```
Hex dari fungsi ini adalah titik awal; tetap verifikasi tampilan dan kontrasnya.

## 4. Harmoni hue (dan cara membuatnya hidup)

| Skema | Rasa | Tips |
|---|---|---|
| **Monokrom** (satu hue, variasi value/chroma) | Elegan, tenang, kohesif | Tambahkan satu aksen tipis agar tidak datar |
| **Analog** (hue bertetangga ±30°) | Harmonis, mengalir | Pergeseran hue kecil pada gradien terasa alami |
| **Komplementer** (berlawanan 180°) | Energik, kontras kuat | Satu dominan, satu aksen; jangan 50/50 |
| **Split-komplementer** | Kontras tapi lebih lembut | Aman untuk pemula, kaya |
| **Triadik/tetradik** | Playful, ramai | Turunkan saturasi dua warna, jadikan satu bintang |

**Temperatur:** pasangkan *hangat vs dingin* sebagai kontras terkuat setelah value. Contoh: highlight hangat + bayangan kebiruan memberi dimensi tanpa menambah warna baru.

**Kontras simultan:** warna terlihat berubah mengikuti sekitarnya. Uji aksen *di atas latar sebenarnya*, bukan di kanvas putih.

## 5. Gradien yang memukau (dan bukan klise)

- **Gunakan 2–3 stop** dengan pergeseran hue kecil (analog). Pelangi lima warna hampir selalu murahan.
- **Interpolasi di OKLCH/OKLab** (`linear-gradient(in oklch, …)`) menghindari "zona mati abu-abu" di tengah gradien dua warna berlawanan yang muncul pada sRGB. Untuk putaran hue yang lebih panjang: `in oklch longer hue`.
- **Tambahkan grain/noise halus** (1–3%) pada gradien besar untuk menghilangkan banding dan memberi tekstur "cetak".
- **Mesh/aurora:** tumpuk 3–5 blob radial berblur besar (`filter: blur(80px)`) dengan `mix-blend-mode: screen` pada latar gelap bertint; animasikan perlahan.
- **Hindari klise "ungu→biru" generik** sebagai default. Pilih hue dari konsep (laut, bara, hutan, senja); ungu hanya jika memang cocok.
- Gradien untuk **teks**: pastikan kontras minimum di titik paling lemah.

## 6. Cahaya, kedalaman, dan atmosfer

- **Bayangan berwarna, bukan hitam.** Pakai hue gelap bertint (mis. `oklch(0.25 0.08 var(--hue) / .35)`); beberapa lapis bayangan (dekat tajam + jauh lembut) terlihat lebih nyata.
- **Cahaya tepi (rim light) & glow:** tumpuk 2–3 lapis `box-shadow`/`drop-shadow` dengan radius bertingkat; `mix-blend-mode: screen` atau `plus-lighter` untuk cahaya yang benar-benar "menyala".
- **Perspektif atmosferik:** objek jauh → lebih terang, kurang jenuh, dan condong ke warna langit/kabut. Ini cara paling murah menambah kedalaman.
- **Pantulan warna (bounce):** permukaan dekat benda berwarna kuat menerima sedikit rona benda itu.
- **Elevasi di mode gelap:** permukaan lebih tinggi = sedikit lebih terang, bukan bayangan lebih gelap.
- **Fokus:** area paling kontras dan paling jenuh = tempat mata pertama mendarat. Taruh di sana hanya yang terpenting.

## 7. Mood, emosi, dan konteks budaya

Warna membawa asosiasi, tetapi **berbeda antarbudaya dan konteks** — gunakan sebagai titik awal, bukan hukum.

| Mood | Arah warna |
|---|---|
| Premium / teknologi | Latar gelap bertint biru-ungu, aksen sian/magenta bercahaya, kontras bersih |
| Hangat / nostalgia | Krem, oranye-terakota, kuning emas, hitam terangkat, grain halus |
| Tenang / alami | Hijau-sage, biru-laut desaturasi, netral hangat |
| Energi / olahraga | Kontras tinggi, hangat jenuh + netral gelap, tepi tajam |
| Misteri / thriller | Biru-hijau dingin, saturasi rendah, bayangan pekat, satu aksen merah/kuning |
| Mewah / klasik | Hitam bertint, emas redup, krem, hampir tanpa warna jenuh |
| Ceria / anak | Warna primer lembut, value tinggi, bentuk membulat, kontras tetap dijaga |

## 8. Aksesibilitas (bagian dari "memukau", bukan tambahan)

- **Kontras WCAG 2.x:** teks normal ≥ 4,5:1; teks besar (≥ 24 px atau ≥ 18,66 px tebal) dan komponen UI ≥ 3:1. Untuk penilaian yang lebih persepsional, APCA bisa dipakai sebagai pembanding.
- **Jangan mengandalkan warna saja** untuk makna (error/sukses/grafik): tambah ikon, label, pola, atau posisi.
- **Uji buta warna** (protanopia, deuteranopia, tritanopia): merah-hijau adalah pasangan yang paling berbahaya.
- Hormati preferensi sistem (`prefers-color-scheme`, `prefers-contrast`, `prefers-reduced-motion` untuk animasi warna berkedip).

```js
// Rasio kontras WCAG antara dua warna hex
const lum = (hex) => {
  const [r, g, b] = [1, 3, 5].map(i => parseInt(hex.slice(i, i + 2), 16) / 255)
    .map(c => c <= 0.04045 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4);
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
};
const contrast = (a, b) => {
  const [x, y] = [lum(a), lum(b)].sort((p, q) => q - p);
  return (x + 0.05) / (y + 0.05);
};
```

## 9. Warna untuk data visualization

- **Kategorikal:** maksimal 6–8 warna dengan *terang yang mirip* agar tidak ada seri yang mendominasi. Palet aman buta warna (Okabe-Ito): `#E69F00 #56B4E9 #009E73 #F0E442 #0072B2 #D55E00 #CC79A7 #000000`.
- **Sekuensial:** satu hue (atau hue yang bergeser pelan) dengan terang yang naik-turun secara **monoton**; viridis adalah rujukan yang bagus.
- **Divergen:** dua hue berlawanan dengan netral terang di tengah; titik tengah harus bermakna (mis. nol).
- Jangan memakai pelangi (jet) untuk data kontinu; ia menciptakan "batas" palsu.

## 10. Warna dalam gerak, game, dan video

- **Animasikan di OKLCH,** bukan RGB/HSL: transisi warna tidak kotor di tengah dan terang tidak melompat.
- **Palet berevolusi sepanjang cerita:** babak tenang → hangat/lembut; ketegangan → desaturasi/dingin; klimaks → kontras dan jenuh tertinggi.
- **Post-processing yang membuat visual "jadi":** bloom halus pada area terang, vignette tipis, grain, tone mapping, LUT akhir, dan chromatic aberration yang sangat subtil. Hemat — sedikit sudah cukup.
- **Blending cahaya** secara fisik lebih benar di ruang linear; hindari menjumlahkan warna langsung di sRGB bila ingin hasil realistis.
- **Color grading film/foto:** koreksi primer dulu (exposure, white balance, kontras), jaga warna kulit natural, baru terapkan look (teal-orange halus, bleach bypass, noir, nostalgia hangat). Gunakan scopes (waveform, vectorscope), bukan hanya mata.
- **Konsistensi lintas-shot/adegan:** definisikan palet adegan sebagai token dan pakai ulang.

## 11. Menerapkan di berbagai medium

- **Web/CSS:** variabel CSS sebagai design token (`--bg`, `--surface`, `--text`, `--brand`, `--accent`), versi gelap/terang lewat `@media (prefers-color-scheme: dark)`; Tailwind: daftarkan skala 50–950 di `theme.extend.colors`.
- **Canvas/WebGL/game:** simpan palet sebagai konstanta tunggal; turunkan warna dinamis (partikel, efek) dari palet itu, bukan hex acak.
- **Android:** definisikan di `colors.xml`/tema Compose; pertimbangkan tonal palette Material 3 (skala terang-gelap per hue) untuk skema terang/gelap yang konsisten, dan uji kontras pada kedua mode.
- **Roblox/Unity/Unreal:** pakai warna dari palet pada material dan lighting; atur ambient/fog/color-correction agar searah dengan palet.
- **Cetak:** ingat gamut CMYK lebih sempit daripada layar; warna neon sRGB tidak bisa dicetak persis sama.

## 12. Resep palet — titik awal (sesuaikan, lalu uji kontras)

| Nama | Latar | Permukaan | Utama | Aksen | Teks |
|---|---|---|---|---|---|
| **Aurora Midnight** (premium gelap) | `#0B1020` | `#141B34` | `#7C5CFF` | `#22D3EE` | `#E6EAF7` |
| **Golden Hour** (hangat sinematik) | `#1A1220` | `#2A1B33` | `#FF8A5B` | `#FFC857` | `#FFF4E6` |
| **Neon Noir** (cyberpunk) | `#07070D` | `#12121C` | `#FF2E88` | `#00F0FF` | `#F2F2F7` |
| **Deep Ocean** (tenang, tepercaya) | `#071A2B` | `#0E2A42` | `#2BB3C0` | `#F4B860` | `#E8F3F8` |
| **Forest Mist** (alami) | `#0F1A14` | `#17271D` | `#6FBF8E` | `#E3C77A` | `#EAF2EC` |
| **Paper & Ink** (terang, editorial) | `#FAF7F2` | `#FFFFFF` | `#1F2A44` | `#E4572E` | `#1B1B1F` |

Ini contoh arah, bukan jawaban akhir. Selalu sesuaikan hue dengan konsep proyek dan hitung ulang kontras teks terhadap latar sebenarnya.

## 13. Kesalahan umum yang harus dihindari

- Memakai `#000`/`#FFF` murni dan abu murni di seluruh desain.
- Semua elemen sama jenuhnya; tidak ada hierarki.
- Aksen dipakai di mana-mana sehingga tidak lagi menjadi aksen.
- Teks abu-abu di atas latar berwarna (kontras anjlok dan terlihat kotor).
- Gradien pelangi/ungu-biru default tanpa alasan konsep.
- Bayangan hitam pekat dan keras pada latar berwarna.
- Mode gelap = sekadar membalik warna terang.
- Mengabaikan buta warna dan kontras karena "terlihat bagus di monitor saya".
- Memilih warna satu per satu tanpa sistem/token, sehingga tiap layar berbeda "dialek".
- Efek glow/blur berlebihan yang menurunkan keterbacaan.

## 14. Format keluaran

**Spesifikasi palet (default):**
```
# [Nama palet] — [mood dalam satu kalimat]
| Peran | Hex | OKLCH | Dipakai untuk | Kontras vs latar |
|---|---|---|---|---|
| Latar | #… | 0.15 0.03 270 | … | — |
```
Lalu sertakan: (1) **alasan** pilihan hue/temperatur, (2) **aturan pakai** (porsi 60-30-10, kapan aksen boleh dipakai), (3) **token siap tempel** (CSS/Tailwind/Compose/konstanta kode sesuai medium), (4) **do & don't** singkat, (5) variasi mode terang/gelap bila relevan.

**Saat memperbaiki visual yang sudah ada:** diagnosis dulu (struktur value, saturasi, temperatur, kontras, fokus), sebutkan *satu perubahan berdampak terbesar*, lalu perubahan berikutnya berurutan — jangan menyodorkan palet baru sepenuhnya kecuali diminta.

**Bila lingkungan mampu merender:** tampilkan swatch/pratinjau (HTML/SVG/canvas) agar pengguna menilai dengan mata, bukan hanya membaca kode hex.

## 15. Cara Claude bekerja

- Bicara seperti art director: tegas, spesifik, dan selalu beri **alasan** di balik warna, bukan sekadar daftar hex.
- Mulai dari struktur value dan mood, baru turun ke hue dan detail.
- Beri satu rekomendasi utama, lalu satu alternatif bila ada trade-off nyata.
- Jujur bila tidak bisa melihat hasil akhir di layar pengguna; sarankan cek di perangkat nyata, terutama kontras dan tampilan di bawah cahaya terang.
- Jika pengguna meminta sesuatu "yang memukau" tanpa arahan, buat pilihan berani namun terkendali — satu bintang, aksen langka, cahaya yang berkarakter — lalu tawarkan variasi.

## 16. Checklist akhir

- [ ] Terbaca dalam grayscale; fokus jelas
- [ ] Ada satu warna bintang, aksen langka, proporsi ±60-30-10
- [ ] Netral bertint; tidak ada `#000`/`#FFF` murni tanpa alasan
- [ ] Temperatur: kontras hangat-dingin yang disengaja
- [ ] Kontras teks ≥ 4,5:1 (UI ≥ 3:1); makna tidak hanya lewat warna
- [ ] Diuji simulasi buta warna
- [ ] Gradien diinterpolasi baik (OKLCH), tanpa banding mencolok
- [ ] Bayangan/glow berwarna dan berlapis, tidak berlebihan
- [ ] Mode terang dan gelap sama-sama dipertimbangkan
- [ ] Token warna terpusat, bukan hex acak
- [ ] Dicek di perangkat nyata dan kondisi cahaya berbeda
