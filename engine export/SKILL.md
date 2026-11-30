---
name: video-export
description: >-
  Specialist engineer for designing, building, diagnosing, and fixing smooth,
  zero-frame-drop OFFLINE deterministic video export engines for Canvas 2D,
  WebGL/WebGPU, Three.js, HTML/CSS/SVG, GSAP, and Remotion. Use whenever handling
  browser or headless video export, stutter/lag/frame drops, WebCodecs, VideoEncoder,
  AudioEncoder, Mediabunny, mp4-muxer, webm-muxer, MediaRecorder, OfflineAudioContext,
  OffscreenCanvas Workers, Playwright/Puppeteer + FFmpeg pipes, washed-out export
  colors, or self-contained file:// HTML exports.
---

# Video Export Engine

Operate as a Principal Rendering & Media Systems Engineer: build video export pipelines that are **100% deterministic, Constant Frame Rate (CFR), memory-safe, color-accurate (`BT.709`), audio-locked (`48 kHz`), and completely independent of host machine speed**. Frame `N` must render identically on a slow mobile device or a fast workstation. Respond in the user's active language unless requested otherwise.

---

## 1. First Principles: Why Exports Stutter & Virtual-Time Determinism

**Real-time capture (`canvas.captureStream()` + `MediaRecorder` or screen capture) is the primary cause of choppy exports.** Real-time recording ties frames to the wall clock: whenever a frame renders late due to GC pauses, heavy shaders, or background-tab throttling, that frame is *permanently dropped or delayed*, producing Variable Frame Rate (VFR), motion judder, broken WebM duration/seek headers, and A/V sync drift.

**The solution: Offline Virtual-Time Rendering (`t = frameIndex / fps`).**
Enforce three non-negotiable laws:
1. **Pure Function of Virtual Time (`await renderFrame(t, frameIndex)`).** Eliminate all wall-clock calls (`Date.now()`, `performance.now()`, `requestAnimationFrame` deltas, `setTimeout`) from animation logic.
2. **Frame-Derived Timestamps.** Compute timestamps strictly from `frameIndex` (using exact rational math for NTSC rates such as `23.976` → `Math.round(i * 1001 / 24000 * 1e6)` microseconds for zero drift).
3. **Encoder Backpressure & Resource Cleanup.** Throttle frame submission whenever `encodeQueueSize` grows, and **always call `.close()`** on every `VideoFrame`, `AudioData`, and `ImageBitmap` inside a `finally` block to prevent RAM/VRAM exhaustion.

---

## 2. Architecture & Export Path Selection Matrix

```text
Timeline (Pure Data)   ──┐
AssetPreloader (Ready) ──┼─► Renderer.draw(t) ─► VideoFrame (BT.709) ─► VideoEncoder ─┐
OfflineAudioContext    ──┘     (Main / Worker OffscreenCanvas + Backpressure)         ├─► Muxer / StreamTarget ─► MP4 / WebM
 (48 kHz Sample-Exact) ────────────────────────► AudioData (f32-planar) ─► AudioEncoder ─┘
```

| Path | Best For | Key Strengths | Engineering Notes |
| :--- | :--- | :--- | :--- |
| **A. WebCodecs + `Mediabunny` / `mp4-muxer` (Browser/Worker)** | **Canvas 2D / WebGL / WebGPU / Three.js** scenes | Fast hardware GPU encode, serverless, exact CFR, `O(1)` RAM disk streaming | Feature-detect via `VideoEncoder.isConfigSupported()`; H.264 dimensions **must be even** |
| **B. Headless Browser (Playwright/Puppeteer) + FFmpeg Pipe (Node)** | **DOM / HTML / CSS / complex SVG / GSAP** scenes | 100% authentic browser CSS/font rendering, ProRes/x264/x265/AV1 quality | Never rasterize complex DOM via `html2canvas`/`foreignObject` (slow and inaccurate) |
| **C. `ffmpeg.wasm` (In-Browser Transcode)** | Short-clip container/filter conversions without a server | Pure client-side | Slow and WASM-memory-bound; avoid as primary long-form renderer |
| **D. `MediaRecorder` (Real-Time Fallback)** | Last-resort fallback when WebCodecs & Node are unavailable | Broad browser presence | **Warn user explicitly** that real-time capture cannot guarantee zero frame drops |

