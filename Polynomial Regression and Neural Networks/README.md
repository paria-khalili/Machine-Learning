# Polynomial Regression and Neural Networks

Homework 5: regression, regularization, and transfer learning.

## What it covers

- **Q4: Polynomial and ridge regression** (`Q4.ipynb`). Implements polynomial features and the closed-form ridge solution with NumPy.
  - Compares degrees 1 to 12; validation error is lowest at degree 9, and higher degrees overfit.
  - Studies the effect of the regularization strength λ on a degree-10 model.
- **Q10: Transfer learning on CIFAR-10** (`HW5_Q10.ipynb`). Trains three PyTorch models for 10 epochs under the same settings:

| Model | Final test accuracy |
|---|---|
| MLP trained from scratch | 54.2% |
| VGG-11 with frozen convolutional layers | 71.0% |
| VGG-11, fully fine-tuned | 82.0% |

- **Theory.** Maximum likelihood, logistic regression, Newton's method, the perceptron, cross-entropy loss, dead ReLU, and Xavier initialization.

## Contents

- `Q4.ipynb`, `HW5_Q10.ipynb`: code and results
- `تمرین__5_.pdf`: full written report for Q1 to Q10 (in Persian)
- `Homework_5.pdf`: assignment brief

## Note

CIFAR-10 is downloaded automatically. The CSV files used in Q4 (`data_A.csv`, `data_B_train.csv`, `data_B_val.csv`) are not included.
