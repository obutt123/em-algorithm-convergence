# EM Algorithm Convergence Proof

Mathematical derivation showing that the log-likelihood never decreases across iterations of the Expectation-Maximization (EM) algorithm.

## Key Result

For observed data \(x\), latent variables \(z\), and parameters \(\theta_t, \theta_{t+1}\):

$$
\log p(x; \theta_{t+1}) - \log p(x; \theta_t)
= \underbrace{\left[ Q(\theta_{t+1}; \theta_t) - Q(\theta_t; \theta_t) \right]}_{\ge 0 \text{ (M-step)}}
+ \underbrace{KL\!\left(p(z|x;\theta_t) \,\|\, p(z|x;\theta_{t+1})\right)}_{\ge 0 \text{ (KL divergence)}}
\ge 0
$$

Therefore, the marginal log-likelihood is monotonically non-decreasing:

$$
\log p(x; \theta_{t+1}) \ge \log p(x; \theta_t)
$$

## Contents

- `PROOF.md` — Complete step-by-step derivation (ELBO decomposition, E-step, M-step, and KL identity).

## Notation

- \(x\): observed data
- \(z\): latent / unobserved variable
- \(\theta\): model parameters
- \(Q(\theta; \theta_t) = \mathbb{E}_{z \mid x; \theta_t}[\log p(x, z; \theta)]\): expected complete-data log-likelihood