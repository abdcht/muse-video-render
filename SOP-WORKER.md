# SOP Tetap Semua Worker — abdcht/muse-video-render

Berlaku untuk semua worker: w01, w02, w03, w04, w05, dan seterusnya.

## Pembagian tugas dan limit

- Muse tidak perlu mengecek status limit worker atau memindahkan `job.md` secara manual.
- Setiap tugas baru ditulis seperti biasa ke `queue/w01/job.md`.
- Bila ada banyak produk sekaligus, bagi rata ke `w01`, `w02`, dan `w03`.
- Sistem STB otomatis mendeteksi limit dan mengalihkan eksekusi ke worker berikutnya yang aktif.

## Aturan folder render `input/`

- DILARANG membuat subfolder produk di dalam `input/`, seperti `input/<nama_produk>/`.
- Renderer hanya membaca langsung dari root:
  - `input/clips/`
  - `input/vo.mp3`
  - `input/sub.srt`
  - `input/caption.txt`
- Sebelum menaruh file produk baru, arsipkan isi lama root `input/` ke `archive/<nama_produk_lama>/`.
- Setelah arsip selesai, taruh file produk baru langsung di root `input/`:
  - clip ke `input/clips/01.mp4`, `input/clips/02.mp4`, `input/clips/03.mp4`, dan seterusnya sesuai jumlah clip tugas
  - voiceover ke `input/vo.mp3`
  - subtitle ke `input/sub.srt`
  - caption ke `input/caption.txt`
- Hapus clip lama berlebih dari `input/clips/` bila jumlah clip produk baru lebih sedikit, agar clip produk lama tidak ikut ter-render.

## Aturan `job.md`

- Setiap `job.md` baru wajib mengingatkan worker untuk mengarsipkan isi lama root `input/` ke `archive/<nama_produk_lama>/` sebelum menaruh file produk baru langsung di root `input/`.
- Setelah semua file selesai di-push dan terverifikasi, wajib hapus `queue/<worker>/job.md` agar STB berhenti memicu worker.
- Jika Bos bilang `stop <worker>`, segera hapus `queue/<worker>/job.md`.
