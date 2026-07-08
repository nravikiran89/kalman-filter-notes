---
tags: [kalman-filter, multivariate]
---

# Multivariate Kalman Filter

*Part of the [[Kalman Filter MOC|Kalman Filter Map of Content]]. Matrix forms derived in
[[Mathematical Derivation]].*

The real-world Kalman filter tracks several correlated quantities at once — e.g. position
*and* velocity — using vectors and matrices instead of scalars.

## State Vector

$$
\mathbf{x} = \begin{bmatrix} \text{position} \\ \text{velocity} \end{bmatrix}
$$

Compare to the toy scalar example in [[Worked Example]], which only tracked position and
assumed it stayed put between readings — unrealistic for anything actually moving.

## Covariance Matrix — the Key New Idea

*Background on covariance itself: [[Statistical Foundations]]#4 and #7.*

$$
P = \begin{bmatrix} \sigma_{pos}^2 & \sigma_{pos,vel} \\ \sigma_{pos,vel} & \sigma_{vel}^2 \end{bmatrix}
$$

- Diagonal = variance of each state variable individually (same role as $\sigma^2$ before)
- Off-diagonal = **covariance** — how the variables' errors move together

This off-diagonal term is the whole payoff of going multivariate: if position and velocity
errors are correlated (which they usually are, since velocity is roughly the derivative of
position), then **measuring only position still improves your velocity estimate**. The filter
"reasons across" variables you never directly measured.

## State Transition Matrix $F$

Encodes the motion model. For constant-velocity motion with timestep $dt$:

$$
F = \begin{bmatrix} 1 & dt \\ 0 & 1 \end{bmatrix}
\qquad \text{so that} \qquad
\mathbf{x}_{pred} = F\mathbf{x} = \begin{bmatrix} \text{pos} + \text{vel}\cdot dt \\ \text{vel} \end{bmatrix}
$$

This is the matrix version of "push the estimate forward using what I know about how the
system behaves" from [[Predict-Update Cycle]].

## Measurement Matrix $H$

Maps the full state down to *what the sensor actually observes*. If a sensor only measures
position (not velocity directly):

$$
H = \begin{bmatrix} 1 & 0 \end{bmatrix}
$$

so $H\mathbf{x}_{pred}$ extracts just the position component to compare against the raw
measurement $z$.

## Full Cycle (matrix form)

**Predict:**
$$
\mathbf{x}_{pred} = F\mathbf{x}, \qquad P_{pred} = FPF^T + Q
$$

**Update:**
$$
K = P_{pred}H^T(HP_{pred}H^T + R)^{-1}
$$
$$
\mathbf{x} \leftarrow \mathbf{x}_{pred} + K(z - H\mathbf{x}_{pred})
$$
$$
P \leftarrow (I-KH)P_{pred}
$$

Same shapes, same intuition as [[Kalman Gain]] and [[Predict-Update Cycle]] — just matrices
instead of scalars, and $K$ is now a matrix that can route corrections from one measured
variable into corrections on other, unmeasured variables via the off-diagonal covariance
terms.

## Why This Matters for Computer Vision

Tracking a bounding box, keypoint, or camera pose usually means tracking position *and*
motion (velocity, sometimes acceleration) jointly, while only ever measuring position-like
quantities per frame (detections, feature matches). The covariance matrix is what lets the
filter smoothly infer velocity from a sequence of noisy position-only detections. See
[[Applications in Computer Vision]] for concrete pipelines.

## Related Notes

- [[Statistical Foundations]] — covariance and joint Gaussians, the basis of the $P$ matrix
- [[Mathematical Derivation]] — where these matrix equations come from
- [[Extended Kalman Filter]] — what to do when $F$ or $H$ are nonlinear functions, not matrices
- [[Applications in Computer Vision]] — object tracking / SLAM use cases
