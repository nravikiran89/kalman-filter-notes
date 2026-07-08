---
tags: [kalman-filter, derivation, math]
---

# Mathematical Derivation

*Part of the [[Kalman Filter MOC|Kalman Filter Map of Content]]. Formalizes [[Kalman Gain]]
and [[Predict-Update Cycle]]. Uses the definitions in [[Statistical Foundations]]
(independence, variance addition, unbiasedness, Bayes' rule) throughout.*

This note derives *why* the equations used elsewhere take the form they do, rather than just
stating them.

## Setup

Assume two independent, unbiased Gaussian estimates of the same true value $x$:

$$
\hat{x}_1 \sim \mathcal{N}(x, \sigma_1^2), \qquad \hat{x}_2 \sim \mathcal{N}(x, \sigma_2^2)
$$

We want the **best linear unbiased combination**:

$$
\hat{x} = w_1 \hat{x}_1 + w_2 \hat{x}_2, \qquad w_1 + w_2 = 1 \text{ (unbiasedness)}
$$

## Minimizing Variance

Since the estimates are independent:

$$
\mathrm{Var}(\hat{x}) = w_1^2 \sigma_1^2 + w_2^2 \sigma_2^2 = w_1^2 \sigma_1^2 + (1-w_1)^2 \sigma_2^2
$$

Take the derivative with respect to $w_1$ and set to zero:

$$
2w_1 \sigma_1^2 - 2(1-w_1)\sigma_2^2 = 0 \;\;\Rightarrow\;\; w_1 = \frac{\sigma_2^2}{\sigma_1^2+\sigma_2^2}
$$

If we let $\hat{x}_1 = x_{pred}$ (variance $\sigma_{pred}^2$) and $\hat{x}_2 = z$ (variance
$\sigma_{meas}^2$), then substituting and simplifying:

$$
\hat{x} = x_{pred} + \underbrace{\frac{\sigma_{pred}^2}{\sigma_{pred}^2+\sigma_{meas}^2}}_{K}(z - x_{pred})
$$

This is exactly the [[Kalman Gain|Kalman gain]] update — it *falls out* of minimizing variance
under independence and unbiasedness. Nothing is assumed about the gain's form; it's derived.

Plugging the optimal $w_1$ back into the variance expression gives:

$$
\sigma_{new}^2 = (1-K)\,\sigma_{pred}^2 = \frac{\sigma_{pred}^2 \sigma_{meas}^2}{\sigma_{pred}^2+\sigma_{meas}^2}
$$

which is always $\le \min(\sigma_{pred}^2, \sigma_{meas}^2)$ — formal proof that fusing two
independent estimates never hurts.

## The Predict Step

If the true state evolves as $x_k = x_{k-1} + w$, where $w \sim \mathcal{N}(0, Q)$ is process
noise independent of the previous estimate:

$$
x_{pred} = x_{k-1}, \qquad \sigma_{pred}^2 = \mathrm{Var}(x_{k-1}) + \mathrm{Var}(w) = \sigma_{k-1}^2 + Q
$$

Variance of independent random variables adds — this is the entire justification for
"uncertainty grows by $Q$ every predict step."

## Generalizing to Vectors and Matrices

Replace scalars with:

| Scalar | Vector/Matrix form | Meaning |
|---|---|---|
| $x$ | $\mathbf{x}$ | state vector |
| $\sigma^2$ | $P$ | covariance matrix |
| model $f$ | matrix $F$ | state transition matrix |
| $Q$ | $Q$ (matrix) | process noise covariance |
| sensor reads state directly | $H$ | measurement matrix (maps state → expected measurement) |
| $R$ | $R$ (matrix) | measurement noise covariance |
| $K$ | $K$ (matrix) | Kalman gain matrix |

**Predict:**
$$
\mathbf{x}_{pred} = F\mathbf{x}_{k-1}, \qquad P_{pred} = FP_{k-1}F^T + Q
$$

**Update:**
$$
K = P_{pred}H^T(HP_{pred}H^T + R)^{-1}
$$
$$
\mathbf{x}_k = \mathbf{x}_{pred} + K(\mathbf{z} - H\mathbf{x}_{pred})
$$
$$
P_k = (I - KH)P_{pred}
$$

Every one of these is the exact same variance-minimization argument as the scalar case,
just carried out with matrix calculus (minimizing the trace of $P_k$ w.r.t. $K$). See
[[Multivariate Kalman Filter]] for what each matrix physically represents in a tracking
problem.

## Why "Optimal"

Because $K$ was derived by directly minimizing posterior variance (not assumed), under the
stated assumptions (linear, Gaussian, unbiased, independent noise) the Kalman filter is
provably the **minimum mean-squared-error linear estimator** — this is the Gauss-Markov /
BLUE (Best Linear Unbiased Estimator) result applied recursively over time.

## Related Notes

- [[Statistical Foundations]] — the mean/variance/independence/Bayes' rule facts used above
- [[Kalman Gain]] — the intuitive, non-derived version of this result
- [[Multivariate Kalman Filter]] — applying these matrix equations to a real tracking problem
- [[Extended Kalman Filter]] — what breaks when $f$ or $H$ are nonlinear, and the fix (linearization)
