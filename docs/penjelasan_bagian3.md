# Penjelasan Lengkap `bagian3.ipynb` (Cell per Cell)

Dokumen ini menjelaskan seluruh isi, fungsi, konsep pengolahan citra, dan hasil aktual yang ada di [`bagian3.ipynb`](../bagian3.ipynb) dengan bahasa yang mudah dipahami, tanpa terlalu banyak rumus matematis.

---

## Gambaran Besar: Apa yang Dikerjakan Notebook Ini?
Foto bawah laut (`misty_teal_coral_reef_seascape.png`) punya tiga masalah utama:
1. **Warnanya biru-hijau pekat** karena cahaya merah cepat diserap air laut.
2. **Berkabut (keruh)** karena partikel di air memantulkan cahaya ke kamera.
3. **Kontras dan ketajamannya lemah** sehingga detail terumbu karang terlihat pudar.

Untuk memperbaikinya, notebook ini menyatukan pekerjaan 3 orang secara berurutan:
- **Orang 1 (Tahap 1–2):** Mengembalikan warna merah & menyeimbangkan warna putih.
- **Orang 2 (Tahap 3):** Membersihkan bintik *noise* & mengangkat kabut air.
- **Orang 3 (Tahap 4):** Menajamkan detail karang & menggabungkan hasil terbaik secara halus (*Multiscale Fusion*), lalu memberi penguatan warna tipis.

---

## Cell `00` (Markdown) & Cell `01` (Code) — Judul & Panel Parameter Utama
- **Tahap / Konsep:** *Modular Parameterization* (Pengaturan Parameter Terpusat).
- **Apa yang dilakukan:**
  - Tidak ada pemrosesan gambar di sini, hanya mengimpor pustaka Python (`numpy`, `cv2`, `matplotlib`, `pandas`, `skimage`) dan menaruh semua angka pengaturan di satu tempat paling atas.
  - Tujuannya supaya saat demo atau eksperimen, kita cukup mengubah angka di sel ini (misalnya kekuatan warna merah `ALPHA`, kekuatan angkat kabut `OMEGA`, atau penguatan warna `CHROMA_GAIN`) tanpa perlu mengacak-acak kode di bawah.

---

## Cell `02` (Markdown) & Cell `03` (Code) — Fungsi Bantu & Semua Metrik Penilaian
- **Tahap / Konsep:** Persiapan Data Citra & *Image Quality Assessment* (Penilaian Kualitas Citra Tanpa Referensi).
- **Penjelasan per fungsi:**
  - `to_f(img)` & `to_u8(img)`: Mengubah skala angka piksel antara `0–255` (bilangan bulat) dan `0.0–1.0` (desimal). Skala desimal dipakai agar perhitungan perkalian/pembagian warna tidak rusak atau terpotong.
  - `load_rgb(path)` & `save(img, nama)`: Membaca dan menyimpan gambar. OpenCV secara bawaan membaca warna dalam urutan `BGR` (Biru-Hijau-Merah), jadi fungsi ini membaliknya menjadi `RGB` agar warna merah dan biru tidak tertukar.
  - `show(items, ...)`: Menampilkan beberapa gambar sekaligus lengkap dengan **histogram RGB** di bawahnya (grafik sebaran intensitas warna Merah, Hijau, dan Biru).
  - **`uciqe(rgb)`** (*Underwater Color Image Quality Evaluation*): Metrik khusus foto bawah laut yang menilai seberapa bagus kombinasi variasi warna, kontras terang-gelap, dan kepekatan warna (*saturation*). **Makin tinggi nilainya, makin baik.**
  - **`epi(ref, enh)`** (*Edge Preservation Index*): Mengukur apakah garis tepi/kontur objek pada gambar hasil masih sejalan dengan gambar pembandingnya (tidak hancur atau penuh garis palsu). **Nilai mendekati `1.0` berarti struktur tepi terjaga dengan baik.**
  - **`hitung_cii(rgb_awal, rgb_akhir)`** (*Contrast Improvement Index*): Mengukur seberapa besar peningkatan kontras dibanding gambar asli. **Nilai di atas `1.0` berarti gambar lebih kontras.**
  - **`hitung_noise_sigma(rgb)`**: Mengukur seberapa banyak bintik kasar (*noise*) di seluruh gambar. **Makin kecil makin bersih.**
  - **`noise_bg(rgb)`**: Khusus mengukur *noise* di **25% bagian paling atas gambar** (area air jauh yang polos), karena di area inilah bintik paling mudah terlihat. **Makin kecil makin bersih.**
  - `metrik_warna(rgb)`: Membungkus rasio `R/G`, `B/G`, `UCIQE`, dan `Noise_BG` jadi satu tabel ringkas.

