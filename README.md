# Numerical Methods: Coursework
🌐 **English** | [Español](./README.es.md)

Repository with the quizzes, graded assignments, and group project completed for **Numerical Methods 130146-A** (2026-2) at the School of Economics, Universidad del Pacífico (Lima, Peru).

One idea runs through every assignment: **solving a numerical problem well is not the same as modeling it well.** Each result is therefore backed by diagnostics (conditioning, stability, residuals, feasibility) and an economic interpretation.

## Contents

| Folder | Type | Topic |
|---|---|---|
| [`control-1-numerical-stability`](./control-1-numerical-stability) | Quiz | Numerical stability |
| [`control_2_Linear_systems`](./control_2_Linear_systems) | Quiz | Linear systems and iterative methods (Leontief input-output model) |
| [`control_3_Interpolation_&_Aproximation`](./control_3_Interpolation_&_Aproximation) | Quiz | Approximation and interpolation in economics (cost fitting, consumption-savings rule) |
| [`PC1_sensitivity_&_Stability`](./PC1_sensitivity_&_Stability) | Graded assignment 1 | Sensitivity and stability of cumulative returns |
| [`PC2_Lineal_Systems`](./PC2_Lineal_Systems) | Graded assignment 2 | Linear systems |
| [`PC3_Approximation_&_Interpolation`](./PC3_Approximation_&_Interpolation) | Graded assignment 3 | Approximation and interpolation (cost fitting, discount curve) |
| [`PC4_Constraint_Optimization`](./PC4_Constraint_Optimization) | Group project (PC4) | Constrained optimization (risk of a 49-sector portfolio) |

Each folder contains the `.ipynb` notebook with the work and, in most cases, a `README.md` with the problem statement.

## Topics

**Stability and sensitivity.** Problem conditioning versus algorithm stability, propagation of rounding errors, and comparison of algorithms that are equivalent in exact arithmetic but differ in floating point (for example, computing a cumulative return directly or with `log1p` and `expm1`).

**Linear systems.** Direct solution with `solve` and LU factorization without forming the inverse, condition number, relative backward error, fixed-point iterations with stopping criteria and a posteriori bounds, applied to the Leontief model with INEI (Peru) data.

**Approximation and interpolation.** Least squares via QR factorization, piecewise linear interpolation, cubic splines, and rules that preserve economic properties (positivity, monotonicity, no-borrowing constraint).

**Constrained optimization.** Semidefinite programming to correct an estimated correlation matrix and minimize portfolio variance, with out-of-sample evaluation. The group worked on Exercise 3 of the original assignment.

## Tools

- Python 3
- NumPy, SciPy, pandas, Matplotlib
- CVXPY and SCS (group optimization project)
- Jupyter Notebook / Google Colab

## Reproducing the results

1. Clone the repository:

   ```bash
   git clone https://github.com/lukasadrianzen-code/Numerical_methods_coursework.git
   ```

2. Install the dependencies:

   ```bash
   pip install numpy scipy pandas matplotlib cvxpy scs jupyter
   ```

3. Open the notebook of the folder you are interested in with Jupyter or upload it to Google Colab, and run it from start to finish.

## Notes

- The problem statements in the folder READMEs are **paraphrased and written in Spanish**, the language of the course. The original material belongs to Universidad del Pacífico and its instructors.
- For assignments with a handwritten part (for example, Part I of PC1), the work was done by hand in class and is **not included in the notebook**.
- Case data is either hypothetical or comes from the public sources cited in each statement.
- This repository is a personal record of coursework, not a reference solution.

## Author

Lukas Adrianzen · Universidad del Pacífico
