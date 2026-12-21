# ArkibVision Jawi HTR — Kraken 7.3 Multi-Font Model & Dataset (`v4.0`)

Standalone model weights, dataset archive, training notebook, and evaluation artifacts for the **ArkibVision Jawi Handwritten & Printed Text Recognition (HTR/OCR)** engine, developed for **Arkib Negara Malaysia (ANM)** archival digitization.

- **Main Application Repository:** [`Hamzahxvi/arkibvision`](https://github.com/Hamzahxvi/arkibvision)
- **Model Format:** Kraken 7.3 (`.safetensors`, VGSL recognition network)
- **Target Script:** Standard Malaysian Jawi (DBP `ms-MY`, unvocalized, full `چ ڠ ڤ ݢ ۏ ڽ` support)

---

## 1. Release Assets (`v4.0`)

Large binary artifacts (model weights and the 8,000-image dataset archive) are hosted under **[GitHub Releases (`v4.0`)](https://github.com/Hamzahxvi/arkibvision-jawi-htr/releases/tag/v4.0)** so the Git repository stays fast and lightweight:

| Artifact | Description | Size |
| :--- | :--- | :--- |
| `jawi_arkib_best.safetensors` | Trained Kraken 7.3 v4 multi-font Jawi recognition checkpoint (`best_0.9485.safetensors`) | ~16.2 MB |
| `ArkibVision_Kraken_v4_Dataset_8000.zip` | Complete 8,000 Jawi text-line dataset (`.png` + `.gt.txt`), `train.txt` (7,400), `val.txt` (600), and evaluation reports *(upload from Google Drive — see Section 5)* | ~200–400 MB |

---

## 2. Dataset Summary (`synth_lines_v4_multifont`)

- **Total Images:** **8,000** grayscale Jawi text-line images (3–9 Jawi words per line, paired 1:1 with UTF-8 `.gt.txt` ground truth)
- **Training Split (`train.txt`):** **7,400** text-line images (92.5%)
- **Validation Split (`val.txt`):** **600** held-out text-line images (7.5%, evaluated every epoch during `ketos train` with early stopping `--lag 6`, `--min-delta 0.001`)
- **Text Sources:**
  - Real Malaysian Jawi phrases streamed from `mesolitica/jawi-ms-en`
  - 45,212-entry Dewan Bahasa dan Pustaka (DBP) Jawi–Rumi lexicon (`lexicon/dbp_jawi_rumi.tsv`), oversampling Jawi-specific 3-dot / special letters (`چ ڠ ڤ ݢ ۏ ڽ`)
- **Multi-Font Coverage:** Naskh, Amiri, Scheherazade New, Lateef, Harmattan, Aref Ruqaa (Ruq'ah), and Noto Kufi Arabic (Kufi) with archival degradation augmentation (tilt, blur, paper grain — no destructive binarization)

---

## 3. Benchmark & Evaluation Results (`v4.0`)

| Metric | Result | Evaluation Scope |
| :--- | :--- | :--- |
| **Best Validation Accuracy (`ketos train`)** | **94.85%** | All 600 held-out validation lines (`best_0.9485.safetensors`) |
| **Held-Out Character Accuracy (Cell 6B)** | **95.61%** | 200 held-out validation lines |
| **Mean Character Error Rate (CER)** | **4.39%** | 200 held-out validation lines |
| **Median Character Error Rate (CER)** | **0.00%** | 200 held-out validation lines |
| **Word Accuracy** | **80.80%** | 200 held-out validation lines |
| **Jawi *Titik* Accuracy (`ڤ / ڠ / ݢ`)** | **98.6% / 97.4% / 95.3%** | 902 letter instances (`n=575 / 155 / 172`) |
| **Human Review Audit (Cell 6C)** | **50 Stratified Samples** | 25 Random Stratified + 25 Top-CER Error Cases (interactive HTML + CSV) |

---

## 4. Repository Structure

```text
arkibvision-jawi-htr/
├── README.md                              # Model & Dataset Card (this file)
├── lexicon/
│   └── dbp_jawi_rumi.tsv                  # 45,212-entry DBP Jawi-Rumi lexicon
├── scripts/
│   ├── train_jawi_kraken_colab.ipynb      # Google Colab T4 GPU training, Cell 6B dashboard & Cell 6C 50-sample Human Review Audit
│   └── kraken_htr_server.py               # FastAPI Kraken 7.3 HTR inference microservice (:8011)
└── reports/                               # Optional exported PNG/CSV benchmark reports
```

---

## 5. Quickstart (Inference & Retraining)

### Run Local Kraken 7.3 Inference Server (`:8011`)
1. Download `jawi_arkib_best.safetensors` from [Release `v4.0`](https://github.com/Hamzahxvi/arkibvision-jawi-htr/releases/tag/v4.0).
2. Install Kraken 7.3 (`pip install kraken fastapi uvicorn pillow numpy`).
3. Start the server:
   ```powershell
   $env:KRAKEN_MODEL_PATH = "path\to\jawi_arkib_best.safetensors"
   uvicorn scripts.kraken_htr_server:app --host 127.0.0.1 --port 8011
   ```

### Retrain / Run Benchmark Audit on Google Colab
Open `scripts/train_jawi_kraken_colab.ipynb` in Google Colab (T4 GPU):
- **Cells 1–5:** Mount Google Drive, build/verify dataset, fine-tune Kraken 7.3 (`ketos train`).
- **Cell 6B:** Generate the 4-panel supervisor evaluation dashboard & 8-sample showcase.
- **Cell 6C (1-Click Standalone):** Export the 50-sample Stratified Benchmark Human Review Audit (`HTML` + `CSV`).
