# Script Presentasi Kelompok 4

File slide: `Presentasi_Kelompok_4.pptx` (script yang sama ada di bagian **Notes** tiap slide)

**Perkiraan total: 14:10 menit** termasuk demo. Batas dari dosen 10–15 menit, belum termasuk tanya jawab.

| Orang | Bagian | Slide | Waktu |
|---|---|---|---|
| Orang 1 | Diagnosis & Warna | 1–5 | 3:55 |
| Orang 2 | Denoising & Dehazing | 6–9 | 3:20 |
| Orang 3 | Fusion, Integrasi & Demo | 10–12 | 3:50 |
| Orang 4 | Evaluasi | 13–16 | 3:05 |

## Persiapan sebelum maju
1. Isi nama anggota di slide 1 (teks "Nama anggota kelompok").
2. Buka notebook dan **Run All** minimal 10 menit sebelum giliran. Kalau pakai Colab, pastikan ada internet dan citra sudah di-upload.
3. Buka bagian **8. Demo**, biarkan siap di layar.
4. Hafalkan alurnya, jangan dibaca kata per kata. Angka sudah ada di slide.
5. Kalau demo gagal, tunjukkan slide 9 (warna 100% vs 30%) dan slide 6 (tanpa denoise vs bilateral) sebagai cadangan.

---

## Orang 1: Diagnosis & Warna

### Slide 1: Memulihkan Warna & Kejernihan (±35 detik)

Selamat pagi Bapak/Ibu dosen dan teman-teman. Kami dari Kelompok 4, membawakan Kasus 04, yaitu terumbu karang bawah laut.

Gambar kiri adalah citra aslinya: biru-hijau dan berkabut. Gambar kanan adalah hasil pengolahan kami. Semua prosesnya memakai metode pengolahan citra klasik dengan Python dan OpenCV, tanpa AI dan tanpa auto-enhance.

Saya akan menjelaskan diagnosis dan perbaikan warna. Setelah itu teman-teman saya melanjutkan dengan dehazing, fusion dan demo, lalu evaluasi.

### Slide 2: Citra ini punya tiga masalah (±50 detik)

Sebelum memperbaiki, kami buktikan dulu apa yang rusak. Ada tiga masalah.

Pertama, warna. Rata-rata merah hanya 43, sedangkan hijau 146. Jadi perbandingan merah terhadap hijau cuma 0,29. Penyebabnya, air menyerap cahaya merah paling cepat.

Kedua, kabut. Kami ukur dengan dark channel. Nilainya 0,65 di air jauh dan 0,33 di bagian bawah. Makin jauh, makin berkabut.

Ketiga, kontras rendah. Di histogram, kanal merah menumpuk di rentang sempit, yaitu 13 sampai 81 dari 255.

### Slide 3: Empat tahap untuk tiga masalah (±40 detik)

Dari tiga masalah itu, kami susun empat tahap.

Tahap satu, red compensation, mengembalikan merah yang hilang. Tahap dua, white balance, menetralkan warnanya. Tahap tiga, bilateral dan UDCP, mengurangi noise lalu kabut. Tahap empat, fusion, menaikkan kontras dan ketajaman.

Urutannya penting: warna dibenahi dulu, lalu kabut, dan penajaman paling akhir. Kalau ditajamkan lebih dulu, noise dan kabutnya ikut dikuatkan.

### Slide 4: Red compensation & white balance (±50 detik)

Tahap satu, red compensation. Merah ditambah dengan meminjam informasi dari kanal hijau, karena hijau masih lengkap. Piksel yang merahnya sudah terang hampir tidak ditambah, supaya tidak berlebihan. Hasilnya R/G naik dari 0,29 ke 0,63.

Tahap dua, white balance dengan Shades of Gray. Warna cahaya ditebak dengan bobot lebih besar pada piksel terang, lalu dinetralkan. R/G menjadi 0,99, dan pasir yang tadinya hijau sudah kembali krem.

Alfa 1 dan p 6 kami pilih setelah mencoba beberapa nilai di Eksperimen 1.

### Slide 5: Naive HE vs Gray World vs Shades of Gray (±60 detik)

Sekarang perbandingannya. Naive HE adalah histogram equalization langsung di tiap kanal RGB.

Di angka, HE terlihat bagus: R/G hampir 1 dan UCIQE paling tinggi. Tapi di gambarnya karang jadi merah menyala, pasirnya kuning, dan noise-nya hampir empat kali lipat. Penyebabnya, HE meratakan tiap kanal sendiri-sendiri. Merah yang sempit dipaksa melebar, sehingga perbandingan warna tiap piksel rusak.

Gray World sebenarnya sedikit menang di angka, tapi airnya jadi keunguan. Kami memilih Shades of Gray karena airnya lebih netral. Jadi ini kompromi, bukan karena menang di semua metrik.

Warnanya sudah benar, tapi masih berkabut. Bagian itu dilanjutkan oleh teman saya.

### Pertanyaan yang mungkin muncul

