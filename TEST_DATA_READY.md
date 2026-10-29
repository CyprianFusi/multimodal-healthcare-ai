# ✅ Test Data Suite - Ready!

## 🎉 Success Summary

A complete test data suite has been generated for DrBinati MedAssist. You can now
exercise every modality end-to-end without touching real patient data, and without
downloading the full 7.1 GB ROCO dataset first.

### Suite Statistics

- **Total Files**: 25 across 3 modalities
- **ECG**: 5 synthetic 12-lead recordings + 5 JSON metadata files
- **Clinical Notes**: 5 plain-text case documents
- **Medical Imaging**: 5 real ROCO images + 5 JSON metadata files
- **Storage**: ~2.2 MB
- **Location**: `./data/test_samples/`

### What Was Generated

1. ✅ Synthetic 12-lead ECG signals covering 5 cardiac patterns (NeuroKit2)
2. ✅ Template-based clinical notes covering 5 emergency presentations
3. ✅ Real radiology images sampled from the ROCO validation split
4. ✅ JSON metadata sidecars for every ECG and image
5. ✅ Directory README documenting the suite (`data/test_samples/README.md`)

---

## 📁 File Structure

```
data/test_samples/
├── README.md
├── ecg/                                     # 10 files
│   ├── ecg_sample_1_normal.dat / .json
│   ├── ecg_sample_2_tachycardia.dat / .json
│   ├── ecg_sample_3_bradycardia.dat / .json
│   ├── ecg_sample_4_irregular.dat / .json
│   └── ecg_sample_5_st_elevation.dat / .json
├── clinical_notes/                          # 5 files
│   ├── clinical_note_1_acute_mi_case.txt
│   ├── clinical_note_2_pneumonia_case.txt
│   ├── clinical_note_3_stroke_evaluation.txt
│   ├── clinical_note_4_chf_exacerbation.txt
│   └── clinical_note_5_diabetic_ketoacidosis.txt
└── medical_imaging/                         # 10 files
    ├── roco_sample_1.jpg / .json
    ├── roco_sample_2.jpg / .json
    ├── roco_sample_3.jpg / .json
    ├── roco_sample_4.jpg / .json
    └── roco_sample_5.jpg / .json
```

---

## 🫀 ECG Samples

12 leads · 500 Hz · 30 seconds · int16 raw binary · 360,000 bytes each

| File | Pattern | HR (bpm) | Clinical Significance |
|------|---------|----------|----------------------|
| `ecg_sample_1_normal.dat` | Normal | 75 | Baseline normal sinus rhythm |
| `ecg_sample_2_tachycardia.dat` | Tachycardia | 120 | Sinus tachycardia |
| `ecg_sample_3_bradycardia.dat` | Bradycardia | 45 | Sinus bradycardia |
| `ecg_sample_4_irregular.dat` | Irregular | 85 | Possible atrial fibrillation |
| `ecg_sample_5_st_elevation.dat` | ST elevation | 95 | Possible acute anterior MI |

Each `.dat` has a matching `.json` recording pattern, description, sampling rate,
duration, lead count, heart rate, and generation timestamp.

---

## 📝 Clinical Notes

Standard documentation structure throughout: Chief Complaint, HPI, PMH, Medications,
Physical Examination, Vital Signs, Assessment, Plan.

| File | Condition | Key Signal |
|------|-----------|-----------|
| `clinical_note_1_acute_mi_case.txt` | Acute MI / STEMI | Substernal pressure, radiation to left arm, diaphoresis |
| `clinical_note_2_pneumonia_case.txt` | Community-acquired pneumonia | RLL crackles, temp 38.9 °C, SpO2 93% |
| `clinical_note_3_stroke_evaluation.txt` | Acute ischaemic stroke | NIHSS 12, onset 45 min, tPA window |
| `clinical_note_4_chf_exacerbation.txt` | CHF exacerbation | EF 25%, JVD, bilateral pitting oedema |
| `clinical_note_5_diabetic_ketoacidosis.txt` | Diabetic ketoacidosis | Glucose 485 mg/dL, pH 7.12, ketones 4+ |

All cases are fictional. No real patient information is present anywhere in the suite.

---

## 🏥 Medical Imaging

