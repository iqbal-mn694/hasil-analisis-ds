# Hasil Analisis Data — Galeri Batik Tasik Deden

Analisis dibagi menjadi dua bagian yaitu:
- **Bagian A — data asli:** 40 baris barang dari 7 foto nota (5 nota). Sumber: `data/cleaned/pesanan_asli_bersih_dengan_flag.csv`.
- **Bagian B — data dummy:** 5.555 baris transaksi buatan program, 36 bulan. Sumber: `data/dummy/pesanan_dummy_transaksi_36_bulan.csv`. **Bukan data transaksi Deden Batik.**

Proses analisis dan grafik terdapat di `notebooks/03_eda_handoff.ipynb`. Jawaban per pertanyaan bisnis ada di `docs/02_pertanyaan_bisnis.md`.

---

# Bagian A — Data asli (sampel 7 foto nota)

## A1. Gambaran data

| Indikator | Nilai |
|---|---|
| Foto sumber | 7 |
| Nota | 5 |
| Baris barang | 40 |
| Varian barang | 39 |
| Kelompok motif (tanpa sampel & belum terklasifikasi) | 13 |
| Total jumlah barang | 1.196 pt |
| Total nilai barang | Rp81.275.000 |
| Bulan bertanggal | 2026-06 |
| Baris tanpa tanggal | 1 baris (6 pt) |
| Baris perlu verifikasi | 4 (R026, R029, R033, R037) |
| Baris dengan asal pelanggan | 0 |

## A2. Jumlah barang yang dipesan

Total sampel **1.196 pt** dengan nilai barang **Rp81.275.000**. Sebanyak 1.190 pt bertanggal 2026-06; 6 pt (nota N03) tidak dimasukkan ke bulan mana pun karena tanggalnya tertutup pada foto. Nilai barang dihitung dari `jumlah × harga`, sehingga uang muka (DP) tidak ikut dijumlahkan.

## A3. Peringkat varian barang (10 teratas)

![Varian teratas](../charts/01_barang_teratas_sampel.png)

| Peringkat | Varian | Kelompok motif | Jumlah (pt) | Nilai barang | Nota |
|---|---|---|---|---|---|
| 1 | Ondel Biru Muda Gold | Ondel | 100 | Rp6.500.000 | N01 |
| 1 | Ondel Merah Gold | Ondel | 100 | Rp6.500.000 | N01 |
| 1 | Ondel Oren Gold | Ondel | 100 | Rp6.500.000 | N01 |
| 1 | Sasiko Kotak Titik Biru | Sasiko | 100 | Rp6.000.000 | N01 |
| 5 | Bintik Hitam Gold | Bintik | 60 | Rp3.900.000 | N01 |
| 5 | Melati Kotak Biru Pink | Melati | 60 | Rp3.900.000 | N01 |
| 5 | Ondel Biru Pink | Ondel | 60 | Rp3.900.000 | N01 |
| 8 | Garis Biasa Ungu | Garis | 50 | Rp3.000.000 | N01 |
| 8 | Sasiko Titik Kotak Hijau | Sasiko | 50 | Rp3.000.000 | N01 |
| 8 | Truntum Kotak Ungu | Truntum | 50 | Rp3.000.000 | N01 |

**Penjelasan:** varian = nama barang lengkap dengan warna, misalnya "Ondel Merah Gold" dan "Ondel Oren Gold" dihitung terpisah. Peringkat memakai metode `min`, sehingga varian dengan jumlah sama mendapat peringkat yang sama. Batas 10 besar (50 pt) tidak memotong varian yang jumlahnya sama (varian ke-11 = 48 pt). Keempat varian peringkat 1 berasal dari satu nota grosir.

## A4. Peringkat kelompok motif

![Kelompok motif](../charts/03_kelompok_motif_sampel.png)

