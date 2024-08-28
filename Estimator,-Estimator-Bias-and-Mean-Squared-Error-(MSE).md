### Estimator and Bias
A statistics estimator, $\hat{\theta}$, estimates value of parameter(s) , $\theta$, of a distribution based on samples taken from the underlying random variable being estimated.  As an estimator is based on samples from the underlying population, the estimator itself is also a random variable.  i.e. The estimate result can varies because sample taken from population is not always the same.

An estimator $\hat{\theta}$, is unbiased if its expected value is equal to the parameter value to being estimated; otherwise the estimator is biased. 

$$
\begin{alignat*}{4}
&&if\ E[\hat{\theta}]&=\theta && \hat{\theta}\ is\ unbiased\\
\\
&&if\ E[\hat{\theta}]&<>\theta && \hat{\theta}\ is\ biased\\
\end{alignat*}
$$

From above, if we denote $B(\hat{\theta})$ as the bias of estimator $\hat{\theta}$, we have

$$
\begin{alignat*}{4}
&&B(\hat{\theta}) &= E[\hat{\theta}] - \theta && \\
\end{alignat*}
$$

Note $B(\hat{\theta})$ is not a random variable (is a constant value) as $E[\hat{\theta}]$ and $\theta$ are constant values.




Example

Using [Method of Moment Estimation](https://github.com/chanchishing/Statistics-Class/wiki/Using-Method-of-Moments-Estimation-to-estimate-Distribution-Parameters) to estimate $\lambda$ of a exponential and we get

$$
\begin{alignat*}{4}
&&\hat{\theta}&=\hat{\lambda} && \\
&& &=\frac{1}{\overline{X}} && where\ \overline{X}=\frac{1}{n}\sum_i^n X_i\\
&& & &&taking\ n\ iid\ samples\ from\ the\ exponential\ random\ variable\ X\ to\ estimate\ \lambda\\
\\
\\
&&E[\hat{\theta}]&=E\Big{[}\frac{1}{\overline{X}}\Big{]} && \ \ \ note:\ \frac{1}{\overline{X}}\ here\ is\ \hat{\theta}\ it\ is\ a\ random\ variable\ not\ 1\ divided\ by\ \overline{x}\\
&& &=E\Bigg{[}\frac{n}{\sum\limits_{i}^{n} X_i}\Bigg{]} &&\ \ \ by\ applying\ LOTUS\ on\ \frac{1}{\overline{X}} where\ \overline{X}=\frac{1}{n}\sum_i^n X_i\\
&& &=n E\Bigg{[}\frac{1}{\sum\limits_{i}^{n} X_i}\Bigg{]} && \\
&& &=n E\Bigg{[}\frac{1}{Y}\Bigg{]} && Let\ Y\ be\ a\ random\ variable\ equal\ to\ sum\ of\ n\ iid\ exponential\ random\ variable\ X \\
\end{alignat*}
$$

Note the below properties of [Gamma Distribution](https://github.com/chanchishing/Statistics-Class/wiki/Gamma-Distribution):
1) Exponential random variable is a special case of Gamma random variable with $\alpha =1$ and $\beta = \lambda$, therefore we can write X as Gamma

$$
\begin{alignat*}{4}
&&X &\sim exp(\lambda) && \\
&&  &\sim \Gamma(1,\lambda) && \\
\end{alignat*}
$$

2) Sum of $n$ independent $\Gamma(\alpha,\beta)$ is also a Gamma with parameter $\Gamma(n\alpha,\beta)$, therefore sum of exponential $Y$ above is $\Gamma(n,\lambda)$
 
Apply LOTUS to $nE[\frac{1}{Y}]$ of $\hat{\theta}$ above using pdf of $\Gamma(n,\lambda)$ we have

