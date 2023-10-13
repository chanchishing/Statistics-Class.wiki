## Power Function and its value

Let $X_1,X_2,.,X_n$ be random samples from any distribution with unknown parameter $\theta$ that takes values from parameter space $\Theta$.  We would like to test if $\theta$ is take certain value(s) of $\Theta_0$ in the parameter space $\Theta$ or not 

$H_0: \theta  \in \Theta_0$

$H_1: \theta  \in \Theta-\Theta_0$

The Power Function of the hypothesis is the probability of rejecting $H_0$ for taking of a certain value of $\theta$ in $\Theta$, we often denote Power Function as $\gamma(\theta)$

$$
\gamma(\theta)=P(\text{Reject }H_0;\theta)
$$

For a **good** Hypothesis Test of $\theta$, we want the value of its power function, $\gamma(\theta)$, have a low (probability) value when $\theta \in \Theta$, so we have a less chance to reject $H_0$ when it is TRUE. 

&nbsp;

## Power Function and Level of Significance

We can express [Level of Significance](https://github.com/chanchishing/Statistics-Class/wiki/Composite-Hypothesis-Test-and-Level-of-Significance), $\alpha$, of a test in terms of Power Function

$$
\begin{gathered}
\alpha = \max\space P(Type\space I\space Error)\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\quad\\
\space = \max_{\theta\in \Theta_0} \space P(Reject\space H_0\space; \theta)\text{ , since }H_0\text{ is ture but we reject it when we making Type I error}\\
\space = \max_{\theta\in \Theta_0}\gamma(\theta)\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\space
\end{gathered}
$$

&nbsp;

## Example of finding Power Function of a test 
Let $X_1,X_2,.,X_n$ be random samples from a normal distribution with $\mu$ and known variance $\sigma^2$.  Consider the hypothesis

$H_0: \mu  \ge \mu_0$

$H_1: \mu  \lt \mu_0$

Derive a test with level of significance $\alpha$

If we use sample mean $\overline{X}$ as estimator of $\mu$, 

$$
\overline{X}=\mu
$$

It can be shown that we will Reject $H_0$ in favor of $H_1$ if

$$
\overline{X} \lt \mu_0 + z_{1-\alpha}\frac{\sigma} {\sqrt{n}}
$$


Find the power function of this test set-up

$$
\begin{alignat*}{3}
\gamma(\mu)&=P(\text{Reject }H_0;\mu)&&\\
&=P(\overline{X} \lt \mu_0 + z_{1-\alpha}\frac{\sigma} {\sqrt{n}};\mu)&&\\
&=P(\frac{\overline{X}-\mu}{\sigma/\sqrt{n}} \lt \frac{\mu_0 + z_{1-\alpha}\frac{\sigma}{\sqrt{n}}-\mu}{\sigma/\sqrt{n}};\mu)&&\text { ; convert to standard normal $Z$}\\
&=P(Z \lt \frac{\mu_0 + z_{1-\alpha}\frac{\sigma}{\sqrt{n}}-\mu}{\sigma/\sqrt{n}};\mu)&&\\
&=\Phi(Z \lt \frac{\mu_0 + z_{1-\alpha}\frac{\sigma}{\sqrt{n}}-\mu}{\sigma/\sqrt{n}})&&\text { ; above line is CDF of standard normal, $\Phi$}\\
S(1)&=(1.05)S(0)=(1.05)(50000) &&=2500\\
S(2)&=(1.05)S(1)=(1.05)(52500) &&=5125\\
S(3)&=(1.05)S(2)=(1.05)(55125) &&=7881.25\\
S(4)&=(1.05)S(3)=(1.05)(57881.25) &&\approx60775.31\\
S(5)&=(1.05)S(4)\approx(1.05)(60775.31)&&\approx63814.08\\
S(6)&=(1.05)S(5)\approx(1.05)(63814.08)&&\approx67004.78\\
S(7)&=(1.05)S(6)\approx(1.05)(67004.78)&&\approx70355.02\\
S(8)&=(1.05)S(7)\approx(1.05)(70355.02)\qquad&&\text{ due to your stupidity}
\end{alignat*}
$$

$$
\begin{align}
A {}={} & B + C + D + E + F +\\
        & G + H + I + \dotsb, \quad \text{while $x$ is true.}
\end{align}
$$