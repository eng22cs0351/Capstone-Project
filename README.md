# Perovskite Solar Cell Stability Prediction

Predict the stability of Perovskite Solar Cells using ML models — Random Forest, XGBoost, KRR, ANN, and Hybrid.

## Before You Start

Install **Python 3.11** from https://www.python.org/downloads/
> ⚠️ Do NOT use Python 3.12 or higher — it won't work.

During installation on Windows, check **"Add Python to PATH"**.

## Step 1 — Get the Project

**Option A — Download ZIP**
1. Click the green **Code** button on this page
2. Click **Download ZIP**
3. Extract it anywhere on your computer

**Option B — Git**
```bash
git clone https://github.com/USERNAME/Major-Project.git
cd Major-Project
```


## Step 2 — Open Terminal Inside the Folder

### Windows
Open the project folder → click the address bar → type `powershell` → press Enter

### Mac / Linux
Right-click the folder → Open Terminal


## Step 3 — Create & Activate Virtual Environment

### Windows
```powershell
python -m venv venv311
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\venv311\Scripts\Activate.ps1
```

### Mac / Linux
```bash
python3.11 -m venv venv311
source venv311/bin/activate
```

You will see `(venv311)` appear in your terminal — that means it worked.


## Step 4 — Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

> Takes about 3–5 minutes. Let it finish fully.


## Step 5 — Train the Models

Run these commands **one by one** in order:

```bash
python training/create_preprocessing.py
python training/create_krr_preprocessing.py
python training/train_random_forest.py
python training/train_xgboost.py
python training/train_krr.py
python training/train_ann.py
python training/train_hybrid.py
```

> `train_ann.py` takes 5–10 minutes — let it finish.
> All files will be saved automatically into the `models/` folder.


## Step 6 — Run the App

```bash
streamlit run app.py
```

Your browser will open automatically at **http://localhost:8501** 🎉



## Troubleshooting

| Problem | Fix |
|---------|-----|
| `python not found` | Reinstall Python 3.11 and check "Add to PATH" |
| `venv311 not activating` | Run the `Set-ExecutionPolicy` line first (Step 3) |
| `pip install` fails | Make sure you're using Python 3.11 — check with `python --version` |
| `ModuleNotFoundError: utils` | Open terminal **inside** the project folder, not somewhere else |
| `FileNotFoundError: models/...` | Re-run Step 5 — all 7 scripts must complete successfully |
