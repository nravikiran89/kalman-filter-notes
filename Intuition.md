---
tags: [kalman-filter, intuition]
---

# Kalman Filter — Intuition Notes

*Part of the [[Kalman Filter MOC|Kalman Filter Map of Content]]. See also: [[Kalman Gain]], [[Predict-Update Cycle]], [[Worked Example]], [[Multivariate Kalman Filter]].*

## 1. The Core Problem

You want to know the true state of something (position, velocity, temperature...)
but you never get to observe it directly. You only have two imperfect sources of information:

1. **A prediction** — "based on what I knew before and how the system behaves, it should be about here."
2. **A measurement** — "my sensor says it's about here."

Both are *guesses*, and both are wrong by some amount. The Kalman filter is a recipe for
combining these two noisy guesses into a single estimate that is better than either one alone.

The key intuition: **never trust one source completely — blend them, weighted by how much you trust each.**

## 2. Everything Is a Gaussian (mean + uncertainty)

*For the underlying definitions (mean, variance, Gaussian distribution), see
[[Statistical Foundations]].*

The Kalman filter represents belief about the state not as a single number, but as a
**Gaussian distribution**: a mean (best guess) and a variance (how unsure you are).

- Narrow bell curve → low variance → confident guess
- Wide bell curve → high variance → unreliable guess

This is the trick that makes everything else work: uncertainty is a first-class number you
carry around and update, not an afterthought.

## 3. The Weighted-Average Intuition (1D case)

*Full derivation and edge cases: [[Kalman Gain]].*

Suppose you have two estimates of the same quantity:

- Prediction: mean `x_pred`, variance `σ_pred²`
- Measurement: mean `z`, variance `σ_meas²`

The Kalman filter fuses them as a **variance-weighted average**:

```
x_new = x_pred + K * (z - x_pred)

K = σ_pred² / (σ_pred² + σ_meas²)
```

- `K` is the **Kalman gain** — a number between 0 and 1.
- `(z - x_pred)` is the **innovation** — how surprised you are by the new measurement.
- `K` decides how much of that surprise to actually incorporate.

Intuition for K:
- If the sensor is very noisy (`σ_meas²` huge) → K → 0 → mostly ignore the measurement, trust the prediction.
- If the prediction is very uncertain (`σ_pred²` huge) → K → 1 → mostly trust the measurement.
- K is literally "the fraction of my uncertainty that belongs to the prediction."

The new uncertainty always **shrinks**:

```
σ_new² = (1 - K) * σ_pred²
```

Combining two guesses is always at least as good as either guess alone — this is the
mathematical reason Kalman filters "work": fusing independent uncertain information reduces uncertainty.

## 4. The Predict → Update Cycle

*Expanded with equations: [[Predict-Update Cycle]].*

Every step of the filter has two phases:

**Predict** (use your model of how the system evolves):
- Push the estimate forward in time using the motion/process model.
- Uncertainty **grows** here, because the model isn't perfect and time adds drift
  (e.g. process noise from wind, friction, unmodeled forces).

**Update** (incorporate a new measurement):
- Compare the prediction to the actual sensor reading (the innovation).
- Blend them using the Kalman gain.
- Uncertainty **shrinks** here, because you just got new information.

So uncertainty breathes: it grows during predict, shrinks during update, over and over.
This is the whole rhythm of the filter.

```
        PREDICT              UPDATE              PREDICT              UPDATE
  belief ----------> prior ----------> posterior ----------> prior ----------> posterior
 (grows uncertainty)              (shrinks uncertainty)
```

## 5. Worked Numeric Example (tracking 1D position)

A full step-by-step numeric walkthrough (and a second, multi-step version) lives in
[[Worked Example]]. Short version:

1. Prior belief: `x = 10`, `σ² = 4` (fairly unsure)
2. Predict one step forward (say it should stay at 10, but add process noise `Q = 2`):
   `x_pred = 10`, `σ_pred² = 4 + 2 = 6`
