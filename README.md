# Week 4 – Compare, Cross-Validate and Tune Models

**Dataset:** Loan Prediction (Kaggle), 614 rows, target `Loan_Status` (1 = approved, 0 = rejected). File: `loan_prediction.csv`.

## Summary
- Compared KNN, Decision Tree, Random Forest and Gradient Boosting with 5-fold CV on the training set only.
- Tuned KNN (K), Decision Tree (max_depth), Random Forest (GridSearchCV, 45 trainings) and Gradient Boosting (learning_rate, n_estimators).
- Checked overfitting (train vs CV) and tested the final model once on the 20% test set.

## Final model
**Random Forest** (`max_depth=3`, `n_estimators=200`): CV score 0.798, test accuracy **0.854**.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook week4_model_tuning.ipynb
```
Use **Kernel > Restart & Run All**. Keep `loan_prediction.csv` in the same folder.
