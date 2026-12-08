# Diabetes Analysis

Data cleaning, exploratory data analysis (EDA), and visualization project on diabetes data.

## Project Structure

```text
Diabetes-Analysis/
├── data/
│   ├── raw/                     # Original immutable dataset (diabetes_data.csv)
│   └── processed/               # Cleaned dataset ready for analysis & visualization
├── notebooks/
│   ├── 01 eda.ipynb             # Initial exploratory data analysis
│   ├── 02 data_cleaning.ipynb   # Data cleaning & preprocessing
│   └── PowerBI Chart/           # Power BI charts / assets
├── report/                      # Reports & exported figures
└── requirements.txt             # Python dependencies
```

## Setup

### 1. Clone the repository
```bash
git clone https://github.com/vannaksokpanha/Diabetes-Analysis.git
cd Diabetes-Analysis
```

### 2. Create and activate a virtual environment

**Linux / macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies
With `.venv` activated, run:
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Select the Jupyter Kernel
- **VS Code:** Open any `.ipynb` file in `notebooks/`, click **Select Kernel** (top right) → **Python Environments** → select `.venv`.
- **Jupyter Notebook / Lab (optional):** Register the environment as a kernel:
  ```bash
  python -m ipykernel install --user --name=diabetes-env --display-name="Python (Diabetes)"
  ```

## Updating Dependencies

If you install additional packages while working, add them to `requirements.txt` (or run `pip freeze > requirements.txt` to lock exact versions) so others stay in sync.
