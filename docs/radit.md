# Penjelasan Lengkap `radit_final.ipynb` (Cell per Cell — Siap Demo & Wawancara)

Dokumen ini menjelaskan seluruh isi [`radit_final.ipynb`](../radit_final.ipynb) (**Cell `00` sampai Cell `61`**) dengan bahasa manusiawi yang mudah dipahami, lengkap dengan **penjelasan semua parameter di awal**, **cara menghitung tiap rumus/fungsi**, serta **analisis hasil nyata dan alasan pemilihannya**.

---

## Gambaran Besar Pipeline
Foto bawah laut (`Misty Teal Coral Reef Seascape.png`, ukuran `1024 × 1536`) punya tiga masalah utama: **warna biru-hijau pekat** (cahaya merah diserap air), **kabut (*haze / backscattering*)**, dan **kontras rendah**. Notebook ini menyatukan pekerjaan 4 orang dalam satu alur utuh:
- **§2–3 (Orang 1):** Diagnosis kerusakan → *Red Compensation* → *White Balance (Shades of Gray)* → pembanding *Naive HE* & Eksperimen 1.
- **§4 (Orang 2):** *Denoising* (Bilateral vs NLM vs Gaussian) → *Dehazing (UDCP + Guided Filter)* + eksperimen batas transmisi `t0` & porsi warna `WARNA_UDCP` → pembanding *CLAHE-L* & Eksperimen 2.
- **§5–6 (Orang 3):** *Multiscale Fusion* (`unsharp_norm`, `weights`, piramida Gaussian/Laplacian) + `chroma_gain` → Eksperimen 3, fungsi terpadu `jalankan_pipeline()`, & pengecekan warna pasir (`Pasir_C`).
- **§1, §7–9 (Orang 4 + Demo):** Metrik terpadu, *comparison matrix* (P1–P4 & ablasi A1–A4), grafik progres, *zoom* detail, analisis *trade-off*/keterbatasan, Demo Live (`ipywidgets`), dan simpan ke Google Drive.

---

## Cell `00` (Markdown) & Cell `01` (Code) — Judul & Semua Parameter di Awal

Di **Cell `01`**, seluruh parameter pipeline dikumpulkan di satu tempat agar mudah diubah saat demo. Selain di **Cell `01`**, 7 parameter inti (`alpha`, `p`, `denoise`, `omega`, `t0`, `warna`, `gain`) juga bisa diubah langsung secara interaktif di **§8 Demo (`Cell 59`)** lewat `DEMO` atau slider `ipywidgets`.

