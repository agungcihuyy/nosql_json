## NoSQL dan Dokumen JSON: Menyimpan Data Semi-Terstruktur

### 1. Data Diri

| Keterangan | Identitas |
|---|---|
| Nama | I Gusti Lanang Agung Wahyu Pandu Rangga |
| NIM | 2501010026 |
| Program Studi | Informatika |
| Perguruan Tinggi | INSTIKI |
| Kelas | E |
| Mata Kuliah | Data Acquisition and Management |

### 2. Deskripsi Proyek

Proyek ini dibuat untuk memenuhi tugas Pertemuan 12
mata kuliah Data Acquisition and Management.

Proyek berfokus pada pengelolaan data semi-terstruktur berformat JSON
menggunakan Python (tanpa server MongoDB) pada studi kasus destinasi
wisata di Bali.

Kegiatan yang dilakukan meliputi:
1. Perbandingan SQL vs NoSQL serta model *embedding* dan *referencing*.
2. Operasi CRUD, validasi dokumen, agregasi dengan `pandas`, dan konversi XML ke JSON.
3. Penggabungan data SQLite dan JSON dalam arsitektur hibrida.

### 3. Sumber Data

**A. Dokumen JSON Utama (`data/raw/destinasi.json`)**

- Nama: Koleksi Destinasi Wisata Bali
- Sumber: Data contoh fiktif praktikum Pertemuan 12
- Data: Profil destinasi, fasilitas, metadata foto, dan ulasan pengunjung.

**B. Dokumen XML Pembanding (`data/raw/destinasi_contoh.xml`)**

- Nama: Contoh XML Tanah Lot
- Sumber: Data contoh praktikum Pertemuan 12
- Data: Data semi-terstruktur XML untuk latihan konversi ke JSON.

**C. Basis Data SQLite (`data/final/kunjungan_wisata.db`)**

- Nama: Basis Data Kunjungan Wisata
- Sumber: Hasil Pertemuan 11 (`11_sqlite.ipynb`)
- Data: Data transaksi harian dan pendapatan untuk integrasi hibrida SQL + JSON.

### 4. Struktur Folder

```text
nosql_json/
│
├── data/
│   ├── final/
│   │   └── kunjungan_wisata.db
│   ├── interim/
│   │   ├── destinasi_kerja.json
│   │   ├── destinasi_ref.json
│   │   └── ulasan_ref.json
│   ├── processed/
│   └── raw/
│       ├── destinasi.json
│       └── destinasi_contoh.xml
│
├── docs/
│   ├── ringkasan_hibrida.csv
│   └── ringkasan_rating_destinasi.csv
│
├── logs/
├── notebooks/
│   └── 12_nosql_json.ipynb
├── reports/
│   └── figures/
├── src/
└── README.md
```
