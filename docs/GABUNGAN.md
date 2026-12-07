# Panduan Lengkap `GABUNGAN.ipynb` (Bagian 1 & 2)

Dokumen ini berisi alur pemrosesan gambar sesuai [`jobdesc.jpg`](../jobdesc.jpg), penjelasan cell-per-cell pada [`GABUNGAN.ipynb`](../GABUNGAN.ipynb), serta pemetaan langsung ke konsep materi kuliah di folder [`materials/`](../materials).

---

## 1. Alur Gambar dari Awal sampai Akhir (Referensi `jobdesc.jpg`)

Urutan pemrosesan gambar [`misty_teal_coral_reef_seascape.png`](../misty_teal_coral_reef_seascape.png) wajib mengikuti alur berikut:

1. Input Citra Asli (`rgb0`)
   - Gambar masih biru-hijau pekat (`R/G = 0.294`), berkabut (dark channel G–B rata-rata `0.48`), dan kontrasnya rendah.
2. Tahap 1 — Red-Channel Compensation (`rc`) *(Orang 1)*
   - Mengisi ulang kanal merah (R) yang diserap air dengan meminjam informasi dari kanal hijau (G).
   - *Alasan urutan:* Jika langsung White Balance, kanal R yang hampir kosong harus dikali gain besar (~2,3×) sehingga noise ikut membesar.
3. Tahap 2 — White Balance (`wb`) *(Orang 1)*
   - Menyeimbangkan warna cahaya memakai Shades of Gray ($p=6$) agar dominasi biru-hijau netral tanpa membuat gambar pucat seperti Gray World ($p=1$).
   - Output `wb` disimpan ke `hasil/tahap2b_shades_of_gray.png`.
4. Tahap 3 — Denoising + Dehazing (`rgb_tahap3_best`) *(Orang 2)*
   - Pre-UDCP Denoising: Menghaluskan `wb` dengan Bilateral Filter (`rgb_denoised`) agar noise di air jauh tidak teramplifikasi saat pembagian $1/t(x)$.
   - Dehazing (UDCP + Guided Filter): Menghitung kabut dari dark channel G–B, menghaluskan peta transmisi $t(x)$ dengan Guided Filter, lalu memulihkan warna dan kejernihan objek ($J$).
   - Output `rgb_tahap3_best` (`udcp_dengan_denoise`, $\omega=0.85$) diteruskan ke Tahap 4.
5. Lanjutan Berikutnya *(Belum Ada di `GABUNGAN.ipynb`)*
   - Tahap 4 — Multiscale Fusion *(Orang 3)*: Menggabungkan hasil dehazing dengan versi yang dipertajam (`unsharp_norm`) memakai piramida Gaussian/Laplacian + `chroma_gain` tipis.
   - Evaluasi & Laporan *(Orang 4)*: Menghitung metrik lengkap (`entropy`, `CII`, `uciqe`, `epi`, `noise_sigma`), membuat matriks perbandingan, grafik sweep, dan laporan Mini-IEEE (4–6 halaman).

---

## 2. Penjelasan Cell per Cell (`GABUNGAN.ipynb`)

### Sel `00` & `01` (`markdown`) — Judul & Bagian 0: Persiapan
- Judul utama proyek dan sub-judul bagian persiapan.

### Sel `02` (`code`) — Persiapan, Pencarian Citra & Fungsi Bantu
> **Konsep Kuliah:** `2_Pixel.pptx` & `8_Digital_Color_Image_Processing.pptx` — Representasi Piksel (`uint8` vs `float64`), Konversi Ruang Warna (`BGR` ↔ `RGB`), dan Analisis Histogram.

