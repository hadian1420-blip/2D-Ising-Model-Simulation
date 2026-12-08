# 2D-Ising-Model-Simulation
Monte Carlo simulation of the two-dimensional Ising model using the Metropolis algorithm in Python.
# 2D Ising Model Simulation Using the Metropolis Algorithm

## Overview

This project implements a two-dimensional square-lattice Ising model using the Monte Carlo Metropolis algorithm in Python.

The simulation investigates the relationship between temperature and magnetic ordering, explores thermodynamic properties, and examines finite-size effects near the critical temperature.

## Objectives

- Implement the 2D Ising model computationally.
- Apply the Metropolis Monte Carlo algorithm.
- Study temperature-dependent magnetic properties.
- Calculate magnetization, energy, susceptibility and heat capacity.
- Investigate finite-size effects using different lattice dimensions.
- Compare simulated critical behavior with theoretical predictions.

## Methodology

The simulation was developed using Python in Google Colab.

The Metropolis algorithm was used to update randomly selected spins according to their energy change and Boltzmann acceptance probability.

The project involved three stages:

1. **Basic simulation:** Initialization of spin lattices and investigation of low- and high-temperature behavior.
2. **Temperature-dependent analysis:** Calculation of magnetization, energy, magnetic susceptibility and heat capacity over a range of temperatures.
3. **Finite-size analysis:** Comparison of lattice sizes 10 × 10, 20 × 20 and 30 × 30 near the critical region.

## Simulation Results

The finite-size simulations produced the following susceptibility peaks:

| Lattice size | Maximum susceptibility | Peak temperature |
|---|---:|---:|
| 10 × 10 | 16.5206 | 2.40 |
| 20 × 20 | 72.9334 | 2.30 |
| 30 × 30 | 51.1043 | 2.30 |

The simulated peak temperatures were close to the theoretical critical temperature of approximately 2.2692.

The susceptibility peak heights were not monotonic with lattice size, indicating the need for improved statistical sampling and further investigation.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Google Colab
- Monte Carlo Methods
- Statistical Physics

## Limitations and Future Work

Further improvements could include:

- Increasing equilibration and measurement sweeps.
- Performing multiple independent simulation runs.
- Using finer temperature intervals near the critical region.
- Investigating larger lattice sizes.
- Performing quantitative finite-size scaling analysis.

## Learning Outcomes

This project provided practical experience in computational statistical physics, Monte Carlo simulation, numerical analysis, data visualization and the investigation of phase transitions.
## Author
Hadia Nadeem 
## Simulation Visualizations

### 1. Magnetization vs Temperature
![Magnetization](figures/magnetization_vs_temperature.png)

### 2. Magnetic Susceptibility vs Temperature
![Susceptibility](figures/susceptibility_vs_temperature.png)

### 3. Energy per Spin vs Temperature
![Energy](figures/energy_vs_temperature.png)

### 4. Peak Susceptibility vs Lattice Size
![Peak Susceptibility](figures/peak_susceptibility_vs_lattice_size.png)
