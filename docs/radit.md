# Penjelasan Lengkap `finalbanget.ipynb` (Cell per Cell )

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

*sudah dijelaskan di ppt_function.md*

---

## Cell `07`–`11` — §2. [ORANG 1] Diagnosis Degradasi
### **Cell `08` (`diagnosis`) & Cell `09`:**
- **Code:**
  1. Meratakan citra menjadi daftar piksel, menghitung rata-rata tiap kanal R, G, B, lalu mengalikannya dengan 255 agar kembali ke skala 0–255
  2. Mengambil nilai minimum antara kanal Hijau dan Biru di setiap piksel
  3. Membuat jendela kotak persegi berukuran 15×15 piksel sebagai area pengamatan lokal
  4. Menerapkan erosi morfologi (filter minimum) untuk mengganti setiap piksel dengan nilai tergelap di dalam kotak 15×15 sekitarnya
  5. Mengubah citra ke grayscale, menghitung FFT 2D, menggeser frekuensi rendah ke tengah (```fftshift```), mengambil magnitudonya (```abs```), lalu memampatkan rentang nilainya dengan ```log(1 + x)``` agar spektrumnya terlihat jelas
- **Hasil:** 
  1. `Mean RGB = [42.8, 145.8, 130.4]`, `R/G = 0.294`, `B/G = 0.894`.
  2. `DarkCh = 0.475` (air atas `0.653` vs bawah `0.325`). Artinya gambar memiliki kabut karena dark channel seharusnya mendekati 0.
  3. **`99.83%` energi FFT menumpuk di frekuensi rendah** (pusat). Artinya gambar sangat halus dan minim detail tajam.
- **Note:** FFT (Fast Fourier Transform) mengubah citra ke domain frekuensi untuk memisahkan area halus/berkabut (frekuensi rendah di tengah) dari detail tepi tajam (frekuensi tinggi di pinggir)
### **Cell `10` & `11` (`CROPS`):**
- Memotong 3 area kritis: *Karang depan* (`R/G = 0.32`), *Karang berkabut* (`R/G = 0.26`), dan *Pasir* (`mean RGB = [58.6, 161.4, 130.5]`, `R/G = 0.36`).
- **Tambahan:**
```python
# Tambahan: bukti empiris kabut per crop (DarkCh tinggi & Kontras rendah = berkabut)
for n, (y0, y1, x0, x1) in CROPS.items():
    crop = rgb0[y0:y1, x0:x1]
    print(f"{n:30s} DarkCh = {dark_channel_mean(crop):.3f} | Kontras = {kontras_lokal(crop):.4f}")
```

---

## Cell `12`–`19` — §3. [ORANG 1] Tahap 1–2: Koreksi Warna & Eksperimen 1
### **Cell `13` & `14`:**
- `red_compensation`: $I_r'(x) = I_r(x) + \alpha (\bar{I}_g - \bar{I}_r)(1 - I_r(x)) I_g(x)$. Nilai merah baru = nilai merah lama `(R)` + [kekuatan `α`× seberapa jauh rata-rata hijau unggul dari rata-rata merah × sisa ruang agar tidak silau `(1 - R)` × nilai hijau di piksel itu `(G)`].
- `gray_world`: menyamakan rata-rata R, G, B. Nilai warna baru di tiap kanal = nilai warna lama × (rata-rata gabungan semua warna ÷ rata-rata kanal warna tersebut)
- `shades_of_gray(p=6)`: memakai norm pangkat-6 sehingga piksel terang (pasir/karang) dominan. Setiap nilai piksel dipangkatkan `p` dulu, lalu dirata-ratakan, lalu hasilnya diakar pangkat `p` lagi.
- `naive_he`: *Histogram Equalization* terpisah di R, G, B (`cv2.equalizeHist`).
- **Sumber:** 
  1. Ancuti CO, Ancuti C, De Vleeschouwer C, Bekaert P. Color Balance and Fusion for Underwater Image Enhancement. IEEE Trans Image Process. 2018 Jan;27(1):379-393. doi: 10.1109/TIP.2017.2759252. Epub 2017 Oct 5. PMID: 28981416.
  2. Buchsbaum, G. (1980). A spatial processor model for object colour perception. Journal of the Franklin Institute, 310(1), 1–26. https://doi.org/10.1016/0016-0032(80)90058-7
  3. Finlayson, G. D., & Trezzi, E. (2004). Shades of Gray and Colour Constancy. 37-41. Paper presented at 12th Color Imaging Conference: Color Science and Engineering Systems, Technologies, and Applications, Scottsdale, Arizona, United States.
