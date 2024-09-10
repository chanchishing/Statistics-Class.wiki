### Convergence in Distribution

**Convergence in Distribution** focusing on the overall shape or distribution of $X_n$ as $n$ increases, rather than how close $X_n$ is to $X$ for individual outcomes.  Symbolically written as:

$$
X_n \overset{d}{\to} X
$$

Formally, $X_n$ converges in distribution to $X$ if:

$$
\lim_{n \to \infty} F_{X_n}(x) = F_X(x) \quad \text{for all points } x \text{ where } F_X \text{ is continuous}.
$$

* **Translation**: As $n$ increases, the cumulative distribution function (CDF) of $X_n$, denoted by $F_{X_n}(x)$, gets closer and closer to the CDF of $X$, denoted by $F_X(x)$, at every point where $F_X$ is continuous.

### Key Differences

**Convergence in Probability** is about getting closer to a specific value $X$ with high probability as $n$ increases. **Convergence in Distribution** is about the overall distribution of $X_n$ approaching the distribution of $X$ as $n$ increases.


1. **Focus**:
 * **Convergence in Probability**: Focuses on the probability that $X_n$ is close to $X$ for each individual outcome.
 * **Convergence in Distribution**: Focuses on the overall shape or distribution of $X_n$ becoming similar to the distribution of $X$.

2. **Outcome vs. Distribution**:
 * **Convergence in Probability**: We care about the actual values $X_n$ takes and whether they are close to $X$.
 * **Convergence in Distribution**: We care about the distribution of $X_n$ as a whole, not the specific values.

3. **Implication**:
 * **Convergence in Probability** implies Convergence in Distribution, meaning if $X_n$ converges in probability to $X$, it also converges in distribution to $X$.
 * **Convergence in Distribution** **does not** necessarily imply Convergence in Probability. The distribution of $X_n$ might match that of $X$, but $X_n$ could still be far from $X$ in individual cases.

4. **Example**:
 * **Convergence in Probability**: Imagine you’re trying to hit a bullseye $X$ with a dart $X_n$. Convergence in probability means that as you throw more darts (increase $n$), you get closer and closer to the bullseye most of the time.
 * **Convergence in Distribution**: Now, suppose you’re throwing a bunch of darts, but instead of focusing on individual throws, you look at where the darts land as a whole. If, over time, the pattern of darts on the board starts to resemble a target shape (the distribution of $X$, then you have convergence in distribution.
