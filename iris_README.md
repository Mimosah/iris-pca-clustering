# Iris Unsupervised Learning — PCA & Clustering 🌸

> Dimensionality reduction and clustering on the classic Iris dataset using Principal Component Analysis (PCA) and K-Means clustering, with interactive Plotly visualizations.

---

## Overview

This project explores unsupervised machine learning techniques applied to the Iris dataset. It uses PCA to reduce the 4-dimensional feature space to 2 components for visualization, then applies K-Means clustering to discover natural groupings in the data — without using the known species labels.

---

## Academic Context

| | |
|---|---|
| **Institution** | George Washington University |
| **Course** | Introduction to Machine Learning |
| **Term** | Fall 2024 |
| **Author** | Mimosa Chapananga |

---

## Dataset

**Source:** [UCI Iris Dataset](http://archive.ics.uci.edu/dataset/53/iris)

| Feature | Description |
|---|---|
| `sepal_length` | Sepal length in cm |
| `sepal_width` | Sepal width in cm |
| `petal_length` | Petal length in cm |
| `petal_width` | Petal width in cm |
| `label` | Species — SETOSA, VERSICOLOR, VIRGINICA (used only for evaluation) |

---

## Methodology

### Data Processing
- Loaded dataset via `ucimlrepo` Python package
- Standardized all features using z-score normalization (mean=0, std=1)

### Dimensionality Reduction — PCA
- Applied `sklearn.decomposition.PCA` with `n_components=2`
- Projected 4D feature space into 2 principal components
- Visualized embeddings with interactive Plotly scatter plot, colored by true species label
- Analyzed explained variance ratio of each component

### Clustering — K-Means
- Applied `sklearn.cluster.KMeans` with `k=3` (matching known number of species)
- Visualized cluster assignments alongside true species labels
- Evaluated clustering quality using silhouette score and visual inspection

---

## Key Findings

- PCA successfully separated the three Iris species in 2D space — Setosa is clearly linearly separable from the other two
- K-Means clustering with k=3 closely matched the true species labels
- The first two principal components captured the majority of variance in the dataset
- Versicolor and Virginica showed some overlap, consistent with their biological similarity

---

## Visualizations

- Interactive PCA scatter plot (Plotly) colored by species
- K-Means cluster assignment plot vs. true labels
- Explained variance bar chart per principal component

---

## How to Run

```bash
git clone https://github.com/Mimosah/iris-pca-clustering.git
cd iris-pca-clustering
pip install -r requirements.txt
jupyter notebook notebooks/Iris_Unsupervised_Learning_PCA_Clustering.ipynb
```

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
plotly
scikit-learn
ucimlrepo
jupyter
```

---

## Acknowledgements

Dataset sourced from the [UCI Machine Learning Repository](http://archive.ics.uci.edu/dataset/53/iris). Project completed as part of coursework at George Washington University.
