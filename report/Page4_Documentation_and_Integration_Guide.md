# Page 4 — Symptoms & Quality of Life: Documentation, Statistical Findings & Team Integration Guide

**Project:** Diabetes Risk Factors and Health Indicators: A Statistical Analysis (CADT)  
**Assigned Section:** Member 4 — Dashboard Page 4 (`Symptoms & Quality of Life`)  
**Dataset:** `data/processed/diabetes_cleaned.csv` (`1,879` patients × `53` columns; `0` missing values; `0` duplicates)

---

## 1. Data Validation Summary

1. **Row & Column Integrity:** Verified `1,879` unique patient records (`PatientID` `6000–7878`), `0` missing/blank cells across all `53` columns, and `0` duplicate rows.
2. **Six Binary Symptom Indicators (`0 = No`, `1 = Yes`):**
   - `FrequentUrination` (`0`: 1,508 | `1`: 371)
   - `ExcessiveThirst` (`0`: 1,516 | `1`: 363)
   - `TinglingHandsFeet` (`0`: 1,670 | `1`: 209)
   - `UnexplainedWeightLoss` (`0`: 1,673 | `1`: 206)
   - `SlowHealingSores` (`0`: 1,686 | `1`: 193)
   - `BlurredVision` (`0`: 1,700 | `1`: 179)
   - *Validation:* Strictly binary `{0, 1}` with `0` invalid values.
3. **`Symptom_Count` Validation:** Verified across all `1,879` rows that `Symptom_Count` equals the exact sum of the six binary symptom indicators (`0` mismatches; observed range `0` to `5`; `0` patients reported all `6` symptoms). Neither `FatigueLevels` (numerical `0–10`) nor `QualityOfLifeScore` (numerical `0–99.79`) is included in `Symptom_Count`.
4. **Diagnosis Cohort Denominators:**
   - `Diagnosis = 0` (**Non-diabetes**): `n = 1,127` (`59.98%`)
   - `Diagnosis = 1` (**Diabetes**): `n = 752` (`40.02%`)

---

## 2. Dashboard Visualizations & Design Rationale

All visuals follow the team's shared design system (**Primary Navy `#142B49`**, **Secondary Blue `#245B86`**, **Diabetes Red `#C94C4C`**, **Background `#F4F6F9` / White `#FFFFFF` cards**, **`Segoe UI`** typography).

### Top Header, Interactive Slicers & KPI Cards
- **Interactive Slicers:**
  - `Diagnosis Group` (`Non-diabetes`, `Diabetes`)
  - `Age Group` (`18-34` [`n=402`], `35-49` [`n=391`], `50-64` [`n=399`], `65+` [`n=687`])
- **KPI Cards (Unfiltered Full Cohort `n = 1,879`):**
  1. **Total Patients:** **`1,879`** *(Dynamic subtitle: `Non-diabetes: 1,127 | Diabetes: 752`)*
  2. **Patients Reporting ≥1 Symptom:** **`58.3%`** *(Dynamic subtitle: `1,095 of 1,879 patients`; `58.28%` exact)*
  3. **Average Symptom Count:** **`0.81`** *(Out of 6 binary symptoms; SD = `0.84`, Median = `1`, Range = `0–5`)*
  4. **Average Quality of Life Score:** **`48.51`** *(Scale `0–100`; SD = `28.76`, Median = `47.52`, Avg Fatigue = `4.95 / 10`)*

### Visualization 1 — Overall Symptom Prevalence (`Clustered Bar Chart`)
- **Question Answered:** *Which symptoms are most commonly reported by patients?*
- **Design & Denominator:** Horizontal `#142B49` bars sorted descending by `[Overall Symptom Prevalence]`, dividing each symptom's patient count by `[Total Patients]` (`n = 1,879` unfiltered; dynamically recalculates denominator under slicers).

### Visualization 2 — Symptom Comparison by Diagnosis (`Clustered Bar Chart`)
- **Question Answered:** *How do reported symptoms differ between the two diagnosis groups?*
- **Design & Denominator:** Grouped horizontal bars comparing **Non-diabetes (`#245B86`)** against **Diabetes (`#C94C4C`)**. Uses `[Symptom Prevalence by Diagnosis]` so percentages are computed **separately within each Diagnosis group** (`1,127` for Non-diabetes; `752` for Diabetes), never dividing by the grand total.

### Visualization 3 — Symptom Co-occurrence Matrix (`6 × 6 Matrix Heatmap`)
- **Question Answered:** *Which symptoms tend to appear together?*
- **Design & Metric Clarity:** Displays **off-diagonal joint co-occurrence percentages** (`[Symptom Co-occurrence %]` = percentage of patients reporting *both* row and column symptoms simultaneously). Diagonal single-symptom cells return `BLANK()` so the conditional color gradient (`#F1F5F9` → `#5B8FA8`) highlights genuine two-symptom overlap without distortion from single-symptom marginals, while the subtitle explicitly reports that pairwise binary correlations are near zero ($\phi \le 0.04$).

