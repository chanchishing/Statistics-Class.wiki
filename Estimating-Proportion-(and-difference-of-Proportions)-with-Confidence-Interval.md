## Estimating Proportion
Suppose $X_1, X_2, ..., X_n$ are a random samples from the Bernoulli distribution with parameter $p$. Note that, these $X_n's$ are either 1’s and 0’s as Bernoulli is either success (1) or failure (0).  We can estimate $p$ by using sum of the $X_n$'s and the number of samples $n$, let the estimator be $\hat{p}$, we have

$$
\hat{p}=\frac {\sum\limits_{i=1}^{n}X_i} {n}=\overline{X}
$$

For a large samples (say $n>=30$), by the Central Limit Theorem, $\hat{p}=\overline{x}$ is approximately a normal distribution. Noting the variance of a Bernoulli is $p(1-p)$, the variance of $\hat{p}$ is therefore 

$$
Var[\hat{p}]=\frac {Var[X]}{n} = \frac {p(1-p)}{n}
$$

We do not know $p$, we approx the $p$ with $\hat{p}$ in the variance expression $\frac {p(1-p)}{n}$,so

$$
\hat{p} \stackrel{approx}\sim N(\hat{p},\frac {\hat{p}(1-\hat{p})}{n})
$$

To verify if $n$ is plausibly "large" enough for the approximation, we can check whether 0 and 1 is contained within 3 sigmas intervals in both tails of the distribution (99.7% of a normal distribution).  .i.e. check [0,1] is contained within the below range.

$$
\big{(}\hat{p}-3\sqrt{\frac {\hat{p}(1-\hat{p})}{n}},\space \hat{p}+3\sqrt{\frac {\hat{p}(1-\hat{p})}{n}}\big{)}
$$ 


Therefore the Confidence Interval of $\hat{p}$, (if n is verified large enough) is as below, with $z$ is determined by required confidence interval from standard normal table

$$
\hat{p} \pm z \sqrt{\frac {\hat{p}(1-\hat{p})}{n}}
$$

&nbsp;
## Estimating Difference of Proportion
Let $p_1$ and $p_2$ be the true proportions for two groups and we would like to estimate the difference between these two groups (i.e. $p_1-p_2$) with confidence interval

We can estimate $p_1-p_2$ by using the difference of sample porportion form the groups (i.e. $\hat{p_1}-\hat{p_2}$).  

First check both $\hat{p_1}$ and $\hat{p_2}$ satisfy the below respectively.

$$
\big{(}\hat{p}-3\sqrt{\frac {\hat{p}(1-\hat{p})}{n}},\space \hat{p}+3\sqrt{\frac {\hat{p}(1-\hat{p})}{n}}\big{)} \subseteq [0,1]
$$ 

As variance of respective $\hat{p}$ is

$$
Var(\hat{p_i}) = \frac {\hat{p_i}(1-\hat{p_i})}{n_i} \text{, }i=1,2
$$

therefore, the variance of $\hat{p_1}-hat{p_1}$ is the sum of them

$$
Var(\hat{p_1}-\hat{p_2}) = \frac {\hat{p_1}(1-\hat{p_1})}{n_1} + \frac {\hat{p_2}(1-\hat{p_2})}{n_2}
$$

So distribution of $\hat{p_1}-\hat{p_2}$ is

$$
\hat{p_1}-\hat{p_2} \stackrel{approx}\sim N(\hat{p_1}-\hat{p_2},\frac {\hat{p_1}(1-\hat{p_1})}{n_1} + \frac {\hat{p_2}(1-\hat{p_2})}{n_2})
$$

The Confidence Interval of $\hat{p_1}-\hat{p_1}$ is as below, with $z$ is determined by required confidence interval from standard normal table

$$
\hat{p_1} - \hat{p_1} \pm z \sqrt{\frac {\hat{p_1}(1-\hat{p_1})}{n_1} + \frac {\hat{p_2}(1-\hat{p_2})}{n_2}}
$$