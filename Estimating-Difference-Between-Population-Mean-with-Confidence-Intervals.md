## Scenario 1
* Suppose that $𝖷_{𝟣,𝟣}, 𝖷_{𝟣,𝟤}, ..., 𝖷_{𝟣,𝗇𝟣}$ is a random sample of size $𝗇_𝟣$ from the normal distribution with mean $\mu_1$ and variance $σ_1^2$.

* Suppose that $𝖷_{2,𝟣}, 𝖷_{2,𝟤}, ..., 𝖷_{2,𝗇2}$ is a random sample of size $𝗇_2$ from the normal distribution with mean $\mu_2$ and variance $σ_2^2$.

* Suppose that **population/true variance $\sigma_1^2$ and $\sigma_2^2$ are known** and that the samples are independent.

The difference between population mean ($\mu_1-\mu_2$) can be estimated by $\overline{X_1}-\overline{X_2}$.

It can be shown that the distribution of difference of sample mean $\overline{X_1}-\overline{X_2}$ follows a Normal Distribution with parameters as below

$$
\overline{X_1}-\overline{X_2} \sim N(\mu_1-\mu_2,{\frac {\sigma_1^2}{n_1}+\frac {\sigma_2^2}{n_2}})
$$

Therefore the Confidence Interval of $\mu_1-\mu_2$ is (if the given conditions are satisfied), with $z$ is determined by required confidence interval from standard normal table

$$
\overline{X_1}-\overline{X_2} \pm z \sqrt{\frac {\sigma_1^2}{n_1}+\frac {\sigma_2^2}{n_2}}
$$

The above is also a good approximation of $\mu_1-\mu_2$ when both $n_1 \ge 30$ and $n_2 \ge 30$ when the underlying distribution is unknown and other scenario conditions are met.

&nbsp;

## Scenario 2
* Suppose that $𝖷_{𝟣,𝟣}, 𝖷_{𝟣,𝟤}, ..., 𝖷_{𝟣,𝗇𝟣}$ is a random sample of size $𝗇_𝟣$ from the normal distribution with mean $\mu_1$ and variance $σ_1^2$.

* Suppose that $𝖷_{2,𝟣}, 𝖷_{2,𝟤}, ..., 𝖷_{2,𝗇2}$ is a random sample of size $𝗇_2$ from the normal distribution with mean $\mu_2$ and variance $σ_2^2$.

* Suppose that **population/true variance $\sigma_1^2$ and $\sigma_2^2$ are known** and that the samples are independent.

The difference between population mean ($\mu_1-\mu_2$) can be estimated by $\overline{X_1}-\overline{X_2}$.

It can be shown that the distribution of difference of sample mean $\overline{X_1}-\overline{X_2}$ follows a Normal Distribution with parameters as below

$$
\overline{X_1}-\overline{X_2} \sim N(\mu_1-\mu_2,{\frac {\sigma_1^2}{n_1}+\frac {\sigma_2^2}{n_2}})
$$

Therefore the Confidence Interval of $\mu_1-\mu_2$ is (if the given conditions are satisfied), with $z$ is determined by required confidence interval from standard normal table

$$
\overline{X_1}-\overline{X_2} \pm z \sqrt{\frac {\sigma_1^2}{n_1}+\frac {\sigma_2^2}{n_2}}
$$

The above is also a good approximation of $\mu_1-\mu_2$ when both $n_1 \ge 30$ and $n_2 \ge 30$ when the underlying distribution is unknown and other scenario conditions are met.

&nbsp;
## Scenario 3
* Suppose that $𝖷_{𝟣,𝟣}, 𝖷_{𝟣,𝟤}, ..., 𝖷_{𝟣,𝗇𝟣}$ is a random sample of size $𝗇_𝟣$ from the normal distribution with mean $\mu_1$ and variance $σ_1^2$.
* Suppose that $𝖷_{2,𝟣}, 𝖷_{2,𝟤}, ..., 𝖷_{2,𝗇2}$ is a random sample of size $𝗇_2$ from the normal distribution with mean $\mu_2$ and variance $σ_2^2$.
* Suppose that $\sigma_1^2$ and $\sigma_2^2$ are unknown and that the samples are independent.
* Suppose that one or both sample sizes are small $n_1 \le 30$ and/or $n_2 \le 30$.
* Assume true variances are equal (common) i.e. $\sigma_1^2 =\sigma_2^2$

The difference between population mean ($\mu_1-\mu_2$) can be estimated by $\overline{X_1}-\overline{X_2}$.
By assuming $\sigma_1^2 =\sigma_2^2$, we can calculate a Pooled Variance $S_p^2$ based on sample variance $S_1$ and $S_2$ and sample sizes as weight. Then use the Pooled Variance to calculate the confidence interval using the t-distribution.

Pooled Variance $S_p^2$ is defined by

$$
S_p^2=\frac {(n_1-1)S_1^2+(n_2-1)S_2^2} {n_1+n_2-2}
$$

Under this scenario and assumption, it can be shown that the below distribution follows a t-distribution with degree of freedom $(n_1+n_2-2)$

$$
\frac {\overline{X_1}-\overline{X_2} -(\mu_1-\mu_2)} {\sqrt{S_p^2(\frac {1}{n_1} + \frac {1}{n_2})}}
\sim t(n_1+n_2-2)
$$

Therefore the Confidence Interval of $\mu_1-\mu_2$ is (if the given conditions are satisfied), with $t$ is determined by required confidence interval from t-distribution table with degree of freedom $(n_1+n_2-2)$

$$
\overline{X_1}-\overline{X_2} \pm t \sqrt{S_p^2(\frac {1}{n_1} + \frac {1}{n_2})}
$$

## Scenario 4
* Suppose that $𝖷_{𝟣,𝟣}, 𝖷_{𝟣,𝟤}, ..., 𝖷_{𝟣,𝗇𝟣}$ is a random sample of size $𝗇_𝟣$ from the normal distribution with mean $\mu_1$ and variance $σ_1^2$.
* Suppose that $𝖷_{2,𝟣}, 𝖷_{2,𝟤}, ..., 𝖷_{2,𝗇2}$ is a random sample of size $𝗇_2$ from the normal distribution with mean $\mu_2$ and variance $σ_2^2$.
* Suppose that $\sigma_1^2$ and $\sigma_2^2$ are unknown and that the samples are independent.
* Suppose that one or both sample sizes are small $n_1 \le 30$ and/or $n_2 \le 30$.
* Suppose the true variances are not equal i.e. $\sigma_1^2 \ne \sigma_2^2$

This scenario is hard to solve and an approx. solution can be found by using the Welch's Approximation (formula not shown here) as the degree of freedom of $t$ statistics.

$$
\overline{X_1}-\overline{X_2} \pm t \sqrt{\frac {S_1^2}{n_1}+\frac {S_2^2}{n_2}}
$$

In fact, we can use R built in function `t.test()` to conduct Welch test in R easily.  
Below is sample code and result of generating 10 and 14 samples from standard normal and conduct Welch's test on them with confidence interval of 0.9.  The degree of freedom (17.935) of the result is the Welch's Approximation

```R
x<-rnorm(10)
y<-rnorm(14)
t.test(x,y,conf.lev=0.9)
```

```
	Welch Two Sample t-test

data:  x and y
t = -0.19495, df = 17.935, p-value = 0.8476
alternative hypothesis: true difference in means is not equal to 0
90 percent confidence interval:
 -0.8474998  0.6762333
sample estimates:
mean of x mean of y 
0.1793707 0.2650039 
```