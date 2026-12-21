# Tugas @1 Pertanian — Booster Rambutan 250 gram

Worker: w01
Ruangan: @1 Afiliator 1 - Pertanian
Produk: Pupuk Pelebat Buah Rambutan Booster Nutrisi Organik 250 gram
Reference image: `queue/w01/ref.jpg` (Gambar 1 pilihan Bos)
Karakter referensi wajib:
- `assets/karakter-suami.png`
- `assets/karakter-istri.png`
- `assets/karakter-pasangan.png` (wajib dipakai untuk adegan berdua)
Target tanaman: rambutan
Masalah utama: pohon terlihat subur tetapi buahnya sedikit

Wajib mengikuti `skills/realistic-ugc-agri-9-16.md` dan `SOP-WORKER.md`: 3 clip x 5 detik, vertikal 9:16, prompt visual bahasa Inggris tanpa kata klise terlarang, dialog bahasa Indonesia natural seperti obrolan suami istri santai di kebun.

Aturan karakter:
- Pertahankan wajah, rambut/hijab, warna kulit, dan pakaian suami maupun istri konsisten dengan file referensi di seluruh klip.
- Clip 1 dan Clip 3 memakai `assets/karakter-pasangan.png` sebagai referensi adegan berdua, dengan posisi terkunci: suami di sebelah kiri, istri di sebelah kanan. Jangan bertukar sisi atau berubah wajah.
- Clip 2 fokus pada satu tangan/karakter saja yang memegang produk supaya bentuk kemasan dan label terbaca jelas.

Referensi produk yang wajib dipertahankan persis dari `ref.jpg`: pouch foil perak berdiri dengan segel atas dan bawah, label depan putih-merah, tulisan kecil "PUPUK ORGANIK MULTI MIKROBA", tulisan merah besar "RAMBUTAN BOOSTER", foto lingkaran buah rambutan merah di kanan atas, pita merah berisi blok teks cara pemakaian/kandungan/manfaat, banner foto gugusan rambutan merah dan daun hijau di bagian bawah, badge hijau "100% ORGANIK" dan "BIO" di kiri bawah, serta tulisan "BERAT BERSIH: 250GR" di kanan bawah. Jangan mengubah bentuk pouch, warna label, tulisan utama, atau gambar rambutan pada kemasan.

## Clip 1 (00:00–00:05) — Hook & Kondisi Tanaman
Prompt (EN): Medium shot vertical 9:16 in a sunny Indonesian home garden in soft morning daylight, the exact husband and wife from `assets/karakter-pasangan.png` standing beside a rambutan tree with locked positions, husband on the left in the same olive collared shirt and wife on the right in the same beige hijab and dusty blue shirt, both looking up at sparse rambutan fruit with a relatable disappointed expression, wife pointing gently at the branches, authentic skin texture, subtle handheld smartphone micro-shake, slight motion blur, no text, no watermark.
Dialog (ID): Istri: "Pohon rambutannya subur, tapi buahnya kok sedikit ya, Pak?"

## Clip 2 (00:05–00:10) — Bukti Produk & Aksi Dekat
Prompt (EN): Close-up to medium shot vertical 9:16, only the husband's one hand from `assets/karakter-suami.png` holding the exact silver foil pouch from `queue/w01/ref.jpg` beside rambutan leaves in soft morning daylight, keeping the red and white label, large red "RAMBUTAN BOOSTER" text, circular rambutan photo, green organic badges, fruit banner, and "250GR" marking consistent and readable, realistic grip, natural slow hand movement, slight motion blur, authentic Indonesian garden background, no text overlay, no watermark.
Dialog (ID): Suami: "Coba tak rawat pakai Rambutan Booster, dosisnya ikut label ya, Bu."

## Clip 3 (00:10–00:15) — Hasil & Penutup Santai
Prompt (EN): Medium shot vertical 9:16 in the same morning garden, the exact husband and wife from `assets/karakter-pasangan.png` with locked positions, husband on the left and wife on the right, smiling warmly beside healthy rambutan foliage with several red rambutan clusters as an illustrative result, husband holding the exact silver foil pouch from `queue/w01/ref.jpg` low beside the leaves without covering their faces, gentle breeze moving leaves naturally, soft morning sunlight, authentic handheld smartphone video feel, no text, no watermark.
Dialog (ID): Istri: "Semoga musim ini buahnya lebih lebat. Cek harganya di keranjang ya."

## Aturan isi dan output
- Jangan mengarang harga, rating, jumlah terjual, dosis angka, kandungan rinci, atau klaim hasil pasti. Dosis dan cara pakai harus mengikuti label produk yang ditautkan.
- DILARANG membuat subfolder produk di dalam `input/`. Renderer hanya membaca langsung dari root `input/clips/`, `input/vo.mp3`, `input/sub.srt`, dan `input/caption.txt`.
- Sebelum menaruh file produk baru, arsipkan isi lama root `input/` yang berisi TRUBUS POC ke `archive/trubus-poc/`, lalu taruh file Booster Rambutan langsung di `input/clips/01.mp4`, `input/clips/02.mp4`, `input/clips/03.mp4`, `input/vo.mp3`, `input/sub.srt`, dan `input/caption.txt`.
- Hapus clip lama berlebih dari `input/clips/` agar hanya 3 clip Booster Rambutan yang ter-render.
- Gunakan isi `queue/w01/caption.txt`, lalu salin sebagai `input/caption.txt` setelah arsip TRUBUS POC selesai. Sebelum posting, cek harga dan varian terbaru, tautkan produk ke keranjang oren, dan aktifkan label AI bila platform menyediakan.
- Setelah semua file selesai di-push dan terverifikasi ada di repo, wajib hapus `queue/w01/job.md` agar STB berhenti memicu w01.
