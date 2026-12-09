# Penjelasan Lengkap `jadisatu.ipynb` (Cell per Cell — Siap Demo & Wawancara)

Dokumen ini menjelaskan seluruh isi [`jadisatu.ipynb`](../jadisatu.ipynb) (**Cell `00` sampai Cell `39`**) dengan bahasa yang mudah dipahami, dilengkapi **konsep & rumus Image Processing**, **rincian setiap parameter di Cell `01`**, serta **analisis hasil angka nyata** yang keluar di notebook.

---

## Gambaran Besar Pipeline
Foto bawah laut (`misty_teal_coral_reef_seascape.png`) mengalami 3 kerusakan: **warna biru-hijau pekat** (cahaya merah diserap air), **kabut kekeruhan** (*backscattering*), dan **kontras/detail lemah**. Pipeline memperbaikinya dalam 4 tahap berurutan:
1. **Orang 1 (Diagnosis & Tahap 1–2):** Memulihkan kanal merah & menetralkan warna cahaya.
2. **Orang 2 (Tahap 3):** Membersihkan *noise* & mengangkat kabut air.
3. **Orang 3 (Tahap 4):** Menajamkan tepi pada kecerahan & menggabungkan gambar secara multi-skala (*Multiscale Fusion*) + penguatan warna tipis.
4. **Orang 4 (Evaluasi):** Memverifikasi hasil lintas tahap (*closed-loop*), membuat kurva *sweep*, dan menyimpan grid perbandingan.

---

## Cell `00` (Markdown) & Cell `01` (Code) — Judul & Panel Parameter Utama
- **Konsep:** *Modular Parameterization* (menyatukan seluruh konfigurasi agar mudah diubah saat *live demo* tanpa mengacak kode inti).
- **Rincian Setiap Parameter:**

| Parameter | Nilai | Dipakai di Cell | Fungsinya | Kenapa Dapat Angka Ini? |
|---|---:|---|---|---|
| `ALPHA` | `1.0` | Cell `14`, `19` | Kekuatan pengisian ulang kanal Merah dari kanal Hijau. | **Hasil Eksperimen 1 (Cell `19`):** `1.0` menghasilkan `R/G = 0.988` (seimbang) tanpa kemerahan berlebih (`1.5` jadi `1.001`). |
| `P_SOG` | `6` | Cell `14`, `16` | Orde pangkat Minkowski pada *Shades of Gray*. | **Hasil Eksperimen 1 (Cell `19`):** `p=6` menyeimbangkan kenetralan pasir (`Pasir_Δab = 13.36`) sambil menjaga nuansa air (`B/G = 0.926`). |
| `BILATERAL_D` | `7` | Cell `24` | Diameter kotak tetangga pada *Bilateral Filter* (`7×7` px). | Nilai moderat: cukup luas meredam bintik air, cukup kecil agar tekstur karang tidak halus berlebihan. |
| `SIGMA_COLOR` | `35` | Cell `24` | Batas toleransi beda warna agar piksel ikut dirata-ratakan. | Nilai standar (`35/255`): area air yang warnanya mirip dihaluskan, tepi karang yang warnanya kontras dilewati. |
| `SIGMA_SPACE` | `35` | Cell `24` | Jarak pengaruh spasial *Bilateral Filter*. | Disamakan dengan `SIGMA_COLOR` agar pelicinan area air jauh merata. |
| `NLM_H` | `5` | Cell `24` | Kekuatan filter pembanding *Non-Local Means*. | Nilai ringan standar OpenCV untuk pembanding *denoising* yang adil. |
| `GAUSS_SIGMA` | `1.2` | Cell `24` | Lebar blur pada pembanding *Gaussian Blur*. | Nilai standar blur ringan untuk menunjukkan efek hilangnya tepi pada filter linear biasa. |
| `OMEGA` | `0.85` | Cell `24`, `27` | Persentase kabut yang diangkat oleh *UDCP* (`85%`). | **Hasil Eksperimen 2 (Cell `27`):** `0.85` mengangkat kabut signifikan (`Dark Channel = 0.1951`) tanpa membuat bayangan karang menghitam pekat seperti `0.95`. |
| `T0` | `0.25` | Cell `24`, `27` | Batas bawah peta transmisi (`t(x)` tidak boleh `< 0.25`). | Dinaikkan dari `0.1` ke `0.25` agar pembagian `1/t(x)` maksimal hanya `4×` (mencegah amplifikasi 10× dan bayangan *clipping* ke hitam). |
| `PATCH_UDCP` | `15` | Cell `24`, `27` | Ukuran kotak (`15×15` px) untuk mencari *dark channel*. | Standar literatur DCP/UDCP pada gambar resolusi `~1000 px`. |
| `GF_RADIUS` | `40` | Cell `24`, `27` | Radius jendela *Guided Filter* (`81×81` px). | Cukup lebar untuk menghaluskan peta transmisi kotak-kotak `15×15` mengikuti tepi karang. |
| `GF_EPS` | `1e-3` | Cell `24`, `27` | Faktor regularisasi *Guided Filter*. | Standar literatur agar area datar tetap halus dan tepi tajam tetap terkunci. |
| `CLAHE_CLIP` | `2.0` | Cell `27`, `33` | Batas penguatan kontras pembanding `CLAHE_L`. | Nilai konservatif standar CLAHE agar tidak terlalu ber-noise dibanding `clip=4` atau `6`. |
| `UNSHARP_SIGMA` | `2.0` | Cell `33` | Radius Gaussian blur pada *Unsharp Masking*. | Menajamkan detail karang skala `~2 px` tanpa menimbulkan *halo* lebar. |
| `UNSHARP_AMOUNT` | `1.0` | Cell `33` | Pengali kekuatan detail pada *Unsharp Masking*. | Kekuatan 100% (*standard high-boost*) sebelum digabung lewat piramida. |
| `PYR_LEVELS` | `4` | Cell `33` | Jumlah lapisan piramida Gaussian/Laplacian. | Untuk citra `1024×1536`, 4 level memecah skala hingga `128×192`, cukup untuk mencampur pencahayaan secara mulus. |
| `CHROMA_GAIN` | `1.12` | Cell `33` | Penguatan kepekatan warna di CIELAB (`+12%`). | Nilai konservatif agar warna hangat karang keluar tanpa memicu *over-saturation*. |

