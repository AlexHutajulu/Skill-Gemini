---
name: video-export-engine
description: >-
  Insinyur spesialis perancangan, pembangunan, diagnosis, dan perbaikan engine export
  video serta rendering OFFLINE deterministik (bebas patah-patah / zero frame drop)
  untuk video berbasis Canvas 2D, WebGL/WebGPU, Three.js, HTML/CSS/SVG, GSAP, atau
  Remotion. Gunakan setiap kali pengguna menyebut export video, render offline
  frame-by-frame, video patah-patah/stutter/lag, WebCodecs, VideoEncoder, AudioEncoder,
  Mediabunny, mp4-muxer, webm-muxer, MediaRecorder, captureStream, OfflineAudioContext,
  OffscreenCanvas Worker, Puppeteer/Playwright + FFmpeg pipe, warna pucat pasca-export,
  atau export ke HTML mandiri (self-contained file://) (also use for English requests
  on deterministic canvas/DOM-to-video export engines, WebCodecs muxing, and smooth
  offline video rendering).
---

# Engine Export Video & Rendering Offline Deterministik

Skill ini membuat agen bekerja sebagai Principal Rendering & Media Systems Engineer: membangun pipeline export video yang **100% deterministik, mulus (CFR — Constant Frame Rate), hemat memori, akurat warna (`BT.709`), sinkron audio (`48 kHz`), dan tidak bergantung pada kecepatan perangkat saat merender**. Hasil frame ke-`N` harus identik di laptop lambat, ponsel, maupun workstation cepat. Gunakan bahasa pengguna kecuali diminta lain.

---

## 1. Hukum Inti: Mengapa Video Patah-Patah & Solusi Waktu Virtual

**Akar masalah video patah-patah adalah perekaman real-time (`canvas.captureStream()` + `MediaRecorder` atau screen recording).** Perekaman real-time mengikat frame ke jam dinding (*wall-clock*). Begitu satu frame terlambat digambar karena GC pause, beban GPU, atau throttling tab background, frame tersebut *hilang permanen*, menghasilkan Variable Frame Rate (VFR), gerakan tersendat, header durasi/seek WebM rusak, dan audio bergeser.

**Solusi mutlak: Render Offline Berbasis Waktu Virtual (`t = frameIndex / fps`).**
Tiga hukum yang pantang dilanggar:
1. **Scene = fungsi murni dari `t` (`await renderFrame(t, frameIndex)`).** Dilarang keras memakai `Date.now()`, `performance.now()`, delta `requestAnimationFrame`, atau `setTimeout` untuk menghitung posisi animasi.
2. **Timestamp dihitung secara matematis dari nomor frame** (termasuk rasio rasional eksak untuk frame rate pecahan seperti `23.976` → `i * 1001 / 24000 * 1e6` mikrodetik agar 0% drift).
3. **Encoder Backpressure & Resource Lifecycle.** Tunggu antrean encoder (`encodeQueueSize`) turun sebelum mengirim frame baru, dan **selalu panggil `.close()`** pada setiap `VideoFrame`, `AudioData`, dan `ImageBitmap` tepat setelah dipakai agar RAM/VRAM tidak bocor.

---

## 2. Arsitektur Modul & Matriks Pemilihan Jalur Export

```text
Timeline (Data Murni) ──┐
AssetPreloader (Ready) ─┼─► Renderer.draw(t) ─► VideoFrame (BT.709) ─► VideoEncoder ─┐
OfflineAudioContext    ─┘       (Main / Worker OffscreenCanvas + Backpressure)       ├─► Muxer / StreamTarget ─► MP4 / WebM
 (48 kHz Sample-Exact) ───────────────────────► AudioData (f32-planar) ─► AudioEncoder ─┘
```

