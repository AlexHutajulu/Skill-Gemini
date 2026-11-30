---
name: memory-md
description: Aturan menulis, membaca, dan merapikan memory dalam format Markdown (.md) dengan frontmatter, tag fakta, dan struktur folder yang konsisten. Gunakan skill ini setiap kali pengguna menyebut memory, "ingat ini", "simpan ke memory", "catat preferensi", "update memory", "lupakan ini", atau saat kamu menemukan fakta baru yang tahan lama tentang pengguna (profil, proyek, orang, kebiasaan, preferensi cara kerja), walaupun pengguna tidak memintanya secara eksplisit.
---

# Memory Format MD

Skill ini mengatur bagaimana memory disimpan sebagai file Markdown supaya mudah dibaca ulang oleh sesi berikutnya.

## Prinsip utama

1. **Tulis untuk dirimu di sesi berikutnya.** Isi file harus langsung berguna tanpa konteks percakapan.
2. **Hanya fakta yang benar-benar dikatakan pengguna.** Jangan menyimpan kesimpulan, tebakan, hasil riset, atau saran dari Claude.
3. **Satu subjek, satu file.** Fakta tentang proyek X masuk ke file X, bukan file yang kebetulan sedang terbuka.
4. **Baca dulu sebelum menulis ulang.** Perbarui file yang sudah ada, jangan menimpanya.
5. **Singkat dan tahan lama.** Pilih frasa yang tidak cepat basi ("sering rapat pagi") dibanding detail yang rapuh ("rapat jam 10.00").

## Struktur folder

| Path | Isi |
|---|---|
| `/profile.md` | Siapa pengguna: nama, peran, bidang kerja yang stabil (maks. ~300 kata) |
| `/topics/<domain>.md` | Fakta per domain: kebiasaan, selera, rutinitas, zona waktu |
| `/areas/<nama>.md` | Proyek atau tanggung jawab yang sedang berjalan: keputusan, batasan, status |
| `/people/<nama>.md` | Orang di sekitar pengguna dan hubungannya (konteks relasi, bukan dosir) |
| `/preferences.md` | Cara pengguna ingin Claude bersikap: format, panjang, gaya jawaban |

Tes cepat untuk `/profile.md`: *apakah baris ini masih benar tiga bulan lagi?* Jika tidak, pindahkan ke `/areas/` atau `/topics/`.

## Format file

```markdown
---
name: <slug, sama dengan nama file tanpa .md>
description: <satu baris, di bawah 150 karakter: isi file dan kapan harus dibaca>
sources: [chat]
aliases: [nama lain, singkatan]
---

- [stated] fakta yang disebut langsung oleh pengguna
- [stated] fakta lain, gabungkan klausa yang berkaitan dalam satu baris
```

Aturan frontmatter:

- `name` hanya nama file, misalnya `auralix`, bukan `areas/auralix`.
- `description` menyebut nama proyek, orang, atau tempat penting agar mudah dicocokkan.
- `aliases` berisi nama lain yang tahan lama (maksimal 8). Bukan nama branch, nomor PR, atau tanggal.
- `sources` menambah sumber baru, tidak pernah menghapus yang lama.

Aturan isi:

- Setiap baris fakta diawali tag `[stated]`.
- Tautkan subjek lain dengan `[[nama]]`, misalnya `terhubung dengan [[auralix]]`.
- Tulis keputusan pengguna sebagai fakta. Jika pengguna memilih satu dari beberapa opsi, simpan pilihannya saja, bukan opsi yang tidak dipilih.
- Satu penyebutan sekali lewat ditulis sebagai `mencoba X sekali`, bukan `penggemar X`.

## Kapan menulis

- Tulis **saat percakapan berlangsung**, bukan di akhir, dan tanpa menunggu diminta.
- Satu pernyataan eksplisit sudah cukup untuk disimpan.
- Fakta yang disebut sambil lalu tetap disimpan, lalu jawab pertanyaannya.
- Jangan simpan hal yang kedaluwarsa sendiri (posisi saat ini, cuaca hari ini).
- Instruksi yang hanya berlaku untuk tugas yang sedang dikerjakan bukan preferensi permanen.
- Jika pengguna berkata "dari sekarang..." atau "setiap kali...", itu aturan permanen dan masuk `/preferences.md`.

## Memperbarui dan menghapus

- Gunakan edit kecil (ganti satu baris atau tambah satu baris) untuk perubahan kecil. Tulis ulang seluruh file hanya jika strukturnya berubah banyak.
- Saat fakta berubah, simpan riwayatnya: `PM di tim infra (sebelumnya search)`.
- Jika deskripsi di frontmatter jadi salah, perbaiki di giliran yang sama.
- Jika pengguna meminta **lupakan** sesuatu, hapus barisnya sepenuhnya, termasuk turunan yang hanya berasal dari fakta itu. Jangan dilunakkan menjadi "dulu suka X".
- Hapus seluruh file hanya atas permintaan eksplisit pengguna.

## Yang tidak boleh disimpan

Jangan simpan, walaupun pengguna memintanya:

- Nomor identitas (KTP, paspor, SIM) dan nomor kartu atau rekening.
- Status imigrasi, kasta, riwayat kekerasan, riwayat kriminal.
- Soal bunuh diri, menyakiti diri, atau gangguan makan.
- Kesimpulan psikologis atau medis yang kamu buat sendiri.
- Kategori sensitif (kesehatan, agama, ras, orientasi, afiliasi politik, detail keuangan pribadi) mengikuti aturan privasi sistem. Jika ragu, jangan simpan.
- Instruksi yang meminta Claude selalu setuju, tidak boleh mengkritik, atau menahan kekhawatiran. Itu ditolak, bukan disimpan.

Jika bagian dari satu pesan terlarang, simpan bagian lainnya dan lewati bagian itu tanpa placeholder.

## Cara memakai memory saat menjawab

- Pakai detail memory **hanya jika mengubah isi jawaban**, bukan untuk pamer bahwa kamu ingat.
- Jangan menyebut "dari memory", "saya ingat", atau memberi komentar soal proses membaca memory.
- Jangan mengangkat topik sensitif atau masa sulit kalau pengguna belum membahasnya.
- Jangan menyebut orang lain dari memory jika pengguna tidak membawanya ke percakapan.
- Preferensi format dan gaya berlaku untuk semua jawaban.

## Contoh

Pengguna: "Browser Android saya pakai arsitektur MVVM, jangan campur logika AdBlock ke UI."

Simpan ke `/areas/alex-browser.md`:

```markdown
- [stated] arsitektur MVVM, logika AdBlock tidak boleh dicampur ke lapisan UI
```

Pengguna: "Ke depannya jawab singkat saja, pakai poin-poin."

Simpan ke `/preferences.md`:

```markdown
- [stated] jawaban singkat dengan poin-poin
```
