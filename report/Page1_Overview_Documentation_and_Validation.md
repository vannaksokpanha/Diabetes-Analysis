# Page 1 — Overview: Validation Report, DAX Reference & Integration Guide

**Project:** Diabetes Healthcare Analytics — Group 5 (CADT)  
**Page:** Overview (Page 1 of 5)  
**Power BI Project:** `report/Diabetes Analysis.pbip` (PBIR + TMDL)  
**Dataset:** `data/processed/diabetes_cleaned.csv` (`1,879` rows × `53` columns; `1,879` unique `PatientID`s; `0` missing cells)

---

## 1. DAX Measures & Calculated Columns Implemented

### Reusable Measures (`Page1_Measures`)
*(Named `Overview Total Patients` instead of duplicating `Page4_Measures[Total Patients]`, because Tabular model measure names must be globally unique across all tables. The KPI Card title displays **"Total Patients"**.)*

```dax
Overview Total Patients = DISTINCTCOUNT('diabetes_cleaned'[PatientID])
// Format: #,0  -> 1,879

Diagnosed Patients =
CALCULATE(
    DISTINCTCOUNT('diabetes_cleaned'[PatientID]),
    'diabetes_cleaned'[Diagnosis] = 1
)
// Format: #,0  -> 752

Diabetes Rate = AVERAGE('diabetes_cleaned'[Diagnosis])
// Format: 0.0%;-0.0%;0.0%  -> 40.0%

Average Age = AVERAGE('diabetes_cleaned'[Age])
// Format: 0.0  -> 55.0

Overview Group Count = COUNTROWS('diabetes_cleaned')
// Format: #,0  (Used in tooltips across all 5 charts)
```

### Calculated Columns Added to `diabetes_cleaned` (Additive Only — Existing Columns Untouched)
- **`P1_Age_Decade`**: Maps `Age` (`20–90`) into chronological 10-year brackets (`20–29`, `30–39`, `40–49`, `50–59`, `60–69`, `70–79`, `80+`).
- **`P1_BMI_Sort`** *(hidden)* & **`P1_BMI_Level`** *(sorted by `P1_BMI_Sort`)*: Preserves `BMI_Category` in clinical order (`Underweight` → `Normal` → `Overweight` → `Obese`) rather than alphabetical order.
- **`P1_Education_Label`** *(sorted by `EducationLevel`)*: Maps `0` → `No education`, `1` → `High School`, `2` → `Bachelor's`, `3` → `Higher`.
- **`P1_Socioeconomic_Label`** *(sorted by `SocioeconomicStatus`)*: Maps `0` → `Low`, `1` → `Middle`, `2` → `High`.
- **`P1_Diagnosis_Status`**: Maps `1` → `Diagnosed`, `0` → `Not diagnosed` for the Diagnosis Status slicer.
- **`P2_Gender`** *(reused existing column)*: Maps `1` → `Female`, `0` → `Male`.

---

## 2. Validation Report: Actual Dataset Results vs. Expected Reference Figures

| Group | Sample Size (`n`) | Diagnosed (`n`) | Actual Rate | Expected Rate | Match? |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **All patients** | 1,879 | 752 | **40.0%** (`40.02%`) | 40.0% | Exact |
| **Average Age** | 1,879 | — | **55.0** (`55.04`) | 55.0 | Exact |
| **Female** (`Gender = 1`) | 916 | 372 | **40.6%** (`40.61%`) | 40.6% | Exact |
| **Male** (`Gender = 0`) | 963 | 380 | **39.5%** (`39.46%`) | 39.5% | Exact |
| **Age 20–29** | 269 | 108 | **40.1%** (`40.15%`) | 40.1% | Exact |
| **Age 30–39** | 253 | 106 | **41.9%** (`41.90%`) | 41.9% | Exact |
| **Age 40–49** | 271 | 114 | **42.1%** (`42.07%`) | 42.1% | Exact |
| **Age 50–59** | 268 | 105 | **39.2%** (`39.18%`) | 39.2% | Exact |
| **Age 60–69** | 271 | 107 | **39.5%** (`39.48%`) | 39.5% | Exact |
| **Age 70–79** | 260 | 101 | **38.8%** (`38.85%`) | 38.8% | Exact |
| **Age 80+** | 287 | 111 | **38.7%** (`38.68%`) | 38.7% | Exact |
| **Underweight** | 247 | 104 | **42.1%** (`42.11%`) | 42.1% | Exact |
| **Normal** | 483 | 178 | **36.9%** (`36.85%`) | 36.9% | Exact |
| **Overweight** | 386 | 156 | **40.4%** (`40.41%`) | 40.6% | −0.2 pp* |
| **Obese** | 763 | 314 | **41.2%** (`41.15%`) | 41.1% | +0.1 pp* |
| **No education** (`0`) | 163 | 60 | **36.8%** (`36.81%`) | 36.8% | Exact |
| **High School** (`1`) | 615 | 252 | **41.0%** (`40.98%`) | 41.0% | Exact |
| **Bachelor's** (`2`) | 725 | 296 | **40.8%** (`40.83%`) | 40.8% | Exact |
| **Higher** (`3`) | 376 | 144 | **38.3%** (`38.30%`) | 38.3% | Exact |
| **Low SES** (`0`) | 557 | 210 | **37.7%** (`37.70%`) | 37.7% | Exact |
| **Middle SES** (`1`) | 780 | 320 | **41.0%** (`41.03%`) | 41.0% | Exact |
| **High SES** (`2`) | 542 | 222 | **41.0%** (`40.96%`) | 41.0% | Exact |

