# Lab 4A: Causal Forests in Practice

**Course:** HPM 883 — Advanced Quantitative Methods (Spring 2026)

## Getting Started

1. Clone this repository locally: `git clone <your-repo-url>`
2. Open `hpm883-lab.Rproj` in RStudio or Positron
3. Run `renv::restore()` to install packages
4. Open `analysis.qmd` and follow along

## Packages

This lab uses:
- `grf` — Generalized Random Forests for CATE estimation
- `policytree` — Optimal policy learning from CATEs
- `DiagrammeR` — Policy tree visualization
- `sandwich` + `lmtest` — Heteroskedasticity-robust inference
- `ggplot2` — Visualization

All packages are managed via `renv` and will install automatically with `renv::restore()`.
