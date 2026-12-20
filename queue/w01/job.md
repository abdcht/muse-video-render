# Job @1 Pertanian — Mesin Cultivator Mini Cordless

Worker: w01
Room: @1 Afiliator 1 - Pertanian
Product: Mesin cultivator mini cordless / cangkul listrik
Reference image: `queue/w01/ref.jpg` (Gambar 2 pilihan Bos)
Target crop: Bedengan cabai dan sayuran
Main problem: Tanah bedengan keras dan menggemburkan tanah manual bikin pegal
Skill wajib: `skills/realistic-ugc-agri-9-16.md`
SOP wajib: `SOP-WORKER.md`
Format: 3 clip x 5 detik, vertikal 9:16, total sekitar 15 detik

## Instruksi wajib

- Ikuti penuh skill `skills/realistic-ugc-agri-9-16.md` dan `SOP-WORKER.md`.
- Semua prompt visual dalam bahasa Inggris, tanpa kata klise yang dilarang skill.
- Dialog bahasa Indonesia gaya santai petani, satu kalimat singkat per clip.
- Produk di semua clip harus persis mengikuti `ref.jpg`: cultivator mini cordless gagang panjang, pegangan atas dan rumah motor warna teal, baterai abu-abu di ujung pegangan, batang teleskopik perak dengan pengunci hitam, gagang bantu hitam dengan kenop merah, pelindung hitam kecil, dan kepala cultivator teal dengan mata pisau bintang logam perak.
- Jangan mengubah bentuk alat, warna teal, batang perak, baterai, gagang, pelindung, atau mata cultivator.
- Tokoh petani, pakaian, bedengan, kebun, dan cahaya pagi harus konsisten di 3 clip.
- Tanpa teks tertanam, subtitle bakar, watermark, logo tambahan, atau slide produk.
- Jangan mengarang harga, rating, jumlah terjual, daya baterai, durasi pakai, atau klaim hasil pasti.
- DILARANG membuat subfolder produk di dalam `input/` seperti `input/cultivator-mini-cordless/`.
- Sebelum menaruh file produk baru, arsipkan isi lama root `input/` yang saat ini berisi Agro King Booster ke `archive/agro-king-booster/` dengan struktur `archive/agro-king-booster/clips/`, `archive/agro-king-booster/vo.mp3`, `archive/agro-king-booster/sub.srt`, dan `archive/agro-king-booster/caption.txt`.
- Setelah arsip selesai, taruh file produk baru langsung di root renderer: `input/clips/01.mp4`, `input/clips/02.mp4`, `input/clips/03.mp4`, `input/vo.mp3`, `input/sub.srt`, dan `input/caption.txt`.
- Hapus clip lama berlebih dari `input/clips/` bila ada, agar hanya 3 clip cultivator yang ter-render.
- Setelah semua file selesai di-push dan terverifikasi ada di repo, wajib hapus `queue/w01/job.md` agar STB berhenti memicu w01.

## Clip 1 (00:00-00:05) — Hook & Kondisi Tanaman

- **Prompt (EN):** Medium shot vertical 9:16, young Indonesian farmer wearing a casual collared shirt standing beside a hard dry vegetable bed in a sunny morning garden, soft natural daylight, authentic skin texture, looking at camera with a relatable tired expression while gently pointing at cracked compacted soil between young chili plants, subtle handheld smartphone realism, slight motion blur, no text, no watermark.
- **Dialog (ID):** "Tanah bedengannya keras begini, dicangkul manual pegalnya bukan main."

## Clip 2 (00:05-00:10) — Bukti Produk & Aksi Dekat

- **Prompt (EN):** Close-up to medium shot vertical 9:16, same Indonesian farmer holding the exact mini cordless cultivator from ref.jpg beside the vegetable bed in soft morning daylight, keeping the teal top handle and motor housing, gray battery pack, long silver telescoping shaft with black collars, black auxiliary handle with red knob, small black guard, and silver star-shaped cultivator tines consistent, guiding the spinning tines calmly through the top layer of hard soil, realistic grip, natural slow hand movement, slight motion blur, authentic smartphone camera quality, no text, no watermark.
- **Dialog (ID):** "Ini tak pakai cultivator mini cordless, tinggal jalan pelan tanahnya mulai gembur."

## Clip 3 (00:10-00:15) — Hasil & Penutup Santai

- **Prompt (EN):** Medium shot vertical 9:16 in the same morning vegetable garden, same farmer smiling warmly while holding the exact mini cordless cultivator from ref.jpg beside a freshly loosened neat soil bed and healthy young chili plants, keeping teal handle and motor housing, gray battery, silver shaft, black collars, red knob, guard, and star-shaped tines consistent, gentle breeze moving leaves naturally, soft morning sunlight, authentic handheld smartphone video feel, no text, no watermark.
- **Dialog (ID):** "Buat bedengan kecil lebih praktis, cek detail dan harganya di keranjang ya."

## Caption dan komentar semat

Gunakan isi `queue/w01/caption.txt`, lalu salin sebagai `input/caption.txt` setelah arsip Agro King Booster selesai. Sebelum posting, cek harga terbaru, tautkan produk ke keranjang oren, dan aktifkan label AI bila platform menyediakan.