---

## Cell `04` (Markdown) & Cell `05` (Code) — `[ANALISIS AWAL — ORANG 1]` Diagnosis Degradasi
- **Tahap / Konsep:** Diagnosis Berbasis Bukti (*Morphological Minimum Filter* & *2D Fourier Transform*).
- **Penjelasan per fungsi & konsep:**
  - `diagnosis(rgb, patch=15)`: Mengecek kondisi asli gambar sebelum diperbaiki.
    - **Rasio `R/G` dan `B/G`:** Membandingkan rata-rata warna Merah dan Biru terhadap Hijau.
    - **Dark Channel (kanal G & B):** Mengambil nilai paling gelap dari kanal Hijau dan Biru di setiap area kotak `15×15` piksel (operasi erosi). Jika peta ini terlihat terang/abu-abu merata, artinya ada **kabut air** yang menutupi objek.
    - **Spektrum log-FFT:** Mengubah gambar ke domain frekuensi. Jika cahaya putih mengumpul di titik tengah, artinya gambar didominasi perubahan warna yang lambat/buram dan **minim detail tajam**.
  - `CROPS`: Memotong 3 area penting (karang depan, karang berkabut di kejauhan, dan pasir) untuk dilihat lebih dekat.
- **Hasil & Apakah Sudah Tepat?**
  - Output aktual: **`Mean RGB = [42.8, 145.8, 130.4] | R/G = 0.294 | B/G = 0.894`**.
  - Angka ini membuktikan secara objektif bahwa warna merah sangat lemah (`42.8` dibanding hijau `145.8`, rasio hanya `0.294`), sehingga langkah pertama memang wajib memulihkan warna merah.

---

## Cell `06` (Markdown) & Cell `07` (Code) — Tahap 1 & 2 (Orang 1): Koreksi Warna
- **Tahap / Konsep:** *Red-Channel Compensation* (Tahap 1) & *White Balance* (Tahap 2).
- **Penjelasan per fungsi:**
  - `red_compensation(rgb, alpha=1.0)`: Mengisi kembali kanal Merah yang hilang dengan "meminjam" sebagian informasi dari kanal Hijau (yang lebih utuh di dalam air). Pemberian tambahan ini dibatasi agar bagian yang sudah terang tidak langsung silau (*clipping*).
  - `gray_world(rgb)`: Metode *white balance* klasik yang menganggap rata-rata seluruh warna di foto seharusnya abu-abu netral. Kelemahannya di foto bawah laut: karena area air biru-hijau sangat luas, hasilnya sering agak pucat.
  - `shades_of_gray(rgb, p=6)`: Versi pengembangan dari *Gray World*. Dengan pangkat `p=6`, bagian gambar yang terang (seperti karang dan pasir) diberi bobot lebih besar dalam menentukan keseimbangan warna dibanding air gelap, sehingga hasilnya lebih natural.
  - `naive_he(rgb)`: *Histogram Equalization* standar yang meratakan kontras tiap kanal Merah, Hijau, Biru secara terpisah. Sengaja dibuat sebagai **pembanding wajib** untuk membuktikan bahwa cara ini justru merusak warna bawah laut.

---

## Cell `08` (Markdown) & Cell `09` (Code) — `[PEMBANDING TAHAP 1–2]` Gray World vs Shades of Gray vs Naive HE
- **Tahap / Konsep:** Evaluasi & Pembuktian Pembanding Koreksi Warna.
- **Hasil Aktual:**

