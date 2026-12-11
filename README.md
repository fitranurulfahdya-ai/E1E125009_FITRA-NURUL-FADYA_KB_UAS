# Klasifikasi Tingkat Kekeruhan Sungai Sekitar Tambang Nikel Konawe Utara dan Peringatan Warga

**AdaBoost, ANN, Forward Chaining, dan Certainty Factor**

Proyek Final (UAS) mata kuliah Kecerdasan Buatan (EEA63032), Universitas Halu Oleo.
Penulis: Fitra Nurul Fadya (E1E125009)

## Ringkasan

Sistem ini mengklasifikasikan tingkat kekeruhan air sungai (Rendah, Sedang, Tinggi) dari parameter kualitas air, lalu menggabungkan hasilnya dengan mesin aturan (forward chaining + certainty factor) untuk menghasilkan status peringatan bagi warga: **Aman, Waspada, atau Bahaya**, lengkap dengan jejak aturan yang menyala dan saran tindakan.

Latar masalah: aktivitas tambang nikel di Konawe Utara berpotensi meningkatkan padatan tersuspensi (TSS) dan kekeruhan air sungai yang dipakai warga.

## Lima komponen sistem

| No | Komponen | Isi di proyek ini |
|---|---|---|
| 1 | Analisis masalah | Kekeruhan sungai di sekitar tambang nikel Konawe Utara, pengguna: warga dan petugas pemantau |
| 2 | Model machine learning | AdaBoost dan ANN (MLP), validasi silang 5-fold, confusion matrix, presisi, recall, F1 |
| 3 | Komponen AI klasik | 18 aturan IF-THEN, forward chaining, certainty factor, terhubung ke keluaran model |
| 4 | Etika dan keberlanjutan | Analisis bias, privasi data, risiko salah prediksi, dan kaitan dengan SDGs (di draft paper) |
| 5 | Aplikasi sederhana | Antarmuka Gradio di notebook |

## Isi repositori

```
README.md                        dokumen ini
PERNYATAAN_AI.md                 pernyataan penggunaan AI
UAS_KB_Kekeruhan_Sungai.ipynb    notebook utama (Google Colab)
data_bersih.csv                  data hasil pembersihan (data latih dan uji)
data_lokal_konawe_utara.xlsx     34 pengukuran sungai Konawe Utara 2023 (DLH Sultra)
hasil/                           tabel_evaluasi.csv, tabel_cv.csv, log_pembersihan.csv,
                                 confusion_matrix.png, fitur_adaboost.png
```

## Data

### 1. Data utama (pelatihan dan pengujian)

- **Sumber:** *RAW Water Quality Data*, program State Water Quality Assessment and Monitoring Project (SWAMP), NSW Department of Climate Change, Energy, the Environment and Water. Pengukuran dilakukan oleh WaterNSW.
- **Portal:** SEED NSW, https://datasets.seed.nsw.gov.au (halaman "RAW Water Quality Data"). Diunduh 29 November 2026.
- **Lisensi:** Creative Commons Attribution 3.0 Australia (sesuai katalog data.gov.au). Dokumen kualitas data dari penyedia berstatus draf.
- **Berkas:** `nsw-2007-2025-wq-swamp-data-qaqc-basic-1.xlsx`, lembar `2007_2025`.
- **Ukuran mentah:** 236.294 baris, 141 stasiun, periode 2007 sampai 2025.
- Berkas mentah tidak diunggah ke repositori. Unduh dari portal di atas, atau dari folder Drive proyek:https://docs.google.com/spreadsheets/d/1WHtaioKSCgoz2jrjEsm_AXWASexkZRCL/edit?usp=sharing&ouid=113528823621837204669&rtpof=true&sd=true
- Data bersifat publik dan tidak memuat data pribadi.

**Catatan penting:** data berasal dari sungai di New South Wales, Australia, bukan dari Sulawesi Tenggara. Data dipakai sebagai data pengganti (proxy) untuk melatih dan menguji metode, karena data kekeruhan sungai Konawe Utara yang terbuka belum tersedia.

### 2. Data lokal Konawe Utara (bukan data latih)

- **Sumber:** Dinas Lingkungan Hidup Provinsi Sulawesi Tenggara (2024), *DIKPLHD Provinsi Sulawesi Tenggara Tahun 2024*, bagian 2.2.3.2.1 "Laporan Hasil Uji Air Sungai di Sulawesi Tenggara Tahun 2023" (halaman PDF 145-231).
- **Isi:** 34 baris Kabupaten Konawe Utara (Sungai Lalindu, Lasolo, Oheo Hulu, Andowia Hilir), diambil Juli sampai November 2023. Parameter: suhu, pH, TDS, TSS, DO, BOD, COD. TSS berkisar 10 sampai 32 mg/L.
- **Keterbatasan:** tidak memuat kekeruhan; koordinat tidak disertakan karena format pada dokumen asli rusak; COD baris 237 dan 238 dikosongkan karena formatnya ambigu.
- - **Peran:** disimpan sebagai konteks dan bahan pembahasan. Data ini tidak dipakai untuk melatih model, tidak dipakai menghitung akurasi, dan belum dijalankan melalui sistem, karena tidak memuat kekeruhan dan seluruh nilai TSS-nya rendah (10 sampai 32 mg/L).
## Pembersihan data

