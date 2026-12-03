# Alur Slide Laporan Awal — Kelompok 24, Topik 5 (12 slide)

Dosen meminta Laporan Awal berupa PPT yang **fokus pada pemahaman masalah dan metode**. Diunggah ke class paling lambat **Kamis 3 Des 2026 pukul 06.00**, lalu dipresentasikan Kamis/Jumat.

**Aturan isi:**
- **Tidak ada angka hasil model.** Yang tidak boleh muncul: posterior, nilai CPT hasil estimasi, accuracy/F1/log-loss, BIC, dan hasil Model A vs B.
- **Boleh muncul:** statistik deskriptif data (eksplorasi) dan rancangan eksperimen.
- **Gaya visual sama dengan dek Laporan Akhir.**
  - Huruf: EB Garamond (judul) dan Public Sans (teks).
  - Warna: navy `#1B2A41`, terang `#F7F5F0`, latar kedua `#E9EEF2`, biru `#2F6690`, oranye `#D9822B` (untuk teks `#A3540C`).
- **Teks dan angka:** Bahasa Indonesia, koma desimal, ukuran huruf minimal 24 px.
- **Speaker notes:** setiap slide punya 3–5 kalimat, diawali nama penyaji dalam kurung siku. Contoh: "[Fatihza] ...".

**Pembagian penyaji sesuai peran di panduan:**

| Peran | Penyaji | Tanggung jawab | Slide |
|---|---|---|---|
| A | Fatihza | Formulasi masalah, tinjauan metode, rancangan eksperimen | 1–4 |
| B | Anaqi | Data dan representasi input | 5–6 |
| C | Andhika | Implementasi algoritme | 7–9 |
| D | Faqih | Evaluasi, analisis, dokumentasi | 10–12 |

## Slide

1. **cover** (latar `alt`)
   - Eyebrow: "KOM1327 Kecerdasan Buatan — Laporan Awal".
   - Judul: "Pemodelan Ketidakpastian Prestasi Akademik dengan Bayesian Network".
   - Subjudul: "Pendahuluan dan Metode · Kelompok 24 · IPB University 2026/2027".
   - 4 kartu anggota. Isi tiap kartu: nama, NIM, lalu peran.
     - Fatihza Raj Sandy T · M0403241167 · A — Formulasi & rancangan eksperimen
     - Muhammad Anaqi · M0403241046 · B — Data & representasi input
     - Muhammad Andhika P · M0403241055 · C — Implementasi & pengujian
     - Faqih Sahar R · M0403241165 · D — Evaluasi & dokumentasi

2. **masalah** — Latar belakang & rumusan masalah
   - Pernyataan utama: "Kelulusan siswa dipengaruhi banyak faktor yang tidak teramati, jadi prediksinya selalu mengandung ketidakpastian."
   - Tiga kartu bernomor, berisi pertanyaan penelitian:
     1. **Struktur:** Bagaimana menyusun BN 4 node yang dapat dijustifikasi untuk waktu belajar, riwayat gagal, nilai awal, dan nilai akhir?
     2. **Inferensi:** Seberapa besar keyakinan tentang kelulusan berubah ketika evidence tertentu diketahui, baik dari sebab ke akibat (prediktif) maupun sebaliknya (diagnostik)?
     3. **Keandalan:** Seberapa valid hasil inferensi, dan seberapa sensitif terhadap asumsi estimasi CPT?
   - Catatan kecil di bawah: "Studi akademik, bukan alat keputusan untuk siswa nyata."

3. **io** — Formulasi input–output
   - Diagram alir horizontal dengan tiga kotak dan panah di antaranya:
     - **Input — evidence:** sebagian dari S, F, G1, G3 yang diketahui. Contoh: "F = Pernah".
     - **Bayesian Network:** struktur DAG + CPT, inferensi enumerasi.
     - **Output — distribusi posterior:** peluang tiap kategori variabel yang ditanya. Contoh: "P(G3 = Lulus | F = Pernah)".
   - Di bawah diagram, dua kartu:
     - **Prediktif:** dari latar ke hasil. Contoh: diketahui S dan F, tanya G3.
     - **Diagnostik:** dari hasil ke latar. Contoh: diketahui G3 = TidakLulus, tanya F dan S.
   - Callout biru: "Tidak semua variabel harus diketahui. Variabel tanpa evidence dimarginalkan."

