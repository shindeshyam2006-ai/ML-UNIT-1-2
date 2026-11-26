# CIE 2 — Activity 1: Dataset Preparation (Unit I)

**Machine Learning `[ADPC509]` | Foundations & Data Preparation**

| Academic Metadata | Details |
| :--- | :--- |
| **Institution** | Zeal Education Society's Zeal College of Engineering and Research, Narhe, Pune - 41 |
| **Department** | Artificial Intelligence & Data Science (AI & DS) |
| **Class & Semester** | T.Y. B.Tech — Semester V (Academic Year 2026–27) |
| **Course** | Machine Learning `[ADPC509]` |
| **Activity** | Activity 1: Dataset Preparation Activity (Unit I, 5 Marks, Online) |
| **Student Roll No.** | **AD3330** |

---

## Project Overview

This repository contains a complete, reproducible **Unit I Dataset Preparation** workflow implemented without training a predictive model (per Unit I scope). Using the real-world **Chronic Kidney Disease (CKD)** clinical benchmark dataset from the UCI Machine Learning Repository, the pipeline audits data types, diagnoses informative missingness, cleans hidden tab corruptions and physiologically impossible lab errors, conducts exploratory data analysis (EDA), applies semantic feature encoding and standardization without data leakage, and exports a verified ML-ready CSV dataset.

---

## Dataset Source & Provenance

- **Dataset Name:** Chronic Kidney Disease (CKD) Dataset
- **Domain:** Healthcare (Anonymized Clinical Nephrology Diagnostics — zero PII/confidential fields)
- **Creators:** L. Rubini, P. Soundarapandian, and P. Eswaran (2015)
- **Official UCI Repository:** https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease
- **Direct CSV Endpoint:** https://archive.ics.uci.edu/static/public/336/data.csv
- **Raw File:** [`data/raw/chronic_kidney_disease_raw.csv`](data/raw/chronic_kidney_disease_raw.csv) (`400 rows × 25 columns`, `45,092 bytes`)
- **Prepared Output:** [`data/processed/chronic_kidney_disease_prepared.csv`](data/processed/chronic_kidney_disease_prepared.csv) (`400 rows × 29 columns`, `103,147 bytes`)

---

## Repository Structure

```text
.
├── .gitignore
├── README.md
├── requirements.txt
├── data/
│   ├── raw/
│   │   └── chronic_kidney_disease_raw.csv          # Unmodified raw UCI dataset (400 × 25)
│   └── processed/
│       └── chronic_kidney_disease_prepared.csv     # ML-ready cleaned dataset (400 × 29)
├── notebooks/
│   └── Activity_1_Dataset_Preparation.ipynb        # Executed notebook with visible outputs & plots
├── outputs/
│   └── figures/                                    # Exported high-resolution EDA & scaling charts
│       ├── 01_missing_values_profile.png
│       ├── 02_target_and_categorical_distributions.png
│       ├── 03_numerical_distributions_and_outliers.png
│       ├── 04_clinical_boxplots_by_class.png
│       ├── 05_correlation_heatmap.png
│       └── 06_scaling_before_after_comparison.png
└── reports/
    └── Activity_1_Summary_Report.md                # Step-by-step rubric mapping & summary report
```

---

## Key Findings & Data Preparation Workflow

