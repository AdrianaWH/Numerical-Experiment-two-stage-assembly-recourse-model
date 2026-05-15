# Numerical-Experiment-two-stage-assembly-recourse-model
MATLAB implementation of Stochastic Decomposition for a two-stage stochastic assembly problem, comparing linear and quadratic cuts. The repository includes a reproducible numerical example with random demand, shortage/surplus recourse, strong-convexity-based quadratic cuts, and Monte Carlo out-of-sample evaluation.


# Stochastic Decomposition with Linear and Quadratic Cuts for a Two-Stage Assembly Problem

This repository contains a MATLAB implementation of **Stochastic Decomposition (SD)** for a two-stage stochastic linear recourse problem, together with a reproducible example based on a simplified assembly-type model with shortage and surplus penalties.

The code compares two variants of the master problem approximation:

- **Linear cuts**
- **Quadratic cuts**, using a prescribed strong-convexity parameter

## Files

- `Stochastic_Decomposition_linear_and_quadratic.m`  
  Main solver implementing stochastic decomposition with incumbent/candidate logic, dual-based cut generation, and either linear or quadratic cuts.

- `Example_Run_assembly_linear_vs_quadratic.m`  
  Reproducible example script that defines a simplified assembly problem, computes a quadratic-cut parameter, runs both SD variants, and compares the solutions by Monte Carlo evaluation.

## Problem solved

The code addresses a two-stage stochastic program of the form

\[
\min_{x} \; c^\top x + \mathbb{E}[h(x,\omega)]
\]

subject to

\[
A x \le b, \qquad \ell \le x \le u,
\]

where the second-stage value function is

\[
h(x,\omega) = \min_y \; g^\top y
\]

subject to

\[
W y = \omega - T x, \qquad y \ge 0.
\]

The example script specializes this general model to a **simplified assembly setting** in which:

- \(x\) is the first-stage component purchase decision,
- demand is random,
- recourse penalizes both **shortage** and **surplus** component mismatches,
- the random right-hand side is induced by a transformed demand vector.

More precisely, the example uses a recourse model of the form

\[
\varphi(t) = \min_{u,v} \; \eta^\top u + \pi^\top v
\]

subject to

\[
u - v = t, \qquad u \ge 0, \qquad v \ge 0,
\]

with

- \(u = \max(t,0)\): shortage,
- \(v = \max(-t,0)\): surplus,
- \(t = Z - x\),
- \(Z = \text{Tech}^\top D\),
- \(D \sim U([0,1]^2)\).


## Linear vs quadratic cuts

The two modes are selected through the option:

- `opts.code = 1` for **linear cuts**
- `opts.code = 2` for **quadratic cuts**


## Example script

`Example_Run_assembly_linear_vs_quadratic.m` provides a complete numerical experiment:

- defines the technology matrix `Tech`,
- sets shortage and surplus penalties,
- sets first-stage costs,
- defines a box-constrained feasible set \(X\),
- defines a larger open set \(V\) used in the strong-convexity discussion,
- computes a value `kappa_quad`,
- runs the SD solver twice:
  - once with linear cuts,
  - once with quadratic cuts,
- evaluates both solutions using a large out-of-sample Monte Carlo sample.

## MATLAB and solver requirements

This code requires:

- MATLAB
- Gurobi with the MATLAB interface installed and accessible in the MATLAB path
