# Nonlinear State Estimation and Sensor Fusion

Academic project developed at the University of Pisa as part of the MSc in Robotics and Automation Engineering (2025).

## Project Overview

This project investigates state estimation for a nonlinear mechanical system consisting of a cart moving along a horizontal rail, two attached rods and an additional mass. The objective is to reconstruct the full system state from noisy sensor measurements acquired at different sampling rates, in the presence of model parameter uncertainty.

Three estimation techniques are implemented and evaluated in MATLAB and Simulink:

- **Extended Kalman Filter (EKF)**
- **Particle Filter (PF)**
- **Rauch–Tung–Striebel (RTS) smoother**

## System and Sensor Modeling

The four-dimensional state includes the cart position and velocity, the rod angle and its angular velocity. A nonlinear plant model is implemented in Simulink and validated against its expected dynamical behavior.

The measurement architecture combines two LiDAR distance measurements and a wheel encoder. Each sensor is modeled with its own sampling period and additive Gaussian measurement noise. The estimation model also accounts for imperfect knowledge of the additional mass and its position through the assumed model parameters and process uncertainty.

A Linear Quadratic Regulator (LQR), designed around the desired equilibrium, is used with simulated full-state feedback to generate representative forced trajectories. The resulting control input is treated as known by the estimators.

## Estimation Methods

### Extended Kalman Filter

- Discrete-time prediction using a simplified process model and covariance propagation through Jacobians.
- Multi-rate measurement updates using only the sensor measurements available at each time step.
- Innovation and Kalman gain computation.
- Joseph-form covariance update for numerical stability.
- Analysis of state estimates, innovations and confidence ellipses.

### Particle Filter

- Monte Carlo representation of the state distribution using weighted particles.
- Stochastic prediction and likelihood-based measurement updates.
- Weight normalization and resampling to address particle degeneracy, including effective sample size as a resampling criterion discussed in the project.
- Small perturbations after resampling to preserve particle diversity.
- Weighted state and covariance estimation.

### Rauch–Tung–Striebel Smoother

- Offline backward recursion based on the EKF prediction and correction history.
- Refinement of state estimates and associated covariance using the complete measurement sequence.
- Comparison of filtered and smoothed trajectories.

## Simulation and Results

The estimators are evaluated using two sets of initial conditions, including free oscillations and a forced trajectory toward the desired equilibrium.

- Both EKF and PF reconstruct the system state in the simulated scenarios.
- Cart position and velocity are generally estimated more accurately than the angular states, reflecting the available sensor information.
- The EKF provides a more reliable angular-velocity estimate than the PF in the reported tests.
- The RTS smoother produces smoother angular-velocity estimates and reduces some of the peaks observed in the EKF estimates. Overall differences are limited in the tested scenarios.

These results highlight the influence of sensor availability, model accuracy and process uncertainty on estimation performance. Validation is simulation-based; no physical experiments or general performance guarantees are claimed.

## Tools and Skills

- MATLAB and Simulink
- Nonlinear dynamical systems and state-space modeling
- Multi-rate sensor fusion
- Bayesian state estimation and Monte Carlo methods
- Extended Kalman filtering and particle filtering
- Offline state smoothing
- Covariance propagation and uncertainty analysis
- LQR and numerical simulation

## Repository Scope

This repository is a portfolio overview of the academic project. The original course materials, full report, MATLAB source files and Simulink models are not included.

## Author

Mattia Giovannini — MSc in Robotics and Automation Engineering, University of Pisa.
