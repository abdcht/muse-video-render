# Tugas @1 Pertanian — Asam Humat Penggembur Tanah 1kg

Produk: Asam humat penggembur tanah 1kg, humic acid pembenah tanah pupuk organik tanaman (Magaza Grosir Pupuk)
Link produk: https://shopee.co.id/product/156161628/53709080697
Harga terverifikasi 24-12-2026: Rp49.991, komisi Shopee Video 16%, 186 terjual, rating 4.8.
Target: pekebun rumahan dan petani yang tanahnya keras, retak, dan tanamannya kerdil.
Masalah: tanah keras dan retak, tanaman tumbuh lambat dan pucat.

Ikuti skill repo `skills/realistic-ugc-agri-9-16.md` versi terbaru: 3 clip x 5 detik, vertikal 9:16, prompt visual bahasa Inggris tanpa kata klise, tanpa teks/watermark di clip.
Karakter wajib memakai referensi `assets/karakter-suami.png`, `assets/karakter-istri.png`, dan `assets/karakter-pasangan.png`. Wajah, hijab, warna kulit, dan pakaian konsisten. Clip 1 dan 3 berdua: suami kiri, istri kanan, tidak bertukar sisi. Clip 2 satu tangan/karakter saja memegang produk.
Foto referensi produk ada di `queue/w01/ref.jpg` (Gambar 1 pilihan Bos): pouch foil perak, label atas hijau dengan daun hijau muda, tulisan putih "MAGAZA PUPUK ORGANIK", kotak hijau tua bertuliskan "ASAM HUMAT PENGGEMBUR TANAH", gambar tumpukan tanah cokelat gelap, pita bawah cokelat bertuliskan "ASLI 100% MURNI KAYA MANFAAT" dan "1 kg". Prompt wajib mengacu bentuk pouch, warna, dan label persis seperti ref.jpg. Jangan mengarang dosis angka atau janji hasil instan; dosis selalu disebut ikut label, hasil bertahap.

Dialog bahasa Indonesia saja, santai seperti obrolan suami-istri sungguhan, kalimat lisan pendek, jeda napas alami, intonasi naik-turun. Jangan dicampur bahasa Jawa, jangan seperti announcer atau TTS robot.

Clip 1 (masalah terlihat): pasangan berjongkok di bedengan tanah keras retak-retak, tanaman cabai kecil pucat dan kerdil. Istri menyentuh tanah yang keras.
Dialog istri: "Pak, tanahnya keras banget... tanamannya jadi kerdil, ya?"
Prompt visual: Indonesian husband on the left and wife in hijab on the right crouching beside a garden bed of hard cracked pale soil with small stunted pale chili plants, home garden, soft morning daylight, natural skin texture, slight smartphone micro-shake, the wife touches the hard soil, calm realistic movement, no text, no watermark.

Clip 2 (produk jadi jawaban): satu tangan memegang pouch persis seperti ref.jpg, label terbaca, lalu bubuk asam humat ditaburkan dan dicampur ke tanah bedengan. Dosis ikut label.
Dialog suami: "Coba pakai asam humat ini aja, Bu. Buat menggemburkan tanah, dosisnya ikut label."
Prompt visual: close-up of one hand holding a metallic silver foil pouch with a green upper label with light green leaves, white MAGAZA PUPUK ORGANIK lettering, a dark green box reading ASAM HUMAT PENGGEMBUR TANAH, dark soil pile imagery and a brown lower band with 1 kg marking, exactly matching ref.jpg, then sprinkling dark powder and mixing it into garden bed soil, soft morning daylight, natural hand texture, slight motion blur, no text, no watermark.

Clip 3 (hasil setelah beberapa saat): bedengan yang sama tanahnya gelap dan gembur, tanaman cabai hijau segar dan lebih besar. Pasangan memeriksa tanah dan daun, terlihat senang dan bersyukur.
Dialog istri: "Alhamdulillah, Pak... tanahnya gembur, tanamannya hijau segar ya."
Dialog suami: "Iya, Bu. Cek harganya di keranjang, ya."
Prompt visual: Indonesian husband on the left and wife in hijab on the right beside the same garden bed now with dark loose crumbly soil and bigger fresh green chili plants, gently holding a handful of loose soil, soft morning daylight, natural skin texture, slight smartphone micro-shake, no text, no watermark.

Output worker: arsipkan isi lama root `input/` ke `archive/<nama_produk_lama>/` sebelum file baru masuk. File baru langsung di root: `input/clips/`, `input/vo.mp3`, `input/sub.srt`, `input/caption.txt`, `input/komentar.txt`, `input/link-produk.txt`. Dilarang subfolder produk di `input/`. Bersihkan clip lama berlebih. Setelah semua file terpush dan terverifikasi, hapus `queue/w01/job.md` agar STB berhenti memicu.
