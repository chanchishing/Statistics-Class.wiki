### Variance Definition

$$
\begin{alignat*}{4}
&&Var[X]&=E[(X-\mu)^2] && \text{where }\mu \text { is }E[X]\\
\\
&&E[X]&=\int_{-\infty}^\infty x\ f(x)\ dx && (continuous)\\
\end{alignat*}
$$


### Properties

Expectation of Transformation of Random Variable Law of the Unconscious Statistician (LOTUS) (can be proved by using Transformation of Distribution formula).  

$$
\begin{alignat*}{4}
&&E[g(X)]&=\sum_x g(x)\ P(X=x) && (discrete)\\
\\
&&E[g(X)]&=\int_{-\infty}^\infty g(x)\ f(x)\ dx && (continuous)\\
\\
&&E[g(X,Y)]&=\sum_x \sum_y g(x,y)\ P(X=x,Y=y) && (discrete\ joint\ probability)\\
\\
&&E[g(X,Y)]&=\int_{-\infty}^\infty \int_{-\infty}^\infty g(x,y)\ f_{X,Y}(x,y)\ dy\ dx && (continuous\ joint\ probability)\\
\end{alignat*}
$$

Expectation of Linear Transformation of Random Variable

$$
\begin{alignat*}{4}
&&E[aX+b]&= aE[X]+b && \\
\\
&&E[X+Y]&= E[X]+E[Y] && \\
\\
&&E[aX+bY]&= aE[X]+bE[Y] && \\
\end{alignat*}
$$

Expectation of Random Variable Product

$$
\begin{alignat*}{4}
&&E[XY]&=E[X]E[Y] && (only\ if\ X\ and\ Y\ are\ independent)\\
\\
&&E[g(X)h(Y)]&=E[g(X)]E[h(Y)] && (only\ if\ X\ and\ Y\ are\ independent)\\
\\
&& & &&\text{Note the above product is not proof of X and Y's independency}
\end{alignat*}
$$