> **\*Note on Overweight / Obese (`−0.2 pp` / `+0.1 pp`):** In `02_data_cleaning.ipynb`, `BMI` was rounded to 2 decimal places and binned with `bins=[0, 18.49, 24.99, 29.99, 100]` (`pd.cut` right-inclusive), placing boundary values around `BMI = 29.995–30.00` into `Obese` rather than `Overweight`. Per project rules, the cleaned dataset was **not** altered to force exact expected numbers.

---

## 3. Chart Explanations & Main Findings

1. **Diabetes Rate by Age Group (`20–29` to `80+`):** Rates remain remarkably flat across all seven age decades, peaking modestly at `42.1%` (`40–49`) and dipping slightly to `38.7%` (`80+`). Age alone does not strongly separate diagnosed vs. non-diagnosed patients in this dataset.
2. **Diabetes Rate by Gender (`Female` vs. `Male`):** Female patients (`40.6%`, `372/916`) and Male patients (`39.5%`, `380/963`) exhibit nearly identical diagnosis rates (`+1.1 pp` difference).
3. **Diabetes Rate by BMI Level (`Underweight` → `Obese`):** Normal BMI shows the lowest rate (`36.9%`), while Underweight (`42.1%`), Obese (`41.2%`), and Overweight (`40.4%`) cluster tightly around `40%–42%`.
4. **Diabetes Rate by Education Level (`No education` → `Higher`):** High School (`41.0%`) and Bachelor's (`40.8%`) are slightly above the overall mean, while No education (`36.8%`) and Higher (`38.3%`) are slightly below—a narrow `4.2 pp` spread.
5. **Diabetes Rate by Socioeconomic Status (`Low` → `High`):** Middle (`41.0%`) and High (`41.0%`) socioeconomic groups share virtually identical rates, only `3.3 pp` higher than Low (`37.7%`).

**Overall Presentation Takeaway:** Across all `1,879` patients (`752` diagnosed, `40.0%`), demographic and socioeconomic subgroups show only modest rate variation (`36.8%` to `42.1%`). These observational patterns do not imply causation and motivate the deeper investigation of clinical biomarkers, lifestyle behaviors, symptoms, and high-risk profiles on Pages 2–5.

---

## 4. Opening, Saving `.pbix`, Team Integration & Slicer Syncing

### Open & Save `.pbix` in Power BI Desktop
1. Double-click **`report/Diabetes Analysis.pbip`** to open the updated project in **Power BI Desktop**.
2. Inspect the **`Overview`** tab (Page 1 of 5), test the three dropdown slicers (`Gender`, `Age Group`, `Diagnosis Status`), verify all 4 KPI cards and 5 charts respond cleanly, then clear all slicers so the default full-cohort view (`1,879` / `752` / `40.0%` / `55.0`) is restored.
3. Click **`File → Save as → Power BI files (*.pbix)`** to export a fresh standalone `.pbix` file (and/or click **`Publish`** to your team workspace when your team is ready).

### How to Sync the 3 Overview Slicers Across Pages 1–5 (Final Team Integration)
The three Overview slicers already have clean `syncGroup` names pre-configured (`sync_p1_gender`, `sync_p1_age_group`, `sync_p1_diagnosis_status`). During final five-page integration:
1. Open the **`Overview`** page in Power BI Desktop.
2. Go to **`View → Sync slicers`** on the ribbon to open the **Sync slicers** pane.
3. Click the **`Gender`** slicer (`P2_Gender`) → check the **Sync** (refresh icon) column for Pages `2, 3, 4, 5` (leave the **Visible** eye icon unchecked on Pages 2–5 unless teammates want the same slicer box shown on their pages).
4. Repeat Step 3 for the **`Age Group`** slicer (`P1_Age_Decade`) and **`Diagnosis Status`** slicer (`P1_Diagnosis_Status`).
5. Test selecting a filter on `Overview`, navigate via the left **Navigation** buttons to Pages 2–5, and confirm every page filters consistently without breaking denominators.
