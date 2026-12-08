# SHOROF STUDIO
Website statis berbahasa Indonesia untuk pembelajaran shorof MTs. Materi diambil dari dokumen Kerangka Materi Shorof (Ash-Shorful Wadhih hlm. 23–46). Aktivitas dan soal adalah contoh pengembangan.

## Menjalankan
Buka index.html di browser atau gunakan `python -m http.server 8000` dan buka localhost:8000.

## GitHub dan Vercel
1. Ekstrak ZIP. Buat repository baru di GitHub.
2. Unggah semua file hasil ekstraksi ke root repository (index.html harus berada di root).
3. Di Vercel pilih Add New > Project, import repository GitHub.
4. Framework Preset: Other. Root Directory: root repository. Tidak perlu build command, install command, atau environment variables. Output directory: root (`.`) jika diminta.
5. Klik Deploy. Perubahan yang di-push ke branch produksi akan memicu deployment baru sesuai pengaturan Vercel.

## Struktur
- index.html: halaman utama
- style.css: desain responsif
- data.js: materi dan tabel dari dokumen
- app.js: navigasi, aktivitas, evaluasi, progres

## Batasan
Progres hanya tersimpan di browser, tidak ada akun atau database. Audio bergantung pada ketersediaan suara Arab Web Speech API perangkat. Tidak ada penilaian pelafalan otomatis. Simulator memakai contoh terbatas dari dokumen, bukan generator semua kata. Materi merupakan kerangka, bukan transkripsi lengkap kitab; contoh tambahan perlu validasi guru sebelum digunakan resmi.
