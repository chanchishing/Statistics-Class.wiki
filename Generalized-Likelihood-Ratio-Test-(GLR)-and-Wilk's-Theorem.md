### Generalized Likelihood Ratio Test (GLR) Definition

When the UMP does not exists or unable to express UMP solution in terms of a known distribution, we can try to use of Generalized Likelihood Ratio (GLR) to find a test and use Wilk's Theorem to find a approximate solution of the GLR test if the sample size $n$ is large.

The GLR is based on finding the maxima of the Likelihood function $L(\theta)$ (or log likelihood function $\ell(\theta)$ for mathematical simplicity in solving for finding the maxima) of [Maximum Likelihood Estimation (MLE)](https://github.com/chanchishing/Statistics-Class/wiki/Using-Method-of-Maximum-Likelihood-to-estimate-Distribution-Parameters).

For a test set-up of $n$ samples of $X_1,X_2,..,X_n$ iid samples from a distribution with pdf $f(x;\theta)$ and $\Theta$ is the parameter space of the parameter $\theta$.

$$
H_0: \theta \in \Theta_0 \text{ vs&nbsp;&nbsp;} H_1: \theta \in \Theta - \Theta_0
$$


Let $\hat{\theta}$ be the maximum likelihood estimates for $\theta \in \Theta $.



Let $\hat{\theta}_0$ be the **_restricted MLE_**, meaning $\hat{\theta}_0$ gives the maximum value of $L(\theta)$ assuming $H_0$ is true (i.e. $\hat{\theta}_0 \in \Theta_0$)

The Generalized Likelihood Ratio (GLR), denoted as $\lambda(\vec{X})$ is

$$
\lambda(\vec{X}) = \frac {L(\hat{\theta}_0)} {L(\hat{\theta})}
$$

### Wilk's Theorem

For a GLR test ratio, $\lambda(\vec{X})$, of test $H_0: \theta = \theta_0 \text{ vs&nbsp;&nbsp;} H_1: \theta \ne \theta_0$, if the parameter $\theta$ does not define the support of the PDF (e.g. Wilk's Theorem cannot be applied to uniform distribution as PDF of a uniform distribution, $unif(0,\theta)$, is $\frac {1} {\theta-0}$).  

The Wilk's Theorem said under the assumption $H_0$ is true

$$
-2ln\lambda(\vec{X}) \overset{d}{\to} \chi^2(1)
$$

So for a GLR test with significance level of $\alpha$

$$
\begin{alignat*}{4}
&&\alpha&=P(\lambda(\vec{X}) \le c;\theta_0) && \\
&&      &=P(ln\lambda(\vec{X}) \le c_1;\theta_0)&& \\
&&      &=P(-2ln\lambda(\vec{X}) \ge c_2;\theta_0)&&\\
&&      &\approx P(\chi^2(1) \ge c_2;\theta_0) && \text{ apply Wilk's Theorem}\\
\\
&&c_2&=\chi^2_{\alpha,1}&&\text{ look up $c_2$ form $\chi^2$ table with df=1}\\
\\
\text{reject $H_0$ if}&&-2ln\lambda(\vec{X}) &\ge \chi^2_{\alpha,1}&&
\end{alignat*}
$$

&nbsp;

### Example - Pareto distribution

Suppose that $X_1,X_2,.., X_n$ are random samples from the continuous Pareto distribution with pdf as below, where the parameter $\gamma$ is greater than zero, 

$$
f(x;\gamma) =
\begin{cases}
\frac{\gamma}{(1+x)^{\gamma+1}}&\text{ , for $x \gt 0$}\\
0&\text{ , otherwise}\\
\end{cases}
$$

We want to find a test of $\gamma$ using GLRT, of significance level (size) $\alpha$:

$$
H_0: \gamma = \gamma_0 \text{ vs&nbsp;&nbsp;} H_1: \gamma \ne \gamma_0 
$$

First find likehood function $L(\gamma)$ using the joint PDF of the Pareto sample distribution, 

$$
\begin{alignat*}{3}
L(\gamma)&=f(\vec{x};\gamma)\\
         &=\prod_{i=1}^{n} f(x_i;\gamma)\\
         &=\prod_{i=1}^{n} \frac{\gamma}{(1+x_i)^{\gamma+1}}\\
         &=\frac{\gamma^n}{\prod\limits_{i=1}^{n} (1+x_i)^{\gamma+1}}\\          
         &=\frac{\gamma^n}{[\prod\limits_{i=1}^{n} (1+x_i)]^{\gamma+1}}\\          
\end{alignat*}
$$

To determine MLE, we need to take derivative to find maxima of $L(\gamma)$ and it is much easier to take the derivative of log likelihood function, $\ell(\gamma)$, and the position of maxima is the same for both $L(\gamma)$ and $\ell(\gamma)$

$$
\begin{alignat*}{3}
\ell(\gamma)&=ln \space L(\gamma)\\
            &=n \cdot ln(\gamma) - (\gamma+1) \cdot ln (\prod\limits_{i=1}^{n} (1+x_i))\\
            &=n \cdot ln(\gamma) - (\gamma+1) \cdot ln ((1+x_1)(1+x_2)..(1+x_n))\\
            &=n \cdot ln(\gamma) - (\gamma+1) \cdot [ln(1+x_1)+ln(1+x_2)+..+ln(1+x_n)]\\
            &=n \cdot ln(\gamma) - (\gamma+1) \cdot \sum\limits_{i=1}^{n}ln(1+x_i)\\
            &=n \cdot ln(\gamma) - \gamma \cdot ln (\prod\limits_{i=1}^{n} (1+x_i)) - ln (\prod\limits_{i=1}^{n} (1+x_i))
\end{alignat*}
$$

Take derivative on $\ell(\gamma)$ with respect to $\gamma$

$$
\begin{alignat*}{3}
\ell'(\gamma)&=\frac {n} {\gamma} - \prod\limits_{i=1}^{n} (1+x_i)\\
\end{alignat*}
$$

Set the derivative, $\ell'(\gamma)$, to 0 to find the maxima; then we have the MLE estimator for $\gamma$, 

$$
\begin{alignat*}{3}
0             &= \frac {n} {\gamma} - \prod\limits_{i=1}^{n} (1+x_i)\\
\text{i.e. $\hat{\gamma}$ is }\\
{\hat{\gamma}}&= \frac {n} {\prod\limits_{i=1}^{n} (1+X_i)}\\
\end{alignat*}
$$

By definition of GLR, the GLR of $\gamma$ of our Pareto distribution this example is:

$$
\begin{alignat*}{3}
\lambda(\vec{X}) &= \frac {L(\hat{\gamma}_0)} {L(\hat{\gamma})}
\end{alignat*}
$$

So our test is reject $H_0$ if the GLR, $\lambda(\vec{X})$, is less than certain value of $c$ to be determined.

$$
\begin{alignat*}{3}
\alpha &= P(\lambda(\vec{X}) \le c;\gamma_0)\\
&=P(\frac {L(\hat{\gamma}_0)} {L(\hat{\gamma})} \le c;\gamma_0)\\
\end{alignat*}
$$

With the help of Wilk's Theorem we can find the approximate solution using $chi^2$ statistics if $n$ is large.  We will reject $H_0$ if :

$$
\begin{alignat*}{3}
-2ln\lambda(\vec{X}) &\ge \chi^2_{\alpha,1}\\
-2ln \frac {\gamma_0} {L(\vec{X})}  &\ge \chi^2_{\alpha,1}\\
\end{alignat*}
$$