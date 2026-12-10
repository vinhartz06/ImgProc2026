# Ringkasan Tugas Akhir Kelompok 4

**Kasus 04: Terumbu Karang Bawah Laut** · Notebook: `finalbanget.ipynb`

> Nomor **[n]** = angka di kiri sel kode setelah *Run All* dari atas.
> Tanda **↑** = makin besar makin baik, **↓** = makin kecil makin baik, **→ 1** = makin dekat 1 makin baik.

**Versi satu kalimat:** merahnya dikembalikan, warnanya dinetralkan, noise-nya dihaluskan, kabutnya dikurangi sambil warnanya dijaga, lalu versi bersih dan versi tajamnya digabung.

---

## 1. Masalah pada citra (Diagnosis)

| Masalah                                               | Bukti                                                                                        | Sel      |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------- |
| **Warna biru-hijau** (merah hilang diserap air) | rata-rata R, G, B = 43 / 146 / 130, jadi R/G cuma 0,29                                       | [5]      |
| **Berkabut**                                    | dark channel rata-rata 0,48; lebih tinggi di air jauh (0,65) daripada di bagian bawah (0,33) | [5]      |
| **Kontras rendah**                              | histogram merah sempit (hanya 13–81 dari 0–255), detail karang jauh hampir hilang          | [5], [6] |

FFT (energi 99,8 % di frekuensi rendah) hanya bukti **pendukung**, karena foto alami pada umumnya juga begitu.

---

## 2. Alur pengerjaan

```text
Citra asli → Red Compensation → White Balance (Shades of Gray) → Bilateral → UDCP + penjaga warna → Fusion + Chroma Gain → Hasil akhir → Evaluasi
```

| Langkah              | Oleh    | Sel        | Yang dikerjakan                                                           | Pengaruhnya                                                         |
| -------------------- | ------- | ---------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Persiapan            | Bersama | [1]–[4]   | parameter, fungsi bantu, metrik, memuat citra                             | –                                                                  |
| Diagnosis            | Orang 1 | [5], [6]   | histogram, FFT, dark channel, crop                                        | bukti kerusakan citra                                               |
| Red compensation     | Orang 1 | [7], [8]   | menambah merah yang hilang dengan meminjam dari hijau                     | R/G 0,29 →**0,63**                                           |
| White balance        | Orang 1 | [7], [8]   | menetralkan warna cahaya                                                  | R/G →**0,99**, Pasir_C 39 → **15**                    |
| Denoising bilateral  | Orang 2 | [11]       | menghaluskan noise sebelum kabut dibuang                                  | noise setelah UDCP turun**82 %**, tapi detail halus berkurang |
| UDCP + penjaga warna | Orang 2 | [10], [12] | mengurangi kabut                                                          | kabut 0,43 →**0,25**, tapi citra lebih gelap                 |
| Fusion + chroma gain | Orang 3 | [16], [18] | menggabungkan versi bersih dan versi tajam, lalu menguatkan warna sedikit | kontras 1,29 →**2,03**, tapi noise naik 0,49 → 1,07         |
| Integrasi            | Orang 3 | [19], [20] | semua tahap jadi satu fungsi + cek warna pasir                            | –                                                                  |
| Evaluasi             | Orang 4 | [21]–[23] | membandingkan 10 hasil, grafik, before/after                              | bukti kelebihan dan kekurangan                                      |
| Demo, simpan         | Bersama | [24], [25] | mengubah parameter langsung, menyimpan ke Drive                           | –                                                                  |

---

## 3. Model dan rumus

Tidak ada model AI. Semuanya metode image processing klasik.

| Metode                     | Rumus                                                               | Arti sederhananya                                                                       |
| -------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Red compensation** | `R' = R + α (rata² G − rata² R) (1 − R) G`                   | merah ditambah dari hijau; piksel yang merahnya sudah terang hampir tidak ditambah      |
| **Shades of Gray**   | `e = (rata² Iᵖ)^(1/p)`, lalu tiap kanal dikali `rata² e / e` | warna cahaya ditebak dari piksel terang, lalu dinetralkan                               |
| **Model kabut**      | `I = J·t + A·(1 − t)`                                          | foto = objek × t + warna air × (1 − t); t = porsi cahaya objek yang sampai ke kamera |
| **UDCP**             | `J = (I − A) / t + A`                                            | rumus kabut dibalik; kabut dicari dari kanal G dan B saja                               |
| **Penjaga warna**    | L dari UDCP; a\*, b\* = 30 % UDCP + 70 % white balance              | kabut dikurangi lewat kecerahan, warna tidak ikut jadi kuning pekat                     |
| **Fusion**           | gabungan per skala = Σ (bobot × detail)                           | tiap piksel mengambil porsi dari versi bersih dan versi tajam                           |

