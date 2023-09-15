## Definition

$X$ is a Gamma distribution with parameters $\alpha$ and $\beta$, with $\alpha \gt 𝟢$ and $\beta \gt 0$

$$
X \sim \Gamma(\alpha,\beta)
$$

The pdf of $X$ is

$$
f(x)=\frac {1}{\Gamma(\alpha)} \beta^\alpha e^{-\beta x}
$$

where $\Gamma(\alpha)$ is a Gamma function, defined as 

$$
\begin{gathered}
\Gamma(\alpha)= \int_0^\infty x^{\alpha-1} e^{-x}dx\\
\quad\quad\quad\space=\int_0^\infty \beta^\alpha x^{\alpha-1} e^{-\beta x}dx
\end{gathered}
$$

## Properties of Gamma Function $\Gamma(\alpha)$
With the above definition of Gamma Function, tt can be shown that

Property 1

$$
\Gamma(1)=1
$$

Property 2

$$
\Gamma(\alpha)=(\alpha-1)\Gamma(\alpha-1)
$$

Property 3, when$n$ is a positive integer

$$
\begin{gathered}
\Gamma(n)=(n-1)\Gamma(n-1)\\
\qquad\qquad\qquad=(n-1)(n-2)\Gamma(n-2)\\
\space=\vdots\qquad\qquad\\
=(n-1)!\text {  }
\end{gathered}
$$