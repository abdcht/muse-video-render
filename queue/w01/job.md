# Tugas @1 Pertanian — Pestisida Nabati Organik 500ml

Produk: Pestisida Nabati Organik 500ml, formula organik konsentrat untuk hama tanaman (AgroMax88)
Link produk: https://shopee.co.id/product/1022916211/50708857623
Harga terverifikasi 22-12-2026: Rp30.750. Komisi Shopee Video 20%.
Target: pekebun rumahan dan petani cabai/sayur yang daun tanamannya dimakan hama.
Masalah: daun cabai bolong-bolong dimakan hama, tanaman terlihat rusak.

Konteks video dari Bos: before-after saja, ditutup ucapan syukur kurang lebih "Alhamdulillah, ternyata sangat berguna".

Ikuti skill repo `skills/realistic-ugc-agri-9-16.md` versi terbaru: 3 clip x 5 detik, vertikal 9:16, prompt visual bahasa Inggris tanpa kata klise, tanpa teks/watermark di clip.
Karakter wajib memakai referensi `assets/karakter-suami.png`, `assets/karakter-istri.png`, dan `assets/karakter-pasangan.png`. Wajah, hijab, warna kulit, dan pakaian konsisten. Clip 1 dan 3 berdua: suami kiri, istri kanan, tidak bertukar sisi. Clip 2 satu tangan/karakter saja memegang produk.
Foto referensi produk ada di `queue/w01/ref.jpg` (Gambar 2 pilihan Bos): botol plastik putih buram, tutup ulir putih bergerigi, label dominan putih dengan tulisan hitam "PESTISIDA NABATI", merek kecil hijau "Jenius", pita hijau di bagian bawah label dengan gambar buah/sayur, lencana putih "100% ORGANIK" berbingkai hijau, dan kotak hijau "500 ml". Prompt wajib mengacu bentuk botol, warna, tutup, dan label persis seperti ref.jpg. Jangan mengarang dosis angka, merek lain, atau janji hasil pasti; dosis selalu disebut ikut label.

Dialog bahasa Indonesia saja, santai seperti obrolan suami-istri sungguhan, kalimat lisan pendek, jeda napas alami, intonasi naik-turun. Jangan dicampur bahasa Jawa, jangan seperti announcer atau TTS robot.

Clip 1 (before, masalah terlihat): pasangan berdiri di samping tanaman cabai yang daunnya bolong-bolong dimakan hama, ada ulat/kutu kecil terlihat di daun. Istri menunjuk daun rusak.
Dialog istri: "Pak, daun cabainya bolong-bolong semua... dimakan hama ini, ya?"
Prompt visual: Indonesian husband on the left and wife in hijab on the right standing beside chili plants with leaves full of holes eaten by pests, small caterpillars visible on a leaf, home garden, soft morning daylight, natural skin texture, slight smartphone micro-shake, the wife points at a damaged leaf, calm realistic movement, no text, no watermark.

Clip 2 (produk jadi jawaban): satu tangan memegang botol persis seperti ref.jpg, label terbaca, lalu menyemprot daun cabai dengan sprayer tangan. Dosis ikut label.
Dialog suami: "Coba semprot pakai pestisida nabati ini aja, Bu. Dosisnya ikut label, ya."
Prompt visual: close-up of one hand holding an opaque white plastic bottle with a white ribbed screw cap and a white label with black PESTISIDA NABATI lettering, small green Jenius branding, a green band with fruit and vegetable imagery, a white 100% ORGANIK badge and a green 500 ml box, exactly matching ref.jpg, then spraying chili leaves with a hand sprayer, soft morning daylight, natural hand texture, slight motion blur, no text, no watermark.

Clip 3 (after, hasil setelah beberapa saat): tanaman cabai yang sama daunnya bersih, hijau, segar, tidak ada hama terlihat. Pasangan memeriksa daun, terlihat senang dan bersyukur.
Dialog istri: "Alhamdulillah, Pak... ternyata sangat berguna ya. Daunnya sekarang bersih."
Dialog suami: "Iya, Bu. Cek harganya di keranjang, ya."
Prompt visual: Indonesian husband on the left and wife in hijab on the right beside the same chili plants now with clean healthy green leaves and no pests visible, gently touching a leaf, soft morning daylight, natural skin texture, slight smartphone micro-shake, no text, no watermark.

Output worker: arsipkan isi lama root `input/` ke `archive/<nama_produk_lama>/` sebelum file baru masuk. File baru langsung di root: `input/clips/`, `input/vo.mp3`, `input/sub.srt`, `input/caption.txt`. Dilarang subfolder produk di `input/`. Bersihkan clip lama berlebih. Setelah semua file terpush dan terverifikasi, hapus `queue/w01/job.md` agar STB berhenti memicu.
