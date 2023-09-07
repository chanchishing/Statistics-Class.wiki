## Scenario 1
* Suppose that $𝖷_{𝟣,𝟣}, 𝖷_{𝟣,𝟤}, ..., 𝖷_{𝟣,𝗇𝟣}$ is a random sample of size $𝗇_𝟣$ from the normal distribution (or $n_1\ge30$) with mean $\mu_1$ and variance $σ_1^2$.

* Suppose that $𝖷_{2,𝟣}, 𝖷_{2,𝟤}, ..., 𝖷_{2,𝗇2}$ is a random sample of size $𝗇_2$ from the normal distribution (or $n_2\ge30$) with mean $\mu_2$ and variance $σ_2^2$.

* Suppose that $\sigma_1^2$ and $\sigma_2^2$ are known and that the samples are independent.

The difference between population mean ($\mu_1-\mu_2$) can be estimated by $\bar{X_1}-\bar{X_2}$.

It can also be shown that the distribution of difference of sample mean $\bar{X_1}-\bar{X_2}$ follows a Normal Distribution with parameters as below

$$
\bar{X_1}-\bar{X_2} \sim N(\mu_1-\mu_2,{\frac {\sigma_1^2}{n_1}+\frac {\sigma_2^2}{n_2}})
$$

Therefore the Confidence Interval of $\mu_1-\mu_2$ is (if the given conditions is satisfied)

$$
\bar{X_1}-\bar{X_2} \pm \sqrt{\frac {\sigma_1^2}{n_1}+\frac {\sigma_2^2}{n_2}}
$$