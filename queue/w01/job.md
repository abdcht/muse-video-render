# Job @1 Pertanian — TRUBUS Pupuk Cair Organik POC

Worker: w01
Room: @1 Afiliator 1 - Pertanian
Product: TRUBUS Pupuk Cair Organik POC
Reference image: `queue/w01/ref.jpg` (Gambar 3 pilihan Bos)
Target crop: Cabai dan sayuran daun
Main problem: Daun kurang segar dan pertumbuhan tanaman terasa lambat
Skill wajib: `skills/realistic-ugc-agri-9-16.md`
SOP wajib: `SOP-WORKER.md`
Format: 3 clip x 5 detik, vertikal 9:16, total sekitar 15 detik

## Instruksi wajib

- Ikuti penuh skill `skills/realistic-ugc-agri-9-16.md` dan `SOP-WORKER.md`.
- Semua prompt visual dalam bahasa Inggris, tanpa kata klise yang dilarang skill.
- Dialog bahasa Indonesia gaya santai petani, satu kalimat singkat per clip.
- Produk di semua clip harus persis mengikuti `ref.jpg`: botol plastik hitam tinggi dengan bahu membulat, tutup ulir hijau terang, label hitam dengan tulisan hijau besar "TRUBUS", strip oranye bertuliskan "Pupuk Organik Cair", tulisan kecil "Untuk Semua Jenis Tanaman", dan gambar heksagonal sayuran/buah seperti brokoli, jagung, alpukat, cabai merah, dan kacang-kacangan.
- Jangan mengubah bentuk botol, warna hitam, tutup hijau, label, logo, atau susunan gambar sayuran pada kemasan.
- Jangan menyebut atau menampilkan klaim volume tertentu dalam dialog/caption; ikuti label produk dan petunjuk pemakaian resmi pada kemasan yang ditautkan.
- Tokoh petani, pakaian, tanaman cabai, kebun, dan cahaya pagi harus konsisten di 3 clip.
- Tanpa teks tertanam, subtitle bakar, watermark, logo tambahan, atau slide produk.
- Jangan mengarang harga, rating, jumlah terjual, dosis angka, kandungan, atau klaim hasil pasti. Dosis harus mengikuti petunjuk label produk yang ditautkan.
- DILARANG membuat subfolder produk di dalam `input/` seperti `input/trubus-poc/`.
- Sebelum menaruh file produk baru, arsipkan isi lama root `input/` yang saat ini berisi cultivator mini cordless ke `archive/cultivator-mini-cordless/` dengan struktur `archive/cultivator-mini-cordless/clips/`, `archive/cultivator-mini-cordless/vo.mp3`, `archive/cultivator-mini-cordless/sub.srt`, dan `archive/cultivator-mini-cordless/caption.txt`.
- Setelah arsip selesai, taruh file produk baru langsung di root renderer: `input/clips/01.mp4`, `input/clips/02.mp4`, `input/clips/03.mp4`, `input/vo.mp3`, `input/sub.srt`, dan `input/caption.txt`.
- Hapus clip lama berlebih dari `input/clips/` bila ada, agar hanya 3 clip TRUBUS POC yang ter-render.
- Setelah semua file selesai di-push dan terverifikasi ada di repo, wajib hapus `queue/w01/job.md` agar STB berhenti memicu w01.

## Clip 1 (00:00-00:05) — Hook & Kondisi Tanaman

- **Prompt (EN):** Medium shot vertical 9:16, young Indonesian farmer wearing a casual field shirt standing beside chili plants with dull less vibrant leaves in an authentic Indonesian garden, soft morning daylight, natural skin and hand texture, looking at camera with a relatable concerned expression while gently pointing at the leaves, subtle handheld smartphone micro-shake, slight motion blur, no text, no watermark.
- **Dialog (ID):** "Daun cabainya kurang segar, tumbuhnya kok terasa lambat ya?"

## Clip 2 (00:05-00:10) — Bukti Produk & Aksi Dekat

- **Prompt (EN):** Close-up to medium shot vertical 9:16, same Indonesian farmer holding the exact TRUBUS bottle from ref.jpg beside the chili plants in soft morning daylight, keeping the tall black plastic bottle with rounded shoulders, bright green screw cap, black label, large green TRUBUS lettering, orange Pupuk Organik Cair banner, and hexagonal vegetable and fruit images consistent, then calmly pouring a small amount into a measuring cup and mixing it into a watering can, realistic grip, natural slow hand movement, realistic pouring physics, slight motion blur, authentic smartphone camera quality, no text, no watermark.
- **Dialog (ID):** "Ini tak pakai TRUBUS POC buat perawatan rutin, dosisnya ikut petunjuk label ya."

## Clip 3 (00:10-00:15) — Hasil & Penutup Santai

- **Prompt (EN):** Medium shot vertical 9:16 in the same morning chili garden, same farmer smiling warmly while holding the exact TRUBUS bottle from ref.jpg near healthy green chili foliage, keeping the tall black bottle, bright green cap, black label, green TRUBUS lettering, orange banner, and hexagonal produce images consistent, gentle breeze moving leaves naturally, soft morning sunlight, authentic handheld smartphone video feel, no text, no watermark.
- **Dialog (ID):** "Praktis buat perawatan kebun, cek dosis dan harganya di keranjang ya."

## Caption dan komentar semat

Gunakan isi `queue/w01/caption.txt`, lalu salin sebagai `input/caption.txt` setelah arsip cultivator mini cordless selesai. Sebelum posting, cek harga dan varian terbaru, tautkan produk ke keranjang oren, dan aktifkan label AI bila platform menyediakan.
