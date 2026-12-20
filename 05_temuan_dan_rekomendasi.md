# Temuan dan Rekomendasi — Galeri Batik Tasik Deden

Dokumen ini memisahkan dua hal:
- **Temuan (bagian A–B)** = fakta dari data asli, dihitung otomatis.
- **Rekomendasi (bagian C–D)** = **usulan tim** berdasarkan temuan tersebut. 

---

## A. Temuan utama dari data asli

Sumber: 7 foto nota → 5 nota, 40 baris barang, bertanggal 2026-06 (1 nota tanpa tanggal).

1. **Volume sampel.** Total **1.196 pt** dengan nilai barang **Rp81.275.000**. Angka ini adalah nilai barang pada nota, bukan omzet usaha dan bukan uang yang sudah diterima.
2. **Kelompok motif dengan jumlah terbesar dalam sampel adalah Ondel**: 360 pt (30,1%) dari 4 varian. Namun, seluruhnya berasal dari nota N01.
3. **Garis paling beragam.** Garis berada di urutan kedua (210 pt) tetapi tersebar di 9 varian warna/corak.
4. **Pesanan terpusat.** Tiga kelompok teratas (Ondel, Garis, Sasiko) menyumbang 61,0% potong. Nota N01 menyumbang 80,1% nilai barang, dan 7 baris berukuran 60–100 pt menyumbang 48,5% potong.
5. **Kualitas catatan.** Seluruh 5 nota cocok antara hasil hitung (jumlah × harga) dan total yang tertulis, termasuk perhitungan DP dan sisa. Masih ada 4 baris yang perlu dikonfirmasi (R026, R029, R033, R037), 1 nota tanpa tanggal terbaca, dan 10 baris (IMG07) tanpa nominal per baris.


## B. Keterbatasan data

| Aspek | Kondisi saat ini | Dampak |
|---|---|---|
| Data historis | Hanya 1 bulan bertanggal (2026-06) | Tren, musiman, dan model prediksi riil belum dapat dibuat dari data asli |
| Asal pelanggan | 0 dari 40 baris terisi | Sebaran daerah pelanggan belum dapat dianalisis |
| Kelengkapan | Belum dipastikan apakah 7 foto mencakup semua nota Juni 2026 | Peringkat motif belum dapat digeneralisasi |
| Penamaan motif | Kelompok motif memakai aturan kata pertama; "Batu" (Rp85.000–Rp625.000/pt) dan "Oren Tua" perlu konfirmasi | Rekap per kelompok bisa berubah setelah konfirmasi |
| Data dummy | 5.555 baris, 36 bulan, **simulasi** | Hanya untuk pengembangan dan pengujian model, bukan bukti kondisi usaha |

---

## C. Rekomendasi pengelolaan dan pencatatan data untuk mitra

1. **Satu baris per barang** dengan kolom minimal: tanggal, nama motif, warna/varian, jumlah (pt), harga satuan, dan kota/kabupaten pelanggan. Tanggal, motif, jumlah, dan asal pelanggan adalah kolom data pesanan pada aplikasi (Project Plan). Warna/varian dan harga satuan membantu membedakan varian dan memeriksa nilai nota.
2. **Tulis tanggal lengkap** di setiap nota dan setiap halaman nota. Nota N03 tidak bisa dimasukkan ke analisis bulanan karena tanggalnya tertutup.
3. **Catat asal pelanggan cukup sampai kota/kabupaten**, tanpa nama, nomor telepon, atau alamat lengkap.
4. **Sepakati daftar nama motif baku** bersama pemilik (misalnya apakah "Batu", "Batu Merak", dan "Batu 2x Cap" satu kelompok), lalu gunakan secara konsisten.
5. **Pisahkan pembayaran dari barang**: DP dan sisa pembayaran dicatat terpisah dari nilai barang.
6. **Kirimkan arsip bulan-bulan sebelumnya**, minimal beberapa bulan berurutan dan idealnya 24–36 bulan, agar tren dan model prediksi dapat dibangun dari data asli.
7. **Konfirmasi 4 baris yang ditandai** pada `docs/checklist_verifikasi.md`.