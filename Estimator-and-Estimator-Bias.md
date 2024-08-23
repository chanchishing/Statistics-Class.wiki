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
Using method of Moment Estimation to estimate $\lambda$ of a exponential and we get

$$
\begin{alignat*}{4}
&&\hat{\theta}&=\hat{\lambda} && \\
&& &=\frac{1}{\overline{X}} && \\
\end{alignat*}
$$
 

