# Alur Slide Presentasi — Kelompok 24, Topik 5 (12 slide)

Semua slide memakai Bahasa Indonesia, dengan koma desimal. Setiap slide wajib punya speaker notes (`<aside>`) berisi 3–5 kalimat yang menjelaskan apa yang diucapkan penyaji. Angka sudah diverifikasi; jangan menambah angka lain.

Arah visual: akademik dan tenang.
- Huruf judul **EB Garamond** (600), huruf teks **Public Sans** (400/600).
- Warna gelap `#1B2A41` (navy), terang `#F7F5F0`, latar kedua `#E9EEF2`.
- Aksen biru `#2F6690` untuk Lulus/positif dan oranye `#D9822B` untuk TidakLulus/risiko. Pasangan biru/oranye dipakai agar aman bagi penderita buta warna.
- Satu slide pernyataan beraksen (slide 10 atau 12) menggunakan latar navy.

## Slide per slide

1. **Sampul**
   - Judul: "Pemodelan Ketidakpastian Prestasi Akademik dengan Bayesian Network".
   - Subjudul: KOM1327 Kecerdasan Buatan — Proyek Akhir · Kelompok 24 · IPB University 2026/2027.
   - Anggota beserta NIM: Fatihza Raj Sandy T (M0403241167), Muhammad Anaqi (M0403241046), Muhammad Andhika P (M0403241055), Faqih Sahar R (M0403241165).

2. **Masalah & tujuan**
   - Pernyataan: prestasi siswa penuh ketidakpastian, jadi model perlu memberi *derajat keyakinan*, bukan label pasti.
   - 3 kartu tujuan:
     - Menyusun BN 4 node.
     - Mengestimasi CPT dan melakukan inferensi dengan evidence.
     - Memvalidasi dan menganalisis sensitivitas.
   - Catatan kecil: studi akademik, bukan alat keputusan untuk siswa nyata.

3. **Data**
   - UCI Student Performance (Cortez & Silva, 2008), file Bahasa Portugis: 649 siswa, CC BY 4.0. Dibagi menjadi 519 data latih dan 130 data uji (stratifikasi, seed 42).
   - Tabel 4 node beserta kategorinya:

     | Node | Sumber | Kategori |
     |---|---|---|
     | S | studytime | Rendah (<2 jam), Sedang (2–5 jam), Tinggi (>5 jam) |
     | F | failures | Tidak (0), Pernah (≥1) |
     | G1 | nilai periode 1 | Rendah (0–9), Sedang (10–13), Tinggi (14–20) |
     | G3 | nilai akhir | TidakLulus (<10), Lulus (≥10) |

   - Catatan: atribut sensitif (jenis kelamin, alamat) sengaja tidak dipakai.

4. **Struktur DAG (Model A)**
   - Gambar DAG secara native dengan kotak dan `x-connector`, bukan gambar PNG:
     - S di kiri atas, F di kanan atas, G1 di tengah, G3 di bawah.
     - Panah: S → G1, F → G1, G1 → G3.
   - Di samping gambar, 3 poin:
     - S dan F adalah informasi latar yang sudah ada sebelum G1.
     - G1 keluar sebelum G3, sehingga menjadi perantara.
     - Ada v-structure S → G1 ← F.
   - Kotak peringatan: "Arah panah adalah asumsi pemodelan, bukan klaim sebab-akibat."
   - Keterangan: 18 parameter bebas; G2 tidak dipakai karena hampir identik dengan G3.

5. **CPT & Laplace smoothing**
   - Rumus: P(x | pa) = (N(x, pa) + α) / (N(pa) + α·|X|), dengan α = 1.
   - Tabel P(G3 | G1):

     | G1 | P(TidakLulus) | P(Lulus) | Frekuensi mentah TL/L |
     |---|---|---|---|
     | Rendah | 0,551 | 0,449 | 69/56 |
     | Sedang | 0,044 | 0,956 | 11/260 |
     | Tinggi | 0,008 | 0,992 | 0/123 |

   - Sorotan: sel 0/123 akan bernilai 0 mutlak tanpa smoothing.
   - Semua baris CPT sudah dicek berjumlah 1.

6. **Inferensi prediktif: P(G3 = Lulus)**
   - Grafik batang horizontal, dibuat native dengan `div` yang lebarnya proporsional:

     | Kondisi | P(G3 = Lulus) |
     |---|---|
     | Tanpa evidence | 0,844 |
     | F = Pernah | 0,629 |
     | S = Tinggi, F = Tidak | 0,942 |
     | S = Rendah, F = Pernah | 0,557 |
     | G1 = Rendah | 0,449 |
     | G1 = Rendah + S = Tinggi + F = Tidak | 0,449 |

   - Sorotan pada dua batang terakhir yang sama: d-separation, yaitu begitu G1 diketahui, S dan F tidak menambah informasi.