---

## Cell `02` (Markdown) & Cell `03`–`07` (Code) — Persiapan, Fungsi Bantu & Metrik Evaluasi

### Cell `03` (Code): Konversi & File I/O
- `to_f(img)` & `to_u8(img)` / `_to_u8`: Mengubah skala piksel antara `uint8` `[0, 255]` dan `float64` `[0, 1]` memakai `np.round` (pembulatan, bukan pemotongan). *Konsep (`2_Pixel.pptx`):* Representasi intensitas piksel aman untuk operasi aritmatika.
- `load_rgb(path)` & `save(img, nama)`: Membaca/menyimpan PNG dengan membalik urutan `BGR ↔ RGB` khas OpenCV.

### Cell `04` (Code): Visualisasi
- `show(items, ...)`: Menampilkan grid gambar beserta **histogram RGB 64-bin** di bawah tiap gambar dan menyimpannya ke `hasil/`. *Konsep (`3_HistogramEqualization.pptx`):* Analisis distribusi intensitas tiap kanal warna.

### Cell `05` (Code): Metrik Kualitas Citra (`uciqe`, `epi`, `hitung_cii`)
- **`uciqe(rgb)`** (*Underwater Color Image Quality Evaluation*):
  - *Bahasa awam:* Menilai kualitas foto bawah laut dari seberapa kaya variasi warnanya, seberapa lebar kontras terang-gelapnya, dan seberapa hidup saturasinya.
  - *Konsep & Rumus (`10_Image_Quality_Metrics.pptx`, `8_Color_Image_Processing_Techniques.pptx`):* Ruang warna **CIELAB** (memisahkan kecerahan `L` dan kromatisitas `a, b`):
    $$\text{UCIQE} = 0.4680\,\sigma_c + 0.2745\,\text{con}_L + 0.2576\,\mu_s$$
    di mana $\sigma_c$ = standar deviasi chroma $\sqrt{a^2+b^2}$, $\text{con}_L$ = rentang persentil 99%–1% kanal `L`, dan $\mu_s$ = rata-rata saturasi.
- **`epi(ref, enh)`** (*Edge Preservation Index*):
  - *Bahasa awam:* Mengukur seberapa mirip garis tepi gambar hasil dengan gambar referensinya (`1.0` = tepi terjaga persis).
  - *Konsep & Rumus (`4_Linear_Spatial_Filtering.pptx`):* **Korelasi Pearson pada respon filter Laplacian 2D** ($\nabla^2 I$, turunan kedua untuk mendeteksi tepi) antara citra referensi dan hasil.
