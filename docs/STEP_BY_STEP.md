# Step-by-Step Guide & Jobdesc Review

This guide maps out the end-to-end workflow for **Kasus 04 (Terumbu Karang Bawah Laut)** based on [`jobdesc.jpg`](../jobdesc.jpg), [`tugas_akhir.docx`](../tugas_akhir.docx), and the existing [`Bagian1.ipynb`](../Bagian1.ipynb), along with a **best-practice review** of what works well and what should be adjusted.

---

## 1. End-to-End Pipeline Architecture

The recommended 4-stage pipeline flows sequentially using `RGB float64 [0, 1]` images:

1. **Stage 1 — Red-Channel Compensation (Ancuti et al.):**
   Recover attenuated red values using local green-channel information:
   $$I_r'(x) = I_r(x) + \alpha (\bar{I}_g - \bar{I}_r)(1 - I_r(x)) I_g(x)$$
2. **Stage 2 — White Balance (Shades of Gray vs. Gray World):**
   Neutralize the remaining teal/green color cast using Minkowski-$p$ norm ($p = 6$ recommended over $p = 1$ Gray World).
   - *Status:* Stages 1–2 + Diagnosis + Exp 1 are **already completed** in [`Bagian1.ipynb`](../Bagian1.ipynb) (output saved as `hasil/tahap2b_shades_of_gray.png`).
3. **Stage 3 — Denoising + Dehazing (UDCP vs. CLAHE-L):**
   - Apply edge-preserving denoising (Bilateral Filter or Non-Local Means) to the color-corrected image (`wb`).
   - Estimate background light $A$ and transmission $t(x)$ from the G–B underwater dark channel, refine $t(x)$ with a **Guided Filter**, and invert the scattering model $I(x) = J(x)t(x) + A(1 - t(x))$ with a lower bound $t_0$ (e.g., `0.1`).
   - Compare against `clahe_L` (CLAHE on the `L` channel in CIELAB).
4. **Stage 4 — Multiscale Fusion & Integration:**
   - Generate complementary inputs (e.g., dehazed image + sharpened/contrast-enhanced version via `unsharp_norm`).
   - Compute fusion weight maps (`weights`), build Gaussian/Laplacian pyramids (`gauss_pyr`, `lap_pyr`), and blend them (`fusion`).
   - Optionally apply mild `chroma_gain` (avoiding over-saturation).

---

## 2. Step-by-Step Execution Plan (Per Role in `jobdesc.jpg`)

### Orang 1 — Diagnosis & Koreksi Warna (Tahap 1–2) ✅ *Done in `Bagian1.ipynb`*
- **Code:**
  - Diagnosis figure: critical area crops (`CROPS`), RGB histograms, 2D log-FFT spectrum, G–B dark channel.
  - `red_compensation`, `gray_world`, `shades_of_gray`, `naive_he` (baseline comparison).
  - **Exp 1:** Sweep $\alpha \in \{0, 0.5, 1, 1.5\}$ (with $p=6$) and $p \in \{1, 2, 4, 6, 8\}$ (with $\alpha=1$).
- **Metrics:** `R/G`, `B/G` (plus `UCIQE` and `Noise_BG` already included in `Bagian1.ipynb`).
- **Report:** Introduction, Diagnosis, Stage 1–2 methods + formulas, Exp 1 results, and answer to the mandatory Case 04 question (*why naive RGB HE ruins underwater colors*).

### Orang 2 — Dehazing (Tahap 3)
1. **Load Stage 2 Output:** Use `wb` (`hasil/tahap2b_shades_of_gray.png`) as input—never start from raw `rgb0`.
2. **Pre-UDCP Denoising:** Implement Bilateral Filter or NLM before UDCP to suppress noise in distant water. Record `Noise σ` before and after denoising.
3. **Implement UDCP + Guided Filter:**
   - Compute G–B dark channel, estimate atmospheric/background light $A$, compute raw transmission $t(x) = 1 - \omega \cdot \text{dark}(I/A)$, refine with `guided_filter`, clamp with $\max(t(x), t_0)$, and recover $J(x) = (I(x) - A)/\max(t, t_0) + A$.
4. **Implement `clahe_L` Baseline:** Convert to CIELAB, apply CLAHE to `L` channel only, convert back to RGB.
5. **Run Exp 2:** Sweep $\omega \in \{0.75, 0.85, 0.95\}$ (UDCP) vs. `clip` $\in \{2, 4, 6\}$ (`clahe_L`). Save intermediate images + histograms.
6. **Metrics & Report:** Interpret `CII` (Contrast Improvement Index) and `Noise σ`. Write Stage 3 method + model $I = Jt + A(1 - t)$, Exp 2 results, and Limitations & Trade-off section.

### Orang 3 — Fusion & Integrasi (Tahap 4)
1. **Implement Stage 4 Functions:** `unsharp_norm`, `weights`, `gauss_pyr`, `lap_pyr`, `fusion`, and conservative `chroma_gain`.
2. **Run Exp 3:** Compare `unsharp` vs. `CLAHE` vs. `sequential (UDCP -> unsharp)` vs. `multiscale fusion`. Save outputs + histograms.
3. **Build Main Integrated Notebook:**
   - Combine Orang 1, 2, 3, and 4 modules into one clean, reproducible notebook.
   - Add a **top Parameter Cell** (`ALPHA`, `P_SOG`, `OMEGA`, `T0`, `CLIP`, `CHROMA_GAIN`, etc.) so parameters can be tweaked live during the 10–15 minute demo.
