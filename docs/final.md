# Penjelasan Lengkap `final.ipynb` (Siap Demo & Wawancara)

Dokumen ini menjelaskan isi [`final.ipynb`](../final.ipynb) secara urut **cell per cell** (`Cell 00`–`Cell 23`), arti setiap fungsi dan konsepnya dengan bahasa yang mudah dipahami, **alasan perbaikan** yang dilakukan dibanding notebook gabungan sebelumnya, serta **bekal tanya-jawab wawancara/sidang**.

> **Catatan:** `final.ipynb` dibuat ringkas (markdown hanya berisi judul bagian, komentar kode singkat) agar bersih saat dijalankan. Seluruh penjelasan konseptual dan justifikasi untuk wawancara dirangkum lengkap di dokumen ini.

---

## Gambaran Besar & Perbaikan Utama di `final.ipynb`

Alur pipeline di [`final.ipynb`](../final.ipynb) menyatukan pekerjaan **Orang 1 → Orang 2 → Orang 3 → Orang 4** dalam **24 sel** tanpa duplikasi:
1. **Orang 1 (Diagnosis & Warna):** Cek kerusakan citra → *Denoise* awal ringan → *Red-Channel Compensation* → *White Balance (Shades of Gray)*.
2. **Orang 2 (Denoising & Dehazing):** *Bilateral Denoising* + *UDCP & Guided Filter* (dibandingkan dengan Tanpa Denoise, NLM, Gaussian, serta `CLAHE_L`).
3. **Orang 3 (Multiscale Fusion):** Penajaman kanal kecerahan (`unsharp_L`) + Penggabungan Piramida Multi-Skala (`fusion`) + Penguatan warna tipis (`chroma_gain`).
4. **Orang 4 (Evaluasi Akhir):** Verifikasi *closed-loop*, ablasi, dan ekspor matriks/grafik (`save_matrix`, `save_sweep_curves`, `save_grid`).

### Apa saja yang diperbaiki dari notebook sebelumnya?
- **Tidak ada lagi sel dobel atau fungsi hilang:** Bagian 1–2 dan Bagian 3 tidak lagi ditumpuk dua kali, dan fungsi Orang 4 (`save_matrix`, `save_sweep_curves`, `save_grid`) sudah didefinisikan lengkap sehingga aman di-*Run All*.
- **Denoise dipindah ke awal sebelum White Balance:** Mencegah penguatan warna (*gain*) di Tahap 2 ikut memperbesar bintik *noise* pada citra mentah.
- **Metrik noise diseragamkan:** Semua bagian memakai satu standar *Wavelet Sigma* (`hitung_noise_sigma`) pada skala `[0, 1]` agar bisa dibandingkan langsung antar tahap.
- **Metrik non-sirkular & *closed-loop*:** Ditambahkan **`pasir_delta_ab`** (mengukur seberapa netral warna pasir—bukti bebas bias) dan **`mean_dark_channel`** (mengukur ulang ketebalan kabut di hasil akhir).
- **`t0` dinaikkan dari `0.1` → `0.25` & estimasi cahaya latar `A` diperbaiki:** Mencegah bayangan karang menghitam pekat (*clipping*) dan mencegah warna cahaya latar `A` tercampur dari piksel yang berbeda.
- **`unsharp_L` & `weights` fusion diperbaiki:** Penajaman dilakukan hanya di kanal kecerahan `L` (anti *color fringing*), peta bobot dinormalisasi `[0, 1]` lalu dikalikan secara seimbang, dan level piramida dinaikkan ke `5`.
- **Uji ablasi di Eksperimen 3:** Memisahkan `Fusion (Tanpa Chroma)` dan `Fusion + Chroma` agar perbandingan skor `UCIQE` adil.

---

## Penjelasan Cell per Cell

