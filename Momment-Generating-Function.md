Moment generating function (mgf) of random variable $X$ is defined as below, for $t$ in some neighborhood of $0$. With the PDF of $X$ is $f_X(x)$, the mgf expectation definition can be also written in integral form.

$$
M_X(t)=E[e^{tX}] 
$$

$$
\qquad\qquad\qquad\quad= \int_{-\infty}^{\infty} e^{tx} \cdot f_X(x) dx 
$$

&nbsp;

It can be show that random sample  $X_1,X_2,...X_n$ from some distribution with mgf $M_X=E[e^{tX}]$. Sum of these random sample distributions can be expressed in terms of the mgf of the original distribution.

$$
Let\space Y= \sum_{i=1}^n X_i 
$$

The mgf for $Y$ in terms of mgf of $X$ is

$$
M_Y(t)=E[e^{tY}]=(M_X(t))^n
$$

&nbsp;

The above property is useful in handling algebras related to Chi-squared ($\chi^2$) distribution, which is a sum of the squares of k independent standard normal $N(0,1)$ random variables.  