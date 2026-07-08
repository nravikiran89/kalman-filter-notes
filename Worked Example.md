---
tags: [kalman-filter, example]
---

# Worked Example — Tracking 1D Position

*Part of the [[Kalman Filter MOC|Kalman Filter Map of Content]]. Uses the equations from
[[Predict-Update Cycle]] and [[Kalman Gain]].*

Scenario: tracking a robot moving along a line. We believe it stays roughly still between
readings (a toy model — no velocity term yet; see [[Multivariate Kalman Filter]] for adding
velocity).

## Step 0 — Initial Belief

$$x_0 = 10, \quad \sigma_0^2 = 4$$

Fairly unsure — could plausibly be anywhere from ~6 to ~14.

## Step 1

**Predict** (process noise $Q = 2$):
$$x_{pred} = 10 \qquad \sigma_{pred}^2 = 4 + 2 = 6$$

**Measure**: sensor reads $z = 13$, measurement noise $R = 3$

**Update**:
$$K = \frac{6}{6+3} = 0.67$$
$$x_1 = 10 + 0.67(13 - 10) = 12$$
$$\sigma_1^2 = (1 - 0.67)(6) \approx 2$$

Estimate moved most of the way toward the sensor (0.67 weight), because the sensor was more
trustworthy ($R=3$) than the grown prediction ($\sigma_{pred}^2=6$). Uncertainty dropped from
6 to 2 — lower than *either* input alone (4 or 3).

## Step 2

**Predict** (same $Q = 2$):
$$x_{pred} = 12 \qquad \sigma_{pred}^2 = 2 + 2 = 4$$

**Measure**: sensor reads $z = 11$, $R = 3$

**Update**:
$$K = \frac{4}{4+3} \approx 0.57$$
$$x_2 = 12 + 0.57(11-12) \approx 11.43$$
$$\sigma_2^2 = (1-0.57)(4) \approx 1.72$$

Notice uncertainty is converging (2 → 1.72) even though it briefly grows every predict step.
As long as measurements keep arriving, the steady-state uncertainty settles to a fixed point
determined by the ratio of $Q$ to $R$ — this fixed point is what the **Riccati equation**
converges to in the full derivation ([[Mathematical Derivation]]).

## Step 3 — What if the Sensor Drops Out?

Suppose no measurement arrives at step 3 (sensor failure).

**Predict only**:
$$x_{pred} = 11.43 \qquad \sigma_{pred}^2 = 1.72 + 2 = 3.72$$

No update happens, so this *becomes* the new estimate and uncertainty for step 3. If the
dropout continues for $n$ steps, uncertainty grows by roughly $n \times Q$ — unbounded drift
until a measurement returns. This is exactly the GPS-loss scenario described in
[[Applications in Computer Vision]].

## Takeaway From the Numbers

- The gain $K$ isn't fixed — it moved from 0.67 to 0.57 as relative confidences shifted.
- Uncertainty shrinks on update, grows on predict, and (with regular measurements) trends
  toward a steady state.
- A missed measurement doesn't break the filter — it just means you're temporarily running
  on the model alone, with growing uncertainty, exactly as expected.

## Related Notes

- [[Predict-Update Cycle]] — the general form of what's happening each step here
- [[Kalman Gain]] — why K moves the way it does
- [[Multivariate Kalman Filter]] — extending this to position *and* velocity