| Peringkat | Kelompok motif | Varian | Baris | Jumlah (pt) | Porsi | Nilai barang |
|---|---|---|---|---|---|---|
| 1 | Ondel | 4 | 4 | 360 | 30,1% | Rp23.400.000 |
| 2 | Garis | 9 | 10 | 210 | 17,6% | Rp13.100.000 |
| 3 | Sasiko | 3 | 3 | 160 | 13,4% | Rp9.600.000 |
| 4 | Truntum | 3 | 3 | 90 | 7,5% | Rp5.500.000 |
| 5 | Melati | 2 | 2 | 80 | 6,7% | Rp5.100.000 |
| 6 | Bintik | 1 | 1 | 60 | 5,0% | Rp3.900.000 |
| 7 | Batu | 3 | 3 | 58 | 4,8% | Rp9.835.000 |
| — | Sampel (bukan motif) | 2 | 2 | 50 | 4,2% | Rp3.010.000 |
| — | Belum Terklasifikasi | 3 | 3 | 36 | 3,0% | Rp2.160.000 |
| 8 | Bilik | 1 | 1 | 20 | 1,7% | Rp1.300.000 |
| 8 | Pagar | 2 | 2 | 20 | 1,7% | Rp1.200.000 |
| 8 | Siku | 2 | 2 | 20 | 1,7% | Rp1.200.000 |
| 11 | Kotak | 2 | 2 | 12 | 1,0% | Rp770.000 |
| 12 | Jumputan | 1 | 1 | 10 | 0,8% | Rp600.000 |
| 12 | Kawung | 1 | 1 | 10 | 0,8% | Rp600.000 |

**Penjelasan:** kelompok motif ditentukan dengan aturan kata pertama nama barang (`KAMUS_KELOMPOK_MOTIF` di `scripts/proses_nota.py`). Ondel berada di posisi teratas (360 pt, 4 varian), diikuti Garis (210 pt yang tersebar di 9 varian). Urutan kelompok berbeda dengan urutan varian karena kelompok dapat terdiri atas banyak varian kecil. "Sampel (bukan motif)" dan "Belum Terklasifikasi" tidak diberi peringkat. Kelompok "Batu" berisi barang dengan harga Rp85.000–Rp625.000/pt sehingga pengelompokannya perlu dikonfirmasi mitra.

## A5. Distribusi jumlah pesanan

![Distribusi jumlah per baris](../charts/04_distribusi_jumlah_per_baris_sampel.png)

Statistik jumlah potong per baris barang (pt): minimum **2**, kuartil 1 **10**, median **20**, rata-rata **29,9**, kuartil 3 **48,5**, maksimum **100**.

| Kelas jumlah per baris | Baris | Jumlah (pt) | Porsi baris | Porsi potong |
|---|---|---|---|---|
| 1–9 pt | 6 | 35 | 15,0% | 2,9% |
| 10–29 pt | 22 | 338 | 55,0% | 28,3% |
| 30–59 pt | 5 | 243 | 12,5% | 20,3% |
| 60–100 pt | 7 | 580 | 17,5% | 48,5% |

**Penjelasan:** sebagian besar baris berukuran kecil-menengah, tetapi 7 baris terbesar (60–100 pt) menyumbang **48,5%** dari seluruh potong. Rata-rata (29,9 pt) lebih tinggi dari median (20 pt) karena tertarik oleh baris grosir besar. Dari sisi motif, tiga kelompok teratas menyumbang 61,0% potong.

## A6. Kontribusi per nota

![Nilai barang per nota](../charts/02_nilai_barang_per_nota.png)

| Nota | Tanggal | Baris | Jumlah (pt) | Nilai barang | Porsi nilai |
|---|---|---|---|---|---|
| N01 | 2026-06-08 | 27 | 1.032 | Rp65.080.000 | 80,1% |
| N02 | 2026-06-10 | 1 | 7 | Rp4.375.000 | 5,4% |
| N03 | tidak terbaca | 1 | 6 | Rp510.000 | 0,6% |
| N04 | 2026-06-12 | 1 | 45 | Rp4.950.000 | 6,1% |
| N05 | 2026-06-10 | 10 | 106 | Rp6.360.000 | 7,8% |

