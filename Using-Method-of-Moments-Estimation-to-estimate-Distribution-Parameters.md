**Idea:** Estimate distribution parameters by equating k-th population and kth-sample moments and solve for the unknown parameters.

* The “k-th moments” of a distribution are defined as $𝖤[𝖷]$, $𝖤[𝖷^𝟤]$, $𝖤[𝖷^3]$, ... , $𝖤[𝖷^k]$. These are distribution or “population” moments.

* The "k-th moments" of sample is as below where $n$ is the sample size:

$$
M_k= \frac {1} {n} \sum\limits_{i=1}^{n} X_i^k
$$

Example A

For an exponential distribution $X$, $X \sim exp(\lambda)$, and we want to estimate $\lambda$, from $n$ samples $X_1,X_2,...,X_n$  taken from $X$.

The population mean $\mu$ is $\frac{1}{\lambda}$, so The first population moment $E[X]$ is 

$$
E[X]=\frac{1}{\lambda}
$$

The first i.e. $(k=1)$ sample moment $M_1$ is 

$$
M_1= \frac {1} {n} \sum\limits_{i=1}^{n} X_i=\overline X
$$

Equating $E[X]$ and $M_1$, and let the estimator of $\lambda$ be $\hat{\lambda}$, we have

$$
\frac{1}{\hat{\lambda}}=\overline X
$$

$$
{\hat{\lambda}}=\frac {1}{\overline X}
$$

Example B

For a Gamma distribution $X$, $X \sim \Gamma(\alpha,\beta)$, and we want to estimate $\alpha$ and $\beta$, from $n$ samples $X_1,X_2,...,X_n$ taken from $X$.

The population mean of a Gamma $\mu$ is $\frac{\alpha}{\beta}$, so The first population moment $E[X]$ is 

$$
E[X]=\frac{\alpha}{\beta}
$$

The first i.e. $(k=1)$ sample moment $M_1$ is 

$$
M_1= \frac {1} {n} \sum\limits_{i=1}^{n} X_i=\overline X
$$

Equating $E[X]$ and $M_1$, and let the estimated value of $\alpha$ and $\beta$ be $\hat{\alpha}$ and $\hat{\beta}$, we have

$$
\frac {\hat\alpha} {\hat\beta} =\overline X
$$

We have two unknowns and only 1 equation, so look into 2nd population and sample moment.

The 2nd population moment $E[X^2]$ can be express in terms of population variance $Var(X)$ and square of $X$'s population mean.  The population variance of a Gamma is $\frac{\alpha}{\beta^2}$, so 

$$
E[X^2]= Var[X]+ E[X]^2 = \frac{\alpha}{\beta^2} + (\frac{\alpha}{\beta})^2
$$


The second i.e. $(k=2)$ sample moment $M_2$ is 

$$
M_2= \frac {1} {n} \sum\limits_{i=1}^{n} X_i^2
$$

Equating $E[X^2]$ and $M_2$, and let the estimated value of $\alpha$ and $\beta$ be $\hat{\alpha}$ and $\hat{\beta}$, we have

$$
\frac{\hat\alpha}{\hat\beta^2} + (\frac{\\hat\alpha}{\hat\beta})^2=\frac {1} {n} \sum\limits_{i=1}^{n} X_i^2
$$
$$

Now we have 2 equations for 2 unknown, it is possible to solve for $\hat\alpha$ and $\hat\beta$