### Cell `00` (Markdown) & Cell `01` (Code) — Judul & Panel Parameter Utama
- **Tahap / Konsep:** *Modular Parameterization* (Pengaturan Parameter Terpusat).
- **Apa yang dilakukan:** Mengimpor pustaka (`numpy`, `cv2`, `matplotlib`, `pandas`, `skimage`) dan menaruh semua parameter dari Tahap 0 sampai Tahap 4 di satu sel teratas.
- **Nilai parameter penting & alasannya:**
  - `EARLY_DENOISE_D = 5`, `EARLY_SIGMA_C = 20`, `EARLY_SIGMA_S = 20`: *Denoise* awal yang lembut sebelum koreksi warna.
  - `ALPHA = 1.0`, `P_SOG = 6`: Setelan *Red Compensation* dan *Shades of Gray*.
  - `T0 = 0.25`: Batas bawah peta transmisi UDCP (diperbesar dari `0.1` agar pembagian tidak memperbesar nilai piksel hingga 10× lipat dan tidak menggelapkan karang).
  - `UNSHARP_AMOUNT = 0.8`, `PYR_LEVELS = 5`, `CHROMA_GAIN = 1.10`: Penajaman moderat, 5 lapisan piramida untuk transisi halus, dan penguatan warna tipis 10% agar tetap natural.

---

### Cell `02` (Markdown) & Cell `03` (Code) — Persiapan, Fungsi Bantu & Metrik Seragam
- **Tahap / Konsep:** Konversi Representasi Piksel & *No-Reference / Closed-Loop Image Quality Assessment*.
- **Penjelasan per fungsi:**
  - `to_f(img)` & `to_u8(img)`: Mengubah skala piksel `0–255` (`uint8`) ↔ `0.0–1.0` (`float64`) dengan pembulatan (`np.round`) agar tidak terjadi pemotongan nilai (*truncation*).
  - `load_rgb(path)` & `save(img, nama)`: Membaca/menyimpan gambar dengan membalik urutan `BGR ↔ RGB` khas OpenCV.
  - `show(items, ...)`: Menampilkan grid gambar beserta **histogram RGB 64-bin** di bawah tiap gambar.
  - `uciqe(rgb)`: Menilai kualitas foto bawah laut dari variasi warna, kontras kecerahan, dan kepekatan warna (*saturation*) di ruang `CIELAB`. **Makin tinggi makin baik.**
  - `epi(ref, enh)`: Mengukur kemiripan struktur tepi gambar hasil terhadap gambar pembandingnya. **Mendekati `1.0` berarti tepi terjaga tanpa artefak palsu.**
  - `hitung_cii(rgb_awal, rgb_akhir)`: Mengukur peningkatan kontras dibanding gambar awal (`> 1.0` berarti lebih kontras).
  - `hitung_noise_sigma(rgb)` & `noise_bg_sigma(rgb)`: Mengukur tingkat bintik *noise* (global maupun khusus 25% area air atas) dengan satu standar *wavelet* yang seragam. **Makin kecil makin bersih.**
  - `hitung_entropy(rgb)`: Mengukur kekayaan informasi/detail intensitas gambar (makin tinggi berarti variasi detail makin kaya, selama tidak didominasi noise).
  - `mean_dark_channel(rgb)`: Menghitung rata-rata *dark channel* G–B. Dipakai untuk mengecek ulang apakah kabut benar-benar turun setelah diproses (*closed-loop*). **Makin kecil makin bersih dari kabut.**
  - `pasir_delta_ab(rgb)`: Mengukur seberapa jauh warna area pasir (`CROPS["Pasir"]`) dari warna netral (`a*=128, b*=128`) di ruang `CIELAB`. **Makin kecil (mendekati 0), pasir makin netral/alami** — metrik ini tidak bergantung pada asumsi *Gray World* sehingga tidak sirkular.
  - `metrik_warna(rgb)`: Membungkus `R/G`, `B/G`, `Pasir_Δab`, `UCIQE`, dan `Noise_BG`.

---

### Cell `04` (Markdown) & Cell `05` (Code) — Diagnosis Degradasi (Orang 1)
- **Tahap / Konsep:** Diagnosis Berbasis Bukti (*Morphological Minimum Filter* & *2D Fourier Transform*).
- **Penjelasan per fungsi:**
  - `diagnosis(rgb, patch=15)`: Menghitung rata-rata RGB, rasio `R/G` dan `B/G`, peta kabut *Dark Channel (G,B)* dengan erosi kotak `15×15`, serta spektrum frekuensi *log-FFT*.
  - Menampilkan 4 panel diagnosis (`fig_diagnosis.png`) dan 3 potongan area kritis (`fig_crops.png`: karang depan, karang berkabut, dan pasir).