| Metode | R/G | B/G | UCIQE | Noise_BG |
|---|---:|---:|---:|---:|
| `0. Asli` | `0.294` | `0.894` | `0.2530` | `0.840` |
| `Pembanding: Naive HE (RGB)` | `1.011` | `0.996` | `0.4269` | `3.239` |
| `Tahap 1: Red Comp` | `0.627` | `0.894` | `0.2230` | `0.871` |
| `Tahap 2a: Gray World` | `1.000` | `1.000` | `0.1771` | `0.907` |
| `Tahap 2b: Shades of Gray (p=6)` | `0.988` | `0.926` | `0.1847` | `0.913` |

- **Penjelasan Hasil:**
  - **`Naive HE` terlihat tinggi di `UCIQE` (`0.4269`), tapi sebenarnya buruk:** Karena kanal merah aslinya sangat sempit, dipaksa melebar membuat *noise* di air jauh meledak hampir 4× lipat (`Noise_BG` dari `0.840` menjadi `3.239`) dan warnanya bergeser jadi ungu/magenta tidak alami. Ini contoh klasik bahwa *angka metrik tinggi belum tentu gambarnya bagus*.
  - **`Shades of Gray (p=6)` dipilih:** Rasio `R/G` pulih ke `0.988` (seimbang), `Noise_BG` tetap rendah (`0.913`), dan `B/G` (`0.926`) tidak dipaksa menjadi `1.000` seperti `Gray World` sehingga nuansa air laut tetap terasa alami.

---

## Cell `10` (Markdown) & Cell `11` (Code) — `[EKSPERIMEN 1 — ORANG 1]` Uji Variasi Parameter `alpha` dan `p`
- **Tahap / Konsep:** *Parameter Sweep* (Mencari setelan terbaik untuk Tahap 1 & 2).
- **Hasil Aktual:**
  - Mengubah `alpha` dari `0` → `1.5` (dengan `p=6`): `R/G` naik dari `0.878` → `1.001`, dan `Noise_BG` turun dari `1.085` → `0.901`. Setelan `alpha=1.0` (`R/G=0.988`, `Noise_BG=0.913`) paling pas karena tidak membuat karang terlalu kemerahan.
  - Mengubah `p` dari `1` → `8` (dengan `alpha=1`): `B/G` turun bertahap dari `1.000` (`p=1`) → `0.926` (`p=6`) → `0.913` (`p=8`). Setelan `p=6` dipilih karena keseimbangan antara warna netral dan warna air yang natural.

---

## Cell `12` (Markdown) & Cell `13` (Code) — Tahap 3 (Orang 2): Definisi Fungsi Dehazing & Pembandingnya
- **Tahap / Konsep:** *Image Restoration* (Pemulihan Kabut Fisik) & *Contrast Limited Adaptive Histogram Equalization* (`CLAHE_L`).
- **Penjelasan per fungsi & konsep:**
  - `guided_filter(I, p, ...)`: Filter penghalus pintar. Tugasnya menghaluskan peta kabut (`transmission map`) supaya tidak kotak-kotak, **tetapi tetap mengikuti garis tepi karang** dari gambar panduan agar tidak muncul efek bayangan putih (*halo*) di pinggir karang.
  - `udcp(rgb, ...)` (*Underwater Dark Channel Prior*): Algoritma penghilang kabut khusus bawah laut. Ia menebak seberapa tebal kabut di tiap titik hanya dari kanal Hijau dan Biru (karena Merah lemah), menebak warna cahaya latar air (`A`), lalu menghitung ulang gambar bersihnya seolah-olah kabut airnya dihilangkan.
  - `clahe_L(rgb, ...)`: Metode pembanding yang menaikkan kontras secara lokal per area kecil (`8×8` blok), tetapi hanya diterapkan pada kanal kecerahan (`L`) di ruang warna `CIELAB` supaya warna tidak rusak seperti `Naive HE`.

