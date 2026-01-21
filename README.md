# Purchase Value Prediction

This repository contains a machine learning notebook that predicts **session-level purchase value** from raw clickstream and engagement logs.

The project focuses on building an **end-to-end regression pipeline**, including preprocessing, feature engineering, model selection, and tuning.

---

## Problem Statement
Given user session data with interaction logs, predict the **purchase value** associated with each session.  
The target variable is highly skewed, with a large number of zero-value sessions.

---

## Approach
- Data cleaning and missing value imputation
- Feature engineering on engagement and time-based behavior
- Removal of low-importance features
- Model training using **Random Forest Regressor**
- Hyperparameter tuning for performance optimization

---

## Model & Performance
- Model: Random Forest Regressor  
- Metric: R² Score  
- Best validation performance: **R² ≈ 0.56**

---

## Tools & Libraries
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib / Seaborn  

---

## Repository Contents
.
├── PV project.ipynb
└── README.md

yaml
Copy code

---

## Notes
- The original Kaggle notebook is private; this repository hosts the exported notebook for review.
- Dataset files are not included.
- The project emphasizes **feature engineering and classical ML**, not deep learning.

---

## License
For educational and portfolio use.
