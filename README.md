# ServisNote – Sistem Pencatatan Riwayat Servis Kendaraan

Aplikasi web PHP Native satu berkas (`index.php`) untuk mencatat riwayat servis kendaraan. Tidak ada login, tidak ada database, dan tidak ada Composer. Semua data disimpan di PHP session per pengunjung, sehingga hilang saat sesi berakhir.

## Masalah yang diangkat
Pemilik sepeda motor sering lupa kapan terakhir kali melakukan servis atau mengganti oli. Catatan servis yang hanya disimpan di nota kertas berisiko hilang, sehingga pemilik sulit mengetahui riwayat perawatan kendaraannya.

## Fitur
1. **Catat riwayat servis dan status jatuh tempo**
   - Menambah catatan servis (tanggal, jenis, kilometer, biaya, bengkel, catatan).
   - Panel status jatuh tempo per jenis servis: Terlambat, Segera, Aman, atau Belum ada data.
   - Menghapus catatan, memperbarui kilometer sekarang, dan mengembalikan ke data contoh.
2. **Cari dan filter riwayat**
   - Filter berdasarkan kata kunci (mencari di bengkel dan catatan, tidak peka huruf besar/kecil), jenis servis, tanggal dari, dan tanggal sampai.
   - Menampilkan keterangan "Menampilkan X dari Y catatan", atau pesan "Tidak ada catatan yang cocok dengan filter." bila kosong.
   - Tombol "Reset filter" mengembalikan tampilan penuh.
   - Filter hanya memengaruhi tabel riwayat, tidak memengaruhi panel status jatuh tempo.
3. **Ringkasan biaya**
   - Total biaya keseluruhan dari semua catatan.
   - Tabel total dan jumlah catatan per jenis servis.
   - Tabel total biaya per bulan (maksimal 6 bulan terakhir yang punya catatan).
   - Angka diformat rupiah dengan titik pemisah ribuan.

## Aturan jatuh tempo
Status dihitung dari catatan terbaru tiap jenis servis. Yang lebih dulu tercapai dipakai: waktu atau kilometer.

| Jenis servis | Interval kilometer | Interval waktu |
|---|---|---|
| Ganti oli mesin | 2.500 km | 3 bulan |
| Servis berkala | 6.000 km | 6 bulan |
| Filter udara | 8.000 km | 12 bulan |
| Kampas rem | 10.000 km | 12 bulan |
| Aki | tanpa batas kilometer | 24 bulan |
| Ban | 20.000 km | 36 bulan |

Aturan status:
- **Terlambat**: sisa hari < 0 atau sisa km <= 0.
- **Segera**: belum terlambat, tetapi sisa hari <= 14 atau sisa km <= 500.
- **Aman**: selain itu.
- **Belum ada data**: jenis servis belum pernah dicatat.

## Aturan batas biaya
Biaya per catatan servis maksimal **Rp 50.000.000** (konstanta `BIAYA_MAKS = 50000000` di bagian atas `index.php`).

- Biaya dihitung dari angka bulat setelah biaya dibersihkan menjadi digit saja. Isian kosong dianggap 0.
- Rp 50.000.000 diterima.
- Rp 50.000.001 atau lebih ditolak di server dengan pesan: "Biaya maksimal Rp 50.000.000 per catatan servis."
- Angka yang sangat panjang juga ditolak dengan pesan yang sama, tanpa overflow.

Kasus uji batas biaya ada di [`pengujian/bva-biaya.md`](pengujian/bva-biaya.md).

## Teknologi
- PHP 8.0+ (tanpa framework, tanpa Composer, tanpa ekstensi tambahan seperti mbstring)
- HTML dan CSS dalam berkas yang sama
- PHP session untuk penyimpanan data

## Cara menjalankan
1. Pastikan PHP 8.0 atau lebih baru terpasang dan tersedia di PATH.
2. Di folder proyek, jalankan:

   ```bash
   php -S localhost:8000
   ```

3. Buka `http://localhost:8000` di peramban.
4. Data contoh (Honda Beat 2020, odometer 27.300 km, 7 catatan servis) otomatis dimuat pada session baru.

## Struktur file
- `index.php` — seluruh aplikasi: logika, session, formulir, filter, ringkasan biaya, dan tampilan.
- `README.md` — dokumentasi ini.
- `pengujian/bva-biaya.md` — tabel kasus uji Analisis Nilai Batas (BVA) untuk aturan biaya maksimal.

## Catatan
- Aplikasi tidak menggunakan login agar fitur utama bisa langsung dicoba.
- Data contoh hanya untuk demonstrasi dan dapat dikembalikan kapan saja lewat tombol "Kembalikan ke data contoh".
- Aplikasi ini merupakan prototipe pencatatan riwayat servis, bukan alat diagnosis kondisi kendaraan.

## Repositori
Setelah proyek diunggah ke GitHub, ganti alamat berikut dengan URL repositori yang sebenarnya:

`<URL-REPOSITORI-ANDA>`
