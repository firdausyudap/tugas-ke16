## Rangkuman Bab 21: Web API
PengertianWeb API adalah sekumpulan antarmuka yang disediakan browser agar JavaScript dapat berinteraksi dengan fitur browser, perangkat pengguna, dan server eksternal.
1. Fetch API
Fungsi: Mengambil/mengirim data ke server secara asinkron, mengembalikan objek Promise
Metode HTTP: GET (ambil), POST (kirim baru), PUT/PATCH (perbarui), DELETE (hapus)
Pola umum: Gunakan async/await + try...catch untuk menangani keberhasilan dan kesalahan
2. Web Storage API
Menyimpan data di browser dalam format teks/JSON:
Table
Jenis	Ketentuan Utama
localStorage	Tersimpan permanen, berlaku untuk semua halaman dalam domain
sessionStorage	Hanya berlaku selama tab terbuka, hilang saat ditutup
Fungsi dasar: setItem(), getItem(), removeItem(), clear()
Catatan: Data objek harus dikonversi ke JSON.stringify() saat disimpan, dan JSON.parse() saat dibaca kembali
3. Geolocation API
Fungsi: Mendapatkan koordinat lokasi pengguna (lintang & bujur)
Ketentuan: Memerlukan izin dari pengguna
Metode:
getCurrentPosition() → ambil lokasi satu kali
watchPosition() → pantau pergerakan secara terus-menerus
clearWatch() → hentikan pemantauan
4. History API
Fungsi: Mengelola riwayat navigasi tanpa memuat ulang halaman
Metode: pushState(), replaceState(), back(), forward(), go()
Event: popstate → mendeteksi saat pengguna menekan tombol kembali/maju browser
Kegunaan: Membuat navigasi pada aplikasi satu halaman (SPA)
5. Clipboard API
Fungsi: Menyalin dan membaca isi papan klip
Metode:
writeText() → menyalin teks
readText() → membaca teks yang tersalin
Bersifat asinkron, menggunakan async/await
6. Intersection Observer API
Fungsi: Mendeteksi kapan elemen masuk atau keluar dari area tampilan layar
Kegunaan: Efek animasi saat terlihat, pemuatan gambar bertahap (lazy loading)
## Inti Pembelajaran
Web API membuat halaman web menjadi dinamis, interaktif, dan dapat terhubung dengan data serta fitur perangkat pengguna. Semua API ini bekerja dengan prinsip asinkron, sehingga tidak mengganggu jalannya halaman utama.