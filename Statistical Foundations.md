---
tags: [kalman-filter, statistics, foundations]
---

# Statistical Foundations

*Part of the [[Kalman Filter MOC|Kalman Filter Map of Content]]. Prerequisite background for
[[Intuition]], [[Kalman Gain]], and [[Mathematical Derivation]].*

The Kalman filter is really just applied statistics. This note collects the specific
definitions it leans on, so the other notes can use them without re-deriving each time.

## 1. Random Variable

A quantity whose value isn't fixed but drawn from some distribution of possible values —
e.g. "the sensor's reading" or "the true position at time $t$." The Kalman filter treats the
true state *and* every measurement as random variables, even though the true state is a
single fixed number at any instant — the randomness models our **uncertainty about it**, not
physical randomness in the world.

## 2. Mean / Expectation

$$
\mu = E[x]
$$

The average value you'd get if you could sample the random variable infinitely many times —
the "best single-number guess." In every Kalman filter note this is the thing called
$x$, $\hat{x}$, or $\mathbf{x}$: the current best estimate.

## 3. Variance & Standard Deviation

$$
\sigma^2 = E[(x-\mu)^2]
$$

Variance measures spread — how far values typically land from the mean. Standard deviation
$\sigma = \sqrt{\sigma^2}$ is the same idea in the original units (e.g. meters, not
meters²), which is why plots of uncertainty usually show $\pm\sigma$ bands.

**This is literally what "uncertainty" means throughout [[Intuition]] and
[[Predict-Update Cycle]]** — a small $\sigma^2$ is a confident estimate, a large one is not.

Key algebraic fact used constantly in [[Mathematical Derivation]]: for **independent**
random variables, variances add:

$$
\mathrm{Var}(x + y) = \mathrm{Var}(x) + \mathrm{Var}(y) \quad \text{(if independent)}
$$

This single fact is *why* uncertainty grows by exactly $+Q$ during every predict step.

## 4. Covariance

$$
\mathrm{Cov}(x,y) = E[(x-\mu_x)(y-\mu_y)]
$$

Measures how two variables move together:

- Positive covariance → when one is above its mean, the other tends to be too
- Negative covariance → when one is above its mean, the other tends to be below
- Zero covariance → no linear relationship

**Correlation** is covariance normalized to $[-1, 1]$:
$\rho = \mathrm{Cov}(x,y) / (\sigma_x \sigma_y)$, which makes the strength of the
relationship comparable across different units/scales.

This is the concept behind the off-diagonal terms in the covariance matrix $P$ in
[[Multivariate Kalman Filter]] — e.g. why a position measurement can also correct a velocity
estimate.

## 5. Independence vs. Uncorrelated

Independent variables are always uncorrelated, but *not* the reverse in general (uncorrelated
variables can still be dependent in a nonlinear way). The Kalman filter's clean variance-adds
and covariance-matrix machinery specifically relies on **independence** of noise terms
(process noise, measurement noise, and prior estimate are all assumed mutually independent).

## 6. The Gaussian (Normal) Distribution

$$
p(x) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)
$$

Fully described by just two numbers: mean $\mu$ and variance $\sigma^2$. This is what makes
it so convenient — the Kalman filter never needs to track an entire probability curve,
just these two numbers (or a vector mean + covariance matrix in the multivariate case).

### Why Gaussians specifically? (closure properties)

The Kalman filter relies on two special facts about Gaussians that are *not* true for most
other distributions:

1. **Linear combinations of Gaussians are Gaussian.** If $x \sim \mathcal{N}(\mu_1,\sigma_1^2)$
   and $y \sim \mathcal{N}(\mu_2,\sigma_2^2)$ are independent, then $ax+by$ is also Gaussian
   with mean $a\mu_1+b\mu_2$ and variance $a^2\sigma_1^2+b^2\sigma_2^2$. This is exactly what
   justifies the **predict** step ($x_{pred}=Fx$ stays Gaussian).
2. **The product of two Gaussian likelihoods is (proportional to) a Gaussian.** This is what
   justifies the **update** step — fusing a Gaussian prior with a Gaussian measurement
   likelihood yields a new Gaussian posterior, with exactly the mean/variance formulas in
   [[Kalman Gain]].

Without these two properties, "predict" and "update" would each turn the belief into some
more complicated, harder-to-represent distribution — this is precisely the problem that
motivates particle filters for non-Gaussian cases (see [[Extended Kalman Filter]] for the
related issue of nonlinear models breaking Gaussianity).

## 7. Joint Gaussians & the Covariance Matrix

For a vector of correlated variables (e.g. position and velocity), the multivariate Gaussian
is described by a mean **vector** and a covariance **matrix**:

$$
\mathbf{x} \sim \mathcal{N}(\boldsymbol{\mu}, P), \qquad
P = \begin{bmatrix}\sigma_1^2 & \mathrm{Cov}(x_1,x_2)\\ \mathrm{Cov}(x_1,x_2) & \sigma_2^2\end{bmatrix}
$$

This is exactly the $P$ matrix used throughout [[Multivariate Kalman Filter]]. Geometrically,
a 2D Gaussian's uncertainty is an ellipse (not a circle) whenever the covariance is nonzero —
tilted according to the correlation between variables.

## 8. Conditional Probability & Bayes' Rule

$$
P(x \mid z) = \frac{P(z\mid x)\,P(x)}{P(z)}
$$

The Kalman filter is a special-case, closed-form solution to recursive **Bayesian
filtering**:

- $P(x)$ — the *prior* belief, i.e. the output of the predict step
- $P(z \mid x)$ — the *likelihood* of seeing this measurement given a hypothetical true state
  (governed by the measurement noise $R$)
- $P(x \mid z)$ — the *posterior* belief after the update step

Framed this way, [[Predict-Update Cycle]] is literally "propagate the prior forward in time,
then apply Bayes' rule with the new measurement's likelihood." The Kalman filter equations
are what Bayes' rule reduces to when every distribution involved is Gaussian and every model
is linear (see [[Mathematical Derivation]] for the algebra).

## 9. Bias and Unbiasedness

An estimator is **unbiased** if $E[\hat{x}] = x_{true}$ — no systematic over/under-estimation
on average. The derivation in [[Mathematical Derivation]] explicitly constrains
$w_1 + w_2 = 1$ to preserve unbiasedness, which is why the Kalman gain weights always sum to 1
(one term is $K$, the other is $1-K$).

## Related Notes

- [[Intuition]] — where mean/variance first appear as "best guess" and "confidence"
- [[Kalman Gain]] — variance-weighted averaging, built directly on §3–§4 above
- [[Mathematical Derivation]] — uses §3, §6, §9 explicitly to derive the gain formula
- [[Multivariate Kalman Filter]] — covariance matrix (§7) in a real tracking state
- [[Extended Kalman Filter]] — what breaks when nonlinearity destroys the Gaussian closure
  property from §6