4. **Metrics & Report:** Interpret `EPI` (Edge Preservation Index) and `UCIQE`. Write Pipeline Architecture (diagram + why this exact stage order), Stage 4 math, and Exp 3 results.

### Orang 4 — Evaluasi & Laporan Akhir
1. **Standardize Metric Functions:** Implement `entropy`, `local_contrast` (CII), `uciqe`, `epi`, `noise_sigma`, and a unified `metrics(img, ref)` wrapper.
2. **Generate Evaluation Visuals:**
   - `save_matrix`: comparison matrix table (`.csv` / formatted table).
   - `save_sweep_curves`: parameter sweep plots for Exp 1, 2, 3.
   - `save_grid`: before/after & method comparison figure grid.
3. **Compile Final Mini-IEEE Report (4–6 pages PDF):**
   - Write Abstract, Evaluation chapter (justify chosen metrics, explain why PSNR/SSIM/BRISQUE/NIQE are unsuitable, interpret *"high metric ≠ good visual"*), and Conclusion.
   - Merge chapters from Orang 1–3 into the final IEEE PDF.

---

## 3. Best-Practice Check on `jobdesc.jpg` (What's Good vs. What Should Change)

### What Is Already Good Practice
- **Pre-UDCP Denoising (Orang 2):** Adding Bilateral/NLM before UDCP is textbook-correct. Dehazing divides by transmission $t(x)$; where $t(x)$ is small (distant water), sensor noise gets amplified by $1/t(x)$. Measuring `Noise σ` before and after proves this trade-off.
- **Guided Filter for Transmission (Orang 2):** Refining raw patch-based dark-channel transmission with a guided filter prevents halo artifacts around coral edges.
- **Justifying Metric Selection (Orang 4):** Explicitly explaining why full-reference metrics (**PSNR/SSIM**) cannot be used (no ground-truth "waterless" image) and why natural-scene NR-IQA (**BRISQUE/NIQE**) can mislead on underwater optics directly satisfies Rubric K3.
- **Dedicated Parameter Cell (Orang 3):** Putting tunable parameters in one cell prepares the team for the live demo requirement in Rubric K5.

### What Should Be Changed or Improved
1. **Fix Dependency Bottleneck on Metrics (High Priority):**
   - *Issue:* `jobdesc.jpg` assigns metric functions to **Orang 4**, yet **Orang 1** already needed `UCIQE` and `Noise σ` for Exp 1 (and wrote them in `Bagian1.ipynb`), and **Orang 2 & 3** also need `CII`, `Noise σ`, `EPI`, and `UCIQE` for Exp 2 & 3.
   - *Fix:* Orang 4 should finalize and share a single `metrics.py` (or agreed metric functions matching `uciqe` and `noise_sigma` in `Bagian1.ipynb`) **immediately**, so all 4 members compute identical numbers.
2. **Standardize Image Filename & Data Contract (Bug Prevention):**
   - *Issue:* The workspace file is [`misty_teal_coral_reef_seascape.png`](../misty_teal_coral_reef_seascape.png) (lowercase with underscores), whereas `Bagian1.ipynb` sets `NAMA_CITRA = "Misty Teal Coral Reef Seascape.png"` (Title Case with spaces). Windows ignores case, but spaces vs. underscores or Linux/Google Colab **will** fail with `FileNotFoundError` unless handled.
   - *Fix:* In the integrated main notebook, standardize `NAMA_CITRA` to match the actual file (`misty_teal_coral_reef_seascape.png`) or check both names automatically. Also enforce the `RGB float64 [0, 1]` convention across all functions.
3. **Clarify `Exp 2` Comparison Structure:**
   - *Issue:* `jobdesc.jpg` says `Exp 2: ω {0.75, 0.85, 0.95} vs clip {2, 4, 6}`.
   - *Fix:* Make sure `clahe_L` is tested both as a **standalone Stage 3 alternative** to UDCP (matching `tugas_akhir.docx`: `UDCP / CLAHE`) and documented clearly so it's a fair comparison, not an apples-to-oranges mix.
4. **Watch `chroma_gain` Over-Saturation:**
   - `tugas_akhir.docx` warns: *"Warna hangat (merah/jingga/kuning) pada karang pulih natural **tanpa over-saturation**."* Keep `chroma_gain` subtle and verify with visual crops.
5. **Group Size & Live Demo Readiness:**
   - `tugas_akhir.docx` states `Kelompok (Maks. 2 Mahasiswa)`, whereas `jobdesc.jpg` divides tasks across 4 people (`Orang 1`–`Orang 4`). Ensure the team has lecturer approval for 4 members (or pairs up), and **every member** studies all 4 stages so anyone can answer live demo questions (Rubric K5).
6. **Keep Mini-IEEE Report Within 4–6 Pages:**
   - Merging 4 people's sections can easily bloat past 6 pages. Select only the most informative figures (`fig_diagnosis`, `fig_crops`, `save_grid`, `save_sweep_curves`) and keep tables concise.
