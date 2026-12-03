# Steamalytics

**Dashboard Analisis Popularitas dan Eksplorasi Game Steam**

Steamalytics adalah dashboard interaktif berbasis Streamlit yang dikembangkan untuk membantu pengguna Steam mengeksplorasi dan membandingkan aplikasi berdasarkan harga, popularitas, ulasan pengguna, genre, estimasi kepemilikan, serta kompatibilitas platform.

Proyek ini dikembangkan oleh kelompok **Farenheit** untuk memenuhi tugas akhir mata kuliah Data Visualisasi, Program Studi Informatika, Fakultas Ilmu Komputer, Universitas Singaperbangsa Karawang.

**[Buka dashboard Steamalytics](http://steamalytics.streamlit.app/)**

## Anggota Kelompok

- Zaldy Seno Yudhanto
- Rafaisya Dwi Adrianto
- Syafiq Affiful Azmi

## Dataset

Sumber: [Steam Games Dataset 2025 — Kaggle](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset).

Dataset merupakan snapshot Maret 2025 yang mencakup 89.618 aplikasi Steam dengan 47 atribut awal. Setelah pengolahan data, 24 atribut yang relevan dipilih untuk digunakan pada dashboard.

## Metodologi

1. Data Understanding: memahami struktur, tipe, dan karakteristik data.
2. Data Preparation: menangani nilai tidak valid, memeriksa duplikasi, melakukan transformasi atribut, dan memvalidasi data.
3. Exploratory Data Analysis (EDA): mengeksplorasi distribusi harga, genre, Peak CCU, dan estimasi kepemilikan.
4. Analisis: menjawab delapan pertanyaan analisis terkait popularitas, harga, genre, platform, estimasi pemilik, dan ulasan positif.
5. Implementasi: menyajikan hasil analisis melalui dashboard Streamlit dengan grafik dan filter interaktif.

## Fitur Dashboard

- KPI dan ringkasan katalog Steam.
- Perbandingan aplikasi harga nol dan berbayar.
- Analisis popularitas berdasarkan Peak CCU, genre, harga, dan estimasi pemilik.
- Visualisasi distribusi harga, kategori ulasan, tren rilis, dan kompatibilitas platform.
- Pencarian serta filter berdasarkan preferensi pengguna.
- Hidden Gems untuk mengeksplorasi alternatif aplikasi dengan ulasan positif tinggi.
- Perbandingan antar-aplikasi dan tautan menuju halaman Steam.

## Hasil Utama Analisis

Berdasarkan hasil analisis pada notebook Google Colab:

| Indikator | Harga nol | Berbayar |
| --- | ---: | ---: |
| Jumlah aplikasi | 14.160 | 75.458 |
| Rata-rata Peak CCU | 251,02 | 69,69 |
| Median Peak CCU | 0 | 0 |
| Rata-rata ulasan positif (minimum 100 ulasan) | 78,29% | 80,51% |

Aplikasi harga nol memiliki rata-rata Peak CCU yang lebih tinggi, sedangkan aplikasi berbayar memiliki rata-rata persentase ulasan positif yang lebih tinggi pada kelompok aplikasi dengan minimal 100 ulasan. Temuan ini memperlihatkan bahwa popularitas berdasarkan aktivitas pemain dan penilaian pengguna merupakan indikator yang berbeda. Pengguna sebaiknya mempertimbangkan beberapa indikator sekaligus ketika memilih game.

## Teknologi

- Python
- Google Colab
- Pandas dan NumPy
- Matplotlib dan Seaborn
- Plotly
- Streamlit
- Git dan GitHub
- Streamlit Community Cloud

## Struktur Proyek

```text
steamalytics/
├── .streamlit/
│   └── config.toml
├── assets/
│   └── logo.png
├── data/
│   └── steamalytics_games_dashboard.csv
├── notebooks/
│   └── Steamalytics_Farenheit_Final.ipynb
├── pages/
├── app.py
├── app_style_normal.py
├── data_loader.py
├── requirements.txt
└── README.md
```

## Cara Menjalankan Secara Lokal

Pastikan Python sudah terpasang. Clone repository ini atau unduh source code, lalu buka terminal pada folder proyek.

**1. Buat virtual environment**

```bash
python -m venv .venv
```

**2. Aktifkan virtual environment**

Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

**3. Instal dependensi**

```bash
python -m pip install -r requirements.txt
```

**4. Jalankan dashboard**

```bash
python -m streamlit run app.py
```

Buka `http://localhost:8501` pada browser.

## Catatan dan Keterbatasan

- Peak CCU adalah jumlah pemain serentak tertinggi yang tercatat dalam dataset, bukan jumlah pemain unik atau pemain online saat ini.
- Estimasi pemilik berbentuk rentang; nilai tengah digunakan sebagai pendekatan numerik dalam analisis.
- Harga nol tidak selalu menunjukkan model bisnis free-to-play permanen.
- Dataset mencakup aplikasi Steam, termasuk aplikasi non-game. Genre dan platform dapat saling tumpang tindih.
- Hasil analisis bersifat deskriptif berdasarkan snapshot Maret 2025, bukan data real-time dan bukan bukti hubungan sebab-akibat.

---

**Farenheit — Informatika, Fasilkom UNSIKA**  
Proyek Akhir Data Visualisasi