| Parameter | Nilai | Dipakai di Cell | Fungsinya & Cara Menggantinya |
|---|---:|---|---|
| `NAMA_CITRA_LIST` | `["Misty Teal...", "misty_teal..."]` | `06` | Daftar nama file gambar yang dicari otomatis (mengantisipasi beda huruf besar/kecil di Windows vs Linux/Colab). |
| `OUT_DIR` | `"hasil"` | `03`, `08`, `15`, `18`, `24`, `26`, `35`, `40`, `43`, `46`, `48`, `51`, `54`, `56`, `61` | Nama folder untuk menyimpan semua gambar hasil dan file `.csv`. |
| `ALPHA` | `1.0` | `15`, `46` | Kekuatan pengisian ulang kanal Merah dari kanal Hijau. Ganti di Cell `01` (atau `alpha` di `Cell 59`). Dipilih `1.0` karena `1.5` mulai terlalu merah. |
| `P_SOG` | `6` | `15`, `46` | Orde pangkat Minkowski *Shades of Gray* (`p=1` = *Gray World*). Ganti di Cell `01` (atau `p` di `Cell 59`). Dipilih `6` agar warna pasir/karang dominan tapi nuansa air tetap natural. |
| `BILATERAL_D` | `7` | `24`, `46` | Diameter kotak tetangga *Bilateral Filter* (`7×7` px). Ganti di Cell `01`. |
| `SIGMA_COLOR` | `35` | `24`, `46` | Toleransi beda warna agar piksel ikut dihaluskan. Makin besar = makin halus tapi detail tipis bisa ikut pudar. |
| `SIGMA_SPACE` | `35` | `24`, `46` | Jarak pengaruh spasial piksel tetangga pada *Bilateral Filter*. |
| `NLM_H` | `5` | `24` | Kekuatan peredaman noise untuk pembanding *Non-Local Means*. |
| `GAUSS_SIGMA` | `1.2` | `24` | Lebar blur untuk pembanding *Gaussian Blur*. |
| `OMEGA` | `0.85` | `24`, `26`, `29`, `32`, `46` | Seberapa kuat kabut dibuang oleh *UDCP* (`85%`). Ganti di Cell `01` (atau `omega` di `Cell 59`). `0.95` terlalu gelap (*over-dehazing*). |
| `T0` | `0.3` | `24`, `26`, `32`, `35`, `46` | Batas bawah peta transmisi `t(x)` agar penguatan maksimal `1/t0 = 3.3×`. Dinaikkan dari `0.1` ke `0.3` (diuji di `Cell 29`) supaya bayangan tidak terlalu gelap dan noise air jauh terkendali. |
| `WARNA_UDCP` | `0.3` | `24`, `26`, `29`, `35`, `46` | Porsi warna `(a*, b*)` yang diambil dari UDCP (`30%`), sedangkan `70%` sisanya tetap memakai warna bersih dari *White Balance* (kecerahan `L` 100% dari UDCP). Diuji di `Cell 32` untuk mencegah hasil akhir kekuningan. |
| `PATCH_UDCP` | `15` | `24`, `26`, `29`, `32`, `46` | Ukuran kotak (`15×15` px) saat mencari *dark channel* G–B. |
| `GF_RADIUS` | `40` | `24`, `26`, `29`, `32`, `46` | Radius *Guided Filter* (`81×81` px) agar peta transmisi halus mengikuti bentuk besar karang. |
| `GF_EPS` | `1e-3` | `24`, `26`, `29`, `32`, `46` | Regularisasi *Guided Filter* untuk menjaga ketajaman tepi. |
| `CLAHE_CLIP` | `2.0` | `43`, `51` | Batas penguatan kontras pada metode pembanding `CLAHE-L`. |
| `UNSHARP_SIGMA` | `2.0` | `40`, `46` | Lebar blur Gaussian saat menajamkan detail di `unsharp_norm`. |
| `UNSHARP_AMOUNT` | `1.0` | `40`, `46` | Pengali kekuatan detail penajaman (`100%`). |
| `PYR_LEVELS` | `4` | `43`, `46` | Jumlah lapisan piramida Gaussian/Laplacian saat *Multiscale Fusion*. |
| `CHROMA_GAIN` | `1.12` | `43`, `46`, `51` | Penguatan kepekatan warna (`+12%`) di CIELAB. Ganti di Cell `01` (atau `gain` di `Cell 59`). |
| `BG_ROWS` | `0.25` | `04` | Porsi `25%` baris paling atas gambar (area air jauh) untuk mengukur `Noise_BG`. |

---

## Cell `02`–`06` — §1. Persiapan, Fungsi Bantu & Metrik Evaluasi Terpadu

### Cell `03` (Code): Fungsi Bantu Gambar
- `to_f(img)` & `to_u8(img)`: Mengubah angka piksel antara `0–255` (`uint8`) dan `0.0–1.0` (`float64`, memakai `np.round` agar tidak terpotong).
- `load_rgb(path)` & `save(img, nama)`: Membaca dan menyimpan gambar dengan membalik urutan kanal `BGR ↔ RGB` khas OpenCV.
- `show(items, ...)`: Menampilkan grid gambar lengkap dengan **histogram RGB 64-bin** di bawah tiap gambar dan menyimpannya ke folder `hasil/`.

### Cell `04` (Code) & Cell `05` (Markdown): Semua Fungsi Metrik & Cara Menghitungnya
Karena tidak ada foto referensi "asli tanpa air", dipakai metrik tanpa referensi (atau dibandingkan ke citra asli):

1. **`rasio_warna(rgb)` (`R/G` dan `B/G`):**
   - *Cara hitung:* Rata-rata seluruh piksel per kanal $(\bar{R}, \bar{G}, \bar{B})$, lalu hitung $\bar{R}/\bar{G}$ dan $\bar{B}/\bar{G}$.
   - *Arti:* Mendekati `1` berarti warna cahaya netral.

2. **`warna_pasir(rgb, roi=ROI_PASIR)` (`Pasir_C`):**
   - *Cara hitung:* Ambil petak pasir polos (`ROI_PASIR = (750, 1000, 950, 1350)`), ubah ke **CIELAB**, hitung rata-rata $a^*$ (hijau–merah) dan $b^*$ (biru–kuning) relatif terhadap titik netral `128`, lalu hitung jaraknya dari netral: $C = \sqrt{a^{*2} + b^{*2}}$.
   - *Arti:* Pasir aslinya krem/hampir netral, jadi **makin kecil `Pasir_C`, makin natural warnanya**. Metrik ini adil karena tidak bergantung pada asumsi *Gray World*.