- **`hitung_cii(rgb_awal, rgb_akhir)`** (*Contrast Improvement Index*):
  - *Bahasa awam:* Mengukur seberapa besar kontras meningkat dibanding gambar asli (`> 1` berarti lebih kontras).
  - *Konsep & Rumus:* Rasio standar deviasi intensitas *grayscale*: $\text{CII} = \sigma(I_{\text{akhir}}) / \sigma(I_{\text{awal}})$.

### Cell `06` (Code): Metrik Noise, Closed-Loop & Kenetralan Pasir
- **`hitung_noise_sigma(rgb)` & `noise_bg(rgb)`**:
  - *Bahasa awam:* Mengukur tingkat bintik *noise* di seluruh gambar (`hitung_noise_sigma`) dan khusus di 25% area air atas (`noise_bg`).
  - *Konsep (`6_UnderstandingImageNoise.pptx`):* **Wavelet-based Noise Estimator** (`estimate_sigma` Donoho–Johnstone) pada skala `[0, 1]`, diseragamkan di seluruh notebook.
- **`mean_dark_channel(rgb)`**:
  - *Bahasa awam:* Mengukur rata-rata ketebalan kabut di gambar untuk mengecek ulang apakah kabut benar-benar turun (*closed-loop*).
  - *Konsep (`7_Morphological_Image_Processing.pptx`):* Operasi **Erosi Morfologi** (minimum filter) pada kanal G & B.
- **`pasir_delta_ab(rgb)`**:
  - *Bahasa awam:* Mengukur seberapa jauh warna area pasir (`CROPS["Pasir"]`) dari warna abu-abu/netral. Makin kecil, pasir makin netral alami.
  - *Konsep:* Jarak Euclidean di bidang kromatisitas CIELAB: $\Delta_{ab} = \sqrt{(\bar{a}^* - 128)^2 + (\bar{b}^* - 128)^2}$.
- **`metrik_warna(rgb)`**: Membungkus `R/G`, `B/G`, `Pasir_Δab`, `UCIQE`, dan `Noise_BG`.

### Cell `07` (Code): Muat Citra
- Memuat `misty_teal_coral_reef_seascape.png` berukuran `(1024, 1536, 3)` ke `rgb0`.

---

## Cell `08`–`11` — `[ANALISIS AWAL — ORANG 1]` Diagnosis Degradasi
- **Cell `09` (`diagnosis`):**
  - *Konsep (`7_Morphological_Image_Processing.pptx`, `5_FreqDomain.pptx`):* Statistik RGB, **Erosi Morfologi** (`cv2.erode` pada `min(G, B)` untuk mendeteksi kabut), dan **2D Fast Fourier Transform (`fft2`)** untuk melihat tumpukan energi di frekuensi rendah.
  - *Output:* `Mean RGB = [42.8, 145.8, 130.4] | R/G = 0.294 | B/G = 0.894 | Dark = 0.475`.
- **Cell `10` & `11` (Visualisasi + Hasil):** Menampilkan 4 panel diagnosis (`fig_diagnosis.png`) dan 3 *crop* area kritis (`fig_crops.png`), membuktikan atenuasi merah parah (`R/G = 0.294`), kabut merata (`Dark = 0.475`), dan energi menumpuk di pusat FFT.

---

## Cell `12`–`20` — Tahap 1–2 (Orang 1): Koreksi Warna & Eksperimen 1

### Cell `13` (Code): Definisi Fungsi Koreksi Warna
- **`red_compensation(rgb, alpha=1.0)`** (*Point Operation*, `2_Pixel.pptx`):
  - Memulihkan kanal Merah menggunakan struktur kanal Hijau:
    $$I_r'(x) = I_r(x) + \alpha (\bar{I}_g - \bar{I}_r)(1 - I_r(x)) I_g(x)$$
  - Faktor $(1 - I_r)$ mencegah piksel yang sudah terang mengalami *clipping*.
- **`gray_world(rgb)`**: Mengalikan tiap kanal dengan `mean(rgb) / mean(kanal)` agar rata-rata R, G, B sama.
- **`shades_of_gray(rgb, p=6)`** (*Minkowski Norm White Balance*, `8_Color_Image_Processing_Techniques.pptx`):
  - Mengestimasi warna iluminasi memakai norm pangkat-$p$: $e_c = (\text{mean}(I_c^p))^{1/p}$, lalu menyamakan gain antar kanal. Piksel terang lebih dominan daripada air gelap.
