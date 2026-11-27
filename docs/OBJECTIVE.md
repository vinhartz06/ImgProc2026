# Project Objective — Kasus 04: Terumbu Karang Bawah Laut

## 1. Overview
- **Course:** Pengolahan Citra Digital (Digital Image Processing) — Final Project (*Adaptive Image Enhancement & Restoration*)
- **Case Study:** **04 — Terumbu Karang Bawah Laut**
- **Input Image:** [`misty_teal_coral_reef_seascape.png`](../misty_teal_coral_reef_seascape.png) (`1024 × 1536 × 3` RGB)
- **Instruction Reference:** [`tugas_akhir.docx`](../tugas_akhir.docx)

## 2. Problem Statement (Image Degradations)
Underwater photography suffers from light attenuation and scattering caused by water and suspended particles. Visual and quantitative diagnosis of the input image shows three main degradations:
1. **Severe Blue-Green Color Cast (Red-Channel Attenuation):** Water absorbs long-wavelength red light (~650 nm) fastest. In the input image, the red channel is heavily attenuated (mean RGB = `[42.8, 145.8, 130.4]`, `R/G = 0.294`, `B/G = 0.894`).
2. **Haze / Backscattering (Water Turbidity):** Suspended particles scatter ambient light toward the camera, veiling distant coral and water with a milky teal fog (G–B dark channel average = `0.48`, rising from `0.36` at the bottom foreground to `0.59` in the distant top water).
3. **Low Contrast & Weak Edge Detail:** Intensity histograms are narrow (especially Red: 1st–99th percentile `13–81`), and `99.8%` of the 2D FFT spectrum energy is concentrated within a 5% radius of the DC center.

## 3. Restoration Targets
1. **Restore Natural Coral & Marine Life Colors:** Recover warm tones (red, orange, yellow) on foreground and midground corals and make sand look neutral/cream rather than green, **without over-saturation** or unnatural color shifts (like the magenta cast produced by naive RGB histogram equalization).
2. **Reduce Background Haze / Turbidity:** Suppress backscattering so distant coral structures become clearer without amplifying sensor noise in smooth distant water regions.
3. **Improve Local Contrast & Edge Sharpness:** Enhance coral surface texture and boundaries without introducing halos or ringing artifacts.

## 4. Mandatory Deliverables & Constraints
According to [`tugas_akhir.docx`](../tugas_akhir.docx):
- **Algorithmic Pipeline Only (No Instant Filters):** Must be implemented step-by-step in Python (OpenCV, SciPy, NumPy, Pandas, Matplotlib). Third-party photo editors, one-click auto-enhance, or generative AI reconstruction are strictly prohibited.
- **Intermediate Outputs:** Every pipeline stage must save and display its output image alongside its RGB histogram.
- **Comparative Experiments:** At least **two** competing methods or significant parameter variations must be tested and compared quantitatively and visually, including trade-off analysis (e.g., noise vs. detail, neutrality vs. naturalness).
- **Deliverables:**
  1. **Documented Source Code** (`.py` / `.ipynb`), reproducible end-to-end.
  2. **Technical Report** in **Mini-IEEE format (4–6 pages, PDF)** covering: Diagnosis (crops, histograms, FFT), Pipeline Architecture & Math, Experiments & Quantitative Evaluation (at least 2 relevant metrics), and Limitations & Trade-offs.
  3. **Live Presentation & Demo (10–15 minutes)** with real-time parameter adjustment and Q&A (including the mandatory Case 04 question: *Why does standard RGB histogram equalization ruin underwater colors compared to red-channel compensation first?*).

## 5. Grading Rubric Summary (Total: 100%)
| Criterion | Weight | Focus |
|---|---|---|
| **K1: Problem Diagnosis & Image Analysis** | 20% | Accurate identification of all degradations via detail crops, histograms, and FFT spectrum. |
| **K2: Pipeline Design & Algorithm Implementation** | 30% | Logical stage ordering, mathematically sound implementation, and conceptual parameter justification. |
| **K3: Final Visual Quality & Quantitative Evaluation** | 20% | Significant visual improvement without new artifacts, backed by ≥ 2 well-interpreted metrics. |
| **K4: Comparative Experiments & Trade-off Analysis** | 15% | Systematic comparison of ≥ 2 methods/parameter sets with trade-off & limitation analysis. |
| **K5: Technical Report & Live Demo Mastery** | 15% | Clean IEEE-style report and ability to explain math/code and tweak parameters live. |
