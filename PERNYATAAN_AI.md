# Pernyataan Penggunaan AI

Proyek Final (UAS) Kecerdasan Buatan (EEA63032), Universitas Halu Oleo
Judul: Klasifikasi Tingkat Kekeruhan Sungai Sekitar Tambang Nikel Konawe Utara dan Peringatan Warga: AdaBoost, ANN, Forward Chaining, dan Certainty Factor
Penulis: Fitra Nurul Fadya (E1E125009)

Sesuai ketentuan panduan UAS, pernyataan ini menyebutkan alat yang dipakai, bagian yang dibantu, dan cara saya memeriksa hasilnya.

## 1. Alat yang digunakan

- **Claude** (Anthropic), diakses melalui claude.ai, Desember 2026. Dipakai untuk diskusi perencanaan, pencarian rujukan, penyusunan dan perbaikan kode, serta draf teks.

## 2. Bagian yang dibantu AI

| Bagian | Bantuan AI | Yang saya kerjakan sendiri |
|---|---|---|
| Pemilihan data | Diskusi opsi dataset, pencarian dataset publik (Kaggle dan portal data NSW) | Memilih dataset SWAMP dari SEED NSW, mengunduh, dan mendaftarkannya |
| Pembersihan data | Menyusun skrip pembersihan awal; menambah penanganan suhu dan DO yang mustahil pada notebook | Menjalankan di Colab, memeriksa hasil dan log pembersihan |
| Data lokal Konawe Utara | Membuat skrip ekstraksi tabel dari PDF DIKPLHD Sultra 2024 dan menggabungkan dua blok tabel | Memperoleh dokumen sumber dan memeriksa nilai terhadap tabel aslinya |
| Pelabelan kelas | Diskusi alternatif ambang kekeruhan | Memutuskan ambang 25 dan 100 NTU sebagai asumsi desain |
| Model ML | Membantu menyusun kode perbandingan AdaBoost dan ANN dengan validasi silang | Menjalankan, membaca hasil, dan mengambil angka evaluasi dari keluaran Colab saya |
| Forward chaining dan CF | Menambah aturan R15 sampai R18 untuk menutup celah status "belum pasti" | Memahami aturan dan rumus CF; nilai CF adalah asumsi saya |
| Rujukan | Mencari kandidat jurnal dan dokumen melalui pencarian web | Membuka dan membaca rujukan sebelum dikutip |
| Penulisan | Draf paragraf metode, keterbatasan, dan README | Menulis ulang dengan kata sendiri dan menyesuaikan isinya |

## 3. Cara saya memeriksa hasil
- [ ] Menjalankan seluruh notebook sendiri di Google Colab; angka pada paper dan README diambil dari hasil jalanan saya.
- [ ] Mencocokkan sebagian baris data lokal Konawe Utara dengan tabel asli DIKPLHD (halaman PDF 145-231).
- [ ] Membuka dan membaca setiap rujukan, memastikan rujukan itu ada (DOI atau tautan) dan klaimnya sesuai isinya.
- [ ] Membaca setiap sel kode dan mampu menjelaskan serta mengubah aturan dan parameter secara langsung.
- [ ] Memeriksa kemiripan naskah dengan perangkat pemeriksa kemiripan.
- [ ] Menuliskan di keterbatasan bahwa ambang kekeruhan dan nilai CF adalah asumsi.

## 4. Contoh kekeliruan yang ditemukan saat memeriksa

Pemeriksaan ini penting karena AI dapat keliru:
- Klaim awal tentang kekuatan korelasi kekeruhan dan TSS dari satu jurnal ternyata terlalu kuat setelah jurnalnya dibaca penuh (sampel kecil, satu lokasi), lalu dikoreksi.
- Data bersih hasil Colab masih memuat suhu air di atas 45 °C (hingga 950 °C), lalu diperbaiki dan dicatat di log pembersihan.
- Notebook awal masih meninggalkan sebagian kasus berstatus "belum pasti", lalu aturan ditambah dan sisanya dilaporkan sebagai keterbatasan.

## 5. Data yang diberikan ke AI

Data publik kualitas air (SWAMP), dokumen DIKPLHD Sultra 2024, serta kode dan dokumen proyek saya. Tidak ada data pribadi responden.

Kendari, 10 Desember 2026

Fitra Nurul Fadya (E1E125009)