**Kenapa HE langsung di RGB merusak warna, sedangkan red compensation tidak? (pertanyaan wajib Kasus 04)**
> HE meratakan tiap kanal sendiri-sendiri. Merah yang sempit, 13 sampai 81, dipaksa melebar ke 0 sampai 255, jadi perbandingan R:G:B tiap piksel rusak. Red compensation menambah merah dari kanal hijau yang masih punya informasi, lalu white balance menyeimbangkannya.

**Kenapa meminjam dari hijau, bukan biru?**
> Hijau masih banyak menyimpan detail objek, sedangkan biru didominasi warna airnya sendiri.

**Kenapa UCIQE turun setelah white balance?**
> UCIQE menyukai warna jenuh, termasuk yang salah. Setelah biru-hijaunya dinetralkan, kejenuhannya turun.

---

## Orang 2: Denoising & Dehazing

### Slide 6: Denoising (±50 detik)

Terima kasih. Saya menjelaskan tahap tiga, yaitu mengurangi kabut.

Sebelum itu, noise harus dikurangi dulu, karena UDCP memperbesar noise sekitar tiga kali di air jauh. Tanpa denoising, noise-nya 2,80.

Kami bandingkan tiga filter. NLM dan Gaussian paling bersih, tapi detailnya banyak hilang. Ini terlihat dari EPI, yaitu ukuran tepi yang masih terjaga. Bilateral memotong noise 82 persen dengan EPI tertinggi di antara ketiga filter. Alasannya, bilateral hanya merata-ratakan piksel tetangga yang warnanya mirip, jadi tepi karang lebih aman.

### Slide 7: Cara kerja UDCP (±55 detik)

UDCP memakai model kabut. Foto yang kita lihat adalah cahaya objek dikali t, ditambah cahaya air dikali satu kurang t. Nilai t adalah porsi cahaya objek yang sampai ke kamera.

Caranya, cari kabut dari kanal hijau dan biru saja, karena di bawah air merah selalu gelap. Dari situ didapat peta t. Di peta tengah, air jauh lebih gelap, artinya t kecil dan kabutnya tebal. Setelah itu rumusnya dibalik untuk mendapatkan citra yang lebih jernih.

Omega 0,85 artinya sebagian kecil kabut sengaja disisakan. t nol 0,3 membatasi penguatan noise maksimal 3,3 kali.

### Slide 8: UDCP vs CLAHE-L (±45 detik)

Pembandingnya CLAHE di kanal L, yaitu penaik kontras lokal.

Metrik penentunya DarkCh, karena itu yang langsung mengukur kabut. UDCP menurunkannya dari 0,43 ke 0,25, atau 43 persen. CLAHE hanya turun 5 persen.

CLAHE memang menang di kontras, 1,97 dibanding 1,29, dan warnanya juga lebih terjaga. Tapi kontras naik belum tentu kabutnya hilang. Terlihat di gambar, karang di belakang paling jelas pada hasil UDCP.

### Slide 9: Warna UDCP 30% (±50 detik)

UDCP punya efek samping. Rumusnya ikut memperbesar selisih warna, sehingga pasir menjadi kuning pekat. Pasir_C adalah jarak warna pasir dari netral, makin kecil makin baik.

Solusinya, kecerahan tetap diambil dari UDCP, tapi warnanya hanya 30 persen dari UDCP dan 70 persen dari white balance.

Kalau 0 persen, pasirnya paling netral tapi airnya jadi abu-abu. Jadi 30 persen adalah titik tengah yang kami pilih secara visual.

Kabutnya sudah berkurang, tapi citranya masih gelap dan kurang tajam. Bagian itu dilanjutkan oleh teman saya.

### Pertanyaan yang mungkin muncul

**Kenapa denoising sebelum UDCP?**
> UDCP membagi dengan t. Di air jauh t sekitar 0,3, jadi noise membesar sekitar tiga kali.

**Kenapa merah tidak dipakai di dark channel?**
> Di bawah air merah selalu gelap, jadi dark channel-nya hampir nol di mana-mana dan kabut tidak terdeteksi.

**Kenapa omega 0,85, bukan 0,95?**
> Selisihnya kecil. 0,95 lebih jernih, tapi citranya lebih gelap dan pasirnya lebih kuning.

**Kenapa 30 persen?**
> Dipilih secara visual sebagai titik tengah antara pasir yang kuning dan air yang abu-abu.

---

## Orang 3: Fusion, Integrasi & Demo

### Slide 10: Cara kerja fusion (±50 detik)

Terima kasih. Tahap empat adalah multiscale fusion.

Kami punya dua versi. Versi pertama hasil UDCP: bersih, tapi kurang tajam. Versi kedua hasil unsharp: tajam dan terang, tapi noise-nya ikut naik.

Fusion menggabungkan keduanya dengan bobot di tiap piksel. Bobotnya dari tiga hal: seberapa tajam, seberapa menonjol, dan seberapa pas pencahayaannya. Penggabungannya dilakukan di beberapa skala dengan piramida, supaya tidak muncul halo di tepi karang. Terakhir, warna dikuatkan sedikit, 1,12 kali.

