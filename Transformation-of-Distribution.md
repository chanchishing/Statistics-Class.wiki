
Suppose that $X$ is continuous distribution with PDF $f_X(x)$ and CDF $F_X(x)$.  Therefore $\int_{\infty}^{-\infty} f_X(x) dx = F_X(x)$ and $f_X(X)= \frac {d}{dx} F_X(x)$

Let $g(x)$ be a continuous, differentiable, and invertible function and $g$ is either strictly increasing or strictly decreasing.  

Let $Y=X(g(x))$,i.e. $X$ is transform to $Y$ by $g(x)$, what is PDF of the transformed $Y$, $f_Y(y)$ ?

It can be shown that

$$
f_Y(y)=f_X(g^{-1}(y)) \cdot \bigg|\frac {d} {dx} g^{-1}(y)\bigg|\text{    where } g^{-1}(y) \text{ is the inverse of the transformation function } g(y)
$$