---

## 4. Parameter

Semua diatur di **sel [1]**. Khusus demo, diganti di sel [24].

### Sudah diuji (ada tabel buktinya)

| Parameter            | Fungsinya                               | Kalau dinaikkan                                           | Diuji di |
| -------------------- | --------------------------------------- | --------------------------------------------------------- | -------- |
| `ALPHA` = 1.0      | kekuatan menambah merah                 | merah makin banyak; lewat dari 1 hampir tidak ada bedanya | [9]      |
| `P_SOG` = 6        | pengaruh piksel terang di white balance | warna air lebih terjaga, pasir sedikit lebih krem         | [9]      |
| `OMEGA` = 0.85     | seberapa banyak kabut dibuang           | lebih jernih, tapi lebih gelap dan kuning                 | [15]     |
| `T0` = 0.3         | batas penguatan noise (maksimum 3,3×)  | noise turun, kabut air jauh lebih tersisa                 | [13]     |
| `WARNA_UDCP` = 0.3 | porsi warna dari UDCP                   | air lebih biru, tapi pasir lebih kuning                   | [14]     |

### Belum diuji satu per satu (pengaruhnya menurut teori)

| Parameter                                                       | Fungsinya                        | Kalau dinaikkan                                  |
| --------------------------------------------------------------- | -------------------------------- | ------------------------------------------------ |
| `BILATERAL_D` = 7, `SIGMA_COLOR` = 35, `SIGMA_SPACE` = 35 | luas dan kekuatan penghalusan    | lebih bersih, tapi detail makin hilang           |
| `PATCH_UDCP` = 15                                             | ukuran kotak untuk mencari kabut | perkiraan lebih stabil, tapi lebih kasar di tepi |
| `GF_RADIUS` = 40, `GF_EPS` = 0.001                          | menghaluskan peta kabut          | peta makin halus, tapi bisa muncul halo          |
| `UNSHARP_SIGMA` = 2, `UNSHARP_AMOUNT` = 1                   | lebar dan kekuatan penajaman     | lebih tajam, tapi noise naik                     |
| `PYR_LEVELS` = 4                                              | jumlah skala di fusion           | campuran lebih mulus                             |
| `CHROMA_GAIN` = 1.12                                          | kekuatan warna akhir             | lebih jenuh, tapi kuningnya ikut naik            |

`NLM_H`, `GAUSS_SIGMA`, dan `CLAHE_CLIP` hanya untuk metode **pembanding**, jadi tidak memengaruhi hasil akhir.

---

## 5. Metrik (sel [3])

| Metrik             | Arah | Yang diukur                                                  |
| ------------------ | ---- | ------------------------------------------------------------ |
| **R/G, B/G** | → 1 | keseimbangan warna                                           |
| **Pasir_C**  | ↓   | jarak warna pasir dari netral                                |
| **DarkCh**   | ↓   | tebalnya kabut                                               |
| **CII**      | ↑   | kontras lokal dibanding citra asli                           |
| **EPI**      | ↑   | detail/tepi yang masih terjaga                               |
| **Noise_BG** | ↓   | noise di air jauh (25 % baris atas)                          |
| **UCIQE**    | ↑   | kualitas umum citra bawah air; bisa tertipu warna yang salah |
| **Entropy**  | –   | pendukung saja                                               |

PSNR/SSIM tidak dipakai karena tidak ada citra pembanding yang bersih (*ground truth*).

| Tahap     | Metrik penentu    | Metrik pengecek efek samping |
| --------- | ----------------- | ---------------------------- |
| Warna     | R/G, B/G, Pasir_C | Noise                        |
| Denoise   | Noise             | EPI                          |
| Kabut     | DarkCh            | Pasir_C, Noise               |
| Penajaman | EPI + Noise       | CII, UCIQE                   |

---

## 6. Perbandingan metode dan alasan pemilihan

Angka **tebal** = terbaik di kolom itu, ✅ = yang dipilih.

### 6.1 Warna: Naive HE vs Gray World vs Shades of Gray (sel [8])

|                             | R/G → 1       | B/G → 1       | Pasir_C ↓     | Noise ↓       | UCIQE ↑        |
| --------------------------- | -------------- | -------------- | -------------- | -------------- | --------------- |
| Naive HE                    | 1,01           | 0,996          | 32,6           | 3,24           | **0,427** |
| Gray World                  | **1,00** | **1,00** | **10,3** | **0,91** | 0,177           |
| **Shades of Gray** ✅ | 0,99           | 0,93           | 14,7           | **0,91** | 0,185           |

