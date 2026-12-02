<div align="center">

# Turkey SDG-8 Economic & Environmental ML Analysis

### Machine Learning Analysis of OECD Employment, Carbon Emissions & GDP Indicators (2010–2030)

🇬🇧 **English** | [🇹🇷 Türkçe](README.tr.md)

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Linear_Regression-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](turkey_sdg8_ml_analysis.ipynb)
[![Open In Colab](https://img.shields.io/badge/Colab-Open_Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/MEmretoprak/turkey-sdg8-economic-ml-analysis/blob/main/turkey_sdg8_ml_analysis.ipynb)

</div>

---

## Overview

This data science and machine learning project investigates the relationship between **GDP per capita (`GSYİH`)**, **Employment Rate (`İstihdam Oranı`)**, and **Carbon Emissions (`Karbon Emisyonu`)** in **Turkey (2010–2023)** using official **OECD** datasets, aligned with **UN Sustainable Development Goal 8 (SDG 8 — Decent Work and Economic Growth)**.

The workflow covers multi-source OECD CSV ingestion and annual aggregation, exploratory time-series and correlation visualization, **Multiple Linear Regression (`scikit-learn`)** modeling, residual evaluation, and a **2024–2030** trend-extrapolated forecast.

---

## Pipeline Summary

```mermaid
flowchart LR
    Data["OECD CSV Datasets (GDP, Employment, CO2)"] --> Merge["Annual Merge & Cleaning (2010–2023)"]
    Merge --> EDA["Time-Series & Correlation Heatmap (Matplotlib / Seaborn)"]
    EDA --> Model["Multiple Linear Regression (scikit-learn)"]
    Model --> Eval["Evaluation (R2, RMSE, MAE, Actual vs Predicted)"]
    Model --> Forecast["2024–2030 Trend Extrapolation"]
```

---

## Key Findings & Model Results

- **Dataset Span:** 14 annual observations (`2010–2023`), merged from three OECD indicator series (quarterly employment averaged annually).
- **Correlations:**
  - `GDP` ↔ `Employment Rate`: **0.830**
  - `GDP` ↔ `Carbon Emissions`: **0.891**
  - `Employment Rate` ↔ `Carbon Emissions`: **0.807**
- **Multiple Linear Regression Performance (`GDP ~ Employment + Carbon`):**
  - **R² Score:** `0.8288`
  - **RMSE:** `2,767.96 USD`
  - **MAE:** `2,358.45 USD`
- **2030 Trend Projection:** Estimated GDP per capita of **\$44,727** under baseline linear indicator continuation.

---

## Tech Stack

| Component | Libraries / Tools |
| :--- | :--- |
| **Data Manipulation** | `pandas`, `numpy` |
| **Visualization** | `matplotlib`, `seaborn` |
| **Machine Learning** | `scikit-learn` (`LinearRegression`, `r2_score`, `mean_squared_error`, `mean_absolute_error`) |
| **Environment** | Jupyter Notebook / Google Colab |

---

## Running the Notebook

1. Open [turkey_sdg8_ml_analysis.ipynb](turkey_sdg8_ml_analysis.ipynb) locally in Jupyter or directly in Google Colab using the badge above.
2. Provide the three OECD CSV indicator files (GDP expenditure per capita, LFS employment rate ages 15–64, and GHG emissions per capita) and update the file paths in the data-loading cell.
3. Run all cells to reproduce the charts, correlation heatmap, regression metrics, and 2024–2030 projections.
