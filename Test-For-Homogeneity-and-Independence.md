### Contingency Table
A contingency table is a table that displays data for one categorical variable in rows and data for another categorical variable in columns. By arranging the data in rows and columns, the relationship between the two variables can easily be detected by evaluating the table cells where the two data sets overlap. $\chi^2$-test, can then be performed based on observation in the table to determine homogeneity or independency. 

### Test For Homogeneity
Test for homogeneity is a method, based on the chi-square statistic, for testing whether two or more multinomial distributions are equal. 

The sampling scheme of test for homogeneity involves:
1. Taking two random (and therefore independent) samples with n1 and n2 fixed in advance,
2. Observing into which of the k categories the group 1 fall, and
3. Observing into which of the k categories the group 2 fall.

In general the test hypotheses of test of homogeneity is 
 
$$
\begin{alignat*} {2}
H_0 &: \text{each sample groups comes from the same distribution\quad vs }\\
H_1 &: \text{not $H_0$}
\end{alignat*}
$$


### Test For Independence
Test for Independence is also a method, based on the chi-square statistic, to test the row and column classification category is independent.  One of the primary things that distinguishes the test for independence from the test for homogeneity is the way in which the data are collected.

The sampling scheme of test for Independence involves:
1. Taking one random sample of size n, with n fixed in advance, and
2. Then "cross-classifying" each subject into one and only one of the mutually exclusive and exhaustive cell in the contingency table.

In general the test hypotheses of test of independence is 
 
$$
\begin{alignat*} {2}
H_0 &: \text{The classification of an item observed in dimension A (row in contingency table) is independent of the classification of the same item in dimension B (column in contingency table) \quad vs }\\
H_1 &: \text{not $H_0$}
\end{alignat*}
$$

### Test statistics for test for homogeneity/test for independence
Although test for homogeneity and test for independence are under different scenario, they use the same test statistics.  Suppose that $X_1,X_2,..X_n$ is the observed sample of the respective test 

The same test statistics can be used for these different tests

$$
\begin{alignat*} {2}
W&:= \sum\limits_{i=1}^{k} \frac{(O_i-E_i)^2} {E_i}\\
\\
\end{alignat*}
$$

$$
\begin{alignat*} {2}
\text{where } & \text{\quad $k$ is the total number of categories in all groups}\\
              & \text{\quad $O_i$ observed number of occurrence of the $i$ categories}\\
              & \text{\quad $E_i$ is the expected occurrence of $i$ categories}\\
\end{alignat*}
$$


It can be shown that the test statistics, $W$, approx follow the $\chi^2$ distribution when $n$ is large, with degree of freedom  $(r-1) \cdot (c-1)$ where $r$ and $c$ are no. of rows and column of the contingency table of the sample observation.  

$$
\begin{alignat*} {2}
W&:= \sum\limits_{i=1}^{k} \frac{(O_i-E_i)^2} {E_i} \overset{\text{approx}}\sim \chi^2((r-1)\cdot(c-1))\\
\end{alignat*}
$$

Note, in the case of the probability of occurrence of a category is extremely small, the number of actual observation may be too small (or even zero) if $n$ is small.  This makes the approximation of $W$ following $\chi^2$ distribution not good. The rule of thumb is, $n$ should be large enough that the expected number of observation (under $H_0$) in each category to be at least 5.

We will reject $H_0$ if the test statistics $W$ is greater than the critical value of $\chi^2((r-1)\cdot(c-1))$ with confidence level $\alpha$.  

The intuition of the rejection rule is if $W$ is large, it means $(O_i-E_i)$ is large, $O_i$ is more deviated from $E_i$, so the observed data does the sample data is deviated from $H_0$. 



