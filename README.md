# Numerical Methods for Data Science

A self-study notebook with exercises, following the course AS2069 *Numerical Methods for Data Science* (HCMUT, VNU-HCM). Everything is available in Vietnamese and English.

**Author:** Duy H Huu

## Contents

| Chapter | Topics | Lectures |
|---|---|---|
| 0. Background review | Linear algebra, Calculus 1 and 2, probability and statistics | L00 |
| 1. Floating-point numbers and errors | IEEE 754, rounding, error propagation, cancellation, conditioning, stability | L01, L02 |
| 2. Linear systems | Norms, LU, Cholesky, sparse matrices, Jacobi, Gauss-Seidel | L03, L04, L05 |
| 3. Least squares and linear regression | Projection, normal equations, Ridge, QR | L06, L07, L08 |
| 4. SVD and PCA | Low-rank approximation, pseudoinverse, PCA | L09, L10 |
| 5. Derivatives and autodiff | Finite differences, matrix calculus, L2 and L1 regularisation, backpropagation | L11, L12 |
| 6. Gradient Descent | Convergence, learning rate, condition number, backtracking | L13 |
| Further reading (Appendix A) | SGD, Momentum, Nesterov, AdaGrad, RMSProp, Adam | L14 |

## Structure

```
book/         the notebook (PDF, Vietnamese and English)
exercises/    one folder per lecture
exams/        practice midterm and final exams with solutions
```

Each lecture folder contains:

| File | Content |
|---|---|
| `exercises_vi.pdf`, `exercises_en.pdf` | Written problems, then coding problems |
| `solutions_vi.pdf`, `solutions_en.pdf` | Detailed solutions |
| `code.ipynb` | Coding exercises with `TODO` parts and check cells |
| `code_solutions.ipynb` | Completed notebook with outputs |

## Practice exams

| Exam | Papers | Time | Content |
|---|---|---|---|
| Midterm | `exams/midterm/midterm_01` to `midterm_04` | 70 minutes | Binary numbers and rounding, LU or Cholesky, CSR, Jacobi or Gauss-Seidel with error bounds, least squares |
| Final | `exams/final/final_01` to `final_04` | 90 minutes | QR least squares, SVD, PCA, reverse-mode autodiff, Gradient Descent |

Each folder contains the papers `exam_vi.pdf`, `exam_en.pdf` and the step-by-step solutions `solutions_vi.pdf`, `solutions_en.pdf`.

## Getting started

```bash
pip install -r requirements.txt
jupyter lab
```

Read a chapter, solve the written problems, then complete `code.ipynb`. Each check cell raises an error until the solution is correct.

## Acknowledgement

The order of topics and many numerical examples follow the AS2069 lecture slides by Phiet Dau The, Department of Applied Mathematics, HCMUT.
