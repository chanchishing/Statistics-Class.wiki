Use the sample variance $S^2$ as the estimator of population variance $\sigma^2$.

Recall that, for a normal sample, the ratio $\frac {(n-1)S^2} {\sigma^2}$ follows the Chi-Squared Distribution with degree of freedom $(n-1)$

$$
\frac {(n-1)S^2} {\sigma^2} \sim \chi^2(n-1)
$$

We could then find the confidence interval of $\sigma^2$ of the required confidence.

$$
\chi^2_{,(n-1)} \ge \frac {(n-1)S^2} {\sigma^2} \le \chi^2_{,(n-1)} 
$$