Let $X_1,X_2,.,X_n$ be random samples from any distribution with unknown parameter $\theta$ that takes values from parameter space $\Theta$.  We would like to test if $\theta$ is take certain value(s) of $\Theta_0$ in the parameter space $\Theta$ or not 

$H_0: \theta  \in \Theta_0$

$H_1: \theta  \in \Theta-\Theta_0$

The Power Function of the hypothesis is the probability of rejecting $H_0$ for taking of a certain value of $\theta$ in $\Theta$, we often denote Power Function as $\gamma(\theta)$

$$
\gamma(\theta)=P(\text{Reject }H_0;\theta)
$$

For a **good** Hypothesis Test of $\theta$, we want the value of its power function, $\gamma(\theta)$, have a low (probability) value when $\theta \in \Theta$, so we have a less chance to reject $H_0$ when it is TRUE. 

We can express [Level of Significance](https://github.com/chanchishing/Statistics-Class/wiki/Composite-Hypothesis-Test-and-Level-of-Significance), $\alpha$, of a test in terms of Power Function

$$
\begin{gathered}
\alpha = \max\space P(Type\space I\space Error)\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\quad\\
\space = \max_{\theta\in \Theta_0} \space P(Reject\space H_0\space; \theta)\text{ , since }H_0\text{ is ture but we reject it when we making Type I error}\\
\space = \max_{\theta\in \Theta_0}\gamma(\theta)\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\space
\end{gathered}
$$