### **Cell `15` & `16` (Hasil Tahap 1–2):**
  - `0. Asli`: `R/G = 0.294`, `Pasir_C = 39.235`, `UCIQE = 0.253`, `Noise_BG = 0.840`.
  - `Naive HE`: `R/G = 1.011`, `UCIQE = 0.427` (tertinggi), tetapi **rusak**: warnanya rusak (karang merah menyala), `Pasir_C` masih tinggi (`32.578`), dan `Noise_BG` melonjak ~4× (`3.239`).
  - `Gray World`: `Pasir_C` paling rendah (`10.289`), tetapi memaksa `R/G = B/G = 1.000` sehingga airnya jadi keunguan (`UCIQE = 0.177`).
  - **`Shades of Gray (p=6)` (Dipilih):** `R/G = 0.988`, `B/G = 0.926`, `Pasir_C` turun drastis ke **`14.734`**, `Noise_BG = 0.913`.
### **Cell `17`–`19` (`[EKSPERIMEN 1]`):**
 - Sweep `alpha` (`0, 0.5, 1.0, 1.5`) dan `p` (`1, 2, 4, 6, 8`). `alpha = 1.0` dan `p = 6` dipilih sebagai kompromi paling seimbang antara `R/G`, `Noise_BG`, dan nuansa air alami.
- `alpha = 1` dipilih karena sudah menaikkan R/G ke 0,99, menurunkan Pasir_C ke 14,7, dan menekan Noise_BG dari 1,09 → 0,91 (perbaikan ke alpha = 1,5 sudah terlalu kecil: 14,7 → 14,0).
- `p = 6` dipilih sebagai kompromi trade-off terbaik: p kecil (p = 1) memang membuat pasir paling netral (Pasir_C = 10,3) tetapi airnya jadi keunguan dan UCIQE terendah (0,177), sedangkan p = 6 menjaga warna air tetap natural (B/G = 0,93, UCIQE = 0,185) dengan harga pasir sedikit lebih krem (Pasir_C = 14,7).

---

## Cell `20`–`36` — §4. [ORANG 2] Tahap 3: Denoising, Dehazing, `t0`, & `WARNA_UDCP`

### Cell `21` & `22`: Definisi Fungsi
- `guided_filter(I, p, r=40, eps=1e-3)`: Menghaluskan peta transmisi `p` memakai `cv2.boxFilter` mengikuti garis tepi citra panduan `I` agar bebas *halo*.
- `udcp(rgb, omega=0.85, t0=0.3, ...)`: Menghilangkan kabut menggunakan *dark channel* G–B ($J = (I - A)/\max(t, t_0) + A$).
  1. Citra jernih ($J$) diperoleh dengan mengurangi foto asli berkabut ($I$) dengan cahaya kabut air ($A$), membaginya dengan tingkat kejernihan transmisi air yang dibatasi nilai aman minimal ($\max(t, t_0)$) agar tidak berlebihan, lalu menambahkan kembali cahaya latar ($A$) supaya pencahayaannya tetap alami.
  2. Intinya, kode udcp ini bekerja seperti mengupas plastik buram dari depan lukisan: pertama komputer mengecek warna Hijau dan Biru saja untuk memetakan seberapa tebal kabutnya lalu menebak warna asli cahaya kabut air ($A$) dari titik paling berkabut, setelah itu komputer membuat peta kejernihan air ($t$) yang sudah diamplas halus pinggirannya agar pas mengikuti lekuk karang dan diberi rem batas aman ($t_0$), lalu lapisan kabutnya dikupas dengan mengurangi foto asli dengan warna kabut dan membaginya dengan tingkat kejernihan air tersebut ($J = (I - A)/t + A$), dan terakhir warnanya dicampur ulang dengan warna foto sebelum dikupas supaya hasil white balance sebelumnya tetap alami dan tidak rusak.
