Sample mean $\overline{𝖷}$ has a normal distribution with mean $\mu$ and variance $\frac {\sigma^2}{n}$, where $n$ is the sample size.

Often times, the population variance $\sigma^2$ and hence $\frac {\sigma^2}{n}$ is unknown. 

We could use 𝖲ample variance $S^2$ in place of $\sigma^2$ to estimate population mean $\mu$.  However, when the sample size is small the approximation is not good. 

So we look into the distribution below, instead of taking it converge to Standard Normal Distribution when $n$ is large.

$$
\frac {\overline X -\mu}{\frac{S}{\sqrt{n}}}
$$

It can be shown that the above distribution can be express in terms of Standard Normal $Z$ and $\chi^2$ distribution with degree of freedom $(n-1)$ as below and this distribution is named as t-distribution with degree of freedom $(n-1)$.

$$
\frac {\overline X -\mu}{\frac{S}{\sqrt{n}}} = \frac {Z} {\chi^2(n-1)} \sim t(n-1)
$$