- Yang dilakukan: Mengimpor pustaka (`numpy`, `cv2`, `matplotlib`, `pandas`), menyiapkan folder `hasil/`, mencari file citra, mendefinisikan fungsi bantu (`to_f`, `to_u8`, `load_rgb`, `save`, `show`), dan memuat citra awal ke `rgb0`.
- Penjelasan konsep:
  - OpenCV (`cv2.imread`) membaca citra dalam urutan BGR, sedangkan Matplotlib menampilkan RGB. Tanpa `cv2.COLOR_BGR2RGB`, kanal merah dan biru tertukar.
  - Citra dikonversi dari `uint8` (0–255) ke `float64` (0–1) agar operasi matematika (perkalian, pangkat, pembagian) aman dari overflow.
  - Fungsi `show()` menampilkan citra beserta histogram 64-bin untuk masing-masing kanal R, G, dan B.
- Code Snippet:
  ```python
  def to_f(img): return img.astype(np.float64) / 255.0
  def load_rgb(path): return to_f(cv2.cvtColor(cv2.imread(path), cv2.COLOR_BGR2RGB))
  ```

---

### Sel `03` (`markdown`) — Bagian 1: Diagnosis Degradasi
- Judul seksi pembuktian kerusakan citra sebelum dilakukan perbaikan.

### Sel `04` (`code`) — Definisi Fungsi `diagnosis(rgb, patch=15)`
> **Konsep Kuliah:** `7_Morphological_Image_Processing.pptx` (Erosi Morfologi = Minimum Filter) & `5_FreqDomain.pptx` (Domain Frekuensi: 2D FFT & Spektrum Magnitudo).

- Yang dilakukan: Menghitung 4 bukti degradasi tanpa mengubah citra asli: rata-rata RGB, rasio `R/G` dan `B/G`, dark channel G–B, dan spektrum log-FFT 2D.
- Penjelasan konsep:
  - Rasio `R/G` dan `B/G` mengukur tingkat color cast. Nilai `R/G` jauh di bawah 1 menunjukkan atenuasi parah pada kanal merah.
  - Dark channel bawah air hanya mengambil nilai minimum dari kanal G dan B (`rgb[..., 1:3].min(axis=2)`), lalu dikenai erosi morfologi (`cv2.erode`) dengan kernel persegi `15×15`. Erosi pada citra grayscale bekerja persis sebagai non-linear minimum filter $\min_{y \in \Omega(x)}$.
  - Transformasi Fourier 2D (`np.fft.fft2`) mengubah citra dari domain spasial ke domain frekuensi. `fftshift` menggeser komponen DC (frekuensi rendah) ke tengah, dan `log1p(abs(...))` memampatkan rentang nilai magnitudo agar energi frekuensi rendah vs tinggi terlihat.
- Code Snippet:
  ```python
  gb_min = rgb[..., 1:3].min(axis=2)
  kernel = cv2.getStructuringElement(cv2.MORPH_RECT, (patch, patch))
  dark = cv2.erode(gb_min, kernel)
  fft = np.log1p(np.abs(np.fft.fftshift(np.fft.fft2(gray))))
  ```

### Sel `05` (`code`) — Menjalankan & Menampilkan Figure Diagnosis
> **Konsep Kuliah:** `5_FreqDomain.pptx` (Energi Frekuensi Rendah vs Tinggi) & `6_ImgRestoration.pptx` (Identifikasi Model Degradasi).

- Yang dilakukan: Memanggil `D = diagnosis(rgb0)`, mencetak rata-rata RGB (`[42.8, 145.8, 130.4]`, `R/G = 0.294`), dan menyimpan figure 4-panel ke `hasil/fig_diagnosis.png`.
- Penjelasan konsep: Membuktikan tiga degradasi secara kuantitatif—histogram R menumpuk di kiri (`13–81`), `99.8%` energi FFT menumpuk di frekuensi rendah (pusat), dan dark channel rata-rata `0.48` (lebih terang di air jauh `0.59`).

### Sel `06` (`code`) — Crop Area Kritis (`CROPS`)
> **Konsep Kuliah:** `2_Pixel.pptx` & `8_Color_Indonesia.pptx` — Inspeksi Spasial Lokal & Statistik Kanal RGB.