7. **Penalaran diagnostik & *explaining away***
   - Kiri (diagnostik): diketahui G3 = TidakLulus, maka P(F = Pernah) naik dari 0,154 menjadi 0,365, dan P(S = Rendah) naik dari 0,341 menjadi 0,454.
   - Kanan (*explaining away*): P(S = Rendah) bernilai 0,341 tanpa evidence, menjadi 0,478 setelah G1 = Rendah, lalu turun ke 0,416 setelah ditambah F = Pernah. Tampilkan sebagai tiga angka besar berurutan dengan panah.
   - Kalimat kunci: riwayat gagal ikut "menjelaskan" G1 yang rendah, sehingga dugaan bahwa siswa kurang belajar melemah.

8. **Validasi & sensitivitas**
   - Validasi manual: P(G3 = Lulus | F = Pernah) dihitung dari 9 suku dan hasilnya 0,629394, sama dengan fungsi `query()` (selisih 0).
   - Sensitivitas α:
     - α = 0 membuat P(TL | G1 = Tinggi) = 0.
     - α = 10 menaikkan log-loss uji dari 0,2165 (pada α = 1) menjadi 0,2430.
     - α = 1 dipilih sebagai kompromi.
   - Perturbasi: ketika P(Lulus | G1 = Rendah) divariasikan dari 0,05 sampai 0,95, P(Lulus | S = Rendah, F = Pernah) bergerak dari 0,241 sampai 0,953. Artinya kesimpulan bersyarat pada CPT.
   - Boleh memakai gambar `laporan/gambar` (plot perturbasi) jika muat.

9. **Evaluasi pada data uji (n = 130)**
   - Tabel:

     | Model | Accuracy | Recall TL | Precision TL | Macro-F1 | Log-loss |
     |---|---|---|---|---|---|
     | Baseline (selalu Lulus) | 0,846 | 0 | 0 | 0,458 | 0,429 |
     | BN {S, F} | 0,846 | 0 | 0 | 0,458 | 0,379 |
     | BN {G1} = {S, F, G1} | 0,892 | 0,95 | 0,594 | 0,832 | 0,217 |

   - 2 pesan:
     - {S, F} tidak pernah memprediksi TL pada ambang 0,5 (profil terburuk 0,557), tetapi probabilitasnya lebih informatif daripada baseline.
     - G1 mendeteksi 19 dari 20 siswa TL, tetapi menghasilkan 13 alarm palsu.

10. **Eksperimen pembanding: Model A vs Model B (+ F → G3)**
    - Tabel:

      | | Model A | Model B |
      |---|---|---|
      | Parameter | 18 | 21 |
      | BIC | −1417,8 | −1418,1 |
      | Log-loss 10 seed | 0,238 ± 0,042 | 0,239 ± 0,037 |
      | Macro-F1 10 seed | 0,816 ± 0,047 | 0,734 ± 0,060 |

    - Pemicu eksperimen: sel G1 = Sedang, F = Pernah memiliki peluang lulus empiris 0,70, sedangkan Model A memprediksi 0,956 (n = 20).
    - Kesimpulan: **Model A dipertahankan.** Model B punya sel kecil (n = 20 dan n = 2), sehingga estimasinya berisik. Ini contoh *trade-off bias–variance*.

11. **Keterbatasan & etika**
    - Dua kolom.
    - Keterbatasan:
      - Diskretisasi menghilangkan informasi.
      - Model hanya 4 node.
      - Asumsi independensi bersyarat dilanggar sebagian.
      - Nilai G3 = 0 ambigu.
      - `studytime` adalah laporan diri siswa.
      - Data dari dua sekolah di Portugal tahun 2005–2006.
    - Etika:
      - Bukan alat untuk melabeli siswa.
      - Ada risiko *self-fulfilling prophecy*.
      - Arah DAG bukan hubungan kausal.
      - Atribut sensitif tidak dipakai.

12. **Kesimpulan & demo** (slide pernyataan berlatar navy)
    - 3 kesimpulan singkat:
      - BN 4 node menunjukkan penalaran prediktif, diagnostik, dan *explaining away* yang konsisten dan tervalidasi.
      - G1 adalah evidence paling informatif.
      - Struktur sederhana (Model A) lebih stabil daripada Model B.
    - Langkah demo notebook: input evidence → `query()` enumerasi → posterior → evaluasi.
    - Penutup: "Terima kasih".

## Sections di deck.json
- Pembuka: slide 1–3
- Model: slide 4–5
- Hasil: slide 6–10
- Penutup: slide 11–12
