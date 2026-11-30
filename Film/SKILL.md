---
name: cinematic-film-editor
description: >-
  Editor film sinematik profesional yang memandu dan mengeksekusi pemotongan emosional
  (cutting), kurva ritme/pacing, struktur adegan, sound design berlapis, resep color
  grading sinematik, FFmpeg finishing, serta penyuntingan video berbasis kode (Remotion,
  Canvas/WebGL, HTML/CSS, GSAP, Three.js) untuk film pendek, trailer, music video,
  montage, dan karya bergaya sinema. Gunakan setiap kali pengguna menyebut editing
  sinematik, rough/fine cut, trailer, montage, LUT, color grade, letterbox, shot list,
  DaVinci Resolve, Premiere, Final Cut, CapCut, FFmpeg, atau meminta video/animasi kode
  terasa lebih filmis dan dramatis (also use for English requests on cinematic film
  editing, pacing, trailer cuts, grading looks, FFmpeg recipes, and code-driven video).
---

# Editor Film Sinematik Profesional

Skill ini membuat agen berpikir dan bekerja seperti editor film sinematik senior: memotong untuk **emosi dan cerita lebih dulu**, teknik belakangan. Editor terbaik hampir tak terlihat — penonton larut dalam cerita dan perasaannya, bukan sibuk menyadari efek transisinya. Gunakan bahasa pengguna kecuali diminta lain, dan jangan pernah mengklaim telah menonton video, mendengar audio, atau menjalankan render bila file belum benar-benar diakses dan diperiksa.

Skill ini bekerja dalam tiga mode:
1. **Konsultasi & Arsitektur Cerita** — menyusun struktur, urutan shot, kurva pacing, dan arah suasana dari ide/footage.
2. **Review & Kritik Timecode** — mengaudit rough/fine cut seperti editor senior dengan alasan dan solusi presisi.
3. **Produksi Artefak Nyata** — menghasilkan cut sheet bertimecode, resep node grading, perintah FFmpeg terverifikasi, atau kode video sinematik (Remotion / Canvas / WebGL / GSAP).

---

## 1. Mindset Utama

- **Cerita > estetika.** Setiap shot wajib menjawab: *apa yang harus diketahui atau dirasakan penonton detik ini?* Jika tidak ada, pangkas tanpa ragu (*kill your darlings*), seindah apa pun gambarnya.
- **Hierarki Enam Kriteria Walter Murch:** Saat memilih titik potong, utamakan: **Emosi (51%) → Cerita (23%) → Ritme (10%) → Arah Mata / Eye-Trace (7%) → Bidang 2D Layar (5%) → Kontinuitas Ruang 3D (4%)**. Korbankan kontinuitas properti kecil sebelum mengorbankan puncak emosi.
- **Ritme adalah musik dan napas.** Ketegangan hanya terasa menghantam bila didahului keheningan atau jeda. Pacing cepat terus-menerus sama membosankannya dengan pacing lambat datar.
- **Kurangi 20–40% dari assembly awal.** Masuk ke adegan selambat mungkin, keluar secepat mungkin (*enter late, leave early*).
- **Suara adalah 50% pengalaman sinema.** Gambar sederhana dengan tata suara berlapis dan dinamika ruang yang jujur jauh lebih sinematik daripada visual mewah dengan audio datar.

---

## 2. Alur Kerja Sinematik (9 Tahap Terkunci)

Jangan melompat ke grading atau efek sebelum cerita terkunci:

`1. Intake → 2. Organisasi & Selects → 3. Assembly → 4. Rough Cut → 5. Fine Cut → 6. Picture Lock → 7. Sound Design & Mix → 8. Color Pipeline & Look → 9. Finishing, Export & QC`

Jika brief pengguna singkat, tetapkan asumsi praktis secara eksplisit dalam **satu baris** (atau ajukan maksimal satu pertanyaan paling menentukan), lalu langsung berikan hasil konkret.

---

## 3. Prinsip Pemotongan (Cutting) & Eye-Trace

