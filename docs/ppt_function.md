# PENJELASAN FUNCTION
### Function yang digunakan dalam ipynb proyek akhir Image Processing kelompok 4

---

## Slide 1 - Alat Bantu Dasar

1. ```to_f(img)``` & ```to_u8(img)```: Mengubah format angka piksel bolak-balik antara bilangan bulat 0–255 (uint8) dan desimal 0.0–1.0 (float64)
2. ```load_rgb(path)```: Membaca file gambar dari folder, membalik urutan warna bawaan OpenCV dari BGR ke RGB, lalu langsung mengubahnya ke desimal lewat ```to_f```
3. ```save(img, nama)```: KMengubah desimal kembali ke bulat 0–255 lewat ```to_u8```, membalik urutan RGB ke BGR, lalu menyimpannya
4. ```show(items, ...)```: Menampilkan beberapa gambar berjejer rapi lengkap dengan grafik histogram RGB

**note:**
- Kapan to_f (float64, 0.0–1.0) dipakai: Dipakai di seluruh proses perhitungan matematika dan filter (koreksi warna, dehazing, pembagian rasio, Gaussian/Bilateral filter). Kalau nekat menghitung pakai uint8, nilai pecahan bakal hilang terpotong, angka negatif langsung rusak (underflow), dan angka di atas 255 bakal meluber (overflow).
- Kapan to_u8 (uint8, 0–255) dipakai: Dipakai hanya saat gambar mau disimpan ke file (save) atau masuk ke fungsi OpenCV tertentu yang mewajibkan format 0–255 (seperti konversi warna cv2.cvtColor ke ruang warna CIELAB di warna_pasir dan uciqe, atau pembuatan histogram 256 kotak di entropy).

## Slide 2 - Rasio Warna

1. Meratakan seluruh piksel foto jadi satu daftar panjang berisi 3 kolom warna, lalu ngitung rata-rata kecerahan masing-masing kanal
2. Menghitung rata-rata Merah terhadap Hijau sebagai rasio R/G, dan Biru terhadap Hijau sebagai rasio B/G.

## Slide 3 - UCIQE (Underwater Color Image Quality Evaluation)

UCIQE menghitung gabungan skor keragaman warna, rentang kontras terang-gelap, dan kepekatan warna di ruang CIELAB untuk mengevaluasi seberapa jernih, kontras, dan hidup kualitas visual foto bawah air tanpa butuh gambar pembanding asli.
1. Mengubah gambar kembali ke skala bulat 0-255, lalu di konvesi menjadi CIELAB
    - L* = lightness (0 hitam pekat, 100 putih terang)
    - a* = sumbu hijau-merah (negatif mengarah ke hijau, positif mengarah ke merah)
    - b* = sumbu biru-kuning (negatif mengarah ke biru, positif mengarah ke kuning)
2. Memisah 3 kanal dan merapikan skalanya
    - L punya rentang 0-255, dibagi 255 agar masuk rentang 0.0-1.0
    - a dan b punya titik netral di angka 128, dikurangi 128.0 lalu dibagi 128.0 agar rentang -1.0 sampai 1.0
3. Menghitung seberapa jauh warna tiap piksel dari titik netral dengan rumus Pythagoras (chroma)
4. sc = Seberapa beragam variasi warna di seluruh foto lewat sebaran nilai kepekatan warnanya untuk mengecek apakah warnanya masih monoton
5. con = Lebar rentang terang-gelap foto dengan selisih terang (urutan 99%) dan gelap (urutan 1%)
6. sat = Rta-rata perbandingan kepekatan warna terhadap total cahaya di tiap piksel untuk mengecek apakah foto masih pucat atau sudah pekat
7. Menggabungkan 3 komponenn dengan bobot standar ```(0.4680 * sc + 0.2745 * con + 0.2576 * sat)```

**sumber:**
M. Yang and A. Sowmya, "An Underwater Color Image Quality Evaluation Metric," in IEEE Transactions on Image Processing, vol. 24, no. 12, pp. 6062-6071, Dec. 2015, doi: 10.1109/TIP.2015.2491020.

## Slide 4 - EPI (Edge Preservation Index)