---

### Cell `06` (Markdown) & Cell `07` (Code) — Tahap 1–2: Denoise Awal, Red-Channel Compensation & White Balance (Orang 1)
- **Tahap / Konsep:** *Early Edge-Preserving Denoising*, *Point Operation* (Kompensasi Merah), dan *Minkowski White Balance*.
- **Penjelasan per fungsi:**
  - `denoise_bilateral(rgb, d, sc, ss)`: Menghaluskan bintik di area polos sambil menjaga batas tepi objek. Dipasang **sebelum** kompensasi warna agar saat warna merah dinaikkan dan dikalikan *gain* White Balance, bintik *noise* tidak ikut membesar.
  - `red_compensation(rgb, alpha)`: Memulihkan kanal Merah yang diserap air dengan meminjam informasi kanal Hijau, dibatasi oleh `(1 - R)` agar piksel terang tidak silau.
  - `gray_world(rgb)`: Pembanding klasik yang menyamakan rata-rata R, G, B menjadi abu-abu.
  - `shades_of_gray(rgb, p=6)`: Memakai norm pangkat-6 sehingga objek terang (karang/pasir) lebih menentukan warna cahaya daripada area air biru-hijau yang luas.
  - `naive_he(rgb)`: Meratakan histogram tiap kanal RGB secara terpisah (pembanding wajib Kasus 04).

---

### Cell `08` (Markdown) & Cell `09` (Code) — `[PEMBANDING TAHAP 1–2]` Gray World vs Shades of Gray vs Naive HE
- **Apa yang dilakukan:** Membandingkan visual + histogram (`fig_pembanding_tahap1_2.png`) dan tabel metrik (`R/G`, `B/G`, `Pasir_Δab`, `UCIQE`, `Noise_BG`) untuk melihat:
  - `Naive HE` merusak hue (warna jadi ungu) dan meledakkan `Noise_BG` meskipun skor `UCIQE`-nya tinggi.
  - `Shades of Gray (p=6)` menetralkan pasir (`Pasir_Δab` turun drastis dari citra asli) sambil mempertahankan nuansa air yang lebih alami dibanding `Gray World`.

---

### Cell `10` (Markdown) & Cell `11` (Code) — `[EKSPERIMEN 1]` Sweep Parameter `alpha` dan `p`
- **Apa yang dilakukan:** Menguji variasi `alpha` (`0, 0.5, 1.0, 1.5`) dengan `p=6`, lalu variasi `p` (`1, 2, 4, 6, 8`) dengan `alpha=1.0`, lengkap dengan tabel metrik (`Pasir_Δab`, `R/G`, `Noise_BG`) dan visualisasi grid (`fig_exp1.png`).

---

### Cell `12` (Markdown) & Cell `13` (Code) — Tahap 3: Denoising & Dehazing (`UDCP + Guided Filter`) (Orang 2)
- **Tahap / Konsep:** *Image Restoration* (Pembalikan Model Kabut Fisik) & *Edge-Preserving Smoothing*.
- **Penjelasan per fungsi:**
  - `guided_filter(I, p, r=40, eps=1e-3)`: Menghaluskan peta transmisi `p` mengikuti garis tepi citra panduan `I` agar kabut hilang mulus tanpa efek *halo* di pinggir karang.
  - `udcp(rgb, omega=0.85, t0=0.25, ...)`:
    - Menghitung *dark channel* dari kanal Hijau & Biru saja.
    - **Perbaikan estimasi `A`:** Dari `0.1%` piksel paling berkabut di *dark channel*, fungsi memilih **1 piksel tunggal yang paling terang** (`argmax(sum)`), bukan mengambil nilai maksimum secara terpisah dari piksel yang berbeda-beda (yang bisa menghasilkan warna cahaya latar palsu).
    - **Perbaikan `t0=0.25`:** Membatasi pembagian transmisi maksimal 4× agar bayangan karang tidak menjadi hitam pekat (*clipping*).
  - `clahe_L(rgb, ...)`: Pembanding peningkatan kontras lokal hanya pada kanal kecerahan `L` di ruang `CIELAB`.

---

