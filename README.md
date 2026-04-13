# ML Leakage Pipeline

## Project Overview
This project shows what is **data leakage** in machine learning and how to fix it.  
It also tests decision tree models with different depths.

---

## Task 1: Data Leakage
- Data was scaled before splitting.
- This is wrong because test data affects training.
- Result is not accurate.

---

## Task 2: Correct Method
- Used Pipeline with scaling and model.
- Used cross-validation.
- This gives correct and reliable results.

---

## Task 3: Decision Tree
- Depth = 1 → Too simple (underfitting)
- Depth = 20 → Too complex (overfitting)
- Depth = 5 → Best result

---

## Tools Used
- Python
- Scikit-learn
