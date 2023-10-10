Suppose that 𝖷_𝟣 and 𝖷_𝟤 are independent Chi-squared random variables of degree of freedom $n_1$ and $n_2$ respectively

$$
X_1 \sim \chi^2(n_1) \quad \text{ and } \quad X_2 \sim \chi^2(n_2)
$$

F-distribution is defined as

$$
F=\frac {\frac {X_1} {n_1}} {\frac {X_2} {n_2}}
$$

The mean of $F$ is 

$$
E[F]={n_2} \cdot E[\frac{1} {X_2}]=\frac{n_2}{n_2-2}, \quad if\space n_2>2
$$

The variance of $F$ is 

$$
Var[F]=\frac{2n_2^2(n_1+n_2-2)} {n_1(n_2-2)^2(n_2-4)} , \quad if\space n_2>4
$$

&nbsp;

&nbsp;


By the definition of $F$, the excpectation of $F$ is , 

$$
E[F]=E[\frac {\frac {X_1} {n_1}} {\frac {X_2} {n_2}}]
$$

$$
\qquad =\frac {n_2} {n_1}E[\frac{X_1} {X_2}]
$$

Since $X_1,X_2$ are independent, $X_1$ and $\frac {1} {X_2}$ are also independent, we can write the above as

$$
=\frac {n_2} {n_1}E[X_1] \cdot E[\frac{1} {X_2}]
$$

Since $X_1$ is chi-squared distribution of $n_1$ degree of freedom, $X_1$'s mean, $E[X_1]$ is $n_1$ 

$$
=\frac {n_2} {n_1} {n_1} \cdot E[\frac{1} {X_2}]
$$

$$
={n_2} \cdot E[\frac{1} {X_2}]
$$

It can be shown that (by using "Law of Lazy Statistician" and a $\chi^2(n)$ is special case of $\Gamma(\frac{n}{2},\frac{1}{2})$ )

$$
E[\frac{1} {X_2}] = \frac {1} {n_2-2} 
$$ 

That is the mean of $F$ is 

$$
E[F]={n_2} \cdot E[\frac{1} {X_2}]=\frac{n_2}{n_2-2}
$$