### Visualization 4 — Patient Distribution by Symptom Count (`Clustered Column Chart`)
- **Question Answered:** *How many symptoms do patients typically report?*
- **Design:** Discrete categorical columns across all observed `Symptom_Count` integers (`0` through `5`, noting `0` patients at `6`), preserving uncommon upper-tail counts (`4` [`n = 6`] and `5` [`n = 2`]) without dropping observations.

### Visualization 5 — Symptom Count vs. Quality of Life (`Native Quartile Box-and-Whisker Plot`)
- **Question Answered:** *How does quality of life vary across patients reporting different numbers of symptoms?*
- **Box Plot Implementation Note:** Power BI's built-in visual gallery does not include a native single-click Box Plot, and third-party AppSource custom visuals introduce organizational tenant restrictions across cross-platform student accounts. We therefore engineered a **100% native Power BI Box-and-Whisker Plot** using `Line and stacked column chart` + native `Absolute` Error Bars:
  - Invisible `#FFFFFF` base up to `Q1` (`25th percentile`), `#5B8FA8` lower box (`Q1 → Median`), `#142B49` upper box (`Median → Q3`), `#C94C4C` point marker at the `Mean`, and native vertical T-capped Error Bars spanning `Min → Max`.
  - Collapses sparse counts `3` (`n=61`), `4` (`n=6`), and `5` (`n=2`) into **`3+ Symptoms` (`n = 69`)** while displaying dynamic group sample sizes (`Group n — 0: 784 | 1: 748 | 2: 278 | 3+: 69`) in the subtitle.

### Visualization 6A & 6B — Fatigue Analysis (`Box-and-Whisker Plot` & `Scatter Chart`)
- **6A (`Fatigue Levels Distribution by Diagnosis`):** Native Box-and-Whisker plot comparing continuous `FatigueLevels` (`0–10`) between Non-diabetes (`n = 1,127`) and Diabetes (`n = 752`).
- **6B (`Fatigue Levels vs. Quality of Life Score`):** Individual patient scatter plot (`PatientID` on Values; `n = 1,879` points) colored by Diagnosis (`#245B86` Non-diabetes, `#C94C4C` Diabetes) with compact semi-transparent markers to prevent overplotting.

---

## 3. Key Statistical Findings from `diabetes_cleaned.csv`

1. **Two Classic Symptoms Dominate Overall Prevalence:**
   - **Frequent Urination** (**19.74%**, `371/1,879`) and **Excessive Thirst** (**19.32%**, `363/1,879`) occur nearly twice as often as **Tingling Hands/Feet** (**11.12%**, `209`), **Unexplained Weight Loss** (**10.96%**, `206`), **Slow-Healing Sores** (**10.27%**, `193`), and **Blurred Vision** (**9.53%**, `179`).
   - Overall, **58.28%** (`1,095/1,879`) report at least one symptom, while **41.72%** (`784`) report zero symptoms.

2. **Diagnosis Group Differences Are Concentrated in Three Symptoms:**
   - Patients with `Diagnosis = 1` report significantly higher rates of **Frequent Urination** (**27.13%** vs. **14.82%**, $+12.31\text{ pp}$, $\chi^2 = 43.13, p < 0.0001$), **Excessive Thirst** (**22.87%** vs. **16.95%**, $+5.92\text{ pp}$, $\chi^2 = 10.16, p = 0.0014$), and **Unexplained Weight Loss** (**13.30%** vs. **9.41%**, $+3.89\text{ pp}$, $\chi^2 = 7.00, p = 0.0081$).
   - By contrast, **Blurred Vision** (`10.90%` vs. `8.61%`, $p = 0.097$), **Tingling Hands/Feet** (`11.57%` vs. `10.83%`, $p = 0.615$), and **Slow-Healing Sores** (`10.51%` vs. `10.12%`, $p = 0.785$) do not differ significantly between groups.
   - Diabetic patients average **0.96** symptoms (`63.96%` reporting $\ge 1$ symptom) compared with **0.71** (`54.48%` reporting $\ge 1$ symptom) among non-diabetic patients ($p < 0.0001$).

3. **Co-occurrence Reflects Base Rates Rather Than Strong Pairwise Correlation:**
   - The most frequent co-occurring pair is **Frequent Urination + Excessive Thirst** (**3.94%**, `74` patients), followed by **Frequent Urination + Unexplained Weight Loss** (**2.55%**, `48`) and **Frequent Urination + Blurred Vision** (**2.39%**, `45`).
   - Crucially, all 15 pairwise binary ($\phi$) correlations lie between **$-0.040$** and **$+0.044$** (all $p > 0.05$). Under statistical independence, $19.74\% \times 19.32\% = 3.81\%$ of patients would report both Frequent Urination and Excessive Thirst—nearly identical to the observed `3.94%`. Thus, symptoms appear largely independent rather than tightly clustered.

