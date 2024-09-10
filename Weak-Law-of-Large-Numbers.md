### Weak Law of Large Numbers

1. **Weak Law of Large Numbers (WLLN)**:
* The WLLN tells us that as we take larger and larger samples, the sample average (mean) of those random variables will [converge in probability](https://github.com/chanchishing/Statistics-Class/wiki/Convergence-in-Probability-and-Convergence-in-Distribution) to the true expected value (mean) of the underlying distribution.
* Mathematically, if $\{X_1, X_2, \dots, X_n\}$ are independent and identically distributed (i.i.d.) random variables with expected value $\mu = \mathbb{E}[X_i]$, then:

$$
\lim_{n \to \infty} P\left(\left|\frac{1}{n}\sum_{i=1}^{n} X_i - \mu \right| > \epsilon\right) = 0 \quad \text{for any } \epsilon > 0.
$$

* In simpler terms, as you collect more and more data (larger $n$), the probability that your sample average $\frac{1}{n} \sum_{i=1}^{n} X_i$ is far from the true mean $\mu$ (by more than $\epsilon$) goes to zero. This means the sample average becomes a very reliable estimate of the true mean as $n$ increases.

2. **Connecting to Convergence in Probability**:
* The WLLN is actually a specific case of convergence in probability!
* If we let $\overline{X_n} = \frac{1}{n}\sum_{i=1}^{n} X_i$, then the WLLN says:

$$
    \lim_{n \to \infty} P(|\overline{X_n} - \mu| > \epsilon) = 0 \quad \text{for any } \epsilon > 0.
$$

* This is exactly the definition of convergence in probability, where $\overline{X_n}$ (the sample mean) converges in probability to $\mu$ (the true mean).

* The WLLN guarantees that with a large enough sample size, the average of sample will be close to the true average with high probability.
