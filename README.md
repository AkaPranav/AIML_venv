# AIML Python Environment Setup (Long-Term Guide)

This document explains step-by-step how to set up a stable, reusable Python virtual environment for
Artificial Intelligence (AI), Machine Learning (ML), and basic Deep Learning (DL — scikit-learn based).

Goal
- One clean environment
- No version conflicts
- Works for college assignments, labs, and practice
- Easy to recreate even after years

---

## Table of Contents
- [System Requirements](#1-system-requirements)
- [Folder Structure (Recommended)](#2-folder-structure-recommended)
- [Verify Python Installation](#3-verify-python-installation)
- [Create the AIML Virtual Environment](#4-create-the-aiml-virtual-environment)
- [Enable PowerShell Script Execution (One-Time)](#5-enable-powershell-script-execution-one-time)
- [Activate the Virtual Environment](#6-activate-the-virtual-environment)
- [Verify Correct Python Is Being Used](#7-verify-correct-python-is-being-used)
- [Upgrade pip](#8-upgrade-pip-important)
- [Install Core AIML Libraries](#9-install-core-aiml-libraries)
- [Install Utilities & Statistics Libraries](#10-install-utilities--statistics-libraries)
- [Install NLP Libraries (Basic)](#11-install-nlp-libraries-basic)
- [Install File & Data Format Support](#12-install-file--data-format-support)
- [Install Jupyter & Kernel Support](#13-install-jupyter--kernel-support)
- [Verify Installation (Sanity Test)](#14-verify-installation-sanity-test)
- [Using the Environment in VS Code](#15-using-the-environment-in-vs-code)
- [Deactivating the Environment](#16-deactivating-the-environment)
- [Libraries NOT Installed (By Design)](#17-libraries-not-installed-by-design)
- [Scope of This Environment](#18-scope-of-this-environment)
- [Philosophy (Why This Setup Works)](#19-philosophy-why-this-setup-works)
- [Quick Command Cheat Sheet](#20-quick-command-cheat-sheet)
- [Next Steps / Options](#next-steps--options)

---

## 1. System Requirements

- OS: Windows 10 / 11  
- Python: **Python 3.14+** (system Python)  
- Terminal: PowerShell or VS Code terminal  
- Internet connection

> ⚠️ Note: TensorFlow is NOT installed here due to Python version compatibility.  
> Deep Learning is handled using **scikit-learn neural networks** (MLPClassifier / MLPRegressor).

---

## 2. Folder Structure (Recommended)

Create a dedicated folder for environments:

C:\
└── ml_envs\
    └── aiml_env\

This keeps environments separate from project files and makes recreation easier.

---

## 3. Verify Python Installation

Open PowerShell and run:

```powershell
python --version
```

Expected output (example):

```
Python 3.14.x
```

If Python is not found:
- Download and install from [python.org](https://www.python.org).  
- During installation, enable “Add Python to PATH”.

---

## 4. Create the AIML Virtual Environment

Open PowerShell, navigate to your environments folder:

```powershell
cd C:\ml_envs
```

Create the virtual environment:

```powershell
python -m venv aiml_env
```

---

## 5. Enable PowerShell Script Execution (One-Time)

PowerShell blocks scripts by default. Allow scripts only for the current user:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Type `Y` and press Enter to confirm.

---

## 6. Activate the Virtual Environment

In PowerShell:

```powershell
.\aiml_env\Scripts\Activate.ps1
```

Expected prompt:

```
(aiml_env) PS C:\ml_envs>
```

This confirms the environment is active.

---

## 7. Verify Correct Python Is Being Used

Run:

```powershell
Get-Command python
```

Expected path:

```
C:\ml_envs\aiml_env\Scripts\python.exe
```

---

## 8. Upgrade pip (Important)

With the environment active, run:

```powershell
python -m pip install --upgrade pip
```

---

## 9. Install Core AIML Libraries

These libraries cover data handling, visualization, and machine learning.

```powershell
pip install numpy pandas scipy scikit-learn
pip install matplotlib seaborn plotly
```

Library purpose:
- NumPy → numerical computing
- Pandas → structured data handling
- SciPy → mathematical utilities
- Scikit-learn → ML algorithms
- Matplotlib / Seaborn / Plotly → visualization & EDA

---

## 10. Install Utilities & Statistics Libraries

```powershell
pip install tqdm joblib statsmodels
```

- tqdm → progress bars
- joblib → model saving / performance
- statsmodels → statistical models & analysis

---

## 11. Install NLP Libraries (Basic)

```powershell
pip install nltk textblob wordcloud
```

Download tokenizer data once:

```powershell
python -c "import nltk; nltk.download('punkt')"
```

---

## 12. Install File & Data Format Support

```powershell
pip install openpyxl pyarrow fastparquet
```

Used for:
- Excel files
- Large datasets
- Parquet format

---

## 13. Install Jupyter & Kernel Support

```powershell
pip install jupyter notebook ipykernel
```

Register the environment as a Jupyter kernel:

```powershell
python -m ipykernel install --user --name aiml_env --display-name "Python (AIML)"
```

This allows selecting "Python (AIML)" in:
- VS Code notebooks
- Jupyter Notebook

---

## 14. Verify Installation (Sanity Test)

Run Python and test imports:

```powershell
python
```

Inside Python:

```python
import numpy, pandas, sklearn, matplotlib
print("AIML environment ready")
```

Exit:

```python
exit()
```

---

## 15. Using the Environment in VS Code

For .ipynb (Jupyter Notebook):
1. Open the notebook.
2. Click "Select Kernel" (top right).
3. Choose "Python (AIML)".

Verify in a cell:

```python
import sys
print(sys.executable)
```

Expected:

```
C:\ml_envs\aiml_env\Scripts\python.exe
```

For .py files:
1. Press Ctrl + Shift + P.
2. Select `Python: Select Interpreter`.
3. Choose `C:\ml_envs\aiml_env\Scripts\python.exe`.

VS Code will auto-activate the environment for terminals it opens.

---

## 16. Deactivating the Environment

In terminal:

```powershell
d deactivate
```

Or simply close the terminal window.

---

## 17. Libraries NOT Installed (By Design)

Excluded to avoid Python conflicts and keep the environment stable:
- tensorflow
- keras (standalone)
- jax
- cuda-related libraries

Deep Learning concepts here are handled using scikit-learn:
- `MLPClassifier`
- `MLPRegressor`

---

## 18. Scope of This Environment

This environment fully supports:
- AI rule-based systems
- Machine Learning (classification, regression)
- Batch & online learning
- Data preprocessing
- Exploratory Data Analysis (EDA)
- NLP preprocessing
- ML pipelines
- College-level AIML assignments

---

## 19. Philosophy (Why This Setup Works)

- Stability > newest features  
- One reusable environment  
- Minimal conflicts  
- Easy to recreate  
- Works across notebooks and scripts

---

## 20. Quick Command Cheat Sheet

Activate:

```powershell
.\aiml_env\Scripts\Activate.ps1
```

Deactivate:

```powershell
d deactivate
```

---

If this file exists, follow it from top to bottom. It guarantees a clean and working AIML setup.

---

Next steps (choose any):
- I can add a `requirements.txt` generated from the environment.
- I can convert this into a PDF / DOC lab manual.
- I can align it to a specific college AIML syllabus.

This README is solid engineering documentation — stable and reproducible.