4. **Symptom Burden, Fatigue, and Quality of Life Show Flat / Synthetic-Uniform Patterns:**
   - Across `0` (`n=784`, Mean QoL `48.77`, Med `48.42`), `1` (`n=748`, Mean `48.19`, Med `48.17`), and `2` (`n=278`, Mean `46.26`, Med `42.88`) symptoms, `QualityOfLifeScore` remains centered near `46–49` with wide IQRs (`~47–51` points). The small **`3+` group (`n = 69`, 3.67%)** exhibits a higher sample mean (`58.05`, Med `63.29`), while overall linear correlation between `Symptom_Count` and `QualityOfLifeScore` is virtually zero ($r = +0.013, p = 0.573$).
   - **`FatigueLevels`** displays nearly identical distributions between Non-diabetes (`Mean = 4.99, Med = 4.88, IQR = 5.14`) and Diabetes (`Mean = 4.89, Med = 4.77, IQR = 5.12`; $t = -0.77, p = 0.443$).
   - **`FatigueLevels` vs. `QualityOfLifeScore`** shows no linear association across the cohort ($r = +0.020, p = 0.386$; uniform 2D scatter across `[0, 10] × [0, 100]`).

---

## 4. Data Limitations & Academic Interpretation Cautions

- **Observational / Cross-Sectional Scope:** All comparisons represent statistical associations within this dataset; no causal claims (e.g., symptoms causing QoL shifts) can be made.
- **Non-Specificity of Symptoms:** Over half (**54.48%**) of non-diabetic patients report at least one symptom, and **36.04%** of diabetic patients report zero symptoms—individual symptoms do not confirm or rule out diabetes.
- **Small Upper-Tail Sample Sizes:** Only **6** patients report 4 symptoms, **2** report 5 symptoms (both in `Diagnosis = 0`), and **0** report 6 symptoms. Even after grouping `3+` (`n = 69`), subgroup fluctuations (such as the elevated median QoL in `3+`) reflect small-sample variance rather than a clinical effect.
- **Synthetic-Data Artifacts:** Both `FatigueLevels` ($\text{Mean}=4.95, \text{SD}=2.88$) and `QualityOfLifeScore` ($\text{Mean}=48.51, \text{SD}=28.76$) closely match theoretical continuous uniform distributions ($\text{Uniform}(0,10)$ and $\text{Uniform}(0,100)$) and appear independently generated relative to clinical symptoms. Reporting this transparently avoids over-interpreting random noise.

---

## 5. Team Integration Guide (5-Page Cross-Platform Workflow)

Because your 5-member team collaborates across **Windows, macOS, and Linux** inside the shared Power BI Service workspace (`Diabetes Analysis`), Page 4 was engineered to be **100% additive and non-disruptive**:

1. **Shared Theme (`report/Diabetes_Shared_Theme.json`):**
   - Already imported into the shared Power BI Service report (`Design → Import theme`). Any teammate working in a separate `.pbix` or workspace can import `Diabetes_Shared_Theme.json` in one click to apply `#142B49`, `#245B86`, `#C94C4C`, `Segoe UI`, rounded `8 px` white cards, and `#F4F6F9` page backgrounds across Pages 1–5.
2. **Non-Intrusive Semantic Model Organization (`report/Page4_DAX_Measures_and_Model.dax`):**
   - None of the original 53 columns in `diabetes_cleaned` were altered or renamed.
   - All 31 Page 4 measures live inside a dedicated top-level measure container **`Page4_Measures`**, and the two helper tables (`Dim_Symptom`, `Dim_Symptom_Col`) are **intentionally disconnected** (zero model relationships) so they cannot alter filter propagation on Pages 1, 2, 3, or 5.
3. **Syncing Slicers Across All 5 Pages (Optional Team Step):**
   - If your team wants top-right slicers to sync across Pages 1–5, open `View → Sync slicers` in Power BI Service Editing mode. Note that Page 4 uses `Diagnosis_Display` (`"Non-diabetes"` / `"Diabetes"`) and `Age_Group` (`18-34`, `35-49`, `50-64`, `65+`); teammates can reuse those exact two fields on Pages 1, 2, 3, and 5 for seamless cross-page slicer syncing.
4. **Pro Trial / Backup Precaution:**
   - Because shared Power BI workspaces require an active Pro license or free 60-day Fabric/Pro Trial (and your account banner currently indicates **5 days remaining** on the trial), always download a regular `.pbix` backup via **`File → Download this file`** after each member saves their assigned page.