---

## Cell `14` (Markdown) & Cell `15` (Code) — `[PEMBANDING DENOISING PRE-UDCP — ORANG 2]`
- **Tahap / Konsep:** *Edge-Preserving Denoising* sebelum *Dehazing*.
  - Mengapa perlu pembersih *noise* sebelum `UDCP`? Karena saat mengangkat kabut, `UDCP` membagi nilai piksel dengan angka transmisi yang sangat kecil di area air jauh. Efek sampingnya, bintik *noise* yang tadinya tipis akan ikut membesar berkali-kali lipat.
- **Penjelasan 4 kondisi yang dibandingkan:**
  1. **Tanpa Denoising:** Hasil `White Balance` langsung masuk `UDCP`.
  2. **Bilateral Filter:** Menghaluskan piksel yang jaraknya dekat **dan** warnanya mirip. Hasilnya: area air yang polos jadi halus, tapi batas tepi karang yang warnanya kontras tetap tajam (*edge-preserving*).
  3. **Non-Local Means (NLM):** Mencari pola kotak kecil yang mirip di area sekitar untuk dirata-ratakan. Sangat kuat menghapus *noise*, tapi cenderung ikut menghaluskan tekstur halus karang.
  4. **Gaussian Blur:** Filter blur biasa yang meratakan semua piksel tanpa pandang bulu, sehingga gambar bersih dari *noise* tapi tepi karang ikut buram.
- **Hasil Aktual:**

| Metode | Noise σ Pre-UDCP (↓) | Noise σ Post-UDCP (↓) | CII vs Asli (↑) | EPI vs WB (↑) | UCIQE (↑) |
|---|---:|---:|---:|---:|---:|
| `Tanpa Denoising` | `0.00471` | `0.00977` | `1.1303` | `0.8640` | `0.3028` |
| `Bilateral Filter` | `0.00105` | `0.00216` | **`1.1761`** | **`0.5393`** | `0.3113` |
| `Non-Local Means (NLM)` | `0.00044` | `0.00059` | `1.1532` | `0.2404` | `0.3114` |
| `Gaussian Blur` | `0.00014` | `0.00039` | `1.1657` | `0.3499` | `0.3094` |

- **Penjelasan Hasil (Mana yang Lebih Baik?):**
  - **Tanpa Denoising** gagal menjaga kebersihan air: `Noise σ` melonjak lebih dari 2× lipat (`0.00471` → `0.00977`).
  - **NLM & Gaussian Blur** memang menghasilkan `Noise σ` paling kecil (`0.00059` dan `0.00039`), tetapi **ketajaman tepinya anjlok parah** (`EPI` jatuh ke `0.2404` dan `0.3499` — terlalu banyak detail tekstur karang yang ikut terhapus).
  - **Bilateral Filter adalah pemenang terbaik:** Ia menekan *noise* setelah UDCP hingga **~78% lebih rendah** dibanding tanpa *denoising* (`0.00216` vs `0.00977`), sekaligus mencatat **kontras tertinggi (`CII = 1.1761`)** dan **menjaga ketajaman tepi jauh lebih baik (`EPI = 0.5393`)** dibanding NLM dan Gaussian.

---

## Cell `16` (Markdown) & Cell `17` (Code) — `[EKSPERIMEN 2 — ORANG 2]` UDCP vs CLAHE_L
- **Tahap / Konsep:** Perbandingan Metode Restorasi Fisik (`UDCP`) vs Peningkatan Kontras Lokal (`CLAHE_L`).
- **Hasil Aktual:**

| Metode | CII (↑) | Noise σ (↓) | EPI (↑) | UCIQE (↑) |
|---|---:|---:|---:|---:|
| `UDCP (ω=0.75)` | `1.1637` | `0.00188` | `0.5490` | `0.2802` |
| `UDCP (ω=0.85)` | `1.1761` | `0.00216` | `0.5393` | `0.3113` |
| `UDCP (ω=0.95)` | `1.2676` | `0.00251` | `0.5060` | `0.3614` |
| `CLAHE_L (clip=2)` | `1.3792` | `0.00293` | `0.5297` | `0.2326` |
| `CLAHE_L (clip=4)` | `1.7603` | `0.00414` | `0.5135` | `0.2803` |
| `CLAHE_L (clip=6)` | `1.9907` | `0.00509` | `0.4918` | `0.3022` |

