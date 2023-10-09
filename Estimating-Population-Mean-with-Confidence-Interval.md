## Estimating _μ_ from _n_ samples from an underlying Normal Distribution when population _σ_ is known
The confidence interval is as below, with $z$ is determined by required confidence interval from standard normal table

$$
\overline{X} \pm z\frac {\sigma}{\sqrt{n}}
$$


&nbsp;

## Estimating _μ_ from _n_ samples from any underlying distribution when population _σ_ is known and _n_ is large
The confidence interval is as  below, with $z$ is determined by required confidence interval from standard normal table

$$
\overline{X} \pm z\frac {\sigma}{\sqrt{n}}
$$

&nbsp;

## Estimating _μ_ from _n_ samples from any underlying distribution when population _σ_ is unknown and _n_ is large
Z (standard normal) distribution can still be used due to $n$ is large, with $z$ is determined by required confidence interval from standard normal table.  We use sample standard deviation $S$ in place of population standard deviation $\sigma$ due to $\sigma$ is unknown.  The confidence interval is as below.

$$
\overline{X} \pm z\frac {S}{\sqrt{n}}
$$

The sample variance $S^2$ (i.e. sample standard deviation) is defined as below and it can be shown that it converge to $\sigma^2$ as $n$ approaches $\infty$.

$$
S^2 =\frac  {\sum\limits_{i=1}^{n}  (x_i-\overline{X})^2}  {(n-1)} \xrightarrow{P} \sigma^2
$$

&nbsp;

## Estimating _μ_ from _n_ samples from underlying Normal Distribution when population _σ_ is unknown and _n_ is small (_n<=30_)
Z distribution **cannot** be used when $n$ is mall, t-distribution with $(n-1)$ degree of freedom  is used instead.  $t$ is determined by required confidence interval from [t-distribution](https://github.com/chanchishing/Statistics-Class/wiki/t%E2%80%90Distribution) table of degree of freedom $(n-1)$.  The sample standard deviation $S$ is also used due to $\sigma$ is unknown.  The confidence interval is as below.

$$
\overline{X} \pm t\frac {S}{\sqrt{n}}
$$
