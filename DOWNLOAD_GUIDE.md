# 📥 ROCO Dataset Download Guide

How to get the ROCO (Radiology Objects in COntext) dataset onto your machine so the
system can analyse **real** radiology images instead of synthetic samples.

**Dataset**: https://www.kaggle.com/datasets/shareef0612/roco-radiology
**Size**: ~7.1 GB compressed
**Contents**: 81,807 radiology images with expert captions from medical literature
**Destination**: `./data/roco/`

> This guide covers *getting* the dataset. For *using* it, see
> [docs/ROCO_INTEGRATION.md](docs/ROCO_INTEGRATION.md).

---

## ✅ Before You Start

- [ ] Python environment set up (`./setup.sh` or `pip install -r requirements.txt`)
- [ ] At least **10 GB** free disk space (7.1 GB download + extraction headroom)
- [ ] A Kaggle account (free)
- [ ] A stable connection — the download takes roughly 4–10 minutes on broadband

---

## 🔑 Step 1: Kaggle API Credentials

The downloader authenticates with the Kaggle API, which needs a token file.

1. Create a free account at https://kaggle.com
2. Go to **Account → API → Create New Token**
3. Your browser downloads `kaggle.json`
4. Move it into place:

   | OS | Location |
   |----|----------|
   | Linux / macOS | `~/.kaggle/kaggle.json` |
   | Windows | `C:\Users\<username>\.kaggle\kaggle.json` |

5. On Linux/macOS, restrict permissions (Kaggle refuses world-readable tokens):

   ```bash
   chmod 600 ~/.kaggle/kaggle.json
   ```

### Verify Credentials

```bash
python scripts/download_roco.py --check-only
```

Expected output:

```
✓ Kaggle credentials are configured!
```

If you see `✗ Kaggle credentials not found`, the file is in the wrong place — the
script prints the exact paths it searched.

---

## 🚀 Step 2: Download

### Option A: Automatic (Recommended)

```bash
# Make sure the kaggle client is installed
pip install kaggle

# Download and unzip into ./data/roco/
python scripts/download_roco.py
```

Custom destination:

```bash
python scripts/download_roco.py --output-path /path/to/roco
```

The script authenticates, downloads, unzips, and then verifies that an `images/`
directory and the CSV metadata files are present before reporting success.

### Option B: Manual

If the API route fails (corporate proxy, Kaggle rate limits, etc.):

1. Visit https://www.kaggle.com/datasets/shareef0612/roco-radiology
2. Click **Download**
3. Extract the archive into `./data/roco/`
4. Confirm the structure matches the layout below

---

## 📁 Step 3: Verify the Structure

After a successful download `./data/roco/` should look like this:

```
data/roco/
├── images/
│   ├── train_set/        # 65,420 images
│   ├── val_set/          # 8,175 images
│   └── test_set/         # 8,176 images
├── train_data.csv        # 17 MB  - training metadata
├── val_data.csv          # 2.1 MB - validation metadata
└── test_data.csv         # 2.2 MB - test metadata
```

**Split sizes**: 65,448 train / 8,180 validation / 8,179 test = 81,807 total.

### CSV Schema

Each CSV carries four columns:

| Column | Meaning | Example |
|--------|---------|---------|
| `ROCO_ID` | Unique identifier | `ROCO_00020` |
| `PMC_ID` | Image filename on disk | `PMC3970251_CRIONM2014-931546.003.jpg` |
| `Keywords` | Comma-separated medical keywords | `hip,radiograph,herniation,pit` |
| `Caption` | Ground-truth description from the source paper | `Axial CT of the pelvis showing…` |

The loader keys images off `PMC_ID` and resolves them inside the matching
`train_set/` / `val_set/` / `test_set/` subdirectory.

### Run the Integration Test

```bash
python scripts/test_roco_integration.py
```

This checks that the dataset loads, images can be read, samples can be prepared for
analysis, and the analyzer initialises.

---

## 🎯 Step 4: First Analysis

```python
from src.multimodal.processors.roco_loader import ROCODataset

roco = ROCODataset('./data/roco')
sample = roco.get_random_sample(split='val')
print(sample['caption'])
```

Or go straight to batch processing:

```bash
python scripts/batch_analyze_roco.py --num-samples 10
```

Results land in `./data/results/roco_analysis_<split>_<timestamp>.csv` and `.json`.

---

## 💰 Cost Note

Downloading is free. Analysing is not. With Claude 3.5 Haiku each image costs
roughly **$0.003**, so a 100-image run is about **$0.30**. Start with
`--num-samples 5` before committing to a large batch.

---

## 🛠️ Troubleshooting

**`Kaggle package not installed!`**
Run `pip install kaggle`. It is already listed in `requirements.txt`, so this
usually means the virtual environment is not activated.

**`OSError: Could not find kaggle.json`**
The token is missing or misplaced. Re-run step 1 and verify with
`python scripts/download_roco.py --check-only`.

**`403 Forbidden` during download**
You must accept the dataset's terms once, while signed in, on the Kaggle page
before the API will serve it.

**Download completes but verification fails**
Some Kaggle archives extract into a nested subdirectory. Move the contents up one
level so `images/` and the three CSVs sit directly inside `data/roco/`.

**Out of disk space mid-extraction**
Free up space and re-run; the script is safe to run again. Alternatively point
`--output-path` at a larger drive and update `ROCO_DIR` usage accordingly.

**Corrupt or truncated images**
Delete the offending file and re-run the download; individual images are skipped by
the loader if unreadable.

---

## ⚠️ Important Notes

- **Not for clinical use** — research and education only
- **No patient data** — all images are de-identified figures from published medical
  literature
- **Respect the licence** — check the Kaggle page for current usage restrictions
  before redistributing anything derived from the dataset
- **Do not commit the dataset** — `data/roco/` is git-ignored for good reason

---

## 📚 Next

- [ROCO_SETUP_COMPLETE.md](ROCO_SETUP_COMPLETE.md) — what a finished setup looks like
- [docs/ROCO_INTEGRATION.md](docs/ROCO_INTEGRATION.md) — `ROCODataset` API reference
- `notebooks/quickstart.ipynb` — interactive walkthrough

---

**Happy downloading! 🏥🔬**
