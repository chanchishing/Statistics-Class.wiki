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

Example

Using [Method of Moment Estimation](https://github.com/chanchishing/Statistics-Class/wiki/Using-Method-of-Moments-Estimation-to-estimate-Distribution-Parameters) to estimate $\lambda$ of a exponential and we get

$$
\begin{alignat*}{4}
&&\hat{\theta}&=\hat{\lambda} && \\
&& &=\frac{1}{\overline{X}} && where\ \overline{X}=\frac{1}{n}\sum_i^n X_i\\
\\
\\
&&E[\hat{\theta}]&=E\Big{[}\frac{1}{\overline{X}}\Big{]} && \ \ \ note:\ \frac{1}{\overline{X}}\ here\ is\ \hat{\theta}\ it\ is\ a\ random\ variable\ not\ 1\ divided\ by\ \overline{x}\\
&& &=E\Bigg{[}\frac{n}{\sum\limits_{i}^{n} X_i}\Bigg{]} &&\ \ \ by\ applying\ LOTUS\ on\ \frac{1}{\overline{X}} where\ \overline{X}=\frac{1}{n}\sum_i^n X_i\\
&& &=n E\Bigg{[}\frac{1}{\sum\limits_{i}^{n} X_i}\Bigg{]} && \\
\end{alignat*}
$$
 

