# Support Vector Machines for Medical and Behavioral Classification

Homework 3: SVM classification on two tabular datasets, and a decision tree implemented from scratch.

## What it covers

- **Q8: Diabetes diagnosis with SVM**
  - Replaces invalid zero values with the median and standardizes the features.
  - Compares linear, RBF, and polynomial kernels. RBF gives the best accuracy (74.0%) and F1-score (0.58) of the three.
  - Tunes `C` and `gamma` with 5-fold grid search, and tests an SVM on two PCA components.
  - Handles class imbalance with class weights, which raises recall for diabetic patients from 0.51 to 0.69.
- **Q9: Soft-margin SVM as a quadratic program.** Solves the primal problem directly with CVXPY to predict ad purchases from age and salary, and plots the decision boundary (test accuracy: 83.3%).
- **Q10: ID3 decision tree from scratch.** Implements entropy, information gain, and splits for categorical and continuous features (test accuracy: 94.0%). It also studies the effect of label noise and tree depth on overfitting.
- **Theory.** SVM duality, the kernel trick, RBF and cubic kernels, entropy, and the limits of greedy tree search.

## Contents

- `HW3.ipynb`: code, results, and discussion for Q8 to Q10
- `HW3-810801065-paria-khalili.pdf`: written solutions to Q1 to Q7 (in Persian)
- `Machine Learning Basics-HW3.pdf`: assignment brief
- `diabetes.csv`, `Social_Network_Ads.csv`, `jeeves_tennis.csv`: datasets for Q8, Q9, and Q10
