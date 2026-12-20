# Realistic UGC Agri 9:16

Skill tetap untuk semua worker di repo `abdcht/muse-video-render`. Gunakan skill ini setiap kali membuat video UGC pertanian dari `queue/<worker>/job.md`.

## Tujuan

Buat video pendek vertikal 9:16 yang terasa seperti rekaman HP petani Indonesia sendiri: masalah tanaman terlihat jelas, produk dipakai dengan cara yang masuk akal, lalu hasil atau kondisi tanaman ditunjukkan tanpa klaim berlebihan.

Format wajib:

- 3 clip x 5 detik, total sekitar 15 detik.
- Vertikal 9:16, native full motion.
- Prompt visual ditulis dalam bahasa Inggris.
- Dialog/voiceover ditulis dalam bahasa Indonesia gaya santai petani.
- Tanpa teks tertanam, subtitle bakar, watermark, logo tambahan, atau slide produk.
- Tokoh, pakaian, kebun, cahaya, dan produk harus konsisten di 3 clip.

## Input yang harus dibaca dari job.md

Sebelum generate, pastikan job menyebut:

1. Nama produk.
2. Referensi gambar produk (`ref.jpg`) jika ada.
3. Jenis tanaman target.
4. Masalah utama tanaman.
5. Cara pakai/dosis hanya jika diberikan dari label atau bahan terverifikasi.
6. Folder output `input/<nama_produk_slug>/`.
7. Worker pemilik tugas.

Jika dosis, harga, rating, jumlah terjual, atau klaim hasil tidak diberikan, jangan mengarang. Tulis arahan umum seperti "ikuti petunjuk label" atau "cek harga terbaru di keranjang".

## Aturan referensi produk

- Jika ada `ref.jpg`, bentuk, warna, ukuran relatif, tutup, label, dan kemasan produk di semua clip harus mengikuti `ref.jpg`.
- Produk harus terlihat jelas sejak clip pertama, bersama masalah tanaman. Jangan menunggu produk baru muncul di akhir.
- Jangan mengganti kemasan menjadi botol/pouch generik yang berbeda.
- Jangan membuat tulisan label baru yang tidak terbaca atau mengarang merek lain.
- Tangan yang memegang produk harus natural: lima jari, genggaman masuk akal, produk tidak menembus tangan.

## Struktur 3 clip

### Clip 1 — Masalah + produk (0:00-0:05)

- Mulai langsung di kebun, bukan di studio dan bukan slide produk.
- Tunjukkan masalah spesifik pada tanaman target: daun kuning, bunga rontok, hama, tanah kering, buah kecil, gulma, atau masalah lain sesuai job.
- Petani memegang/menunjukkan produk di foreground pada detik pertama.
- Ekspresi petani khawatir atau heran, tetapi tetap natural.
- Kamera HP handheld, sedikit gerakan manusiawi, framing dekat agar masalah dan produk sama-sama terbaca.

Contoh pola prompt visual EN:

`Vertical 9:16, 5 seconds, native full motion, no text, no watermark. Handheld smartphone footage in an Indonesian [crop] garden, close-up of [specific plant problem] while the farmer holds [exact product from ref.jpg] clearly in the foreground, worried expression, natural daylight, realistic soil and leaves.`

### Clip 2 — Demo pakai (0:05-0:10)

- Tunjukkan satu tindakan pemakaian yang paling jelas: menakar, mencampur, menyemprot, menabur, mengocor, memasang, atau memakai alat sesuai produk.
- Gerakan harus selesai dan mudah dipahami dalam 5 detik.
- Jika dosis terverifikasi tersedia di job, ikuti dosis itu. Jika tidak, jangan menampilkan angka dosis karangan.
- Jaga produk tetap sama seperti `ref.jpg`.
- Hindari adegan berbahaya, mencampur bahan tanpa dasar, atau menyemprot ke wajah/makanan.

Contoh pola prompt visual EN:

`Vertical 9:16, 5 seconds, native full motion, no text, no watermark. Same Indonesian farmer and same [crop] garden, hands using [exact product from ref.jpg] to [one clear application action] on [target plant], realistic measuring and application motion, handheld smartphone camera, natural outdoor light.`

### Clip 3 — Hasil + showcase (0:10-0:15)

