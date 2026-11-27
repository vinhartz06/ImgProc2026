# Panduan Langkah demi Langkah & Evaluasi Pembagian Kerja (`jobdesc.jpg`)

Dokumen ini menjelaskan alur pengerjaan **Kasus 04 (Terumbu Karang Bawah Laut)** secara runtut berdasarkan pembagian tugas di [`jobdesc.jpg`](../jobdesc.jpg), aturan di [`tugas_akhir.docx`](../tugas_akhir.docx), dan kode yang sudah dikerjakan di [`Bagian1.ipynb`](../Bagian1.ipynb), disertai pengecekan **apakah alurnya sudah *best practice* atau ada yang perlu diperbaiki**.

---

## 1. Gambaran Besar Arsitektur Pipeline

Seluruh pemrosesan memakai format citra `RGB float64 [0, 1]` dengan urutan 4 tahap:

1. **Tahap 1 — Red-Channel Compensation (Ancuti et al.):**
   Mengembalikan nilai kanal merah yang hilang menggunakan informasi lokal dari kanal hijau:
   $$I_r'(x) = I_r(x) + \alpha (\bar{I}_g - \bar{I}_r)(1 - I_r(x)) I_g(x)$$
2. **Tahap 2 — White Balance (Shades of Gray vs. Gray World):**
   Menetralkan sisa dominasi warna biru-hijau dengan norm Minkowski-$p$ ($p = 6$ dipilih karena lebih natural dibanding Gray World $p = 1$).
   - *Status:* Tahap 1–2, Diagnosis, dan Eksperimen 1 **sudah selesai** di [`Bagian1.ipynb`](../Bagian1.ipynb) (hasilnya disimpan sebagai `hasil/tahap2b_shades_of_gray.png`).
3. **Tahap 3 — Denoising + Dehazing (UDCP vs. CLAHE-L):**
   - Lakukan *denoising* (Bilateral Filter atau Non-Local Means) pada hasil Tahap 2 (`wb`) agar *noise* di air jauh tidak ikut membesar saat *dehazing*.
   - Hitung *dark channel* khusus kanal G–B, estimasi cahaya latar $A$, dan peta transmisi $t(x)$, haluskan $t(x)$ dengan **Guided Filter**, lalu pulihkan citra dengan model $I(x) = J(x)t(x) + A(1 - t(x))$ dan batas bawah $t_0$ (misal `0.1`).
   - Bandingkan hasilnya dengan `clahe_L` (CLAHE pada kanal `L` di ruang warna CIELAB).
4. **Tahap 4 — Multiscale Fusion & Integrasi:**
   - Siapkan dua citra masukan yang saling melengkapi (misal hasil *dehazing* + versi yang dipertajam dengan `unsharp_norm`).
   - Hitung peta bobot (`weights`), bangun piramida Gaussian/Laplacian (`gauss_pyr`, `lap_pyr`), lalu gabungkan (`fusion`).
   - Tambahkan `chroma_gain` tipis-tipis bila perlu (jangan sampai *over-saturation*).

---

## 2. Langkah Pengerjaan per Orang (Sesuai `jobdesc.jpg`)

### Orang 1 — Diagnosis & Koreksi Warna (Tahap 1–2) ✅ *Sudah Selesai di `Bagian1.ipynb`*
- **Kode:**
  - Figure diagnosis: crop area kritis (`CROPS`), histogram RGB, spektrum log-FFT, dan dark channel G–B.
  - Fungsi `red_compensation`, `gray_world`, `shades_of_gray`, serta `naive_he` sebagai pembanding wajib.
  - **Exp 1:** Uji variasi $\alpha \in \{0, 0.5, 1, 1.5\}$ (dengan $p=6$) dan $p \in \{1, 2, 4, 6, 8\}$ (dengan $\alpha=1$).
- **Metrik:** `R/G`, `B/G` (di `Bagian1.ipynb` sudah ditambah `UCIQE` dan `Noise_BG`).
- **Laporan:** Bab Pendahuluan, Diagnosis, Metode Tahap 1–2 + rumus, hasil Exp 1, dan jawaban pertanyaan wajib Kasus 04 (*kenapa HE RGB merusak warna*).