- Yang dilakukan: Memotong 3 area kritis (`Karang depan`, `Karang berkabut`, `Pasir`), menampilkan gambar + histogram (`hasil/fig_crops.png`), dan mencetak rata-rata RGB serta `R/G` tiap area.
- Penjelasan konsep: Membuktikan bahwa atenuasi merah terjadi di jarak dekat (`R/G = 0.32`), kabut makin tebal di jarak jauh (`R/G = 0.26`), dan objek netral seperti pasir ikut bergeser ke hijau (`G = 161.4` vs `R = 58.6`).

---

### Sel `07` (`markdown`) — Bagian 2: Tahap 1 — Red-Channel Compensation
- Judul seksi pemulihan kanal merah.

### Sel `08` (`code`) — Definisi Fungsi `red_compensation(rgb, alpha=1.0)`
> **Konsep Kuliah:** `2_Pixel.pptx` (Point Operation / Operasi Berbasis Piksel) & `8_Color_Image_Processing_Techniques.pptx` (Color Correction).

- Yang dilakukan: Memulihkan kanal merah menggunakan metode Ancuti et al. lalu membatasi hasilnya di `[0, 1]`.
- Penjelasan konsep:
  - Termasuk **point operation** karena nilai baru setiap piksel hanya bergantung pada nilai piksel di posisi $(x, y)$ yang sama (ditambah statistik global $\bar{I}_g - \bar{I}_r$):
    $$I_r'(x) = I_r(x) + \alpha (\bar{I}_g - \bar{I}_r)(1 - I_r(x)) I_g(x)$$
  - Faktor $(1 - I_r(x))$ mencegah piksel yang sudah terang mengalami saturasi/clipping, dan $I_g(x)$ meminjam struktur dari kanal hijau yang lebih stabil di dalam air.
- Code Snippet:
  ```python
  selisih = G.mean() - R.mean()
  R_baru = R + alpha * selisih * (1 - R) * G
  out[..., 0] = np.clip(R_baru, 0, 1)
  ```

### Sel `09` (`code`) — Eksekusi Tahap 1 (`ALPHA = 1.0`)
> **Konsep Kuliah:** `4_ImageEnhancement.pptx` — Verifikasi Visual & Perubahan Histogram Tahap Antara.

- Yang dilakukan: Menjalankan `rc = red_compensation(rgb0, 1.0)`, membandingkan `Asli` vs `Tahap 1` (`hasil/fig_tahap1.png`), dan menyimpan `hasil/tahap1_red_comp.png`. Rata-rata R naik dari `42.8` ke `91.4`.

---

### Sel `10` (`markdown`) — Bagian 3: Tahap 2 — White Balance
- Judul seksi penyeimbangan warna putih.

### Sel `11` (`code`) — Definisi `gray_world(rgb)`
> **Konsep Kuliah:** `2_Pixel.pptx` (Point Operation: Multiplicative Gain Scaling) & `8_Color_Image_Processing_Techniques.pptx` (White Balance).

- Yang dilakukan: Mengalikan setiap kanal R, G, B dengan faktor pengali (`gain`) agar rata-rata ketiga kanal menjadi sama.
- Penjelasan konsep: Menggunakan operasi titik perkalian skalar per kanal (`rgb * gain`). Asumsi Gray World menganggap rata-rata seluruh adegan seharusnya abu-abu, yang sering meleset pada foto bawah air karena area air biru-hijau terlalu luas.
- Code Snippet:
  ```python
  m = rgb.reshape(-1, 3).mean(0)
  gain = m.mean() / m
  return np.clip(rgb * gain, 0, 1)
  ```

### Sel `12` (`code`) — Definisi `shades_of_gray(rgb, p=6)`
> **Konsep Kuliah:** `2_Pixel.pptx` (Point Operation: Power/Minkowski Transform) & `8_Color_Image_Processing_Techniques.pptx` (White Balance).

