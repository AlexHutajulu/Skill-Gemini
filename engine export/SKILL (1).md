---
name: video-export-engine
description: Ahli merancang, membangun, mendiagnosis, dan memperbaiki engine export video dan rendering OFFLINE yang lancar (tidak patah-patah) untuk video berbasis canvas, HTML/CSS/GSAP, WebGL, atau kode (Remotion, engine kustom). Gunakan skill ini setiap kali pengguna menyebut export video, render offline, rendering frame-by-frame, hasil video patah-patah/stutter/lag/frame drop/tidak mulus, MediaRecorder, captureStream, WebCodecs, VideoEncoder, muxer, WebM, MP4, H.264, FFmpeg/ffmpeg.wasm, Puppeteer/Playwright render, audio tidak sinkron, durasi/seek WebM rusak, warna pucat setelah export, atau export video ke HTML mandiri (self-contained) — termasuk ketika pengguna hanya bilang "export videonya jelek/gagal/berat" tanpa menyebut istilah teknis. Also use for English requests about deterministic offline rendering, canvas-to-video export pipelines, and video encoding performance.
---

# Engine Export Video & Rendering Offline

Skill ini membuat Claude bekerja seperti insinyur rendering: membangun pipeline export yang **deterministik, lancar, dan tidak bergantung pada kecepatan komputer saat export**. Hasilnya harus identik setiap kali dirender, di mesin cepat maupun lambat.

## 1. Prinsip inti (pahami alasannya dulu)

**Penyebab utama video patah-patah adalah merekam secara real-time.** Cara lama — `canvas.captureStream()` + `MediaRecorder`, atau screen capture — mengikat video ke jam dinding (wall clock). Kalau satu frame telat digambar, tab di-throttle, atau encoder sibuk, frame itu *hilang atau terlambat* dan tertulis permanen di file. Hasilnya: frame rate tidak konstan (VFR), gerakan tersendat, durasi/seek WebM rusak, audio melenceng.

**Solusinya: render offline berbasis waktu virtual.** Engine tidak "menunggu waktu berjalan"; engine *menghitung* frame ke-N dengan waktu `t = N / fps`, menggambarnya sampai selesai, lalu mengirimnya ke encoder. Jika satu frame butuh 2 detik untuk digambar, tidak masalah — video hasil tetap mulus karena timestamp ditentukan oleh nomor frame, bukan oleh jam.

Tiga aturan yang tidak boleh dilanggar:
1. **Waktu adalah input, bukan sumber.** Seluruh scene = fungsi murni dari `t` (`draw(t)`). Tidak ada keadaan yang bergantung pada waktu nyata.
2. **Timestamp dihitung dari nomor frame**, bukan diukur.
3. **Backpressure.** Jangan kirim frame lebih cepat dari kemampuan encoder; tunggu antreannya turun.

## 2. Arsitektur yang direkomendasikan

```
Timeline (data murni)  ─┐
Assets (preload+decode) ─┼─►  Renderer.draw(t) ──► VideoFrame ──► Encoder ──► Muxer ──► File
AudioMixer (offline)   ─┘                            ▲                          ▲
                                          Backpressure + Progress + Cancel      │
                                                  Audio ──► AudioEncoder ───────┘
```

Pisahkan modul agar mudah dites dan diganti:
- **Timeline** — daftar klip/layer/keyframe sebagai data. Tidak menggambar.
- **Renderer** — `draw(ctx, t)`. Dipakai bersama oleh **preview** dan **export** (satu sumber kebenaran, sehingga preview = hasil).
- **AssetLoader** — memuat dan men-decode semua gambar, font, video, audio *sebelum* render dimulai.
- **AudioMixer** — mencampur audio lewat `OfflineAudioContext`.
- **Exporter (fasad)** — menerima `{format, width, height, fps, bitrate}`, mengembalikan `Blob`/stream; menyediakan `onProgress` dan `AbortSignal`.
- **CapabilityDetector** — memilih jalur export terbaik (bagian 3).

## 3. Pilih jalur export (urut dari terbaik)

