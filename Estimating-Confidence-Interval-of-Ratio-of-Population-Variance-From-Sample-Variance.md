Recall F-Distribution with degree of freedom $n_1$ and $n_2$ is defined as ratio of two independent $\chi^2$ Distribution with degress of freedom $n_1$ and $n_2$ respectively

$$
F(n_1,n_2)=\cfrac{\cfrac{\chi^2(n_1)} {n_1}}{\cfrac{\chi^2(n_2)} {n_2}}
$$

Therefore, the F-Distribution with degree of freedom $n_1-1$ and $n_2-1$ is

$$
F(n_1-1,n_2-1)={\cfrac{\chi^2(n_1-1)} {(n_1-1)}} \big{/} {\cfrac{\chi^2(n_2-1)} {(n_2-2)}}
$$

Also recall the ratio of sample variance $S^2$ and population variance $\sigma^2$ of a Normal distribution is a $\chi^2 distribution with degree of freedom of the sample size $n-1$

$$
\cfrac{(n-1)S^2} {\sigma^2} \sim \chi^2(n-1)
$$

Plug that into $F(n_1-1,n_2-1)$

$$
F(n_1-1,n_2-1)={\cfrac{{(n_1-1)S_1^2} / {\sigma_1^2}} {(n_1-1)}} \big{/} {\cfrac{{(n_2-1)S_2^2} / {\sigma_2^2}} {(n_2-2)}}
$$

Simplify the above big fraction, we have

$$
F(n_1-1,n_2-1)= \cfrac {\sigma_2^2} {\sigma_1^2} \cdot \cfrac{S_1^2} {S_2^2}
$$