- `clahe_L`: Pembanding peningkatan kontras lokal hanya pada kanal `L` (CIELAB).

### Cell `23`–`25` — `[PEMBANDING DENOISING PRE-UDCP]`
- **Algoritma Denoising:**
  1. Gaussian Filter: Menghilangkan noise dengan cara merata-ratakan nilai piksel di sekitarnya berdasarkan jarak kedekatan saja, sehingga bintik kasar hilang namun garis tepi objek ikut menjadi buram.
  2. Bilateral Filter: Menghilangkan noise dengan merata-ratakan piksel tetangga yang jaraknya dekat sekaligus memiliki warna yang mirip, sehingga area polos menjadi halus tanpa memburamkan garis tepi objek.
  3. NLM (Non-Local Means): Menghilangkan noise dengan mencari dan merata-ratakan potongan pola yang mirip di seluruh area gambar secara luas, sehingga detail tekstur halus objek paling terjaga meski proses komputasinya paling lambat.
- **Hasil:**
  1. **Tanpa Denoising:** `Noise_BG` melonjak **0.913 → 2.798** (~3.1×) setelah UDCP.
  2. **NLM & Gaussian:** `Noise_BG` rendah (`0.226` & `0.326`), tapi tepi karang ikut kabur (`EPI = 0.254` & `0.336`).
  3. **`Bilateral Filter` (Dipilih):** Menekan `Noise_BG Post-UDCP` **82%** (`2.798 → 0.492`) dengan `EPI` tertinggi di antara metode denoising (`0.546`) dan `CII = 1.290`.

### Cell `26`–`27` — Peta Transmisi & Cahaya Latar `A`
- A = [0.667, 0.643, 0.690] (kebiruan): Nilai kanal Biru (0.690) paling tinggi dibanding Merah (0.667) dan Hijau (0.643), artinya warna cahaya kabut air yang terdeteksi memang bernuansa biru-kehijauan alami—sesuai fisika bawah air karena cahaya biru paling banyak memantul di air jauh.
- Transmisi t: 0.305 (atas) vs 0.626 (bawah): Ingat bahwa t mengukur kejernihan/kedekatan (1 = dekat & jernih, 0 = jauh & berkabut). Bagian 25% atas adalah air laut jauh yang berkabut tebal sehingga skornya rendah (0.305), sedangkan bagian 25% bawah adalah terumbu karang yang dekat kamera sehingga airnya jauh lebih jernih (0.626). Ini membuktikan peta kedalaman UDCP bekerja akurat.
- 22.25% piksel dibatasi oleh t0 = 0.3: Sekitar 22% area foto (terutama air laut terbuka di bagian atas) saking tebal kabutnya punya nilai tembus pandang di bawah 0.3. Angka-angka itu sengaja ditahan di batas aman t0 = 0.3 supaya saat dibagi di rumus UDCP, area air jauhnya tidak meledak menjadi terang silau dan penuh bintik noise.

### Cell `28`–`30` — Eksperimen Pemilihan `t0 = 0.3`
1. Batas bawah transmisi ($t_0$) adalah angka minimal paling kecil yang diizinkan untuk nilai kejernihan air ($t$)—gunanya sebagai rem pengaman agar rumus pembagian UDCP tidak meledak saat memproses area air laut yang sangat jauh dan berkabut tebal.
2. Menguji `t0` `{0.1, 0.2, 0.3, 0.4}`:
    - `t0 = 0.1` & `0.2`: penguatan hingga `5.8×` & `5.0×`, `Noise_BG` lebih tinggi (`0.603` & `0.597`).
    - `t0 = 0.4`: `42%` piksel terpotong, kabut air jauh masih tebal (`DarkCh air jauh = 0.456`).
    - **`t0 = 0.3` dipilih:** penguatan maks `3.33×`, `Noise_BG` turun ke `0.492`, `DarkCh` tetap rendah (`0.246`), dan `CII = 1.290`.