| Jalur | Kapan dipakai | Kelebihan | Catatan |
|---|---|---|---|
| **A. WebCodecs + muxer (di browser)** | Scene berbasis **canvas/WebGL** | Cepat, tanpa server, hardware encoder, deterministik | Dukungan antar-browser berbeda → wajib feature-detect |
| **B. Browser headless + FFmpeg (Node)** | Scene berbasis **DOM/CSS/GSAP/HTML** | Akurat untuk HTML apa pun, kualitas tinggi | Butuh Node, Chromium, FFmpeg; lebih lambat |
| **C. ffmpeg.wasm** | Perlu transcode/format lain di browser | Tanpa server | Lambat dan boros memori; hindari untuk video panjang |
| **D. MediaRecorder (realtime)** | Cadangan terakhir | Selalu ada | Rentan patah-patah; beri peringatan jelas ke pengguna |

Aturan pemilihan: **canvas → A**; **elemen DOM/CSS → B** (menggambar DOM ke canvas lewat html2canvas/foreignObject lambat dan tidak akurat); jangan jatuh ke D tanpa memberi tahu bahwa kualitasnya tidak dijamin.

```js
function detectExportPath() {
  const hasWebCodecs = 'VideoEncoder' in window && 'VideoFrame' in window;
  return hasWebCodecs ? 'webcodecs' : ('MediaRecorder' in window ? 'mediarecorder' : 'none');
}
```

## 4. Membuat scene deterministik

Cari dan hilangkan semua sumber waktu nyata:
- `Date.now()`, `performance.now()`, delta `requestAnimationFrame`, `setTimeout/setInterval` untuk animasi → ganti dengan `t` dari loop export.
- `Math.random()` tanpa seed → pakai PRNG ber-seed (mis. mulberry32) supaya partikel/noise identik tiap render.
- **Animasi CSS/WAAPI** → hentikan dan seek manual:
  ```js
  document.getAnimations().forEach(a => { a.pause(); a.currentTime = t * 1000; });
  ```
- **GSAP** → nonaktifkan lag smoothing dan seek timeline:
  ```js
  gsap.ticker.lagSmoothing(0);
  tl.pause(); tl.time(t, false);
  ```
- **Elemen `<video>` sebagai sumber** → seek lalu tunggu frame siap (`seeked` / `requestVideoFrameCallback`), atau decode dengan WebCodecs `VideoDecoder` / Mediabunny. Jangan menggambar `video` yang sedang "berjalan sendiri".
- **Font & gambar** → `await document.fonts.ready` dan `await img.decode()` sebelum frame pertama; frame awal yang memakai font cadangan adalah bug klasik.
- Efek berbasis akumulasi antar-frame (trail, simulasi) → harus dihitung maju dari frame 0 secara berurutan, atau dibuat sebagai fungsi `t` murni.

**Uji determinisme:** render frame yang sama dua kali dan bandingkan hash piksel. Jika berbeda, masih ada sumber waktu/random tersembunyi.

## 5. Implementasi referensi — Jalur A (WebCodecs → MP4)

```js
import { Muxer, ArrayBufferTarget } from 'mp4-muxer';
// Catatan: Mediabunny adalah penerus dari mp4-muxer/webm-muxer. Cek dokumentasi
// versi yang dipakai dan sesuaikan API bila proyek sudah memakainya.

export async function exportMP4({ canvas, width, height, fps, durationSec,
                                  renderFrame, audioBuffer, bitrate = 8_000_000,
                                  onProgress, signal }) {
  const total = Math.round(durationSec * fps);
  const SR = 48000;

  const muxer = new Muxer({
    target: new ArrayBufferTarget(),
    video: { codec: 'avc', width, height },
    audio: audioBuffer ? { codec: 'aac', numberOfChannels: 2, sampleRate: SR } : undefined,
    fastStart: 'in-memory',
  });

  let encodeError = null;
  const venc = new VideoEncoder({
    output: (chunk, meta) => muxer.addVideoChunk(chunk, meta),
    error: (e) => { encodeError = e; },
  });

  const config = {
    codec: fps > 30 ? 'avc1.64002A' : 'avc1.640028', // High profile; L4.2 untuk 1080p60
    width, height, bitrate, framerate: fps,
    latencyMode: 'quality',
    avc: { format: 'avc' },
  };
  const support = await VideoEncoder.isConfigSupported(config);
  if (!support.supported) throw new Error('Konfigurasi encoder tidak didukung browser ini');
  venc.configure(config);

  const keyEvery = Math.round(fps * 2);
  for (let i = 0; i < total; i++) {
    if (signal?.aborted) throw new DOMException('Export dibatalkan', 'AbortError');
    if (encodeError) throw encodeError;

    await renderFrame(i / fps, i);            // harus SELESAI menggambar ke canvas

    const timestamp = Math.round(i * 1e6 / fps);               // mikrodetik, dari nomor frame
    const duration  = Math.round((i + 1) * 1e6 / fps) - timestamp;
    const frame = new VideoFrame(canvas, { timestamp, duration });
    venc.encode(frame, { keyFrame: i % keyEvery === 0 });
    frame.close();                            // wajib, kalau tidak memori bocor

    while (venc.encodeQueueSize > 8) await new Promise(r => setTimeout(r, 0)); // backpressure
    if (i % 4 === 0) { onProgress?.(i / total); await new Promise(r => setTimeout(r, 0)); } // beri napas UI
  }
  await venc.flush();

  if (audioBuffer) await encodeAudio(audioBuffer, muxer, SR);

  muxer.finalize();
  return new Blob([muxer.target.buffer], { type: 'video/mp4' });
}

async function encodeAudio(buf, muxer, SR) {
  const aenc = new AudioEncoder({
    output: (c, m) => muxer.addAudioChunk(c, m),
    error: (e) => { throw e; },
  });
  aenc.configure({ codec: 'mp4a.40.2', sampleRate: SR, numberOfChannels: 2, bitrate: 192_000 });
  const L = buf.getChannelData(0);
  const R = buf.getChannelData(buf.numberOfChannels > 1 ? 1 : 0);
  const CH = SR; // 1 detik per potongan
  for (let off = 0; off < buf.length; off += CH) {
    const n = Math.min(CH, buf.length - off);
    const data = new Float32Array(n * 2);
    data.set(L.subarray(off, off + n), 0);       // planar: semua L lalu semua R
    data.set(R.subarray(off, off + n), n);
    const ad = new AudioData({ format: 'f32-planar', sampleRate: SR, numberOfFrames: n,
      numberOfChannels: 2, timestamp: Math.round(off / SR * 1e6), data });
    aenc.encode(ad); ad.close();
  }
  await aenc.flush();
}
```