3. Sensor reads `z = 13` with noise `σ_meas² = 3`
4. Kalman gain: `K = 6 / (6 + 3) = 0.67`
5. New estimate: `x_new = 10 + 0.67 * (13 - 10) = 12`
6. New uncertainty: `σ_new² = (1 - 0.67) * 6 ≈ 2`

Notice: the final estimate (12) sits closer to the measurement (13) than the prediction (10),
*because* the sensor was more trustworthy (lower variance) than the prediction at that step.
Also notice uncertainty dropped from 6 down to 2 — better than either input alone.

## 6. Extending to Multiple Dimensions

In the real (multivariate) Kalman filter:

- The single number `x` becomes a **state vector** (e.g. `[position, velocity]`).
- The single variance `σ²` becomes a **covariance matrix** `P` (captures uncertainty in
  each variable *and* how they correlate — e.g. "if velocity is overestimated, position
  is probably also overestimated").
- The scalar gain `K` becomes a **gain matrix**, computed from `P`, the process noise `Q`,
  and the measurement noise `R`.
- The core intuition is unchanged: predict forward (uncertainty grows via `Q`), then
  correct with a measurement (uncertainty shrinks via the gain), weighted by relative trust.

The beauty of using a state vector is that measuring only *position* can still improve your
estimate of *velocity*, because the covariance matrix encodes how they're linked
(e.g. from consecutive position readings you can infer speed).

Full matrix form and the reasoning behind each equation: [[Multivariate Kalman Filter]] and
[[Mathematical Derivation]]. For systems that aren't linear (most real vision/robotics
systems), see [[Extended Kalman Filter]].

## 7. Why It's "Optimal"

Under the assumptions that:
- the system is linear,
- noise is Gaussian,
- noise is unbiased (zero mean),

the Kalman filter is the **minimum-variance estimator** — no other linear combination of
prediction and measurement produces a lower-uncertainty estimate. That's why it's the
default choice, not just "a" good filter but provably the best linear one under these assumptions.

## 8. Everyday Analogies

- **Two clocks**: If you have two clocks, one usually accurate but sometimes off (measurement),
  and one that just ticks forward steadily from your last known accurate time (prediction),
  you'd trust the steady one more right after a known-good reading, and trust the checked one
  more as time passes and drift accumulates. That shifting trust *is* the Kalman gain changing.
- **GPS + wheel odometry** in a self-driving car: GPS is noisy but doesn't drift over time;
  wheel odometry (dead reckoning) is smooth but drifts. The Kalman filter continuously decides
  how much to lean on each based on their current uncertainty.
- **Asking two friends for directions**: if one is very confident and one is unsure, you weight
  the confident one more — but you still consider both, because even the unsure friend adds
  a little information.

## 9. Key Takeaways / Mental Model

- Never discard a data source completely; **fuse, weighted by confidence**.
- Track uncertainty explicitly, not just the estimate.
- Predict = model pushes estimate forward, uncertainty grows.
- Update = measurement pulls estimate toward itself, uncertainty shrinks.
- Kalman gain = "how much do I believe the new evidence vs. what I already believed."
- Covariance matrix (multivariate case) encodes correlations between state variables,
  letting one measurement improve estimates of *other*, unmeasured quantities.

## Related Notes

- [[Kalman Filter MOC|Map of Content]] — full index of this topic
- [[Statistical Foundations]] — mean, variance, covariance, Gaussians, Bayes' rule
- [[Kalman Gain]] — deep dive on the K formula and its limiting behavior
- [[Predict-Update Cycle]] — the two-phase loop with full equations
- [[Worked Example]] — numeric walkthroughs, single and multi-step
- [[Mathematical Derivation]] — where the equations come from
- [[Multivariate Kalman Filter]] — vectors, covariance matrices, matrix gain
- [[Extended Kalman Filter]] — handling nonlinear systems
- [[Applications in Computer Vision]] — object tracking, SLAM, sensor fusion use cases