| Jalur | Kapan Dipilih | Keunggulan Utama | Catatan Teknis |
| :--- | :--- | :--- | :--- |
| **A. WebCodecs + `Mediabunny` / `mp4-muxer` (Browser/Worker)** | Scene berbasis **Canvas 2D / WebGL / WebGPU / Three.js** | Cepat (Hardware GPU Encoder), tanpa server, CFR deterministik, mendukung streaming ke disk (`O(1)` RAM) | Wajib *feature-detect* `VideoEncoder.isConfigSupported()`; dimensi H.264 wajib **bilangan genap** |
| **B. Headless Browser (Playwright/Puppeteer) + FFmpeg Pipe (Node)** | Scene berbasis **DOM / HTML / CSS / SVG kompleks / GSAP** | Piksel identik 100% dengan rendering CSS browser, kualitas mezzanine/x264/x265/AV1 | Hindari `html2canvas`/`foreignObject` di browser karena lambat dan merusak filter/font CSS |
| **C. `ffmpeg.wasm` (Browser Transcode)** | Hanya bila butuh kontainer/filter khusus tanpa server pada klip pendek | Berjalan murni di sisi klien | Lambat & dibatasi memori WASM; jangan jadikan renderer utama video panjang |
| **D. `MediaRecorder` (Real-time Fallback)** | Cadangan darurat jika browser tidak mendukung WebCodecs dan tanpa server | Tersedia luas | **Wajib beri peringatan jujur** ke pengguna bahwa hasil real-time berisiko frame drop |

---

## 3. Checklist Determinisme Scene (Wajib Sebelum Frame 0)

- **PRNG Ber-Seed:** Ganti seluruh `Math.random()` dengan PRNG deterministik (mis. `mulberry32(seed)`) agar partikel, grain, dan guncangan kamera identik di setiap render.
- **Animasi CSS / WAAPI:** Pause dan seek manual setiap frame:
  ```js
  document.getAnimations({ subtree: true }).forEach(anim => {
    anim.pause();
    anim.currentTime = t * 1000;
  });
  ```
- **GSAP Timeline:** Matikan lag smoothing dan seek eksak:
  ```js
  gsap.ticker.lagSmoothing(0);
  masterTimeline.pause();
  masterTimeline.time(t, false);
  ```
- **Font & Gambar:** Tunggu `await document.fonts.ready` dan `await Promise.all(images.map(img => img.decode()))` **sebelum** loop frame dimulai (mencegah bug klasik frame awal memakai font sistem/kosong).
- **Elemen `<video>` Sumber:** Jangan pernah menggambar `<video>` yang sedang `play()`. Gunakan `VideoDecoder` (WebCodecs / Mediabunny) atau seek eksplisit dan tunggu event `seeked` selesai sebelum `ctx.drawImage`.
- **Simulasi Berbasis State (Partikel/Fisika):** Hitung maju secara sekuensial dari `frame = 0` dengan $\Delta t = 1 / \text{fps}$ tetap (fixed timestep).

---

## 4. Implementasi Referensi Mutakhir — Jalur A (WebCodecs + Streaming Disk + BT.709 + 48 kHz)

Mendukung **`Mediabunny`** (penerus modern terpadu dari `mp4-muxer`/`webm-muxer`) maupun `mp4-muxer`. Untuk video durasi panjang atau 4K, jalankan di **Dedicated Web Worker dengan `OffscreenCanvas`** dan tulis bertahap via **`StreamTarget` (`FileSystemWritableFileStream`)** agar memori tetap datar (`O(1)`):

