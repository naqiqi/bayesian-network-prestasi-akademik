# Kerangka Laporan — Kelompok 24, Topik 5

Target: 7–9 halaman A4 (batas panduan 6–10 halaman di luar lampiran). Bahasa Indonesia formal dan akademik.

Seluruh angka **wajib** diambil dari output notebook `Kelompok24_Topik5_BayesianNetwork.ipynb`. Angka di dokumen ini sudah diverifikasi dan boleh dipakai, tetapi jangan mengarang angka lain.

## Identitas (halaman judul ringkas, bukan halaman penuh)
- Judul: "Pemodelan Ketidakpastian Prestasi Akademik Menggunakan Bayesian Network"
- Mata kuliah: KOM1327 Kecerdasan Buatan — Proyek Akhir, Program Studi Ilmu Komputer, IPB University, 2026/2027
- Kelompok 24:
  - Fatihza Raj Sandy T (M0403241167)
  - Muhammad Anaqi (M0403241046)
  - Muhammad Andhika P (M0403241055)
  - Faqih Sahar R (M0403241165)

## 1. Latar belakang dan tujuan (~0,5 halaman)
- Prestasi akademik dipengaruhi banyak faktor dan penuh ketidakpastian. Model probabilistik memberi **derajat keyakinan**, bukan label pasti.
- Bayesian Network (BN) menggabungkan struktur (DAG) dengan probabilitas bersyarat (CPT). BN mendukung penalaran prediktif maupun diagnostik.
- Tujuan:
  1. Menyusun BN 4 node.
  2. Mengestimasi CPT dari data latih.
  3. Melakukan inferensi pada berbagai kondisi evidence.
  4. Memvalidasi hasil dan menganalisis sensitivitas.
  5. Menafsirkan batasan model.
- Lingkup: ini adalah studi akademik, bukan alat keputusan untuk siswa nyata.

## 2. Formulasi masalah (~0,75 halaman)
- Input: evidence berupa nilai sebagian node, yaitu S, F, G1, dan/atau G3. Output: distribusi posterior node lain, terutama P(G3 | evidence).
- Tabel node dan kategori: salin dari spesifikasi §2, termasuk batas diskretisasi dan alasannya.
- Gambar DAG Model A, ambil dari output notebook. Sertakan justifikasi setiap edge (spesifikasi §3), alasan G2 tidak dipakai, dan peringatan **non-kausal**.
- Asumsi independensi bersyarat yang diimplikasikan DAG:
  - S ⊥ F (secara marginal).
  - G3 ⊥ {S, F} | G1.
- Jumlah parameter bebas: 18.

## 3. Data dan preprocessing (~0,75 halaman)
- Sumber dan sitasi: UCI Student Performance, Cortez & Silva (2008), lisensi CC BY 4.0. File yang dipakai `student-por.csv` (649 siswa, 33 atribut). Jelaskan alasan memilih file Portugis dibanding Matematika.
- Audit data: tidak ada missing value. Ada 15 siswa dengan G3 = 0. Sajikan distribusi variabel dalam tabel ringkas.
- Atribut sensitif seperti `sex`, `address`, dan `famsize` **sengaja tidak dipakai**, sebagai pertimbangan etika.
- Pembagian data: latih/uji 80/20 dengan stratifikasi G3, seed 42. Hasilnya 519 data latih dan 130 data uji. Batas diskretisasi ditetapkan secara a priori, sehingga tidak ada kebocoran informasi dari data uji.

## 4. Metode dan alasan pemilihan (~1 halaman)
- Faktorisasi joint: P(S, F, G1, G3) = P(S)·P(F)·P(G1 | S, F)·P(G3 | G1).
- Estimasi CPT dengan Laplace smoothing. Tulis rumusnya, dengan α = 1.
  - Alasan smoothing: sel G1 = Tinggi, G3 = TidakLulus memiliki 0 kasus di data latih (0 dari 123), sehingga tanpa smoothing probabilitasnya menjadi 0 mutlak.
  - Tampilkan tabel CPT P(G3 | G1) beserta frekuensi mentahnya.
  - Pemeriksaan normalisasi: semua baris CPT berjumlah 1.
- Inferensi eksak dengan enumerasi pada joint 36 sel. Alasannya: modelnya kecil, hasilnya eksak, transparan, dan mudah divalidasi manual.
- Metrik evaluasi:
  - Kelas tidak seimbang (sekitar 15% TidakLulus), sehingga yang diutamakan adalah recall/F1 kelas TidakLulus dan macro-F1.
  - Log-loss dan Brier digunakan untuk menilai kualitas probabilitas.

## 5. Rancangan eksperimen (~0,5 halaman)
Rancangan berisi tabel ringkas berikut:
1. Inferensi dengan 8 kondisi evidence (E0–E7, lihat tabel spesifikasi §5).
2. Validasi manual dengan enumerasi P(G3 = Lulus | F = Pernah).
3. Sensitivitas α (0 sampai 10) dan perturbasi P(Lulus | G1 = Rendah).
4. Evaluasi prediktif pada 3 skenario evidence dibanding baseline mayoritas.
5. Pemeriksaan asumsi independensi bersyarat.
6. Eksperimen pembanding Model A vs Model B (menambah edge F → G3), termasuk uji kestabilan dengan 10 seed.