Real radiology images sampled from the ROCO validation split and re-encoded as RGB
JPEG. Each carries a JSON sidecar with the ROCO identifier, original PMC filename,
ground-truth caption from the source publication, and keywords — which makes them
directly usable for AI-vs-expert comparison.

Sampling is seeded, so regenerating gives you the same five images.

---

## 🚀 How to Use

### Option 1: Streamlit UI (Easiest)

```bash
streamlit run ui/streamlit_app.py
```

Then upload any file from `data/test_samples/`:

- **ECG tab** → any `ecg_sample_*.dat`
- **Clinical Notes tab** → any `clinical_note_*.txt`
- **Imaging tab** → any `roco_sample_*.jpg`

### Option 2: Command Line

Run a concordant multi-modal case (ST-elevation ECG + acute MI notes):

```bash
python main.py \
  --patient-id TEST_001 \
  --ecg data/test_samples/ecg/ecg_sample_5_st_elevation.dat \
  --image data/test_samples/medical_imaging/roco_sample_1.jpg \
  --notes data/test_samples/clinical_notes/clinical_note_1_acute_mi_case.txt \
  --api anthropic \
  --condition acute_mi \
  --output ./output
```

### Option 3: Regenerate

```bash
# Everything, 5 samples per modality
python scripts/generate_test_data.py --all --num-samples 5

# One modality at a time
python scripts/generate_test_data.py --ecg --num-samples 5
python scripts/generate_test_data.py --clinical --num-samples 5
python scripts/generate_test_data.py --imaging --num-samples 5

# Custom destination
python scripts/generate_test_data.py --all --output-dir ./custom_tests
```

Note: `--imaging` samples from `data/roco/val_data.csv`. If the ROCO dataset has not
been downloaded yet the script skips image generation with a warning rather than
failing — see [DOWNLOAD_GUIDE.md](DOWNLOAD_GUIDE.md).

---

## 💰 Cost Estimates

Using **Claude 3.5 Haiku** (cost-effective default):

| Run | Cost |
|-----|------|
| Single ECG analysis | ~$0.003 |
| Single clinical note | ~$0.004 |
| Single image analysis | ~$0.003 |
| All 15 sample files individually | ~$0.05 |
| One full multi-modal case (ECG + image + notes + synthesis) | ~$0.015 |

Using **Claude 3.5 Sonnet**, a full multi-modal case runs closer to $0.04–0.05.

---

## ✔️ Validation Checks

The suite passes the following quality gates:

**ECG**
- ✅ File size exactly 360,000 bytes (12 leads × 15,000 samples × 2 bytes)
- ✅ Sampling rate 500 Hz, duration 30 s
- ✅ No NaN or inf values
- ✅ R-peaks detectable (≥20 peaks per 30-second recording)

**Clinical Notes**
- ✅ Valid UTF-8
- ✅ All required sections present
- ✅ Internally consistent vitals, medications, and assessment

**Medical Images**
- ✅ Valid JPEG, RGB colour space
- ✅ Dimensions > 100 × 100 px
- ✅ Metadata caption matches image content

---

## ⚠️ Important Notes

- **Synthetic ECG**: simplified pathology, no artefact simulation, no
  patient-specific variation — adequate for pipeline testing, not for clinical
  validation
- **Clinical notes**: template-generated and idealised; real documentation is
  messier
- **Images**: real but limited to five samples; ground truth is a caption, not a
  structured report
- **Not for clinical use**: research and education only

For genuine validation work, supplement with PhysioNet (MIT-BIH, PTB), CheXpert or
MIMIC-CXR for imaging, and i2b2/n2c2 for clinical text.

---

## 🎓 Next Steps

1. **Run the Streamlit UI** and upload one file from each modality
2. **Try the concordant MI case** above and read the cross-modal synthesis
3. **Compare** AI image output against the ground-truth caption in the JSON sidecar
4. **Scale up** to the full ROCO dataset once you're happy with the pipeline
5. **Tune prompts** in `src/multimodal/prompts/medical_prompts.py` and re-run

---

**Status**: ✅ Ready for Testing
**Files**: ✅ 25 generated & verified
**Modalities**: ✅ ECG, Clinical Notes, Medical Imaging
**Detailed Guide**: [docs/TEST_DATA_GUIDE.md](docs/TEST_DATA_GUIDE.md)

Happy testing! 🏥🔬