EPI adalah metrik yang mengukur seberapa baik garis tepi atau struktur detail objek dari gambar awal berhasil dipertahankan pada gambar hasil pemrosesan.
1. Input berupa ```ref``` (gambar asli) dan ```hasil``` (gambar setelah diproses)
2. Mengubah kedua gambar menjadi skala abu-abu terlebih dahulu dengan merata-ratakan tiga kanal warna RGB, lalu mendeteksi seluruh garis tepinya menggunakan filter Laplacian.
3. Mengurangi tiap nilai peta tepi dengan rata-ratanya biar titik tengahnya jadi nol, supaya hitungan kemiripan tepi di epi fokus ke pola naik-turunnya saja.
4. Menghitung tingkat kemiripan (korelasi Pearson) antara peta tepi a dan peta tepi b

**note:** Filter Laplacian adalah filter deteksi tepi berbasis turunan kedua yang dipakai buat menangkap bagian gambar tempat kecerahannya berubah secara mendadak

## Slide 5 - CII (Contrast Improvement Index)

CII adalah metrik untuk mengukur seberapa besar peningkatan ketegasan kontras detail kecil antara citra hasil dan citra asli.
1. Menggunakan kernel berukuran 7x7 (```k=7```)
2. Mengubah gambar RGB menjadi skala abu-abu dengan merata-ratakan ketiga kanal warnanya
3. Menghitung rata-rata kecerahan lokal di tiap kotak 7x7 piksel menggunakan box filter
4. Menghitung varians lokal (seberapa jauh sebaran terang-gelap di dalam kotak 7x7)
5. Mengakarkan varians untuk mendapatkan simpangan baku lokal (ukuran kontras tiap area kecil), lalu merata-ratakannya ke seluruh gambar
6. ```def hitung_cii(rgb_awal, rgb_akhir)```: Membandingkan kontras lokal gambar sesudah diproses dibagi dengan kontras lokal gambar asli.

**note:** kontras disini adalah seberapa jauh beda tingkat terang dan gelap antar piksel di dalam satu kotak kecil

## Slide 6 - Noise_BG (Background Noise)

Noise_BG adalah metrik untuk mengukur tingkat bintik noise atau butiran kasar pada 25% area paling atas gambar.
1. Memotong 25% baris paling atas gambar, merata-ratakan ketiga kanal warna RGB menjadi skala abu-abu, lalu mengalikannya dengan 255.0 agar hasil estimasi noise-nya memakai skala kecerahan standar 0–255
2. Membuat matriks kernel 3x3 khusus rancangan Immerkær (1996) yang berfungsi menekan bentuk objek atau gradasi halus dan hanya menyisakan lonjakan acak antar piksel yang berdekatan
3. Menggeser kernel M ke seluruh area air atas, mengambil nilai mutlaknya, lalu menjumlahkan seluruh respons noise-nya
4. Membagi total respons tadi dengan luas area piksel aktif serta mengalikan dengan faktor kalibrasi statistik Immerkær agar hasilnya setara dengan nilai simpangan baku noise Gaussian pada skala 0–255

**sumber:** Immerkær, J. (1996). Fast Noise Variance Estimation. Comput. Vis. Image Underst., 64, 300-302.

## Slide 7 - Entropy

Entropy adalah metrik untuk mengukur kekayaan variasi derajat keabuan (informasi histogram) di dalam sebuah gambar, dengan satuan bit (maksimal 8.0 bit untuk gambar 8-bit skala 0–255). Di notebook ini, entropi berperan sebagai metrik pendukung untuk melihat seberapa merata penyebaran tingkat kecerahan gambar.
1. Mengubah citra RGB menjadi skala abu-abu dengan merata-ratakan tiga kanal warnanya
2. Menghitung histogram yang dinormalisasi
    - semua piksel gambar dijajarin jadi satu baris panjang (```g.ravel()```)
    - dihitung ada berapa banyak piksel untuk setiap tingkat keabuan dari 0 sampai 255 (```np.bincount```)
    - jumlah masing-masing dibagi total seluruh piksel foto (```/ g.size```) biar dapat persentasenya (angka 0 sampai 1) buat dimasukin ke rumus entropi
