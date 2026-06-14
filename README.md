# Machine Learning — Homework 1

**Course:** Machine Learning, University of Luxembourg  
**Group 5:** Parsa Akbari Chianeh · Tosin Bamidele Adewale · Zahra Tanha

---

## Overview

This assignment covers the three fundamental pillars of machine learning through hands-on implementation in Python:

- **Part A** — Supervised Learning: Regression
- **Part B** — Supervised Learning: Classification
- **Part C** — Unsupervised Learning: Clustering

---

## Part A — Regression

### A.I. Linear Regression
- **Data:** 20 data points assigned to Group 5 (rows 82–101 of the dataset), representing temperature vs. energy output
- **Preprocessing:** Z-score normalization
- **Methods:**
  - Least Squares (closed-form solution): `θ = (XᵀX)⁻¹Xᵀy`
  - Gradient Descent (manual implementation, α=0.1, 500 iterations)
- **Cost function:** MSE — `J(θ) = (1/2m) Σ(hθ(xᵢ) − yᵢ)²`

### A.II. Polynomial Regression
- Degree-2 polynomial fit using gradient descent (α=0.001, 10,000 iterations)
- Custom cost function: quartic `(1/4n) Σ(y − h)⁴`
- Visualization of model fit every 2,000 iterations

---

## Part B — Classification

### Datasets
- **Dataset 1:** 80 synthetic points (2 classes × 40), 2 continuous features (`make_blobs`)
- **Dataset 2:** Dataset 1 + 4 outliers per class (8 total)
- **Split:** 80% train / 20% test

### Models compared (sklearn)
| Model | Dataset 1 Test Acc | Dataset 2 Test Acc |
|-------|-------------------|-------------------|
| k-NN | 100% | 100% |
| Naive Bayes | 100% | 88.9% |
| Decision Tree | 100% | 100% |
| Random Forest | 93.75% | 100% |
| **XGBoost** *(bonus)* | — | — |

Decision boundaries visualized for all models on both datasets.

---

## Part C — Unsupervised Learning (Clustering)

- **Dataset:** 200-point synthetic dataset with 3 clusters + 20 random outliers
- **Models:**
  - **DBSCAN** (ε=0.8, min_samples=5) — density-based, automatic outlier detection
  - **GMM** (3 components, full covariance) — probabilistic soft clustering
- **Evaluation:** Silhouette score, outlier rate

---

## Files

| File | Description |
|------|-------------|
| `Machine_Learning_HW1_Code_Group5.ipynb` | Full implementation (Parts A, B, C) |
| `Machine_Learning_HW1_Report_Group5.pdf` | Written report with analysis |
| `Assignment1.pdf` | Original assignment specification |
| `Data_Exercise_A.xlsx` | Dataset for Part A (linear regression) |

---

## Requirements

```bash
pip install numpy pandas matplotlib scikit-learn xgboost
```

Run cells top-to-bottom in Jupyter. Restart the kernel before re-running to avoid stale variable state.
