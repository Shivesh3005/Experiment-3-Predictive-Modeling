# Experiment 3: Predictive Modeling for Student Performance

## Dataset
- **File:** `StudentPerformanceFactors.csv` (`6,607` rows × `20` columns)
- **Target:** Binary classification (`1` if `Exam_Score >= median (67.0)`, else `0`) using an `80:20` stratified train-test split (`5,285` train, `1,322` test).

## Workflow & Models
1. Feature preprocessing via `ColumnTransformer` (`SimpleImputer` + `StandardScaler` for numerical features; `SimpleImputer` + `OneHotEncoder` for categorical features)
2. **Logistic Regression:** Accuracy `0.9773`, F1-Score `0.9799`
3. **Decision Tree (`max_depth=5`):** Accuracy `0.8268`, F1-Score `0.8492`
4. Feature importance analysis and top-10 feature visualization (highlighting `Attendance`, `Hours_Studied`, and `Previous_Scores`)

## How to Run
1. Open the `.ipynb` notebook in **Google Colab**.
2. Upload `StudentPerformanceFactors.csv` to the Colab working directory.
3. Run all cells sequentially (`Runtime > Run all`).