### Cell `31`–`33` — Eksperimen Pemilihan Porsi Warna `WARNA_UDCP = 0.3` (0.3 berarti 30% warna dari UDCP dan mempertahankan 70% warna dari hasil white balance sebelumnya)
1. Eksperimen Pemilihan Porsi Warna (WARNA_UDCP = 0.3) adalah percobaan untuk menentukan seberapa besar persentase warna baru hasil kupasan UDCP yang dicampur dengan warna asli dari tahap white balance di ruang warna CIELAB (kanal a* dan b*)
2. Gunanya apa: Untuk mencegah warna foto rusak atau kembali membiru/menghijau setelah kabut dikupas—karena rumus UDCP sering membuat saturasi warna bergeser aneh dan merusak keseimbangan warna pasir (Pasir_C) yang sudah susah payah diperbaiki di Tahap 1 (White Balance)
3. Menguji porsi warna UDCP `{100%, 50%, 30%, 20%, 10%, 0%}`:
    - `100%`: **`Pasir_C = 47.527`** (`Pasir b* = 47.188`, sangat kuning) dan `B/G = 0.684`.
    - **`30%` (`WARNA_UDCP = 0.3`) dipilih:** `Pasir_C` turun hampir separuh menjadi **`24.532`**, `R/G = 0.941`, `B/G = 0.832`, sementara `DarkCh` (`0.246`) dan `CII` (`1.290`) tetap baik.

### Cell `34`–`36` — `[EKSPERIMEN 2]` UDCP vs CLAHE-L
- **`UDCP (ω=0.85)` dipilih:** Kabut turun **-43%** (`DarkCh = 0.429 → 0.246`) dengan `Noise_BG = 0.492` dan `Pasir_C = 24.532`. `CLAHE-L` gagal menghilangkan kabut (`DarkCh = 0.407–0.369`) dan memicu `Noise_BG` hingga `1.107`.
- UDCP mengungguli CLAHE-L tunggal dalam kejernihan: UDCP benar-benar mengupas lapisan kabut air (menurunkan DarkCh secara drastis), sedangkan CLAHE-L hanya menajamkan kontras tanpa menghilangkan kabut putih dan justru meledakkan bintik noise (Noise_BG) pada clip = 4 dan 6.
- Kenapa ω = 0.85 dipilih dibanding 0.75 dan 0.95: Nilai ω = 0.75 masih menyisakan kabut yang cukup tebal, sementara ω = 0.95 terlalu agresif sehingga area karang menjadi terlalu gelap dan warna pasir kembali bergeser (Pasir_C naik), menjadikan ω = 0.85 titik tengah paling seimbang antara kejernihan, kecerahan alami, dan noise rendah.

---