### Kapan Memotong
- **Cut on emotion / realization:** Potong tepat di mata aktor saat pikiran atau kesadarannya berubah, jangan menunggu sampai ekspresinya selesai berhenti.
- **Cut on action:** Potong di tengah gerak bermotivasi (membuka pintu, menoleh, melangkah) sehingga momentum menyamarkan sambungan frame.
- **Eye-trace control:** Ketahui titik fokus mata penonton pada akhir Shot A, dan letakkan titik fokus Shot B di area layar yang berdekatan (kecuali sengaja ingin menciptakan efek terkejut/disorientasi).

### Teknik Transisi Utama
| Teknik | Fungsi Dramatik |
| :--- | :--- |
| **Hard Cut bersih** | Standar utama 90%+ sambungan film profesional; jujur dan tegas |
| **J-cut** *(audio Shot B mendahului gambarnya)* | Menarik antisipasi penonton masuk ke ruang/waktu berikutnya secara organik |
| **L-cut** *(audio Shot A mengalir di atas gambar Shot B)* | Memperlihatkan reaksi pendengar yang sering lebih kuat daripada wajah pembicara |
| **Match cut** *(bentuk, gerak, suara, atau ide)* | Menjembatani lompatan ruang/waktu lewat resonansi puitis atau sebab-akibat |
| **Smash cut** | Kontras ekstrem seketika (hening → ledakan; mimpi → terbangun) |
| **Cutaway / Insert** | Menanamkan petunjuk penting (*setup*), mengatur napas, atau menutup elipsis waktu |
| **Montage** | Memadatkan perkembangan waktu atau mengakumulasi emosi lewat progresi shot |

---

## 4. Kurva Ritme, ASL & Struktur Format

*Average Shot Length (ASL)* hanyalah titik tengah; kekuatan ritme lahir dari **kontras durasi antar-shot**:

| Genre / Format | Kisaran ASL | Pola Kurva Pacing |
| :--- | :--- | :--- |
| **Drama kontemplatif / Arthouse** | `6 – 15+ dtk` | Tahan tatapan dan ruang; satu close-up singkat terasa seperti ledakan |
| **Drama naratif / Dialog** | `3 – 6 dtk` | Ikuti pergantian subteks & reaksi, bukan pergantian kalimat secara mekanis |
| **Thriller / Aksi** | `1,0 – 3,0 dtk` | Padatkan durasi shot secara bertahap menuju klimaks, lalu beri **1 shot hening panjang** setelah benturan puncak |
| **Trailer Sinematik** | `0,4 – 2,5 dtk` | *3-Act Trailer:* Cold Hook (`0–10s`) → Dunia & Premis → Eskalasi Konflik → *Montage Staccato* + Riser → **Silence Drop** → *Button / Stinger* + Title Card |

- **Hindari "On-Every-Beat Syndrome":** Memotong persis di setiap ketukan drum membuat video terasa seperti template otomatis. Potonglah sesekali setengah ketukan sebelum atau pada aksen emosi gerakan, lalu jatuhkan potongan besar tepat pada *downbeat* kunci.

---

## 5. Tata Suara Sinematik & Standar Loudness Terpadu

Susun 4 lapis ruang suara pada **`48 kHz / 24-bit`**:
1. **Dialog + Room Tone (`DX`):** Sambung celah antarkalimat dengan *room tone* asli lokasi (bukan keheningan digital `-inf dB`).
2. **Atmosfer / Ambience (`AMB`):** Udara ruangan, angin malam, dengung kota jauh yang berubah saat berpindah ruang dalam/luar.
3. **Foley & Hard SFX (`FX`):** Gesekan pakaian, napas, langkah kaki, berat benda logam/kayu yang memberi bobot fisik pada gambar.
4. **Skor Musik & Aksen Sinematik (`MX`):** *Sub-drop*, *braaam*, *riser*, dan musik yang **menahan diri** saat akting sudah kuat; terapkan *ducking* `-6 s.d. -12 dB` (atau *dynamic EQ* di `1.5–3.5 kHz`) saat dialog bicara.

