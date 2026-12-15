UPGRADE DIRI — VERSI PERBAIKAN

ISI FOLDER
- index.html : struktur halaman aplikasi
- style.css  : seluruh aturan tampilan
- app.js     : interaksi dan penyimpanan data

CARA MENJALANKAN
1. Ekstrak ZIP ke satu folder.
2. Pastikan ketiga file di atas berada dalam folder yang sama.
3. Buka folder tersebut di Visual Studio Code.
4. Jalankan index.html menggunakan ekstensi Live Server.
   Alternatif: buka index.html langsung di browser untuk mencoba fitur dasar.

PERBAIKAN YANG DILAKUKAN
- Memperbaiki alamat CSS dan JavaScript agar sesuai dengan struktur folder.
- Memperbaiki fungsi jeda timer agar sisa waktu tidak kembali ke awal.
- Menambahkan validasi pada sebagian data hasil impor untuk mengurangi risiko data tidak valid menyebabkan halaman gagal dirender.
- Menangani kegagalan permintaan izin notifikasi dengan lebih aman.

CATATAN
- Data masih disimpan di Local Storage browser/perangkat ini, belum tersinkron ke akun atau perangkat lain.
- Pengingat notifikasi yang ada belum merupakan push notification terjadwal. Browser biasanya hanya dapat menampilkan notifikasi ketika halaman aktif dan izin telah diberikan.
- Hasil pemeriksaan sintaks JavaScript: lulus. Pengujian browser otomatis belum dapat dijalankan karena browser Chromium tidak tersedia pada lingkungan pemeriksaan.
- Tidak ada jaminan aplikasi bebas dari seluruh bug pada semua browser/perangkat. Tetap uji fitur setelah dibuka di perangkat yang akan digunakan.
