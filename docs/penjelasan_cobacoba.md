# Penjelasan Lengkap `jadisatu_cobacoba.ipynb` (Alur Eksperimen / Coba-Coba per Tahap)

Dokumen ini menjelaskan isi [`jadisatu_cobacoba.ipynb`](../jadisatu_cobacoba.ipynb) (**Cell `00`–`38`**). Berbeda dengan versi parameter di atas, notebook ini disusun mengikuti **alur coba-coba ilmiah**: di tiap tahap, kita mendefinisikan fungsi terlebih dahulu, mencoba beberapa nilai atau metode pembanding, melihat angka metrik & gambarnya, lalu **memilih parameter terbaik di sel yang bersangkutan**.

---

## Cell `00` (Markdown) & Cell `01` (Code) — Judul & Impor Pustaka
- **Apa yang dilakukan:** Hanya mengimpor pustaka Python (`numpy`, `cv2`, `matplotlib`, `pandas`, `skimage`) dan menyiapkan folder `hasil/`.
- **Catatan penting:** Tidak ada blok parameter di sini. Semua parameter ditaruh tepat di sel tahap masing-masing agar terlihat jelas proses coba-cobanya.

---

## Cell `02`–`07` — Persiapan, Fungsi Bantu & Semua Metrik Evaluasi
- **Cell `03` (Code):**
  - `to_f` & `to_u8` / `_to_u8`: Konversi skala `uint8 [0, 255]` ↔ `float64 [0, 1]` dengan `np.round` agar aman untuk operasi matematika.
  - `load_rgb` & `save`: Membaca/menyimpan gambar dengan membalik urutan `BGR ↔ RGB` khas OpenCV.
- **Cell `04` (Code):** `show(items, ...)` menampilkan grid perbandingan gambar beserta **histogram RGB 64-bin** di bawah tiap gambar.
- **Cell `05` (Code) — Metrik Kualitas & Kontras:**
  - `uciqe(rgb)` (*Underwater Color Image Quality Evaluation*): Mengukur kualitas foto bawah laut di ruang **CIELAB** dari kombinasi variasi warna ($\sigma_c$), kontras kecerahan ($\text{con}_L$ persentil 99%–1%), dan saturasi ($\mu_s$). **Makin tinggi makin baik.**
  - `epi(ref, enh)` (*Edge Preservation Index*): Mengukur korelasi respon **filter Laplacian 2D** ($\nabla^2 I$, pendeteksi tepi) antara gambar hasil dan referensi. **Mendekati `1.0` berarti tepi terjaga tanpa artefak palsu.**
  - `hitung_cii(rgb_awal, rgb_akhir)` (*Contrast Improvement Index*): Rasio standar deviasi kecerahan $\sigma_{\text{akhir}} / \sigma_{\text{awal}}$. **`> 1.0` berarti kontras meningkat.**
- **Cell `06` (Code) — Metrik Noise, Closed-Loop & Pasir:**
  - `hitung_noise_sigma(rgb)` & `noise_bg(rgb)`: Mengestimasi tingkat bintik *noise* memakai **Wavelet Estimator** (`estimate_sigma`) pada skala `[0, 1]` (seluruh gambar maupun khusus 25% baris air atas). **Makin kecil makin bersih.**
  - `mean_dark_channel(rgb)`: Menghitung rata-rata *dark channel* G–B (operasi **erosi morfologi**) untuk mengecek ulang apakah kabut benar-benar turun (*closed-loop*). **Makin kecil makin bersih dari kabut.**
  - `pasir_delta_ab(rgb)`: Mengukur jarak warna area pasir terhadap titik netral CIELAB (`a*=128, b*=128`), yaitu $\sqrt{(\bar{a}^*-128)^2 + (\bar{b}^*-128)^2}$. **Makin kecil berarti pasir makin netral/alami** (metrik non-sirkular karena tidak memakai asumsi Gray World).
  - `metrik_warna(rgb)`: Membungkus `R/G`, `B/G`, `Pasir_Δab`, `UCIQE`, dan `Noise_BG`.
- **Cell `07` (Code):** Memuat citra `misty_teal_coral_reef_seascape.png` berukuran `(1024, 1536, 3)` ke `rgb0`.

---

## Cell `08`–`11` — `[ANALISIS AWAL — ORANG 1]` Diagnosis Degradasi
- **Cell `09` (`diagnosis`):**
  - *Konsep (`7_Morphological_Image_Processing.pptx`, `5_FreqDomain.pptx`):* Menghitung rata-rata RGB, rasio `R/G` & `B/G`, **Dark Channel (G,B)** via erosi kotak `15×15`, serta **2D FFT (`fft2`)** untuk melihat distribusi frekuensi.
  - *Hasil:* `Mean RGB = [42.8, 145.8, 130.4] | R/G = 0.294 | B/G = 0.894 | Dark = 0.475`.
- **Cell `10` & `11`:** Menampilkan 4 panel diagnosis (`fig_diagnosis.png`) dan 3 area kritis (`fig_crops.png`), membuktikan merah sangat lemah (`R/G = 0.294`), kabut merata (`Dark = 0.475`), dan detail lemah.