**Untuk WebM:** pakai VP9 (`vp09.00.10.08`) atau AV1 dengan audio Opus (`opus`) dan `webm-muxer`. **Resolusi harus genap** untuk H.264.

**Audio offline:** campur semua suara dengan `OfflineAudioContext(2, SR * durationSec, SR)`, jadwalkan source pada waktu mutlaknya, lalu `await ctx.startRendering()`. Jangan merekam audio dari `AudioContext` real-time.

**Frame rate pecahan (23,976 / 29,97):** hitung timestamp dengan rasio `i * 1001 / 24000 * 1e6`, bukan `1/23.976`, agar tidak ada drift.

## 6. Implementasi referensi — Jalur B (headless + FFmpeg)

Untuk scene HTML/CSS/GSAP. Halaman harus menyediakan `window.__seek(t)` yang mengembalikan Promise setelah scene siap digambar.

```js
import puppeteer from 'puppeteer';
import { spawn } from 'node:child_process';

const fps = 30, total = Math.round(durationSec * fps);
const browser = await puppeteer.launch({ args: ['--hide-scrollbars', '--force-device-scale-factor=1'] });
const page = await browser.newPage();
await page.setViewport({ width: 1920, height: 1080 });
await page.goto(url);
await page.evaluate(() => document.fonts.ready);

const ff = spawn('ffmpeg', [
  '-y', '-f', 'image2pipe', '-framerate', String(fps), '-i', '-',
  '-c:v', 'libx264', '-pix_fmt', 'yuv420p', '-crf', '16', '-preset', 'medium',
  '-movflags', '+faststart', 'out.mp4',
], { stdio: ['pipe', 'inherit', 'inherit'] });

for (let i = 0; i < total; i++) {
  await page.evaluate(t => window.__seek(t), i / fps);
  const png = await page.screenshot({ type: 'png' });
  if (!ff.stdin.write(png)) await new Promise(r => ff.stdin.once('drain', r));
}
ff.stdin.end();
await new Promise(r => ff.on('close', r));
await browser.close();
```

Di dalam `__seek`: set waktu (bagian 4), `await` aset yang tertunda, lalu tunggu dua `requestAnimationFrame` agar browser benar-benar melukis. Untuk audio: render terpisah lalu gabungkan, mis. `ffmpeg -i out.mp4 -i audio.wav -c:v copy -c:a aac -b:a 192k -shortest final.mp4`.

## 7. Export ke HTML mandiri (self-contained)

HTML hasil export harus bisa dibuka dengan klik dua kali dari `file://`, tanpa internet dan tanpa server.