- Yang dilakukan: Mengestimasi warna cahaya memakai norm Minkowski-$p$, lalu menyamakan ketiga kanal.
- Penjelasan konsep: Dengan memangkatkan intensitas piksel dengan $p=6$, piksel terang (pasir, karang) mendominasi estimasi iluminasi dibanding area air gelap, sehingga warna hasil lebih natural dibanding Gray World ($p=1$).
- Code Snippet:
  ```python
  e = (piksel ** p).mean(0) ** (1.0 / p)
  gain = e.mean() / e
  return np.clip(rgb * gain, 0, 1)
  ```

### Sel `13` (`code`) — Eksekusi Tahap 2 (`P_SOG = 6`)
> **Konsep Kuliah:** `8_Color_Indonesia.pptx` — Komparasi Keseimbangan Warna.

- Yang dilakukan: Menjalankan `wb_gw = gray_world(rc)` dan `wb = shades_of_gray(rc, 6)`, menampilkan perbandingan (`hasil/fig_tahap2.png`), dan menyimpan `tahap2a_gray_world.png` serta `tahap2b_shades_of_gray.png`. Variabel `wb` menjadi input Tahap 3.

---

### Sel `14` (`markdown`) — Bagian 4: Pembanding Wajib (Naive HE)
- Judul seksi pembanding wajib untuk pertanyaan sidang Kasus 04.

### Sel `15` (`code`) — Definisi `naive_he(rgb)`
> **Konsep Kuliah:** `3_HistogramEqualization.pptx` — Global Histogram Equalization per Kanal RGB.

- Yang dilakukan: Memisahkan kanal R, G, B dengan `cv2.split`, meratakan histogram masing-masing secara terpisah dengan `cv2.equalizeHist`, lalu menggabungkannya kembali.
- Penjelasan konsep: Histogram Equalization memetakan fungsi distribusi kumulatif (CDF) intensitas agar tersebar merata di rentang `0–255`. Jika diterapkan terpisah di RGB, rasio antar kanal berubah drastis.
- Code Snippet:
  ```python
  R, G, B = cv2.split(u8)
  hasil = cv2.merge([cv2.equalizeHist(R), cv2.equalizeHist(G), cv2.equalizeHist(B)])
  ```

### Sel `16` (`code`) — Eksekusi & Perbandingan Naive HE vs Pipeline
> **Konsep Kuliah:** `3_HistogramEqualization.pptx` & `8_Digital_Color_Image_Processing.pptx` — Artefak Pergeseran Hue & Kuantisasi.

- Yang dilakukan: Menjalankan `he = naive_he(rgb0)`, membandingkan `Asli`, `Naive HE (RGB)`, dan `Red comp + Shades of Gray` (`hasil/fig_naive_he_vs_pipeline.png`), dan menyimpan `hasil/pembanding_naive_he.png`.
- Penjelasan konsep: Karena kanal R awal sempit (`13–81`), perataan paksa meregangkan nilainya ~3,7× sehingga noise meledak dan warna bergeser menjadi magenta/ungu tidak alami.

---

### Sel `17` (`markdown`) — Bagian 5: Metrik Evaluasi Koreksi Warna
- Judul seksi evaluasi kuantitatif Tahap 1–2.

### Sel `18` (`code`) — Definisi `uciqe`, `noise_sigma`, `metrik_warna`, dan Tabel `T0`
> **Konsep Kuliah:** `10_Image_Quality_Metrics.pptx` (No-Reference IQA), `8_Color_Image_Processing_Techniques.pptx` (Ruang Warna CIELAB), `6_UnderstandingImageNoise.pptx` (Estimasi Noise), & `4_Linear_Spatial_Filtering.pptx` (Konvolusi 2D / High-Pass Kernel).

