## Definition of Simple and Composite Hypothesis test

Reference: [simple vs composite hypothesis](https://www.emathzone.com/tutorials/basic-statistics/simple-hypothesis-and-composite-hypothesis.html)

&nbsp;

**Definition of Types of Error**

In general, the null hypothesis $H_0$ is assume to be the "normal" case; the alternate hypothesis $H_1$ is the "abnormal" case that we wish to proof. If we conclude $H_1$ is true, the test is positive.

|| Experiment Fail to reject $H_0$,<br> conclude $H_1$ is negative  | Experiment Reject $H_0$,<br> conclude $H_1$ is postive |
|--|----------------------|--------------|
|$H_0$ is actually true|   No Error                   |  **Type I Error**<br>Conclusion is False Postive            |
|$H_0$ is actually false|  **Type II Error**<br>Conclusion is False Negative                    |  No Error            |

&nbsp;

## Definition of Level of significance (α) in Composite Hypothesis Test

$$
\begin{gathered}
\alpha = \max\space P(Type\space I\space Error)\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\\
\space = \max_{\mu\in H_0} \space P(Reject\space H_0\space; \mu)\text{ , since }H_0\text{ is ture when making Type I error}
\end{gathered}
$$

&nbsp;

## Definition of Power of Test (1-β) in Composite Hypothesis Test

$$
\begin{gathered}
Let\qquad \beta = \max\space P(Type\space II\space Error)\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\\
\qquad\qquad\qquad \qquad  = \max_{\mu\in H_1} \space P(Fail\space to\space Reject\space H_0\space; \mu)\text{ , since }H_1\text{ is ture when making Type II error}\\
\\
\text{Power of Test is defined as 1-β,}\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\\
\\
1-\beta=1-\max_{\mu\in H_1} \space P(Fail\space to\space Reject\space H_0\space; \mu)\qquad\qquad\qquad\qquad\qquad\qquad\\
=\min_{\mu\in H_1}(1-P(Fail\space to\space Reject\space H_0\space; \mu))\qquad\qquad\qquad\qquad\qquad\\
=\min_{\mu\in H_1}P(Reject\space H_0\space; \mu)\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\\
\end{gathered}
$$

## Composite Hypothesis Test of µ (1 tail example) 

Let $X_1,X_2,..,X_n$ be a random sample from a normal distribution with mean $\mu$ and known variance $\sigma^2$,  with level of significance $\alpha$:

&nbsp;

$$
\begin{gathered}
H_0:\mu\ge\mu_0\\
H_1:\mu\lt\mu_0\\
and\space \mu_0 \text{ is fixed and known}\\
\space
\end{gathered}
$$

Choose $\overline{X}$ as the estimator of $\mu$, let the estimator by $\hat{\mu}$

$$
\begin{gathered}
\hat{\mu}=\overline{X}
\end{gathered}
$$

If $\overline{X}$ is less than certain critical value of $c$ (i.e. $\overline{X}\lt c$), then we reject $H_0:\mu\ge\mu_0$ in favor of $H_1:\mu\lt\mu_1$.

Let's find the value of $c$.

$$
\begin{gathered}
\alpha = \max_{\mu\in H_0}\space P(Type\space I\space Error)\\
\space = \max_{\mu\in H_0} \space P(Reject\space H_0\space; \mu)\\
= \max_{\mu\ge \mu_0} \space P(\overline{X}\lt c\space; \mu)\qquad\\
\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\space = \max_{\mu\ge \mu_0} \space P(Z\lt \frac{c-\mu}{\sigma/\sqrt{n}}\space)\text{ ,transform the above to standard normal Z}\\
\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\space = \max_{\mu\ge \mu_0} \space \Phi(\frac{c-\mu}{\sigma/\sqrt{n}}\space)\text{ ,} \Phi \text{ denotes the CDF of standard normal distribution}\\
\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\space\text{as }\Phi(x) \text{ is increasing with x increase, this }\alpha \text{ expression is decrease when } \mu \text{ increase}\\
\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\text{the }\alpha \text{ expression is maximized when } \mu=\mu_0\\
\space = \Phi(\frac{c-\mu_0}{\sigma/\sqrt{n}}\space)\qquad\qquad
\end{gathered}
$$

Let $z_{1-\alpha}$ be the lower quantile of $\Phi$ of the required $\alpha$.

$$
\begin{gathered}
z_{1-\alpha}=\frac{c-\mu_0}{\sigma/\sqrt{n}}\\
c=\mu_0+z_{1-\alpha}\frac{\sigma}{\sqrt{n}}
\end{gathered}
$$

&nbsp;

## Composite Hypothesis Test of Portion using Central Limit Theorem

Let $X_1,X_2,..,X_n$ be a random sample where $X_i$ is either 1 or 0 (Bernoulli distribution with parameter $p$),  with level of significance $\alpha$:

Estimate $p$ by sum of samples from $X_1,X_2,..,X_n$, let the estimator by $\hat{p}$;

$$
\begin{alignat*}{3}
\hat{p}&=\frac{\sum\limits_{i=1}^{n} X_i}{n}=\overline{X}&&\\
\\
E[\hat{p}]&=p&&\\
\\
Var[\hat{p}]&=\frac{Var[X_i]}{n}&&\\
&=\frac{p(1-p)}{n}&&\\
\end{alignat*}
$$

So by central limit theorem when $n$ is large,

$$
\hat{p} \stackrel{approx}{\sim} N(p,\frac{p(1-p)}{n})
$$

Sanity check of $n$ is large enough by

* $\hat{p}$ is between 0 and 1

* The standard normal distribution $N$ lives between $-\infty$ and $\infty$, out  of witch, 99.7% lives between $-3z$ and $3z$

So we can check if [0,1) is contained within the bound of $-3z$ and $3z$, i.e.

$$
\Big{(}\hat{p}-3 \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}, \hat{p}+3 \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}\Big{)}
$$

Example to test if $p$ is greater than some value (say 0.65) with sample size of $n=30$

$$
\begin{gathered}
H_0:p\le 0.65\\
H_1:p\gt 0.65\\
\end{gathered}
$$

Assume the sanity check of the above is passed with the observed $\hat{p}$ in the experiment, then 

$$
\begin{alignat*}{3}
\alpha &= \max_{p\in H_0}\space P(Type\space I\space Error)&&\\
&= \max_{p\le 0.65}\space P(Reject\space H_0;p)&&\text {\quad, by definition of Type 1 Error and $H_0$}\\
&= \max_{p\le 0.65}\space P(\hat{p} >c ;p)&&\text {\quad, reject $H_0$ for certain to $c$, which is to be determined}\\
&= \max_{p\le 0.65}\space P(\frac {\hat{p}-p} {\sqrt{\frac{p(1-p)}{n}}} > \frac{c-p}{\sqrt{\frac{p(1-p)}{n}}} ;p)&&\text {\quad, transform to $Z$}\\
&\approx \max_{p\le 0.65}\space P(Z > \frac{c-p}{\sqrt{\frac{p(1-p)}{n}}})&&\text {\quad, by central limit theorem when $n$ is large}\\
&\approx P(Z > \frac{c-0.65}{\sqrt{\frac{0.65(1-0.65)}{30}}})&&\text {\quad, due to right hand side of inequality is always decrease with increase in p}\\
\\
z_{\alpha}&=\frac{c-0.65}{\sqrt{\frac{0.65(1-0.65)}{30}}}&&\text {\quad, we can lookup $z_{\alpha}$ using software or table and solve for $c$}\\
{}&{}&&\text {\quad, then reject or fail to reject $H_0$ accordingly}\\
\end{alignat*}
$$ 