# 🚀 How to Run the Earthquake Prediction App

## Quick Start (3 Steps)

### Step 1: Open PowerShell/Terminal
Navigate to the project folder:
```powershell
cd "C:\Users\prema\OneDrive\Desktop\earth\team 2\EarthQuakePrediction"
```

### Step 2: Install Dependencies (First Time Only)
```powershell
pip install -r requirements.txt
```
**Note**: This takes 5-15 minutes. Only needed once!

### Step 3: Run the Application
```powershell
python app.py
```

You should see:
```
 * Running on http://127.0.0.1:5000
 * Debug mode: on
```

### Step 4: Open in Browser
Open your web browser and go to:
```
http://localhost:5000
```
or
```
http://127.0.0.1:5000
```

---

## Using Virtual Environment (Recommended)

If you want to keep dependencies isolated:

```powershell
# Create virtual environment (first time only)
python -m venv venv

# Activate it
.\venv\Scripts\Activate.ps1

# Install packages
pip install -r requirements.txt

# Run the app
python app.py
```

---

## Troubleshooting

### ❌ "Python is not recognized"
- Install Python from [python.org](https://www.python.org/downloads/)
- Make sure to check "Add Python to PATH" during installation

### ❌ "Module not found" errors
- Run: `pip install -r requirements.txt`
- Make sure you're in the correct directory

### ❌ "Model file not found"
- Check that all files exist in the `models/` folder:
  - `random_forest_model.pkl`
  - `svm_model.pkl`
  - `xgboost_model.pkl`
  - `lstm_model.h5`
  - `transformer_model.h5`

### ❌ PowerShell execution policy error
Run this command:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

## Stop the Application

Press `Ctrl + C` in the terminal to stop the server.

