# Penjelasan Cell-per-Cell `Bagian1.ipynb` (`SATU.md`)

Dokumen ini menjelaskan seluruh **33 sel** (sel `0` s.d. `32`) pada [`Bagian1.ipynb`](../Bagian1.ipynb), yang mencakup **Persiapan, Diagnosis Degradasi, Tahap 1 (Red-Channel Compensation), Tahap 2 (White Balance), Pembanding Wajib (Naive HE), Metrik Evaluasi, Eksperimen 1, dan Ringkasan Bagian 1**.

---

## Ringkasan Cepat
- **Fokus Bagian 1:** Membuktikan degradasi citra secara kuantitatif/visual, memulihkan kanal merah yang diserap air, dan menetralkan *color cast* biru-hijau.
- **Output utama untuk tahap selanjutnya:** Variabel `wb` dan file `hasil/tahap2b_shades_of_gray.png` (`α = 1.0`, Shades of Gray `p = 6`).
- **Yang belum ditangani di Bagian 1:** Kabut kekeruhan (*haze/backscatter*) dan kontras luminansi/detail tepi (akan dikerjakan di Bagian 2 & 3).

---

## Penjelasan Sel demi Sel

### Bagian 0 — Judul & Persiapan
- **Cell 0 (`markdown`, id `b1c00`):**
  - **Isi:** Judul proyek (*Kasus 04 — Terumbu Karang Bawah Laut · Bagian 1: Diagnosis & Koreksi Warna*), info ukuran citra (`1536 × 1024`), serta tabel ringkasan isi notebook (Diagnosis, Tahap 1, Tahap 2, Pembanding Naive HE, Eksperimen 1).
- **Cell 1 (`markdown`, id `b1c01`):**
  - **Isi:** Instruksi menjalankan sel persiapan (upload file di Google Colab atau menaruh file di folder yang sama secara lokal).
- **Cell 2 (`code`, id `b1c02`, `exec=1`):**
  - **Isi:** Mengimpor pustaka (`numpy`, `cv2`, `matplotlib.pyplot`, `pandas`), menyiapkan folder `hasil/`, mencari/mengunggah citra `NAMA_CITRA = "Misty Teal Coral Reef Seascape.png"`, mendefinisikan fungsi bantu `to_f`, `to_u8`, `load_rgb` (konversi BGR→RGB ke float `[0, 1]`), `save`, dan `show` (menampilkan citra + histogram RGB 64-bin), lalu memuat `rgb0`.
  - **Output:** Widget upload Colab, pesan `Saving Misty Teal Coral Reef Seascape.png...`, dan `Citra: Misty Teal Coral Reef Seascape.png | ukuran: (1024, 1536, 3)`.
- **Cell 3 (`markdown`, id `b1c03`):**
  - **Isi:** Penjelasan konsep sel persiapan: fungsi tiap helper, alasan konversi BGR→RGB, dan alasan pemrosesan dalam `float64 [0, 1]` (menghindari *overflow* `uint8`).

---

### Bagian 1 — Diagnosis Degradasi
- **Cell 4 (`markdown`, id `b1c04`):**
  - **Isi:** Pengantar diagnosis sesuai Rubrik K1 (20%): membuktikan 3 degradasi (color cast biru-hijau, haze/backscatter, kontras rendah/detail lemah) dengan crop area kritis, histogram, dan spektrum FFT.
- **Cell 5 (`code`, id `b1c05`, `exec=2`):**
  - **Isi:** Mendefinisikan fungsi `diagnosis(rgb, patch=15)` yang menghitung:
    1. `mean_rgb`: rata-rata R, G, B skala 0–255.
    2. `rg`, `bg`: rasio `mean_R / mean_G` dan `mean_B / mean_G`.
    3. `dark`: dark channel khusus kanal G dan B (`rgb[..., 1:3].min(axis=2)`) diikuti `cv2.erode` dengan kernel `15 × 15`.
    4. `fft`: spektrum log-magnitudo FFT 2D (`np.log1p(np.abs(np.fft.fftshift(np.fft.fft2(gray))))`).
  - **Output:** Tidak ada output langsung (definisi fungsi).
- **Cell 6 (`markdown`, id `b1c06`):**
  - **Isi:** Penjelasan tabel tiap langkah di `diagnosis` serta alasan mengapa operasi morfologi `cv2.erode` ekuivalen dengan filter minimum pada dark channel.
