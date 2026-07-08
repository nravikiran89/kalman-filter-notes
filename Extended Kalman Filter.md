---
tags: [kalman-filter, ekf, nonlinear]
---

# Extended Kalman Filter (EKF)

*Part of the [[Kalman Filter MOC|Kalman Filter Map of Content]]. Assumes familiarity with
[[Multivariate Kalman Filter]].*

## The Problem

The standard Kalman filter assumes the motion model $F$ and measurement model $H$ are
**linear** matrices. Most real systems aren't:

- A camera projecting 3D points to 2D pixels involves a nonlinear projection (perspective
  divide).
- Motion with turning/rotation (e.g. a car following a curved path) is nonlinear in the
  state.
- Range-and-bearing sensors (radar, some SLAM front-ends) measure nonlinear functions of
  position.

If you naively push a Gaussian through a nonlinear function, the result generally **isn't**
Gaussian anymore — breaking the closure property described in [[Statistical Foundations]]#6,
which is the core assumption behind everything in [[Mathematical Derivation]].

## The Fix: Linearize Around the Current Estimate

The EKF keeps the exact same predict/update structure from [[Predict-Update Cycle]], but
replaces the constant matrices $F$ and $H$ with **local linear approximations** — Jacobians
of the nonlinear functions, evaluated at the current best estimate:

$$
\mathbf{x}_{pred} = f(\mathbf{x}) \quad\text{(apply the true nonlinear model directly)}
$$
$$
F \approx \left.\frac{\partial f}{\partial \mathbf{x}}\right|_{\mathbf{x}}
\qquad
H \approx \left.\frac{\partial h}{\partial \mathbf{x}}\right|_{\mathbf{x}_{pred}}
$$

The *state* is propagated with the real nonlinear function $f$ (so the mean stays accurate),
but the *uncertainty* (covariance) is propagated using the linear approximation $F$, because
propagating a full covariance through an arbitrary nonlinear function has no closed form.

Everything else — the gain formula, the update equations — is identical to
[[Multivariate Kalman Filter]], just with $F$ and $H$ recomputed at every single timestep
instead of being fixed matrices.

## Intuition for Why This Works (and When It Doesn't)

Think of it as **zooming in enough that a curve looks like a straight line**. If the
nonlinearity is mild relative to how uncertain you are (small $P$, gentle curvature), the
linear approximation is nearly exact and the EKF behaves almost like a true Kalman filter.

It breaks down when:
- Uncertainty is large (you're approximating over a wide region where the curve bends a lot)
- The nonlinearity is severe (sharp curvature, discontinuities)

In those cases the EKF's estimate can become biased or even diverge — this is the
motivation for the Unscented Kalman Filter (propagates a small set of sample points through
the *true* nonlinear function instead of linearizing) or particle filters (drop the Gaussian
assumption entirely).

## Rule of Thumb

- Linear system → plain [[Multivariate Kalman Filter|Kalman Filter]]
- Mildly nonlinear, well-behaved → EKF (cheap, usually good enough)
- Highly nonlinear or multi-modal belief → Unscented Kalman Filter or particle filter

## Relevance to Computer Vision

Almost all vision-based tracking is nonlinear somewhere (camera projection, rotations in
3D pose, feature-based bearing measurements), so EKF (or its cousins) — not the plain linear
filter — is what actually ships in most visual tracking / SLAM systems. See
[[Applications in Computer Vision]].

## Related Notes

- [[Multivariate Kalman Filter]] — the linear filter this extends
- [[Mathematical Derivation]] — the linear-Gaussian assumptions being relaxed here
- [[Applications in Computer Vision]] — where EKF actually shows up in vision pipelines