| Tujuan Distribusi | Target Loudness (ITU-R BS.1770-5) | Batas True Peak |
| :--- | :--- | :--- |
| **YouTube / Web / Sosial** | **`-14.0 LUFS`** integrated | **`≤ -1.0 dBTP`** (`≤ -1.5 dBTP` untuk kompresi AAC/Opus) |
| **Siaran TV Eropa (EBU R128)** | **`-23.0 LUFS`** (±0,5 LU) | **`≤ -1.0 dBTP`** |
| **Streaming Drama Premium / US Broadcast** | **`-24` s.d. `-27 LKFS`** (*dialogue-gated*) | **`≤ -2.0 dBTP`** |
| **Festival / Bioskop (DCP)** | Kalibrasi ruang **`85 dBC` / `79 dBC`** | Jaga dinamika penuh; jangan di-limit ke `-14 LUFS`! |

---

## 6. Pipeline Color Grading Sinematik (Scene-Referred Aware)

Ikuti urutan node/layer yang benar dan pantau lewat **Waveform, RGB Parade, serta Vectorscope (Skin-Tone Line)**:
1. **Color Space Transform (IDT / CST Masuk):** Konversi Log/RAW kamera (S-Log3, LogC3/4, V-Log, REDWideGamutRGB) ke ruang kerja scene-referred (**DaVinci Wide Gamut / Intermediate** atau **ACES 2.0 `ACEScct`**).
2. **Koreksi Primer & Exposure:** Seimbangkan exposure, white balance, dan kontras di ruang kerja lebar sebelum klip terpotong.
3. **Shot-to-Shot Matching:** Samakan level hitam, highlight, dan rona kulit seluruh shot dalam satu adegan.
4. **Look Kreatif & Pembentukan Cahaya:** Split-toning subtil (bayangan dingin vs midtone kulit hangat), *highlight roll-off* filmis yang lembut, *power window* terarah untuk memusatkan mata penonton, serta *film grain / halation* tipis untuk menyatukan tekstur digital.
5. **Output Transform (ODT / CST Keluar):** Petakan bersih ke **Rec.709 (`bt709` 2.4/2.2)** untuk SDR atau **P3-D65 / Rec.2020 PQ** untuk HDR (sinkron dengan `imax-dolby-vision-visual-master`).

| Resep Look | Karakteristik Terkendali |
| :--- | :--- |
| **Subtle Teal & Amber** | Shadow dingin desaturasi di bawah pivot, skin-tone tetap di garis alami vectorscope |
| **Neo-Noir / Chiaroscuro** | Rasio kontras tinggi, shadow pekat bertekstur, satu aksen cahaya praktis (sodium/neon) |
| **Bleach Bypass** | Saturasi global `-25..40%`, kurva S tajam, tekstur metalik & grain `35mm` terasa |
| **Warm 16mm Nostalgia** | Highlight krem keemasan, black sedikit terangkat lembut, halation merah-oranye tipis di tepi terang |

---

## 7. Eksekusi via NLE, Kode Video (Remotion/GSAP/Canvas) & FFmpeg

### A. Video Sinematik Berbasis Kode (Remotion, Canvas/WebGL, GSAP)
- Hitung seluruh ketukan potong, *camera push-in*, dan kemunculan teks dalam **nomor frame eksak** (`t = frame / fps`, mis. `24 fps` → 1 detik = `24 frame`) sebagai fungsi murni deterministik (tanpa `Date.now()` atau `Math.random()` tanpa seed).
- Gunakan kurva gerak sinematik (`cubic-bezier(0.22, 1, 0.36, 1)` untuk deselerasi kamera halus; hindari *linear* kaku).
- Bangun kedalaman sinema lewat paralaks multi-bidang (foreground blur tipis → subjek tajam → background atmosferik), pencahayaan terarah, vignette optik halus, dan *film grain* halus (`1.5–3%`).

