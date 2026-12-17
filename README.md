# Trend Tangan

Website trend TikTok gerakan tangan (hand tracking) yang bisa dicoba semua orang langsung dari browser.

## 3 Trend
1. **Gestur Efek** (seperti contoh video trend) — rangka tangan hijau/titik merah + caption di bawah layar: 👎 jempol ke bawah → hujan + piano sendu & suara hujan, 🫶 hati dua tangan → LOVE hati pink + pop romantis, 🤘 rock → disko lampu warna-warni + funk. Ada tombol demo Hujan/Love/Disko tanpa kamera.
2. **Selamat Ulang Tahun** — jumlah jari terangkat menyalakan lilin di kue; buka telapak 5 jari (atau cubit) memicu confetti, balon, dan lagu Happy Birthday. Nama bisa diisi.
3. **Tangkap Bintang** — game 30 detik: sentuh bintang jatuh dengan ujung jari, cubit bintang emas untuk bonus +3.

## Fitur
- Hand tracking 2 tangan pakai MediaPipe Hands (CDN), diproses 100% di browser pengguna — video tidak diupload.
- Mode Demo tanpa kamera (mouse/sentuh) untuk mencoba efeknya.
- Rekam video vertikal 720x1280 (WebM/MP4) + simpan foto PNG, siap upload TikTok/Reels. Tanpa lagu sendiri durasinya 10 detik; kalau pengguna memilih MP3 sendiri di trend 1, durasi rekaman mengikuti panjang lagu (maks. 60 detik) dan lagu dimulai dari awal saat rekam ditekan.
- Tombol bagikan / salin link.
- Musik: tiap trend/gestur punya lagu orisinal WebAudio sendiri yang bunyi otomatis setelah pengguna menekan Mulai Kamera/Mode Demo/ganti trend — lagu trend gestur 97 BPM yang berubah jadi piano sendu+hujan / pop romantis / funk disko mengikuti gestur, iringan pesta + melodi Happy Birthday saat dipicu (Ulang Tahun, 96 BPM), chiptune game (Tangkap Bintang, 134 BPM). Tombol Musik untuk menyalakan/mematikan, dan musik ikut terekam ke video. Trend 1 juga punya tombol Pakai Lagu Sendiri: pengguna memilih file MP3 dari perangkatnya (tidak diupload/ditanam di web); file disimpan di IndexedDB browser pengguna sehingga kunjungan berikutnya otomatis kepakai tanpa memilih lagi, dan lagu otomatis keputar dari awal begitu kamera dibuka (jeda 0,9 detik buat siap-siap) atau lebih dulu saat gerakan tangan pertama terdeteksi, tanpa rekaman otomatis — rekam hanya jalan kalau pengguna mengklik tombol Rekam sendiri, dan saat itu lagu mulai dari awal lagi agar sinkron dengan rekaman sepanjang lagu (MP3 16 detik → rekaman ±17 detik; tanpa lagu sendiri trend 1 merekam 17 detik, trend lain 10 detik). Setelah lagu selesai, sistem siap lagi menunggu gerakan berikutnya. Ada juga tombol Download Lagu Orisinal Trend Ini yang me-render lagu buatan coding 17 detik menjadi WAV untuk ditempel sendiri di TikTok/CapCut; lagu potongan pengguna tidak disediakan untuk didownload pengunjung.

## Teknologi
HTML/CSS/JavaScript murni satu file (`index.html`), tanpa build step. Deploy sebagai static site di Vercel.