4. **kenapa-bn** — Mengapa Bayesian Network
   - Empat kartu dalam grid 2×2:
     - **Ketidakpastian eksplisit:** output berupa peluang, bukan label tunggal.
     - **Penalaran dua arah:** satu model yang sama melayani pertanyaan prediktif dan diagnostik.
     - **Evidence parsial:** tetap bisa menjawab walau sebagian variabel tidak diketahui.
     - **Mudah diperiksa:** graf dan tabel CPT bisa dibaca serta dihitung ulang dengan tangan.
   - Callout oranye: "Batasan topik: maksimal 4 node, 2–3 kategori per node, DAG tetap dan dijustifikasi, bukan klaim kausal."

5. **data** — Data & eksplorasi awal (latar `alt`)
   - Tiga angka besar:
     - 649: siswa (file Bahasa Portugis)
     - 0: nilai hilang
     - 15,4%: TidakLulus, yaitu 100 siswa dengan G3 < 10. Tampilkan dengan warna oranye.
   - Tiga temuan dan dampaknya (dalam bentuk tabel atau baris):
     - 15 siswa memiliki G3 = 0, kemungkinan tidak ikut ujian. Mereka tetap dihitung TidakLulus dan dicatat sebagai keterbatasan.
     - Korelasi G2–G3 adalah 0,92, sedangkan G1–G3 0,83. Karena itu G2 tidak dipakai: G2 hampir identik dengan G3 sehingga tidak memberi wawasan baru.
     - Kombinasi waktu belajar tinggi dan pernah gagal hanya ada 10 siswa. Sel CPT bisa kosong, sehingga perlu smoothing.
   - Sumber kecil: "UCI Student Performance, Cortez & Silva (2008), CC BY 4.0. File Portugis dipilih karena barisnya lebih banyak (649 vs 395 pada Matematika)."

6. **diskretisasi** — Pemilihan variabel & diskretisasi (latar `alt`)
   - Tabel:

     | Node | Kolom asal | Kategori | Alasan batas |
     |---|---|---|---|
     | S | studytime | Rendah (1), Sedang (2), Tinggi (3–4) | Kode 3 dan 4 digabung karena jarang (97 dan 35 siswa) |
     | F | failures | Tidak (0), Pernah (≥1) | Ada atau tidak ada riwayat gagal |
     | G1 | nilai periode 1 | Rendah (0–9), Sedang (10–13), Tinggi (14–20) | Mengikuti skala 0–20, dengan 10 sebagai ambang lulus |
     | G3 | nilai akhir | TidakLulus (<10), Lulus (≥10) | Ambang lulus di Portugal |

   - Dua callout berdampingan:
     - Biru: "Batas ditetapkan dari makna variabel sebelum melihat data uji, sehingga tidak ada kebocoran."
     - Biasa: "Pembagian data 80/20 dengan stratifikasi G3 dan seed 42 menghasilkan 519 data latih dan 130 data uji. CPT hanya diestimasi dari data latih."

7. **dag** — Struktur DAG yang diusulkan
   - Gunakan ulang gambar DAG dari dek Laporan Akhir: node S, F, G1, G3 dengan x-connector, koordinatnya sama persis.
   - Tiga poin:
     - S dan F adalah informasi latar yang sudah ada sebelum G1.
     - G1 keluar sebelum G3, sehingga menjadi perantara.
     - Ada v-structure S → G1 ← F, yang memungkinkan *explaining away*.
   - Callout oranye: "Arah panah adalah asumsi pemodelan, bukan klaim sebab-akibat."
   - Teks kecil: "18 parameter bebas: P(S) 2 + P(F) 1 + P(G1 | S, F) 12 + P(G3 | G1) 3."
   - Catatan asumsi: "Asumsi: G3 independen terhadap S dan F jika G1 diketahui. Asumsi ini akan diuji."

8. **cpt** — Estimasi CPT dengan Laplace smoothing (latar `alt`)
   - Rumus dalam kotak `.formula`: P(x | pa) = (N(x, pa) + α) / (N(pa) + α · |X|), dengan α = 1.
   - Tiga kartu "masalah → solusi":
     - **Masalah:** sel tanpa data menghasilkan peluang 0 mutlak, sehingga posterior jadi ekstrem dan log-loss menjadi ∞.
     - **Solusi:** tambahkan α ke setiap hitungan. Sel kosong tetap mendapat peluang kecil.
     - **Pemeriksaan:** setiap baris CPT harus berjumlah 1 (dicek otomatis).
   - Catatan: "Nilai α akan diuji sensitivitasnya: 0 sampai 10."

