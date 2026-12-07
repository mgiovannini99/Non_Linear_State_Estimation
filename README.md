# Nonlinear State Estimation

**MATLAB | Simulink | EKF | Particle Filter | RTS Smoother | Sensor Fusion**

Academic project developed during my MSc in Robotics and Automation Engineering at the University of Pisa. The objective was to estimate the state of a nonlinear mechanical system using noisy, multi-rate sensor measurements and an uncertain dynamic model.

## System Modeling

A motor-driven cart moves along a horizontal rail and carries two rods with an additional mass. The nonlinear dynamics and sensor models were implemented and validated in Simulink. The estimated states are cart position, linear velocity, angular position and angular velocity.

<p align="center">
  <img src="images/system-model.png" alt="Mechanical system and sensor measurements" width="500">
</p>

| Sensor | Sampling period | Noise standard deviation |
| --- | ---: | ---: |
| LiDAR – rail-end distance | 70 ms | 20 mm |
| LiDAR – mass position | 20 ms | 10 mm |
| Encoder – wheel angular velocity | 10 ms | 0.06 rad/s |

Both filters run at 100 Hz, using only the sensor measurements available at each update.

## Estimation Methods and Results

### Extended Kalman Filter (EKF)

Implemented discrete-time prediction, Jacobian-based covariance propagation, multi-rate measurement correction and Joseph-form covariance updates for numerical stability.

![EKF state estimates](images/ekf-set-2.png)

### Particle Filter (PF)

Implemented Monte Carlo state prediction, likelihood-based weight updates, resampling and weighted state and covariance estimation.

![Particle Filter state estimates](images/pf-set-2.png)

*In the plots above, blue represents estimated states and red represents simulated true states for the same initial-condition scenario.*

![Evolution of particle distributions](images/particle-evolution.png)

### Rauch–Tung–Striebel (RTS) Smoother

Implemented offline backward smoothing of the EKF estimates. In the reported simulations, the EKF provided more reliable angular velocity estimates than the Particle Filter, while RTS smoothing reduced some peaks in the EKF estimate.

<p align="center">
  <img src="images/rts-angular-velocity.png" alt="Angular velocity comparison: EKF, RTS and simulated true state" width="650">
</p>

## Technologies and Skills

- MATLAB and Simulink
- Nonlinear system and sensor modeling
- Bayesian state estimation and Monte Carlo methods
- Multi-rate sensor fusion, covariance analysis and offline smoothing

*Simulation-based academic project, University of Pisa, January 2025. Figures extracted from the original project report; some labels are in Italian.*
