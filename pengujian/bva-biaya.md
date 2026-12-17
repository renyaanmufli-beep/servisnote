# Pengujian Analisis Nilai Batas (BVA) – Biaya Maksimal Servis

## Fitur yang diuji
Formulir "Catat servis baru" (aksi `add` di `index.php`).

## Aturan
Biaya per catatan servis maksimal **Rp 50.000.000** (konstanta `BIAYA_MAKS = 50000000`).

- Nilai batas: **Rp 50.000.000**.
- Biaya dibersihkan menjadi digit saja, lalu dibandingkan sebagai angka bulat.
- Jika melebihi batas, server menolak dengan pesan galat: "Biaya maksimal Rp 50.000.000 per catatan servis." Data tidak berubah dan isian lain dikembalikan.

## Nilai uji
- Di bawah batas (min-1): Rp 49.999.999
- Tepat di batas (batas): Rp 50.000.000
- Di atas batas (batas+1): Rp 50.000.001
