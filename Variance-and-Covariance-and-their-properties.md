### Variance Definition

$$
\begin{alignat*}{4}
&&Var[X]&=E[(X-\mu)^2] && \text{where }\mu \text { is }E[X]\\
\\
&& &=E[X^2]-(E[X])^2  &&\\
\\
&&Var[X]&=\sum_x P(X=x)\ (x-\mu)^2&& (discrete)\\
\\
&& &=\int_{-\infty}^\infty f(x)\ (x-\mu)^2 dx && (continuous)\\
\\
&&Var[X]&=\sigma^2  &&where\ \sigma\ is\ known\ as\ the\ standard\ deviation\ of\ X\\
\end{alignat*}
$$

### Covariance Definition

$$
\begin{alignat*}{4}
&&Cov[X,Y]&=E[(X-\mu_x)(Y-\mu_y)] && \\
\\
&& &=E[XY]-E[X]E[Y]  &&\\
\\
&&Cov[X,Y]&=\sum_x \sum_y P(X=x,Y=y)\ (x-\mu_x)(x-\mu_y)&& (discrete)\\
\\
&& &=\int_{-\infty}^\infty \int_{-\infty}^\infty f_{xy}(x,y)\ (x-\mu_x)(y-\mu_y)\ dy\ dx && (continuous)\\
\\
&&Note &\ \ \ the\ similarities\ of\ Var[X]\ and\ Cov[X,Y]\ formulas\ and\ Cov[X,X]=Var[X] &&\\
\end{alignat*}
$$

Correlation coefficient of $X$ and $Y$, $\rho_{X,Y}$, (or sometimes just refer as correlation) is defined as   

$$
\begin{alignat*}{4}
&&\rho_{X,Y}&=\frac{Cov[X,Y]} {\sigma_x\sigma_y} && \\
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
&&Var[aX+bY]&=a^2Var[X] + b^2Var[X] && \text{only when X and Y are independent such that } Cov(X,Y)\ is\ zero\\
\\
&&Cov[aX,bY]&=abCov[X,Y] && \\
\\
&&Cov[X+a,Y+b]&=Cov[X,Y] && \\
\end{alignat*}
$$

Please note if X and Y are independent, $Cov(X,Y)$ will be zero.  However, zero covariance does not imply independency.
