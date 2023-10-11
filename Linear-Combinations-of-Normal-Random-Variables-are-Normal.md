It can be shown (using [Moment Generation Function](https://github.com/chanchishing/Statistics-Class/wiki/Momment-Generating-Function) property) that if X is a Normal Distribution

$$
X \sim N(\mu,\sigma^2)
$$

and if $X_1,X_2..X_n$ are iid samples of $X$, i.e

$$
X_1,X_2,..X_n \stackrel{iid}{\sim} N(\mu,\sigma^2)
$$

for any non-zero constants of $a_1,a_2,..a_n$ and constant $b$, the linear combination of the distribution $a_1X_1+a_2X_2+..+a_nX_n + b$ is also a Normal Distribution with parameters as below

$$
a_1X_1+a_2X_2+..+a_nX_n + b \sim N\Big{(}\mu\sum\limits_{i=1}^{n} a_i\+b\space ,\space\sigma^2\sum\limits_{i=1}^{n} a_i^2\Big{)}
$$

The above properties also help to show the distribution of sample mean $\overline{X}$ is also a normal

$$
\overline{X} = \frac {1}{n}\sum\limits_{i=1}^{n} X_i \sim N(\mu,\frac {\sigma^2}{n})
$$