- **Cell 7 (`code`, id `b1c07`, `exec=3`):**
  - **Isi:** Menjalankan `D = diagnosis(rgb0)`, mencetak nilai rata-rata RGB & rasio, dan memplot 4 panel (`Citra asli`, `Histogram RGB`, `Spektrum log-FFT`, `Dark channel (G,B)`), lalu menyimpan ke `hasil/fig_diagnosis.png`.
  - **Output:** `Rata-rata R,G,B = [ 42.8 145.8 130.4] | R/G = 0.294 | B/G = 0.894` dan gambar figure `1700x380`.
- **Cell 8 (`markdown`, id `b1c08`):**
  - **Isi:** Cara membaca figure diagnosis:
    - Histogram R menumpuk di kiri (`13–81` untuk persentil 1–99%), G & B melebar hingga ±190.
    - `99,8%` energi spektrum FFT menumpuk di radius `5%` dari pusat.
    - Dark channel rata-rata `0,48` (atas `0,59` lebih berkabut daripada bawah `0,36`).
- **Cell 9 (`code`, id `b1c09`, `exec=4`):**
  - **Isi:** Mendefinisikan 3 koordinat `CROPS` area kritis: `"Karang depan (warna hilang)"`, `"Karang berkabut (haze)"`, dan `"Pasir (cast hijau)"`, menampilkannya dengan `show(..., simpan="fig_crops")`, serta mencetak rata-rata RGB dan `R/G` tiap crop.
  - **Output:** Figure `fig_crops.png` (`1260x504`) dan teks:
    - `Karang depan (warna hilang)`: mean `[32.5, 102.2, 72.6]`, `R/G = 0.32`
    - `Karang berkabut (haze)`: mean `[39.9, 153.9, 151.3]`, `R/G = 0.26`
    - `Pasir (cast hijau)`: mean `[58.6, 161.4, 130.5]`, `R/G = 0.36`
- **Cell 10 (`markdown`, id `b1c10`):**
  - **Isi:** Penjelasan mengapa ketiga crop tersebut dipilih untuk mewakili atenuasi merah di jarak dekat, kabut di jarak jauh, dan bukti *color cast* pada objek netral (pasir).
- **Cell 11 (`markdown`, id `b1c11`):**
  - **Isi:** Rangkuman temuan diagnosis dan penjelasan fisika mengapa cahaya merah (~650 nm) paling cepat diserap air dibanding hijau dan biru.

---

### Bagian 2 — Tahap 1: Red-Channel Compensation (Ancuti et al.)
- **Cell 12 (`markdown`, id `b1c12`):**
  - **Isi:** Rumus Ancuti et al.: $I_r'(x) = I_r(x) + \alpha (\bar{I}_g - \bar{I}_r)(1 - I_r(x)) I_g(x)$, arti tiap suku, dan pertanyaan wajib (*kenapa sumbernya kanal G bukan B? apa efek jika α terlalu besar?*).
- **Cell 13 (`code`, id `b1c13`, `exec=5`):**
  - **Isi:** Definisi fungsi `red_compensation(rgb, alpha=1.0)` yang hanya memodifikasi kanal `R` dan melakukan `np.clip(R_baru, 0, 1)`.
  - **Output:** Tidak ada output langsung (definisi fungsi).
- **Cell 14 (`markdown`, id `b1c14`):**
  - **Isi:** Penjelasan per baris kode `red_compensation`, mengapa meminjam dari kanal G (korelasi lebih baik dan bukan warna air dominan seperti B), serta ringkasan kenaikan rata-rata R (`42,8 → 91,4`).
- **Cell 15 (`code`, id `b1c15`, `exec=6`):**
  - **Isi:** Menjalankan `rc = red_compensation(rgb0, ALPHA=1.0)`, membandingkan `Asli` vs `Tahap 1` dengan `show(..., simpan="fig_tahap1")`, menyimpan `hasil/tahap1_red_comp.png`, dan mencetak rata-rata RGB baru.
  - **Output:** Figure `fig_tahap1.png` (`840x504`) dan `Rata-rata R,G,B sesudah red comp: [ 91.4 145.8 130.4]`.

---

### Bagian 3 — Tahap 2: White Balance (Gray World vs. Shades of Gray)
- **Cell 16 (`markdown`, id `b1c16`):**
  - **Isi:** Penjelasan matematis Gray World dan Shades of Gray (Minkowski-$p$ norm, di mana $p=1$ adalah Gray World dan $p \to \infty$ mendekati Max-RGB), plus pertanyaan (*kenapa WB dilakukan setelah red compensation?*).
