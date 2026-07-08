---
tags: [kalman-filter, predict-update]
---

# Predict-Update Cycle

*Part of the [[Kalman Filter MOC|Kalman Filter Map of Content]]. Builds on [[Intuition]]#4.*

Every Kalman filter timestep runs the same two-phase loop. Understanding this rhythm — grow,
then shrink — is more important than memorizing the equations.

## Phase 1 — Predict (a.k.a. Time Update)

Use the **motion / process model** to push the last estimate forward to the current time,
*before* looking at any new sensor data.

1D form:
$$
x_{pred} = f(x_{prev}) \qquad \sigma_{pred}^2 = \sigma_{prev}^2 + Q
$$

- $f$ is your model of how the state evolves (e.g. "position += velocity × dt")
- $Q$ is **process noise** — the uncertainty you *add* because the model is imperfect
  (unmodeled forces, discretization error, the world just being messy)

**Uncertainty always grows in this phase.** You haven't gained any new information — you've
only extrapolated, and extrapolation compounds error.

## Phase 2 — Update (a.k.a. Measurement Update / Correct)

Incorporate a new sensor reading $z$ to pull the prediction back toward reality.

1. Compute the innovation: $y = z - x_{pred}$
2. Compute the [[Kalman Gain|Kalman gain]]: $K = \dfrac{\sigma_{pred}^2}{\sigma_{pred}^2 + R}$
3. Correct the estimate: $x_{new} = x_{pred} + K y$
4. Shrink the uncertainty: $\sigma_{new}^2 = (1-K)\,\sigma_{pred}^2$

- $R$ is **measurement noise** — how much you distrust the sensor itself

**Uncertainty always shrinks in this phase** (or stays the same in the degenerate case of an
infinitely noisy sensor) — you just added independent information.

## The Full Rhythm

```
        PREDICT              UPDATE              PREDICT              UPDATE
  belief ----------> prior ----------> posterior ----------> prior ----------> posterior
 (grows uncertainty)              (shrinks uncertainty)
```

This is a continuous breathing pattern: grow → shrink → grow → shrink. If you ever see
uncertainty grow during an *update* step or shrink during a *predict* step, something in the
model is wrong (e.g. negative process noise).

## What Happens if You Skip a Phase?

- **Skip predict** (e.g. measurements come in but you never advance time): fine if the true
  state doesn't change between measurements, otherwise the estimate lags behind reality.
- **Skip update** (e.g. a sensor dropout): the filter keeps predicting blind. Uncertainty
  keeps growing unchecked until a measurement arrives again — this is expected and correct
  behavior, not a bug (see the GPS-dropout scenario in
  [[Applications in Computer Vision]]).

## Related Notes

- [[Kalman Gain]] — the mechanics of step 2 above
- [[Worked Example]] — numeric walkthrough of predict then update
- [[Multivariate Kalman Filter]] — the matrix version of these same two phases
- [[Mathematical Derivation]] — full derivation of both phases' equations