### Cell `14` (Markdown) & Cell `15` (Code) — `[PEMBANDING DENOISING PRE-UDCP]`
- **Apa yang dilakukan:** Membandingkan **Tanpa Denoising** vs **Bilateral Filter** vs **Non-Local Means (NLM)** vs **Gaussian Blur** sebelum dan sesudah `udcp` dengan metrik `Noise σ Pre/Post`, `Dark Channel`, `CII`, `EPI`, dan `UCIQE`.
- **Inti temuan:** *Bilateral Filter* menjaga keseimbangan terbaik antara menekan amplifikasi *noise* saat UDCP dan mempertahankan ketajaman tepi (`EPI`) dibanding NLM dan Gaussian yang cenderung lebih memburamkan tekstur halus.

---

### Cell `16` (Markdown) & Cell `17` (Code) — `[EKSPERIMEN 2]` UDCP vs Pembanding `CLAHE_L`
- **Apa yang dilakukan:** Menguji `UDCP` (`omega` = `0.75, 0.85, 0.95`) melawan `CLAHE_L` (`clip` = `2, 4, 6`) menggunakan metrik `CII`, `Dark Channel`, `Noise σ`, `EPI`, dan `UCIQE`.
- **Inti temuan:** `CLAHE_L` menaikkan kontras (`CII`) sangat tinggi, tetapi tidak menurunkan `Dark Channel` (kabut di kejauhan tidak hilang) dan memicu `Noise σ` lebih tinggi dibanding `UDCP`.

---

### Cell `18` (Markdown) & Cell `19` (Code) — Tahap 4: Multiscale Fusion & Chroma Gain (Orang 3)
- **Tahap / Konsep:** *Luminance-Only Unsharp Masking*, *Normalized Weight Maps*, *5-Level Gaussian/Laplacian Pyramid Blending*, dan *Chromaticity Scaling*.
- **Penjelasan per fungsi & perbaikan penting:**
  - `unsharp_L(rgb, sigma=2.0, amount=0.8)`: Menajamkan detail **hanya pada kanal `L` (kecerahan)** di ruang `CIELAB`, tidak di RGB. Ini mencegah munculnya pinggiran warna pelangi (*color fringing*) dan memisahkan penajaman dari peregangan kontras ekstrem.
  - `_norm01(x)` & `weights(rgb)`:
    - Menghitung 3 peta skor (*Laplacian contrast*, *CIELAB Saliency*, *Exposedness*).
    - **Perbaikan penting:** Sebelum digabung, ketiganya **dinormalisasi dulu ke rentang `[0, 1]`** agar *Exposedness* tidak menenggelamkan skor ketajaman dan objek. Selain itu, citra dihaluskan tipis (`sigmaX=0.8`) sebelum *Laplacian* agar bintik *noise* tidak ikut menang, lalu ketiga bobot digabung dengan **perkalian** dan dihaluskan lagi dengan *Gaussian* agar transisi antar-area mulus.
  - `gauss_pyr(img, levels=5)` & `lap_pyr(img, levels=5)`: Memecah gambar menjadi 5 lapisan skala dari detail halus sampai pencahayaan kasar.
  - `fusion(img1, img2, levels=5)`: Menggabungkan `rgb_tahap3` (bersih dari noise) dan `unsharp_L` (tajam) di tiap lapisan piramida sesuai peta bobotnya, lalu merekonstruksinya kembali.
  - `chroma_gain(rgb, gain=1.10)`: Menguatkan kanal warna `a` dan `b` sebesar 10% dengan pembulatan rapi (`np.round`) agar warna hangat karang keluar secara alami.

---

### Cell `20` (Markdown) & Cell `21` (Code) — `[EKSPERIMEN 3]` Uji Komparasi & Ablasi Tahap 4
- **Apa yang dilakukan:** Membandingkan 5 skenario:
  1. `Unsharp L`
  2. `CLAHE_L`
  3. `Sekuensial (UDCP → Unsharp L → Chroma)`
  4. **`Fusion (Tanpa Chroma)`** — uji ablasi baru untuk membuktikan kualitas *fusion* murni tanpa bantuan `chroma_gain`.
  5. **`Fusion + Chroma (Final)`**
