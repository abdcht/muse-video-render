# Tugas @1 Pertanian — Benih Padi Ketan Putih 5kg

Produk: benih padi ketan putih super genjah usia 85 hari kemasan 5kg (TANI_JAYA01)
Link produk: https://shopee.co.id/product/1814103912/46060454396
Harga terverifikasi 23-12-2026: Rp150.000. Komisi Shopee Video 20%.
Target: petani padi yang mau tanam ketan putih genjah.
Masalah: musim tanam jalan, benih ketan yang bersih dan siap tanam belum ada.

Ikuti skill repo `skills/realistic-ugc-agri-9-16.md` versi terbaru: 3 clip x 5 detik, vertikal 9:16, prompt visual bahasa Inggris tanpa kata klise, tanpa teks/watermark di clip.
Karakter wajib memakai referensi `assets/karakter-suami.png`, `assets/karakter-istri.png`, dan `assets/karakter-pasangan.png`. Wajah, hijab, warna kulit, dan pakaian konsisten. Clip 1 dan 3 berdua: suami kiri, istri kanan, tidak bertukar sisi. Clip 2 satu tangan/karakter saja memegang produk.
Foto referensi produk ada di `queue/w01/ref.jpg` (Gambar 1 pilihan Bos): karung dominan putih dengan pita biru dan kuning, logo lingkaran biru, tulisan "5KG" di kanan bawah dan "UNTUK KALANGAN SENDIRI" di bagian bawah. Prompt wajib mengacu bentuk karung, warna, dan label persis seperti ref.jpg. Jangan mengarang merek lain, hasil panen pasti, atau janji daya tumbuh; usia 85 hari disebut sebagai keterangan produk, bukan jaminan.

Dialog bahasa Indonesia saja, santai seperti obrolan suami-istri sungguhan, kalimat lisan pendek, jeda napas alami, intonasi naik-turun. Jangan dicampur bahasa Jawa, jangan seperti announcer atau TTS robot.

Clip 1 (masalah terlihat): pasangan berdiri di pematang sawah yang sudah dibajak dan siap tanam, belum ada bibit. Istri menunjuk lahan kosong.
Dialog istri: "Pak, sawahnya sudah siap... benih ketannya belum ada, ya?"
Prompt visual: Indonesian husband on the left and wife in hijab on the right standing on a rice field bund beside a freshly plowed flooded paddy ready for planting, soft morning daylight, natural skin texture, slight smartphone micro-shake, the wife points at the empty field, calm realistic movement, no text, no watermark.

Clip 2 (produk jadi jawaban): satu tangan memegang karung benih persis seperti ref.jpg, lalu segenggam benih ketan putih bersih ditunjukkan dekat kamera.
Dialog suami: "Pakai benih ketan ini aja, Bu. Kemasan lima kilo, keterangannya genjah delapan puluh lima hari."
Prompt visual: close-up of one hand holding a mostly white seed sack with blue and yellow bands, a blue circular logo and 5KG marking, exactly matching ref.jpg, then a handful of clean white glutinous rice grains shown close to camera, soft morning daylight, natural hand texture, slight motion blur, no text, no watermark.

Clip 3 (hasil setelah beberapa saat): sawah yang sama kini penuh tanaman padi ketan dengan malai berisi merunduk. Pasangan memeriksa malai, terlihat senang dan bersyukur.
Dialog istri: "Alhamdulillah, Pak... malainya penuh dan berisi ya."
Dialog suami: "Iya, Bu. Cek harganya di keranjang, ya."
Prompt visual: Indonesian husband on the left and wife in hijab on the right beside the same paddy now full of mature glutinous rice plants with heavy filled panicles bending down, gently touching a panicle, soft morning daylight, natural skin texture, slight smartphone micro-shake, no text, no watermark.

Output worker: arsipkan isi lama root `input/` ke `archive/<nama_produk_lama>/` sebelum file baru masuk. File baru langsung di root: `input/clips/`, `input/vo.mp3`, `input/sub.srt`, `input/caption.txt`, `input/komentar.txt`, `input/link-produk.txt`. Dilarang subfolder produk di `input/`. Bersihkan clip lama berlebih. Setelah semua file terpush dan terverifikasi, hapus `queue/w01/job.md` agar STB berhenti memicu.