### Cell `37`–`44` — §5. [ORANG 3] Tahap 4: Multiscale Fusion & Chroma Gain
1. Function di **Cell `38`:** 
    - unsharp_norm(rgb, sigma=2.0, amount=1.0) (Bikin Input Kedua yang Tajam & Kontras): 
        - Mengurangi gambar dengan versi blur-nya (rgb - blur) untuk mengambil garis tepi halus, lalu menambahkannya kembali ke foto agar detail karang lebih tajam (unsharp masking).
        - Memotong 0,5% piksel paling gelap dan paling terang (np.percentile), lalu meregangkan rentang kecerahan sisanya agar kontras makin kuat.
        - Intinya, foto dibuat lebih tajam dengan membuat versi buremnya dulu untuk mengambil selisih garis detailnya lalu ditempelkan kembali ke foto asli, setelah itu rentang kecerahannya diregangkan dari batas tergelap ke terterang agar kontrasnya lebih tegas dan tidak pucat.
    - weights(rgb, pisah=False) (Menilai "Kualitas" Tiap Piksel untuk Bahan Pemilih):
        - Menghitung 3 skor kualitas di tiap titik piksel: ketajaman garis tepi (w_lap pakai operator Laplacian), seberapa mencolok warnanya dibanding sekitar (w_sal atau saliency di ruang LAB), dan seberapa pas pencahayaannya dekat nilai tengah abu-abu 0.5 (w_exp atau exposedness, agar tidak terlalu gelap/silau).
        - Ketiga skor dijumlahkan menjadi satu peta bobot: makin tinggi skor suatu piksel di satu gambar, makin besar porsinya dipakai saat penggabungan.
        - Intinya, fungsi weights menilai kualitas setiap piksel dengan menjumlahkan skor ketajaman tepi (w_lap), kemencolokan warna (w_sal), dan kecerahan yang pas tidak terlalu gelap atau silau (w_exp) agar komputer tahu bagian mana yang paling layak diambil lebih banyak saat menggabungkan dua gambar.
    - gauss_pyr(img, levels=4) (Membuat Piramida Skala Kasar–Halus): Intinya, fungsi gauss_pyr membuat 4 salinan gambar dengan cara memburamkan detail halusnya sekaligus mengecilkan resolusi dimensinya menjadi setengah secara bertahap (pyrDown), sehingga komputer bisa memisahkan tekstur tajam di ukuran asli hingga blok pencahayaan dan warna global yang kasar di ukuran terkecil.
    - lap_pyr(img, levels=4) (Memecah Detail Gambar Per Ukuran Skala):
        - Menghitung selisih antara tiap tingkat di piramida Gaussian dengan tingkat di bawahnya yang diperbesar lagi (pyrUp).
        - Hasilnya memisahkan gambar menjadi 4 lapisan detail: lapisan paling atas berisi tekstur sangat halus, lapisan tengah berisi bentuk sedang, dan lapisan paling bawah (gp[-1]) berisi warna dasar global.
        - Intinya, fungsi lap_pyr menghitung selisih antara tiap tingkat piramida Gaussian dengan tingkat di bawahnya yang diperbesar kembali (gp[i] - pyrUp(gp[i+1])) untuk memisahkan lapisan gambar dari detail garis paling halus hingga warna dasar global di tingkat terkecil.
    - fusion(img1, img2, levels=4) (Inti Penggabungan Dua Gambar Tanpa Bekas Sambungan):
        - Menormalisasi peta skor kedua gambar (w1 / tot dan w2 / tot) agar total bobot di tiap piksel tepat 1.0, lalu mengubah peta bobot itu menjadi piramida Gaussian dan kedua gambar menjadi piramida Laplacian.
        - Mengalikan dan menjumlahkan kedua gambar per tingkat skala (gp_w1 * lp1 + gp_w2 * lp2)—dengan cara ini, detail tajam digabung di skala halus dan cahaya/warna digabung di skala kasar sehingga tidak muncul garis batas aneh (halo).
        - Menyusun ulang gambar dari tingkat paling kecil ke ukuran penuh (pyrUp(...) + blended[i]).
        - Intinya, fungsi lap_pyr menghitung selisih antara tiap tingkat piramida Gaussian dengan tingkat di bawahnya yang diperbesar kembali (gp[i] - pyrUp(gp[i+1])) untuk memisahkan lapisan gambar dari detail garis paling halus hingga warna dasar global di tingkat terkecil.
    - chroma_gain(rgb, gain=1.12) (Penyedap Warna Akhir di CIELAB): Intinya, fungsi chroma_gain menyegarkan saturasi warna sebesar 12% (gain=1.12) dengan menarik nilai warna pada kanal a dan b menjauhi titik netral 128.0 di ruang warna CIELAB tanpa menyentuh kecerahan (L), sehingga warna terumbu karang tampak lebih hidup namun pencahayaannya tetap alami.