| Step | Action Performed | Key Findings & Justification |
| :--- | :--- | :--- |
| **1–2. Selection & Inspection** | Loaded raw UCI CSV (`400 × 25`), inspected `head(5)`, `tail(5)`, dtypes | 24 clinical features + 1 target (`class`); zero personal identifiers |
| **3. Semantic Typing & Audit** | Separated `11` continuous, `4` ordinal (`sg`, `al`, `su`, `appet`), `9` nominal, `1` target | Caught `sg`, `al`, `su` stored as `float64` despite being discrete clinical grades; flagged `\t` tab corruptions & extreme electrolyte anomalies |
| **4. Missing Value Audit** | Quantified column & row missingness + class cross-tabulation | `1,012 / 10,000` (`10.12%`) cells missing across `24 / 25` columns; only `158 / 400` (`39.5%`) rows complete; `143 / 152` missing `rbc` records are `ckd` (informative missingness) |
| **5. Missing Value Handling** | Copied `df_raw.copy()`; retained all `400` rows & `25` columns | **Mean** for near-symmetric `hemo`, `pcv`, `rbcc` (`|skew| < 0.5`); **Median** for skewed labs (`sc`, `bu`, `bgr`, etc.); **Mode** for ordinal tiers & low-missing nominals (`<=1%`); **`'unknown'`** for `rbc` (`38.0%`) & `pc` (`16.25%`) |
| **6. Duplicates & Consistency** | Audited exact/subset duplicates, stripped `\t`/whitespace, reviewed outliers | `0` exact/near duplicates; normalized `dm` (`'\tno' -> 'no'`, 1 row) & `class` (`'ckd\t' -> 'ckd'`, 2 rows); replaced impossible `sod=4.5` (row 21) & `pot=39.0, 47.0` (rows 61, 128) via clean medians (`sod` skew `-6.997 -> -1.114`, `pot` `+11.583 -> +0.503`) |
| **7. Basic EDA** | Computed summary stats, frequency tables, and 4 visualizations | Cohort split: `250` CKD (`62.5%`) vs. `150` Not CKD (`37.5%`); `100%` of `htn=yes` (`147`) and `dm=yes` (`137`) are CKD; strong `hemo`–`pcv` correlation (`r = 0.85`) |
| **8. Categorical Encoding** | Ordinal mapping (`4` cols) + `OneHotEncoder(drop="if_binary")` (`9` nominal cols) | Preserved natural severity order on `sg_ord`, `al_ord`, `su_ord`, `appet_ord`; expanded nominals to `13` binary flags; target encoded separately as `target_ckd` (`0/1`) |
| **9. Numerical Scaling** | Applied `StandardScaler` exclusively to the `11` continuous features | Eliminated `>4,000×` scale gap (`wbcc` range `24,200` vs. `rbcc` `5.9`); kept ordinal, one-hot, and `target_ckd` unscaled; demonstrated leak-free train-only `fit_transform` |
| **10. Save & Verify** | Asserted zero nulls/duplicates and exported prepared CSV | Verified `400 × 29` matrix (`0` nulls, `0` duplicates) saved to `data/processed/chronic_kidney_disease_prepared.csv` |

---

## Visual Evidence

### 1. Missing Values Profile & Row Completeness
![Missing Values Profile](outputs/figures/01_missing_values_profile.png)

### 2. Target Class & Categorical Risk Distributions
![Target and Categorical Distributions](outputs/figures/02_target_and_categorical_distributions.png)

### 3. Numerical Distributions & Clinical Skewness
![Numerical Distributions](outputs/figures/03_numerical_distributions_and_outliers.png)

### 4. Clinical Separation by Diagnosis Class
![Clinical Boxplots and Scatter](outputs/figures/04_clinical_boxplots_by_class.png)

### 5. Continuous Feature Correlation Heatmap
![Correlation Heatmap](outputs/figures/05_correlation_heatmap.png)

### 6. Feature Scale Comparison Before vs. After Standardization
![Scaling Comparison](outputs/figures/06_scaling_before_after_comparison.png)

---

## How to Run & Reproduce

1. **Clone the repository:**
   ```bash
   git clone https://github.com/shindeshyam2006-ai/ML-UNIT-1-2.git
   cd ML-UNIT-1-2
   ```
2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # Linux / macOS:
   # source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. **Launch or re-execute the Jupyter Notebook:**
   ```bash
   jupyter notebook notebooks/Activity_1_Dataset_Preparation.ipynb
   ```
   Or execute headlessly in-place:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace notebooks/Activity_1_Dataset_Preparation.ipynb
   ```

---

## Submission Checklist (Unit I — 5 Marks)

- [x] Raw dataset file (`data/raw/chronic_kidney_disease_raw.csv`) and cited UCI source link
- [x] Executed notebook with all 10 steps, explanations, and visible outputs (`notebooks/Activity_1_Dataset_Preparation.ipynb`)
- [x] Evidence of dataset inspection, missing-value handling, consistency fixes, and visualizations (`outputs/figures/`)
- [x] Final prepared dataset in CSV format (`data/processed/chronic_kidney_disease_prepared.csv`)
- [x] Conclusion & evaluation summary report (`reports/Activity_1_Summary_Report.md`)
