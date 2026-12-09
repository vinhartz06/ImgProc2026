# Ringkasan Masalah — Tugas Akhir Kelompok 4 (Kasus 04: Terumbu Karang Bawah Laut)

Pipeline yang dianalisis: Red Compensation → Shades of Gray → Bilateral + UDCP → Multiscale Fusion + Chroma Gain.
Temuan diurutkan dari yang paling urgent. Dasar analisis: pembacaan kode notebook dan pengamatan visual pada gambar hasil tiap tahap (notebook tidak dijalankan ulang).

| Tingkat | Poin | Ringkasan |
|---|---|---|
| 🔴 Kritis | 1–6 | Menyimpang dari prinsip image processing |
| 🟠 Tinggi | 7–10 | Metodologi eksperimen dan kualitas kode |
| 🟡 Sedang | 11–17 | Perbaikan kualitas dan kelengkapan |

---

## 🔴 KRITIS

### 1. Evaluasi sirkular, metrik tidak bisa membuktikan klaim
- **R/G → 1 sebagai target** adalah asumsi Gray World itu sendiri. Koreksi dinilai dengan kriteria yang dioptimasinya, jadi α=1 "terbaik" karena memang dipilih lewat R/G. Pasir (yang seharusnya netral) tidak dipakai sebagai pseudo-ground-truth.
- **UCIQE dipakai sebagai bukti sukses** (0,25 → 0,35), padahal Bagian 1 sendiri menyimpulkan UCIQE tidak mengukur kebenaran warna.
- **EPI dihitung terhadap citra dari pipeline sendiri**, sehingga fusion otomatis tinggi. Klaim "EPI vs Asli turun bukan karena rusak" tidak bisa dibantah.
- **Noise σ tidak dinormalisasi** terhadap sinyal. Kontras naik otomatis menaikkan σ, dan detail yang dipertajam terhitung sebagai noise.

### 2. Hasil akhir tidak sesuai klaim "natural"
- Final gelap, histogram R dan B menumpuk di 0 (clipping), pasir menjadi kuning-oranye pekat, air bagian atas penuh bintik berwarna.
- R/G turun dari **0,988 (setelah WB) menjadi 0,778 (final)**: dehazing membatalkan sebagian koreksi warna, tetapi kesimpulan hanya membandingkan dengan citra asli (0,294).

### 3. Urutan denoise salah
Notebook berargumen bahwa gain WB memperbesar noise, tetapi denoise baru dilakukan setelah red comp dan WB. Setelah UDCP (pembagian 1/t) dan unsharp tidak ada denoise lagi. Prinsip: denoise sebelum operasi yang memperkuat noise; unsharp harus noise-aware.

### 4. Model fisik dijalankan di ruang non-linear
Model I = Jt + A(1−t), WB, dan kompensasi atenuasi berlaku di *linear light*, tetapi nilai gamma-encoded sRGB dipakai langsung. Linearkan dulu, proses, lalu encode ulang.

### 5. Fusion tidak sesuai prinsipnya
- Kedua input berasal dari sumber yang sama (citra dan versi unsharp-nya), jadi ini sharpening berbobot, bukan fusion dua koreksi berbeda.
- Bobot **dijumlah, bukan dikalikan**, dengan skala timpang: exposedness (0–1) mengalahkan Laplacian dan saliency (~0,01–0,1).
- Bobot Laplacian dihitung dari citra yang sudah dipertajam, sehingga noise ikut "menang".
- Hanya 4 level piramida dan bobot tidak dihaluskan.

### 6. UDCP dipakai tanpa memeriksa asumsinya
- Pasir terang melanggar dark channel prior (dianggap kabut, lalu digelapkan).
- `t0 = 0,1` terlalu rendah (amplifikasi hingga 10×).
- Estimasi A: max per kanal dari 0,1% piksel bisa berasal dari piksel berbeda, dan memakai kanal R sintetis.
- Satu peta t untuk semua kanal, padahal atenuasi tiap kanal berbeda.
- Hasil di-clip tanpa pemulihan eksposur, sehingga bayangan menghitam.

---

## 🟠 TINGGI

