# Side Project Clip

Website pemotong video gratis yang berjalan sepenuhnya di browser. Video tidak diunggah ke server mana pun.

## Fitur utama
- **Buat 10 short otomatis** dari video panjang: potongan 2,5-2,9 menit dengan pembuka terkuat, format 9:16 + latar blur
- **Subtitle otomatis berakurasi tinggi** memakai model Whisper (transformers.js) yang dijalankan di browser
- Hook diperkuat dari isi ucapan: kalimat pembuka dipilih dari kalimat yang berbentuk pertanyaan, angka, atau kata pemicu
- Koreksi ejaan cepat (kotak koreksi di bawah video), kamus koreksi, cari & ganti, rapikan teks
- **Motion graphic otomatis**: judul hook animasi, subtitle pop/karaoke, sorot kata kunci, zoom dinamis (hentakan mengikuti puncak suara), progress bar, label nama, dan CTA
- **Motion graphic penjelasan**: angka & statistik (hitung naik), kartu poin penting, label istilah saat disebut, dan label bagian/topik, semuanya dibuat otomatis dari transkrip
- 16 font subtitle dan 5 gaya
- Format Landscape 16:9, Portrait 9:16, Kotak 1:1, Feed 4:5; mode Penuhi, Muat, Muat + blur, Split; geser kiri/kanan/atas/bawah dan zoom
- Semua pengaturan format, frame, zoom, dan subtitle berlaku untuk ke-10 short (termasuk Ekspor semua)
- Garis waktu interaktif untuk memotong manual
- Ekspor MP4/WebM per short atau semua berurutan
- **Unggah ke YouTube terjadwal**: pilih 6 short terkuat, judul/tag/deskripsi dibuat otomatis dari isi ucapan, jadwal 2 video per hari selama 3 hari pada jam yang Anda atur

## Deploy ke GitHub Pages
1. Buat repository baru, unggah `index.html` dan `README.md`.
2. Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.
3. Buka `https://USERNAME.github.io/NAMA-REPO/` setelah 1-2 menit.

Whisper hanya bisa dimuat dari hosting sendiri seperti GitHub Pages (butuh internet, HTTPS). Model diunduh sekali dari Hugging Face lalu tersimpan di cache browser.

## Batasan
- Analisis audio: file video sampai 250 MB dan durasi sampai 60 menit. Untuk video lebih besar/panjang, ekstrak audionya (MP3/M4A, maks 250 MB, sampai 90 menit) dan unggah lewat kolom "Audio terpisah".
- Kecepatan subtitle bergantung perangkat. Dengan WebGPU (Chrome/Edge terbaru) model "Akurat (small)" cukup cepat. Tanpa WebGPU gunakan "Seimbang (base)" atau "Cepat (tiny)".
- Whisper sangat baik tetapi tidak sempurna, terutama untuk nama, istilah lokal, dan audio berisik. Periksa hasilnya dengan kotak koreksi cepat.
- Jumlah short bergantung panjang video: potongan tidak boleh tumpang tindih (10 short butuh minimal sekitar 30 menit video).
- Ekspor direkam real-time. 10 short sekitar 27 menit, dan tab harus tetap terbuka. Safari mungkin belum mendukung ekspor.
- Motion graphic penjelasan dibuat dengan aturan sederhana dari transkrip (angka bersatuan, kata sinyal seperti "penting"/"intinya", kata yang sering muncul), bukan pemahaman AI. Butuh subtitle/transkrip agar muncul. Periksa hasilnya sebelum diekspor.
- Pemilihan hook memakai volume suara, gerakan, dan isi ucapan sebagai perkiraan, bukan pemahaman penuh atas isi video.

## Setup unggah ke YouTube
1. Google Cloud Console: buat project, aktifkan **YouTube Data API v3**.
2. OAuth consent screen: tipe External, tambahkan akun Google Anda sebagai **Test user**.
3. Credentials > Create credentials > **OAuth client ID** > Web application. Pada **Authorized JavaScript origins** isi `https://USERNAME.github.io` (tanpa path). Salin Client ID.
4. Buka situs di GitHub Pages, tab **YouTube**, tempel Client ID, klik **Hubungkan YouTube**.
5. Atur tanggal mulai dan dua jam tayang, periksa judul/tag, lalu klik **Rekam & unggah terjadwal**.

Catatan penting:
- Video diunggah sebagai **privat dengan waktu tayang (publishAt)**.
- Menurut dokumentasi YouTube, video yang diunggah lewat `videos.insert` dari proyek API yang belum diaudit (dibuat setelah 28 Juli 2020) dikunci sebagai privat. Agar video tayang sesuai jadwal, ajukan audit "YouTube API Services". Sebelum itu, gunakan **Rekam & simpan (manual)** dan **Unduh jadwal & metadata**, lalu jadwalkan di YouTube Studio.
- Perekaman real-time: 6 short sekitar 16 menit, tab harus tetap terbuka. Token Google berlaku sekitar 1 jam.
- Judul dan tag dihasilkan dengan aturan sederhana (kalimat hook + kata kunci yang sering muncul), bukan AI. Periksa sebelum diunggah.
