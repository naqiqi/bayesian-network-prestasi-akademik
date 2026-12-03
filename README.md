# Bayesian Network untuk Ketidakpastian Prestasi Akademik

Proyek akhir mata kuliah **KOM1327 Kecerdasan Buatan**, IPB University 2026/2027. Dikerjakan oleh **Kelompok 24** untuk Topik 5.

Repo ini berisi sebuah *Bayesian Network* (BN) diskret dengan 4 node, dibangun dari data UCI Student Performance. BN dipakai untuk memperkirakan peluang seorang siswa lulus, dan sebaliknya untuk menelusuri kemungkinan latar belakangnya jika diketahui hasilnya. Semua komponen inti diimplementasikan sendiri dengan `numpy` dan `pandas`.

```
  S (waktu belajar) ──►  G1 (nilai periode 1)  ◄── F (riwayat gagal)
                              │
                              ▼
                        G3 (lulus / tidak lulus)
```

> Arah panah adalah asumsi pemodelan berdasarkan urutan waktu informasi, **bukan** klaim sebab-akibat.

## Isi repo

| Path | Isi |
|---|---|
| `Kelompok24_Topik5_BayesianNetwork.ipynb` | Notebook utama yang mencakup audit data, diskretisasi, CPT, inferensi, validasi, sensitivitas, evaluasi, dan perbandingan Model A vs B |
| `data/` | `student-por.csv` (dipakai), `student-mat.csv`, dan zip asli dari UCI |
| `docs/spesifikasi_model.md` | Keputusan desain: node, diskretisasi, DAG, skenario evidence, rancangan eksperimen |
| `docs/kerangka_laporan.md` | Kerangka laporan beserta angka hasil yang sudah diverifikasi |
| `docs/alur_slide*.md` | Alur slide presentasi |
| `laporan/gambar/` | Gambar hasil notebook (DAG, CPT, posterior, sensitivitas, dsb.) |

## Cara menjalankan

1. Clone repo:

   ```bash
   git clone <url-repo-ini>
   cd <nama-folder-repo>
   ```

2. (Disarankan) buat virtual environment, lalu pasang dependensi:

   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. Buka dan jalankan notebook dari atas ke bawah (*Run All*):

   ```bash
   jupyter notebook Kelompok24_Topik5_BayesianNetwork.ipynb
   ```

Notebook juga bisa dibuka di Google Colab. Jika folder `data/` tidak ada, notebook mengunduh data otomatis dari UCI. `pgmpy` bersifat opsional dan hanya dipakai untuk cross-check hasil inferensi.

Konfigurasi ada di bagian awal notebook:
- `SEED = 42`
- `DATASET = "por"` (atau `"mat"`)
- `ALPHA = 1.0` (Laplace smoothing)
- `EXCLUDE_G3_ZERO = False`

## Ringkasan metode

| Node | Kolom asal | Kategori |
|---|---|---|
| S | `studytime` | Rendah (1), Sedang (2), Tinggi (3–4) |
| F | `failures` | Tidak (0), Pernah (≥1) |
| G1 | `G1` | Rendah (0–9), Sedang (10–13), Tinggi (14–20) |
| G3 | `G3` | TidakLulus (<10), Lulus (≥10) |

- **Data:** 649 siswa (file Bahasa Portugis), dibagi 80/20 dengan stratifikasi dan seed 42 menjadi 519 data latih dan 130 data uji.
- **CPT:** diestimasi dari data latih dengan Laplace smoothing (α = 1).
- **Inferensi:** eksak dengan enumerasi atas 36 sel joint, untuk 8 skenario evidence (prediktif, diagnostik, *explaining away*, d-separation).
- **Validasi:** perhitungan manual 9 suku dicocokkan dengan fungsi `query()`, ditambah analisis sensitivitas α dan perturbasi satu parameter CPT.
- **Evaluasi:** accuracy, precision/recall/F1 kelas TidakLulus, macro-F1, log-loss, dan Brier, dibandingkan dengan baseline mayoritas.
- **Eksperimen pembanding:** Model A dibandingkan dengan Model B (+ F → G3) memakai BIC dan 10 seed pembagian data.

## Data

Cortez, P., & Silva, A. (2008). *Using data mining to predict secondary school student performance*. UCI Machine Learning Repository: [Student Performance](https://archive.ics.uci.edu/dataset/320/student+performance). Lisensi **CC BY 4.0**.

Data hanya dipakai untuk tujuan akademik. Model ini **tidak** dimaksudkan untuk melabeli atau mengambil keputusan atas siswa nyata.

## Tim

Kelompok 24 terdiri dari Fatihza Raj Sandy T, Muhammad Anaqi, Muhammad Andhika P, dan Faqih Sahar R.

Penggunaan AI generatif dalam proyek ini diungkapkan di laporan, sesuai kebijakan mata kuliah.
