## Distribution of Minimum of Samples of Exponential Distribution

Suppose $X_1, X_2, ,,, X_n$ are iid random samples from an exponential distribution with rate $\lambda$.

By definition, the PDF and CDF of each exponential $X_i$ are

$$
\begin{alignat*}{4}
&& f(x) &= \lambda e^{-\lambda x} &&\ \ \ \ PDF\ of\ exponential \\
\\
&& F_X(x) &= P(X_ \le x) &&\ \ \ \ CDF\ of\ exponential \\
&&      &= 1 - e^{-\lambda x} && \\
\end{alignat*}
$$

Let $Y_n$ be the distribution of the minimum of the $n$ samples of $X_i$, i.e.

$$
\begin{alignat*}{4}
&& Y_n &= min(X_1,X_2,\cdots ,X_n) && \\
\end{alignat*}
$$

Therefore by definition, the CDF of $Y_n$, $F_{Y_n}(y)$ is

$$
\begin{alignat*}{4}
&& F_{Y_n}(y) &= P(Y_n \le y) &&\ \ \ \ Definition\ of\ CDF \\
&&  &= P(min(X_1,X_2,\cdots ,X_n)  \le y) &&\ \ \ \ plugin\ Y_n \\
&&  &= 1- P(min(X_1,X_2,\cdots ,X_n)  \ge y) &&\ \ \ \ complement\ of\ P(min(X_1,X_2,\cdots ,X_n) \le y)\ is\ P(min(X_1,X_2,\cdots ,X_n) \ge y) \\
&&  &= 1- P(X_1 \ge y,X_2 \ge y, \cdots ,  X_n \ge y) &&\ \ \ \ min(X_1,X_2,\cdots ,X_n)\ means\ all\ X_i \ge y  \\
&&  &= 1- P(X_1 \ge y) \cdot P(X_2 \ge y) \cdots \cdot P(X_n \ge y) &&\ \ \ \ X_i\ are\ independent \\
&&  &= 1- [P(X \ge y)]^n  &&\ \ \ \ X_i\ are\ idendical \\
&&  &= 1- [1- P(X \le y)]^n  &&\ \ \ \ complement\ of\ P(X \ge y) \\
&&  &= 1- [1- F_x(y)]^n  &&\ \ \ \ definition\ of\ F_x(x) \\
&&  &= 1- [1- (1-e^{-\lambda y}) ]^n  &&\ \ \ \ \\
&&  &= 1- [e^{-\lambda y}]^n  &&\ \ \ \ \\
&&  &= 1- e^{-(n\lambda) y}  &&\ \ \ \ Note:\ This\ is\ the\ CDF\ of\ a\ exponential\ with\ rate\ parameter\ n\lambda\\
\end{alignat*}
$$