$$
\begin{alignat*}{4}
&&E[\hat{\theta}]&=n E\Bigg{[}\frac{1}{Y}\Bigg{]} && \\
&& &=n \int_{0}^{\infty} \frac{1}{y} \frac{1}{\Gamma(n)}\lambda^ny^{n-1}e^{-\lambda y} dy && \\
&& &=n \int_{0}^{\infty} \frac{1}{\Gamma(n)}\lambda^ny^{n-2}e^{-\lambda y} dy && \\
&& &=n \int_{0}^{\infty} \frac{\lambda}{\Gamma(n)}\lambda^{n-1}y^{(n-1)-1}e^{-\lambda y} dy && \\
&& &=n \int_{0}^{\infty} \frac{\lambda}{(n-1)\Gamma(n-1)}\lambda^{n-1}y^{(n-1)-1}e^{-\lambda y} dy &&\ \ \ \ \because \Gamma(n)=(n-1)\Gamma(n-1)\\
&& &=\frac{n\lambda}{(n-1)} \int_{0}^{\infty} \frac{1}{\Gamma(n-1)}\lambda^{n-1}y^{(n-1)-1}e^{-\lambda y} dy && \\
&& &=\frac{n\lambda}{(n-1)} &&\ \ \ \ \because \int_{0}^{\infty} \frac{1}{\Gamma(n-1)}\lambda^{n-1}y^{(n-1)-1}e^{-\lambda y} dy = 1\\
&& &                        &&\ \ \ \ \ \ \ \ \ this\ definite\ integral\ sum\ the\ PDF\ of\ \Gamma(n-1,\lambda)\ for\ the\ whole\ support,\ it\ is\ 1\\
\\
&& &<> \lambda  &&\ \ \ \ \because \theta\ is\ \lambda\ and\ E[\hat{\theta}]<>\lambda, \\
&& &            &&\ \ \ \ \ \ \ \ \hat{\theta}\ is\ biased\ estimator\ of\ \lambda
\end{alignat*}
$$

Also note we could find an unbiased estimator of $\lambda$ by some algebraic manipulation using the above result.

$$
\begin{alignat*}{4}
&&E[\hat{\theta}]&=\frac{n\lambda}{(n-1)}  && \\
&&\frac{n-1} {n}E[\hat{\theta}] &= \lambda && \\
&&\frac{n-1} {n}n E\Bigg{[}\frac{1}{\overline{Y}}\Bigg{]} &= \lambda && \\
&&n-1 E\Bigg{[}\frac{1}{\sum\\limits_{i}^{n} X_i}\Bigg{]} &= \lambda && \\
&&E\Bigg{[}\frac{n-1}{\sum\\limits_{i}^{n} X_i}\Bigg{]} &= \lambda && \\
\\
&&\therefore\ \hat{\lambda} &= \frac{n-1}{\sum\\limits_{i}^{n} X_i} && \\
\end{alignat*}
$$

***

### Mean Squared Error (MSE) of an Estimator

The Mean Squared Error (MSE) of an Estimator is defined as

$$
\begin{alignat*}{4}
&&MSE(\hat{\theta})&=E[(\hat\theta -\theta)^2]  &&\ \ \ \ \ with\ some\ algebraic\ manipulation\ we\ have\ \\
&&                 &=Var[\hat\theta] - (B(\hat{\theta}))^2 &&\\
\end{alignat*}
$$

$MSE(\hat{\theta})$ is equal to $Var[\hat\theta]$ if there is no bias (i.e., $B(\hat{\theta})=0$).  We could use estimators' MSEs to compare different estimators of the same parameter to trade off variance and bias of these estimators.

### Relative Efficiency of Unbiased Estimators

The relative efficiency of unbiased estimators $\hat{\theta_1}$ and $\hat{\theta_2}$ is defined as

$$
\begin{alignat*}{4}
&&Eff(\hat{\theta_1},\hat{\theta_2})&=\frac{Var[\hat{\theta_2}]}{Var[\hat{\theta_1}]}  && \\
\end{alignat*}
$$

Therefore $\theta_1$ is more efficient than $\theta_2$ if $Eff(\hat{\theta_1},\hat{\theta_2})\gt 1$