- Yang dilakukan: Menghitung metrik `R/G`, `B/G`, `UCIQE`, dan `Noise_BG` pada 25% baris atas, lalu menyimpan tabel `T0` ke `hasil/metrik_tahap1_2.csv`.
- Penjelasan konsep:
  - Karena tidak ada citra ground truth tanpa air, metrik full-reference (PSNR/SSIM) tidak dapat dipakai sehingga digunakan metrik no-reference.
  - `uciqe()` mengonversi citra ke ruang warna **CIELAB** untuk mengukur variasi chroma, kontras luminansi persentil 1–99%, dan saturasi.
  - `noise_sigma()` memakai **linear spatial filtering** (`cv2.filter2D`) dengan kernel high-pass selisih dua Laplacian `M` untuk mengisolasi fluktuasi noise di area air jauh.
- Code Snippet:
  ```python
  M = np.array([[1, -2, 1], [-2, 4, -2], [1, -2, 1]], float)
  s = np.abs(cv2.filter2D(y, -1, M))[1:-1, 1:-1].sum()
  ```

---

### Sel `19` (`markdown`) — Bagian 6: Eksperimen 1 (Color Correction Sweep)
- Judul seksi eksperimen variasi parameter $\alpha$ dan $p$.

### Sel `20` (`code`) — Loop Eksperimen 1, Tabel `T1` & Grafik Kurva
> **Konsep Kuliah:** `6_EvaluatingImageRestoration.pptx` — Analisis Parameter & Trade-off Kuantitatif vs Visual.

- Yang dilakukan: Menguji variasi `ALPHAS = [0, 0.5, 1.0, 1.5]` (`p=6`) dan `PS = [1, 2, 4, 6, 8]` (`alpha=1`), menyimpan grid (`fig_exp1.png`), tabel `hasil/exp1.csv`, dan grafik kurva (`fig_exp1_curves.png`).
- Penjelasan konsep: Eksperimen satu-variabel membuktikan $\alpha=1$ (`R/G = 0.988`, `Noise_BG = 0.913`) mencegah kemerahan berlebih, dan $p=6$ menjaga keseimbangan antara kenetralan warna dan nuansa air alami.

---

### Sel `21` (`markdown`) — Bagian 7: Tahap 3 — Denoising & Dehazing (UDCP + Guided Filter)
- Judul seksi penghilangan kabut dan kekeruhan air (Bagian 2).

### Sel `22` (`code`) — Metrik Tahap 3: `hitung_cii` & `hitung_noise_sigma`
> **Konsep Kuliah:** `10_Image_Quality_Metrics.pptx` (Contrast Improvement Index) & `6_UnderstandingImageNoise.pptx` (Wavelet Noise Estimation).

- Yang dilakukan: Mengimpor `estimate_sigma` dari `skimage.restoration` dan mendefinisikan `hitung_cii` serta `hitung_noise_sigma`.
- Penjelasan konsep: `hitung_cii` membandingkan standar deviasi grayscale citra sesudah vs sebelum proses (`CII > 1` berarti kontras meningkat), sedangkan `estimate_sigma` mengukur tingkat noise global pada domain wavelet.
- Code Snippet:
  ```python
  def hitung_cii(rgb_awal, rgb_akhir):
      ...
      return np.std(gray_akhir) / (np.std(gray_awal) + 1e-8)
  ```

### Sel `23` (`code`) — Definisi `guided_filter`, `udcp`, dan `clahe_L`
> **Konsep Kuliah:** `4_Linear_Spatial_Filtering.pptx` (Box Filter / Low-Pass Rata-rata Lokal), `6_ImgRestoration.pptx` (Image Restoration Model $I = Jt + A(1-t)$ & Edge-Preserving Guided Filter), `7_Morphological_Image_Processing.pptx` (Erosi), & `3_CLAHE.pptx` (Contrast Limited Adaptive Histogram Equalization).

