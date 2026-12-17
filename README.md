# Peringatan Dini Kekeruhan Sungai Sekitar Tambang Nikel Konawe Utara

**Klasifikasi tingkat kekeruhan (AdaBoost dan ANN) + peringatan warga (Forward Chaining dan Certainty Factor)**

Proyek Final (UAS) mata kuliah Kecerdasan Buatan (EEA63032), Universitas Halu Oleo.
Penulis: Fitra Nurul Fadya (E1E125009)

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://sungai-keruh-konawe-utara.streamlit.app)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fitranurulfahdya-ai/E1E125009_FITRA-NURUL-FADYA_KB_UAS/blob/main/E1E125009_FITRA_NURUL_FADYA_KB_UAS.ipynb)

**Aplikasi web (dapat dicoba langsung):** [https://sungai-keruh-konawe-utara.streamlit.app](https://sungai-keruh-konawe-utara.streamlit.app)

## Ringkasan

Sistem ini bekerja dalam tiga langkah: **menebak** (AdaBoost dan ANN mengklasifikasikan kekeruhan menjadi Rendah, Sedang, Tinggi), **menjelaskan** (forward chaining dan certainty factor memberi alasan), dan **memperingatkan** (status Aman, Waspada, atau Bahaya beserta saran untuk warga dan jejak aturan yang menyala).

Latar masalah: aktivitas tambang nikel di Konawe Utara berpotensi meningkatkan padatan tersuspensi (TSS) dan kekeruhan air sungai yang dimanfaatkan warga.

## Lima komponen sistem

| No | Komponen | Isi di proyek ini |
|---|---|---|
| 1 | Analisis masalah | Kekeruhan sungai di sekitar tambang nikel Konawe Utara; pengguna: warga dan petugas pemantau |
| 2 | Model machine learning | AdaBoost dan ANN (MLP), validasi silang 5-fold per stasiun, confusion matrix, presisi, recall, F1 |
| 3 | Komponen AI klasik | 18 aturan IF-THEN, forward chaining, certainty factor, terhubung ke probabilitas ANN (`engine.py`) |
| 4 | Etika dan keberlanjutan | Bias data, privasi (UU No. 27 Tahun 2022), risiko salah prediksi, SDG 6 (di draft paper) |
| 5 | Aplikasi | Aplikasi web Streamlit dengan tujuh halaman (`app.py`) |

## Aplikasi Streamlit

Aplikasi sudah diterbitkan dan dapat dibuka di https://sungai-keruh-konawe-utara.streamlit.app. Bila aplikasi tertidur karena lama tidak dipakai, klik tombol untuk membangunkannya dan tunggu beberapa saat.

| Halaman | Isi |
|---|---|
| Beranda | Ringkasan proyek, angka kunci, cara kerja, sebaran kelas |
| Cek Kualitas Air | Input pengukuran, contoh kasus, status peringatan, probabilitas ANN dan AdaBoost, nilai CF, jejak aturan |
| Analisis Massal | Unggah CSV atau Excel berisi banyak pengukuran, hasil berwarna, unduh hasil |
| Jelajah Data | Filter stasiun dan kelas, histogram, korelasi, tren waktu, tabel |
| Performa Model | Tabel evaluasi, validasi silang, kepentingan fitur, confusion matrix |
| Basis Pengetahuan | 18 aturan dalam bahasa manusia dan kalkulator CF |
| Tentang | Data, metode, dan keterbatasan |

Menjalankan di komputer sendiri:

```bash
pip install -r requirements.txt
streamlit run app.py
```

Menerbitkan di Streamlit Community Cloud: buka https://share.streamlit.io, masuk dengan akun GitHub, pilih repositori ini, branch `main`, berkas utama `app.py`. Pada *Advanced settings*, pilih versi Python yang sama dengan yang tercatat di `konfigurasi.json`. Berkas model `.joblib` hanya aman dibuka oleh versi scikit-learn yang sama, dan `requirements.txt` sudah mengunci versinya.

## Data

### 1. Data utama (pelatihan dan pengujian)

- **Sumber:** *RAW Water Quality Data*, program State Water Quality Assessment and Monitoring Project (SWAMP), NSW Department of Climate Change, Energy, the Environment and Water. Pengukuran dilakukan oleh WaterNSW.
- **Portal:** SEED NSW, [https://datasets.seed.nsw.gov.au](https://datasets.seed.nsw.gov.au) (halaman "RAW Water Quality Data"). Diunduh 29 November 2026.
- **Lisensi:** Creative Commons Attribution 3.0 Australia (sesuai katalog data.gov.au). Dokumen kualitas data dari penyedia berstatus draf.
- **Berkas:** `nsw-2007-2025-wq-swamp-data-qaqc-basic-1.xlsx`, lembar `2007_2025`.
- **Ukuran mentah:** 236.294 baris, 141 stasiun, periode 2007 sampai 2025.
- Berkas mentah tidak diunggah ke repositori (ukuran besar). Unduh dari portal di atas, atau dari berkas proyek: [https://docs.google.com/spreadsheets/d/1WHtaioKSCgoz2jrjEsm_AXWASexkZRCL/edit?usp=sharing&ouid=113528823621837204669&rtpof=true&sd=true](https://docs.google.com/spreadsheets/d/1WHtaioKSCgoz2jrjEsm_AXWASexkZRCL/edit?usp=sharing&ouid=113528823621837204669&rtpof=true&sd=true)
- Data bersifat publik dan tidak memuat data pribadi.

**Catatan penting:** data berasal dari sungai di New South Wales, Australia, bukan dari Sulawesi Tenggara. Data dipakai sebagai data pengganti (proxy) untuk melatih dan menguji metode, karena data kekeruhan sungai Konawe Utara yang terbuka belum tersedia.

### 2. Data lokal Konawe Utara (konteks, bukan data latih)

- **Sumber:** Dinas Lingkungan Hidup Provinsi Sulawesi Tenggara (2024), *DIKPLHD Provinsi Sulawesi Tenggara Tahun 2024*, bagian 2.2.3.2.1 "Laporan Hasil Uji Air Sungai di Sulawesi Tenggara Tahun 2023" (halaman PDF 145-231).
- **Isi:** 34 baris Kabupaten Konawe Utara (Sungai Lalindu, Lasolo, Oheo Hulu, Andowia Hilir), diambil Juli sampai November 2023. Parameter: suhu, pH, TDS, TSS, DO, BOD, COD. TSS berkisar 10 sampai 32 mg/L.
- **Keterbatasan:** tidak memuat kekeruhan; koordinat tidak disertakan karena format pada dokumen asli rusak; COD baris 237 dan 238 dikosongkan karena formatnya ambigu.
- **Peran:** disimpan sebagai konteks dan bahan pembahasan. Tidak dipakai untuk melatih model, menghitung akurasi, maupun dijalankan melalui sistem, karena tidak memuat kekeruhan dan seluruh nilai TSS-nya rendah.

## Pembersihan data

Jumlah baris pada tahap awal tercatat di `log_pembersihan.csv` (sampai penggabungan pengukuran ganda). Tahap pivot dan penyaringan akhir dicetak pada bagian 4 notebook.

| Langkah | Jumlah baris |
|---|---|
| Data mentah | 236.294 |
| Buang `ResultValue` kosong atau tidak terbaca | 236.260 |
| Pilih 6 parameter relevan | 148.251 |
| Rata-rata pengukuran ganda (stasiun, tanggal, parameter sama) | 147.627 |
| Pivot ke format lebar (stasiun x tanggal) | 28.355 |
| Buang baris tanpa turbidity, TSS, atau pH; pH di luar 4 sampai 10; turbidity ≤ 0 | 24.160 |

Penanganan lain:
- Nilai tersensor seperti `<5` diganti setengah batas deteksi.
- Kolom `Unnamed` yang kosong total dibuang.
- Nilai mustahil secara fisik (suhu di luar 0 sampai 40 °C: 65 nilai; DO di atas 20 mg/L: 2 nilai) dikosongkan lalu diisi median per stasiun (median keseluruhan bila stasiun tidak punya data).
- Satuan DO yang dipakai: mg/L.

## Pelabelan, fitur, dan pembagian data

- Label dibuat dari `turbidity` (NTU): **Rendah** ≤ 25, **Sedang** 25 sampai 100, **Tinggi** > 100. Jumlahnya 13.929, 6.902, dan 3.329 (57,7%, 28,6%, 13,8%). Ambang ini adalah asumsi desain, bukan baku mutu resmi.
- Fitur model: `tss`, `ph`, `temp`, `ec` (konduktivitas), `do`. `turbidity` **tidak** dipakai sebagai fitur untuk mencegah kebocoran data (data leakage).
- Pembagian data dan validasi silang dilakukan **per stasiun** (`StratifiedGroupKFold`, 5 lipatan, seed 42): 112 stasiun latih dan 29 stasiun uji (5.050 baris), tanpa irisan.

## Model

| | AdaBoost | ANN (MLP) |
|---|---|---|
| Praproses | StandardScaler | StandardScaler |
| Struktur | Pohon keputusan kedalaman 3, 200 estimator | Lapisan tersembunyi 32 dan 16 neuron, ReLU |
| Laju belajar / regularisasi | 0,5 | L2 (alpha) = 0,001 |
| Iterasi | 200 estimator | Maksimum 300 iterasi, tanpa penghentian dini |

Hiperparameter ditetapkan manual dan belum dioptimalkan.

## Hasil

Validasi silang 5-fold pada data latih (rata-rata ± simpangan baku):

| Model | Akurasi | Presisi macro | Recall macro | F1 macro |
|---|---|---|---|---|
| AdaBoost | 0,832 ± 0,022 | 0,780 ± 0,041 | 0,763 ± 0,013 | 0,769 ± 0,028 |
| ANN (MLP) | 0,839 ± 0,020 | 0,789 ± 0,042 | 0,775 ± 0,014 | 0,779 ± 0,028 |

Data uji (29 stasiun yang tidak dipakai saat pelatihan, 5.050 baris):

| Model | Akurasi | Presisi macro | Recall macro | F1 macro |
|---|---|---|---|---|
| AdaBoost | 0,780 | 0,760 | 0,760 | 0,758 |
| ANN (MLP) | 0,791 | 0,783 | 0,761 | 0,770 |

Kedua model berkinerja setara karena selisihnya lebih kecil daripada simpangan baku. F1 per kelas: Rendah sekitar 0,85, Sedang 0,725 (AdaBoost) dan 0,746 (ANN), Tinggi 0,697 dan 0,711.

Sistem lengkap (model + aturan) pada data uji:

| Kelas asli | Aman | Waspada | Bahaya | Belum pasti |
|---|---|---|---|---|
| Rendah | 1.952 | 259 | 7 | 18 |
| Sedang | 445 | 1.506 | 131 | 35 |
| Tinggi | 16 | 214 | 462 | 5 |

- Kesesuaian status dengan kelas asli (Rendah ke Aman, Sedang ke Waspada, Tinggi ke Bahaya): **0,776** (3.920 dari 5.050).
- Kesalahan paling berbahaya, kelas Tinggi yang diberi status Aman: **16 dari 697 (2,3%)**.
- Kesalahan paling sering, kelas Sedang yang diberi status Aman: 445 dari 2.117 (21,0%).

## Forward chaining dan certainty factor

- 18 aturan IF-THEN dalam `engine.py`. Contoh: TSS > 100 mg/L dan model memprediksi Tinggi → sungai sangat keruh → status Bahaya.
- Fakta berasal dari pengukuran (TSS, pH, DO) dan probabilitas keluaran ANN. Probabilitas ANN dipakai karena probabilitas AdaBoost hampir datar.
- Aturan dijalankan berulang sampai tidak ada aturan baru. Kepercayaan digabung dengan rumus CF paralel: `CF = CF1 + CF2 × (1 − CF1)`.
- Status akhir diambil dengan prioritas Bahaya, lalu Waspada, lalu Aman. Bila tidak ada aturan yang menyala, status "belum pasti" diperlakukan sebagai Waspada.
- Ambang TSS (50 mg/L), DO (4 mg/L), dan pH (6 sampai 9) mengacu pada baku mutu air sungai (PP No. 22 Tahun 2021), sebagaimana dipakai Abriansyah (2022). Ambang TSS 100 mg/L dan seluruh nilai CF adalah asumsi desain yang belum divalidasi dengan pakar.
- Karena banyak aturan saling tumpang tindih, nilai CF gabungan bisa mendekati 1. Nilai ini adalah ukuran keyakinan aturan, bukan peluang sebenarnya.

## Cara menjalankan notebook

1. Buka notebook lewat tombol **Open In Colab** di atas.
2. Pilih **Runtime → Run all**.
3. Saat diminta, unggah `nsw-2007-2025-wq-swamp-data-qaqc-basic-1.xlsx`.
4. Bagian 10 menulis `app.py`, bagian 11 menyimpan artefak ke folder `paket_github`, bagian 12 menjalankan aplikasi dengan tautan sementara (`trycloudflare.com`), dan bagian 13 berisi langkah penerbitan lewat GitHub dan Streamlit Community Cloud.

## Keterbatasan

- Data dari Australia, bukan dari lokasi studi di Konawe Utara.
- Ambang kekeruhan 25 dan 100 NTU, ambang TSS 100 mg/L, dan nilai CF aturan adalah asumsi.
- Data tidak memuat curah hujan atau debit, padahal keduanya memengaruhi TSS di sekitar tambang.
- Sebagian kasus Tinggi masih diberi status Waspada, dan sebagian kasus Sedang diberi status Aman. Aplikasi ini alat bantu belajar dan bukan pengganti uji laboratorium.

## Etika dan keberlanjutan

Data berupa pemantauan air publik tanpa data pribadi. Bila kelak ada laporan warga, data pribadi wajib dianonimkan sesuai UU No. 27 Tahun 2022. Proyek ini terkait dengan SDG 6 (air bersih dan sanitasi). Analisis bias, privasi, dan risiko salah prediksi dibahas di draft paper.

## Pernyataan penggunaan AI

Lihat [PERNYATAAN_AI.md](PERNYATAAN_AI.md).
