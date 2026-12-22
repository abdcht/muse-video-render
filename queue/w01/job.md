# Tugas @1 Pertanian — Benih Kecipir 1000 Biji

Produk: 1000 biji benih kecipir Varietas UNGGUL, daya tumbuh tinggi dan tahan penyakit (KEBUN UMAR)
Link produk: https://shopee.co.id/product/1919542056/57469547657
Harga terverifikasi 22-12-2026: Rp125.000. Komisi Shopee Video 44%.
Target: pekebun rumahan dan petani sayur yang punya ajir/lahan rambatan kosong.
Masalah: ajir sudah siap tapi belum ada tanaman yang bisa dipanen berulang.

Ikuti skill repo `skills/realistic-ugc-agri-9-16.md` versi terbaru: 3 clip x 5 detik, vertikal 9:16, prompt visual bahasa Inggris tanpa kata klise, tanpa teks/watermark di clip.
Karakter wajib memakai referensi `assets/karakter-suami.png`, `assets/karakter-istri.png`, dan `assets/karakter-pasangan.png`. Wajah, hijab, warna kulit, dan pakaian konsisten. Clip 1 dan 3 berdua: suami kiri, istri kanan, tidak bertukar sisi. Clip 2 satu tangan/karakter saja memegang produk.
Foto referensi produk ada di `queue/w01/ref.jpg` (Gambar 1 pilihan Bos): wadah plastik bening penuh benih kecipir bulat cokelat kemerahan dengan tanda putih kecil, dan buah kecipir hijau panjang bersayap empat di rambatan. Prompt wajib mengacu bentuk dan warna benih serta buah persis seperti ref.jpg. Jangan mengarang label, merek, dosis, atau janji hasil pasti.

Dialog bahasa Indonesia saja, santai seperti obrolan suami-istri sungguhan, kalimat lisan pendek, jeda napas alami, intonasi naik-turun. Jangan dicampur bahasa Jawa, jangan seperti announcer atau TTS robot.

Clip 1 (masalah terlihat): pasangan berdiri di samping ajir bambu kosong di kebun rumah pagi hari. Istri menunjuk ajir kosong.
Dialog istri: "Pak, ajirnya sudah siap... tapi mau ditanami apa, ya?"
Prompt visual: Indonesian husband on the left and wife in hijab on the right standing beside an empty bamboo trellis in a home garden, soft morning daylight, natural skin texture, slight smartphone micro-shake, the wife points at the empty trellis, calm realistic movement, no text, no watermark.

Clip 2 (produk jadi jawaban): satu tangan memegang wadah benih persis seperti ref.jpg, benih cokelat kemerahan terlihat jelas, lalu benih ditanam di pangkal ajir.
Dialog suami: "Coba tanam kecipir ini aja, Bu. Isinya seribu biji, jadi bisa tanam banyak."
Prompt visual: close-up of one hand holding a clear plastic container full of round reddish-brown winged bean seeds with small pale marks, exactly matching ref.jpg, then planting a few seeds at the base of a bamboo trellis, soft morning daylight, natural hand texture, slight motion blur, no text, no watermark.

Clip 3 (hasil setelah beberapa saat): ajir yang sama kini penuh rambatan hijau dan buah kecipir hijau panjang bersayap empat seperti ref.jpg. Pasangan memetik beberapa buah, terlihat senang dan bersyukur.
Dialog istri: "Alhamdulillah, Pak... rambatannya penuh, buahnya banyak dan segar-segar ya."
Dialog suami: "Iya, Bu. Cek harganya di keranjang, ya."
Prompt visual: Indonesian husband on the left and wife in hijab on the right beside the same bamboo trellis now covered with green winged bean vines and many long four-winged green pods exactly like ref.jpg, picking a few fresh pods, soft morning daylight, natural skin texture, slight smartphone micro-shake, no text, no watermark.

Output worker: arsipkan isi lama root `input/` ke `archive/<nama_produk_lama>/` sebelum file baru masuk. File baru langsung di root: `input/clips/`, `input/vo.mp3`, `input/sub.srt`, `input/caption.txt`. Dilarang subfolder produk di `input/`. Bersihkan clip lama berlebih. Setelah semua file terpush dan terverifikasi, hapus `queue/w01/job.md` agar STB berhenti memicu.
