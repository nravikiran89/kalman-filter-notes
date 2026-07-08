---
tags: [kalman-filter, moc]
---

# Kalman Filter — Map of Content

A structured index of notes on the Kalman filter, built up from intuition toward the full
multivariate/nonlinear machinery and its use in computer vision.

## Suggested Reading Order

0. [[Statistical Foundations]] — optional but recommended if mean/variance/covariance/Gaussian
   aren't already second nature.
1. [[Intuition]] — start here. The core idea: fuse two noisy guesses, weighted by confidence.
2. [[Kalman Gain]] — the single number (or matrix) that controls how much you trust new evidence.
3. [[Predict-Update Cycle]] — the two-phase loop every Kalman filter runs, with equations.
4. [[Worked Example]] — numeric walkthroughs so the equations aren't abstract.
5. [[Mathematical Derivation]] — where the 1D and matrix equations actually come from.
6. [[Multivariate Kalman Filter]] — state vectors, covariance matrices, the real-world filter.
7. [[Extended Kalman Filter]] — what to do when the system isn't linear.
8. [[Applications in Computer Vision]] — object tracking, SLAM, sensor fusion, why CV cares.

## One-Paragraph Summary

The Kalman filter keeps a running belief about a hidden state as a Gaussian (mean +
uncertainty). Each timestep it **predicts** forward using a motion model (uncertainty grows),
then **updates** that prediction with a new noisy measurement (uncertainty shrinks), blending
the two via the **Kalman gain** — a confidence-weighted average. Under linear/Gaussian
assumptions this is the provably best (minimum-variance) way to fuse the two sources.

## Notes

- [[Statistical Foundations]] — mean, variance, covariance, Gaussians, Bayes' rule
- [[Intuition]] — plain-language walkthrough of the whole idea
- [[Kalman Gain]] — the confidence-weighted blending formula
- [[Predict-Update Cycle]] — the two-phase loop, with equations
- [[Worked Example]] — numeric walkthroughs
- [[Mathematical Derivation]] — where the equations come from
- [[Multivariate Kalman Filter]] — state vectors and covariance matrices
- [[Extended Kalman Filter]] — handling nonlinear systems
- [[Applications in Computer Vision]] — real use cases

## Core Vocabulary

| Term | Meaning |
|---|---|
| State (`x`) | The hidden quantity you're trying to estimate (e.g. position, velocity) |
| Covariance (`P` / `σ²`) | How uncertain you are about the state |
| Process noise (`Q`) | Uncertainty added by the imperfect motion model at each predict step |
| Measurement noise (`R`) | Uncertainty/noise in the sensor reading |
| Innovation | `measurement − predicted measurement`; how "surprised" the filter is |
| Kalman gain (`K`) | How much of the innovation to actually apply to the estimate |
| Predict | Push state + uncertainty forward using the motion model |
| Update / Correct | Fuse in a new measurement, shrinking uncertainty |

## Related Topics (not yet noted)

- Particle filters (for non-Gaussian, multi-modal belief — Kalman filter's more general cousin)
- Unscented Kalman Filter (UKF) — alternative to EKF for nonlinear systems, avoids Jacobians
- Sensor fusion architectures in SLAM (visual-inertial odometry)