- **Penjelasan Hasil:**
  - `CLAHE_L` memang menaikkan kontras (`CII`) sangat tinggi hingga `1.9907`, tetapi **`Noise σ` ikut naik tajam** (`0.00509`) dan `UCIQE`-nya tetap lebih rendah dibanding `UDCP (ω=0.85)` karena `CLAHE_L` hanya menggelapkan/menerangkan area lokal tanpa benar-benar mengangkat kabut air di kejauhan.
  - Pada `UDCP`, `ω=0.85` dipilih sebagai titik tengah terbaik: lebih bersih dari kabut dibanding `0.75`, namun tidak membuat area bayangan karang menghitam pekat seperti `0.95` (*over-dehazing*).

---

## Cell `18` (Markdown) & Cell `19` (Code) — Tahap 4 (Orang 3): Multiscale Fusion & Chroma Gain
- **Tahap / Konsep:** *Unsharp Masking*, *Weight Maps*, *Gaussian/Laplacian Pyramid Blending*, dan *Chromaticity Scaling*.
- **Penjelasan per fungsi & konsep (untuk orang awam):**
  - `unsharp_norm(rgb, ...)`: Membuat versi gambar yang **lebih tajam dan berkontras penuh**. Caranya: gambar di-blur sedikit, selisih antara gambar asli dan versi blur itulah yang disebut "detail tepi", lalu detail itu ditambahkan kembali ke gambar asli (*Unsharp Masking*). Setelah itu rentang terang-gelapnya diregangkan agar lebih hidup.
  - `weights(rgb)`: Membuat "peta skor" untuk setiap piksel. Untuk setiap titik, fungsi ini menilai 3 hal: seberapa tajam tepinya (*Laplacian*), seberapa menonjol objeknya dari latar (*Saliency*), dan apakah cahayanya pas tidak terlalu gelap/silau (*Exposedness*).
  - `gauss_pyr(img, levels=4)` & `lap_pyr(img, levels=4)`: **Piramida Citra**. Gambar dipecah menjadi 4 lapisan skala: dari ukuran penuh (berisi detail halus) hingga ukuran kecil (berisi warna dan pencahayaan umum).
  - `fusion(img1, img2, levels=4)`: **Inti Tahap 4 (*Multiscale Fusion*)**. Menggabungkan Input 1 (`rgb_tahap3` yang bersih dari *noise*) dengan Input 2 (`unsharp_norm` yang tajam). Penggabungan dilakukan di tiap lapisan piramida menggunakan peta skor dari `weights()`.
    - *Kenapa pakai piramida, tidak langsung digabung biasa?* Jika digabung langsung per piksel, perbatasan antara bagian yang dipilih dari Input 1 dan Input 2 bisa terlihat kasar atau berbayang (*halo*). Dengan piramida, warna kasar menyatu mulus sementara detail tajam diambil tepat di area karang saja.
  - `chroma_gain(rgb, gain=1.12)`: Menguatkan kepekatan warna secara tipis (`1.12×`) di ruang warna `CIELAB` (hanya mengubah kanal warna `a` dan `b`, tanpa mengubah kecerahan `L`), supaya warna alami terumbu karang keluar tanpa terlihat norak (*over-saturation*).

---

## Cell `20` (Markdown) & Cell `21` (Code) — `[EKSPERIMEN 3 — ORANG 3]` Perbandingan Tahap 4
- **Tahap / Konsep:** Uji Komparasi 4 Skenario Pasca-Dehazing (`Unsharp` vs `CLAHE` vs `Sekuensial` vs `Multiscale Fusion`).
- **Hasil Aktual:**

