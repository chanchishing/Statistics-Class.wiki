## Estimating  $\mu$ from $n$ samples from an underlying Normal Distribution when population $\sigma$ is known
The confidence interval is as below, with $z$ is determined by required confidence interval from standard normal table

$$
\overline{X} \pm z\frac {\sigma}{\sqrt{n}}
$$


&nbsp;

## Estimating  $\mu$ from $n$ samples from any underlying distribution when population $\sigma$ is known and $n$ is large
The confidence interval is as  below, with $z$ is determined by required confidence interval from standard normal table

$$
\overline{X} \pm z\frac {\sigma}{\sqrt{n}}
$$

&nbsp;

## Estimating  $\mu$ from $n$ samples from any underlying distribution when population $\mu$ and $\sigma$ is unknown and $n$ is large
Z (standard normal) distribution can still be used due to $n$ is large, with $z$ is determined by required confidence interval from standard normal table.  We use sample standard deviation $S$ in place of population standard deviation $\sigma$ due to $\sigma$ is unknown.  The confidence interval is as below.

$$
\overline{X} \pm z\frac {S}{\sqrt{n}}
$$

The sample variance $S^2$ (i.e. sample standard deviation) is defined as below and it can be shown that it converge to $\sigma^2$ as $n$ approaches $\infty$.

$$
S^2 =\frac  {\sum\limits_{i=1}^{n}  (x_i-\overline{X})^2}  {(n-1)} \xrightarrow{P} \sigma^2
$$

&nbsp;

## Estimating $\mu$ from $n$ samples from underlying Normal Distribution when population $\mu$ and $\sigma$ is unknown and $n$ is small ($n<=30$)
Z distribution **cannot** be used when $n$ is mall, t-distribution with $(n-1)$ degree of freedom  is used instead.  $t$ is determined by required confidence interval from t-distribution table of degree of freedom $(n-1)$.  The sample standard deviation $S$ is also used due to $\sigma$ is unknown.  The confidence interval is as below.

$$
\overline{X} \pm t\frac {S}{\sqrt{n}}
$$