### 7. Eksperimen tidak adil atau confounded
- Chroma gain hanya diterapkan ke Fusion, sementara UCIQE memberi skor pada saturasi. Tidak ada ablasi "Fusion tanpa chroma".
- Gaussian, NLM, dan bilateral tidak disetarakan kekuatannya. EPI (korelasi Laplacian) secara bawaan menghukum semua smoothing.
- Pemilihan ω=0,85 dan α=1 dibenarkan secara visual, tanpa metrik (metrik justru memilih ω=0,95).
- Parameter inti tidak diuji: unsharp amount/sigma, PYR_LEVELS, CHROMA_GAIN, patch, r, eps, t0, parameter bilateral.
- α dan p diuji satu-satu (bukan grid) dan hanya pada satu citra.

### 8. Tidak ada closed-loop
Dark channel dan FFT hanya dihitung pada citra asli. Tidak pernah dihitung ulang pada hasil untuk membuktikan kabut berkurang.

### 9. Diagnosis lemah
- "99,8% energi FFT di frekuensi rendah" berlaku untuk hampir semua citra alami (spektrum 1/f), dan FFT dilakukan tanpa windowing. Tanpa pembanding citra jernih, ini bukan bukti kabut.
- "Dark channel citra jernih ≈ 0" tidak berlaku untuk kanal G–B bawah air.
- Gradien atas–bawah (0,59 vs 0,36) tercampur dengan isi scene (air vs pasir).

### 10. Bug dan kebersihan kode
- Sel evaluasi Orang 4 memanggil `rgb_wb` dan `rgb_dehazed` yang tidak pernah didefinisikan. Fallback `glob` bisa memuat file yang salah (mis. `tahap2a_gray_world.png`, atau `exp2_komparasi_udcp.png` yang sebenarnya gambar figure).
- `save_matrix`, `save_sweep_curves`, `save_grid`, `_to_u8` tidak ada definisinya di notebook (kemungkinan hanya jalan karena sisa runtime Colab; error jika Run All).
- Sweep CLAHE dilakukan pada metode yang tidak dipakai di pipeline final, dan label "CLAHE + Sharpen" salah (yang dipakai Fusion).
- `from google.colab import drive` tanpa guard, ada sel duplikat yang nyasar menjadi teks, dan `T0` dipakai untuk dua hal berbeda (DataFrame dan konstanta).

---

## 🟡 SEDANG

### 11. Unsharp pada RGB
Menyebabkan color fringing; sebaiknya diterapkan pada kanal L saja. `unsharp_norm` juga menyelipkan percentile stretch global di dalam fungsi sharpen, sehingga tanggung jawabnya tercampur.

### 12. Chroma gain global dan kuantisasi berulang
Chroma gain ikut menguatkan sisa cast di area air. `lab.astype(np.uint8)` memotong, tidak membulatkan. Konversi uint8 ↔ float yang berulang menambah kuantisasi dan banding.

### 13. Red compensation memakai statistik global
Meminjam G secara non-linear membawa haze dan noise G ke R. Mean global didominasi air yang luas. Perbaikan: estimasi iluminan dari area non-air atau yang depth-aware.

### 14. Forward scattering (blur) tidak ditangani
Judulnya restoration, tetapi tidak ada deblur atau estimasi PSF. Unsharp bukan restorasi.

### 15. Asumsi noise tidak diverifikasi
Bintik di air jauh kemungkinan partikel tersuspensi atau artefak kompresi, bukan noise Gaussian sensor. Estimator wavelet dan bilateral (d=7, σ=35) mengasumsikan hal lain.

### 16. Satu citra saja
Tidak ada uji robustness dan tidak ada metrik no-reference lain (UIQM, entropi, NIQE/PIQE).

### 17. Definisi noise tidak konsisten
Bagian 1 memakai Immerkaer (skala 0–255, ≈0,9); Bagian 3 memakai wavelet (skala 0–1, ≈0,005). Angkanya tidak bisa dibandingkan lintas bagian.

---

## Prioritas perbaikan jika waktu terbatas

| Urutan | Perbaikan | Poin terkait |
|---|---|---|
| a | Pindahkan denoise ke awal pipeline | 3 |
| b | Naikkan `t0` ke 0,2–0,3 | 6 |
| c | Tambah metrik non-sirkular (a\*, b\* pasir atau UIQM) dan hitung ulang dark channel pada hasil | 1, 8 |
| d | Perbaiki bobot fusion (dikalikan, skala dinormalisasi) | 5 |
| e | Rapikan sel evaluasi Orang 4 (variabel dan fungsi hilang) | 10 |
