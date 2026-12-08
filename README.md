# Water Quality Prediction and Analysis (Water Potability Test)

**VOIS AICTE Batch 2 (2026–2027) — Major Project**

- **Name:** Avinaba Banerjee  
- **College:** Alipurduar Government Engineering and Management College  
- **AICTE Student ID:** `STU68500990685e91750075792`

---

## Project Overview
This project builds an end-to-end machine learning workflow on the prescribed `water_potability.csv` dataset (3,276 samples across 9 physical/chemical water measurements) to classify drinking water potability (`0` = Non-Potable, `1` = Potable). It covers data inspection, leak-free preprocessing with Scikit-Learn Pipelines, exploratory visualizations, multi-model evaluation, feature importance analysis, sample prediction, and model serialization.

## Repository Structure
```
Water-Potability-Prediction/
├── Water_Potability_Prediction.ipynb          # Complete documented Jupyter Notebook with outputs
├── water_potability.csv                       # Prescribed dataset (3,276 rows, 10 columns)
├── water_potability_rf.pkl                    # Serialized Random Forest Scikit-Learn Pipeline
├── Water_Potability_Test_Avinaba_Banerjee.pptx # Final submission presentation (VOIS template)
├── requirements.txt                           # Python dependencies
├── README.md                                  # Project documentation
└── charts/                                    # Generated EDA & evaluation visualizations
    ├── missing_values.png
    ├── eda_class_corr.png
    ├── model_comparison.png
    └── rf_cm_feature_importance.png
```

## Dataset Summary
- **Total Samples:** 3,276 (0 duplicate rows)
- **Features (9):** `ph`, `Hardness`, `Solids`, `Chloramines`, `Sulfate`, `Conductivity`, `Organic_carbon`, `Trihalomethanes`, `Turbidity`
- **Missing Values:** `Sulfate` (781 / 23.84%), `ph` (491 / 14.99%), `Trihalomethanes` (162 / 4.95%)
- **Target Balance:** Non-Potable (`0`) = 1,998 (61.0%) | Potable (`1`) = 1,278 (39.0%)

## Model Comparison (20% Stratified Test Set, N = 656)

| Model | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| Logistic Regression | 61.0% | 0.000 | 0.000 | 0.000 |
| Decision Tree Classifier | 59.6% | 0.481 | 0.453 | 0.467 |
| **Random Forest (200 trees)** | **66.8%** | **0.648** | **0.324** | **0.432** |

- **Top Random Forest Predictors:** `ph` (12.93%), `Sulfate` (12.76%), and `Hardness` (12.31%).

![Model Comparison](charts/model_comparison.png)
![Random Forest Confusion Matrix & Feature Importance](charts/rf_cm_feature_importance.png)

## How to Run Locally
```bash
pip install -r requirements.txt
jupyter notebook Water_Potability_Prediction.ipynb
```

## Limitations & Disclaimer
Machine learning predictions on this dataset serve strictly as an **early screening and educational tool**—they cannot replace certified laboratory water testing. The dataset does not include microbiological contaminants (e.g., *E. coli*, viruses), pesticides, or heavy metals (e.g., lead, arsenic), and substantial missingness in `Sulfate` (23.8%) and `ph` (15.0%) limits predictive accuracy.
