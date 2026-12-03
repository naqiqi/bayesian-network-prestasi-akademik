# Spesifikasi Model & Eksperimen — Kelompok 24, Topik 5 (Bayesian Network)

Dokumen ini berisi keputusan desain untuk notebook dan bisa dijadikan bahan bagian *Problem formulation*, *Metode*, dan *Rancangan eksperimen* di laporan.

## 1. Data

- Sumber: UCI Student Performance (https://archive.ics.uci.edu/dataset/320/student+performance), Cortez & Silva (2008). Lisensi CC BY 4.0.
- File utama: `student-por.csv` (mata pelajaran Bahasa Portugis, 649 siswa, separator `;`).
  - Alasan memilih Portugis: jumlah barisnya 649, sedangkan Matematika hanya 395. Karena CPT diestimasi dengan menghitung frekuensi, data yang lebih banyak membuat sel CPT lebih jarang kosong.
  - `student-mat.csv` tetap bisa dipakai lewat variabel konfigurasi `DATASET = "por" | "mat"`. File gabungan tidak dipakai karena sekitar 382 siswa muncul di kedua file.
- Data diunduh otomatis dari URL UCI jika file belum ada di `data/`. Zip-nya bertingkat: `student+performance.zip` berisi `student.zip`, dan di dalamnya ada file CSV.
- Pembagian data: latih 80% dan uji 20%, stratifikasi berdasarkan `G3_kat`, `SEED = 42`. CPT hanya diestimasi dari data latih.

## 2. Node dan diskretisasi (4 node, masing-masing 2–3 kategori)

Batas kategori ditetapkan di awal berdasarkan makna variabel, bukan dicari dari data, sehingga tidak ada kebocoran informasi dari data uji.

| Node | Kolom asal | Kategori | Batas |
|---|---|---|---|
| `S` (Waktu belajar) | `studytime` (1: <2 jam, 2: 2–5 jam, 3: 5–10 jam, 4: >10 jam per minggu) | Rendah / Sedang / Tinggi | 1 → Rendah, 2 → Sedang, 3–4 → Tinggi |
| `F` (Riwayat gagal) | `failures` (jumlah kegagalan kelas sebelumnya, 0–3, dengan 3 berarti ≥3) | Tidak / Pernah | 0 → Tidak, ≥1 → Pernah |
| `G1` (Nilai periode 1) | `G1` (0–20) | Rendah / Sedang / Tinggi | 0–9 Rendah, 10–13 Sedang, 14–20 Tinggi |
| `G3` (Hasil akhir) | `G3` (0–20) | TidakLulus / Lulus | <10 TidakLulus, ≥10 Lulus |

Ambang 10 adalah batas lulus pada skala 0–20 di Portugal. Kelompok 3 dan 4 pada `studytime` digabung karena masing-masing jarang (97 dan 35 siswa).

Catatan data: ada 15 siswa dengan `G3 = 0`, kemungkinan karena tidak mengikuti ujian akhir. Mereka tetap dimasukkan sebagai TidakLulus, dan hal ini dibahas di bagian keterbatasan. Tersedia flag `EXCLUDE_G3_ZERO = False` untuk eksperimen tambahan.

## 3. Struktur DAG (tetap, tidak dipelajari dari data)

```
  S ──►  G1  ◄── F
          │
          ▼
          G3
```

Justifikasi struktur:
- `S → G1` dan `F → G1`: waktu belajar dan riwayat gagal merupakan informasi latar yang sudah ada sebelum nilai periode 1 keluar. Keduanya diperkirakan memengaruhi nilai awal.
- `G1 → G3`: urutannya mengikuti waktu, karena nilai periode 1 keluar sebelum nilai akhir. G1 menjadi perantara informasi menuju G3.
- Tidak ada edge langsung `S → G3` atau `F → G3`. Ini asumsi penyederhanaan: G3 dianggap independen bersyarat terhadap S dan F jika G1 sudah diketahui. Asumsi ini dibahas sebagai keterbatasan, dan bisa diuji secara empiris dengan membandingkan P(G3 | G1, F) dari data terhadap P(G3 | G1) dari model.
- Struktur `S → G1 ← F` adalah *v-structure*. Akibatnya S dan F independen secara marginal, tetapi menjadi dependen jika G1 atau G3 diketahui. Pola ini memungkinkan demonstrasi efek *explaining away*.
- G2 sengaja tidak dipakai. Korelasinya dengan G3 hampir sempurna, sehingga inferensinya tidak memberi wawasan baru.
- Peringatan wajib: arah panah menyatakan asumsi pemodelan, bukan klaim sebab-akibat.

Jumlah parameter bebas: P(S) = 2, P(F) = 1, P(G1 | S, F) = 6 kombinasi × 2 = 12, P(G3 | G1) = 3 × 1 = 3. Totalnya 18 parameter.

## 4. Estimasi CPT

- Menggunakan Laplace (additive) smoothing: P(x | pa) = (N(x, pa) + α) / (N(pa) + α·|X|), dengan default α = 1.
- Smoothing diperlukan karena ada sel yang kosong. Di data `por`, kombinasi G1 = Tinggi dan G3 = TidakLulus memiliki 0 kasus, dan kombinasi S = Tinggi, F = Pernah sangat jarang.
- Pemeriksaan normalisasi: setiap baris CPT harus berjumlah 1, dicek dengan `np.isclose` dan ditampilkan dalam tabel.

## 5. Inferensi

- Inferensi eksak dengan **enumerasi** yang diimplementasikan sendiri: hitung tabel joint P(S, F, G1, G3) = P(S)·P(F)·P(G1 | S, F)·P(G3 | G1) yang berisi 3·2·3·2 = 36 sel, saring sesuai evidence, marginalisasi, lalu normalisasi. Fungsinya bersifat generik: `query(var, evidence) -> dict`.
- Cross-check opsional dengan `pgmpy` (`VariableElimination`) hanya jika pustakanya terpasang, menggunakan `try/except`. Notebook harus tetap berjalan tanpa pgmpy.

Kondisi evidence (minimal 4):

| ID | Evidence | Query | Tujuan |
|---|---|---|---|
| E0 | — | P(G3), P(G1) | Prior / baseline |
| E1 | F = Pernah | P(G3) | Penalaran prediktif |
| E2 | S = Tinggi, F = Tidak | P(G3) | Profil paling mendukung |
| E3 | S = Rendah, F = Pernah | P(G3) | Profil paling berisiko |
| E4 | G1 = Rendah | P(G3) | Evidence di node perantara |
| E5 | G3 = TidakLulus | P(F), P(S) | Penalaran diagnostik (terbalik) |
| E6 | G1 = Rendah, lalu G1 = Rendah + F = Pernah | P(S) | *Explaining away* |
| E7 | S = Tinggi, F = Tidak, G1 = Rendah | P(G3) | Menunjukkan bahwa begitu G1 diketahui, S dan F tidak lagi mengubah G3 (d-separation) |

## 6. Validasi manual (enumerasi tertulis)

Hitung P(G3 = Lulus | F = Pernah) langkah demi langkah:

P(G3 = L | F = P) = Σ_s Σ_g P(s) · P(g | s, F = P) · P(G3 = L | g), dibagi P(F = P) / P(F = P), sehingga hasilnya Σ_s P(s) Σ_g P(g | s, P) · P(L | g).

Cetak setiap suku (3 nilai S × 3 nilai G1 = 9 suku), lalu jumlahkan. Bandingkan hasilnya dengan `query()` menggunakan assert `abs(diff) < 1e-12`. Bandingkan juga dengan pgmpy jika tersedia.

## 7. Analisis sensitivitas

1. **α smoothing** ∈ {0, 0.1, 0.5, 1, 2, 5, 10}. Amati P(G3 = TidakLulus | G1 = Tinggi), yaitu sel yang tanpa smoothing bernilai 0, kemudian P(G3 = Lulus | F = Pernah) dan log-loss pada data uji. Untuk α = 0, tangani pembagian 0/0 dan log(0); log-loss bisa bernilai ∞, dan itu justru menjadi temuan.
2. **Perturbasi satu parameter CPT**: P(G3 = Lulus | G1 = Rendah) divariasikan dari 0.05 sampai 0.95. Parameter lain tetap, dan baris CPT dinormalisasi ulang. Plot dampaknya terhadap P(G3 = Lulus | S = Rendah, F = Pernah) dan P(F = Pernah | G3 = TidakLulus). Tandai nilai hasil estimasi di grafik.

## 8. Evaluasi prediktif (data uji)

- Prediksi G3 untuk setiap siswa uji di tiga skenario evidence: {S, F}, {G1}, dan {S, F, G1}. Kelas yang diprediksi adalah yang memiliki posterior > 0.5.
- Baseline: kelas mayoritas dari data latih (selalu Lulus).
- Metrik yang diimplementasikan sendiri dengan numpy: accuracy, precision, recall, dan F1 untuk kelas TidakLulus (kelas minoritas, sekitar 15%), macro-F1, log-loss, Brier score, serta confusion matrix.
- Interpretasi: kelas tidak seimbang, sehingga accuracy saja menyesatkan. Perhatikan recall kelas TidakLulus.

## 9. Pemeriksaan asumsi independensi bersyarat

Bandingkan P(G3 = Lulus | G1 = g, F = f) yang dihitung empiris dari data latih dengan P(G3 = Lulus | G1 = g) dari model, untuk setiap kombinasi. Selisih yang besar menunjukkan bahwa edge `F → G3` mungkin dibutuhkan. Bahas ini, tetapi strukturnya tidak diubah.

## 9b. Eksperimen pembanding: Model B (`F → G3` ditambahkan)

Motivasi: pemeriksaan §9 menunjukkan selisih besar pada sel G1 = Sedang, F = Pernah (empiris 0,70 vs model 0,956, n = 20).

- **Model A (utama):** `S → G1 ← F`, `G1 → G3`. Jumlah parameter bebas 18.
- **Model B:** sama dengan Model A, ditambah `F → G3`, sehingga CPT G3 menjadi P(G3 | G1, F) dengan 6 baris. Jumlah parameter bebas 21. Model ini tetap 4 node dengan 2–3 kategori per node, jadi masih memenuhi ketentuan.
- Data latih/uji, α, dan diskretisasi sama dengan Model A, supaya perbandingannya adil.

Perbandingan yang dilakukan:
1. **CPT P(G3 | G1, F)** Model B beserta frekuensi mentah per sel. Tandai sel dengan n < 30 sebagai estimasi yang tidak stabil.
2. **Log-likelihood data latih dan BIC** = LL − (k/2)·ln(N). Gunanya untuk menimbang kecocokan model terhadap kompleksitasnya. Log-likelihood pada data uji juga dihitung.
3. **Metrik data uji** (sama seperti §8) untuk skenario {S, F}, {G1}, dan {S, F, G1}, untuk kedua model berdampingan.
4. **Posterior E0–E7 berdampingan.** Pada Model B, E4 dan E7 bisa berbeda karena F tidak lagi ter-d-separasi dari G3 oleh G1. Jelaskan alasannya.
5. **Kestabilan:** ulangi pembagian data dengan 10 seed berbeda (seed 0–9), lalu laporkan rata-rata ± simpangan baku dari log-loss uji dan macro-F1 kedua model pada skenario {S, F, G1}. Tujuannya menghindari klaim yang hanya bersandar pada satu kali pembagian data.

Kesimpulan ditulis secara jujur sesuai angka yang keluar. Model B belum tentu lebih baik di data uji karena sel kecil membuat estimasinya berisik. Model A tetap menjadi model utama, kecuali hasilnya jelas menunjukkan sebaliknya.

## 10. Etika & keterbatasan (poin untuk laporan)

- Data berasal dari dua sekolah di Portugal pada tahun 2005–2006, sehingga tidak bisa digeneralisasi ke konteks Indonesia.
- Model tidak boleh dipakai untuk melabeli atau mengambil keputusan atas siswa nyata.
- Arah DAG tidak menyatakan hubungan kausal.
- Diskretisasi menghilangkan informasi.
- `studytime` merupakan data laporan diri siswa.
- Ada nilai G3 = 0 yang ambigu.
- Model hanya punya 4 node, sehingga banyak faktor lain tidak ikut dimodelkan.
