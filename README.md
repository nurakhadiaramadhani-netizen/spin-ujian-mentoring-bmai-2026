🎡 Spin Materi Ujian Mentoring BMAI 2026

Aplikasi web interaktif berbasis Single-File HTML untuk mengundi paket soal ujian luring sekaligus mencatat hasil penilaian mentee secara otomatis ke Google Sheets. Dikembangkan untuk kebutuhan Biro Evaluasi — Badan Mentoring Agama Islam (BMAI) 2026, Telkom University Surabaya.

✨ Fitur Utama

8 Roda Undian Materi Ujian (Multi-Wheel Spin):

Tilawah Al-Qur'an & Tajwid (30 Poin): Mendukung pergantian silabus otomatis antara Day 1 (QS. Al-Jinn & QS. Al-Mulk) dan Day 2 (QS. Al-Insan & QS. As-Sajdah), lengkap dengan catatan 3 pertanyaan hukum tajwid.

Praktik Ibadah (30 Poin): Wudhu & Tayamum, Sholat Fardhu, dan Sholat Jenazah.

Hafalan Surah (15 Poin): 3 roda terpisah untuk kategori Surah Pendek, Surah Sedang, dan Surah Panjang.

Hafalan Doa Harian (15 Poin): 3 roda terpisah untuk kategori Doa Pendek, Doa Sedang, dan Doa Panjang (dilengkapi teks bacaan Latin sebagai panduan penguji).

Mode Spin Fleksibel & Efek Interaktif:

Dapat memutar roda satu per satu maupun menekan SPIN SEMUA SEKALIGUS.

Dilengkapi animasi rotasi halus, efek suara tick & selebrasi (dapat di-mute/unmute), serta popup hasil besar.

Form Penilaian & Kalkulasi Skor Otomatis:

Menghitung Total Skor Ujian (Maks 100) dan Nilai Akhir Terintegrasi (60% Pekanan + 40% Ujian) secara real-time.

Otomatis merangkum seluruh materi hasil spin ke kolom Catatan Materi yang Diujikan.

Integrasi Google Sheets & Cadangan Lokal (CSV):

Mengirim identitas mentee, rincian nilai, status kehadiran, serta detail materi hasil spin langsung ke tab Rekap Nilai Mentee melalui Google Apps Script Web App.

Menyimpan riwayat pengujian sesi di localStorage browser dan menyediakan fitur Download CSV sebagai cadangan offline.

🚀 Cara Menggunakan (Untuk Penguji)

Buka halaman aplikasi melalui link GitHub Pages atau buka file index.html langsung di browser.

(Opsional untuk sinkronisasi otomatis) Tempelkan URL Web App Google Apps Script (berakhiran /exec) pada kolom pengaturan di bagian atas form penilaian, lalu klik Simpan URL.

Pilih hari ujian aktif (Day 1 atau Day 2) pada bar atas.

Klik SPIN SEMUA SEKALIGUS (atau putar tiap roda satu per satu) untuk mengundi materi ujian mentee.

Isi NIM, Nama Lengkap Mentee, Kelas/Firqah, Kategori (Ikhwan/Akhwat), serta masukkan skor penilaian.

Klik Simpan & Kirim ke Sheets untuk merekam data ke Google Spreadsheet.

Klik Reset / Mentee Berikutnya untuk mengosongkan form dan roda sebelum menguji peserta selanjutnya.

⚙️ Panduan Setup Google Sheets & Apps Script (Untuk Admin/Panitia)

Jika Anda ingin menghubungkan aplikasi ini ke salinan Google Spreadsheet baru:

Siapkan Google Spreadsheet dengan tab bernama Rekap Nilai Mentee (data mentee mulai ditulis pada baris ke-9, dengan kolom B = NIM, C = Nama, D = Firqah, E = Kategori, F = Pekanan, G = Tilawah, H = Surah, I = Doa, J = Praktik, K = Survei, N = Status Kehadiran, dan P = Materi yang Diujikan).

Di Google Spreadsheet, buka menu Ekstensi (Extensions) > Apps Script.

Klik tombol Kode Apps Script di dalam aplikasi web ini, salin seluruh kodenya, lalu tempelkan ke file Kode.gs di editor Apps Script dan simpan (Ctrl + S).

Klik Terapkan (Deploy) > Deployment baru (New deployment) $\rightarrow$ pilih jenis Aplikasi web (Web app).

Atur bagian Yang memiliki akses (Who has access) menjadi Siapa saja (Anyone) $\rightarrow$ klik Terapkan (Deploy) dan setujui izin akses akun Google.

Salin URL Aplikasi Web yang berakhiran /exec dan bagikan kepada para penguji untuk ditempelkan di aplikasi.

Catatan Keamanan: Jangan menuliskan URL /exec pribadi secara langsung ke dalam kode index.html di repositori publik agar endpoint spreadsheet panitia tetap aman dari pengiriman data tidak sah.

🛠️ Teknologi yang Digunakan

HTML5 & Vanilla JavaScript (Single-file architecture tanpa proses build)

Tailwind CSS (via CDN)

Web Audio API (Efek suara synthesized tanpa file audio eksternal)

Canvas Confetti & Font Awesome

Google Apps Script (Backend serverless penghubung ke Google Sheets)

📄 Lisensi

Proyek ini bersifat Open Source di bawah lisensi MIT License. Silakan digunakan, dimodifikasi, dan disesuaikan untuk kebutuhan evaluasi mentoring atau kegiatan pendidikan lainnya.