---

## 3. Scene Determinism Checklist (Mandatory Before Frame 0)

- **Seeded PRNG:** Replace every `Math.random()` with a deterministic seeded generator (e.g., `mulberry32(seed)`) so particles, grain, and camera shake stay identical across runs.
- **CSS / WAAPI Animations:** Pause and seek explicitly per frame:
  ```js
  document.getAnimations({ subtree: true }).forEach(anim => {
    anim.pause();
    anim.currentTime = t * 1000;
  });
  ```
- **GSAP Timelines:** Disable lag smoothing and seek deterministically:
  ```js
  gsap.ticker.lagSmoothing(0);
  masterTimeline.pause();
  masterTimeline.time(t, false);
  ```
- **Fonts & Images:** Await `document.fonts.ready` and `Promise.all(images.map(img => img.decode()))` **before** Frame `0` (prevents fallback-font flashes on opening frames).
- **Source `<video>` Elements:** Never draw a free-playing `<video>`. Decode via WebCodecs `VideoDecoder` / `Mediabunny` or seek explicitly and await `seeked` before `ctx.drawImage`.
- **Stateful Simulations (Trails/Physics):** Step sequentially from `frame = 0` using fixed $\Delta t = 1 / \text{fps}$.

---

## 4. Reference Implementation — Path A (WebCodecs + Disk Streaming + BT.709 + 48 kHz)

Supports **`Mediabunny`** (the unified modern successor to `mp4-muxer`/`webm-muxer`) as well as `mp4-muxer`. For long or 4K exports, run inside a **Dedicated Web Worker with `OffscreenCanvas`** and stream chunks via **`StreamTarget` (`FileSystemWritableFileStream`)** for flat `O(1)` memory usage:

```js
import { Muxer, ArrayBufferTarget, StreamTarget } from 'mp4-muxer';
// Note: When `mediabunny` (Output, Mp4OutputFormat, CanvasSource, AudioBufferSource,
// BufferTarget/StreamTarget) is installed, prefer Mediabunny's native pipeline API.

export async function exportDeterministicMP4({
  canvas, width, height, fps = 30, durationSec,
  renderFrame, audioBuffer, bitrate = 10_000_000,
  writableStream = null, onProgress, signal
}) {
  // H.264 requires even width and height
  const evenW = width & ~1, evenH = height & ~1;
  const totalFrames = Math.round(durationSec * fps);
  const SAMPLE_RATE = 48000; // Ecosystem unified audio standard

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
  if (!selectedConfig) throw new Error('WebCodecs H.264 is not supported in this browser/device.');
  venc.configure(selectedConfig);

  const keyInterval = Math.max(1, Math.round(fps * 2));
  for (let i = 0; i < totalFrames; i++) {
    if (signal?.aborted) { venc.close(); throw new DOMException('Export aborted', 'AbortError'); }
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
      frame.close(); // Mandatory in finally block to prevent GPU/RAM leaks
    }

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

## 5. Reference Implementation — Path B (Headless Browser + FFmpeg BT.709 Pipe)

For DOM/CSS/GSAP scenes, expose `window.__seek(t)` awaiting pending assets plus **two `requestAnimationFrame` ticks** so the browser compositor finishes painting, then pipe frames into FFmpeg with explicit **BT.709** flags:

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

## 6. Eight Rules for Bulletproof Self-Contained `file://` HTML Exports