2. **Cell `39`–`41` (Peta Bobot Fusion):** 
    - Fungsi kode: Menampilkan peta panas (heatmap) buat ngecek pembagian porsi antara Input 1 (UDCP) dan Input 2 (unsharp_norm) di tiap bagian foto.
    - Pernyataan 50 : 50 itu benar: Total porsi keduanya memang berimbang di kisaran 50% : 50%, tapi pembagiannya adaptif menyesuaikan isi gambar di tiap titik.
    - Air jauh di atas (0.504 Input 1): Sedikit lebih banyak pakai UDCP karena area air yang polos butuh hasil yang mulus dan nggak memicu bintik noise.
    - Karang dekat di bawah (0.486 Input 1 / 0.514 Input 2): Lebih banyak pakai versi tajam (unsharp_norm) karena lekukan karang punya banyak garis tepi yang bikin skor ketajamannya tinggi.

3. **Cell `42`–`44` (`[EKSPERIMEN 3]` — semua diberi `chroma_gain(1.12)`):**
    - chroma_gain(1.12) adalah langkah "penyedap" akhir untuk menaikkan kepekatan warna (saturasi) sebesar 12% secara seragam di ruang warna CIELAB tanpa mengubah kecerahan foto, agar warna terumbu karang terlihat lebih segar dan hidup setelah proses penggabungan.
    - `Sekuensial (Unsharp -> CLAHE-L)`: `CII = 5.071`, tapi `Noise_BG` meledak ke **`3.687`** dan `EPI` turun ke `0.875`.
    - `Unsharp Norm`: `EPI = 0.978`, tapi `Noise_BG = 1.599` dan `Pasir_C = 35.706`.
    - **`Multiscale Fusion` (Dipilih):** **`Noise_BG` paling rendah (`1.073`)**, **`EPI` sangat tinggi (`0.974`)**, warna lebih seimbang (`R/G = 0.919, B/G = 0.786, Pasir_C = 29.641`), dan kontras naik **2.03×** (`CII = 2.033`).

---

### Cell `45`–`49` — §6. [ORANG 3] Integrasi Pipeline & Cek Warna Pasir
1. **Cell `46` (`jalankan_pipeline`):**
    - Kode pada Cell 46 menyatukan seluruh tahapan perbaikan citra bawah air dari awal hingga akhir menjadi satu fungsi terpadu (jalankan_pipeline), sekaligus memvalidasi, menyimpan, dan mengevaluasi progres metriknya di setiap tahap:
    - Merangkai 4 Tahap Utama dalam Satu Fungsi (jalankan_pipeline): Fungsi ini memproses gambar mentah (0. Asli) secara berurutan mulai dari memulihkan kanal merah yang hilang di dalam air (1. Red Comp), menyeimbangkan warna dominan biru-hijau (2. White Balance dengan Shades of Gray), menghaluskan noise pakai Bilateral Filter lalu mengupas kabut air (3. Denoise + UDCP), hingga menggabungkan hasil UDCP dengan versi tajamnya (unsharp_norm) lewat Multiscale Fusion dan menyegarkan saturasi warna (4. Fusion (Final)).
    - Menyimpan Snapshot Setiap Tahap (dict S): Alih-alih hanya mengeluarkan gambar akhir, fungsi ini menyimpan hasil citra di tiap tahapan ke dalam kamus (dictionary) S sehingga perubahan visual dari tahap 0 sampai tahap 4 bisa dilacak dan dibandingkan satu per satu.
    - Validasi Konsistensi Kode (assert np.array_equal(...)): Baris assert berfungsi sebagai pengecekan otomatis untuk memastikan bahwa gambar akhir yang dihasilkan oleh fungsi jalankan_pipeline identik 100% (sama persis nilai pikselnya) dengan hasil eksperimen manual per sel sebelumnya (kandidat_exp3[3][1]), sehingga bebas dari bug atau salah parameter.
    - Rekap Evaluasi & Visualisasi Lengkap (metrik_per_tahap.csv & fig_pipeline_lengkap): Kode di bagian bawah otomatis menghitung seluruh metrik kualitas (kontras, noise, ketajaman tepi, dan keseimbangan warna) di setiap tahap lalu menyimpannya ke tabel CSV, menyimpan gambar final (tahap4_final_fusion), serta menampilkan kelima gambar tahapan secara berjejer untuk membuktikan peningkatan kualitas yang bertahap.
    - **Ringkasan `Asli → Final`:** `DarkCh`: `0.475 → 0.244` (**−49%**), `CII`: `1.000 → 2.033`, `UCIQE`: `0.253 → 0.314`, `R/G`: `0.294 → 0.919`, `B/G`: `0.894 → 0.786`, `Pasir_C`: `39.235 → 29.641`.
