### Convergence in Probability

A sequence of random variables $X_n$ is said to be converge in probability to a random variable $X$, written as

$$
X_n \overset{P}{\to} X
$$

If the below is satisfied for any $\epsilon > 0 $

$$
\lim_{n \to \infty} P(|X_n - X| > \epsilon) = 0
$$

The above limit expression can be interpret as :

1. **Random Variables**: We have a sequence of random variables $X_n$ that’s cozy up to another random variable $X$ as $n$ (no. of trails/samples) approaches toward infinity.

2. **The Epsilon ($\epsilon$)**: $|X_n - X| > \epsilon$ measures how far $X_n$ is from $X$, think $\epsilon$ as a tiny ruler. If this inequality is true, it means $X_n$ and $X$ are $\epsilon$ units or more apart.

3. **Probability of Being Far**: $P(|X_n - X| > \epsilon)$ gives the the probability that $X_n$ is further than $\epsilon$ away from $X$. In other words, it’s the chance that $X_n$ and $X$ aren't close to each other.

4. **As $n$ Grows...**: The limit $lim_{n \to \infty}$ is to look at what happens as $n$ grows super large—like, infinity and beyond!

5. **Convergence in Probability**: The whole expression, $\lim_{n \to \infty} P(|X_n - X| > \epsilon) = 0$, means that as $n$ gets bigger, the probability that $X_n$ is far from $X$ (by more than $\epsilon$ shrinks down to zero. i.e. $X_n$ is getting closer and closer to $X$ with increasing probability as $n$ increases. It’s like they’re very close.

This expression means that the sequence of random variables $X_n$ converges in probability to the random variable $X$ as $n$ approaches infinity. In other words, as $n$ increases, $X_n$ gets closer and closer to $X$ with high probability.

<br><br>

### Weak Law of Large Numbers

1. **Weak Law of Large Numbers (WLLN)**:
* The WLLN tells us that as we take larger and larger samples, the sample average (mean) of those random variables will converge in probability to the true expected value (mean) of the underlying distribution.
* Mathematically, if $\{X_1, X_2, \dots, X_n\}$ are independent and identically distributed (i.i.d.) random variables with expected value $\mu = \mathbb{E}[X_i]$, then:

$$
\lim_{n \to \infty} P\left(\left|\frac{1}{n}\sum_{i=1}^{n} X_i - \mu \right| > \epsilon\right) = 0 \quad \text{for any } \epsilon > 0.
$$

* In simpler terms, as you collect more and more data (larger $n$), the probability that your sample average $\frac{1}{n} \sum_{i=1}^{n} X_i$ is far from the true mean $\mu$ (by more than $\epsilon$) goes to zero. This means the sample average becomes a very reliable estimate of the true mean as $n$ increases.

2. **Connecting to Convergence in Probability**:
* The WLLN is actually a specific case of convergence in probability!
* If we let $\overline{X_n} = \frac{1}{n}\sum_{i=1}^{n} X_i$, then the WLLN says:

$$
    \lim_{n \to \infty} P(|\overline{X_n} - \mu| > \epsilon) = 0 \quad \text{for any } \epsilon > 0.
$$

* This is exactly the definition of convergence in probability, where $\overline{X_n}$ (the sample mean) converges in probability to $\mu$ (the true mean).

* The WLLN guarantees that with a large enough sample size, the average of sample will be close to the true average with high probability.





<br><br>
*** below work in progress ***

### Convergence in Distribution

**Convergence in Distribution** focusing on the overall shape or distribution of $X_n$ as $n$ increases, rather than how close $X_n$ is to $X$ for individual outcomes.

Formally, $X_n$ converges in distribution to $X$ if:

$$
\lim_{n \to \infty} F_{X_n}(x) = F_X(x) \quad \text{for all points } x \text{ where } F_X \text{ is continuous}.
$$

* **Translation**: As \( n \) increases, the cumulative distribution function (CDF) of \( X_n \), denoted by \( F_{X_n}(x) \), gets closer and closer to the CDF of \( X \), denoted by \( F_X(x) \), at every point where \( F_X \) is continuous.

### Key Differences

1. **Focus**:
   - **Convergence in Probability**: Focuses on the probability that \( X_n \) is close to \( X \) for each individual outcome.
   - **Convergence in Distribution**: Focuses on the overall shape or distribution of \( X_n \) becoming similar to the distribution of \( X \).

2. **Outcome vs. Distribution**:
   - **Convergence in Probability**: We care about the actual values \( X_n \) takes and whether they are close to \( X \).
   - **Convergence in Distribution**: We care about the distribution of \( X_n \) as a whole, not the specific values.

3. **Implication**:
   - **Convergence in Probability** implies Convergence in Distribution, meaning if \( X_n \) converges in probability to \( X \), it also converges in distribution to \( X \).
   - **Convergence in Distribution** **does not** necessarily imply Convergence in Probability. The distribution of \( X_n \) might match that of \( X \), but \( X_n \) could still be far from \( X \) in individual cases.

4. **Example**:
   - **Convergence in Probability**: Imagine you’re trying to hit a bullseye \( X \) with a dart \( X_n \). Convergence in probability means that as you throw more darts (increase \( n \)), you get closer and closer to the bullseye most of the time.
   - **Convergence in Distribution**: Now, suppose you’re throwing a bunch of darts, but instead of focusing on individual throws, you look at where the darts land as a whole. If, over time, the pattern of darts on the board starts to resemble a target shape (the distribution of \( X \)), then you have convergence in distribution.

### Final Answer

**Convergence in Probability** is about getting closer to a specific value \( X \) with high probability as \( n \) increases. **Convergence in Distribution** is about the overall distribution of \( X_n \) approaching the distribution of \( X \) as \( n \) increases.

### Key Concept
- **Convergence in Probability**: Focuses on individual outcomes getting close to a target with high probability.
- **Convergence in Distribution**: Focuses on the distribution of outcomes becoming similar to a target distribution.

### Related Concepts and Examples
1. **Example**: Show how a sequence of normally distributed random variables \( X_n \) with changing variance might converge in distribution but not in probability.
2. **Slutsky’s Theorem**: How does this theorem bridge the gap between convergence in distribution and convergence in probability?
3. **Law of Large Numbers**: What type of convergence does the Law of Large Numbers guarantee?
4. **Central Limit Theorem (CLT)**: How does the CLT use convergence in distribution?
5. **Almost Sure Convergence**: How does this stronger form of convergence relate to the other two?

💡 **Tip**: Think of convergence in probability as zooming in on each individual attempt (like hitting a bullseye), while convergence in distribution is about stepping back and looking at the overall pattern (like where all your darts land).

Need more clarity or ready to tackle another topic? I’m here for all your mathematical adventures! 😄