## 6. Hasil (~2,5 halaman, bagian terbesar)
Sertakan 4–6 gambar dari notebook (diekstrak dari output), yaitu DAG, heatmap CPT, bar chart posterior, plot sensitivitas, confusion matrix, dan plot 10 seed. Gunakan tabel untuk angka.

**6.1 CPT.** Tampilkan P(G3 | G1):

| G1 | P(TidakLulus) | P(Lulus) | Frekuensi mentah TL/L |
|---|---|---|---|
| Rendah | 0,551 | 0,449 | 69/56 |
| Sedang | 0,044 | 0,956 | 11/260 |
| Tinggi | 0,008 | 0,992 | 0/123 |

Tampilkan juga heatmap P(G1 | S, F).

**6.2 Inferensi.** Nilai P(G3 = Lulus) untuk tiap kondisi:

| Kondisi | P(G3 = Lulus) |
|---|---|
| E0 (tanpa evidence) | 0,844 |
| E1 (F = Pernah) | 0,629 |
| E2 (S = Tinggi, F = Tidak) | 0,942 |
| E3 (S = Rendah, F = Pernah) | 0,557 |
| E4 (G1 = Rendah) | 0,449 |
| E7 (S = Tinggi, F = Tidak, G1 = Rendah) | 0,449 |

Interpretasi:
- E4 sama dengan E7, sesuai d-separation: begitu G1 diketahui, S dan F tidak menambah informasi tentang G3 dalam Model A.
- E5 (diagnostik): P(F = Pernah) naik dari 0,154 menjadi 0,365. P(S = Rendah) naik dari 0,341 menjadi 0,454.
- E6 (*explaining away*): P(S = Rendah) sebesar 0,341 tanpa evidence, naik menjadi 0,478 setelah G1 = Rendah, lalu turun ke 0,416 setelah F = Pernah ditambahkan. Riwayat gagal ikut "menjelaskan" nilai G1 yang rendah, sehingga dugaan bahwa siswa kurang belajar melemah.

**6.3 Validasi manual.** Penjumlahan 9 suku (3 nilai S × 3 nilai G1) menghasilkan 0,629394…, sama dengan `query()` (selisih 0). Tampilkan rumus dan tabel sukunya secara ringkas.

**6.4 Sensitivitas.** Tabel α:

| α | P(TL \| G1 = Tinggi) | P(Lulus \| F = Pernah) | log-loss uji |
|---|---|---|---|
| 0 | 0,0000 | 0,6086 | 0,2135 |
| 0,1 | 0,0008 | 0,6111 | 0,2138 |
| 0,5 | 0,0040 | 0,6201 | 0,2150 |
| 1 | 0,0080 | 0,6294 | 0,2165 |
| 2 | 0,0157 | 0,6439 | 0,2196 |
| 5 | 0,0376 | 0,6702 | 0,2286 |
| 10 | 0,0699 | 0,6894 | 0,2430 |

Poin interpretasi:
- Pada α = 0, log-loss kebetulan berhingga karena di data uji tidak ada siswa dengan G1 = Tinggi yang TidakLulus. Meski begitu, probabilitas 0 mutlak tetap tidak masuk akal secara epistemik: satu kasus seperti itu di masa depan akan menghasilkan log-loss tak hingga.
- α yang besar membuat CPT terlalu rata (*over-smoothing*), dan log-loss naik. α = 1 dipilih sebagai kompromi.
- Perturbasi: ketika P(Lulus | G1 = Rendah) divariasikan dari 0,05 sampai 0,95, P(Lulus | S = Rendah, F = Pernah) bergerak dari 0,241 sampai 0,953, dan P(F = Pernah | G3 = TL) bergerak dari 0,386 sampai 0,190. Artinya kesimpulan model sangat bergantung pada parameter ini. Parameter tersebut diestimasi dari 125 sampel, jadi relatif stabil, tetapi kesimpulan tetap bersyarat pada CPT.

**6.5 Evaluasi prediktif (data uji, n = 130):**

| Model | Accuracy | Precision TL | Recall TL | F1 TL | Macro-F1 | Log-loss | Brier |
|---|---|---|---|---|---|---|---|
| Baseline (selalu Lulus) | 0,846 | 0 | 0 | 0 | 0,458 | 0,429 | 0,130 |
| BN {S, F} | 0,846 | 0 | 0 | 0 | 0,458 | 0,379 | 0,116 |
| BN {G1} | 0,892 | 0,594 | 0,95 | 0,731 | 0,832 | 0,217 | 0,068 |
| BN {S, F, G1} | 0,892 | 0,594 | 0,95 | 0,731 | 0,832 | 0,217 | 0,068 |

