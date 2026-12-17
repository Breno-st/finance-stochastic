# finance-stochastic

Coursework for **LACTU 2170** (UCLouvain): pricing financial and insurance-linked options with
stochastic and numerical methods. The main deliverable is the notebook
`src/Project LACTU 2170 .ipynb`, *Pricing of GMAB and GMDB* (guaranteed minimum accumulation and
death benefits).

## Why I did it

I wanted to understand the intricacies of the mathematics, not only call a pricing formula. For
example, how American and European option prices differ, and what that difference means when you
implement each in detail. That is why the same problems are approached with binomial trees, Monte
Carlo simulation and a finite-difference PDE scheme, each written from scratch.

## What is in here

| Path | Content |
|---|---|
| `src/binomial_trees.py` | Cox-Ross-Rubinstein binomial trees for European, American and Bermudan options |
| `src/mc_paths_simulations.py` | Monte Carlo price-path simulation and discounted option value |
| `src/pde_methods.py` | Implicit finite-difference scheme for the Black-Scholes PDE (work in progress) |
| `src/analytical_option_pricing.py`, `src/embedded_options_pricing.py` | Empty placeholders |
| `src/Project LACTU 2170 .ipynb` | The project notebook |
| `data/`, `excel/` | Input data and the spreadsheet models used alongside the code |
| `Q2_call.png`, `Q2_put.png` | Plots for question 2 |

## Status

Student project, kept as a record of the work. It is not a maintained library, and parts of the
PDE module are unfinished.