### Orang 2 — Dehazing (Tahap 3)
1. **Ambil Input dari Tahap 2:** Gunakan hasil `wb` (`hasil/tahap2b_shades_of_gray.png`), **bukan** dari citra mentah `rgb0`.
2. **Denoising Sebelum UDCP:** Pasang Bilateral Filter atau NLM sebelum UDCP untuk meredam *noise* di air jauh, lalu catat nilai `Noise σ` sebelum dan sesudah *denoising*.
3. **Implementasi UDCP + Guided Filter:**
   - Hitung dark channel G–B, estimasi *background light* $A$, hitung transmisi $t(x) = 1 - \omega \cdot \text{dark}(I/A)$, haluskan dengan `guided_filter`, batasi dengan $\max(t(x), t_0)$, lalu hitung $J(x) = (I(x) - A)/\max(t, t_0) + A$.
4. **Implementasi Pembanding `clahe_L`:** Ubah RGB ke CIELAB, terapkan CLAHE hanya pada kanal `L`, lalu kembalikan ke RGB.
5. **Jalankan Exp 2:** Bandingkan $\omega \in \{0.75, 0.85, 0.95\}$ (UDCP) vs. `clip` $\in \{2, 4, 6\}$ (`clahe_L`). Simpan semua citra antara dan histogramnya.
6. **Metrik & Laporan:** Interpretasikan `CII` (*Contrast Improvement Index*) dan `Noise σ`. Tulis bagian Metode Tahap 3 + model $I = Jt + A(1 - t)$, hasil Exp 2, dan bab Keterbatasan & *Trade-off*.

### Orang 3 — Fusion & Integrasi (Tahap 4)
1. **Implementasi Fungsi Tahap 4:** Buat `unsharp_norm`, `weights`, `gauss_pyr`, `lap_pyr`, `fusion`, dan `chroma_gain` (dengan nilai konservatif).
2. **Jalankan Exp 3:** Bandingkan `unsharp` vs. `CLAHE` vs. `sekuensial (UDCP -> unsharp)` vs. `multiscale fusion`. Simpan output beserta histogramnya.
3. **Susun Notebook Utama:**
   - Gabungkan modul dari Orang 1, 2, 3, dan 4 menjadi satu notebook utama yang bersih dan urut.
   - Buat **sel Parameter di paling atas** (`ALPHA`, `P_SOG`, `OMEGA`, `T0`, `CLIP`, `CHROMA_GAIN`, dll.) supaya parameter bisa langsung diubah saat demo 10–15 menit.
4. **Metrik & Laporan:** Interpretasikan `EPI` (*Edge Preservation Index*) dan `UCIQE`. Tulis bagian Arsitektur Pipeline (diagram + alasan urutan tahap), Metode Tahap 4 + rumus, dan hasil Exp 3.

### Orang 4 — Evaluasi & Laporan Akhir
1. **Standarkan Fungsi Metrik:** Buat fungsi `entropy`, `local_contrast` (`CII`), `uciqe`, `epi`, `noise_sigma`, dan pembungkus `metrics`.
2. **Buat Visualisasi Evaluasi:**
   - `save_matrix`: tabel perbandingan metrik semua tahap/metode.
   - `save_sweep_curves`: grafik kurva perubahan parameter untuk Exp 1, 2, dan 3.
   - `save_grid`: gambar perbandingan *before/after* dan antar metode.
3. **Susun Laporan Final Mini-IEEE (4–6 Halaman PDF):**
   - Tulis Abstrak, Bab Evaluasi (alasan pemilihan metrik, kenapa PSNR/SSIM/BRISQUE/NIQE tidak dipakai, tabel utama, matrix, dan penjelasan *"metrik tinggi ≠ visual bagus"*), serta Kesimpulan.
   - Gabungkan tulisan dari Orang 1–3 menjadi satu PDF final berformat Mini-IEEE.

---

## 3. Evaluasi `jobdesc.jpg`: Apa yang Sudah Bagus & Apa yang Perlu Diubah?

