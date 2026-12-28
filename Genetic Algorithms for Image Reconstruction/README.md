# Genetic Algorithms for Image Reconstruction

Homework 2: solving a jigsaw puzzle with a genetic algorithm (GA), and a study of numerical optimization methods.

## What it covers

- **Q5: Jigsaw puzzle solver.** Explains the main GA components (edge fit score, puzzle fitness, roulette-wheel selection, and the evolution loop) with short Python functions. The puzzle is then created and solved with the open-source [GAPS](https://github.com/nemanja-m/gaps) library, using 64-pixel pieces, a population of 600, and 20 generations.
- **Q12: Gradient descent vs. Newton's method.** Compares both methods on the Rosenbrock function. Newton's method converges in 6 iterations, while fixed-step gradient descent does not converge within 50.
- **Q13: Constrained optimization.** Codes the nonlinear system obtained from the Lagrange conditions.
- **Q14: Step-size strategies.** Implements Armijo backtracking and a Wolfe-condition line search for gradient descent. On the Rosenbrock function, the Wolfe version reaches a lower function value after 200 iterations.
- **Theory.** Line search, SVM duality, bilevel and multi-objective optimization, batch vs. stochastic gradient descent, least squares, and Newton and quasi-Newton methods.

## Contents

- `HW2-810801065.py`: code for Q5, Q12, Q13, and Q14 (exported from a notebook)
- `HW2-810801065.pdf`: written solutions to the theoretical questions (in Persian)
- `ML_Fall_2025_Homework_2.pdf`: assignment brief

## Note

The puzzle section requires GAPS and uses local image paths, which should be updated before running.
