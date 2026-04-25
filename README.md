# $d$-Dimensional Ising Model Monte Carlo Simulation

This repository contains a Python implementation of the Metropolis-Hastings algorithm to simulate the exact $d$-dimensional Ising model. It calculates the canonical ensemble of interacting spins on a hypercubic lattice and compares the extracted thermodynamic observables against analytical predictions from Mean Field Theory (MFT).

## Features
* **Generalized Dimensionality:** Simulates 1D chains, 2D square lattices, 3D cubic lattices, and higher dimensions.
* **Thermodynamics:** Calculates per-spin Magnetization ($\langle |m| \rangle$), Magnetic Susceptibility ($\chi$), and Specific Heat ($c_V$).
* **Analytical Baseline:** Includes a numerical self-consistent solver to generate MFT comparison curves.

## Installation
The project relies on standard scientific libraries. Install them via pip:

```bash
pip install numpy matplotlib
