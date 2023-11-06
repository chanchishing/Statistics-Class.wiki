## The Neyman-Pearson Lemma 

The Neyman-Pearson Lemma is a way to find out the best hypothesis test (the greatest power (Refer: [Power Function](https://github.com/chanchishing/Statistics-Class/wiki/Power-Functions-of-Hypothesis-Testing))). The power of a hypothesis test is the probability that test correctly rejects the null hypothesis when the alternate hypothesis is true.  (i.e. tell us which statistics to use).

&nbsp;

**What statistics gives the Best Test**

Suppose we have a number of sample statistics $stat_1,stat_2,.. stat_n$ to do simple vs simple test on parameter $\theta$. By definition of Hypothesis testing, we have $n$ different kinds of test with significance $\alpha$ based on each of the $stat$

$$
\begin{alignat*}{3}
\alpha &= P(stat_1;\theta_0)&&\\
\alpha &= P(stat_2;\theta_0)&&\\
&\vdots&&\\
\alpha &= P(stat_n;\theta_0)&&\\
\end{alignat*}
$$

Which of the above sample statistics give the best test?




**Intitution Neyman-Pearson Lemma**

For some distribution with pdf $f(x)$ with a parameter $\theta$ that we don't know its value and we want to test the value of $\theta$ (e.g. test the value of $\mu$ of a normal distribution).  To emphasis $\theta$ is a parameter of the pdf $f(x)$ that we want to test, we denote $f(x)$ as $f(x;\theta)$.

Let $X_1,X_2,..,X_n$ be $n$ iid random sample drawn from $f(x,\theta)$, the join pdf of the observation of these $n$ samples is (let $\vec{x}$ is to denotes the sample space of the $n$ observation of $X_1,X_2,..,X_n$, $\vec{x}=\\{ X_1,X_2,..,X_n \\}$)

$$
f(\vec{x},\theta)=\prod_{i=1}^{n} f(x_i,\theta)\\
$$

For a simple vs simple hypothesis test on $\theta$ that

$$
H_0: \theta=\theta_0 \text{ vs&nbsp;&nbsp;} H_1: \theta=\theta_1
$$

Neyman‐Pearson Lemma said the best test of significance level(size) $\alpha$ to reject $H_0$ in favor of $H_1$ if $\vec{x} \in R$ where

$$
R=\Bigg{\\{} \vec{x} : \frac {f(\vec{x},\theta_0)} {f(\vec{x},\theta_1)} \le c  \Bigg{\\}} 
$$