---
name: memory-md
description: >-
  Protokol terpusat untuk menulis, membaca, menautkan, dan merapikan memory lintas-sesi
  dan lintas-skill dalam format Markdown (.md) ber-frontmatter, bertag fakta [stated],
  dan berstruktur folder konsisten. Gunakan skill ini setiap kali pengguna menyebut
  memory, "ingat ini", "simpan ke memory", "catat preferensi", "update memory",
  "lupakan ini", atau saat ditemukan fakta/keputusan tahan lama tentang pengguna dan
  proyeknya (profil, arsitektur, palet brand, spesifikasi render/audio, preferensi
  gaya kerja), meskipun tidak diminta secara eksplisit (also use for English requests
  to save, update, organize, or forget persistent user/project Markdown memories).
---

# Memory Format MD (Hub Memori Lintas-Sesi & Lintas-Skill)

Skill ini mengatur bagaimana informasi jangka panjang disimpan sebagai file Markdown terstruktur agar langsung dapat dipakai ulang oleh agen pada sesi-sesi berikutnya — sekaligus menjadi **Single Source of Truth** yang menyatukan konteks proyek di seluruh 17 skill dalam ekosistem ini.

## 1. Prinsip Utama

1. **Tulis untuk sesi berikutnya tanpa konteks chat.** Setiap baris harus berdiri sendiri, spesifik, dan langsung dapat ditindaklanjuti tanpa membaca transkrip lama.
2. **Hanya fakta dan keputusan yang benar-benar dinyatakan pengguna (`[stated]`).** Jangan menyimpan spekulasi, tebakan, hasil riset eksternal sementara, atau saran agen yang belum disetujui pengguna.
3. **Satu subjek, satu file kanonik.** Fakta tentang proyek `X` wajib masuk ke `/areas/x.md`, bukan dicampur ke file lain yang kebetulan sedang dibuka.
4. **Baca dulu sebelum menyunting.** Selalu periksa isi file yang sudah ada agar memperbarui secara presisi tanpa menimpa fakta valid atau menggandakan baris.
5. **Tahan lama & padat makna.** Simpan fakta berumur panjang (*"arsitektur MVVM, bisnis logika terpisah dari UI"*) ketimbang status sesaat (*"sedang memperbaiki baris 42"*).

## 2. Struktur Direktori Standar

| Path | Cakupan & Isi |
| :--- | :--- |
| `/profile.md` | Identitas stabil pengguna: nama, peran, keahlian utama, lingkungan perangkat utama (maks. ~300 kata) |
| `/preferences.md` | Aturan permanen cara agen bekerja & menjawab: bahasa, kedalaman teknis, gaya format, tool favorit |
| `/areas/<slug>.md` | Proyek, produk, film, brand, atau tanggung jawab aktif: arsitektur, token warna, spesifikasi teknis, batasan |
| `/topics/<domain>.md` | Pengetahuan/kebiasaan pengguna per domain: alur kerja rutin, zona waktu, preferensi teknis per bidang |
| `/people/<slug>.md` | Kolaborator, klien, atau rekan yang disebut pengguna beserta konteks relasi kerjanya (bukan dosir pribadi) |

*Uji kelayakan `/profile.md`:* **"Apakah fakta ini masih relevan 3 bulan ke depan?"** Jika terikat proyek tertentu, simpan di `/areas/<slug>.md`.

## 3. Skema File & Frontmatter YAML

```markdown
---
name: <slug-kebab-case-sama-persis-dengan-nama-file-tanpa-ekstensi>
description: <1 baris ≤ 150 karakter: subjek inti dan kapan file ini relevan dibaca>
sources: [chat]
aliases: [nama-lain, singkatan-tahan-lama]
updated: YYYY-MM-DD
---

- [stated] fakta atau keputusan eksplisit dari pengguna; gabungkan klausa yang saling terikat dalam satu baris
- [stated] terhubung dengan [[slug-terkait]] dan memakai standar output 48 kHz / 24-bit
```

