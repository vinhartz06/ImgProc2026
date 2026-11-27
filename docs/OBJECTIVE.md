# Tujuan Proyek (Objective) — Kasus 04: Terumbu Karang Bawah Laut

## 1. Gambaran Umum
- **Mata Kuliah:** Pengolahan Citra Digital — Proyek Akhir (*Adaptive Image Enhancement & Restoration*)
- **Studi Kasus:** **04 — Terumbu Karang Bawah Laut**
- **Citra Awal:** [`misty_teal_coral_reef_seascape.png`](../misty_teal_coral_reef_seascape.png) (ukuran `1024 × 1536 × 3` RGB)
- **Acuan Instruksi:** [`tugas_akhir.docx`](../tugas_akhir.docx)

## 2. Masalah pada Citra (Degradasi)
Foto bawah laut mengalami penyerapan dan hamburan cahaya oleh air serta partikel tersuspensi. Dari hasil diagnosis visual dan angka, ada tiga kerusakan utama pada citra ini:
1. **Dominasi Warna Biru-Hijau (*Color Cast* akibat Hilangnya Kanal Merah):** Air menyerap gelombang cahaya merah (~650 nm) paling cepat. Akibatnya, kanal merah jauh lebih lemah dibanding hijau dan biru (rata-rata RGB = `[42.8, 145.8, 130.4]`, rasio `R/G = 0.294`, `B/G = 0.894`).
2. **Kabut Kekeruhan (*Haze / Backscattering*):** Partikel di dalam air memantulkan cahaya ke arah kamera sehingga karang di kejauhan tertutup kabut biru-hijau (nilai rata-rata *dark channel* G–B = `0.48`, naik dari `0.36` di bagian bawah dekat kamera menjadi `0.59` di bagian atas air jauh).
3. **Kontras Rendah & Detail Tepi Lemah:** Rentang intensitas histogram sempit (terutama kanal merah yang persentil 1–99%-nya hanya di `13–81`), dan `99,8%` energi spektrum FFT 2D menumpuk di area pusat frekuensi rendah (radius 5%).

## 3. Target Pemulihan
1. **Mengembalikan Warna Alami Karang & Biota Laut:** Memunculkan kembali warna hangat (merah, jingga, kuning) pada terumbu karang serta membuat pasir tampak krem/netral (tidak kehijauan), **tanpa *over-saturation*** atau pergeseran warna aneh (seperti warna ungu/magenta yang muncul jika memakai *histogram equalization* RGB biasa).
2. **Mengurangi Kabut Kekeruhan Latar Belakang:** Menekan efek *backscattering* agar karang yang jauh terlihat lebih jelas tanpa memperparah *noise* di area air yang polos.
3. **Meningkatkan Kontras Lokal & Ketajaman Detail:** Memperjelas tekstur dan batas terumbu karang tanpa memunculkan artefak *halo* atau gelombang (*ringing*).

## 4. Aturan & Luaran Wajib
Sesuai [`tugas_akhir.docx`](../tugas_akhir.docx):
- **Wajib Algoritmik (Dilarang Filter Instan):** Seluruh pemrosesan harus dibangun langkah demi langkah menggunakan kode Python (OpenCV, SciPy, NumPy, Pandas, Matplotlib). Dilarang keras memakai aplikasi edit foto, fitur *auto-enhance* sekali klik, atau AI generatif.
- **Visualisasi Tahapan Antara:** Setiap tahap di dalam *pipeline* wajib menyimpan dan menampilkan gambar keluarannya beserta perubahan histogram RGB-nya.
- **Eksperimen Komparasi:** Wajib membandingkan minimal **dua** metode berbeda atau variasi parameter yang signifikan pada tahap inti, lengkap dengan analisis *trade-off* (misalnya keseimbangan antara ketajaman detail vs. munculnya *noise*, atau warna netral vs. warna natural).
- **Luaran yang Dikumpulkan:**
  1. **Source Code Terdokumentasi** (`.py` / `.ipynb`) yang rapi dan bisa dijalankan ulang (*reproducible*).
  2. **Laporan Teknis Format Paper Mini IEEE (4–6 Halaman, PDF)** berisi: (a) Diagnosis Masalah (crop area kritis, histogram, spektrum FFT), (b) Arsitektur Pipeline & Rumus Matematis, (c) Hasil Eksperimen, Perbandingan Metode, & Evaluasi Kuantitatif (minimal 2 metrik yang relevan), serta (d) Analisis Keterbatasan & *Trade-off*.
  3. **Presentasi & Demo Langsung (10–15 Menit)** termasuk mengubah parameter kode secara *real-time* dan sesi tanya jawab (salah satunya pertanyaan wajib Kasus 04: *Mengapa histogram equalization standar pada kanal RGB justru merusak warna citra bawah laut dibanding kompensasi kanal merah lebih dulu?*).

## 5. Ringkasan Rubrik Penilaian (Total Skor: 100%)
| Kriteria | Bobot | Fokus Penilaian |
|---|---|---|
| **K1: Diagnosis Masalah & Analisis Citra** | 20% | Akurasi identifikasi semua degradasi lewat crop detail, histogram, dan spektrum FFT. |
| **K2: Desain Pipeline & Implementasi Algoritma** | 30% | Urutan tahapan yang logis, implementasi benar, dan alasan pemilihan parameter jelas secara konseptual. |
| **K3: Kualitas Hasil Akhir & Evaluasi Kuantitatif** | 20% | Peningkatan visual nyata tanpa artefak baru, didukung minimal 2 metrik kuantitatif yang diinterpretasikan dengan tepat. |
| **K4: Eksperimen Komparasi & Analisis *Trade-off*** | 15% | Perbandingan sistematis ≥ 2 metode/skenario parameter beserta analisis kelemahan & *trade-off*. |
| **K5: Laporan Teknis & Penguasaan Demo/Sidang** | 15% | Laporan rapi sesuai kaidah ilmiah, paham isi kode/matematika, dan lancar mengubah parameter saat demo. |