**Struktur:** satu file berisi (1) data timeline, (2) runtime engine yang sama dengan preview, (3) aset yang di-embed (gambar/font/audio sebagai data URI atau base64), (4) UI pemutar (play/pause/seek), semuanya inline.

**Penyebab export HTML gagal yang paling sering — periksa berurutan:**
1. **`</script>` di dalam script inline** memutus tag lebih awal → escape menjadi `<\/script>` saat menyisipkan kode ke template.
2. **`String.replace(placeholder, kode)`** merusak kode karena pola khusus `$&`, `$'`, `` $` ``, `$1` di dalam string pengganti → pakai fungsi: `html.replace(placeholder, () => kode)`.
3. **`<script type="module">` / `import` / `fetch()` relatif** diblokir CORS pada `file://` → inline semua, jangan fetch aset lokal; gunakan satu script klasik.
4. **Aset eksternal** (CDN, Google Fonts, URL gambar) → unduh dan embed sebagai base64; font sebagai woff2 data URI.
5. **Karakter bermasalah** di JSON yang disisipkan (`U+2028/2029`, backtick, `${`) → serialisasi dengan `JSON.stringify` dan escape sesuai konteks, jangan tempel string mentah ke template literal.
6. **Ukuran:** audio/video besar membuat file raksasa → kompres aset, atau beri peringatan ukuran sebelum export.
7. **Unduhan:** `URL.revokeObjectURL` terlalu cepat membatalkan download → tunda beberapa detik.
8. **Uji nyata:** buka hasilnya langsung dari disk di browser bersih, dengan konsol terbuka dan jaringan dimatikan.

## 8. Performa render

- **Cache layer statis** ke `OffscreenCanvas`/`ImageBitmap`; gambar ulang hanya yang bergerak.
- **Pindahkan ke Worker** (`OffscreenCanvas` di Worker) agar UI tidak membeku dan encode bisa paralel.
- Hindari `getImageData` per frame, `ctx.filter` berat, dan layout thrash pada DOM.
- Gunakan `createImageBitmap` untuk aset; `close()` setiap `VideoFrame`/`ImageBitmap`/`AudioData` setelah dipakai.
- **Jangan menumpuk hasil di memori** untuk video panjang: tulis bertahap lewat target streaming (File System Access API / muxer `StreamTarget`, atau mode fragmented MP4).
- Prefer hardware encoder (`hardwareAcceleration: 'prefer-hardware'`), fallback ke software jika `isConfigSupported` gagal.
- Sediakan **progress, perkiraan sisa waktu, dan tombol batal**; export panjang tanpa umpan balik terasa seperti crash.

## 9. Kualitas gambar & warna

- **Warna pucat/bergeser** setelah export biasanya karena tag warna tidak cocok. Gunakan BT.709 dan, bila didukung, set `colorSpace` pada `VideoFrame` (`{primaries:'bt709', transfer:'bt709', matrix:'bt709'}`); di FFmpeg tambahkan `-colorspace bt709 -color_primaries bt709 -color_trc bt709`.
- Pixel format `yuv420p` untuk kompatibilitas luas; cek hasil di browser, QuickTime/Windows player, dan ponsel.
- Gradien/langit sering "banding": tambahkan sedikit noise/dither halus sebelum encode dan naikkan bitrate.
- Bitrate awal 1080p30: 8–12 Mbps (H.264). Untuk teks tajam/animasi vektor, naikkan atau pakai CRF 16–18 pada FFmpeg.
- Keyframe tiap ±2 detik agar seek lancar.

## 10. Diagnosis cepat: gejala → penyebab → perbaikan

| Gejala | Penyebab paling mungkin | Perbaikan |
|---|---|---|
| Gerakan **patah-patah** padahal preview mulus | Export memakai MediaRecorder/captureStream real-time; frame jatuh saat beban tinggi | Pindah ke render offline (Jalur A/B) |
| Patah-patah **hanya saat tab di background** | Throttling `requestAnimationFrame` | Loop export tidak bergantung rAF; atau jaga tab tetap aktif |
| Durasi WebM salah / tidak bisa seek | WebM dari MediaRecorder tanpa header durasi, VFR | Muxer yang benar (offline) atau re-encode CFR dengan FFmpeg |
| Audio **melenceng** makin lama | Audio direkam real-time, timestamp tidak dari satu timeline | Audio offline + timestamp dari sampel; satu jam referensi |
| Ada frame **kosong/font salah** di awal | Aset/font belum siap saat frame 0 | `await` fonts/decode sebelum mulai |
| Hasil **beda tiap export** | Random tanpa seed / waktu nyata | PRNG ber-seed; hilangkan `Date.now` |
| Browser **crash / out of memory** | Frame/chunk menumpuk, tidak di-`close()`, buffer raksasa | Backpressure, `close()`, target streaming |
| Warna **pucat** | Tag warna/matrix tidak cocok | Set BT.709 konsisten |
| Export **sangat lambat** | Render per frame berat, readback CPU, tanpa cache | Cache layer, Worker, kurangi filter |
| File **kosong/0 detik** | `flush()`/`finalize()` tidak ditunggu, error encoder tertelan | `await` flush; tangkap `error` callback |
| **HTML export gagal** | Lihat bagian 7 | Ikuti daftar periksa 1–8 |

