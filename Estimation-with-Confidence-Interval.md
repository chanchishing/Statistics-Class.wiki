## Estimating  $\mu$ from $n$ samples from an underlying Normal Distribution when population $\sigma$ is known
The confidence interval is as below, with $z$ is determined by required confidence interval from standard normal table

$$
\bar{X} \pm z\frac {\sigma}{\sqrt{n}}
$$


&nbsp;

## Estimating  $\mu$ from $n$ samples from any underlying distribution when population $\sigma$ is known and $n$ is large
The confidence interval is as  below, with $z$ is determined by required confidence interval from standard normal table

$$
\bar{X} \pm z\frac {\sigma}{\sqrt{n}}
$$

&nbsp;

## Estimating  $\mu$ from $n$ samples from any underlying distribution when population $\mu$ and $\sigma$ is unknown and $n$ is large
The confidence interval is as below.  Z (standard normal) distribution can still be used due to $n$ is large, with $z$ is determined by required confidence interval from standard normal table.  We use sample variance $S$ in place of population variance $\sigma$ due to $\sigma$ is unknown.

$$
\bar{X} \pm z\frac {S}{\sqrt{n}}
$$

$S^2$ is defined as below and it can be shown that it converge to $\sigma^2$ as $n$ approaches $\infty$.

$$
S^2 =\frac  {\sum_{i=1}^{n} (x_i-\bar{X})^2}  {(n-1)}
$$

$$
\frac {\sum_{i=1}^{n}x_i} {(n-1)}
$$

$$
\frac {\sum_{k=1}^{n}x_k = x_1 + x_2 + \cdots + x_{n-1} + x_n} {1}
$$