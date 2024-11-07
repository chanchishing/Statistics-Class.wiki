## The Neyman Pearson Lemma 

The Neyman Pearson Lemma is a way to find out the best hypothesis test (the greatest power (Refer: [Power Function](https://github.com/chanchishing/Statistics-Class/wiki/Power-Functions-of-Hypothesis-Testing))). The power of a hypothesis test is the probability that test correctly rejects the null hypothesis when the alternate hypothesis is true.  (i.e. tell us which statistics to use).

&nbsp;

**What statistics gives the Best Test ?**

Suppose we have identified $t$ different statistics $stat_1,stat_2,..,stat_t$ on samples to do simple ($H_0:\theta=\theta_0$) vs simple($H_0:\theta=\theta_1$) test on parameter $\theta$. By definition of Hypothesis testing, we will have $t$ different ways to test on $\theta$ with significance $\alpha$

$$
\begin{alignat*}{3}
\alpha &= P(\text{making type I error using $stat_1$};\theta=\theta_0)&&\\
\alpha &= P(\text{making type I error using $stat_2$};\theta=\theta_0)&&\\
&\vdots&&\\
\alpha &= P(\text{making type I error using $stat_t$};\theta=\theta_0)&&\\
\end{alignat*}
$$

Which of the above tests, each make use of a different statistics $stat_1,..,stat_t$, is the best test?

Let $X_1,X_2,..,X_n$ be $n$ iid random sample statistics drawn from a particular $stat_t$, the observation of these $n$ samples is $\vec{x}$. i.e. 
 $\vec{x}$ = $\\{X_1,X_2,\dots,X_n\\}$

Let $R_1,R_2,..R_i$ to denotes the rejection region (rejection space) of $H_0$ of each test using $stat_1,stat_2,..,stat_t$ respectively. 

This setting implies:

$$
\begin{alignat*}{3}
\alpha &= P(\text{making type I error using $stat_1$};\theta=\theta_0)&&\qquad \implies \alpha &= P(\vec{x} \in R_1;\theta=\theta_0)\\
\alpha &= P(\text{making type I error using $stat_2$};\theta=\theta_0)&&\qquad \implies \alpha &= P(\vec{x} \in R_2;\theta=\theta_0)\\
&\vdots&&\\
\alpha &= P(\text{making type I error using $stat_t$};\theta=\theta_0)&&\qquad \implies \alpha &= P(\vec{x} \in R_t;\theta=\theta_0)\\
\end{alignat*}
$$



The best test $R_*$ among the above is the test that:

$$
\begin{alignat*}{3}
\alpha                        & =P(\vec{x} \in R_* ; \theta=\theta_0)                               &&\text{ and }     & \\
P(\vec{x} \in R_* ; \theta=\theta_1) & \ge P(\vec{x} \in R;\theta=\theta_1) && \text{, R is all other Rs except $R_\*$,} & \\
{}                            & {}                                                                  &&\text{   so as the probability of rejecting $H_0$}     & \\
{}                            & {}                                                                  &&\text{   is greatest when $H_0$ is not true among all tests}     & \\
\end{alignat*}
$$

&nbsp;

&nbsp;

### Neyman Pearson Lemma-Intuition

For some distribution with pdf $f(x)$ with a parameter $\theta$ that we don't know its value and we want to test the value of $\theta$ (e.g. test the value of $\mu$ of a normal distribution).  To emphasis $\theta$ is a parameter of the pdf $f(x)$ that we want to test, we denote $f(x)$ as $f(x;\theta)$.

Let $X_1,X_2,..,X_n$ be $n$ iid random sample statistics drawn from from the pdf $f(x,\theta)$ of the distribution, the join pdf of the observation of these $n$ samples is ( $\vec{x}$ = $\\{X_1,X_2,\dots,X_n\\}$ )

$$
f(\vec{x},\theta)=\prod_{i=1}^{n} f(x_i,\theta)\\
$$

For a simple vs simple hypothesis test on $\theta$ that

$$
H_0: \theta=\theta_0 \text{ vs&nbsp;&nbsp;} H_1: \theta=\theta_1
$$

Neyman Pearson Lemma said the best test of significance level(size) $\alpha$ to reject $H_0$ in favor of $H_1$ if $\vec{x}$ $\in R_*$ where the ratio $\Huge \frac {f(\vec{x},\theta_0)} {f(\vec{x},\theta_1)}$,often referred as "likelihood ratio", should be small than a constant $c$, which $c$ is to be determined

$$
R_*=\Bigg{\\{} \vec{x} : \frac {f(\vec{x},\theta_0)} {f(\vec{x},\theta_1)} \le c  \Bigg{\\}} 
$$

The intuition behind to keep the ratio $\Huge \frac {f(\vec{x},\theta_0)} {f(\vec{x},\theta_1)}$ small is, if $H_0$ is true, the ratio will be large; whereas if $H_1$ is true the ratio will be small and this is the rejection region $R_*$ that we are looking for.



&nbsp;

&nbsp;

### Uniformly Most Powerful (UMP) Test

The concept of Neyman Pearson Lemma is further extend in Uniformly Most Powerful (UMP) Test on simple vs composite hypothesis test.

For a simple vs composite hypothesis test on $\theta$, which the parameter to test $\theta$ is in $\Theta$, where $\Theta$ is the set of all values $\theta$ that can take.

$$
H_0: \theta \in \Theta_0 \text{ vs&nbsp;&nbsp;} H_1: \theta \in \Theta - \Theta_0
$$

The UMP is defined by (However, UMP may no exist, see example below)

$$
\begin{alignat*}{3}
\alpha                        & =\max\limits_{\theta \in \Theta_0} P(\vec{x} \in R_* ; \theta)                               &&\text{ and }     & \\
P(\vec{x} \in R_* ; \theta) & \ge P(\vec{x} \in R;\theta) && \text{, for all $\theta \in \Theta - \Theta_0$,} & \\
\end{alignat*}
$$

&nbsp;

###  Example - Neyman Pearson Lemma simple vs simple 
Suppose $X_1,X_2,..,X_n$ is a random sample from exponential distribution with rate $\lambda \gt 0$. Find the best test of significance level(size) $\alpha$

$$
\begin{alignat*}{2}
H_0: \lambda             &=\lambda_0 \text{ vs&nbsp;&nbsp;} H_1: \lambda=\lambda_1\\
\text{where $\lambda_1$} & \gt \lambda_0\\
\end{alignat*}
$$

Pdf of exponential distribution is $f(x,\lambda)= \lambda e^{-\lambda x}$, therefore the join pdf of $X_1,X_2,..,X_n$ is

$$
\begin{alignat*}{2}
f(\vec{x},\lambda) &=\prod_{i=1}^{n} f(x_i,\lambda)\\
                   &=\prod_{i=1}^{n} \lambda e^{-\lambda x_i}\\   
                   &=\lambda^n e^{-\lambda \sum \limits_{i=1}^{n} x_i}\\   
\end{alignat*}
$$

So the "likelihood" ratio $\Huge \frac {f(\vec{x},\theta_0)} {f(\vec{x},\theta_1)}$ is

$$
\begin{alignat*}{2}
\frac {f(\vec{x},\lambda_0)} {f(\vec{x},\lambda_1)} &=\frac {\lambda_0^n e^{-\lambda_0 \sum \limits_{i=1}^{n} x_i}} {\lambda_1^n e^{-\lambda_1 \sum \limits_{i=1}^{n} x_i}}\\
&={\Big{(}\frac {\lambda_0} {\lambda_1}}\Big{)}^n  e^{-(\lambda_0-\lambda_1)\sum \limits_{i=1}^{n} x_i} \\
\end{alignat*}
$$

Neyman Pearson Lemma said we reject $H_0$ in favor of $H_1$ for a constant $c$ to be determined

$$
\begin{alignat*}{3}
\frac {f(\vec{x},\lambda_0)} {f(\vec{x},\lambda_1)} & \le c &\\
{\Big{(}\frac {\lambda_0} {\lambda_1}}\Big{)}^n  e^{-(\lambda_0-\lambda_1)\sum \limits_{i=1}^{n} x_i} & \le c & \\
e^{-(\lambda_0-\lambda_1)\sum \limits_{i=1}^{n} x_i} & \le {\Big{(}\frac {\lambda_1} {\lambda_0}}\Big{)}^n c &\\
e^{-(\lambda_0-\lambda_1)\sum \limits_{i=1}^{n} x_i} & \le c_1 && \space n, \lambda_0, \lambda_1 \text{ are constant, the right hand side is another constant, let it be $c_1$}\\
-(\lambda_0-\lambda_1)\sum \limits_{i=1}^{n} x_i & \le c_2 && \text{take log on both sides, $log(c_1)$ is another constant, let it be $c_2$}\\
\sum \limits_{i=1}^{n} x_i & \le c_3 && \text{....$(\*)$}\\
 &  && \text{Since $\lambda_1 \gt \lambda_0$, $-(\lambda_0-\lambda_1)$ is +ve,}\\
 &  && \text{divide both sides by $-(\lambda_0-\lambda_1)$ won't flip the direction of inequality,}\\
 &  && \text{and the right hand side become a new constant } c_3\\
\end{alignat*}
$$

So Neyman Pearson Lemma give the below test, but can we express $\sum_{i=1}^n x_i$ in terms of a known distribution ?

$$
\alpha =P( \sum \limits_{i=1}^{n} x_i \le c_3; \lambda_0)
$$

What if we divide both side of the inequality by $n$ (Noting that, $\overline{X} = \frac{1}{n} \sum_{i=1}^{n} x_i $) ? 

$$
\begin{alignat*}{2}
\alpha =P( \sum \limits_{i=1}^{n} x_i \le c_3; \lambda_0)\\
\alpha =P( \frac{1} {n} \sum \limits_{i=1}^{n} x_i \le \frac{1} {n} c_4; \lambda_0)\\
\alpha =P( \overline{X} \le c_5; \lambda_0) & \text{\quad .... $(1)$}\\
                                            & \text{\quad $n$ is a constant, so we have another constant $c_5$}\\
\end{alignat*}
$$

Do we know anything about $\overline{X}$ of exponential distribution ?  We know:
1. $\overline{X}$ of $n$ iid exponential of $X \sim exp(\lambda)$ is a gamma of $\Gamma(n,n\lambda)$
2. A chi-squared distribution, $\chi^2(n)$, is special case of a gamma distribution of $\Gamma(\frac{n}{2},\frac {1}{2})$ 

$$
\begin{alignat*}{3}
\overline{X} &\sim \Gamma(n,n\lambda_0) &  && \\
2n\lambda_0 \overline{X} &\sim \Gamma(n,\frac {n\lambda_0}{2n\lambda_0})  &  && \\
2n\lambda_0 \overline{X} &\sim \Gamma(n,\frac {1}{2})  &  && \\
2n\lambda_0 \overline{X} &\sim \Gamma(\frac{2n}{2},\frac {1}{2})  &  && \\
2n\lambda_0 \overline{X} &\sim \chi^2(2n) &  && \\
\end{alignat*}
$$

Multiple both sides of the inequality in $(1)$ and substitute the above, the test becomes

$$
\begin{alignat*}{3}
\alpha &=P( \overline{X} \le c_5; \lambda_0) &  & &&\\
\alpha &=P( 2n\lambda_0 \overline{X}  \le 2n\lambda_0 c_5; \lambda_0) &  & &&\\
\alpha &=P( \chi^2(2n) \le 2n\lambda_0 c_5; \lambda_0) &  & &&\\
\end{alignat*}
$$

The critical value $c_5$ can be resolved by lookup the quantile from a $\chi^2$ table

$$
\begin{alignat*}{1}
2n\lambda_0 c_5=\chi^2_{1-\alpha,2n}\\
c_5 = \frac{\chi^2_{1-\alpha,2n}} {2n\lambda_0}
\end{alignat*}
$$

So according to Neynam Pearson Lemma the best test for our exponential samples of the below simple vs simple hypothesis test

$$
\begin{alignat*}{2}
H_0: \lambda             &=\lambda_0 \text{ vs&nbsp;&nbsp;} H_1: \lambda=\lambda_1\\
\text{where $\lambda_1$} & \gt \lambda_0\\
\end{alignat*}
$$

is

$$
\overline{X} \le \frac{\chi^2_{1-\alpha,2n}} {2n\lambda_0}
$$

###  Example - UMP simple vs composite
Further on the example of the above let's define a simple vs composite test

$$
\begin{alignat*}{2}
H_0: \lambda             &=\lambda_0 \text{ vs&nbsp;&nbsp;} H_1: \lambda \gt \lambda_0\\
\end{alignat*}
$$

Based on the previous Neynam Pearson Lemma on simple vs smimple test, we know the best test of 

$$
\begin{alignat*}{2}
H_0: \lambda             &=\lambda_0 \text{ vs&nbsp;&nbsp;} H_1: \lambda=\lambda_1\\
\text{where $\lambda_1$} & \gt \lambda_0\\
\end{alignat*}
$$

is

$$
\overline{X} \le \frac{\chi^2_{1-\alpha,2n}} {2n\lambda_0}
$$

Note in step $(\*)$ of deriving the Neynam Pearson Lemma best test, we make use of the assumption that $\lambda_1 > \lambda_0$, to reach our conclusion.  And now the $H_1$ of our UMP test is the same as the previous asspumption.  Therefore the UMP best test of 

$$
\begin{alignat*}{2}
H_0: \lambda             &=\lambda_0 \text{ vs&nbsp;&nbsp;} H_1: \lambda \gt \lambda_0\\
\end{alignat*}
$$

is also

$$
\overline{X} \le \frac{\chi^2_{1-\alpha,2n}} {2n\lambda_0}
$$

For the UMP in the reverse direction ($\lambda \lt \lambda_0$).i.e.

$$
\begin{alignat*}{2}
H_0: \lambda             &=\lambda_0 \text{ vs&nbsp;&nbsp;} H_1: \lambda \lt \lambda_0\\
\end{alignat*}
$$

&nbsp;

We can also make use the result of the Neyman Pearson Lemma of simple vs simple.  Note in step $(\*)$ of deriving the Neynam Pearson Lemma best test, we make use of the assumption that $\lambda_1 > \lambda_0$, to reach our conclusion.  In reverse the case of $\lambda_1 < \lambda_0$, the sign of the inequality will be flipped  

$$
\begin{alignat*}{3}
-(\lambda_0-\lambda_1)\sum \limits_{i=1}^{n} x_i & \le c_2 && \\
\sum \limits_{i=1}^{n} x_i & \ge c_3 && \text{....$(\*')$}\\
 &  && \text{Since $\lambda_1 \lt \lambda_0$, divide both sides by $-(\lambda_0-\lambda_1)$ will flip the sign of inequality,}\\
 &  && \text{and the right hand side become a new constant again}\\
\end{alignat*}
$$

So with the flip of the inequality in $(\*')$ the best test for 

$$
\begin{alignat*}{2}
H_0: \lambda             &=\lambda_0 \text{ vs&nbsp;&nbsp;} H_1: \lambda \lt \lambda_0\\
\end{alignat*}
$$

is

$$
\overline{X} \ge \frac{\chi^2_{1-\alpha,2n}} {2n\lambda_0}
$$

&nbsp;

Note we may not always able to find the UMP test, for our exponential example of we cannot find the test for 

$$
\begin{alignat*}{2}
H_0: \lambda             &=\lambda_0 \text{ vs&nbsp;&nbsp;} H_1: \lambda \ne \lambda_0\\
\end{alignat*}
$$

This is because $\lambda$ cannot be greater than $\lambda_0$ **AND** smaller than $\lambda_0$.  We cannot simplify the $(*)$ inequality further in Neyman Pearson test.  So the UMP test for  $\lambda \ne \lambda_0$ does not exist. (There is no test **Uniformly** applicable to test the condition $H_1: \lambda \ne \lambda_0$ for exponential).  

There exists some distribution that the UMP best test **may** exist for $H_1: \theta \ne \theta_0$ if its pdf gives the Neyman Pearson ratio of best test would not flip the direction of the inequality no matter $\theta \gt \theta_0$ **and** $\theta \lt \theta_0$.