Setiap langkah tercatat di `hasil/log_pembersihan.csv`.

| Langkah | Jumlah baris |
|---|---|
| Data mentah | 236.294 |
| Buang `ResultValue` kosong atau tidak terbaca | 236.260 |
| Pilih 6 parameter relevan | 148.251 |
| Rata-rata baris kembar (stasiun, tanggal, jam, parameter sama; 115 baris kembar) | 147.627 |
| Pivot ke format lebar (stasiun x tanggal), lalu buang baris tanpa turbidity, TSS, atau pH, dan pH di luar 4 sampai 10 | 24.160 |

Penanganan lain:
- Nilai tersensor seperti `<5` diganti setengah batas deteksi.
- Kolom `Unnamed` yang kosong total dibuang.
- Nilai DO, EC, dan suhu yang kosong diisi median (rincian ada di sel pembersihan notebook), sehingga sebagian nilai pada fitur tersebut adalah hasil imputasi.
- Satuan DO yang dipakai: mg/L.

## Pelabelan dan fitur

- Label dibuat dari `turbidity` (NTU): **Rendah** ≤ 25, **Sedang** 25 sampai 100, **Tinggi** > 100. Ambang ini adalah asumsi desain, bukan baku mutu resmi (baku mutu sungai PP 22/2021 tidak memuat batas kekeruhan).
- Fitur model: `tss`, `ph`, `temp`, `ec` (konduktivitas), `do`. `turbidity` **tidak** dipakai sebagai fitur untuk mencegah kebocoran data (data leakage).
- Pembagian data dan validasi silang dilakukan **per stasiun** (`StratifiedGroupKFold`), sehingga stasiun di data uji tidak muncul di data latih.

## Hasil

<!-- perbarui angka di bawah dari hasil/tabel_cv.csv dan hasil/tabel_evaluasi.csv setelah notebook dijalankan ulang -->

Validasi silang 5-fold pada data latih:

| Model | Akurasi | F1 macro |
|---|---|---|
| AdaBoost | 0,834 ± 0,017 | 0,771 ± 0,024 |
| ANN (MLP) | 0,838 ± 0,022 | 0,778 ± 0,030 |

Data uji (29 stasiun yang tidak dipakai saat pelatihan):

| Model | Akurasi | Presisi macro | Recall macro | F1 macro |
|---|---|---|---|---|
| AdaBoost | 0,776 | 0,754 | 0,757 | 0,754 |
| ANN (MLP) | 0,796 | 0,783 | 0,767 | 0,774 |

Kedua model berkinerja setara. Kelas Sedang paling sulit diprediksi. Confusion matrix ada di `hasil/confusion_matrix.png`.

## Forward chaining dan certainty factor

- 18 aturan IF-THEN, misalnya TSS tinggi + model memprediksi Tinggi → sungai sangat keruh → status Bahaya.
- Fakta berasal dari pengukuran (TSS, pH, DO) dan probabilitas keluaran ANN. Probabilitas ANN dipakai karena probabilitas AdaBoost hampir datar.
- Kepercayaan digabung dengan rumus CF paralel: `CF = CF1 + CF2 × (1 − CF1)`.
- Status akhir diambil dengan prioritas Bahaya, lalu Waspada, lalu Aman.
- Nilai CF pada aturan adalah asumsi dan belum divalidasi dengan pakar lapangan.

## Cara menjalankan

1. Buka `UAS_KB_Kekeruhan_Sungai.ipynb` di Google Colab.
2. Pilih **Runtime → Run all**.
3. Saat diminta, unggah berkas `nsw-2007-2025-wq-swamp-data-qaqc-basic-1.xlsx`.
4. Sel terakhir menghasilkan berkas hasil, dan sel Gradio menampilkan aplikasi.

**Demo aplikasi:** dijalankan langsung di Colab (sel Gradio). Tautan publik Gradio hanya hidup sementara selama sesi Colab aktif, sehingga demo dijalankan ulang saat presentasi.

## Keterbatasan

- Data utama dari Australia, bukan dari lokasi studi di Konawe Utara. Kinerja model di Konawe Utara belum divalidasi dengan pengukuran kekeruhan lapangan.
- Data lokal Konawe Utara hanya 34 baris, tanpa kekeruhan, dan seluruh TSS rendah, sehingga tidak dapat dipakai menghitung akurasi.
- Ambang kekeruhan 25 dan 100 NTU serta nilai CF aturan adalah asumsi.
- Sebagian nilai DO, EC, dan suhu pada data bersih hasil imputasi median.
- Data tidak memuat curah hujan, padahal hujan memengaruhi TSS di sekitar tambang.
- Sebagian kasus Tinggi masih diberi status Waspada atau Aman. Kesalahan ini perlu dimitigasi, misalnya dengan ambang yang konservatif dan verifikasi lapangan.
- Data lokal Konawe Utara belum dijalankan melalui model dan aturan, sehingga kinerja sistem pada data lokal belum diuji.
- Sebagian nilai suhu pada data bersih berada di luar rentang wajar (57 baris di atas 45 °C) dan belum dibuang.

## Pernyataan penggunaan AI

Lihat [PERNYATAAN_AI.md](PERNYATAAN_AI.md).