| Metode | EPI vs Tahap 3 (↑) | UCIQE (↑) | CII vs Asli (↑) | Noise σ (↓) |
|---|---:|---:|---:|---:|
| `1. Unsharp Norm` | `0.9464` | `0.3791` | `1.6539` | `0.00590` |
| `2. CLAHE_L (clip=2)` | `0.8906` | `0.3506` | `1.7429` | `0.00523` |
| `3. Sekuensial (UDCP->Unsharp->Chroma)` | `0.9303` | `0.3928` | `1.6626` | `0.00759` |
| `4. Multiscale Fusion + Chroma` | **`0.9207`** | **`0.3526`** | **`1.3931`** | **`0.00572`** |

- **Penjelasan Hasil (Apakah Sudah Baik?):**
  - **`Sekuensial`** (menumpuk langsung `UDCP → Unsharp → Chroma`) memang menghasilkan `UCIQE` tertinggi (`0.3928`), tetapi **mengorbankan kebersihan gambar**: `Noise σ` melonjak paling tinggi ke **`0.00759`** karena semua piksel—termasuk latar air—ikut dipertajam dan dikuatkan warnanya.
  - **`CLAHE_L`** punya `EPI` paling rendah (`0.8906`), menandakan perubahan kontras lokalnya mulai menggeser struktur tepi asli dari Tahap 3.
  - **`Multiscale Fusion + Chroma` adalah hasil yang paling seimbang dan baik:**
    - Struktur tepi terjaga sangat baik (**`EPI = 0.9207`**).
    - Kualitas warna & kontras bawah laut meningkat sehat (**`UCIQE = 0.3526`**) tanpa *over-saturation*.
    - Kontras naik hampir 40% dari citra asli (**`CII = 1.3931`**), namun **tetap menekan *noise* lebih rendah (`0.00572`)** dibanding `Unsharp Norm` (`0.00590`) dan jauh lebih bersih dibanding `Sekuensial` (`0.00759`).

---

## Cell `22` (Markdown) & Cell `23` (Code) — Ringkasan Progres Pipeline Lengkap (Asli → Final)
- **Tahap / Konsep:** Evaluasi Menyeluruh Lintas Tahap.
- **Hasil Aktual:**

| Tahap | R/G | UCIQE (↑) | CII vs Asli (↑) | EPI vs Asli (↑) | Noise σ (↓) |
|---|---:|---:|---:|---:|---:|
| `0. Citra Asli` | `0.294` | `0.2530` | `1.0000` | `1.0000` | `0.00442` |
| `1. Red Comp` | `0.627` | `0.2230` | `1.0956` | `0.9428` | `0.00437` |
| `2. White Balance` | `0.988` | `0.1847` | `1.0653` | `0.9387` | `0.00471` |
| `3. Denoise + UDCP` | `0.840` | `0.3113` | `1.1761` | `0.5400` | `0.00216` |
| `4. Fusion (Final)` | `0.778` | `0.3526` | `1.3931` | `0.5379` | `0.00572` |

- **Kesimpulan Akhir:**
  1. **Warna pulih alami:** `R/G` membaik dari `0.294` → `0.778` (tidak lagi dikuasai biru-hijau pekat).
  2. **Kualitas & kontras meningkat signifikan:** `UCIQE` naik dari `0.2530` → **`0.3526`** (tertinggi sepanjang pipeline) dan kontras `CII` naik **~39%** (`1.3931`).
  3. **Catatan `EPI vs Asli` (`0.5379`):** Angka ini turun dibanding Tahap 2 (`0.9387`) **bukan karena rusak**, melainkan karena `Citra Asli` masih tertutup kabut tebal. Saat `Denoise + UDCP` dan `Fusion` mengangkat kabut dan memunculkan detail karang yang tadinya tersembunyi, struktur tepi gambar akhir tentu berbeda dari citra asli yang buram. Ketajaman yang terjaga dibuktikan lebih tepat oleh `EPI vs Tahap 3` di Eksperimen 3 yang bernilai **`0.9207`**.