- **`naive_he(rgb)`** (*Histogram Equalization*, `3_HistogramEqualization.pptx`): Meratakan CDF intensitas R, G, B secara terpisah dengan `cv2.equalizeHist`.

### Cell `14`–`17`: Eksekusi & `[PEMBANDING TAHAP 1–2]`
- **Hasil Aktual (Cell `16` & `17`):**
  - `Naive HE`: `UCIQE` tertinggi (`0.4269`), tetapi `Noise_BG` meledak ~4× (`0.00451` → `0.01664`) dan warna rusak jadi ungu/magenta.
  - `Gray World`: `Pasir_Δab` terendah (`8.43`), tetapi gambar agak pucat (`UCIQE = 0.1771`).
  - `Shades of Gray (p=6)` dipilih: `R/G = 0.988`, `Pasir_Δab` turun dari `37.82` → `13.36`, `Noise_BG = 0.00461`, `B/G = 0.926` tetap natural.

### Cell `18`–`20`: `[EKSPERIMEN 1]` Sweep `alpha` dan `p`
- **Hasil Aktual (Cell `19` & `20`):**
  - Sweep `alpha` (`0 → 1.5`): `alpha = 1.0` memberi `R/G = 0.988` seimbang tanpa kemerahan berlebih.
  - Sweep `p` (`1 → 8`): `p = 6` menjaga keseimbangan antara kenetralan pasir (`13.36`) dan nuansa air alami (`B/G = 0.926`).

---

## Cell `21`–`28` — Tahap 3 (Orang 2): Denoising & Dehazing

### Cell `22` (Code): Definisi Fungsi Dehazing & Pembanding
- **`guided_filter(I, p, r=40, eps=1e-3)`** (*Edge-Preserving Linear Filter*, `4_Linear_Spatial_Filtering.pptx`):
  - Menggunakan *box filter* (rata-rata lokal) untuk membentuk hubungan linear lokal $q = a I + b$ antara citra panduan `I` dan peta transmisi `p`, sehingga peta transmisi halus tanpa mengaburkan tepi karang.
- **`udcp(rgb, omega=0.85, t0=0.25, ...)`** (*Image Restoration Model*, `6_ImgRestoration.pptx`):
  - Membalikkan model fisik pembentukan kabut $I(x) = J(x)t(x) + A(1 - t(x))$:
    $$J(x) = \frac{I(x) - A}{\max(t(x), t_0)} + A$$
  - Peta transmisi $t(x)$ diestimasi dari *dark channel* G–B (karena R lemah di bawah air) dan dibatasi $t_0 = 0.25$ agar bayangan tidak menghitam pekat.
- **`clahe_L(rgb, ...)`** (*CLAHE*, `3_CLAHE.pptx`): Meratakan histogram lokal per blok `8×8` dengan batas kontras `clipLimit` hanya pada kanal `L` (CIELAB).

### Cell `23`–`25`: `[PEMBANDING DENOISING PRE-UDCP]`
- Membandingkan **Tanpa Denoising** vs **Bilateral Filter** (*edge-preserving*, menggabungkan bobot jarak & kemiripan warna) vs **NLM** (rata-rata pola *patch* mirip) vs **Gaussian Blur** (blur linear merata).
- **Hasil Aktual (Cell `24` & `25`):**
  - `Tanpa Denoising`: `Noise σ` melonjak >2× (`0.00471` → `0.00971`).
  - `NLM` & `Gaussian`: `Noise σ` sangat rendah (`0.00066` & `0.00038`), tetapi `EPI` jatuh (`0.2444` & `0.3498`) karena tepi karang ikut kabur.
  - **`Bilateral Filter` menang:** `Noise σ Post-UDCP` turun ~78% (`0.00214`), `CII` tertinggi (`1.2064`), `UCIQE` tertinggi (`0.3119`), dan `EPI` tetap terjaga (`0.5437`).

### Cell `26`–`28`: `[EKSPERIMEN 2]` UDCP vs CLAHE_L
- **Hasil Aktual (Cell `27` & `28`):**
  - `UDCP (ω=0.85)` dipilih: kabut turun drastis (`Dark Channel = 0.1951`), `CII = 1.2064`, `UCIQE = 0.3119`, tanpa *over-dehazing* seperti `ω=0.95`.
  - `CLAHE_L` menaikkan `CII` hingga `1.9907`, tetapi **gagal mengangkat kabut** (`Dark Channel` masih `0.3692–0.4070`) dan menaikkan *noise* (`0.00509`).