### Yang Sudah *Good Practice*
- **Denoising Sebelum UDCP (Orang 2):** Sangat tepat. Proses *dehazing* membagi citra dengan transmisi $t(x)$; di area air jauh yang nilai $t(x)$-nya kecil, *noise* akan teramplifikasi oleh $1/t(x)$. Membandingkan `Noise σ` sebelum dan sesudah adalah bukti kuantitatif yang kuat.
- **Guided Filter pada Peta Transmisi (Orang 2):** Menghaluskan peta transmisi berbasis *patch* agar tidak muncul efek kotak-kotak atau *halo* di tepi karang.
- **Penjelasan Pemilihan Metrik (Orang 4):** Menjelaskan kenapa **PSNR/SSIM** tidak bisa dipakai (tidak ada citra *ground truth* tanpa air) dan kenapa **BRISQUE/NIQE** kurang cocok (dilatih pada foto darat, bukan optik bawah air) langsung menjawab poin Rubrik K3.
- **Sel Parameter Khusus untuk Demo (Orang 3):** Memudahkan tim saat diminta dosen mengubah parameter secara langsung (*live demo*, Rubrik K5).

### Yang Sebaiknya Diubah / Diperbaiki
1. **Atasi Ketergantungan Metrik Sejak Awal (Prioritas Tinggi):**
   - *Masalah:* Di `jobdesc.jpg`, fungsi metrik ditaruh di **Orang 4**, padahal **Orang 1** sudah butuh `UCIQE` dan `Noise σ` untuk Exp 1 (dan sudah menulisnya sendiri di `Bagian1.ipynb`), sedangkan **Orang 2 & 3** juga butuh `CII`, `Noise σ`, `EPI`, dan `UCIQE` untuk Exp 2 & 3.
   - *Perbaikan:* Orang 4 sebaiknya langsung membagikan satu file/modul metrik bersama (yang rumusnya konsisten dengan `uciqe` dan `noise_sigma` di `Bagian1.ipynb`) **sekarang**, supaya angka dari Orang 1–4 seragam dan tidak kerja dua kali.
2. **Samakan Nama File Citra & Format Data:**
   - *Masalah:* Nama file asli di folder ini adalah [`misty_teal_coral_reef_seascape.png`](../misty_teal_coral_reef_seascape.png) (huruf kecil dengan *underscore*), sedangkan di `Bagian1.ipynb` tertulis `NAMA_CITRA = "Misty Teal Coral Reef Seascape.png"`. Di Linux atau Google Colab, perbedaan huruf besar/kecil dan spasi bisa menyebabkan `FileNotFoundError`.
   - *Perbaikan:* Di notebook utama nanti, sesuaikan `NAMA_CITRA` agar persis dengan nama file asli (`misty_teal_coral_reef_seascape.png`) atau cek otomatis kedua variasi nama. Pastikan juga semua fungsi menerima dan mengembalikan citra dalam format `RGB float64 [0, 1]`.
3. **Perjelas Skenario Pembanding `Exp 2`:**
   - *Masalah:* `jobdesc.jpg` menulis `Exp 2: ω {0.75, 0.85, 0.95} vs clip {2, 4, 6}`.
   - *Perbaikan:* Pastikan `clahe_L` diuji sebagai **metode pembanding langsung** untuk UDCP di Tahap 3 (sesuai `tugas_akhir.docx`: `UDCP / CLAHE`), bukan dicampur tanpa kejelasan apakah berurutan atau terpisah.
4. **Hati-hati Over-Saturation pada `chroma_gain`:**
   - `tugas_akhir.docx` menegaskan targetnya adalah *"warna hangat pulih natural **tanpa over-saturation**"*. Pakai nilai `chroma_gain` yang halus dan cek hasil *crop* secara visual.
5. **Cek Aturan Jumlah Anggota Kelompok:**
   - `tugas_akhir.docx` mencantumkan `Kelompok (Maks. 2 Mahasiswa)`, sedangkan `jobdesc.jpg` membagi tugas untuk 4 orang (`Orang 1`–`Orang 4`). Pastikan pembagian 4 orang ini sudah disetujui dosen (atau 2 orang merangkap masing-masing 2 peran), dan **semua anggota** memahami seluruh 4 tahap agar siap saat tanya jawab demo.
6. **Jaga Panjang Laporan Mini-IEEE Tetap 4–6 Halaman:**
   - Menggabungkan tulisan 4 orang berisiko membuat laporan melebihi 6 halaman. Pilih hanya gambar yang paling penting (`fig_diagnosis`, `fig_crops`, `save_grid`, `save_sweep_curves`) dan buat tabel yang ringkas.
