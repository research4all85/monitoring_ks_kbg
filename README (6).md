# Dashboard Monitoring KS & KBG — NTB

Versi statis dari chart "Overview — Diagram Batang" pada dashboard Looker Studio, dibangun agar bisa dihosting gratis di GitHub Pages tanpa bergantung ke akun Google.

## Isi folder
- `index.html` — halaman dashboard (chart + ringkasan statistik), data sudah tertanam di dalam file
- `data.csv` — data mentah hasil ekspor, disertakan untuk transparansi/unduhan

## Cara deploy ke GitHub Pages
1. Buat repository baru di GitHub (bisa publik atau private — ingat, GitHub Pages **publik** butuh repo publik, kecuali Anda punya GitHub Pro/Enterprise untuk Pages di repo privat).
2. Upload `index.html` dan `data.csv` ke root repo (atau ke folder `/docs` jika Anda ingin root repo tetap bersih).
3. Masuk ke **Settings → Pages**.
4. Pada "Build and deployment", pilih source **Deploy from a branch**, branch `main`, folder `/ (root)` atau `/docs` sesuai lokasi file.
5. Simpan — GitHub akan memberi URL seperti `https://<username>.github.io/<nama-repo>/` dalam 1–2 menit.

## Catatan
- Dashboard ini **statis** — kalau data sumber berubah, `index.html` perlu diperbarui (edit array `raw` di bagian `<script>`) lalu commit ulang. Kalau Anda mau alur otomatis dari Google Sheets/Looker Studio ke sini, ini bisa dikembangkan lebih lanjut (misalnya lewat GitHub Actions terjadwal).
- Baris dengan tahun/kabupaten kosong pada data asli dikelompokkan sebagai "Tidak diketahui" agar tetap terhitung dalam total, bukan dihapus.
- Karena topiknya menyangkut data kekerasan seksual dan berbasis gender, pertimbangkan apakah versi publik ini perlu dibatasi levelnya (misalnya hanya agregat tahunan tanpa rincian kronologi kasus) sebelum dipublikasikan secara luas.
