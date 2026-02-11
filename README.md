# SAS-Viya-CHD-Risk-Prediction

## Overview
End-to-end CHD risk prediction pipeline built in **SAS Viya** using the **HEART (Framingham) dataset**.
Scope covers **EDA → preprocessing → feature/variable handling → multi-model training → model comparison → champion selection**.

## Key Ideas
- **Clinical interpretability + performance**: benchmark interpretable baselines vs non-linear/ensemble models
- **Reproducible pipeline**: consistent preprocessing and partitioning for fair comparison
- **Healthcare framing**: focus on early identification of high-risk individuals for proactive intervention

## Dataset
- Source: SAS Viya **HELPDATA.HEART** (Framingham-based)
- Target: binary outcome (e.g., Alive vs Dead / CHD outcome framing)
- Size: 5,209 records, 17 variables (demographic, lifestyle, clinical)

## Method
### Pipeline (SAS Viya Model Studio)
1) Data exploration & visualisation  
2) Preprocessing (missing values, transformations, recoding)  
3) Variable management (selection / clustering / anomaly checks)  
4) Train/Validate/Test split: **70/10/20**  
5) Models benchmarked:
   - Logistic Regression (LR)
   - Decision Tree (DT)
   - Random Forest (RF)
   - Gradient Boosting (GB)
   - Neural Network (NN)
   - Support Vector Machine (SVM)

### Evaluation Metrics
Accuracy, F1 Score, KS, Gini (AUC), ASE (test partition used for final comparison)

## Results (Champion Model)
**Champion: Logistic Regression**
- Accuracy: 0.7188
- F1 Score: 0.6078
- Gini (AUC-based): 0.5461

Chosen for strong balance of performance + interpretability for clinical stakeholder use.

## Files
- `docs/assessment-1-data-exploration.pdf` — EDA + preprocessing decisions
- `docs/assessment-2-modelling.pdf` — modelling, tuning, comparison, champion selection

## Notes
- This repo focuses on **documentation + results** from the SAS Viya pipeline.
- If needed, screenshots of pipeline nodes, ROC curves, and model comparison charts can be added under `assets/` and referenced here.