3. **`uciqe(rgb)` (*Underwater Color Image Quality Evaluation*):**
   - *Cara hitung:* Ubah RGB ke ruang warna **CIELAB**, hitung `chroma` $C = \sqrt{a^2 + b^2}$, lalu gabungkan:
     $$\text{UCIQE} = 0.4680 \cdot \text{std}(C) + 0.2745 \cdot (P_{99}(L) - P_1(L)) + 0.2576 \cdot \text{mean}\!\left(\frac{C}{\sqrt{C^2 + L^2}}\right)$$
   - *Arti:* Makin tinggi makin bagus, tetapi **tidak bisa mengecek apakah warnanya alami atau rusak** (contoh: *Naive HE*).

4. **`epi(ref, hasil)` (*Edge Preservation Index*):**
   - *Cara hitung:* Terapkan filter **Laplacian** ($\nabla^2$) pada versi *grayscale* gambar referensi dan hasil, lalu hitung korelasi Pearson antara keduanya.
   - *Arti:* Maksimum `1.0` (struktur tepi terjaga sama persis).

5. **`kontras_lokal(rgb, k=7)` & `hitung_cii(rgb_awal, rgb_akhir)` (*Contrast Improvement Index*):**
   - *Cara hitung:* Hitung standar deviasi lokal di jendela `7×7` piksel (`uniform_filter`), lalu bagi rata-rata kontras hasil dengan kontras asli.
   - *Arti:* `> 1.0` berarti kontras lokal meningkat.

6. **`noise_bg(rgb, bg_rows=0.25)` (Estimator Immerkaer 1996):**
   - *Cara hitung:* Ambil `25%` baris paling atas (air jauh polos) skala `0–255`, konvolusi dengan kernel *high-pass* $M = \begin{bmatrix}1 & -2 & 1 \\ -2 & 4 & -2 \\ 1 & -2 & 1\end{bmatrix}$ untuk menyisakan noise saja, lalu normalisasi $\sqrt{\pi/2} / (6 \cdot (H-2)(W-2))$.
   - *Arti:* Makin kecil makin bersih.

7. **`entropy(rgb)` & `dark_channel_mean(rgb)` (`DarkCh`):**
   - `entropy`: $H = -\sum p_i \log_2(p_i)$ (kekayaan informasi histogram).
   - `DarkCh`: rata-rata *dark channel* G–B (erosi kotak `15×15`). Makin kecil = kabut makin tipis.

### Cell `06` (Code): Muat Citra
- Mencari dan memuat `Misty Teal Coral Reef Seascape.png` berukuran `(1024, 1536, 3)` ke `rgb0`.

---

## Cell `07`–`11` — §2. [ORANG 1] Diagnosis Degradasi
- **Cell `08` (`diagnosis`) & Cell `09`:**
  - *Hasil:* `Mean RGB = [42.8, 145.8, 130.4]`, `R/G = 0.294`, `B/G = 0.894`. `DarkCh = 0.475` (air atas `0.653` vs bawah `0.325`), dan **`99.83%` energi FFT menumpuk di frekuensi rendah** (pusat).
- **Cell `10` & `11` (`CROPS`):**
  - Memotong 3 area kritis: *Karang depan* (`R/G = 0.32`), *Karang berkabut* (`R/G = 0.26`), dan *Pasir* (`mean RGB = [58.6, 161.4, 130.5]`, `R/G = 0.36`).

---

## Cell `12`–`19` — §3. [ORANG 1] Tahap 1–2: Koreksi Warna & Eksperimen 1
- **Cell `13` & `14`:**
  - `red_compensation`: $I_r'(x) = I_r(x) + \alpha (\bar{I}_g - \bar{I}_r)(1 - I_r(x)) I_g(x)$.
  - `gray_world`: menyamakan rata-rata R, G, B.
  - `shades_of_gray(p=6)`: memakai norm pangkat-6 sehingga piksel terang (pasir/karang) dominan.
  - `naive_he`: *Histogram Equalization* terpisah di R, G, B (`cv2.equalizeHist`).
- **Cell `15` & `16` (Hasil Tahap 1–2):**
  - `0. Asli`: `R/G = 0.294`, `Pasir_C = 39.235`, `UCIQE = 0.253`, `Noise_BG = 0.840`.
  - `Naive HE`: `R/G = 1.011`, `UCIQE = 0.427` (tertinggi), tetapi **rusak**: warna bergeser ke magenta, `Pasir_C` masih tinggi (`32.578`), dan `Noise_BG` melonjak ~4× (`3.239`).
  - `Gray World`: `Pasir_C` paling rendah (`10.289`), tetapi memaksa `R/G = B/G = 1.000` sehingga pucat (`UCIQE = 0.177`).
  - **`Shades of Gray (p=6)` (Dipilih):** `R/G = 0.988`, `B/G = 0.926`, `Pasir_C` turun drastis ke **`14.734`**, `Noise_BG = 0.913`.