- **Cell 17 (`code`, id `b1c17`, `exec=7`):**
  - **Isi:** Definisi `gray_world(rgb)` yang menyamakan rata-rata tiap kanal ke rata-rata global `m.mean()`.
  - **Output:** Tidak ada output langsung.
- **Cell 18 (`code`, id `b1c18`, `exec=8`):**
  - **Isi:** Definisi `shades_of_gray(rgb, p=6)` menggunakan norm Minkowski-$p$: `e = (piksel ** p).mean(0) ** (1.0 / p)` dan `gain = e.mean() / e`.
  - **Output:** Tidak ada output langsung.
- **Cell 19 (`markdown`, id `b1c19`):**
  - **Isi:** Perbandingan sifat Gray World vs. Shades of Gray (`p=6`), penjelasan NumPy *broadcasting* `rgb * gain`, dan alasan urutan WB setelah red compensation (gain kanal R turun dari ~2,3× menjadi ~1,4× sehingga noise tidak ikut terangkat).
- **Cell 20 (`code`, id `b1c20`, `exec=9`):**
  - **Isi:** Menjalankan `wb_gw = gray_world(rc)` dan `wb = shades_of_gray(rc, P_SOG=6)`, menampilkan perbandingan (`fig_tahap2.png`), dan menyimpan `hasil/tahap2a_gray_world.png` serta `hasil/tahap2b_shades_of_gray.png`.
  - **Output:** Figure `fig_tahap2.png` (`840x504`).

---

### Bagian 4 — Pembanding Wajib: Naive Histogram Equalization (RGB)
- **Cell 21 (`markdown`, id `b1c21`):**
  - **Isi:** Penanda bahwa bagian ini adalah bahan pertanyaan sidang wajib Kasus 04.
- **Cell 22 (`code`, id `b1c22`, `exec=10`):**
  - **Isi:** Definisi `naive_he(rgb)` yang memecah kanal R, G, B (`cv2.split`), meratakan masing-masing secara terpisah dengan `cv2.equalizeHist`, lalu menggabungkannya kembali (`cv2.merge`).
  - **Output:** Tidak ada output langsung.
- **Cell 23 (`markdown`, id `b1c23`):**
  - **Isi:** Penjelasan mengapa `naive_he` gagal: kanal R yang sempit (`13–81`) dipaksa melebar ±3,7× ke `0–255` sehingga histogram bolong-bolong, noise meledak, dan rasio R:G:B (hue) rusak menjadi magenta/ungu.
- **Cell 24 (`code`, id `b1c24`, `exec=11`):**
  - **Isi:** Menjalankan `he = naive_he(rgb0)`, membandingkan `Asli` vs `Naive HE (RGB)` vs `Red comp + Shades of Gray` (`fig_naive_he_vs_pipeline.png`), menyimpan `hasil/pembanding_naive_he.png`, dan mencetak rata-rata RGB naive HE.
  - **Output:** Figure `fig_naive_he_vs_pipeline.png` (`1260x504`) dan `Rata-rata R,G,B naive HE: [130.5 129.1 128.5]`.

---

### Bagian 5 — Metrik Evaluasi untuk Koreksi Warna
- **Cell 25 (`markdown`, id `b1c26`):**
  - **Isi:** Penjelasan mengapa PSNR/SSIM tidak dipakai (tidak ada *ground truth*) dan daftar metrik tanpa referensi: `R/G`, `B/G`, `UCIQE`, dan `Noise σ` (estimator Immerkaer pada 25% baris teratas).
- **Cell 26 (`code`, id `b1c27`, `exec=12`):**
  - **Isi:** Mendefinisikan `BG_ROWS = 0.25`, `uciqe(rgb)`, `noise_sigma(rgb)`, dan `metrik_warna(x)`, lalu membangun tabel `T0` untuk 5 kondisi dan menyimpannya ke `hasil/metrik_tahap1_2.csv`.
  - **Output:** Tabel `T0`:
    - `Asli`: `R/G=0.294`, `B/G=0.894`, `UCIQE=0.253`, `Noise_BG=0.840`
    - `Tahap 1 (red comp)`: `R/G=0.627`, `B/G=0.894`, `UCIQE=0.223`, `Noise_BG=0.871`
    - `Tahap 2a (Gray World)`: `R/G=1.000`, `B/G=1.000`, `UCIQE=0.177`, `Noise_BG=0.907`
    - `Tahap 2b (Shades of Gray)`: `R/G=0.988`, `B/G=0.926`, `UCIQE=0.185`, `Noise_BG=0.913`
    - `Naive HE (RGB)`: `R/G=1.011`, `B/G=0.996`, `UCIQE=0.427`, `Noise_BG=3.239`