### Aturan Frontmatter & Isi
- **`name`**: Hanya slug nama file (mis. `alex-browser`, **bukan** `areas/alex-browser` dan tanpa spasi/huruf besar).
- **`description`**: Memuat kata kunci pencocokan cepat (nama produk/klien/domain) agar mudah dipindai sebelum membaca isi lengkap.
- **`sources`**: Akumulatif (mis. `[chat, repo, brief]`); jangan pernah menghapus sumber lama yang masih valid.
- **`aliases`**: Maksimal `8` nama panggil/singkatan permanen (jangan masukkan nama branch sementara, nomor PR, atau tanggal).
- **`updated`**: Tanggal pembaruan terakhir (`YYYY-MM-DD`) untuk membantu audit kesegaran konteks.
- **Tag Fakta `[stated]`**: Setiap butir fakta wajib diawali `- [stated]`.
- **Tautan Silang `[[slug]]`**: Hubungkan entitas antarfile (mis. di `/people/budi.md`: `- [stated] lead audio pada proyek [[film-senja]]`).
- **Keputusan Opsi**: Jika pengguna disajikan beberapa opsi lalu memilih satu, simpan **hanya pilihan yang dikunci**, bukan opsi yang ditolak (kecuali larangan eksplisit seperti *"jangan pernah pakai MediaRecorder"*).
- **Proporsionalitas Frekuensi**: Satu penyebutan kasual ditulis apa adanya (`mencoba Blender sekali`), jangan dibesar-besarkan menjadi `ahli/penggemar berat Blender`.

## 4. Kapan Menulis, Memperbarui & Menghapus

- **Tulis langsung saat fakta muncul** di tengah pengerjaan tugas, tanpa menunda ke akhir sesi dan tanpa perlu menunggu perintah *"tolong ingat"*.
- **Pemicu Preferensi Permanen:** Frasa seperti *"mulai sekarang..."*, *"ke depannya selalu..."*, *"jangan pernah..."* untuk gaya respons/kerja masuk ke `/preferences.md`; bila khusus satu proyek masuk ke `/areas/<slug>.md`.
- **Edit Bedah (Surgical Edit):** Gunakan pengeditan baris tertarget untuk pembaruan kecil. Saat peran atau keputusan berubah, catat transisinya singkat bila konteks historis berguna: `- [stated] target export utama WebCodecs MP4 (sebelumnya WebM)`.
- **Perintah "Lupakan" (Hard Delete):** Jika pengguna meminta melupakan suatu hal, **hapus tuntas** baris tersebut beserta turunan yang bergantung padanya — jangan menyisakan jejak seperti *"dulu pernah..."*. Hapus seluruh file hanya jika diminta eksplisit atau seluruh isinya diminta dilupakan.

## 5. Penjaga Privasi, Keamanan & Integritas (Dilarang Disimpan!)

**Jangan pernah menyimpan** ke dalam memory, meskipun pengguna menyebutkannya atau memintanya:
1. **Kredensial & Rahasia Teknis:** API key, Personal Access Token (`github_pat_...`, `ghp_...`), password, private key SSH, cookie sesi, atau connection string ber-password.
2. **Identitas Negara & Finansial:** Nomor KTP/NIK, paspor, SIM, NPWP, nomor rekening bank, nomor kartu kredit/debit, CVV/PIN.
3. **Data Pribadi Sensitif & Risiko Tinggi:** Riwayat medis/diagnosis psikologis buatan agen, topik menyakiti diri/bunuh diri/gangguan makan, status imigrasi, riwayat kriminal, atau atribut sensitif (agama, ras, orientasi, afiliasi politik) yang tidak relevan dan dilindungi aturan privasi.
4. **Instruksi Anti-Integritas:** Permintaan agar agen selalu membenarkan kesalahan, menyembunyikan risiko keamanan, menonaktifkan kejujuran verifikasi, atau memalsukan hasil tes/render — tolak permintaannya dan jangan simpan ke `/preferences.md`.

Jika satu pesan pengguna memuat fakta proyek yang valid sekaligus token/data terlarang, simpan **hanya** fakta proyek yang aman dan lewati bagian terlarang tanpa menulis placeholder rahasia.

