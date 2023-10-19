The ratio of standard normal $Z\sim N(0,1)$ and $\sqrt{\frac {\chi^2(n)}{n}}$ is a distribution and let's call it the t-distribution with degree of freedom $n$.

$$
t(n) \sim \frac{Z} {\sqrt{\dfrac{\chi^2(n)}{n}}}
$$

&nbsp;

Sample mean $\overline{𝖷}$ has a normal distribution with mean $\mu$ and variance $\frac {\sigma^2}{n}$, where $n$ is the sample size.

Often times, the population variance $\sigma^2$ and hence $\frac {\sigma^2}{n}$ is unknown. 

We could use 𝖲ample variance $S^2$ in place of $\sigma^2$ to estimate population mean $\mu$.  However, when the sample size is small the approximation is not good. 

So we look into the distribution below, instead of taking it converge to Standard Normal Distribution when $n$ is large.

$$
\frac {\overline X -\mu}{\frac{S}{\sqrt{n}}}
$$

It can be shown that the above distribution can be express in terms of the ratio of Standard Normal $Z$ and $\chi^2(n-1)$ distribution with as below, which is the t-distribution with degree of freedom $(n-1)$ as defined at the very beginning of this article.

$$
\begin{alignat*}{3}
\frac {\overline X -\mu}{\frac{S}{\sqrt{n}}} &= \frac {\overline X -\mu}{\frac{S}{\sqrt{n}}} \cdot \frac{\sigma}{\sigma}&&\\
&= \frac {\overline X -\mu}{\frac{\sigma}{\sqrt{n}}} \cdot \frac{\sigma}{S}&&\\
&= \dfrac {\overline X -\mu}{\dfrac{\sigma}{\sqrt{n}}} \Bigg{/} \dfrac{S}{\sigma}&&\\
&= \dfrac {\overline X -\mu}{\dfrac{\sigma}{\sqrt{n}}} \Bigg{/} \sqrt{\dfrac{S^2}{\sigma^2}}&&\\
&= \dfrac {\overline X -\mu}{\dfrac{\sigma}{\sqrt{n}}} \Bigg{/} \Big{(}\sqrt{\dfrac{S^2}{\sigma^2}} \cdot \sqrt{\dfrac{(n-1)}{(n-1)}} \Big{)}&&\\
&= \dfrac {\overline X -\mu}{\dfrac{\sigma}{\sqrt{n}}} \Bigg{/} \Big{(} \sqrt{\dfrac{\dfrac{(n-1)S^2} {\sigma^2}} {(n-1)}} \Big{)}&&\\
&= \dfrac {Z}  {\sqrt{\dfrac{\chi^2(n-1)} {(n-1)}}}&& \text {Note $\dfrac {\overline X -\mu}{\dfrac{\sigma}{\sqrt{n}}} \sim Z$; and $\dfrac{(n-1)S^2} {\sigma^2} \sim \chi^2(n-1)$}\\
&\sim t(n-1) &&\text {above is ratio of standard normal $Z$ and $\sqrt{\frac {\chi^2(n-1)}{n-1}}$, i.e. It is a $t(n-1)$ distribution}\\
\end{alignat*}
$$