- **Kenapa metrik ini:** masalahnya merah hilang, jadi dicek keseimbangan warnanya. Pasir_C ditambahkan karena R/G = 1 adalah target bawaan Gray World, sehingga perlu acuan lain yang tidak memihak.
- **Alasan memilih:** naive HE gugur karena pasirnya meleset, noise-nya hampir 4×, dan warnanya rusak (karang merah menyala). Gray World sedikit menang di angka, tapi airnya jadi keunguan. Shades of Gray dipilih karena **warna airnya tetap natural** (alasan visual).

### 6.2 Denoising: Tanpa denoise vs Bilateral vs NLM vs Gaussian (sel [11])

|                        | Noise setelah UDCP ↓ | EPI ↑         | CII ↑         |
| ---------------------- | --------------------- | -------------- | -------------- |
| Tanpa denoise          | 2,80                  | **0,92** | **1,88** |
| **Bilateral** ✅ | 0,49                  | 0,55           | 1,29           |
| NLM                    | **0,23**        | 0,25           | 0,95           |
| Gaussian               | 0,33                  | 0,34           | 1,31           |

- **Kenapa metrik ini:** noise adalah tujuannya, EPI mengecek detail yang hilang. Keduanya harus dibaca bersama, karena gambar yang diblur total pun noise-nya rendah.
- **Alasan memilih:** bilateral memotong noise 82 % dengan detail **paling terjaga di antara ketiga filter**.

### 6.3 Kabut: UDCP vs CLAHE-L (sel [15])

|                             | DarkCh ↓      | CII ↑         | Noise ↓       | Pasir_C ↓     |
| --------------------------- | -------------- | -------------- | -------------- | -------------- |
| Sebelum                     | 0,43           | 0,78           | 0,14           | 14,7           |
| **UDCP (ω 0,85)** ✅ | **0,25** | 1,29           | **0,49** | 24,5           |
| CLAHE-L (clip 2)            | 0,41           | **1,97** | 0,51           | **14,7** |

(Tebal dibandingkan antara UDCP dan CLAHE-L saja.)

- **Kenapa metrik ini:** hanya DarkCh yang langsung mengukur kabut. Kontras naik belum tentu kabutnya hilang.
- **Alasan memilih:** UDCP mengurangi kabut 43 %, CLAHE-L hanya 5 %. CLAHE-L menang di kontras dan warna, tapi tujuan tahap ini adalah kabut.
- **Catatan:** DarkCh memang besaran yang dikurangi UDCP, jadi wajar ia unggul. Buktinya harus didukung gambar: karang di belakang jauh lebih jelas.

### 6.4 Porsi warna UDCP (sel [14])

| Warna UDCP        | Pasir_C ↓     | DarkCh ↓      | Kelihatannya                     |
| ----------------- | -------------- | -------------- | -------------------------------- |
| 100 %             | 47,5           | **0,20** | pasir kuning pekat               |
| **30 %** ✅ | 24,5           | 0,25           | pasir krem, air masih kebiruan   |
| 0 %               | **14,7** | 0,26           | pasir paling netral, air abu-abu |

- **Alasan memilih:** titik tengah yang dipilih dari **gambar**, bukan karena menang di metrik.

### 6.5 Penajaman: Unsharp vs CLAHE-L vs Sekuensial vs Fusion (sel [18])

|                                 | EPI ↑          | Noise ↓       | CII ↑         | UCIQE ↑        |
| ------------------------------- | --------------- | -------------- | -------------- | --------------- |
| Unsharp                         | **0,978** | 1,60           | 2,69           | 0,372           |
| CLAHE-L                         | 0,929           | 1,26           | 2,96           | 0,315           |
| Sekuensial (unsharp → CLAHE-L) | 0,875           | 3,69           | **5,07** | **0,375** |
| **Fusion** ✅             | 0,974           | **1,07** | 2,03           | 0,314           |

- **Kenapa metrik ini:** EPI mengecek bentuk detail tidak berubah, noise dicek karena penajaman ikut menguatkan noise. CII bisa menipu karena bintik noise ikut terhitung sebagai kontras.
- **Alasan memilih:** fusion punya **noise paling rendah** dengan EPI hampir setinggi unsharp. Harganya, CII dan UCIQE paling rendah.

---