- Yang dilakukan: Mendefinisikan fungsi penghalus peta transmisi (`guided_filter`), penghilang kabut bawah air (`udcp`), dan metode pembanding peningkatan kontras lokal (`clahe_L`).
- Penjelasan konsep:
  - `guided_filter` memakai **linear low-pass box filter** (`cv2.boxFilter`) untuk menghitung rata-rata dan varians lokal citra panduan (`I_gray`), sehingga peta transmisi halus tanpa mengaburkan tepi karang.
  - `udcp` membalikkan model degradasi fisik hamburan cahaya bawah air $J(x) = \frac{I(x) - A}{\max(t(x), t_0)} + A$ menggunakan dark channel G–B (erosi morfologi) dan batas bawah transmisi $t_0 = 0.1$.
  - `clahe_L` menerapkan **CLAHE** (`cv2.createCLAHE`) dengan pembatasan kontras (`clipLimit`) hanya pada kanal kecerahan `L` di ruang **CIELAB** agar warna tidak bergeser.
- Code Snippet:
  ```python
  norm_gb = (rgb[..., 1:3] / A[1:3]).min(axis=2)
  t_raw = 1.0 - omega * cv2.erode(norm_gb, kernel)
  t = np.clip(guided_filter(rgb, t_raw, r=r, eps=eps), t0, 1.0)[..., np.newaxis]
  J = (rgb - A) / t + A
  ```

### Sel `24` (`code`) — Pre-UDCP Denoising & Evaluasi `Noise_sigma`
> **Konsep Kuliah:** `4_ImageEnhancement.pptx` & `6_UnderstandingImageNoise.pptx` — Non-Linear Edge-Preserving Spatial Filter (`cv2.bilateralFilter`) & Pencegahan Amplifikasi Noise.

- Yang dilakukan: Menerapkan Bilateral Filter (`d=7`, `sigmaColor=35`, `sigmaSpace=35`) pada `wb` menjadi `rgb_denoised`, membandingkan `udcp` tanpa vs dengan denoising dalam tabel `df_denoise`, dan menyimpan `hasil/tahap3_0_denoised.png`.
- Penjelasan konsep: **Bilateral Filter** adalah filter **non-linear** di domain spasial yang menggabungkan bobot jarak spasial dan kemiripan intensitas warna. Noise di air homogen teredam sementara tepi karang tetap tajam. Hasilnya, `Noise_sigma` setelah UDCP turun dari `0.00977` (tanpa denoising) menjadi `0.00216` (~78% lebih bersih) dengan `CII` lebih tinggi (`1.1761` vs `1.1303`).

### Sel `25` (`code`) — Eksperimen 2 (`UDCP` vs `CLAHE_L`) & Output Tahap 3
> **Konsep Kuliah:** `3_CLAHE.pptx`, `6_ImgRestoration.pptx`, & `6_EvaluatingImageRestoration.pptx` — Perbandingan Metode Restorasi vs Enhancement Kontras Lokal.

- Yang dilakukan: Menguji `udcp` untuk $\omega \in \{0.75, 0.85, 0.95\}$ dan `clahe_L` untuk `clip` $\in \{2, 4, 6\}$, menyimpan citra & histogram (`exp2_komparasi_udcp.png`, `exp2_komparasi_clahe.png`), menampilkan tabel komparasi, dan menyimpan `rgb_tahap3_best = udcp_dengan_denoise`.
- Penjelasan konsep: Membandingkan restorasi berbasis model fisik (`UDCP`) melawan peningkatan kontras lokal (`CLAHE_L`). `CLAHE_L` menaikkan `CII` sangat tinggi (`1.9907` pada `clip=6`), tetapi menaikkan `Noise σ` (`0.00509`) dan gagal menghapus kabut optik di latar belakang. Sebaliknya, **Bilateral Denoising + UDCP ($\omega=0.85$)** menghapus kabut secara alami tanpa *over-dehazing* (seperti $\omega=0.95$) sehingga dipilih sebagai output terbaik Tahap 3.