9. **inferensi** — Inferensi eksak dengan enumerasi
   - Rumus joint di kotak `.formula`: P(S, F, G1, G3) = P(S) · P(F) · P(G1 | S, F) · P(G3 | G1), yaitu 36 sel.
   - Tiga langkah sebagai chip berurutan dengan panah: Saring sesuai evidence → Jumlahkan (marginalisasi) → Normalisasi.
   - Tabel 8 skenario evidence yang direncanakan, dengan huruf 24–26 px:

     | ID | Evidence | Ditanya | Tujuan |
     |---|---|---|---|
     | E0 | — | P(G3), P(G1) | Prior |
     | E1 | F = Pernah | P(G3) | Prediktif |
     | E2 | S = Tinggi, F = Tidak | P(G3) | Profil paling mendukung |
     | E3 | S = Rendah, F = Pernah | P(G3) | Profil paling berisiko |
     | E4 | G1 = Rendah | P(G3) | Evidence di perantara |
     | E5 | G3 = TidakLulus | P(F), P(S) | Diagnostik |
     | E6 | G1 = Rendah → + F = Pernah | P(S) | *Explaining away* |
     | E7 | S = Tinggi, F = Tidak, G1 = Rendah | P(G3) | d-separation |

   - Jika ruang terlalu sempit, chip langkah boleh dihilangkan, tetapi tabel harus tetap ada. Ruang tersedia 824 px: judul sekitar 70 px, rumus sekitar 110 px, tabel 9 baris × sekitar 55 px ≈ 500 px.

10. **eksperimen** — Rancangan validasi & evaluasi
    - Tiga kartu:
      - **Validasi manual:** P(G3 = Lulus | F = Pernah) dihitung dengan tangan dari 9 suku (3 S × 3 G1). Hasilnya harus sama dengan fungsi `query()`, dengan selisih < 10⁻¹².
      - **Sensitivitas:** α ∈ {0; 0,1; 0,5; 1; 2; 5; 10}. Lalu perturbasi P(G3 = Lulus | G1 = Rendah) dari 0,05 sampai 0,95 untuk melihat dampaknya pada posterior.
      - **Evaluasi data uji:** tiga skenario evidence {S, F}, {G1}, dan {S, F, G1}. Baseline: selalu menebak Lulus. Metrik: accuracy, precision/recall/F1 TidakLulus, macro-F1, log-loss, Brier.
    - Dua callout:
      - Oranye: "Kelas TidakLulus hanya sekitar 15%, sehingga accuracy saja menyesatkan. Fokus pada recall TidakLulus dan log-loss."
      - Biru: "Eksperimen pembanding: uji asumsi G3 ⫫ F | G1. Jika dilanggar, bandingkan dengan Model B (+ F → G3) memakai BIC dan 10 seed pembagian data."

11. **etika** — Keterbatasan & etika (latar `alt`)
    - Dua kolom, seperti di dek Laporan Akhir.
    - Keterbatasan yang diantisipasi:
      - Diskretisasi menghilangkan informasi.
      - Model hanya 4 node.
      - Asumsi independensi bersyarat mungkin dilanggar.
      - Nilai G3 = 0 ambigu.
      - studytime adalah laporan diri siswa.
      - Data dari dua sekolah di Portugal tahun 2005–2006.
    - Etika:
      - Bukan alat untuk melabeli siswa.
      - Ada risiko *self-fulfilling prophecy*.
      - Arah DAG bukan hubungan kausal.
      - Atribut sensitif (jenis kelamin, alamat) tidak dipakai.
      - Penggunaan AI generatif diungkapkan di laporan.

12. **penutup** — Rencana kerja & penutup (latar `dark`, slide pernyataan)
    - Judul: "Rencana kerja menuju Laporan Akhir".
    - Tiga kartu linimasa berurutan:
      - **Pekan 1 · 26–30 Nov:** desain, yaitu topik, peran, rumusan masalah, eksplorasi data, dan rancangan metode. Beri tanda "Selesai".
      - **Pekan 2 · 1–6 Des:** implementasi, yaitu notebook, pengujian fungsional, baseline, dan eksperimen pertama.
      - **Pekan 3 · 7–12 Des:** finalisasi, yaitu eksperimen final, analisis, laporan, presentasi, dan demo.
    - Penutup besar: "Terima kasih — kami menantikan masukan Ibu."