---

## Cell `12`–`19` — Tahap 1–2 (Orang 1): Coba-Coba & Koreksi Warna

### Cell `13` (Code): Definisi Fungsi
- `red_compensation(rgb, alpha)` (*Point Operation*): Menambahkan porsi kanal Hijau ke Merah dengan rumus $I_r' = I_r + \alpha(\bar{I}_g - \bar{I}_r)(1 - I_r)I_g$. Faktor $(1 - I_r)$ mencegah piksel terang *clipping*.
- `gray_world(rgb)`: Menyamakan rata-rata R, G, B menjadi abu-abu.
- `shades_of_gray(rgb, p)` (*Minkowski Norm*): Memakai norm pangkat-$p$ sehingga piksel terang (karang/pasir) lebih menentukan warna cahaya daripada air gelap.
- `naive_he(rgb)` (*Histogram Equalization*): Meratakan histogram R, G, B secara terpisah dengan `cv2.equalizeHist`.

### Cell `14`–`16` — `[COBA-COBA 1 / EKSPERIMEN 1]` Uji Parameter `alpha` dan `p`
- **Lokasi Parameter Coba-Coba (Cell `15`):**
  - `ALPHAS_TRY = [0, 0.5, 1.0, 1.5]` (dengan `p=6` tetap)
  - `PS_TRY = [1, 2, 4, 6, 8]` (dengan `alpha=1.0` tetap)
- **Kenapa angka-angka lain tidak dipilih & pertimbangan metriknya:**
  - `alpha = 0` & `0.5`: Kanal merah masih kurang pulih (`R/G = 0.878` dan `0.959`), dan `Noise_BG` lebih tinggi (`0.00650` dan `0.00524`) karena White Balance harus bekerja lebih keras mengali kanal merah.
  - `alpha = 1.5`: `R/G` melewati `1.0` (`1.001`) sehingga area karang mulai terlihat agak kemerahan dan `Pasir_Δab` naik ke `13.81`.
  - `p = 1` (Gray World) & `p = 2`: `B/G` dipaksa `1.000` / `0.976` sehingga gambar tampak pucat dan `UCIQE` rendah (`0.1771` / `0.1780`).
  - `p = 8`: `Pasir_Δab` naik lebih jauh ke `14.25`.
  - **Yang dipilih:** **`ALPHA = 1.0`** (`R/G = 0.988`, `Noise_BG = 0.00461`) dan **`P_SOG = 6`** (`B/G = 0.926` natural, `Pasir_Δab = 13.36` terkendali).

### Cell `17`–`19` — `[PEMBANDING TAHAP 1–2]` Parameter Terpilih vs Gray World vs Naive HE
- **Lokasi Parameter Terpilih (Cell `18`):** `ALPHA = 1.0`, `P_SOG = 6`.
- **Perbandingan dengan `Naive HE` & `Gray World`:**
  - `Naive HE` ditolak meski `UCIQE`-nya `0.4269`, karena `Noise_BG` meledak ~4× (`0.00451` → `0.01664`), `Pasir_Δab` tetap tinggi (`30.07`), dan warnanya bergeser menjadi ungu/magenta.
  - `Shades of Gray (p=6)` mengungguli `Gray World` karena warna air laut tetap hidup (`UCIQE = 0.1847` vs `0.1771`) sambil tetap menetralkan pasir (`Pasir_Δab = 13.36` dari awalnya `37.82`).

---

## Cell `20`–`27` — Tahap 3 (Orang 2): Coba-Coba Denoising & Dehazing

### Cell `21` (Code): Definisi Fungsi
- `guided_filter(I, p, r, eps)`: Menghaluskan peta transmisi `p` memakai *box filter* mengikuti tepi citra panduan `I` agar tidak muncul efek *halo* di pinggir karang.
- `udcp(rgb, omega, t0, ...)` (*Image Restoration*): Membalikkan model kabut fisik $J = (I - A)/\max(t, t_0) + A$ memakai *dark channel* G–B.
- `clahe_L(rgb, clip_limit, ...)`: Meningkatkan kontras lokal per blok `8×8` hanya pada kanal `L` (CIELAB).

### Cell `22`–`24` — `[COBA-COBA DENOISING PRE-UDCP]`
- **Lokasi Parameter Coba-Coba (Cell `23`):**
  - `BILATERAL_D = 7`, `SIGMA_COLOR = 35`, `SIGMA_SPACE = 35`
  - `NLM_H = 5`, `GAUSS_SIGMA = 1.2`
  - `T0 = 0.25`, `PATCH_UDCP = 15`, `GF_RADIUS = 40`, `GF_EPS = 1e-3`