- Tunjukkan kondisi tanaman yang lebih baik secara masuk akal, hasil panen, atau petani memeriksa tanaman dengan puas.
- Jangan membuat transformasi instan yang mustahil, panen berlebihan, atau klaim "pasti berhasil".
- Akhiri dengan produk terlihat jelas di samping tanaman/hasil, petani tersenyum atau mengangguk.
- CTA cukup lewat dialog dan caption, bukan teks besar di video.

Contoh pola prompt visual EN:

`Vertical 9:16, 5 seconds, native full motion, no text, no watermark. Same farmer checking healthier [crop] plants in the same garden, [exact product from ref.jpg] placed clearly beside the plants, satisfied natural expression, slow handheld push-in, warm morning light.`

## Prompt visual bahasa Inggris

Tulis prompt visual yang konkret: subjek, masalah, tindakan, lokasi, kamera, cahaya, dan konsistensi produk.

Hindari kata klise dan janji kosong seperti:

- `amazing`, `incredible`, `revolutionary`, `game changer`, `miracle`
- `best product ever`, `number one`, `guaranteed results`
- `cinematic masterpiece`, `ultra epic`, `viral sensation`
- `perfect flawless skin`, `studio advertisement`, `product slide`

Ganti dengan detail nyata:

- `chewed chili leaves`, `fallen avocado flowers`, `dry cracked soil`
- `hands measuring powder into a watering can`
- `handheld smartphone footage`, `natural daylight`, `real Indonesian home garden`
- `same farmer, same clothes, same product packaging as ref.jpg`

## Dialog bahasa Indonesia

Dialog/VO gaya santai petani, orang pertama, sekitar 35-45 kata untuk 15 detik. Pecah mengikuti 3 clip.

Pola:

1. Clip 1: sebut masalah yang terlihat.
2. Clip 2: sebut tindakan memakai produk.
3. Clip 3: sebut hasil/kondisi yang dicek + CTA singkat bila tugas affiliate.

Contoh pola, sesuaikan produk dan masalahnya:

> "Lha, daun cabainya mulai kuning begini. Tak coba pakai [produk] sesuai petunjuk label, tak aplikasikan pelan-pelan. Sekarang tak cek lagi tanamannya. Nek mau nyoba, cek keranjangnya ya."

Aturan dialog:

- Bahasa Indonesia santai, boleh sisipan Jawa wajar seperti "wes", "lha kok", "tenan", "nek sampeyan" bila cocok.
- Jangan terdengar seperti brosur.
- Jangan mengarang harga, dosis, rating, testimoni, jumlah terjual, atau hasil pasti.
- Jika produk affiliate, CTA arahkan cek harga terbaru dan petunjuk label di keranjang.
- Audio bawaan clip dimatikan bila memakai VO terpisah, agar suara tidak dobel.

## Konsistensi dan kualitas

Periksa sebelum push:

- Masalah dan produk terlihat di clip 1.
- Produk sama dengan `ref.jpg` di semua clip.
- Tokoh, pakaian, tanaman, dan kebun tidak berubah mendadak.
- Tangan dan jari natural.
- Tidak ada teks tertanam, watermark, logo tambahan, atau slide produk.
- Sambungan antar-clip tidak meloncat kasar.
- Dialog sesuai gambar dan tidak mengklaim hasil pasti.
- Subtitle, bila dibuat, cocok dengan dialog dan tidak menutup produk/masalah utama.

## Output wajib

Simpan hasil ke folder yang disebut di job:

`input/<nama_produk_slug>/`

Isi minimal:

- `clip-01.mp4`
- `clip-02.mp4`
- `clip-03.mp4`
- `final.mp4` jika penggabungan dilakukan worker
- `vo.mp3` jika voiceover dibuat terpisah
- `subtitle.srt` jika subtitle dibuat
- `caption.txt` jika job meminta caption

Gunakan slug huruf kecil dengan tanda hubung, contoh `input/lampu-perangkap-hama-surya/`.

## Penutup tugas dan kontrol STB

- Setelah semua file output selesai di-push, hapus `queue/<worker>/job.md` atau pindahkan ke `done/<worker>/job.md` agar STB berhenti memicu worker.
- Jangan menghapus job sebelum output benar-benar ter-push dan terverifikasi ada di repo.
- Jika Bos bilang `stop <worker>`, file `queue/<worker>/job.md` harus segera dihapus.
- Jika tugas selesai tetapi job masih ada di `queue/`, segera pindahkan ke `done/`.