- Semua kandidat dievaluasi dengan `EPI vs Tahap 3`, `UCIQE`, `CII vs Asli`, `Pasir Δab`, dan `Noise σ`.

---

### Cell `22` (Markdown) & Cell `23` (Code) — Evaluasi Akhir, Verifikasi Closed-Loop & Export (Orang 4)
- **Tahap / Konsep:** Pelaporan Kuantitatif & Visual Terpadu.
- **Penjelasan per fungsi:**
  - `save_matrix(tahapan)`: Menghasilkan tabel ringkasan lintas tahap (`Asli → Red Comp → White Balance → Denoise + UDCP → Fusion Tanpa Chroma → Final + Chroma`) dan menyimpannya ke `hasil/matrix_evaluasi.csv`. Di sini terlihat pembuktian *closed-loop*: `Dark_Channel` turun (kabut berkurang), `Pasir_Δab` turun (pasir makin netral), `UCIQE` & `CII` naik, dan `Noise_σ` terkendali.
  - `save_sweep_curves(...)`: Menggambar 3 grafik tren perubahan metrik dari Eksperimen 1, 2, dan 3 ke `hasil/fig_sweep_curves.png`.
  - `save_grid(...)`: Menyimpan perbandingan visual + histogram seluruh tahap dari awal hingga akhir ke `hasil/fig_before_after_grid.png`.

---

## Bekal Tanya-Jawab Wawancara / Sidang

1. **Kenapa *Histogram Equalization* biasa di RGB merusak warna foto bawah laut?**
   - Karena kanal merah aslinya sangat sempit dan gelap. Jika tiap kanal R, G, B diratakan paksa secara terpisah, kanal merah diregangkan ekstrem sehingga rasio antar-warna berubah drastis (muncul warna ungu/magenta) dan bintik *noise* di area air langsung meledak.
2. **Kenapa *denoising* dipasang di awal dan sebelum *UDCP*?**
   - Proses *White Balance* mengalikan kanal merah dengan faktor pengali (*gain*), dan *UDCP* membagi piksel dengan peta transmisi `t(x)` yang kecil di area berkabut. Keduanya akan melipatgandakan *noise* jika tidak diredam dulu dengan filter yang menjaga tepi (*Bilateral Filter*).
3. **Kenapa `t0` di *UDCP* dinaikkan ke `0.25` (tidak `0.1`)?**
   - `t0 = 0.1` artinya bagian yang sangat berkabut bisa dikali hingga `1 / 0.1 = 10×`, yang memicu bintik kasar di air jauh dan membuat area gelap/bayangan karang terpotong menjadi hitam pekat. Dengan `0.25`, amplifikasi maksimal dibatasi `4×` sehingga lebih aman dan natural.
4. **Kenapa *Unsharp Masking* dilakukan di kanal `L` (CIELAB), bukan RGB?**
   - Menajamkan ketiga kanal RGB secara terpisah sering memunculkan tepi berwarna aneh (*color fringing*). Menajamkan hanya kanal kecerahan `L` membuat detail karang lebih tajam tanpa menggeser warnanya.
5. **Kenapa *Multiscale Fusion* memakai piramida 5 level dan bobot yang dinormalisasi lalu dikalikan?**
   - Penggabungan langsung di piksel memunculkan garis batas (*seam*/*halo*). Piramida 5 level mencampur pencahayaan secara mulus di level kasar dan mempertahankan tepi di level halus. Normalisasi `[0, 1]` dan perkalian bobot memastikan tidak ada satu kriteria (seperti *Exposedness*) yang menenggelamkan kriteria ketajaman (*Laplacian*) dan objek (*Saliency*).
6. **Bagaimana membuktikan hasil akhir memang lebih baik secara objektif (tidak hanya "katanya")?**
   - Kita tidak hanya mengandalkan `UCIQE` (karena `Naive HE` yang rusak pun bisa mendapat `UCIQE` tinggi). Kita membuktikannya secara *closed-loop* lewat: **`Pasir_Δab`** yang turun (warna pasir kembali netral), **`Dark_Channel`** yang turun (kabut benar-benar berkurang), **`CII` & `Entropy`** yang naik (kontras & detail meningkat), dan **`Noise_σ`** yang tetap terkendali, ditambah uji ablasi `Fusion` tanpa `chroma_gain`.
