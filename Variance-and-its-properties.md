### Variance Definition

$$
\begin{alignat*}{4}
&&Var[X]&=E[(X-\mu)^2] && \text{where }\mu \text { is }E[X]\\
\\
&& &=E[X^2]-(E[X])^2  &&\\
\\
&&Var[X]&=\sum_x P(X=x)\ (x-\mu)^2&& (discrete)\\
\end{alignat*}
$$


### Properties

$$
\begin{alignat*}{4}
&&Var[aX]&=a^2Var[X] && \\
\\
&&Var[aX+b]&=a^2Var[X] && \\
\\
&&Var[aX+bY]&=a^2Var[X] + b^2Var[X] + 2abCov(X,Y) && \\
\\
&&Var[aX+bY]&=a^2Var[X] + b^2Var[X] && \text{only when X and Y are independent such that Cov(X,Y) is zero}\\
\end{alignat*}
$$

