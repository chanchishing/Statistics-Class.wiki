## Definition

$X$ is a Gamma distribution where $x$ is $0 \le x \lt \infty$ with parameters $\alpha$ and $\beta$ that $\alpha \gt 𝟢$ and $\beta \gt 0$

$$
X \sim \Gamma(\alpha,\beta)
$$

The pdf of $X$ is

$$
f(x)=\frac {1}{\Gamma(\alpha)} x^{\alpha-1}\beta^\alpha e^{-\beta x}
$$

where $\Gamma(\alpha)$ is a Gamma function, defined as 

$$
\begin{gathered}
\Gamma(\alpha)= \int_0^\infty x^{\alpha-1} e^{-x}dx\\
\quad\quad\quad\space=\int_0^\infty \beta^\alpha x^{\alpha-1} e^{-\beta x}dx
\end{gathered}
$$

## Properties of Gamma Function Γ(α)
With the above definition of Gamma Function, it can be shown that

Property 1

$$
\Gamma(1)=1
$$

Property 2

$$
\Gamma(\alpha)=(\alpha-1)\Gamma(\alpha-1)
$$

Property 3, if $n$ is a positive integer

$$
\begin{gathered}
\Gamma(n)=(n-1)\Gamma(n-1)\\
\qquad\qquad\qquad=(n-1)(n-2)\Gamma(n-2)\\
\space=\vdots\qquad\qquad\\
=(n-1)!\text {  }
\end{gathered}
$$

## Properties of Gamma Distribution Γ(α,β)
* **$\chi^2$ Distribution is a special case of Gamma Distribution**

$$
X \sim \chi^2(n)
$$

$$
\quad\quad \sim \Gamma(\frac{n}{2},\frac{1}{2})
$$

* **Scalar Multiple of Gamma Distribution**

For a Gamma Distribution of $X \sim \Gamma(\alpha,\beta)$, and $c$ is a constant greater than $0$

Let's define a new random variable is multiple of $X$,

$$
Y=cX
$$

It can be shown that

$$
Y\sim\Gamma(\alpha,\frac {\beta} {c})
$$

* **Sum of n independent Gamma Distribution with same parameter**

For 

$$
\begin{gathered}
X_1,X_2,..,X_n \overset{\text{iid}}{\sim} \Gamma(\alpha,\beta)\\
\end{gathered}
$$

It can be shown that

$$
\begin{gathered}
\sum\limits_{i=1}^{n} X_i \sim \Gamma(n\alpha,\beta)
\end{gathered}
$$

* **Transform Gamma Distribution to $\chi^2$ distribution**

We can make use of the above two properties to transform a Gamma Distribution to $\chi^2$ distribution

For Example, let $X$ be a Gamma distribution with first parameter ($\alpha$) is $n$ and second parameter is $\beta$, we can transform $X$ to $\chi^2$ as below 

$$
\begin{gathered}
X \sim \Gamma(n,\beta)\\
\\
2\beta X \sim \Gamma(n,\frac {\beta} {2\beta})\\
\qquad \sim \Gamma(n,\frac {1} {2})\\
\qquad \space \sim \Gamma(\frac{2}{2} n,\frac {1} {2})\\
\qquad \space \sim \Gamma(\frac{2n}{2},\frac {1} {2})\\
2\beta X \sim \chi^2(2n)
\end{gathered}
$$

* **An exponential Distribution $exp(\lambda)$ is a special case of is a Gamma Distribution where $\alpha=1$ and $\beta=\lambda$**

$$
\begin{gathered}
X\sim\Gamma(1,\lambda)\\
\\
f_X(x)=\frac {1}{\Gamma(1)} \lambda^1 e^{-\lambda x}\\
=\frac {1}{1!} \lambda e^{-\lambda x}\\
\qquad\qquad\qquad\qquad=\lambda e^{-\lambda x}, \space is\space the\space pdf\space of\space exp(\lambda)
\end{gathered}
$$

* **Sum of identical Exponential Distribution is a Gamma Distribution**

The sum of $n$ exponential disribution $exp(\lambda)$ is a $\Gamma(n, \lambda)$ distribution.

$$
\begin{gathered}
if\space X_i \sim exp(\lambda)\\
\\
\sum\limits_{i=1}^{n} X_i \sim \Gamma(n,\lambda)
\end{gathered}
$$