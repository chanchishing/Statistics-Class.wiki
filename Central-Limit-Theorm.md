Let be a sequence of random variables $X_1,X_2,..,X_N $from **any** distribution with mean $\mu$ an variance $\sigma^2 \lt \infty$ (finite).

Let the mean of the sequence random variable be $\overline{X_n}$

$$
\begin{alignat*}{3}
\overline{X_n}                                   & \quad=\quad \frac{1}{n}\sum\limits_{i=1}^{n}X_i &&\\
\overline{X_n}                                   & \quad\stackrel{asymp}{\sim}\quad N(\mu,\frac{\sigma^2}{n}) &&\\
\frac {\overline{X_n}-\mu} {{\sigma}/{\sqrt{n}}} & \xrightarrow[]{\quad d\quad }N(0,1) &&\text{\qquad i.e. converge to a standard normal distribution}\\
\end{alignat*}
$$