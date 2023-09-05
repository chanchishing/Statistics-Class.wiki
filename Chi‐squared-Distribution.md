The Chi-squared distribution with $n$ degrees of freedom is the distribution of a sum of the squares of n independent standard normal $N(0,1)$ random variables.The chi-squared distribution is also a special case of the Gamma distribution when $\alpha=\frac{n}{2}$ and $\beta=\frac{1}{2}$.

$$
X \sim \chi^2(n)
$$

$$
\quad\quad \sim \Gamma(\frac{n}{2},\frac{1}{2})
$$


It can be showb (by using moment generation function of Chi-squared distribution and Gama distribution) that if $X_1,X_2,...X_k$ are independent random variables with $X_i \sim \chi^2(n_i)$ (note the degree of freedom $n_i$ can be of different values for each $i$)

$$
Let\space Y=\sum_{i=1}^{k} X_i
$$

$$
Y \sim \chi^2(n_1+n_2+...n_k)
$$

Which means the sum of chi-squareds is chi-squared.


