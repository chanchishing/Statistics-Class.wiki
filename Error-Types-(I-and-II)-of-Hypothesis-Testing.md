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

## Probability of Type II Error is locked in when we defined our test
For a simple null hypothesis:

$$
\begin{gathered}
H_0:\mu=\mu_0\\
H_1:\mu=\mu_1\\
and\space suppose\space\mu_0\lt\mu_1\\
\space
\end{gathered}
$$

$$
\begin{gathered}
P(Type\space II\space Error)\\
\qquad\qquad\qquad\space= P(Fail\space to\space reject\space H_0\space when\space H_0\space is\space false)\\
\qquad\qquad\qquad\space= P(\overline{X}\le\mu_0+z_\alpha\frac{\sigma}{\sqrt{n}} when\space \mu=\mu_1)\\
\qquad\qquad\qquad\space= P(\overline{X}\le\mu_0+z_\alpha\frac{\sigma}{\sqrt{n}};\mu_1) ,\text{just notation of change of when }\mu=\mu_1\\
\overline{X}\sim N(\mu_1,\frac{\sigma^2}{n})\text {since we are commiting Type II error, meaning}\mu=\mu_1
\end{gathered}
$$

Note since we are committing Type II error, meaning $\mu=\mu_1$, therefore $\overline{X}$ is a normal of mean $\mu_1$ and variance $\frac{\sigma^2}{\sqrt{n}}$

$$
\overline{X}\sim N(\mu_1,\frac{\sigma^2}{n}) 
$$