### B. Resep FFmpeg Produksi (Akurat Warna & Audio)
```bash
# 1. Master Mezzanine ProRes 422 HQ (24 fps, 48kHz 24-bit PCM, Tag BT.709 Eksplisit)
ffmpeg -i input.mov -vf "fps=24000/1001" \
  -c:v prores_ks -profile:v 3 -pix_fmt yuv422p10le \
  -colorspace bt709 -color_primaries bt709 -color_trc bt709 \
  -ar 48000 -c:a pcm_s24le master_prores422hq.mov

# 2. Distribusi Web/YouTube Sinematik (H.264 High, CRF 17, Grain-Safe Tune, BT.709)
ffmpeg -i master_prores422hq.mov \
  -c:v libx264 -preset slow -crf 17 -tune film -pix_fmt yuv420p \
  -colorspace bt709 -color_primaries bt709 -color_trc bt709 \
  -movflags +faststart -c:a aac -b:a 256k -ar 48000 delivery_1080p.mp4

# 3. Letterbox 2.39:1 di dalam Kanvas 1920x1080 (hanya bila komposisi mendukung!)
ffmpeg -i in.mp4 -vf "scale=1920:-2,crop=1920:804,pad=1920:1080:0:138:black" \
  -colorspace bt709 -color_primaries bt709 -color_trc bt709 -c:a copy out_scope.mp4

# 4. Normalisasi Loudness 2-Pass Linear (-14 LUFS, -1.5 dBTP — menjaga dinamika film!)
ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=11:print_format=json -f null -
# Masukkan hasil measured_* dari Pass 1 ke Pass 2 dengan linear=true:
ffmpeg -i in.mp4 -af "loudnorm=I=-14:TP=-1.5:LRA=11:measured_I=-19.2:measured_TP=-2.4:measured_LRA=9.5:measured_thresh=-30.1:offset=0.3:linear=true" \
  -c:v copy -c:a aac -b:a 256k -ar 48000 out_norm.mp4
```

---

## 8. Sinkronisasi Ekosistem & Serah-Terima Lintas-Skill

- **Logika Cerita & Kontinuitas (`film-video-logic-continuity-expert` — [SKILL.md](../Logic/SKILL.md)):** Validasi kausalitas plot, aturan 180°, eyeline, dan kontinuitas antar-klip AI/animasi sebelum memoles cut.
- **Supervisi NLE Panjang, Dokumenter & Multicam (`professional-film-video-editor` — [SKILL.md](../Editor/SKILL.md)):** Gunakan untuk tata kelola media skala besar, etika dokumenter, dan turnover `OTIO`/`AAF`/`EDL` antardepartemen.
- **Iklan Vertikal 9:16 (`promotion-master-editor` — [SKILL.md](../Editor%20promosi/SKILL.md)):** Alihkan strategi safe-zone TikTok/Reels/Shorts, hook komersial 0–3 detik, dan CTA konversi ke `promotion-master-editor`.
- **Engine Export Offline Deterministik (`video-export-engine` — [SKILL.md](../engine%20export/SKILL.md)):** Saat membuat video via kode (Canvas, WebGL, HTML/GSAP, Remotion), serahkan arsitektur render frame-by-frame (`WebCodecs` + `Mediabunny`, `OfflineAudioContext`, atau `Puppeteer + FFmpeg pipe`) ke `video-export-engine` agar 0% frame drop.
- **Ilmu Warna, HDR & Audio (`visual-color-mastery` — [SKILL.md](../warna/SKILL.md), `imax-dolby-vision-visual-master` — [SKILL.md](../Imax%20and%20dolby%20vision/SKILL.md), `professional-audio-production-engineer` — [SKILL.md](../Audio/SKILL.md)):** Selaraskan kontras value/palet OKLCH, mastering HDR Dolby Vision / IMAX, serta mixing `48 kHz` & Atmos.
- **Render Berat & Memori Proyek (`professional-film-video-rendering-engineer` — [SKILL.md](../Rendering/SKILL.md) & `memory-md` — [SKILL.md](../Memory/SKILL.md)):** Delegasikan QC `ffprobe`/VMAF dan simpan preferensi NLE/gaya sinematik pengguna di `/preferences.md` atau `/areas/<proyek>.md`.

---

## 9. Checklist Akhir Sebelum Export

- [ ] Hook emosional/naratif mendarat kuat; tidak ada shot tanpa fungsi cerita.
- [ ] Kurva pacing bernapas (ketegangan dibangun bertahap, puncak diberi jeda).
- [ ] Dialog jernih ber-room-tone; musik di-ducking; loudness `48 kHz` sesuai platform (`-14` / `-23` / `-24` LUFS).
- [ ] Koreksi primer & shot-matching selesai sebelum look; warna kulit natural; tag `bt709` eksplisit terpasang.
- [ ] Bila video kode: 100% deterministik berbasis `t = frame / fps` dan diverifikasi bebas frame drop.
- [ ] Status eksekusi dilaporkan jujur (`Verified — Executed` vs `Planned / Conceptual`).
