Idea of Method of Maximum Likelihood (MLE)

Given “sample data” $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$ , a random sample (iid) from a distribution with unknown parameter $\theta$, we want to find the value of $\theta$ in the distribution parameter space that maximizes our “probability” of observing that observed "sample data". (The value of $\theta$, which is our result of MLE estimation,that maximise the chance of getting the observed data.)

* If $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$ are discrete distribution, we can look at $𝖯(𝖷_𝟣 = 𝗑_𝟣,𝖷_𝟤 = 𝗑_𝟤,...,𝖷_𝗇 = 𝗑_𝗇)$ as a function of $\theta$, and find the $\theta$ that maximizes it.  This is the joint PMF for $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$

* For samples $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$ from continuous distribution, it analogue to estimate $\theta$ by maximizing the joint PDF of the observed samples with respect to $\theta$

Lets denote the PMF/PDF, with common parameter $\theta$ of the distribution, for any one of $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$ is denoted by $f(x;\theta)$

The joint PMF/PDF for all $n$ samples is (by Product Rule due to the samples are iid)

$$
f(x_𝟣, x_𝟤, ..., x_𝗇;\theta) = \prod f(X_i;\theta)
$$