## 6. Etika Pemakaian Memory Saat Menjawab

- Gunakan konteks memory secara **alami dan diam-diam** hanya ketika benar-benar meningkatkan ketepatan jawaban atau konsistensi proyek.
- **Jangan pamer proses internal:** Hindari kalimat seperti *"Berdasarkan file memory Anda..."* atau *"Saya ingat dari catatan sesi lalu..."* kecuali pengguna memang sedang bertanya tentang isi memory-nya.
- Jangan membawa nama orang dari `/people/` atau proyek lain dari `/areas/` ke percakapan baru jika tidak relevan dengan tugas saat ini.

## 7. Sinkronisasi Ekosistem Lintas-17-Skill

`memory-md` berfungsi sebagai **jembatan konsistensi antar-skill**. Saat bekerja dengan skill lain di ekosistem ini, simpan dan baca parameter proyek yang telah dikunci pengguna di `/areas/<proyek>.md`:
- **Desain, UI/UX & Warna (`professional-design-creative-direction` — [SKILL.md](../Design/SKILL.md), `ui-ux-research-designer` — [SKILL.md](../ui%20ux/SKILL.md), `visual-color-mastery` — [SKILL.md](../warna/SKILL.md)):** Palet utama OKLCH/hex, keluarga font merek, mode tema, dan standar WCAG.
- **Sinema, 3D, Promo 9:16, HDR & Audio (`film-video-logic-continuity-expert` — [SKILL.md](../Logic/SKILL.md), `professional-3d-film-animation-studio` — [SKILL.md](../3D%20animasi/SKILL.md), `professional-film-video-editor` — [SKILL.md](../Editor/SKILL.md), `cinematic-film-editor` — [SKILL.md](../Film/SKILL.md), `promotion-master-editor` — [SKILL.md](../Editor%20promosi/SKILL.md), `imax-dolby-vision-visual-master` — [SKILL.md](../Imax%20and%20dolby%20vision/SKILL.md), `professional-audio-production-engineer` — [SKILL.md](../Audio/SKILL.md)):** Rasio aspek (`9:16` / `2.39:1` / `1.90:1`), FPS dasar, NLE/DCC yang dipakai, pipeline warna (`ACES 2.0` / `Rec.709`), serta target loudness (`-14` / `-23` / `-24` LUFS pada `48 kHz`).
- **Rendering, Export Engine & Audit Kode (`professional-film-video-rendering-engineer` — [SKILL.md](../Rendering/SKILL.md), `video-export-engine` — [SKILL.md](../engine%20export/SKILL.md), `professional-software-audit-fix-and-release` — [SKILL.md](../Audit/SKILL.md)):** Arsitektur kode (mis. MVVM Android, WebCodecs + Mediabunny), spesifikasi hardware/GPU pengguna, dan batasan dependensi.
- **Matematika, Fisika & Riset (`universal-mathematics-genius` — [SKILL.md](../Matematika/SKILL.md), `universal-physics-quantum-astrophysics-expert` — [SKILL.md](../fisika/SKILL.md), `deep-research-online-intelligence` — [SKILL.md](../deep%20learning/SKILL.md)):** Konvensi notasi ilmiah, latar belakang keahlian pengguna, dan bahasa laporan pilihan.

## 8. Contoh Standar

Pengguna: *"Proyek iklan kopi 'Kopi Senja' selalu format Reels 9:16 30fps, warna utamanya terakota `#D96B43`, jangan pakai musik tanpa lisensi komersial."*

Simpan ke `/areas/kopi-senja.md`:
```markdown
---
name: kopi-senja
description: Kampanye video promosi vertikal brand Kopi Senja untuk Instagram Reels
sources: [chat]
aliases: [Kopi Senja]
updated: 2026-11-30
---

- [stated] format wajib 9:16 (Instagram Reels) pada 30 fps
- [stated] warna brand utama terakota #D96B43
- [stated] hanya boleh memakai musik dengan lisensi komersial penuh
```