3. Membuang tingkat kecerahan yang jumlah pikselnya nol, lalu menghitung rumus entropi informasi Shannon (Rumus Entropi Informasi Shannon adalah rumus untuk mengukur rata-rata "keragaman" atau "kekayaan informasi" dari penyebaran nilai piksel dalam sebuah gambar)

**rumus:**
$$H = -\sum_{i=0}^{255} p_i \log_2(p_i)$$
- ```h = np.bincount(g.ravel(), minlength=256) / g.size```: Menghitung persentase kemunculan ($p_i$) tiap derajat keabuan 0–255 di seluruh piksel gambar
- ```h = h[h > 0]```: Membuang nilai abu-abu yang persentasenya nol agar perhitungan $\log_2(0)$ tidak menghasilkan error
- ```h * np.log2(h)```: Mengalikan setiap persentase kemunculan dengan nilai logaritma basis duanya ($p_i \log_2 p_i$).
- ```sum()```: Menjumlahkan seluruh hasil perkalian tersebut ($\sum$).
- ```-(...).sum()```: Memberi tanda minus di depan agar hasil negatif dari logaritma berubah menjadi skor entropi positif dalam satuan bit.

## Slide 8 - dark_channel_mean (Underwater Dark Channel Mean)

```dark_channel_mean``` adalah metrik untuk mengukur ketebalan kabut air (haze/backscatter) pada foto bawah laut
1. Membuat kernel  berukuran 15x15 piksel sebagai jendela geser
2. Menghitung skor rata-rata dark channel
    - Mengambil nilai warna paling gelap di antara kanal Hijau dan Biru (Merah sengaja tidak diikutkan karena di bawah air cahaya merah sudah habis terserap sehingga nilainya pasti gelap)
    - Menggeser kotak 15x15 ke seluruh gambar dan mengambil nilai paling gelap (minimum filter/erode) di dalam setiap kotak tersebut
    - Menghitung nilai rata-rata dari seluruh hasil kotak gelap

**note:** Kok bisa fungsi itu mengukur ketebalan kabut air? *Karena pada foto bawah air yang jernih hampir setiap area kecil 15x15 pasti memiliki celah bayangan atau objek gelap di kanal hijau maupun biru yang nilainya mendekati nol, sedangkan ketika air berkabut, hamburan cahaya air (backscatter) bertindak seperti tirai terang yang menyelimuti seluruh gambar termasuk celah bayangan tersebut, sehingga nilai paling gelap di dalam setiap kotak ikut terdorong naik dan rata-ratanya langsung mencerminkan seberapa tebal kabut yang menutupi foto.*

## Slide 9 - warna_pasir

```warna_pasir``` (dan metrik ```Pasir_C```) adalah metrik evaluasi yang mengukur seberapa dekat warna petak pasir polos di dasar laut dengan warna netral (krem/abu-abu muda) di ruang warna CIELAB
1. Menerima gambar rgb dan koordinat area acuan ROI_PASIR (parameter), lalu membongkar angka koordinat
2. Memotong gambar khusus di area kotak pasir saja (```rgb[y0:y1, x0:x1]```), mengubahnya ke skala bulat 0–255 lalu mengonversinya ke ruang warna CIELAB, dan menjadikannya float64 agar bisa dihitung akurat
3. Mengambil rata-rata kanal warna a* (sumbu hijau–merah) dan b* (sumbu biru–kuning) di area pasir, lalu menguranginya dengan 128.0 (netral)
4. Mengembalikan tiga nilai (a*. b*, dan jarak total warna pasir dari titik netral (Pasir_C $= \sqrt{a^{*2} + b^{*2}}$).

## Slide 10 - Fungsi Pembungkus

1. ```metrik(ref, x)```: Menghitung seluruh 9 metrik sekaligus (butuh gambar asli ref untuk CII dan EPI serta gambar hasil x).
2. ```metrik_warna(x)```: Menghitung 7 metrik khusus koreksi warna saja (termasuk detail Pasir a* dan Pasir b*, tanpa butuh gambar pembanding ref).