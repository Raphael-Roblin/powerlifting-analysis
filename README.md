# OpenPowerlifting Data Analysis & Performance Prediction

Exploratory Data Analysis (EDA) and Machine Learning project built on the **OpenPowerlifting** dataset to analyze strength determinants and predict an athlete's total lifted weight (`TotalKg`).

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, scikit-learn
- **Tools:** Jupyter Notebook, Git / GitHub

## Key EDA Findings
- **Data Cleaning:** Processed **1,423,354** raw entries down to **466,999** clean, valid athlete records (removed duplicates, missing core metrics, and physiological/lifting outliers; optimized categorical dtypes).
- **Bodyweight vs. Strength (Pearson $r$):**
  - **Men:** Bench Press ($r = 0.57$) | Squat ($r = 0.54$)
  - **Women:** Bench Press ($r = 0.32$) | Squat ($r = 0.34$)
- **Takeaway:** Bodyweight alone leaves a significant share of strength variance unexplained—particularly among female lifters—justifying a multivariate predictive model incorporating sex, age, and equipment.

## Project Roadmap
- [x] **Week 1:** Data Cleaning, Outlier Filtering & Type Optimization
- [x] **Week 2:** Exploratory Data Analysis (Distributions & Sex-Stratified Correlations)
- [ ] **Week 3:** Feature Engineering, Train/Test Split & Multivariate Linear Regression *(In Progress)*

## Dataset
Due to GitHub's 100 MB file size limit, `openpowerlifting.csv` is excluded from this repository. It can be downloaded directly from [OpenPowerlifting](https://www.openpowerlifting.org/).
