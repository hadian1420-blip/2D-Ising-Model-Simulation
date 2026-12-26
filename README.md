# 2D-Ising-Model-Simulation
Monte Carlo simulation of the two-dimensional Ising model using the Metropolis algorithm in Python.

# 2D Ising Model Simulation (Metropolis Monte Carlo)

Monte Carlo simulation of the two-dimensional square-lattice Ising model in Python, with a finite-size analysis near the critical temperature.

## Overview

The project implements the 2D Ising model (J = 1, h = 0, k_B = 1, periodic boundaries) with the Metropolis algorithm. It studies magnetization, energy, magnetic susceptibility and heat capacity as functions of temperature, and examines finite-size effects near the exact critical temperature Tc = 2 / ln(1 + sqrt(2)) = 2.2692.

## Repository contents

| File | Description |
|---|---|
| `2D_Ising_Model_Simulation_Using_the_Metropolis_Algorithm.ipynb` | First-stage notebook (Google Colab): basic simulation, temperature sweep, initial finite-size study |
| `ising_improved.py` | Faster, more accurate finite-size analysis (numba, error bars, Binder cumulant, scaling fit) |
| `Figures/` | Plots produced by the notebook and the improved script |

## Methodology

1. **Basic simulation:** random initial lattice, low- and high-temperature behavior.
2. **Temperature sweep (L = 20):** magnetization, energy, susceptibility, heat capacity for T = 1.0 to 4.0.
3. **Finite-size analysis (notebook):** L = 10, 20, 30 for T = 2.0 to 2.6 in steps of 0.1.
4. **Improved analysis (`ising_improved.py`):** L = 10, 20, 30, 40; T = 2.00 to 2.60 in steps of 0.05; 5,000 equilibration and 20,000 measurement sweeps; 4 independent runs per point; error bars are the standard error of the mean.

## Results

### Temperature sweep
Absolute magnetization falls and energy per spin rises as T increases, with the transition region near Tc.

![Magnetization](Figures/magnetization_vs_temperature.png)
![Susceptibility](Figures/susceptibility_vs_temperature.png)
![Energy per spin](Figures/energy_per_spin_vs_temperature.png)

### Improved finite-size analysis
Susceptibility is computed with |m|, chi = N(<m^2> - <|m|>^2)/T, which avoids the artificial contribution from the lattice flipping between +m and -m below Tc.

| L | T at chi peak | chi_max (mean +/- s.e.m.) |
|---|---:|---:|
| 10 | 2.45 | 2.65 +/- 0.03 |
| 20 | 2.40 | 8.97 +/- 0.18 |
| 30 | 2.35 | 17.49 +/- 0.65 |
| 40 | 2.35 | 27.95 +/- 0.78 |

- The peak height now grows with L, and the peak moves toward Tc as L increases.
- A log-log fit gives chi_max ~ L^1.70, compared with the exact exponent gamma/nu = 1.75.
- Binder cumulant crossings between neighboring sizes fall at T = 2.252, 2.301 and 2.262 (mean 2.272), compared with the exact Tc = 2.2692.

![Susceptibility](Figures/susceptibility_finite_size.png)
![Binder cumulant](Figures/binder_cumulant.png)
![Scaling](Figures/chi_max_scaling.png)

## How to run

```bash
pip install numpy matplotlib numba
python ising_improved.py
```
The run takes a few minutes and writes plots to `ising_out/`.

## Limitations and future work
- Larger lattices (L = 64, 128) and finer temperature steps near Tc.
- Cluster algorithms (Wolff) to reduce critical slowing down.
- Quantitative estimates of the critical exponents beta/nu and nu from data collapse.

## Author
Hadia Nadeem
