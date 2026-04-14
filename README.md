# PCA and LDA From Scratch

An implementation of unsupervised and supervised dimensionality reduction techniques using only **NumPy**. This project demonstrates the mathematical derivation and application of PCA and LDA on the UCI Wine dataset.

## 🚀 Project Overview
This project compares how Principal Component Analysis (PCA) and Linear Discriminant Analysis (LDA) transform high-dimensional data into a 2-D space. It includes:
* **Unbiased Covariance Matrix** estimation ($1/n-1$).
* **Eigen-decomposition** and sorting for principal components.
* **Generalized Eigenvalue Problem** solving for LDA ($S_w^{-1}S_b$).
* **Nearest-Mean Classifier** evaluation with Leave-One-Out (LOO) accuracy.

## 📊 Key Findings
* **PCA (Unsupervised):** Focuses on global variance. [cite_start]8 components are required to retain 90% of the dataset's variance[cite: 51].
* **LDA (Supervised):** Focuses on class separability. [cite_start]Even with only 2 discriminant directions, it achieves significantly better cluster separation than PCA for the Wine dataset[cite: 61, 62].

## 🛠️ Implementation Details
The project is structured into modular Python classes for transparency:
* [cite_start]`MyPCA.fit()`: Computes the sample covariance matrix and its eigendecomposition[cite: 44].
* [cite_start]`MyLDA.fit()`: Computes $S_w$ and $S_b$ class statistics to solve the generalized eigenvalue problem[cite: 53].

## 📈 Visualizations
- [cite_start]**Scree Plots:** To determine the optimal number of principal components[cite: 50].
- [cite_start]**2D Scatter Projections:** Side-by-side comparison of PCA and LDA clusters[cite: 58].

## 🧪 Results
| Method | Accuracy (Nearest-Mean LOO) |
| :--- | :--- |
| PCA (k=2) | 70.22% (approx) |
| LDA (k=2) | 98.88% (approx) |
