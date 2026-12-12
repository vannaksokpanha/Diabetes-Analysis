# Diabetes Analysis

Data cleaning, exploratory data analysis (EDA), and visualization project on diabetes data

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