## 7. Hasil akhir (sel [19]–[23])

| Metrik            | Asli           | Final          | Perubahan              |
| ----------------- | -------------- | -------------- | ---------------------- |
| R/G → 1          | 0,29           | **0,92** | membaik                |
| B/G → 1          | **0,89** | 0,79           | sedikit memburuk       |
| Pasir_C ↓        | 39,2           | **29,6** | membaik                |
| Kabut (DarkCh) ↓ | 0,48           | **0,24** | −49 %                 |
| Kontras (CII) ↑  | 1,00           | **2,03** | 2× lipat              |
| UCIQE ↑          | 0,25           | **0,31** | naik                   |
| Noise air jauh ↓ | **0,84** | 1,07           | +28 %                  |
| EPI vs asli ↑    | **1,00** | 0,52           | detail halus berkurang |

### Bukti tiap tahap dibutuhkan (ablasi, sel [21])

| Yang diubah            | Akibatnya                                                                                          |
| ---------------------- | -------------------------------------------------------------------------------------------------- |
| Tanpa red compensation | R/G cuma 0,71 (final 0,92)                                                                         |
| Tanpa denoising        | noise 6,06, yaitu 5,6× final                                                                      |
| Warna UDCP 100 %       | pasir kuning pekat, Pasir_C 57,0 (final 29,6)                                                      |
| ω = 0,95              | kabut sedikit lebih tipis (0,21 vs 0,24), tapi pasir lebih kuning (32,5 vs 29,6); selisihnya kecil |

---

## 8. Keterbatasan

1. **Detail halus berkurang** karena bilateral (EPI 0,52; tanpa denoising 0,91).
2. **Noise air jauh** masih di atas citra asli (+28 %).
3. **Pasir masih agak kekuningan**; warna terbaik sebenarnya ada setelah white balance (Pasir_C 14,7).
4. **Citra lebih gelap** dari aslinya (kecerahan 0,42 → 0,35).
5. **Porsi warna 30 %** dipilih secara visual, belum tentu cocok untuk citra lain.
6. **Fusion terbatas:** kedua inputnya dari sumber yang sama, jadi mirip penajaman berbobot.
7. **Baru diuji di satu citra** dan tanpa ground truth.

---

## 9. Kesimpulan

1. Citra punya tiga masalah: warna biru-hijau, kabut, dan kontras rendah.
2. Pipeline berhasil memperbaiki ketiganya: R/G 0,29 → 0,92, kabut turun 49 %, dan kontras naik 2×.
3. Harganya adalah noise air jauh naik 28 % dan sebagian detail halus hilang.
4. **Tidak ada metode yang menang di semua metrik.** Pilihan kami adalah kompromi antara warna, kejernihan, noise, dan detail.
5. **Metrik harus dibaca bersama gambar.** Naive HE punya UCIQE tertinggi dan R/G hampir 1, tapi warnanya rusak.

---

## 10. Pertanyaan sidang yang mungkin muncul

**Kenapa HE langsung di RGB merusak warna, sedangkan red compensation tidak? (pertanyaan wajib Kasus 04)**

> HE meratakan tiap kanal sendiri-sendiri. Kanal merah yang sempit (13–81) dipaksa melebar ke 0–255, sehingga perbandingan R:G:B tiap piksel berubah tidak konsisten dan warnanya bergeser (karang merah menyala). Red compensation menambah merah secara proporsional dari kanal hijau yang masih punya informasi, lalu white balance menyeimbangkan warna cahayanya.

**Kenapa fusion, padahal CII dan UCIQE-nya paling rendah?**

> Kami memprioritaskan air yang bersih dan detail yang tidak berubah bentuk. Fusion punya noise terendah dengan EPI hampir setinggi unsharp. CII tinggi di metode sekuensial sebagian berasal dari noise.

**Kenapa UCIQE turun setelah white balance?**

> UCIQE menyukai warna yang jenuh, termasuk warna yang salah. Setelah cast biru-hijau dinetralkan, kejenuhannya turun. Karena itu tahap warna dinilai dengan R/G, B/G, dan Pasir_C.

**Kenapa ω 0,85 dan bukan 0,95?**

> Selisihnya kecil. ω 0,95 lebih jernih, tapi citranya lebih gelap dan pasirnya lebih kuning.

**Kenapa denoising dilakukan sebelum UDCP?**

> UDCP membagi dengan t. Di air jauh t kecil (sekitar 0,3), jadi noise diperbesar sekitar 3×. Kalau noise dikurangi dulu, yang diperbesar tinggal sedikit.
