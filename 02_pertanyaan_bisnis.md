# Pertanyaan Bisnis - Pola Permintaan Galeri Batik Tasik Deden

Seluruh jawaban memakai data **asli** dari 7 foto nota (5 nota, 40 baris barang). Data ini hanya **sampel**, bukan seluruh penjualan usaha. Pertanyaan yang datanya belum mendukung ditandai **Belum bisa dijawab** dan tidak dijawab dengan tebakan.

## Ringkasan

| No | Pertanyaan bisnis | Status | Hasil singkat |
|---|---|---|---|
| Q1 | Kelompok motif batik apa yang paling banyak dipesan? | Terjawab (sampel) | Ondel: 360 pt (30,1%) |
| Q2 | Berapa total jumlah barang yang dipesan berdasarkan data yang tersedia? | Terjawab (sampel) | 1.196 pt; nilai barang Rp81.275.000 |
| Q3 | Bagaimana distribusi jumlah pesanan berdasarkan motif? | Terjawab (sampel) | 3 kelompok teratas = 61,0% potong |
| Q4 | Bagaimana tren jumlah pesanan dari bulan ke bulan? | **Belum bisa dijawab** | Hanya 1 bulan bertanggal (2026-06) |
| Q5 | Dari daerah mana pelanggan paling banyak memesan? | **Belum bisa dijawab** | 0 dari 40 baris memiliki asal pelanggan |

Sumber data: `data/cleaned/pesanan_asli_bersih_dengan_flag.csv`. Perhitungan: `scripts/analisis_data.py` dan `notebooks/03_eda_handoff.ipynb` (bagian 3–7). Detail hasil: `docs/04_hasil_analisis_data.md`.

---

## Q1. Kelompok motif batik apa yang paling banyak dipesan?

- **Tujuan analisis:** mengetahui motif yang paling diminati sebagai bahan pertimbangan admin dan pemilik usaha.
- **Kolom:** `kelompok_motif`, `nama_barang_bersih` (varian), `jumlah_pt`.
- **Metode:** jumlahkan `jumlah_pt` per `kelompok_motif`, lalu urutkan dari terbesar. Kelompok "Sampel (bukan motif)" dan "Belum Terklasifikasi" tidak diberi peringkat. Varian diperingkat terpisah agar varian berbeda tidak digabung tanpa aturan.
- **Hasil (sampel):**

| Peringkat | Kelompok motif | Varian | Jumlah (pt) | Porsi dari semua potong |
|---|---|---|---|---|
| 1 | Ondel | 4 | 360 | 30,1% |
| 2 | Garis | 9 | 210 | 17,6% |
| 3 | Sasiko | 3 | 160 | 13,4% |
| 4 | Truntum | 3 | 90 | 7,5% |
| 5 | Melati | 2 | 80 | 6,7% |

  Varian dengan jumlah terbanyak (100 pt) ada 4: Ondel Biru Muda Gold, Ondel Merah Gold, Ondel Oren Gold, Sasiko Kotak Titik Biru. Semuanya berasal dari nota N01.
- **Catatan:** seluruh 360 pt kelompok Ondel berasal dari nota N01. Hasil ini **tidak** menunjukkan motif terlaris sepanjang tahun.

## Q2. Berapa total jumlah barang yang dipesan berdasarkan data yang tersedia?

- **Tujuan analisis:** mengetahui volume barang pada sampel dan memastikan angka dasar dashboard benar.
- **Kolom:** `jumlah_pt`, `nilai_hitung_rp`, `tanggal`.
- **Metode:** `SUM(jumlah_pt)` untuk semua baris, lalu dipisah menjadi baris bertanggal dan tanpa tanggal. Nilai barang = `SUM(jumlah_pt × harga_satuan_rp)`. Uang muka (DP) tidak dijumlahkan.
- **Hasil (sampel):** **1.196 pt**, terdiri atas 1.190 pt bertanggal 2026-06 dan 6 pt dari 1 baris yang tanggalnya tidak terbaca. Nilai barang **Rp81.275.000** (nilai barang, bukan uang yang sudah diterima).

## Q3. Bagaimana distribusi jumlah pesanan berdasarkan motif?

- **Tujuan analisis:** melihat apakah pesanan merata atau terpusat pada sedikit motif dan nota.
- **Kolom:** `kelompok_motif`, `jumlah_pt`, `id_nota`.
- **Metode:** porsi `jumlah_pt` tiap kelompok terhadap total, sebaran ukuran baris pesanan, dan porsi nilai per nota.
- **Hasil (sampel):** tiga kelompok teratas (Ondel, Garis, Sasiko) menyumbang **61,0%** potong; porsi tiap kelompok ada di tabel Q1 dan lengkapnya di `docs/04_hasil_analisis_data.md` bagian A4. Nota N01 menyumbang **80,1%** nilai barang. Dilihat dari ukuran baris pesanan:

| Kelas jumlah per baris | Baris | Jumlah (pt) | Porsi baris | Porsi potong |
|---|---|---|---|---|
| 1–9 pt | 6 | 35 | 15,0% | 2,9% |
| 10–29 pt | 22 | 338 | 55,0% | 28,3% |
| 30–59 pt | 5 | 243 | 12,5% | 20,3% |
| 60–100 pt | 7 | 580 | 17,5% | 48,5% |

## Q4. Bagaimana tren jumlah pesanan dari bulan ke bulan?

- **Tujuan analisis:** mengetahui naik/turunnya permintaan sebagai dasar dashboard tren dan model prediksi.
- **Kolom:** `bulan` (dari `tanggal`), `jumlah_pt`.
- **Metode yang disiapkan:** `SUM(jumlah_pt)` per bulan dari baris bertanggal jelas. Baris tanpa tanggal tidak dimasukkan ke bulan mana pun. Bulan tanpa catatan tidak diisi nol kecuali dipastikan memang tidak ada pesanan.
- **Status: Belum bisa dijawab.** Data asli hanya memiliki 1 bulan bertanggal (2026-06). Satu titik tidak dapat menunjukkan tren.
- **Yang dibutuhkan:** arsip pesanan beberapa bulan berurutan (Project Plan menyebut model memakai jendela 6 bulan; idealnya 24–36 bulan). Kode analisis tren sudah diuji pada data simulasi (`docs/04_hasil_analisis_data.md` Bagian B), tetapi hasil simulasi **bukan** jawaban untuk Deden Batik.

## Q5. Dari daerah mana pelanggan paling banyak memesan?

- **Tujuan analisis:** mengetahui sebaran asal pelanggan untuk dashboard dan pertimbangan pemasaran.
- **Kolom:** `asal_pelanggan`.
- **Metode yang disiapkan:** `SUM(jumlah_pt)` per `asal_pelanggan` setelah nama kota diseragamkan.
- **Status: Belum bisa dijawab.** 0 dari 40 baris memiliki asal pelanggan karena nota tidak mencantumkannya. Asal **tidak diisi berdasarkan lokasi toko atau tebakan**.
- **Yang dibutuhkan:** mitra mencatat kota/kabupaten pelanggan (tanpa nama dan nomor telepon). Kode analisisnya sudah diuji pada data simulasi.
