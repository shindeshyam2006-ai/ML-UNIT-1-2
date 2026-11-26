# Activity 1: Dataset Preparation Report (Unit I)

**Zeal Education Society's Zeal College of Engineering and Research, Narhe, Pune - 41**
**Department:** AI & DS | **Class:** T.Y. B.Tech (Sem V) | **Academic Year:** 2026–27
**Course:** Machine Learning `[ADPC509]` | **Student Roll No.:** `AD3330` | **Marks:** 5 (Online)

---

## 1. Dataset Selection & Provenance
- **Dataset:** Chronic Kidney Disease (CKD) Dataset (UCI Machine Learning Repository, ID: `336`)
- **Domain:** Healthcare (Anonymized hospital diagnostic profiles — zero personal identifiers or confidential data)
- **Authors:** L. Rubini, P. Soundarapandian, P. Eswaran (2015)
- **Official Links:**
  - Repository: https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease
  - Direct CSV: https://archive.ics.uci.edu/static/public/336/data.csv
- **Raw File:** `data/raw/chronic_kidney_disease_raw.csv` (`400` rows × `25` columns, `45,092` bytes)

## 2. Structural Audit & Quality Issues Identified
1. **Semantic Type Mismatch:** `sg` (specific gravity), `al` (albumin), and `su` (sugar) were parsed by pandas as `float64` despite representing discrete ordered clinical tiers.
2. **Missing Values:** `1,012` out of `10,000` cells (`10.12%`) were missing across `24` of `25` columns (`class` was complete). Only `158 / 400` (`39.5%`) rows had zero missing entries. Crucially, `143 / 152` missing `rbc` rows and `56 / 65` missing `pc` rows belonged to `ckd` patients, demonstrating informative missingness.
3. **Formatting & Tab Corruptions:** `dm` contained `'\tno'` (1 record) and `class` contained `'ckd\t'` (2 records), creating spurious extra categories.
4. **Physiologically Impossible Values:** `sod = 4.5 mEq/L` (row `21`) and `pot = 39.0, 47.0 mEq/L` (rows `61`, `128`) fell far outside viable human clinical limits (`sod` skew `-6.997`, `pot` skew `+11.583`), whereas high `sc = 76.0`, `bu = 391.0`, and `bgr = 490.0` reflected genuine severe disease.
5. **Scale Disparity:** Continuous features spanned `>4,000×` difference in range (`wbcc` range `24,200` vs. `rbcc` range `5.9` and `pot` range `5.1`).
6. **Duplicate Audit:** `0` exact full-row duplicates and `0` near-duplicates across the 9 core clinical vital columns.

## 3. Data Preparation Decisions
- **Row & Column Retention:** Retained all `400` records and `25` columns; blindly dropping incomplete rows would lose `60.5%` of the dataset (`242` records), and the highest-missing feature (`rbc`, `38.0%`) holds strong diagnostic value (`100%` of `abnormal` cases are `ckd`).
- **Tailored Imputation:**
  - Near-symmetric continuous features (`|skew| < 0.5`: `hemo`, `pcv`, `rbcc`) $\rightarrow$ **Mean** (`12.526`, `38.884`, `4.707`).
  - Skewed continuous features (`|skew| >= 0.5`: `age`, `bp`, `bgr`, `bu`, `sc`, `sod`, `pot`, `wbcc`) $\rightarrow$ **Median**.
  - Ordered clinical grades (`sg`, `al`, `su`, `appet`) and low-missing nominal flags (`<=1%`: `pcc`, `ba`, `htn`, `dm`, `cad`, `pe`, `ane`) $\rightarrow$ **Mode**.
  - High-missing informative microscopy features (`rbc` `38.0%`, `pc` `16.25%`) $\rightarrow$ Explicit **`'unknown'`** category.
  - Forward/backward fill rejected because rows represent independent cross-sectional patients.
- **Consistency & Outlier Remediation:** Stripped tabs/whitespace across string columns; converted the 3 impossible electrolyte readings (`sod = 4.5`, `pot = 39.0, 47.0`) to `NaN` and re-imputed with clean medians (`138.0` and `4.4 mEq/L`), stabilizing skewness (`sod`: `-6.997 -> -1.114`; `pot`: `+11.583 -> +0.503`).
- **Encoding:** Applied **Ordinal Encoding** to `sg_ord`, `al_ord`, `su_ord`, `appet_ord`, and **`OneHotEncoder(drop="if_binary")`** to the 9 nominal attributes (producing 13 clean binary flags). Kept `target_ckd` (`0 = notckd`, `1 = ckd`) separate.
- **Scaling:** Applied **`StandardScaler`** solely to the `11` continuous features (leaving ordinal tiers, `0/1` one-hot flags, and `target_ckd` unscaled) and demonstrated leak-free `train_test_split` scaling fit strictly on training observations.

## 4. Final Prepared Dataset Verification
- **Output Path:** `data/processed/chronic_kidney_disease_prepared.csv` (`103,147` bytes)
- **Final Shape:** `400 rows × 29 columns` (`11` scaled continuous + `4` ordinal + `13` one-hot + `1` target)
- **Remaining Missing Values:** `0`
- **Remaining Duplicates:** `0`

## 5. Rubric Mapping (5 Marks Total)
1. **Dataset selection and understanding (1/1):** Public UCI CKD dataset (`400 × 25`) with full clinical dictionary and source links.
2. **Missing-value and data-quality handling (1/1):** `1,012` missing entries resolved with distribution-aware mean/median/mode/`unknown` rules, plus `\t` normalization and impossible electrolyte remediation.
3. **EDA and meaningful visualisations (1/1):** Summary statistics, frequency tables, and 6 clean figures saved in `outputs/figures/` and inline in the notebook.
4. **Encoding and appropriate scaling (1/1):** Semantic split between ordinal and one-hot encoding, `StandardScaler` on continuous features only, unscaled target, and train-only fit demonstration.
5. **Prepared dataset and conclusion (1/1):** Verified `400 × 29` prepared CSV exported separately from untouched raw CSV with complete analytical conclusion.
