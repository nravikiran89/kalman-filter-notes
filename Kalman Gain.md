---
tags: [kalman-filter, kalman-gain]
---

# Kalman Gain

*Part of the [[Kalman Filter MOC|Kalman Filter Map of Content]]. Builds on [[Intuition]]#3
and the variance/covariance definitions in [[Statistical Foundations]].*

## What It Is

The Kalman gain $K$ is the "trust dial" of the filter. At every update step it answers one
question: **when my prediction and my measurement disagree, how much should I move toward
the measurement?**

$$
K = \frac{\sigma_{pred}^2}{\sigma_{pred}^2 + \sigma_{meas}^2}
$$

- $\sigma_{pred}^2$ — variance (uncertainty) of the prediction
- $\sigma_{meas}^2$ — variance (uncertainty) of the measurement / sensor

$K$ always lands in $[0, 1]$ because it's a ratio of one variance to a sum of two
non-negative variances.

## Applying the Gain

$$
x_{new} = x_{pred} + K \,(z - x_{pred})
$$

$$
\sigma_{new}^2 = (1 - K)\,\sigma_{pred}^2
$$

The term $(z - x_{pred})$ is the **innovation** (or *residual*) — the gap between what you
expected and what you observed. $K$ scales how much of that gap you actually pull into your
new estimate.

## Limiting Behavior (the part worth memorizing)

| Condition | K → | Interpretation |
|---|---|---|
| Sensor very noisy ($\sigma_{meas}^2 \to \infty$) | 0 | Ignore the sensor, trust the model |
| Prediction very noisy ($\sigma_{pred}^2 \to \infty$) | 1 | Ignore the model, trust the sensor |
| Both equally uncertain | 0.5 | Split the difference evenly |
| Sensor noise → 0 (perfect sensor) | 1 | Snap directly to the measurement |
| Prediction noise → 0 (perfect model) | 0 | Never let a noisy sensor perturb a known-good estimate |

## Why It's Not Just "Averaging"

A plain average would use $K = 0.5$ always. The Kalman gain is a **variance-weighted**
average — it automatically shifts trust toward whichever source is currently more reliable,
timestep by timestep. This is what lets the filter behave sensibly even as sensor quality or
model confidence changes over time (e.g. GPS dropping out temporarily — see
[[Applications in Computer Vision]]).

## In the Multivariate Case

$K$ becomes a matrix:

$$
K = P_{pred} H^T (H P_{pred} H^T + R)^{-1}
$$

Same intuition, more moving parts — see [[Multivariate Kalman Filter]] for what each symbol
means and [[Mathematical Derivation]] for where this comes from.

## Related Notes

- [[Statistical Foundations]] — variance/covariance definitions this note builds on
- [[Intuition]] — the plain-language version of this idea
- [[Predict-Update Cycle]] — where the gain is computed and applied
- [[Worked Example]] — see the gain computed numerically, step by step
- [[Mathematical Derivation]] — derivation of the gain formula via minimizing posterior variance