Poin interpretasi:
- Dengan evidence {S, F} saja, tidak ada profil siswa yang P(Lulus)-nya di bawah 0,5 (profil terburuk 0,557). Karena itu ambang 0,5 tidak pernah memprediksi TidakLulus. Walau begitu, probabilitasnya lebih informatif dari baseline, terlihat dari log-loss 0,379 dibanding 0,429. Ini menunjukkan keterbatasan ambang 0,5; ambang lain bisa dibahas sebagai bentuk *trade-off*, tanpa dioptimalkan pada data uji.
- Evidence G1 sangat informatif: recall 0,95. Namun precision 0,59, artinya cukup banyak alarm palsu.
- Hasil {G1} identik dengan {S, F, G1}, konsisten dengan d-separation.

**6.6 Asumsi independensi bersyarat dan Model B.**
- Selisih terbesar ada pada sel G1 = Sedang, F = Pernah: empiris 0,70 dibanding model 0,956 (n = 20). Rata-rata selisih berbobot 0,033.

Tabel perbandingan Model A dan B:

| | Model A | Model B |
|---|---|---|
| k (parameter) | 18 | 21 |
| LL latih | −1361,51 | −1352,45 |
| BIC | −1417,77 | −1418,10 |
| LL uji | −339,74 | −341,44 |
| Log-loss 10 seed | 0,2377 ± 0,0415 | 0,2388 ± 0,0365 |
| Macro-F1 10 seed | 0,8161 ± 0,0469 | 0,7343 ± 0,0597 |

Poin interpretasi:
- Model B memiliki sel yang sangat kecil (n = 20 dan n = 2), sehingga estimasinya berisik. Ini contoh *trade-off bias–variance*.
- Model B hanya membantu pada skenario {S, F}: recall TL naik dari 0 ke 0,15.
- Model B menghilangkan d-separation: E4 = 0,453 sementara E7 = 0,486.
- Kesimpulan: Model A dipertahankan sebagai model utama.

## 7. Analisis kesalahan dan keterbatasan (~0,75 halaman)
- Kesalahan dominan adalah alarm palsu, yaitu siswa dengan G1 = Rendah yang ternyata Lulus. Sebanyak 45% siswa dengan G1 Rendah tetap lulus. G1 adalah sinyal yang kuat, tetapi tidak menentukan.
- Daftar keterbatasan:
  - Diskretisasi menghilangkan informasi.
  - Model hanya 4 node, sehingga banyak faktor lain tidak dimodelkan.
  - Asumsi independensi bersyarat dilanggar sebagian.
  - G3 = 0 bersifat ambigu.
  - `studytime` adalah data laporan diri.
  - Data berasal dari dua sekolah di Portugal pada 2005–2006, sehingga tidak bisa digeneralisasi.
  - Hanya satu dataset (Portugis) yang dipakai.
  - Satu split utama, meskipun sudah ada uji 10 seed untuk perbandingan Model A dan B.
- Hindari klaim generalisasi.

## 8. Etika (~0,4 halaman)
- Data tidak boleh dipakai untuk keputusan individu: melabeli, menyaring, atau memberi sanksi kepada siswa nyata.
- Risiko *self-fulfilling prophecy* jika label "berisiko" diberikan kepada siswa.
- Arah DAG bukan hubungan kausal.
- Atribut sensitif tidak dipakai.
- Dataset bersifat anonim dan berlisensi CC BY 4.0.

## 9. Kesimpulan (~0,4 halaman)
Ringkas 4–5 poin jawaban atas tujuan, beserta saran pengembangan: data lebih besar, pemilihan ambang pada data validasi, penambahan node lain, dan structure learning sebagai pembanding.

## Pernyataan penggunaan AI generatif (wajib, ~1 paragraf)
"Kelompok menggunakan Claude (Anthropic) sebagai asisten untuk membantu merancang eksperimen, menulis kode notebook, dan menyusun draf laporan. Seluruh keputusan desain, kode, perhitungan, dan teks telah ditinjau, dijalankan ulang, dan diverifikasi oleh anggota kelompok, yang bertanggung jawab penuh atas isi laporan ini." Kelompok dapat menyesuaikan kalimat ini.

## Kontribusi anggota
Tabel peran A–D beserta nama. Isi peran dibiarkan sebagai placeholder **[isi]** karena pembagian peran belum ditetapkan. Kolom: Nama | Peran utama | Kontribusi | Bukti.

## Referensi (format APA)
- Cortez, P., & Silva, A. (2008). Using data mining to predict secondary school student performance. In A. Brito & J. Teixeira (Eds.), *Proceedings of 5th FUture BUsiness TEChnology Conference (FUBUTEC 2008)* (pp. 5–12). EUROSIS.
- Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TG7T
- Russell, S., & Norvig, P. (2020). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson.
- Koller, D., & Friedman, N. (2009). *Probabilistic Graphical Models: Principles and Techniques*. MIT Press.
- Pearl, J. (1988). *Probabilistic Reasoning in Intelligent Systems*. Morgan Kaufmann.
- Schwarz, G. (1978). Estimating the dimension of a model. *The Annals of Statistics, 6*(2), 461–464.

## Lampiran (tidak dihitung ke batas halaman)
- A. CPT lengkap P(S), P(F), P(G1 | S, F) dengan frekuensi mentah.
- B. Tabel 9 suku validasi manual.
- C. Cara menjalankan notebook.
