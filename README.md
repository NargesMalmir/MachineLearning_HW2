# Machine Learning — Project 2

This repository contains the analytical report and Python implementation for **Machine Learning Homework 2**, focusing on classical, gradient-based, and evolutionary optimization methods in machine learning.

## Topics Covered

### 1. Theoretical & Analytical Foundations
* **Line Search & Descent Methods (Questions 1, 7, 8):** Descent directions, step-size strategies (Exact, Armijo Backtracking, Fixed), steepest descent via first-order Taylor expansion, and Batch vs. Stochastic Gradient Descent (complexity, variance, and convergence).
* **Support Vector Machines (Question 2):** Hard-margin and soft-margin primal formulations, Lagrangian & dual derivations, KKT conditions, and the kernel trick.
* **Bilevel & Multi-Objective Optimization (Questions 3, 4):** Leader-follower hierarchical optimization, Pareto dominance/optimality, weighted-sum vs. $\epsilon$-constraint methods, and Pareto front derivation.
* **Least-Squares & Second-Order Methods (Questions 9, 10, 11):** Pseudoinverse as the unique global minimizer of least squares, Newton and Quasi-Newton methods (secant equation / BFGS), and quadratic convergence proof.

### 2. Practical Implementations & Experiments
* **Genetic Algorithm — Jigsaw Puzzle Solver (Question 5):**
  * Splits an image into a $3 \times 3$ grid (9 puzzle pieces) and reconstructs it using a Genetic Algorithm.
  * Evaluates horizontal and vertical edge compatibility via Sum of Squared Differences (SSD) with a 96th-percentile threshold for good matches.
  * Uses multi-criteria lexicographic sorting, rank-based selection, crossover, and mutation across generations.
* **Rosenbrock Function Optimization — GD vs. Newton (Question 12):**
  * Derived the gradient and Hessian of the Rosenbrock function and compared fixed-step Gradient Descent ($\alpha = 0.001$), GD with Armijo Backtracking, and Newton's Method ($\alpha = 1$) via contour trajectories and log-scale convergence plots.
* **Step-Size Strategies — Backtracking vs. AdaGrad (Question 14):**
  * Compared GD + Backtracking Line Search against GD + AdaGrad on the Rosenbrock valley, illustrating the trade-off between per-iteration line-search cost and adaptive per-parameter learning rate decay.

## Repository Structure
* `HW2_810101502.pdf` — Complete analytical solutions, mathematical proofs, contour trajectories, and convergence plots.
* `Question5.ipynb` — Genetic Algorithm Jigsaw Puzzle Solver implementation.

## Tools & Libraries
* **Language & Environment:** Python 3, Jupyter Notebook
* **Libraries:** `NumPy`, `scikit-image`, `Matplotlib`