**Penjelasan:** nota N01 menyumbang 80,1% nilai barang. Karena satu nota mendominasi, hasil peringkat motif pada sampel ini terutama mencerminkan isi satu pesanan grosir.

## A7. Pertanyaan yang belum dapat dijawab dengan data asli

| Pertanyaan | Alasan | Data yang dibutuhkan |
|---|---|---|
| Tren bulanan (Q4) | Hanya 1 bulan bertanggal (2026-06) | Arsip pesanan beberapa bulan berurutan |
| Asal pelanggan (Q5) | 0 dari 40 baris memiliki asal pelanggan | Kota/kabupaten pelanggan, tanpa identitas pribadi |

---

# Bagian B — Data dummy

## B1. Gambaran dan pembagian data

5.555 baris item dalam 2.795 nota simulasi, 12 kelompok motif, periode 2023-07 s.d. 2026-06. Pembagian data mengikuti urutan waktu:

| Split | Bulan | Awal | Akhir | Jumlah (pt) |
|---|---|---|---|---|
| train | 24 | 2023-07 | 2025-06 | 52.433 |
| validation | 6 | 2025-07 | 2025-12 | 15.593 |
| test | 6 | 2026-01 | 2026-06 | 16.259 |

## B2. Tren bulanan (simulasi)

![Tren dummy](../charts/05_dummy_tren_bulanan_SIMULASI.png)

Rata-rata 12 bulan pertama 2.053 pt/bulan, 12 bulan terakhir 2.654 pt/bulan (naik 29,3%). Bulan tertinggi 2026-03 (3.292 pt), terendah 2024-02 (1.572 pt). Rata-rata per bulan kalender tertinggi pada Maret.

**Penjelasan:** pola ini **sesuai parameter yang dimasukkan ke generator** (tren naik, efek Ramadan, Oktober, dan Desember), sehingga hanya membuktikan bahwa kode tren dapat mendeteksi pola, bukan bahwa pola tersebut terjadi di Deden Batik.

## B3. Asal pelanggan (simulasi)

![Asal pelanggan dummy](../charts/06_dummy_asal_pelanggan_SIMULASI.png)

| Asal pelanggan (sintetis) | Jumlah (pt) | Nota | Porsi |
|---|---|---|---|
| Tasikmalaya | 22.953 | 750 | 27,2% |
| Bandung | 14.775 | 494 | 17,5% |
| Jakarta | 11.313 | 401 | 13,4% |
| Garut | 7.054 | 233 | 8,4% |
| Lainnya | 5.966 | 180 | 7,1% |



## B4. Kelompok motif teratas pada periode train (untuk dataset AI)

| Kelompok motif (periode train) | Jumlah (pt) | Porsi |
|---|---|---|
| Sasiko | 8.852 | 16,9% |
| Kawung | 6.634 | 12,7% |
| Truntum | 5.886 | 11,2% |
| Garis | 5.686 | 10,8% |
| Ondel | 4.035 | 7,7% |

Lima kelompok ini menjadi kategori top-5 di `data/processed/dummy/dataset_ai_bulanan_top5_lainnya_total.csv`. Top-5 dipilih **hanya dari periode train** agar tidak terjadi kebocoran informasi dari periode validation/test.

---

## Keterbatasan analisis

- Data asli adalah sampel 5 nota; belum dipastikan mewakili seluruh pesanan Juni 2026, apalagi sepanjang tahun.
- Satu nota menyumbang 80,1% nilai barang, sehingga peringkat motif sangat dipengaruhi satu pelanggan grosir.
- 4 baris masih menunggu konfirmasi ejaan/tanggal; kelompok motif memakai aturan kata pertama yang belum dikonfirmasi mitra.
- Tren dan asal pelanggan belum dapat dianalisis dari data asli. Hasil data simulasi tidak dapat menggantikannya.
