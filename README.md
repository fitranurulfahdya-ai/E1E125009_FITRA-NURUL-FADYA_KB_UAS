# Klasifikasi Tingkat Kekeruhan Sungai Sekitar Tambang Nikel Konawe Utara dan Peringatan Warga

**AdaBoost, ANN, Forward Chaining, dan Certainty Factor**

Proyek Final (UAS) mata kuliah Kecerdasan Buatan (EEA63032), Universitas Halu Oleo.
Penulis: Fitra Nurul Fadya (E1E125009)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fitranurulfahdya-ai/E1E125009_FITRA-NURUL-FADYA_KB_UAS/blob/main/E1E125009_FITRA_NURUL_FADYA_KB_UAS.ipynb)

## Ringkasan

Sistem ini mengklasifikasikan tingkat kekeruhan air sungai (**Rendah, Sedang, Tinggi**) dari parameter kualitas air, lalu menggabungkan hasilnya dengan mesin aturan (forward chaining + certainty factor) untuk menghasilkan status peringatan bagi warga: **Aman, Waspada, atau Bahaya**, lengkap dengan jejak aturan yang menyala dan saran tindakan.

Latar masalah: aktivitas tambang nikel di Konawe Utara berpotensi meningkatkan padatan tersuspensi (TSS) dan kekeruhan air sungai yang dimanfaatkan warga.

## Lima komponen sistem

| No | Komponen | Isi di proyek ini |
|---|---|---|
| 1 | Analisis masalah | Kekeruhan sungai di sekitar tambang nikel Konawe Utara; pengguna: warga dan petugas pemantau |
| 2 | Model machine learning | AdaBoost dan ANN (MLP), validasi silang 5-fold, confusion matrix, presisi, recall, F1 |
| 3 | Komponen AI klasik | 18 aturan IF-THEN, forward chaining, certainty factor, terhubung ke keluaran model |
| 4 | Etika dan keberlanjutan | Analisis bias, privasi data, risiko salah prediksi, dan kaitan dengan SDGs (di draft paper) |
| 5 | Aplikasi sederhana | Antarmuka Gradio di notebook |

## Isi repositori

```
README.md                                  dokumen ini
PERNYATAAN_AI.md                           pernyataan penggunaan AI
E1E125009_FITRA_NURUL_FADYA_KB_UAS.ipynb   notebook utama (Google Colab)
data_bersih.csv                            data hasil pembersihan
hasil/
  tabel_evaluasi.csv                       evaluasi pada data uji
  tabel_cv.csv                             hasil validasi silang 5-fold
  log_pembersihan.csv                      jejak jumlah baris tiap langkah pembersihan
  confusion_matrix.png                     confusion matrix AdaBoost dan ANN
  fitur_adaboost.png                       tingkat kepentingan fitur AdaBoost
  model_adaboost_ann.joblib                model terlatih
  konfigurasi.json                         fitur, ambang label, dan seed
```

## Data

### 1. Data utama (pelatihan dan pengujian)

