Idea of Method of Maximum Likelihood (MLE)

Given “sample data” $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$ , a random sample (iid) from a distribution with unknown parameter $\theta$, we want to find the value of $\theta$ in the distribution parameter space that maximizes our “probability” of observing that observed "sample data". (The value of $\theta$, which is our result of MLE estimation,that maximise the chance of getting the observed data.)

* If $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$ are discrete distribution, we can look at $𝖯(𝖷_𝟣 = 𝗑_𝟣,𝖷_𝟤 = 𝗑_𝟤,...,𝖷_𝗇 = 𝗑_𝗇)$ as a function of $\theta$, and find the $\theta$ that maximizes it.  This is the joint PMF for $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$

* For samples $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$ from continuous distribution, it analogue to estimate $\theta$ by maximizing the joint PDF of the observed samples with respect to $\theta$

&nbsp;

---
Lets denote the PMF/PDF with the distribution parameter $\theta$ that we want to estimate as $f(x;\theta)$, for any one of the $𝖷_𝟣, 𝖷_𝟤, ..., 𝖷_𝗇$ samples

The joint PMF/PDF for all $n$ samples is (by Product Rule due to the samples are iid)

$$
f(x_𝟣, x_𝟤, ..., x_𝗇;\theta) = \prod\limits_{i=1}^{n} f(x_i;\theta)
$$

Take a closer look of the above equation, the sample data (the x’s) are fixed.  As the x’s are fixed, we can view the joint PMF/PDF is a function of $\theta$; And it is called the Likelihood Function $L(\theta)$.  To estimate $\theta$, we want to find a $\theta$ that maximise the value of $L(\theta)$.

To find the $\theta$ that gives the maximum value of of $L(\theta)$, we can take the (partial) derivative of $L(\theta)$ with respect to $\theta$ and set it to zero then solve for $\theta$. (Note, a simplification is made here, it is not always true that a derivative of 0 is a function maxima, other check shall be make to verify the estimated $\theta$ give the maxima.

There is a trick to
