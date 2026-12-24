# Tugas @1 Pertanian — Pupuk Booster Mangga 250 Gram

Produk: PUPUK BOOSTER MANGGA, perangsang buah, pelebat buah & bunga, 250 gram (Grow Ganesha Garden)
Link produk: https://shopee.co.id/product/258962303/42156349387
Harga terverifikasi 24-12-2026: Rp25.000, 120 terjual, rating 5.0. Komisi Shopee Video belum terverifikasi, pencarian menu affiliate terblokir verifikasi Shopee.
Target: pemilik pohon mangga di pekarangan/kebun yang pohonnya rimbun tapi buahnya sedikit atau rontok.
Masalah: daun rimbun, buah sedikit dan mudah rontok.

Ikuti skill repo `skills/realistic-ugc-agri-9-16.md` versi terbaru: 3 clip x 5 detik, vertikal 9:16, prompt visual bahasa Inggris tanpa kata klise, tanpa teks/watermark di clip.
Karakter wajib memakai referensi `assets/karakter-suami.png`, `assets/karakter-istri.png`, dan `assets/karakter-pasangan.png`. Wajah, hijab, warna kulit, dan pakaian konsisten. Clip 1 dan 3 berdua: suami kiri, istri kanan, tidak bertukar sisi. Clip 2 satu tangan/karakter saja memegang produk.
Foto referensi produk ada di `queue/w01/ref.jpg` (foto kiriman Bos): pouch foil perak dengan label hijau-kuning bertuliskan "Booster mangga", gambar buah mangga dan pohon mangga, tulisan "250 gram". Prompt wajib mengacu bentuk pouch, warna foil perak, dan label hijau-kuning persis seperti ref.jpg. Jangan mengarang dosis angka atau janji hasil pasti; dosis selalu disebut ikut label.

Dialog bahasa Indonesia saja, santai seperti obrolan suami-istri sungguhan, kalimat lisan pendek, jeda napas alami, intonasi naik-turun. Jangan dicampur bahasa Jawa, jangan seperti announcer atau TTS robot.

Clip 1 (masalah terlihat): pasangan berdiri di bawah pohon mangga berdaun rimbun tetapi buahnya sedikit, ada buah muda rontok di tanah. Istri menunjuk buah yang sedikit.
Dialog istri: "Pak, daunnya rimbun... tapi buahnya kok sedikit, ya?"
Prompt visual: Indonesian husband on the left and wife in hijab on the right standing under a lush mango tree with very few fruits and some fallen young mangoes on the ground, home yard, soft morning daylight, natural skin texture, slight smartphone micro-shake, the wife points up at the sparse fruit, calm realistic movement, no text, no watermark.

Clip 2 (produk jadi jawaban): satu tangan memegang pouch persis seperti ref.jpg, label terbaca, lalu pupuk ditaburkan di sekitar pangkal pohon mangga. Dosis ikut label.
Dialog suami: "Coba pakai booster mangga ini aja, Bu. Dosisnya ikut label, ya."
Prompt visual: close-up of one hand holding a silver foil pouch with a green and yellow label reading Booster mangga with mango fruit imagery and 250 gram marking, exactly matching ref.jpg, then sprinkling fertilizer around the base of a mango tree, soft morning daylight, natural hand texture, slight motion blur, no text, no watermark.

Clip 3 (hasil setelah beberapa saat): pohon mangga yang sama kini berbuah banyak dan lebat, buah matang bergelantungan. Pasangan memetik satu buah, terlihat senang dan bersyukur.
Dialog istri: "Alhamdulillah, Pak... buahnya jadi banyak, bagus, dan manis sekali ya."
Dialog suami: "Iya, Bu. Cek harganya di keranjang, ya."
Prompt visual: Indonesian husband on the left and wife in hijab on the right under the same mango tree now loaded with many ripe mangoes hanging from the branches, picking one ripe fruit, soft morning daylight, natural skin texture, slight smartphone micro-shake, no text, no watermark.

Output worker: arsipkan isi lama root `input/` ke `archive/<nama_produk_lama>/` sebelum file baru masuk. File baru langsung di root: `input/clips/`, `input/vo.mp3`, `input/sub.srt`, `input/caption.txt`, `input/komentar.txt`, `input/link-produk.txt`. Dilarang subfolder produk di `input/`. Bersihkan clip lama berlebih. Setelah semua file terpush dan terverifikasi, hapus `queue/w01/job.md` agar STB berhenti memicu.
