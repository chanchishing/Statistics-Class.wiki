## Type I and II error
In general, the null hypothesis $H_0$ is assume to be the "normal" case; the alternate hypothesis $H_1$ is the "abnormal" case that we wish to test if it is true by doing experiment (by taking samples/observation)


|| Experiment Fail to reject $H_0$,<br> conclude $H_1$ is negative  | Experiment Reject $H_0$,<br> conclude $H_1$ is postive |
|--|----------------------|--------------|
|$H_0$ is actually true|   No Error                   |  **Type I Error**<br>Conclusion is False Postive            |
|$H_0$ is actually false|  **Type II Error**<br>Conclusion is False Negative                    |  No Error            |

&nbsp;

## α, _Level of Significance_ or _Size_ of a hypotheses test and Type I Error
For a simple null hypothesis, the _level of significance_ or _size_ of a test is defined to be the probability of making a Type I error. It is denoted by an $\alpha$. 

$$
\begin{gathered}
\alpha = P(Type\space I\space Error)\\
\qquad\qquad\qquad\space= P(Reject\space H_0\space when\space H_0\space is\space true)
\end{gathered}
$$

Given an acceptable level of Type I error probability, we can construct a test.

&nbsp;

## Probability of Type II Error is locked-in (fixed) when we defined our test
Let $X_1,X_2,..,X_n$ be a random sample from a normal distribution with mean $\mu$ and known variance $\sigma^2$, testing the **simple** hypothesis ([reference: simple vs composite hypothesis](https://www.emathzone.com/tutorials/basic-statistics/simple-hypothesis-and-composite-hypothesis.html)) with level of significance $\alpha$:

$$
\begin{gathered}
H_0:\mu=\mu_0\\
H_1:\mu=\mu_1\\
and\space suppose\space\mu_0\lt\mu_1\\
\space
\end{gathered}
$$

The probability of making a Type II error is 

$$
\begin{gathered}
P(Type\space II\space Error)\\
\qquad\qquad\qquad\space= P(Fail\space to\space reject\space H_0\space when\space H_0\space is\space false)\\
\qquad\qquad\space= P(\overline{X}\le\mu_0+z_\alpha\frac{\sigma}{\sqrt{n}}\space when\space \mu=\mu_1)\\
\space= P(\overline{X}\le\mu_0+z_\alpha\frac{\sigma}{\sqrt{n}};\mu_1)\\
\end{gathered}
$$

The last line above is just notation of change of writing "when $\mu=\mu_1$" as "; $\mu_1$"

Note since we are committing Type II error, meaning $\mu=\mu_1$, therefore $\overline{X}$ is a normal of mean $\mu_1$ and variance $\frac{\sigma^2}{\sqrt{n}}$

$$
\overline{X}\sim N(\mu_1,\frac{\sigma^2}{n}) 
$$

Transforming $\overline{X}$ in above $P(Type\space II\space Error)$ expression to standard normal

$$
\begin{gathered}
P(Type\space II\space Error)\\
= P(\overline{X}\le\mu_0+z_\alpha\frac{\sigma}{\sqrt{n}};\mu_1)\\
=P(\overline{X}\le\mu_0+z_\alpha\frac{\sigma}{\sqrt{n}};\mu_1)\\
\qquad\qquad=P(\frac{\overline{X}-\mu_1}{\frac{\sigma}{\sqrt{n}}} \le \frac{\mu_0+z_\alpha\frac{\sigma}{\sqrt{n}}-\mu_1}{\frac{\sigma}{\sqrt{n}}};\mu_1)\\
=P(Z \le \frac{\mu_0+z_\alpha\frac{\sigma}{\sqrt{n}}-\mu_1}{\frac{\sigma}{\sqrt{n}}})\\
\end{gathered}
$$

$\mu_0,z_\alpha, \sigma, n, \mu_1$ in $\frac{\mu_0+z_\alpha\frac{\sigma}{\sqrt{n}}-\mu_1}{\frac{\sigma}{\sqrt{n}}}$ are all fixed when we define our test, therefore $P(Type\space II\space Error)$ is locked-in (fixed) when we define our test.