- **Cell `17`–`19` (`[EKSPERIMEN 1]`):**
  - Sweep `alpha` (`0, 0.5, 1.0, 1.5`) dan `p` (`1, 2, 4, 6, 8`). `alpha = 1.0` dan `p = 6` dipilih sebagai kompromi paling seimbang antara `R/G`, `Noise_BG`, dan nuansa air alami.

---

## Cell `20`–`36` — §4. [ORANG 2] Tahap 3: Denoising, Dehazing, `t0`, & `WARNA_UDCP`

### Cell `21` & `22`: Definisi Fungsi
- `guided_filter(I, p, r=40, eps=1e-3)`: Menghaluskan peta transmisi `p` memakai `cv2.boxFilter` mengikuti garis tepi citra panduan `I` agar bebas *halo*.
- `udcp(rgb, omega=0.85, t0=0.3, ...)`: Menghilangkan kabut menggunakan *dark channel* G–B ($J = (I - A)/\max(t, t_0) + A$).
- `jaga_warna(citra_l, citra_ab, porsi=0.3)`: **Fungsi baru di `radit_final.ipynb`** — menggabungkan kecerahan `L` dari hasil UDCP dengan campuran warna `(a*, b*)` sebesar `porsi` (`30%`) dari UDCP + `(1 - porsi)` (`70%`) dari White Balance (`wb`), supaya warna tidak bergeser ke kuning.
- `clahe_L`: Pembanding peningkatan kontras lokal hanya pada kanal `L` (CIELAB).

### Cell `23`–`25` — `[PEMBANDING DENOISING PRE-UDCP]`
- **Tanpa Denoising:** `Noise_BG` melonjak **0.913 → 2.798** (~3.1×) setelah UDCP.
- **NLM & Gaussian:** `Noise_BG` rendah (`0.226` & `0.326`), tapi tepi karang ikut kabur (`EPI = 0.254` & `0.336`).
- **`Bilateral Filter` (Dipilih):** Menekan `Noise_BG Post-UDCP` **82%** (`2.798 → 0.492`) dengan `EPI` tertinggi di antara metode denoising (`0.546`) dan `CII = 1.290`.

### Cell `26`–`27` — Peta Transmisi & Cahaya Latar `A`
- `A = [0.667, 0.643, 0.690]` (kebiruan). Transmisi `t` rata-rata `0.305` (25% atas) vs `0.626` (bawah), dan `22.25%` piksel dibatasi oleh `t0 = 0.3`.

### Cell `28`–`30` — Eksperimen Pemilihan `t0 = 0.3`
- Menguji `t0` `{0.1, 0.2, 0.3, 0.4}`:
  - `t0 = 0.1` & `0.2`: penguatan hingga `5.8×` & `5.0×`, `Noise_BG` lebih tinggi (`0.603` & `0.597`).
  - `t0 = 0.4`: `42%` piksel terpotong, kabut air jauh masih tebal (`DarkCh air jauh = 0.456`).
  - **`t0 = 0.3` dipilih:** penguatan maks `3.33×`, `Noise_BG` turun ke `0.492`, `DarkCh` tetap rendah (`0.246`), dan `CII = 1.290`.

### Cell `31`–`33` — Eksperimen Pemilihan Porsi Warna `WARNA_UDCP = 0.3`
- Menguji porsi warna UDCP `{100%, 50%, 30%, 20%, 10%, 0%}`:
  - `100%` (tanpa penjaga warna, seperti `radit.ipynb`): **`Pasir_C = 47.527`** (`Pasir b* = 47.188`, sangat kuning) dan `B/G = 0.684`.
  - **`30%` (`WARNA_UDCP = 0.3`) dipilih:** `Pasir_C` turun hampir separuh menjadi **`24.532`**, `R/G = 0.941`, `B/G = 0.832`, sementara `DarkCh` (`0.246`) dan `CII` (`1.290`) tetap baik.

### Cell `34`–`36` — `[EKSPERIMEN 2]` UDCP vs CLAHE-L
- **`UDCP (ω=0.85)` dipilih:** Kabut turun **-43%** (`DarkCh = 0.429 → 0.246`) dengan `Noise_BG = 0.492` dan `Pasir_C = 24.532`. `CLAHE-L` gagal menghilangkan kabut (`DarkCh = 0.407–0.369`) dan memicu `Noise_BG` hingga `1.107`.