```js
import { Muxer, ArrayBufferTarget, StreamTarget } from 'mp4-muxer';
// Catatan: Jika proyek memakai `mediabunny` (Output, Mp4OutputFormat, CanvasSource,
// AudioBufferSource, BufferTarget/StreamTarget), utamakan API Mediabunny yang sudah
// membungkus backpressure & colorSpace secara native.

export async function exportDeterministicMP4({
  canvas, width, height, fps = 30, durationSec,
  renderFrame, audioBuffer, bitrate = 10_000_000,
  writableStream = null, onProgress, signal
}) {
  // H.264 mewajibkan resolusi genap
  const evenW = width & ~1, evenH = height & ~1;
  const totalFrames = Math.round(durationSec * fps);
  const SAMPLE_RATE = 48000; // Standar sinkronisasi audio ekosistem

  const target = writableStream
    ? new StreamTarget(writableStream, { chunked: true, chunkSize: 16 * 1024 * 1024 })
    : new ArrayBufferTarget();

  const muxer = new Muxer({
    target,
    video: { codec: 'avc', width: evenW, height: evenH },
    audio: audioBuffer ? { codec: 'aac', numberOfChannels: 2, sampleRate: SAMPLE_RATE } : undefined,
    fastStart: writableStream ? false : 'in-memory',
  });

  let fatalEncoderError = null;
  const venc = new VideoEncoder({
    output: (chunk, meta) => muxer.addVideoChunk(chunk, meta),
    error: (err) => { fatalEncoderError = err; },
  });

  const codecCandidates = [
    evenW * evenH > 1920 * 1080 || fps > 30 ? 'avc1.640033' : 'avc1.640028', // High L5.1 / L4.0
    'avc1.4d002a', // Main L4.2 fallback
  ];

  let selectedConfig = null;
  for (const codec of codecCandidates) {
    for (const hw of ['prefer-hardware', 'no-preference']) {
      const candidate = {
        codec, width: evenW, height: evenH, bitrate, framerate: fps,
        latencyMode: 'quality', hardwareAcceleration: hw, avc: { format: 'avc' },
      };
      const check = await VideoEncoder.isConfigSupported(candidate);
      if (check.supported) { selectedConfig = check.config; break; }
    }
    if (selectedConfig) break;
  }
  if (!selectedConfig) throw new Error('WebCodecs H.264 tidak didukung pada perangkat/browser ini.');
  venc.configure(selectedConfig);

  const keyInterval = Math.max(1, Math.round(fps * 2));
  for (let i = 0; i < totalFrames; i++) {
    if (signal?.aborted) { venc.close(); throw new DOMException('Export dibatalkan', 'AbortError'); }
    if (fatalEncoderError) throw fatalEncoderError;

    const t = i / fps;
    await renderFrame(t, i);

    const timestamp = Math.round((i * 1_000_000) / fps);
    const nextTimestamp = Math.round(((i + 1) * 1_000_000) / fps);
    const frame = new VideoFrame(canvas, {
      timestamp,
      duration: nextTimestamp - timestamp,
      colorSpace: { primaries: 'bt709', transfer: 'bt709', matrix: 'bt709', fullRange: false },
    });

    try {
      venc.encode(frame, { keyFrame: i % keyInterval === 0 });
    } finally {
      frame.close(); // Wajib di blok finally agar tak pernah bocor saat error
    }

    // Backpressure ketat terhadap antrean encoder hardware/software
    while (venc.encodeQueueSize > 6) {
      if (fatalEncoderError) throw fatalEncoderError;
      await new Promise(r => setTimeout(r, 1));
    }
    if (i % 4 === 0) {
      onProgress?.((i + 1) / totalFrames);
      await new Promise(r => setTimeout(r, 0));
    }
  }

  await venc.flush();
  venc.close();
  if (fatalEncoderError) throw fatalEncoderError;

  if (audioBuffer) await encodeOfflineAudio48k(audioBuffer, muxer, SAMPLE_RATE);

  muxer.finalize();
  if (writableStream) { await writableStream.close(); return null; }
  return new Blob([muxer.target.buffer], { type: 'video/mp4' });
}

async function encodeOfflineAudio48k(buf, muxer, SR) {
  let audioErr = null;
  const aenc = new AudioEncoder({
    output: (chunk, meta) => muxer.addAudioChunk(chunk, meta),
    error: (e) => { audioErr = e; },
  });
  aenc.configure({ codec: 'mp4a.40.2', sampleRate: SR, numberOfChannels: 2, bitrate: 256_000 });

  const ch0 = buf.getChannelData(0);
  const ch1 = buf.numberOfChannels > 1 ? buf.getChannelData(1) : ch0;
  const CHUNK_FRAMES = 4800; // 100ms @ 48kHz

  for (let offset = 0; offset < buf.length; offset += CHUNK_FRAMES) {
    if (audioErr) throw audioErr;
    const n = Math.min(CHUNK_FRAMES, buf.length - offset);
    const planar = new Float32Array(n * 2);
    planar.set(ch0.subarray(offset, offset + n), 0);
    planar.set(ch1.subarray(offset, offset + n), n);

    const ad = new AudioData({
      format: 'f32-planar',
      sampleRate: SR,
      numberOfFrames: n,
      numberOfChannels: 2,
      timestamp: Math.round((offset * 1_000_000) / SR),
      data: planar,
    });
    try { aenc.encode(ad); } finally { ad.close(); }
    while (aenc.encodeQueueSize > 8) await new Promise(r => setTimeout(r, 1));
  }
  await aenc.flush();
  aenc.close();
  if (audioErr) throw audioErr;
}
```