### Slide 11: Fusion vs tiga cara lain (±60 detik)

Kami bandingkan empat cara dengan input yang sama.

Grafik kiri adalah noise. Fusion paling rendah, 1,07. Cara sekuensial, yaitu unsharp lalu CLAHE, noise-nya 3,69.

Grafik tengah EPI, ukuran bentuk detail yang terjaga. Fusion 0,974, hampir sama dengan unsharp 0,978.

Grafik kanan kontras. Di sini fusion justru paling rendah, dan kami akui itu. Tapi kontras sekuensial yang tinggi sebagian berasal dari noise, karena bintik noise ikut terhitung sebagai kontras. Prioritas kami air tetap bersih dan detail tidak berubah, jadi kami memilih fusion.

### Slide 12: Demo langsung (±120 detik)

Sekarang demo langsung. Semua parameter ada di satu sel, jadi tinggal diganti lalu dijalankan.

[Jalankan nilai awal dulu.] Ini hasil akhir kami.

[Ubah warna jadi 1.0.] Pasirnya langsung jadi kuning pekat. Inilah alasan penjaga warna dipakai.

[Kembalikan ke 0.3, ubah denoise jadi False.] Perhatikan air di bagian atas, sekarang berbintik.

[Kembalikan ke True, ubah alpha jadi 0.] Tanpa red compensation, merahnya kurang. R/G turun dari 0,92 ke 0,71.

[Kembalikan semua nilai.] Selanjutnya evaluasi oleh teman saya.

### Pertanyaan yang mungkin muncul

**Kenapa fusion, padahal kontras dan UCIQE-nya paling rendah?**
> Prioritas kami air yang bersih dan detail yang tidak berubah bentuk. Noise fusion paling rendah, dan EPI-nya hampir sama dengan unsharp.

**Kenapa pakai piramida?**
> Kalau bobot langsung dipakai di resolusi penuh, bisa muncul halo di tepi. Dengan piramida, penggabungan dilakukan per skala sehingga lebih mulus.

**Apakah kedua input benar-benar berbeda?**
> Keduanya dari sumber yang sama: hasil UDCP dan versi tajamnya. Itu kami akui sebagai keterbatasan.

---

## Orang 4: Evaluasi

### Slide 13: Metrik per tahap (±45 detik)

Terima kasih. Saya menjelaskan evaluasinya.

Kami tidak punya foto asli tanpa air sebagai pembanding, jadi PSNR dan SSIM tidak bisa dipakai. Sebagai gantinya, tiap tahap dinilai dengan metrik yang sesuai tujuannya, lalu efek sampingnya dicek dengan metrik lain.

Contohnya Pasir_C. R/G sama dengan 1 adalah target bawaan Gray World, jadi kurang adil kalau dipakai sendirian. Pasir aslinya hampir netral, sehingga bisa menjadi acuan tambahan.

### Slide 14: Hasil akhir (±50 detik)

Ini hasil akhirnya. R/G naik dari 0,29 ke 0,92. Kabut turun 49 persen. Kontras naik dua kali lipat. Warna pasir juga lebih dekat ke netral, dari 39 ke 30.

Tapi ada harganya. Noise di air jauh naik 28 persen, dan EPI tinggal 0,52. Artinya sebagian detail halus hilang, terutama karena bilateral. B/G juga turun sedikit, dari 0,89 ke 0,79.

### Slide 15: Ablasi & keterbatasan (±50 detik)

Untuk membuktikan tiap tahap memang dibutuhkan, kami hilangkan satu per satu.

Tanpa red compensation, R/G hanya 0,71. Tanpa denoising, noise menjadi 6,06, yaitu 5,6 kali lebih tinggi. Tanpa penjaga warna, pasir menjadi kuning dengan Pasir_C 57.

Keterbatasannya: detail halus berkurang, masih ada noise di air jauh, pasir masih agak kekuningan, dan pipeline ini baru diuji di satu citra.

### Slide 16: Kesimpulan (±40 detik)

Kesimpulannya ada tiga.

Satu, pipeline kami memperbaiki ketiga masalah utama: warna, kabut, dan kontras. Dua, tidak ada metode yang menang di semua metrik, jadi setiap pilihan adalah kompromi. Tiga, metrik harus dibaca bersama gambarnya. Naive HE contohnya: angkanya tinggi, tapi warnanya rusak.

Sekian dari Kelompok 4. Terima kasih, kami siap menerima pertanyaan.

### Pertanyaan yang mungkin muncul

**Kenapa tidak pakai PSNR atau SSIM?**
> Keduanya butuh citra asli yang bersih sebagai pembanding, dan itu tidak tersedia.

**Kenapa EPI turun sampai 0,52?**
> Terutama karena bilateral menghaluskan detail. Tanpa denoising, EPI-nya 0,91, tapi noise-nya 6,06.

**Apakah R/G sama dengan 1 berarti warnanya benar?**
> Belum tentu. Naive HE juga hampir 1, tapi warnanya rusak. Karena itu kami tambah acuan pasir dan tetap melihat gambarnya.