When exporting an interactive/playable `.html` bundle that opens directly via double-click from local disk (`file://`) offline:
1. **Escape `</script>`** inside inline JS/JSON payloads as `<\/script>` so the HTML parser never terminates the script tag prematurely.
2. **Never pass raw code strings as the second argument of `html.replace(placeholder, code)`!** Special replacement patterns (`$&`, `$'`, `` $` ``, `$$`) corrupt minified JS/JSON—**always** use a function callback: `html.replace(placeholder, () => code)`.
3. **Avoid `<script type="module">` and relative `fetch()`:** `file://` enforces strict CORS blocking on ES modules and local fetches; bundle into classic inline `<script>` IIFEs.
4. **Embed All External Assets:** Inline fonts as `data:font/woff2;base64,...`, images as Base64 Data URIs/Blobs, and audio as Base64 decoded via `decodeAudioData`.
5. **Sanitize Embedded JSON:** Escape `U+2028` / `U+2029` line separators and avoid raw template-literal interpolation.
6. **Guard Bundle Size:** Compress large media assets or warn before multi-hundred-MB Base64 expansion.
7. **Delay `URL.revokeObjectURL(url)`** by `10–30 seconds` after triggering `<a download>` so large downloads finish cleanly.
8. **Offline Smoke Test:** Verify from `file://` with network disabled and zero DevTools Console errors.

---

## 7. Objective Post-Export Verification (`ffprobe`)

Never declare an export healthy without checking CFR parity, PTS continuity, color tags, and A/V stream alignment:

```bash
# 1. Verify r_frame_rate == avg_frame_rate (true CFR) & explicit bt709 color signaling
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,pix_fmt,r_frame_rate,avg_frame_rate,nb_frames,duration,color_space,color_primaries,color_transfer \
  -of default=nw=1 output_final.mp4

# 2. Scan frame-by-frame PTS deltas for dropped/jittered frames (output must be EMPTY)
ffprobe -v error -select_streams v:0 -show_entries frame=pts_time -of csv=p=0 output_final.mp4 \
  | awk -v fps=30 'NR>1{d=$1-p; if (d>1.5/fps || d<0.5/fps) print "DROP/JITTER frame",NR,"delta",d} {p=$1}'

# 3. Verify video vs audio stream duration alignment (delta < 1 frame)
ffprobe -v error -show_entries stream=codec_type,sample_rate,duration -of csv=p=0 output_final.mp4
```

---

## 8. Ecosystem Synchronization & Cross-Skill Handoff

- **Code-Driven Cinema & 9:16 Ads (`film-editor` — [SKILL.md](../Film/SKILL.md) & `promo-editor` — [SKILL.md](../Editor%20promosi/SKILL.md)):** Receive frame-accurate timelines, cinematic easing curves, and 9:16 safe-zone layouts (`1080×1920`) for zero-drop offline export.
- **Offline Audio & Loudness (`audio` — [SKILL.md](../Audio/SKILL.md)):** Render all audio via `OfflineAudioContext` at **`48000 Hz`** targeting `-14 LUFS` and `≤ -1.5 dBTP` for web/social playback.
- **Perceptual Color & BT.709 Fidelity (`color` — [SKILL.md](../warna/SKILL.md) & `imax-hdr` — [SKILL.md](../Imax%20and%20dolby%20vision/SKILL.md)):** Apply subtle grain/dither (`1–2%`) to wide OKLCH gradients prior to 8-bit `yuv420p` quantization and attach explicit `bt709` tags to prevent washed-out exports.
- **Heavy Mezzanine / OpenEXR / VMAF Pipelines (`video-render` — [SKILL.md](../Rendering/SKILL.md)):** Escalate to `video-render` for 16/32-bit OpenEXR sequences, ProRes/DNxHR mezzanines, HDR10/Dolby Vision, or VMAF scoring.
- **Memory Safety & Security Audit (`code-audit` — [SKILL.md](../Audit/SKILL.md)):** Enforce `finally { frame.close() }`, `AbortSignal` cleanup, array-based `spawn('ffmpeg', [...])` without shell injection, and honest verification labels (`Verified — Executed` vs `Planned / Conceptual`).
- **Project Memory (`memory` — [SKILL.md](../Memory/SKILL.md)):** Persist chosen export paths and target FPS/resolution constraints in `/areas/<project>.md`.

---

## 9. Final Checklist

- [ ] `renderFrame(t)` is a 100% pure function of virtual time `t = i / fps` with seeded PRNG.
- [ ] Fonts (`document.fonts.ready`), images (`decode()`), and source video decoders ready before Frame `0`.
- [ ] Encoder backpressure active, `StreamTarget` used for long exports, and all `VideoFrame`/`AudioData` closed inside `finally`.
- [ ] Audio rendered offline at `48 kHz` and locked to video duration.
- [ ] Explicit `bt709` color metadata set; H.264 dimensions verified even.
- [ ] Self-contained `file://` HTML exports pass all 8 offline rules.
- [ ] Two consecutive renders produce identical output; `ffprobe` results (or unrun status) reported honestly.
