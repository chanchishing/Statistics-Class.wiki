Let $X_𝟣, 𝖷_𝟤,... 𝖷_𝗇$  be a random sample from some distribution with pdf $f(x;\theta)$
Consider estimating some $\tau (\theta))$

Suppose that $\widehat {\tau(\theta)}$ is any unbiased estimator of $\tau (\theta)$


Then the variance of the estimator cannot be smaller than the CRLB as below

$$
Var[\widehat {\tau(\theta)}] \ge \frac{[\tau^{'}(\theta)]^2} {I_n(\theta)} =CRLB
$$

$I_n(\theta)$ is called the Fisher Information which is

$$
I_n(\theta)=E[\big{(}\frac{\partial}{\partial \theta} ln \space f(\overrightarrow{x};\theta) \big{)}^2]
$$