2. **Cell `47`–`48` (Cek Petak Pasir per Tahap):**
    - `Pasir a*` (hijau–merah) pulih dari `-38.6` (asli) → `+3.2` (WB) → `+2.0` (Final, sangat netral).
    - `Pasir b*` (biru–kuning) naik perlahan dari `14.4` (WB) → `24.2` (UDCP 30%) → `29.6` (Final, akibat `chroma_gain`).

---

## Cell `50`–`61` — §7. [ORANG 4] Evaluasi Akhir, §8 Demo, & §9 Drive
1. **Cell `50`–`52` (`EVAL` 10 metode termasuk `A4. Warna UDCP 100%` & `plot_matrix`):**

**A. Apa yang Dilakukan?**
- **Mengumpulkan 10 skenario langsung dari memori (`EVAL`):**
  - **1 Baseline:** `0. Asli` (`rgb0`).
  - **4 Metode Pembanding (`P1–P4`):** `P1. Naive HE (RGB)`, `P2. Gray World saja`, `P3. CLAHE-L saja`, `P4. Sekuensial`.
  - **4 Uji Ablasi (`A1–A4`):** Menjalankan ulang `jalankan_pipeline()` dengan mengubah/mematikan **1 komponen saja** (`alpha=0`, `denoise=False`, `omega=0.95`, `warna=1.0`) untuk membuktikan kontribusi tiap tahap.
  - **1 Hasil Akhir:** `★ FINAL` (`rgb_final`).
- **Menghitung seluruh 9 metrik sekaligus (`metrik(rgb0, v)`):**
  - Menghitung `R/G`, `B/G`, `CII`, `UCIQE`, `EPI`, `Noise_BG`, `Entropy`, `DarkCh`, dan `Pasir_C` untuk ke-10 metode, lalu menyimpannya ke `hasil/comparison_matrix.csv`.
- **Membuat Heatmap Comparison Matrix (`plot_matrix`):**
  - Menormalisasi tiap kolom ke rentang `0–1` sesuai arah baiknya (`→ 1` untuk `R/G, B/G`; `↑` untuk `CII, UCIQE, EPI`; `↓` untuk `Noise_BG, DarkCh, Pasir_C`; netral `~` untuk `Entropy`).
  - Memberi warna **hijau = terbaik** dan **merah = terburuk** per kolom, lalu menyimpannya ke `hasil/fig_comparison_matrix.png`.
- **Menampilkan Grid Visual + Histogram (`show`):**
  - Menyimpan perbandingan gambar dan histogram RGB kesepuluh metode ke `hasil/fig_comparison_semua.png` agar angka metrik selalu dicek bersama visualnya.

**B. Penjelasan Hasil**
| Metode | R/G →1 | B/G →1 | CII ↑ | UCIQE ↑ | EPI ↑ | Noise_BG ↓ | DarkCh ↓ | Pasir_C ↓ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `0. Asli` | `0.294` | `0.894` | `1.000` | `0.253` | `1.000` | `0.840` | `0.475` | `39.235` |
| `P1. Naive HE (RGB)` | `1.011` | `0.996` | `3.349` | **`0.427`** | `0.904` | `3.239` | `0.400` | `32.578` |
| `P2. Gray World saja` | **`1.000`** | **`1.000`** | `1.313` | `0.198` | `0.980` | `1.135` | `0.367` | `28.710` |
| `P3. CLAHE-L saja` | `0.988` | `0.918` | `1.967` | `0.240` | `0.536` | **`0.515`** | `0.402` | **`16.610`** |
| `P4. Sekuensial` | `0.918` | `0.786` | **`5.071`** | `0.375` | `0.450` | `3.687` | `0.230` | `35.551` |
| `A1. Tanpa red comp (α=0)` | `0.708` | `0.809` | `1.936` | `0.315` | `0.529` | `0.958` | `0.232` | `36.161` |
| `A2. Tanpa denoising` | `0.928` | `0.788` | `3.355` | `0.313` | `0.909` | `6.055` | `0.213` | `29.422` |
| `A3. ω = 0.95` | `0.912` | `0.758` | `2.121` | `0.330` | `0.523` | `1.051` | `0.211` | `32.508` |
| `A4. Warna UDCP 100%` | `0.786` | `0.624` | `1.862` | `0.350` | `0.547` | `0.972` | **`0.198`** | `57.032` |
| **`★ FINAL`** | `0.919` | `0.786` | `2.033` | `0.314` | `0.524` | `1.073` | `0.244` | `29.641` |