---

## Cell `29`–`34` — Tahap 4 (Orang 3): Multiscale Fusion & Chroma Gain

### Cell `30` (Code): Penajaman `L` & Peta Bobot Seimbang
- **`unsharp_norm(rgb, sigma=2.0, amount=1.0)`** (*Luminance Unsharp Masking*, `4_ImageEnhancement.pptx`):
  - Menajamkan hanya kanal kecerahan `L` di CIELAB dengan rumus $L_{\text{sharp}} = L + \text{amount} \cdot (L - G_\sigma * L)$ agar tepi tajam tanpa *color fringing* atau *clipping* bayangan.
- **`_norm01(x)` & `weights(rgb)`**:
  - Menghitung 3 peta skor yang dinormalisasi `[0, 1]`: *Laplacian* (tepi, setelah blur ringan `0.8` agar noise tidak menang), *Saliency* (jarak warna CIELAB terhadap rata-rata lokal), dan *Exposedness* (kurva Gaussian di sekitar intensitas tengah `0.5`).
  - Ketiganya digabung dengan **perkalian seimbang** `(w_lap + 0.1) * (w_sal + 0.1) * (w_exp + 0.1)` agar tidak ada satu bobot yang menenggelamkan bobot lainnya.

### Cell `31` (Code): Piramida & Fusion
- **`gauss_pyr(img, levels=4)` & `lap_pyr(img, levels=4)`** (*Multi-Resolution Pyramid*, `5_FreqDomain.pptx`): Memecah citra menjadi 4 skala resolusi; piramida Laplacian menyimpan detail *band-pass* tiap skala ($L_i = G_i - \text{Expand}(G_{i+1})$).
- **`fusion(img1, img2, levels=4)`**: Menggabungkan `rgb_tahap3` (bersih) dan `unsharp_norm` (tajam) di setiap skala piramida sesuai bobotnya, lalu merekonstruksi kembali agar transisi bebas *halo*.
- **`chroma_gain(rgb, gain=1.12)`**: Mengalikan kromatisitas `(a - 128)` dan `(b - 128)` di CIELAB sebesar `1.12×` dengan pembulatan `np.round`.

### Cell `32`–`34`: `[EKSPERIMEN 3]` Uji Komparasi Tahap 4
- **Hasil Aktual (Cell `33` & `34`):**
  - **`Multiscale Fusion + Chroma` terpilih:** menjaga struktur tepi (`EPI = 0.9012`), menaikkan `UCIQE` (`0.3271`) & kontras (`CII = 1.2277`), sekaligus **paling bersih dari noise (`0.00414`)** — lebih rendah dari `Unsharp L` (`0.00454`), `Sekuensial` (`0.00501`), `CLAHE_L` (`0.00511`), bahkan lebih rendah dari citra asli (`0.00442`).

---

## Cell `35`–`39` — Ringkasan Progres & Evaluasi Akhir (Orang 4)
- **Cell `36` (Code):** Mendefinisikan `save_matrix` (tabel metrik *closed-loop* lintas tahap → `hasil/comparison_matrix.csv`), `save_sweep_curves` (grafik kurva *sweep* → `hasil/sweep_clahe_cliplimit.png`), dan `save_grid` (`hasil/figure_grid_before_after.png`).
- **Cell `37` (Code):** Backup otomatis folder `hasil/` ke Google Drive **hanya jika** dijalankan di Google Colab (`if "google.colab" in sys.modules:`).
- **Cell `38` & `39` (Eksekusi & Hasil Akhir):**
  - **`Dark_Channel` turun ~64%:** `0.4750` (Asli) → `0.4207` (WB) → `0.1951` (UDCP) → **`0.1712` (Final)**.
  - **`UCIQE` naik:** `0.2530` → **`0.3271`**; **`CII` naik:** `1.0000` → **`1.2277`**; **`Noise σ` turun:** `0.00442` → **`0.00414`**.
  - **Trade-off `Pasir_Δab` (penting untuk wawancara):** WB berhasil menetralkan pasir (`37.82` → `13.36`), tetapi pengurangan cahaya latar biru-sian pada UDCP menggeser area terang pasir ke arah hangat (`36.02` → `40.38` setelah `chroma_gain`). Ini keterbatasan wajar asumsi *dark channel* pada pasir terang.
