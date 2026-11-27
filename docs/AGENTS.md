# AGENTS.md — Workspace Rules for AI Assistants

Follow these rules strictly when working in this repository to keep execution fast, focused, and non-destructive.

## 1. Execution & Verification Rules
- **Do NOT execute `.ipynb` notebooks** (e.g., `jupyter nbconvert --execute`, `papermill`, or running full notebook pipelines) unless the user explicitly asks you to run them.
- **Do NOT iterate in loops** (no repeated trial-and-error edits, no polling, no re-running checks on unchanged files).
- **Verify by reading & static inspection:** Check code, cell outputs already saved in `.ipynb`, function signatures, and file paths directly. Only run lightweight, single-shot read/inspection commands when necessary.

## 2. File & Scope Discipline
- **Do not modify existing source/input files** (`tugas_akhir.docx`, `misty_teal_coral_reef_seascape.png`, `jobdesc.jpg`, `Bagian1.ipynb`) unless explicitly requested.
- **Batch independent operations:** Read or write multiple independent files in parallel in a single turn rather than one by one.
- **Keep responses concise:** Summarize only verified facts observed directly in the files. Do not invent metrics, outputs, or file paths.

## 3. Project Conventions (Kasus 04 — Terumbu Karang Bawah Laut)
- **Image Format Contract:** All processing functions accept and return `RGB` images in `float64` range `[0, 1]` (matching `to_f` / `to_u8` in `Bagian1.ipynb`).
- **Actual Input Filename:** Note that the workspace image is named `misty_teal_coral_reef_seascape.png` (lowercase with underscores), while `Bagian1.ipynb` references `"Misty Teal Coral Reef Seascape.png"`. Always account for this in path checks on case-sensitive systems.
- **Strict Academic Constraint:** Never suggest or use third-party photo-editing apps, one-click auto-enhance, or generative AI image reconstruction; all restoration must be algorithmic (OpenCV/NumPy/SciPy).
