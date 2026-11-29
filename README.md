
# SINDy-MHE-framework-for-nonlinear-dynamical-systems

## Overview

This repository presents a data-driven framework for nonlinear Magnetic Levitation (MagLev) system modeling and state estimation by combining Sparse Identification of Nonlinear Dynamics (SINDy) with Moving Horizon Estimation (MHE).

## System Overview

![System Overview](magnetic_levitator.svg)

<p align="center">
  <img src="magnetic_levitation.svg" width="700">
</p>

<p align="center">
  <em>Figure 1. Magnetic Levitation System.</em>
</p>

## Features

- Generation of multiple nonlinear MagLev trajectories under PID control.
- Construction of an enriched nonlinear SINDy library with physics-inspired basis functions.
- Sparse regression using Sequential Thresholded Least Squares (STLSQ).
- Validation of the identified model on unseen trajectories.
- Integration of SINDy dynamics with CasADi for symbolic optimization.
- Moving Horizon Estimation (MHE) for online state estimation.
- Simultaneous estimation of system states and unknown mass.
- Robust estimation under noisy position and current measurements.
- Performance evaluation using RMSE and Normalized RMSE (NRMSE).
- Visualization of trajectory tracking, phase portraits, and parameter convergence.

## Methodology

- Generate training trajectories using the nonlinear MagLev model.
- Collect state and input data from closed-loop PID simulations.
- Build a nonlinear candidate function library.
- Identify sparse governing equations using STLSQ.
- Validate the learned SINDy model on unseen datasets.
- Formulate an MHE optimization problem in CasADi.
- Estimate system states and unknown mass using noisy measurements.
- Compare estimated states with true system dynamics.

## System States

The estimator reconstructs:

- Position
- Velocity
- Coil Current
- Unknown Mass

## Dependencies

- MATLAB
- CasADi
- IPOPT Solver

## Repository Contents

- `main.m` – Main simulation script
- `system_MHE.m` – SINDy-based system dynamics
- `system_numeric.m` – Ground truth nonlinear model
- `system_discrete_MHE.m` – Numerical integration
- `costfunction_MHE.m` – MHE objective function
- `nonlinearconstraints_MHE.m` – MHE constraints
- `sindy_library_maglev2.m` – Candidate function library

## Results

The framework demonstrates:

- Accurate nonlinear system identification.
- High-fidelity prediction on unseen trajectories.
- Robust state estimation in the presence of measurement noise.
- Online estimation of unknown system mass.
- Close agreement between estimated and true system dynamics.

## Applications

- Nonlinear System Identification
- Digital Twins
- State Estimation
- Fault Diagnosis
- Adaptive Control
- Robotics and Mechatronics
- Data-Driven Modeling
- Physics-Informed Machine Learning

## Future Work

- Model Predictive Control (MPC) integration.
- Adaptive online SINDy learning.
- Experimental validation on real MagLev hardware.
- Extension to multi-parameter estimation.
- Real-time embedded implementation.
