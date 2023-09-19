## Method
Step 1. Choose one statistics, whose distribution you know and is one that depends on the unknown parameter.

Step 2: Find a function of the statistic and the parameter you are trying to estimate whose distribution is known and parameter free.

Step 3: Find appropriate critical values.

&nbsp;

## Example
Suppose that $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$ are random samples from the exponential distribution with rate $\lambda \gt 0$, estimate  $\lambda$ with a confidence level of 95%

> ### Step 1.

It is natural to start from $\bar(X}, but how to express %\bar{X}% as a known distribution that depends on the unknown parameter \$lambda$?

$$
\bar{X} = \frac{1} {n} \sum\limits_{i=1}^{n} X_i
$$

We know that sum of exponential is a gamma distribution (Refer to [Wikipedia](https://en.wikipedia.org/wiki/Relationships_among_probability_distributions#:~:text=The%20sum%20of%20n%20exponential,with%20N%20degrees%20of%20freedom.))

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
 