- **Cell 27 (`markdown`, id `b1c28`):**
  - **Isi:** Penjelasan detail rumus UCIQE (ruang CIELab), estimator noise Immerkaer, dan pelajaran penting dari tabel: Naive HE punya UCIQE tertinggi (`0.427`) tetapi visualnya rusak (magenta) dan noisenya melonjak (`3.239`), sehingga metrik wajib dibaca bersama visual.

---

### Bagian 6 — Eksperimen 1: Color Correction Sweep
- **Cell 28 (`markdown`, id `b1c29`):**
  - **Isi:** Rancangan Eksperimen 1: variasi $\alpha \in \{0, 0.5, 1, 1.5\}$ ($p=6$) dan variasi $p \in \{1, 2, 4, 6, 8\}$ ($\alpha=1$).
- **Cell 29 (`code`, id `b1c30`, `exec=13`):**
  - **Isi:** Menjalankan dua loop eksperimen (*one-factor-at-a-time*), menampilkan grid citra+histogram (`fig_exp1.png`), membuat & menyimpan tabel `T1` ke `hasil/exp1.csv`, dan memplot kurva `R/G` vs $\alpha$ serta `R/G, B/G` vs $p$ (`fig_exp1_curves.png`).
  - **Output:** Figure `fig_exp1.png` (`1400x840`), tabel `T1` (`alpha=0, p=6` s.d. `alpha=1, p=8`), dan figure `fig_exp1_curves.png` (`1100x300`).
- **Cell 30 (`markdown`, id `b1c31`):**
  - **Isi:** Penjelasan struktur loop eksperimen yang adil (hanya 1 variabel berubah per loop) dan cara membaca grafik.
- **Cell 31 (`markdown`, id `b1c32`):**
  - **Isi:** Interpretasi Eksperimen 1:
    - $\alpha = 1$ dipilih karena `R/G = 0.988` (hampir 1 tanpa *overshoot* kemerahan seperti $\alpha = 1.5$), dan menekan `Noise_BG` dari `1.085` ($\alpha=0$) ke `0.913` ($\alpha=1$).
    - $p = 6$ dipilih sebagai kompromi: `Gray World (p=1)` membuat scene pucat keabu-abuan (`UCIQE = 0.177`), sedangkan `p=6` menjaga nuansa air natural (`B/G = 0.926`, `UCIQE = 0.185`).

---

### Bagian 7 — Ringkasan & Langkah Berikutnya
- **Cell 32 (`markdown`, id `b1c33`):**
  - **Isi:** Tabel perbandingan `Asli` vs `Sesudah tahap 1–2`, penjelasan mengapa UCIQE turun (karena saturasi biru-hijau semu telah dinetralkan, sedangkan kontras luminansi belum diperbaiki), serta daftar lengkap 13 file yang tersimpan di `hasil/`.

---

## What's Next (Langkah Lanjutan Setelah `Bagian1.ipynb`)
1. **Tahap 3 — Denoising + Dehazing (Orang 2):**
   - Ambil input dari `wb` (`hasil/tahap2b_shades_of_gray.png`).
   - Terapkan denoising (Bilateral / NLM) untuk menahan amplifikasi noise di air jauh, lalu jalankan **UDCP (Underwater Dark Channel Prior + Guided Filter)** dan bandingkan dengan **CLAHE pada kanal L** (`Exp 2`: sweep $\omega \in \{0.75, 0.85, 0.95\}$ vs `clip` $\in \{2, 4, 6\}$).
2. **Tahap 4 — Multiscale Fusion & Integrasi (Orang 3):**
   - Gabungkan hasil dehazing dan versi *sharpened/contrast-enhanced* (`unsharp_norm`) menggunakan piramida Gaussian/Laplacian (`Exp 3`), lalu satukan semua tahap ke notebook utama dengan sel Parameter di bagian atas untuk demo.
3. **Evaluasi & Laporan Mini-IEEE (Orang 4):**
   - Lengkapi metrik (`entropy`, `CII`, `EPI`, `UCIQE`, `noise_sigma`), buat *comparison matrix* dan *grid before/after*, lalu susun laporan PDF Mini-IEEE (4–6 halaman).
