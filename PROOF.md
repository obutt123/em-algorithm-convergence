# Proof of Log-Likelihood Monotonicity in EM

## 1. Complete-Data Decomposition

For any parameter \(\theta\) and latent variable \(z\):

$$
p(x; \theta) = \frac{p(x, z; \theta)}{p(z \mid x; \theta)}
$$

Taking logs:

$$
\log p(x; \theta) = \log p(x, z; \theta) - \log p(z \mid x; \theta)
$$

## 2. ELBO and KL Decomposition

Let \(q(z)\) be any distribution over \(z\). Multiply and divide inside the log by \(q(z)\):

$$
\log p(x; \theta)
= \mathbb{E}_{q(z)} \left[ \log \frac{p(x, z; \theta)}{q(z)} \right]
+ \mathbb{E}_{q(z)} \left[ \log \frac{q(z)}{p(z \mid x; \theta)} \right]
$$

Define the Evidence Lower Bound (ELBO):

$$
\mathcal{L}(q, \theta) = \mathbb{E}_{q(z)} \left[ \log \frac{p(x, z; \theta)}{q(z)} \right]
$$

The second term is the Kullback-Leibler divergence:

$$
KL\big(q(z) \,\|\, p(z \mid x; \theta)\big) \ge 0
$$

Thus:

$$
\log p(x; \theta) = \mathcal{L}(q, \theta) + KL\big(q(z) \,\|\, p(z \mid x; \theta)\big)
$$

## 3. E-Step

Choose \(q(z) = p(z \mid x; \theta_t)\). Then:

$$
KL\big(p(z \mid x; \theta_t) \,\|\, p(z \mid x; \theta_t)\big) = 0
$$

so the lower bound is tight:

$$
\log p(x; \theta_t) = \mathcal{L}(q, \theta_t)
$$

## 4. M-Step

Fix \(q(z) = p(z \mid x; \theta_t)\) and maximize \(\mathcal{L}(q, \theta)\) over \(\theta\). Since the entropy term \(-\mathbb{E}_q[\log q(z)]\) does not depend on \(\theta\), this is equivalent to maximizing:

$$
Q(\theta; \theta_t) = \mathbb{E}_{z \mid x; \theta_t} \big[ \log p(x, z; \theta) \big]
$$

$$
\theta_{t+1} = \arg\max_\theta Q(\theta; \theta_t)
$$

Hence:

$$
Q(\theta_{t+1}; \theta_t) \ge Q(\theta_t; \theta_t)
$$

## 5. Monotonicity of Log-Likelihood

At \(\theta_{t+1}\) with fixed \(q(z) = p(z \mid x; \theta_t)\):

$$
\log p(x; \theta_{t+1})
= \mathcal{L}(q, \theta_{t+1}) + KL\big(p(z \mid x; \theta_t) \,\|\, p(z \mid x; \theta_{t+1})\big)
$$

At \(\theta_t\):

$$
\log p(x; \theta_t)
= \mathcal{L}(q, \theta_t) + 0
$$

Subtracting:

$$
\log p(x; \theta_{t+1}) - \log p(x; \theta_t)
= \left[ Q(\theta_{t+1}; \theta_t) - Q(\theta_t; \theta_t) \right]
+ KL\big(p(z \mid x; \theta_t) \,\|\, p(z \mid x; \theta_{t+1})\big)
$$

## 6. Conclusion

- \(Q(\theta_{t+1}; \theta_t) - Q(\theta_t; \theta_t) \ge 0\) by the M-step maximization.
- \(KL(\cdot \| \cdot) \ge 0\) by Gibbs' inequality.

Therefore:

$$
\log p(x; \theta_{t+1}) - \log p(x; \theta_t) \ge 0
$$

which proves that the log-likelihood never decreases during EM iterations.