---

## 5. Implementasi Referensi — Jalur B (Playwright/Puppeteer Cepat + FFmpeg BT.709)

Untuk scene DOM/CSS/GSAP, hindari kompresi PNG lambat per frame jika throughput tinggi dibutuhkan — gunakan `jpeg` kualitas `100` atau raw RGBA buffer via CDP/canvas readback, tunggu **dua `requestAnimationFrame`** di dalam `window.__seek(t)` agar compositor browser benar-benar melukis DOM, dan pasang tag warna **BT.709 eksplisit**:

```js
const ff = spawn('ffmpeg', [
  '-y', '-f', 'image2pipe', '-framerate', String(fps), '-i', '-',
  '-i', 'audio_48k24b.wav',
  '-c:v', 'libx264', '-preset', 'slow', '-crf', '16', '-pix_fmt', 'yuv420p',
  '-colorspace', 'bt709', '-color_primaries', 'bt709', '-color_trc', 'bt709',
  '-c:a', 'aac', '-b:a', '256k', '-ar', '48000',
  '-movflags', '+faststart', '-shortest', 'output_final.mp4',
], { stdio: ['pipe', 'inherit', 'inherit'] });
```

---

## 6. Delapan Aturan Anti-Gagal Export HTML Mandiri (`file://` Self-Contained)

Saat mengekspor proyek menjadi satu file `.html` yang dapat dibuka klik-dua-kali dari disk lokal (`file://`) tanpa server dan tanpa internet:
1. **Escape `</script>`** di dalam string/JSON inline menjadi `<\/script>` agar parser HTML tidak memutus tag script lebih awal.
2. **Jangan pernah pakai `html.replace(placeholder, codeString)` mentah!** Pola `$&`, `$'`, `` $` ``, `$$` di dalam kode minifikasi/data akan merusak hasil substitusi — **wajib** gunakan callback: `html.replace(placeholder, () => codeString)`.
3. **Larang `<script type="module">` dan `fetch('./lokal')`:** Protokol `file://` memblokir ES module CORS dan `fetch` relatif. Bundle menjadi satu `<script>` klasik (IIFE).
4. **Inline Seluruh Aset Eksternal:** Konversi font ke `data:font/woff2;base64,...` di `@font-face`, gambar ke Data URI/Blob dari Base64, dan audio ke Base64 yang di-decode via `audioCtx.decodeAudioData`.
5. **Sanitasi Karakter JSON di Dalam JS:** Escape `U+2028` dan `U+2029` serta hindari interpolasi template literal mentah.
6. **Batas Ukuran Memori Base64:** Beri estimasi ukuran file dan kompres aset besar sebelum di-embed.
7. **Tunda `URL.revokeObjectURL(url)`** minimal `10–30 detik` setelah klik `<a download>` agar unduhan file besar tidak terputus di tengah jalan.
8. **Verifikasi Offline Nyata:** Uji buka dari `file://` dengan jaringan mati dan DevTools Console bersih (`0` error).

---

## 7. Verifikasi Objektif Hasil Export (`ffprobe`)

Jangan pernah menyatakan export berhasil tanpa memverifikasi CFR, kontinuitas PTS, tag warna, dan sinkronisasi durasi A/V:

```bash
# 1. Pastikan r_frame_rate == avg_frame_rate (CFR murni) & tag warna bt709 terpasang
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,pix_fmt,r_frame_rate,avg_frame_rate,nb_frames,duration,color_space,color_primaries,color_transfer \
  -of default=nw=1 output_final.mp4

# 2. Deteksi celah/lompatan PTS antar-frame (output wajib KOSONG!)
ffprobe -v error -select_streams v:0 -show_entries frame=pts_time -of csv=p=0 output_final.mp4 \
  | awk -v fps=30 'NR>1{d=$1-p; if (d>1.5/fps || d<0.5/fps) print "DROP/JITTER frame",NR,"delta",d} {p=$1}'

# 3. Bandingkan durasi stream video vs audio (selisih wajib < 1 frame)
ffprobe -v error -show_entries stream=codec_type,sample_rate,duration -of csv=p=0 output_final.mp4
```

---

## 8. Sinkronisasi Ekosistem & Serah-Terima Lintas-Skill

- **Penyuntingan Video Kode & Iklan 9:16 (`cinematic-film-editor` — [SKILL.md](../Film/SKILL.md) & `promotion-master-editor` — [SKILL.md](../Editor%20promosi/SKILL.md)):** Terima struktur timeline ber-frame eksak, kurva easing sinematik, serta tata letak safe-zone 9:16 (`1080×1920`) untuk dirender mulus tanpa frame drop.
- **Audio Offline & Loudness (`professional-audio-production-engineer` — [SKILL.md](../Audio/SKILL.md)):** Campur seluruh audio lewat `OfflineAudioContext` pada **`48000 Hz`** dengan headroom `≤ -1.5 dBTP` dan target `-14 LUFS` untuk distribusi web/sosial.
- **Akurasi Warna OKLCH / P3 / BT.709 (`visual-color-mastery` — [SKILL.md](../warna/SKILL.md) & `imax-dolby-vision-visual-master` — [SKILL.md](../Imax%20and%20dolby%20vision/SKILL.md)):** Pastikan gradien OKLCH diberi sedikit dither/grain halus (`1–2%`) sebelum kompresi `yuv420p` 8-bit dan diberi flag `bt709` eksplisit agar warna tidak pucat pasca-export.
- **Pipeline Encoding Berat & QC VMAF (`professional-film-video-rendering-engineer` — [SKILL.md](../Rendering/SKILL.md)):** Eskalasi ke `Rendering` bila proyek membutuhkan urutan OpenEXR 16/32-bit, mezzanine ProRes/DNxHR, HDR10/Dolby Vision, atau pengukuran skor VMAF.
- **Audit Keamanan & Kebocoran Memori (`professional-software-audit-fix-and-release` — [SKILL.md](../Audit/SKILL.md)):** Validasi penutupan resource (`finally { frame.close() }`), pembatalan `AbortSignal`, sanitasi argumen `spawn('ffmpeg', [...])` (tanpa shell injection!), dan kejujuran label verifikasi (`Verified — Executed` vs `Planned / Conceptual`).
- **Memori Proyek (`memory-md` — [SKILL.md](../Memory/SKILL.md)):** Simpan pilihan jalur export (WebCodecs/Mediabunny vs Playwright+FFmpeg) dan target resolusi/FPS proyek di `/areas/<proyek>.md`.

---

## 9. Checklist Akhir Sebelum Menyatakan Selesai

- [ ] `renderFrame(t)` 100% murni dari waktu virtual `t = i / fps` dan PRNG ber-seed.
- [ ] Font (`document.fonts.ready`), gambar (`decode()`), dan decoder video sumber siap sebelum frame `0`.
- [ ] Backpressure aktif, `StreamTarget` dipakai untuk durasi panjang, dan seluruh `VideoFrame`/`AudioData` di-`close()` dalam blok `finally`.
- [ ] Audio dirender via `OfflineAudioContext` pada `48 kHz` dan sinkron penuh dengan video.
- [ ] Metadata warna `bt709` dipasang eksplisit; resolusi H.264 dipastikan genap.
- [ ] Untuk export HTML mandiri: lolos 8 aturan anti-gagal pada `file://` tanpa internet.
- [ ] Render dua kali menghasilkan output identik; hasil `ffprobe` (atau keterbatasan jika belum dijalankan) dilaporkan jujur.