- **Sumber:** *RAW Water Quality Data*, program State Water Quality Assessment and Monitoring Project (SWAMP), NSW Department of Climate Change, Energy, the Environment and Water. Pengukuran dilakukan oleh WaterNSW.
- **Portal:** SEED NSW, [https://datasets.seed.nsw.gov.au](https://datasets.seed.nsw.gov.au) (halaman "RAW Water Quality Data"). Diunduh 29 November 2026.
- **Lisensi:** Creative Commons Attribution 3.0 Australia (sesuai katalog data.gov.au). Dokumen kualitas data dari penyedia berstatus draf.
- **Berkas:** `nsw-2007-2025-wq-swamp-data-qaqc-basic-1.xlsx`, lembar `2007_2025`.
- **Ukuran mentah:** 236.294 baris, 141 stasiun, periode 2007 sampai 2025.
- Berkas mentah tidak diunggah ke repositori. Unduh dari portal di atas, atau dari folder Drive proyek: [https://docs.google.com/spreadsheets/d/1WHtaioKSCgoz2jrjEsm_AXWASexkZRCL/edit?usp=sharing&ouid=113528823621837204669&rtpof=true&sd=true](https://docs.google.com/spreadsheets/d/1WHtaioKSCgoz2jrjEsm_AXWASexkZRCL/edit?usp=sharing&ouid=113528823621837204669&rtpof=true&sd=true)
- Data bersifat publik dan tidak memuat data pribadi.

**Catatan penting:** data berasal dari sungai di New South Wales, Australia, bukan dari Sulawesi Tenggara. Data dipakai sebagai data pengganti (proxy) untuk melatih dan menguji metode, karena data kekeruhan sungai Konawe Utara yang terbuka belum tersedia.

### 2. Data lokal Konawe Utara (bukan data latih)

- **Sumber:** Dinas Lingkungan Hidup Provinsi Sulawesi Tenggara (2024), *DIKPLHD Provinsi Sulawesi Tenggara Tahun 2024*, bagian 2.2.3.2.1 "Laporan Hasil Uji Air Sungai di Sulawesi Tenggara Tahun 2023" (halaman PDF 145-231).
- **Isi:** 34 baris Kabupaten Konawe Utara (Sungai Lalindu, Lasolo, Oheo Hulu, Andowia Hilir), diambil Juli sampai November 2023. Parameter: suhu, pH, TDS, TSS, DO, BOD, COD. TSS berkisar 10 sampai 32 mg/L.
- **Keterbatasan:** tidak memuat kekeruhan; koordinat tidak disertakan karena format pada dokumen asli rusak; COD baris 237 dan 238 dikosongkan karena formatnya ambigu.
- **Peran:** disimpan sebagai konteks dan bahan pembahasan. Data ini tidak dipakai untuk melatih model, tidak dipakai menghitung akurasi, dan belum dijalankan melalui sistem, karena tidak memuat kekeruhan dan seluruh nilai TSS-nya rendah (10 sampai 32 mg/L).

## Pembersihan data

Setiap langkah tercatat di `hasil/log_pembersihan.csv`.

| Langkah | Jumlah baris |
|---|---|
| Data mentah | 236.294 |
| Buang `ResultValue` kosong atau tidak terbaca | 236.260 |
| Pilih 6 parameter relevan | 148.251 |
| Rata-rata baris kembar (stasiun, tanggal, jam, parameter sama; 115 baris kembar) | 147.627 |
| Pivot ke format lebar (stasiun x tanggal) | 28.355 |
| Buang baris tanpa turbidity, TSS, atau pH, dan pH di luar 4 sampai 10 | 24.160 |

Penanganan lain:
- Nilai tersensor seperti `<5` diganti setengah batas deteksi.
- Kolom `Unnamed` yang kosong total dibuang.
- Nilai mustahil secara fisik (suhu di luar 0 sampai 40 °C: 65 nilai; DO di atas 20 mg/L: 2 nilai) dikosongkan lalu diisi median per stasiun.
- Satuan DO yang dipakai: mg/L.

## Pelabelan dan fitur

- Label dibuat dari `turbidity` (NTU): **Rendah** ≤ 25, **Sedang** 25 sampai 100, **Tinggi** > 100. Ambang ini adalah asumsi desain, bukan baku mutu resmi.
- Fitur model: `tss`, `ph`, `temp`, `ec` (konduktivitas), `do`. `turbidity` **tidak** dipakai sebagai fitur untuk mencegah kebocoran data (data leakage).
- Pembagian data dan validasi silang dilakukan **per stasiun** (`StratifiedGroupKFold`): 112 stasiun latih dan 29 stasiun uji, tanpa irisan.

## Hasil

Angka di bawah diambil dari sel "RINGKASAN ANGKA UNTUK README DAN PAPER" pada run Colab terakhir.

Validasi silang 5-fold pada data latih (rata-rata ± simpangan baku):

| Model | Akurasi | Presisi macro | Recall macro | F1 macro |
|---|---|---|---|---|
| AdaBoost | 0,832 ± 0,022 | 0,780 ± 0,041 | 0,763 ± 0,013 | 0,769 ± 0,028 |
| ANN (MLP) | 0,839 ± 0,020 | 0,789 ± 0,042 | 0,775 ± 0,014 | 0,779 ± 0,028 |

Data uji (stasiun yang tidak dipakai saat pelatihan, 5.050 baris):

| Model | Akurasi | Presisi macro | Recall macro | F1 macro |
|---|---|---|---|---|
| AdaBoost | 0,780 | 0,760 | 0,760 | 0,758 |
| ANN (MLP) | 0,791 | 0,783 | 0,761 | 0,770 |

Sistem lengkap (model + aturan) pada data uji:
- Kesesuaian status sistem dengan kelas asli: 0,776 (3.920 dari 5.050 baris)
- Kelas Tinggi yang keliru diberi status Aman: 16 dari 697 (2,3%)

Confusion matrix ada di `hasil/confusion_matrix.png`. Kedua model berkinerja setara. Kelas Rendah paling mudah diprediksi (F1 sekitar 0,85), sedangkan kelas Sedang dan Tinggi lebih sulit; F1 kelas Tinggi paling rendah (0,697 untuk AdaBoost dan 0,711 untuk ANN).

## Forward chaining dan certainty factor

- 18 aturan IF-THEN. Contoh: TSS tinggi + model memprediksi Tinggi → sungai sangat keruh → status Bahaya.
- Fakta berasal dari pengukuran (TSS, pH, DO) dan probabilitas keluaran ANN. Probabilitas ANN dipakai karena probabilitas AdaBoost hampir datar.
- Kepercayaan digabung dengan rumus CF paralel: `CF = CF1 + CF2 × (1 − CF1)`.
- Status akhir diambil dengan prioritas Bahaya, lalu Waspada, lalu Aman.
- Ambang TSS (50 mg/L), DO (4 mg/L), dan pH (6 sampai 9) mengacu pada baku mutu air sungai (PP No. 22 Tahun 2021), sebagaimana dipakai Abriansyah (2022). Ambang TSS 100 mg/L dan seluruh nilai CF adalah asumsi desain yang belum divalidasi dengan pakar.

## Cara menjalankan

1. Buka notebook lewat tombol **Open In Colab** di atas.
2. Pilih **Runtime → Run all**.
3. Saat diminta, unggah berkas `nsw-2007-2025-wq-swamp-data-qaqc-basic-1.xlsx`.
4. Sel Gradio menampilkan aplikasi, dan sel terakhir mengunduh `paket_github.zip` berisi semua hasil.

Demo aplikasi: https://sungai-keruh-konawe-utara.streamlit.app/

## Keterbatasan

- Data dari Australia, bukan dari lokasi studi di Konawe Utara.
- Ambang kekeruhan 25 dan 100 NTU, ambang TSS 100 mg/L, dan nilai CF aturan adalah asumsi.
- Data tidak memuat curah hujan, padahal hujan memengaruhi TSS di sekitar tambang.
- Sebagian kasus Tinggi masih diberi status Waspada atau Aman. Kesalahan ini perlu dimitigasi, misalnya dengan ambang yang konservatif dan verifikasi lapangan.

## Pernyataan penggunaan AI

Lihat [PERNYATAAN_AI.md](PERNYATAAN_AI.md).
