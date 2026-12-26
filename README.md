# CFA Pattern Identification from Natural Images

A mini research project conducted under the **NVIDIA–KLETech Center for Intelligent Mobility (CIM)** to identify the Color Filter Array (CFA) mosaic pattern embedded in digital camera RAW/natural images — comparing classical signal-processing approaches against a compact **16-feature SVM machine learning pipeline** covering both **Bayer** (`RGGB`, `BGGR`, `GRBG`, `GBRG`) and **Fujifilm X-Trans** patterns.

- **Program:** NVIDIA–KLETech Center for Intelligent Mobility (CIM)
- **NVIDIA Mentor:** Robin Jenkin
- **Presentation:** [CFA_Pattern_Identification_NVIDIA_Review6.pptx](./docs/CFA_Pattern_Identification_NVIDIA_Review6.pptx)

---

## Overview & Motivation
Every digital camera sensor sits behind a Color Filter Array (CFA) that samples red, green, and blue light in a periodic pattern (such as 2×2 Bayer or 6×6 X-Trans). Identifying this CFA pattern acts as a camera "fingerprint" for **source camera identification**, **demosaicing verification**, and **image forensics/tamper detection**.

## Classical Mathematical Methods (Baseline)
Before building the ML pipeline, classical techniques were verified against ground-truth RAW/DNG metadata:

| Sl. No | Methodology | Observed Accuracy | Key Limitation |
| --- | --- | --- | --- |
| 1 | FFT Approach | 29.0% | Sensitive to illumination and texture |
| 2 | Statistical Approach | **84.6%** | Confuses patterns sharing green positions (`RGGB↔BGGR`, `GRBG↔GBRG`); fails on foggy/monochromatic regions |
| 3 | Autocorrelation Approach | 25.0% | Struggles on flat/overexposed scenes |
| 4 | Combined FFT + Autocorrelation | 23.07% | Lower accuracy under real-world image variance |

---

## Proposed ML Pipeline (97.74% Accuracy)

![CFA Pattern Detection Pipeline](./images/fig_34.png)

1. **CFA-Aligned Patch Extraction:** Extract `32 × 32` patches with even-indexed top-left coordinates (`r mod 2 = 0`, `c mod 2 = 0`) to preserve Bayer grid phase alignment.
2. **CFA Phase Decomposition:** Split each patch into 4 sub-images corresponding to the 2×2 sampling positions: `P00`, `P01`, `P10`, `P11`.
3. **Compact 16-Feature Vector:**
   - **Statistical Features (8):** Mean ($\mu_{ij}$) and variance ($\sigma_{ij}^2$) of each of the 4 phases.
   - **FFT Energy Features (4):** Spectral energy $\sum |\mathcal{F}(P_{ij})|$ per phase capturing periodicity.
   - **Autocorrelation Features (4):** Spatial correlation $R(\Delta x, \Delta y)$ at offsets `(2,0)`, `(0,2)`, `(2,2)`, `(-2,2)`.
4. **Classification & Majority Voting:** Standardized features are classified by an **RBF-kernel SVM** across `{RGGB, BGGR, GRBG, GBRG, XTRANS}`, evaluated with **5-fold cross-validation**, and aggregated via patch-level majority voting for whole-image prediction.

---

## Results & Evaluation

### Overall Classification Metrics (58,268 Patches)
| Overall Metrics | Classification Report |
| --- | --- |
| ![Overall Metrics](./images/fig_29.png) | ![Classification Report](./images/fig_26.png) |

| Class | Precision | Recall | F1-Score | Support |
| --- | --- | --- | --- | --- |
| `RGGB` | 0.9948 | 0.9705 | 0.9825 | 20,802 |
| `BGGR` | 0.8676 | 0.9744 | 0.9179 | 4,101 |
| `GRBG` | 0.7598 | 0.9583 | 0.8476 | 1,680 |
| `GBRG` | 0.9952 | 0.9660 | 0.9803 | 15,307 |
| `XTRANS` | 0.9987 | 0.9995 | 0.9991 | 16,378 |
| **Overall Accuracy** | | | **0.9774 (97.74%)** | **58,268** |
| **Weighted Avg** | **0.9803** | **0.9774** | **0.9782** | **58,268** |

### Confusion Matrix & 5-Fold Cross-Validation
| Confusion Matrix | 5-Fold Cross-Validation Accuracy |
| --- | --- |
| ![Confusion Matrix](./images/fig_27.png) | ![5-Fold Cross Validation](./images/fig_30.jpg) |

### Sample Pattern Identification Outputs
| X-Trans (`DSCF9791.RAF`: 9,295 / 9,499 votes) | RGGB (`00006_02_5s.NEF`: 4,884 / 5,313 votes) |
| --- | --- |
| ![X-Trans Voting Output](./images/fig_23.png) | ![RGGB Voting Output](./images/fig_39.png) |

| BGGR (`a4706-DSC_0066.dng`: 3,103 / 4,101 votes) | GBRG (`a4681-DSC_0445.dng`: 4,002 / 7,602 votes) |
| --- | --- |
| ![BGGR Voting Output](./images/fig_25.png) | ![GBRG Voting Output](./images/fig_36.png) |

| GRBG (`RAW1.raw`: 18 / 41 votes) | Structure of a Color Filter Array |
| --- | --- |
| ![GRBG Voting Output](./images/fig_32.png) | ![CFA Structure](./images/fig_13.jpg) |

## Repository Structure
```text
├── docs/
│   └── CFA_Pattern_Identification_NVIDIA_Review6.pptx
├── images/
│   └── ... (pipeline, confusion matrix, CV plots, FFT/autocorrelation & voting outputs)
└── README.md
```

## Team Members
Sonali · R Prerana · Bibi Khuteja · Megha

**Mentor:** Robin Jenkin (NVIDIA)