---

## Cell `37`–`44` — §5. [ORANG 3] Tahap 4: Multiscale Fusion & Chroma Gain
- **Cell `38`:** Definisi `unsharp_norm`, `weights` ($W_L + W_S + W_E$), `gauss_pyr`, `lap_pyr`, `fusion` (4 level), dan `chroma_gain(1.12)`.
- **Cell `39`–`41` (Peta Bobot Fusion):** Porsi Input 1 (`UDCP`) rata-rata `0.504` (atas) dan `0.486` (bawah) — bekerja seperti campuran adaptif ~`50 : 50`.
- **Cell `42`–`44` (`[EKSPERIMEN 3]` — semua diberi `chroma_gain(1.12)`):**
  - `Sekuensial (Unsharp -> CLAHE-L)`: `CII = 5.071`, tapi `Noise_BG` meledak ke **`3.687`** dan `EPI` turun ke `0.875`.
  - `Unsharp Norm`: `EPI = 0.978`, tapi `Noise_BG = 1.599` dan `Pasir_C = 35.706`.
  - **`Multiscale Fusion` (Dipilih):** **`Noise_BG` paling rendah (`1.073`)**, **`EPI` sangat tinggi (`0.974`)**, warna lebih seimbang (`R/G = 0.919, B/G = 0.786, Pasir_C = 29.641`), dan kontras naik **2.03×** (`CII = 2.033`).

---

## Cell `45`–`49` — §6. [ORANG 3] Integrasi Pipeline & Cek Warna Pasir
- **Cell `46` (`jalankan_pipeline`):** Membungkus seluruh tahap (termasuk `t0` dan `warna`) dan memastikan `assert np.array_equal(...)` identik dengan eksekusi per tahap.
  - **Ringkasan `Asli → Final`:** `DarkCh`: `0.475 → 0.244` (**−49%**), `CII`: `1.000 → 2.033`, `UCIQE`: `0.253 → 0.314`, `R/G`: `0.294 → 0.919`, `B/G`: `0.894 → 0.786`, `Pasir_C`: `39.235 → 29.641`.
- **Cell `47`–`48` (Cek Petak Pasir per Tahap):**
  - `Pasir a*` (hijau–merah) pulih dari `-38.6` (asli) → `+3.2` (WB) → `+2.0` (Final, sangat netral).
  - `Pasir b*` (biru–kuning) naik perlahan dari `14.4` (WB) → `24.2` (UDCP 30%) → `29.6` (Final, akibat `chroma_gain`).

---

## Cell `50`–`61` — §7. [ORANG 4] Evaluasi Akhir, §8 Demo, & §9 Drive
- **Cell `50`–`52` (`EVAL` 10 metode termasuk `A4. Warna UDCP 100%` & `plot_matrix`):**
  - **A1 (Tanpa red comp):** `R/G` hanya `0.708` vs `0.919` (`★ FINAL`) → red comp krusial untuk warna.
  - **A2 (Tanpa denoising):** `Noise_BG` meledak ke **`6.055`** (5.6× `★ FINAL`) → denoising pra-UDCP paling menentukan kebersihan air.
  - **A4 (Warna UDCP 100%, seperti `radit.ipynb` lama):** `Pasir_C` melonjak ke **`57.032`** dan `B/G` jatuh ke `0.624` → membuktikan `WARNA_UDCP = 0.3` berhasil mencegah warna kekuningan ekstrem.
  - **`★ FINAL`:** Paling seimbang di semua aspek (`R/G = 0.919`, `B/G = 0.786`, `CII = 2.033`, `UCIQE = 0.314`, `Noise_BG = 1.073`, `DarkCh = 0.244`, `Pasir_C = 29.641`).
- **Cell `53`–`57`:** Grafik progres metrik (`fig_metrik_per_tahap.png`), *zoom* detail (`fig_before_after_zoom.png`), serta rangkuman *trade-off*, keterbatasan, dan kesimpulan.
- **Cell `58`–`59` (§8 Demo Live):** `DEMO = dict(alpha=1.0, p=6, denoise=True, omega=0.85, t0=0.3, warna=0.3, gain=1.12)` + slider `ipywidgets` jika dijalankan di Colab.
- **Cell `60`–`61` (§9 Drive):** Otomatis *mount* Drive di Colab (atau zip + download jika izin ditolak); di lokal tersimpan di folder `hasil/` (`47 file`).
