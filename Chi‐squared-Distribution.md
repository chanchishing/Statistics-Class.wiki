## Definition
The Chi-squared distribution with $n$ degrees of freedom is the distribution of a sum of the squares of $n$ independent Standard Normal $N(0,1)$ random variables.The chi-squared distribution is also a special case of the Gamma distribution when $\alpha=\frac{n}{2}$ and $\beta=\frac{1}{2}$.

$$
X \sim \chi^2(n)
$$

$$
\quad\quad \sim \Gamma(\frac{n}{2},\frac{1}{2})
$$

which the mean and variance of $\chi^2(n)$ is $n$ and $2n$ respectively
&nbsp;

&nbsp;

## Property of sum of independent Chi-Squared distribution
It can be shown (by using moment generation function of Chi-squared distribution and Gama distribution) that if $X_1,X_2,...X_k$ are independent random variables with $X_i \sim \chi^2(n_i)$ (note the degree of freedom $n_i$ can be of different values for each $i$)

$$
Let\space Y=\sum_{i=1}^{k} X_i
$$

$$
Y \sim \chi^2(n_1+n_2+...n_k)
$$

**Which means the sum of chi-squareds is chi-squared.**
&nbsp;

&nbsp;

## Chi-Squared Distribution and (Standard) Normal Distribution Relationship
It can be shown that (by using Distribution _Transformation formula_) the square of standard normal is a $\chi^2$ distribution of degree of freedom 1 

Let $X$ be Standard Normal and $Y$ is square of $X$

$$
Let\space X \sim N(0,1)
$$

$$
Let\space Y \sim X^2
$$

$$
Then\space Y \sim \chi^2(1)
$$

&nbsp;

&nbsp;

## Relationship between Sample/Population Variance of Normal Distribution and Chi-Squared Distribution 
Let $X_1,X_2,...X_n$ are $n$ independent samples from a Normal Distribution of mean and variance $\mu$ and $\sigma^2$. And $S_1^2,S_2^2,...,S_n^2$ are sample variance of $X_1,X_2,...X_n$.   

$$
Let\space X_1,X_2,...X_n\stackrel{iid}{\sim} N(\mu,\sigma^2)
$$ 

It can be shown that the distribution $\frac {(n-1)S^2} {\sigma^2}$ is a $\chi^2$ distribution with $(n-1)$ degree of freedom. i.e.

$$
\begin{alignat*}{4}
&&\frac {(n-1)S^2} {\sigma^2}& \sim \chi^2(n-1) && \\
&&\frac {\sum (x_i -\overline{x})^2} {\sigma^2}& \sim \chi^2(n-1) &&\because S^2=\frac{\sum (x_i -\overline{x})^2}{(n-1)} \\
\end{alignat*}
$$

&nbsp;

&nbsp;

