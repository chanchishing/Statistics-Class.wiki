Use the sample variance $S^2$ as the estimator of population variance $\sigma^2$.

Recall that, for a normal sample, the ratio $\frac {(n-1)S^2} {\sigma^2}$ follows the Chi-Squared Distribution with degree of freedom $(n-1)$

$$
\frac {(n-1)S^2} {\sigma^2} \sim \chi^2(n-1)
$$

We could then find the confidence interval of $\sigma^2$ by solving the below inequality by looking up the $\chi^s$ distribution table. (lower_tail, upper_tail are percentile values that satisfy the required confidence interval that we are looking for)

$$
\chi^2_{lower\textunderscore tail,(n-1)} \le \frac {(n-1)S^2} {\sigma^2} \le \chi^2_{upper\textunderscore tail,(n-1)}
$$

Since ${(n-1)S^2}$ is always positive $\Rightarrow$

$$ 
\frac{\chi^2_{lower\textunderscore tail,(n-1)}} {(n-1)S^2} \le \frac {1} {\sigma^2} \le \frac{\chi^2_{upper\textunderscore tail,(n-1)}} {(n-1)S^2}
$$

$$ 
\frac{(n-1)S^2} {\chi^2_{lower\textunderscore tail,(n-1)}} \ge {\sigma^2}  \ge \frac{(n-1)S^2} {\chi^2_{upper\textunderscore tail,(n-1)}}
$$

$$ 
\frac{(n-1)S^2} {\chi^2_{upper\textunderscore tail,(n-1)}} \le {\sigma^2}  \le \frac{(n-1)S^2} {\chi^2_{lower\textunderscore tail,(n-1)}}
$$