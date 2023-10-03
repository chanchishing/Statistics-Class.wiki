## Type I and II error
In general, the null hypothesis $H_0$ is assume to be the "normal" case; the alternate hypothesis $H_1$ is the "abnormal" case that we wish to test if it is true by doing experiment (by taking samples/observation)


|| Experiment Fail to reject $H_0$,<br> conclude $H_1$ is negative  | Experiment Reject $H_0$,<br> conclude $H_1$ is postive |
|--|----------------------|--------------|
|$H_0$ is actually true|   No Error                   |  **Type I Error**<br>Conclusion is False Postive            |
|$H_0$ is actually false|  **Type II Error**<br>Conclusion is False Negative                    |  No Error            |

&nbsp;

## _Level of Significance_ or _Size_ of a hypotheses test
For a simple null hypothesis, the _level of significance_ or _size_ of a test is defined to be the probability of making a Type I error. It is denoted by an $\alpha$. 

$$
\begin{gathered}
\alpha = P(Type\space I\space Error)\\
\qquad\qquad\qquad\space= P(Reject\space H_0\space when\space H_0\space is\space true)
\end{gathered}
$$

Given an acceptable level of Type I error probability, we can construct a test.