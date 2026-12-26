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

## Machine Learning Modeling
A **Multivariate Linear Regression** model (`scikit-learn`) was trained to predict an athlete's `TotalKg` from `BodyweightKg`, `Age`, `Sex`, and `Equipment` (using One-Hot Encoding with `drop_first=True` and an 80/20 Train/Test split).

### Evaluation Metrics (Test Set)
- **$R^2$ Score:** `0.65` (explains 65% of the variance in `TotalKg`)
- **MAE:** `82.12 kg`
- **RMSE:** `106.20 kg`

### Key Feature Insights (Model Coefficients)
- **Bodyweight:** `+3.71 kg` on total lifted weight per additional kg of bodyweight.
- **Sex (`M` vs `F`):** `+166.88 kg` on average at equal bodyweight, age, and equipment.
- **Equipment (vs `Multi-ply` baseline):** clear mechanical assistance hierarchy — `Single-ply` (`-77.60 kg`), `Wraps` (`-121.86 kg`), and `Raw` (`-151.34 kg`).
- **Age:** `-0.41 kg/year` (linear approximation of a non-linear performance curve).

### Next Steps & Potential Improvements
- Test non-linear models (**Random Forest**, **XGBoost**) to better capture the non-linear effect of age and feature interactions.

## Project Roadmap
- [x] **Week 1:** Data Cleaning, Outlier Filtering & Type Optimization
- [x] **Week 2:** Exploratory Data Analysis (Distributions & Sex-Stratified Correlations)
- [x] **Week 3:** Feature Engineering, Train/Test Split & Multivariate Linear Regression

## Dataset
Due to GitHub's 100 MB file size limit, `openpowerlifting.csv` is excluded from this repository. It can be downloaded directly from [OpenPowerlifting](https://www.openpowerlifting.org/).
