# Dimensionality Reduction, Feature Selection, and Image Segmentation

Homework 4: unsupervised learning and feature selection on real and synthetic data.

## What it covers

- **Q7: PCA and Kernel PCA** (`HW4_Q7.ipynb`). Projects the Iris dataset onto two principal components, which keep 95.8% of the variance. On concentric circles, it compares linear PCA, which cannot separate the classes, with RBF Kernel PCA, which can.
- **Q8: Feature selection** (`HW4_Q8.ipynb`). Applies filter (mutual information), wrapper (RFE, RFECV), and embedded (L1 logistic regression) methods to heart-disease data. RFECV selects 12 of the 13 features; the top five from RFE are `sex`, `cp`, `thalach`, `oldpeak`, and `ca`.
- **Q9: Image segmentation** (`HW4_Q9.ipynb`). Clusters pixels by normalized position and RGB color, and compares K-Means with Gaussian Mixture Models for *K* = 2 to 5.
- **Theory.** K-Means, hierarchical clustering, LDA, Kernel PCA, and error types in feature selection.

## Contents

- `HW4_Q7.ipynb`, `HW4_Q8.ipynb`, `HW4_Q9.ipynb`: code and results
- `تمرین__4_.pdf`: full written report for Q1 to Q9 (in Persian)
- `Homework_4.pdf`: assignment brief
- `heart.csv`: dataset for Q8
- `image1.jpg`, `image2.jpg`: images for Q9
