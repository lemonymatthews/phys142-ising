# 2D Ising model with Markov chain Monte Carlo

UC San Diego · PHYS 142 · Fall 2026 · Final project 

Selina Zhang, Rica Tang, Matthew Seo, Yikai Lu

We use single-spin Metropolis updates on periodic square lattices to study magnetization, autocorrelation, susceptibility, heat capacity and the phase diagram in the magnetic field–temperature plane. We use J = k_B = 1.

## Setup

We used Conda to manage our package dependencies. The configuration file should contain all the package dependencies needed to run our code, and so the command below should complete the environment set up on any device, given that Conda is available.

```bash
conda env create -f environment.yml
```

Then, activate environment and open any IDE (we used jupyter lab).

```bash
conda activate ising
jupyter lab
```

Use the Python 3 kernel from the ising environment. No external data download or GPU is required.

## Quick check and exponent fit

Open **crit_exp_analysis.ipynb**, restart the kernel and run all cells. The notebook fits a power law to six susceptibility peaks using their standard errors. It prints the fitted exponent ratio, uncertainty and chi-square, and writes **critical_exponent.png**.

The first cell contains the rounded presentation data. This fit runs independently. To fit a fresh simulation, replace L, chi_peak and chi_se with the L, chi_peak and SE_chi_peak columns of ising_part_c_runs/peaks.csv and rerun the fit.

## Full simulation

Open **ising.ipynb**, restart the kernel and run all cells in order. The first calls compile numerical functions with Numba. Full scans are CPU intensive. Allow substantial time, particularly near the critical temperature.

| Part | Calculation | Where to find results |
| --- | --- | --- |
| A | Initial conditions, burn-in and autocorrelation | Inline plots and printed estimates |
| B | Magnetization versus temperature and field | Inline plots |
| C | Finite-size scans for six lattice sizes | ising_part_c_runs/observables.csv, peaks.csv, temperature_scans.pdf and peak_trends.pdf in the same folder |
| D | Signed magnetization on a field–temperature grid | phase_diagram_partD.png and phase_diagram_partD.npz |

Part C reuses matching traces in ising_part_c_runs/ or an optional Part_C.zip in the notebook directory. Missing traces are simulated. To force a fresh run, move both the cache folder and any archive out of the repository before running. Seeds are defined in the notebook.

In Part D the zero-field row is set to zero by spin-flip symmetry for the finite lattice. Its zero error entries are placeholders. Elsewhere a NaN error indicates an insufficient sampling or autocorrelation check.