- **Apa yang dicoba & kenapa metode lain tidak dipilih:**
  - **Tanpa Denoising:** Ditolak karena pembagian `1/t(x)` di UDCP melipatgandakan `Noise σ` lebih dari 2× (`0.00471` → `0.00971`).
  - **NLM & Gaussian Blur:** Ditolak meskipun `Noise σ` paling rendah (`0.00066` dan `0.00038`), karena **merusak struktur tepi karang** (`EPI vs WB` anjlok ke `0.2444` dan `0.3498`).
  - **Bilateral Filter (Dipilih):** Menekan `Noise σ Post-UDCP` **~78%** (`0.00214`), mencatat `CII` tertinggi (`1.2064`) & `UCIQE` tertinggi (`0.3119`), sekaligus menjaga tepi (`EPI = 0.5437`).

### Cell `25`–`27` — `[COBA-COBA 2 / EKSPERIMEN 2]` Sweep `omega` vs `CLAHE_L`
- **Lokasi Parameter Coba-Coba & Terpilih (Cell `26`):**
  - Coba-coba: `OMEGAS_TRY = [0.75, 0.85, 0.95]` dan `CLIPS_TRY = [2, 4, 6]`.
  - Terpilih di akhir sel yang sama: `OMEGA = 0.85`, `CLAHE_CLIP = 2.0`.
- **Pertimbangan & kenapa yang lain tidak dipilih:**
  - `UDCP (ω=0.75)`: Kabut masih tersisa cukup tebal (`Dark Channel = 0.2505`).
  - `UDCP (ω=0.95)`: Kabut memang turun ke `0.1342`, tetapi secara visual area sela karang mulai menghitam pekat (*over-dehazing*).
  - `CLAHE_L (clip=2, 4, 6)`: `CII` melonjak hingga `1.9907`, tetapi **tidak menghapus kabut** (`Dark Channel` masih `0.3692–0.4070`) dan memicu `Noise σ` tinggi (`0.00509`).
  - **`OMEGA = 0.85` dipilih:** Titik seimbang—kabut turun drastis (`Dark Channel = 0.1951`), `CII = 1.2064`, `UCIQE = 0.3119`, dan detail bayangan tetap aman.

---

## Cell `28`–`33` — Tahap 4 (Orang 3): Multiscale Fusion & Chroma Gain

### Cell `29`–`30` (Code): Definisi Fungsi
- `unsharp_norm(rgb, sigma, amount)`: Menajamkan detail **hanya pada kanal `L` (CIELAB)** dengan $L + \text{amount}(L - G_\sigma * L)$ agar bebas *color fringing*.
- `_norm01` & `weights(rgb)`: Menormalisasi 3 peta skor (*Laplacian*, *Saliency*, *Exposedness*) ke `[0, 1]` lalu mengalikannya `(w_lap + 0.1) * (w_sal + 0.1) * (w_exp + 0.1)` agar tidak ada satu bobot yang mendominasi.
- `gauss_pyr`, `lap_pyr`, `fusion`: Menggabungkan `rgb_tahap3` (bersih) dan `unsharp_norm` (tajam) di 4 skala piramida agar transisi halus tanpa *halo*.
- `chroma_gain(rgb, gain)`: Menguatkan kanal warna `(a, b)` di CIELAB dengan `np.round`.

### Cell `31`–`33` — `[COBA-COBA 3 / EKSPERIMEN 3]` Uji 4 Skenario Tahap 4
- **Lokasi Parameter Tahap 4 (Cell `32`):** `UNSHARP_SIGMA = 2.0`, `UNSHARP_AMOUNT = 1.0`, `PYR_LEVELS = 4`, `CHROMA_GAIN = 1.12`.
- **Apa yang dicoba & kenapa yang lain tidak dipilih:**
  - `CLAHE_L (clip=2)`: `EPI` terendah (`0.8886`) dan `Noise σ` tertinggi (`0.00511`).
  - `Unsharp L` & `Sekuensial`: Menajamkan latar air juga sehingga `Noise σ` lebih tinggi (`0.00454` dan `0.00501`).
  - **`Multiscale Fusion + Chroma` (Dipilih):** Menjaga tepi (`EPI = 0.9012`), menaikkan `UCIQE` (`0.3271`) & kontras (`CII = 1.2277`), serta menghasilkan **noise terendah (`0.00414`)**—bahkan lebih bersih dari citra asli (`0.00442`).

---

## Cell `34`–`38` — Ringkasan Progres & Evaluasi Akhir (Orang 4)
- **Cell `35` (`save_matrix`, `save_sweep_curves`, `save_grid`):** Menyimpan tabel perbandingan *closed-loop*, grafik kurva *sweep*, dan grid perbandingan lintas tahap.
- **Cell `36`:** Backup folder `hasil/` ke Google Drive khusus saat dijalankan di Google Colab.
- **Cell `37` & `38` (Eksekusi & Hasil Akhir):**
  - `Dark_Channel` turun ~64% (`0.4750` → `0.1712`), membuktikan kabut benar-benar berkurang.
  - `UCIQE` naik (`0.2530` → `0.3271`), `CII` naik (`1.2277`), `Noise σ` turun (`0.00442` → `0.00414`).
  - *Trade-off `Pasir_Δab`:* WB menetralkan pasir (`37.82` → `13.36`), namun pengurangan cahaya latar biru-sian pada UDCP menggeser area terang pasir menjadi lebih hangat (`36.02` → `40.38` setelah `chroma_gain`).
