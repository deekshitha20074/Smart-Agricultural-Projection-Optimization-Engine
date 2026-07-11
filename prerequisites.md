# 📋 OptiCrop - Project Prerequisites

Before setting up and running the **OptiCrop** application, ensure that your system meets the requirements listed below.

---

## 💻 System Requirements

- **Operating System:** Windows 10/11, macOS (Big Sur or later), or Linux (Ubuntu 20.04+, Debian, etc.)
- **Python Version:** Python `3.9` to `3.14` (Note: Python `3.14.2` is verified and running successfully in this environment)
- **Package Manager:** `pip` (Python package installer)

---

## 🛠️ Software & Development Tools

- **Code Editor:** Visual Studio Code (recommended), PyCharm, or any text editor of your choice.
- **Web Browser:** Google Chrome, Mozilla Firefox, Microsoft Edge, or Safari (for testing the web interface).
- **Git:** Version control client (optional, for cloning the repository).
- **Jupyter Notebook or JupyterLab:** Required if you plan to run or modify the model training files in the `notebook/` directory.

---

## 📦 Python Dependencies

The application relies on several Python libraries for web serving, data manipulation, machine learning prediction, and visualization.

These libraries are listed in [requirements.txt](file:///c:/Users/sabya/Downloads/OptiCrop-main/OptiCrop-main/requirements.txt):

| Library Name | Version | Purpose |
| :--- | :--- | :--- |
| **Flask** | `3.1.3` | Lightweight web framework used for routing, API endpoint creation, and rendering pages. |
| **NumPy** | `2.5.0` | Library for scientific computing; handles the input feature arrays for the machine learning model. |
| **Pandas** | `3.0.4` | Data manipulation library; used in model training notebooks to load and clean CSV datasets. |
| **Scikit-learn** | `1.9.0` | Machine learning library; contains the prediction model pipeline (e.g., Random Forest or Naive Bayes). |
| **Matplotlib** | `3.11.0` | Core plotting library used during exploratory data analysis (EDA) inside Jupyter notebooks. |
| **Seaborn** | `0.13.2` | High-level data visualization library based on matplotlib; used for heatmaps and distribution plots. |
| **Joblib** | `1.5.3` | Lightweight pipelining tool; works in tandem with pickle/scikit-learn for loading serialized models. |

---

## 📁 Required Project Files & Structure

For the application to start and function correctly, the following assets must be present in the root folder:

1. **Trained Model File (`model.pkl`):** The serialized scikit-learn model. Without this file, the application will fail on startup as it attempts to load the model on line 8 of `app.py`.
2. **Templates Directory (`templates/`):** Must contain the HTML files:
   - `home.html` (Landing/Home page)
   - `about.html` (About the project)
   - `findyourcrop.html` (Prediction input form)
3. **Static Assets Directory (`static/`):** Must contain styling and javascript resources:
   - `static/css/` (Cascading style sheets)
   - `static/js/` (Client-side interactive scripts)
   - `static/images/` (Visual assets and icons)
