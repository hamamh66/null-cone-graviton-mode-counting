# Graviton mode counting under a quadratic focusing budget on a spherical null cone

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24734093.svg)](https://doi.org/10.5281/zenodo.24734093)

Code and data for the article *Graviton mode counting under a quadratic focusing budget on a spherical null cone* (Y. Y. Ghadi, R. Zayoud, S. Guizani, I. Alreshidi and H. Hamam).

For linearized vacuum gravitons on the light cone of a spherical causal diamond, the second variation of the Hawking mass of the corner is a quadratic functional of the shear and twist on the cone. Its symplectic eigenvalues give the cost of one quantum of each mode. This repository computes the number of modes whose cost lies below a threshold, compares it with the leading-order estimate N = (1 - ε³)(sν)³/(18π⁴), and checks the computation.

## Contents

| Path | Content |
|---|---|
| `CausalDiamond_Focusing_Count.ipynb` | Notebook that reproduces every number, table and figure of the article |
| `data/per_harmonic_sine1200_eps*.json` | For each cut position ε: per-harmonic mode counts at E = 16, ..., 1024, total counts, last evaluated and last contributing harmonic, and the smallest relative distance of an eigenvalue to each threshold (sine basis, 1200 functions) |
| `data/counts_sine_*.json` | Total counts with 800 and 1200 sine functions (basis-refinement check) |
| `data/counts_finite_elements.json` | Counts from piecewise-linear finite elements with 400, 800 and 1600 nodes |
| `figures/normalized_count.pdf` | Normalized counts and signed residuals (Fig. 1 of the article) |

The threshold is expressed as E = sν/π, with s = A/4G the corner area in Planck units.

## What the notebook does

1. Reproduces an exactly solvable reference count.
2. Builds two radial discretizations (sine basis and finite elements) of the constrained focusing functional and the radiative symplectic form.
3. Runs two analytic checks: the twist-free unit test, whose exact thresholds are E_n = 2πn/(1 - ε), and the exact angular bound μ ≤ 4√2/t_j.
4. Counts modes for four cut positions, ε = 0.3, 0.1, 0.01 and 0 (regular vertex), with per-harmonic diagnostics.
5. Cross-checks with finite elements and produces the tables, the comparison ratio and the figure.

## Running it

Requirements: Python 3 with NumPy, SciPy and Matplotlib (tested with Python 3.13.18, NumPy 2.5.3, SciPy 1.18.1, Matplotlib 3.11.2).

- `FULL = False` (default): thresholds up to E = 256, about one minute on two CPU cores.
- `FULL = True`: thresholds up to E = 1024 with 800 and 1200 sine functions and finite elements up to 1600 nodes, about half an hour on two CPU cores.

Results are written to `./outputs` (or to Google Drive when run in Colab).

## Citation

Archived release: Y. Y. Ghadi, R. Zayoud, S. Guizani, I. Alreshidi and H. Hamam, *Graviton mode counting under a quadratic focusing budget on a spherical null cone: code and data*, version v1.0.0, Zenodo (2026), https://doi.org/10.5281/zenodo.24734093.

## License

MIT. See `LICENSE`.
