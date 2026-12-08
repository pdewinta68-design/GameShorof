# Shorof Studio – Game Arena
Website statis, tanpa halaman teori. Bank awal 140 soal dari kerangka materi Shorof (hlm. 23–46), termasuk dua puzzle urutan. Soal merupakan adaptasi latihan, bukan kutipan soal kitab. Belum divalidasi guru.

## Deploy
Ekstrak ZIP, unggah isi folder (index.html, style.css, app.js, bank.js) ke root repository GitHub. Import repository di Vercel, Framework Preset Other, Build Command kosong, Output Directory `.`. Deploy. Tidak perlu npm.

## Kamera
Gunakan HTTPS atau localhost, izinkan kamera. MediaPipe dimuat dari CDN dan membutuhkan internet. Cubit lalu lepaskan pada kartu untuk memilih; puzzle mengisi slot kanan ke kiri. Ini bukan drag-and-drop bebas. Duel memakai satu layar dan satu kamera; pemain kiri/kanan harus berada di sisi layar masing-masing. Mouse/touch tetap tersedia. Kamera belum diuji pada perangkat nyata. Audio Arab dan pengenalan suara tergantung browser; pengenalan suara hanya menampilkan transkrip, bukan penilaian tajwid/pelafalan. XP disimpan lokal. Ikon emoji sementara, belum ada ikon khusus atau leaderboard daring.