Jika terpaksa memperbaiki file hasil MediaRecorder: `ffmpeg -i in.webm -vf fps=30 -c:v libx264 -pix_fmt yuv420p -movflags +faststart out.mp4` memaksa frame rate konstan, tetapi frame yang sudah hilang tidak bisa dipulihkan.

## 11. Memverifikasi hasil (jangan hanya "terlihat baik")

```bash
# Frame rate konstan, jumlah frame & durasi sesuai harapan
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,r_frame_rate,avg_frame_rate,nb_frames,duration \
  -of default=nw=1 out.mp4

# Cari lompatan timestamp (frame hilang/telat) untuk 30 fps
ffprobe -v error -select_streams v:0 -show_entries frame=pts_time -of csv=p=0 out.mp4 \
  | awk -v fps=30 'NR>1{d=$1-p; if (d>1.5/fps || d<0.5/fps) print "frame",NR,"delta",d} {p=$1}'

# Durasi audio vs video harus nyaris sama
ffprobe -v error -show_entries stream=codec_type,duration -of csv=p=0 out.mp4
```
`r_frame_rate` dan `avg_frame_rate` harus sama; skrip `awk` tidak boleh mencetak apa pun. Selain itu: bandingkan frame awal/tengah/akhir dengan preview, putar di minimal tiga pemutar berbeda, dan render dua kali untuk memastikan hasilnya identik.

## 12. Cara Claude bekerja dengan skill ini

**Saat diminta membangun engine:** tanyakan (hanya bila belum jelas) satu hal paling menentukan — *scene-nya canvas atau DOM/HTML?* — karena itu menentukan jalur. Lalu keluarkan modul lengkap yang bisa dijalankan (Exporter, CapabilityDetector, contoh pemakaian), bukan potongan abstrak.

**Saat diminta memperbaiki/diagnosis kode yang ada:**
1. Baca kode export; cari `MediaRecorder`, `captureStream`, `Date.now`, `performance.now`, `requestAnimationFrame`, `Math.random`, `setTimeout`.
2. Tentukan penyebab utama memakai tabel bagian 10 dan **jelaskan alasannya**.
3. Berikan perbaikan paling berdampak dulu (biasanya: pindah ke loop waktu virtual), baru optimasi.
4. Sertakan cara memverifikasi (bagian 11).

**Saat tidak bisa menjalankan kode:** jujur menyatakan bahwa implementasi belum diuji di browser/perangkat pengguna, dan sebutkan hal yang perlu dicek (dukungan codec per browser, versi library muxer).

**Gaya:** lugas, teknis, beri alasan di balik tiap keputusan; satu rekomendasi utama dengan trade-off nyata, bukan daftar opsi tanpa arah.

## 13. Checklist sebelum menyatakan selesai

- [ ] Scene = fungsi murni dari `t`; tidak ada waktu nyata / random tanpa seed
- [ ] Timestamp dari nomor frame; CFR terverifikasi dengan `ffprobe`
- [ ] Backpressure encoder; semua `VideoFrame`/`AudioData`/`ImageBitmap` di-`close()`
- [ ] Font, gambar, video siap sebelum frame 0
- [ ] Audio dirender offline dan sinkron dengan video
- [ ] Feature-detect + fallback jelas; peringatan bila jatuh ke MediaRecorder
- [ ] Progress, batal, dan penanganan error yang tidak menelan kegagalan
- [ ] Memori aman untuk durasi panjang (streaming / segmentasi)
- [ ] Warna BT.709 konsisten; diuji di beberapa pemutar
- [ ] Export HTML dibuka dari `file://` tanpa internet dan tanpa error konsol
- [ ] Render dua kali menghasilkan output identik
