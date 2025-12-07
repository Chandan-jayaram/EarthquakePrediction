# Earthquake Prediction Project - Setup Guide

## 📋 Requirements and Software Needed

### 1. **Python (Required)**
   - **Version**: Python 3.8 or higher (Python 3.9-3.11 recommended)
   - **How to Check**: Open Command Prompt/PowerShell and type:
     ```
     python --version
     ```
   - **Download**: If not installed, download from [python.org](https://www.python.org/downloads/)
   - **⚠️ IMPORTANT**: During installation, check "Add Python to PATH"

### 2. **pip (Python Package Manager)**
   - Usually comes with Python installation
   - **How to Check**: 
     ```
     pip --version
     ```
   - If not available, install Python again with "Add to PATH" option

### 3. **Virtual Environment (Recommended)**
   - Creates an isolated environment for this project
   - Prevents conflicts with other Python projects

---

## 🚀 Installation Steps

### Step 1: Navigate to Project Directory
Open Command Prompt or PowerShell and navigate to the project folder:
```powershell
cd "C:\Users\prema\OneDrive\Desktop\earth\team 2\EarthQuakePrediction"
```

### Step 2: Create Virtual Environment (Recommended)
```powershell
python -m venv venv
```

### Step 3: Activate Virtual Environment
**For PowerShell:**
```powershell
.\venv\Scripts\Activate.ps1
```

**For Command Prompt (cmd):**
```cmd
venv\Scripts\activate.bat
```

**Note**: If you get an execution policy error in PowerShell, run:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Step 4: Install Required Packages
```powershell
pip install -r requirements.txt
```

**Expected Installation Time**: 5-15 minutes (TensorFlow is large ~500MB)

---

## ✅ Verification

After installation, verify everything works:
```powershell
python -c "import flask; import tensorflow; import sklearn; print('All packages installed successfully!')"
```

---

## 🏃 Running the Application

1. **Make sure you're in the project directory:**
   ```powershell
   cd "C:\Users\prema\OneDrive\Desktop\earth\team 2\EarthQuakePrediction"
   ```

2. **Activate virtual environment** (if using one):
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

3. **Run the Flask application:**
   ```powershell
   python app.py
   ```

4. **Open your web browser** and go to:
   ```
   http://127.0.0.1:5000
   or
   http://localhost:5000
   ```

---

## 📦 Package Details

The project requires the following packages:
- **Flask** - Web framework for the application
- **TensorFlow & Keras** - Deep learning models (LSTM, Transformer)
- **scikit-learn** - Machine learning models (Random Forest, SVM)
- **XGBoost** - Gradient boosting model
- **NumPy & Pandas** - Data processing
- **Matplotlib & Seaborn** - Data visualization
- **joblib** - Model serialization
- **imbalanced-learn** - Handling imbalanced datasets

**Total Size**: ~1-2 GB (mainly TensorFlow)

---

## ⚠️ Common Issues & Solutions

### Issue 1: "Python is not recognized"
- **Solution**: Reinstall Python and check "Add Python to PATH" during installation

### Issue 2: "pip is not recognized"
- **Solution**: Install Python with PATH option, or use `python -m pip` instead of `pip`

### Issue 3: TensorFlow installation fails
- **Solution**: Make sure you have Python 3.8-3.11. For older systems, you might need TensorFlow 2.10 or earlier

### Issue 4: "Execution Policy" error in PowerShell
- **Solution**: Run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

### Issue 5: Models not found
- **Solution**: Make sure all model files exist in the `models/` folder:
  - `random_forest_model.pkl`
  - `svm_model.pkl`
  - `xgboost_model.pkl`
  - `lstm_model.h5`
  - `transformer_model.h5`

---

## 📝 What You Need to Do

1. ✅ **Install Python 3.8+** (if not already installed)
2. ✅ **Run the installation commands** (Step 1-4 above)
3. ✅ **Verify installation** works
4. ✅ **Run the application** and test it

---

## 🆘 Need Help?

If you encounter any issues:
1. Check that Python version is 3.8 or higher
2. Make sure you're in the correct directory
3. Verify all model files exist in the `models/` folder
4. Check error messages carefully - they usually indicate what's missing

---

**Last Updated**: Based on current project structure
**Project Path**: `C:\Users\prema\OneDrive\Desktop\earth\team 2\EarthQuakePrediction`


