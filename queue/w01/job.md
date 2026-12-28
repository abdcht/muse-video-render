# Tugas @1 Pertanian — Baglog Jamur Tiram Merah/Pink

Produk: Baglog Jamur Tiram Merah/pink (BibitJamurSumedang)
Link produk: https://shopee.co.id/product/125197062/13023733278
Harga terverifikasi 28-12-2026: Rp23.512, komisi Shopee Video 30%, 152 terjual, rating 4.8.
Target: pekebun rumahan yang ingin menanam jamur unik di rumah.
Masalah/hook: baglog biasa terlihat polos, tapi jamur tiram pink langka dan mencolok.

Ikuti skill repo `skills/realistic-ugc-agri-9-16.md` versi terbaru: 3 clip x 5 detik, vertikal 9:16, prompt visual bahasa Inggris tanpa kata klise, tanpa teks/watermark di clip.
Karakter wajib memakai referensi `assets/karakter-suami.png`, `assets/karakter-istri.png`, dan `assets/karakter-pasangan.png`. Wajah, hijab, warna kulit, dan pakaian konsisten. Clip 1 dan 3 berdua: suami kiri, istri kanan, tidak bertukar sisi. Clip 2 satu tangan/karakter saja memegang produk.
Foto referensi produk ada di `queue/w01/ref.jpg`: rumpun besar tudung jamur tiram pink salmon berumbai dengan insang pucat, tumbuh dari atas baglog silinder putih tertutup miselium. Prompt wajib mengacu bentuk baglog silinder dan warna pink salmon persis seperti ref.jpg. Jangan menjanjikan panen pasti atau waktu panen yang tidak terverifikasi; perawatan disebut ikut petunjuk penjual.

Dialog bahasa Indonesia saja, santai seperti obrolan suami-istri sungguhan, kalimat lisan pendek, jeda napas alami, intonasi naik-turun. Jangan dicampur bahasa Jawa, jangan seperti announcer atau TTS robot.

Clip 1 (hook masalah/keunikan): pasangan melihat baglog silinder polos di rak teduh samping rumah, belum ada jamur yang keluar. Istri penasaran.
Dialog istri: "Pak, baglognya polos begini... memang bisa keluar jamur pink?"
Prompt visual: Indonesian husband on the left and wife in hijab on the right looking at a plain cylindrical mushroom baglog on a shaded rack beside their home, no mushrooms visible yet, soft morning daylight, natural skin texture, slight smartphone micro-shake, calm realistic movement, no text, no watermark.

Clip 2 (produk jadi jawaban): satu tangan memegang baglog persis seperti ref.jpg, lalu baglog diletakkan di rak teduh dan disemprot kabut air halus. Perawatan ikut petunjuk penjual.
Dialog suami: "Bisa, Bu. Ini baglog jamur tiram pink. Rawatnya ikut petunjuk penjual, ya."
Prompt visual: close-up of one hand holding a white cylindrical mushroom baglog covered in mycelium with salmon-pink oyster mushroom caps exactly matching ref.jpg, then placing a baglog on a shaded rack and misting it lightly with water, soft morning daylight, natural hand texture, slight motion blur, no text, no watermark.

Clip 3 (hasil setelah beberapa saat): baglog yang sama kini dipenuhi rumpun jamur tiram pink salmon besar berumbai. Pasangan memanen satu rumpun, terlihat senang dan bersyukur.
Dialog istri: "Alhamdulillah, Pak... jamurnya pink, besar-besar ya."
Dialog suami: "Iya, Bu. Cek harganya di keranjang, ya."
Prompt visual: Indonesian husband on the left and wife in hijab on the right beside the same baglog now covered with a dense cluster of large ruffled salmon-pink oyster mushroom caps with pale gills, harvesting one cluster, soft morning daylight, natural skin texture, slight smartphone micro-shake, no text, no watermark.

Output worker: arsipkan isi lama root `input/` ke `archive/<nama_produk_lama>/` sebelum file baru masuk. File baru langsung di root: `input/clips/`, `input/vo.mp3`, `input/sub.srt`, `input/caption.txt`, `input/komentar.txt`, `input/link-produk.txt`. Dilarang subfolder produk di `input/`. Bersihkan clip lama berlebih. Setelah semua file terpush dan terverifikasi, hapus `queue/w01/job.md` agar STB berhenti memicu.
