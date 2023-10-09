## Method
Step 1. Choose one statistics, whose distribution you know and is one that depends on the unknown parameter.

Step 2: Find a function of the statistic and the parameter you are trying to estimate whose distribution is known and not dependent on the parameter being estimated (pivotal quantity).

Step 3: Find appropriate critical values.

&nbsp;

## Example
Suppose that $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$ are random samples from the exponential distribution with rate $\lambda \gt 0$, estimate  $\lambda$ with a confidence level of 95%

> ### Step 1.

It is natural to start from $\overline{X}$, but how to express $\overline{X}$ as a known distribution that depends on the unknown parameter $\lambda$?

$$
\overline{X} = \frac{1} {n} \sum\limits_{i=1}^{n} X_i
$$

We know that sum of exponential is a gamma distribution (This can be shown by using the property of sum of [Moment Generating Function](https://github.com/chanchishing/Statistics-Class/wiki/Momment-Generating-Function) of exponential distribution)

$$
\sum\limits_{i=1}^{n} X_i \sim \Gamma(n,\lambda)
$$

We also know multiples of Gamma distribution has the below property

$$
\begin{gathered}
\quad\quad X \sim \Gamma(\alpha,\beta) \text {, if c is }\gt 0\\
\\
cX \sim \Gamma(\alpha,\frac {\beta} {c})
\end{gathered}
$$
 
With the above we could wirhte $\overline{X}$ as below , which is a Gamma (known) distribution that depends on the unknown parameter $\lambda$

$$
\overline{X} = \frac{1} {n} \sum\limits_{i=1}^{n} X_i \sim \Gamma(n,n\lambda)
$$

> ### Step 2.
How to find a function of the statistic and the parameter you are trying to estimate whose distribution is known and parameter free ?

We can use this property of Gamma distribution again 

$$
cX \sim \Gamma(\alpha,\frac {\beta} {c})
$$

Multiply the result distribution of step 1 by $\lambda$

$$
\begin{gathered}
\overline{X} \sim \Gamma(n,n\lambda)\\
\\
\lambda\overline{X} \sim \Gamma(n,n)\\
\end{gathered}
$$

> ### Step 3.
We can look up the critical values of $\Gamma(n,n)$ from gamma-table or software with required confidence interval and find out the confidence interval.

**OR** (say, we don't have a gamma-table on hand with parameter $\alpha=\beta = n$)

We could further transform the $\Gamma(n,n)$ distribution to $\chi^2$ distribution and look up the critical values from $\chi^2$ table.

Recall a $\chi^2$ distribution is a special case of Gamma distribution

$$
X \sim \chi^2(n)
$$

$$
\quad\quad \sim \Gamma(\frac{n}{2},\frac{1}{2})
$$

So we can write $\overline{X}$ as

$$
\begin{gathered}
\lambda\overline{X} \sim \Gamma(n,n)\\
2n\lambda\overline{X} \sim \Gamma(n,\frac{n} {2n})\\
2n\lambda\overline{X} \sim \Gamma(n,\frac{1} {2})\\
2n\lambda\overline{X} \sim \Gamma(\frac{2n}{2},\frac{1} {2})\\
2n\lambda\overline{X} \sim \chi^2(2n)\\
\end{gathered}
$$

We can then look up the critical values of $\chi^2(2n)$ from $\chi^2$-table or software with required confidence interval and find out the confidence interval.