- **Tidak ada metode yang menang di semua kolom:** Pemilihan metode akhir adalah kompromi antara warna, kabut, kontras, detail, dan noise.
- **Pembanding (`P1–P4`):**
  - **`P1. Naive HE`:** Menang di `R/G`, `B/G`, dan `UCIQE` (`0.427`), tetapi warnanya rusak (karang merah menyala) dan `Noise_BG` melonjak ke `3.239` → bukti **metrik tinggi ≠ visual bagus**.
  - **`P2. Gray World saja`:** `R/G = B/G = 1.000`, tetapi air bergeser keunguan, `UCIQE` terendah (`0.198`), dan kabut masih tebal (`DarkCh = 0.367`).
  - **`P3. CLAHE-L saja`:** `Noise_BG` (`0.515`) dan `Pasir_C` (`16.610`) terbaik, tetapi **gagal menghilangkan kabut** (`DarkCh = 0.402` vs `0.244` `★ FINAL`).
  - **`P4. Sekuensial`:** Kontras tertinggi (`CII = 5.071`), tetapi `Noise_BG` meledak ke **`3.687`** (3,4× `★ FINAL`) dan `EPI` terendah (`0.450`).
- **Uji Ablasi (`A1–A4`):**
  - **`A1. Tanpa red comp`:** `R/G` turun ke `0.708` dan `Pasir_C` naik ke `36.161` → membuktikan Tahap 1 penting untuk memulihkan warna merah.
  - **`A2. Tanpa denoising`:** `Noise_BG` melonjak paling parah ke **`6.055`** (5,6× `★ FINAL`) → membuktikan *Bilateral denoising* pra-UDCP paling menentukan kebersihan air.
  - **`A3. ω = 0.95`:** Kabut sedikit lebih tipis (`0.211`), tetapi pasir lebih kuning (`Pasir_C = 32.508`) dan gambar lebih gelap.
  - **`A4. Warna UDCP 100%`:** `Pasir_C` melonjak ke **`57.032`** dan `B/G` jatuh ke `0.624` (pasir kuning pekat) → membuktikan penjaga warna `WARNA_UDCP = 0.3` sangat dibutuhkan.
- **`★ FINAL`:** Paling seimbang secara visual maupun angka (`R/G = 0.919`, `CII = 2.033`, `DarkCh = 0.244` turun 49%, `Pasir_C = 29.641`, dan `Noise_BG = 1.073` tetap terkendali).

2. **Cell `53`–`57`:** Grafik progres metrik (`fig_metrik_per_tahap.png`), *zoom* detail (`fig_before_after_zoom.png`), serta rangkuman *trade-off*, keterbatasan, dan kesimpulan.
3. **Cell `58`–`59` (§8 Demo Live):** `DEMO = dict(alpha=1.0, p=6, denoise=True, omega=0.85, t0=0.3, warna=0.3, gain=1.12)` + slider `ipywidgets` jika dijalankan di Colab.
4. **Cell `60`–`61` (§9 Drive):** Otomatis *mount* Drive di Colab (atau zip + download jika izin ditolak); di lokal tersimpan di folder `hasil/` (`47 file`).
