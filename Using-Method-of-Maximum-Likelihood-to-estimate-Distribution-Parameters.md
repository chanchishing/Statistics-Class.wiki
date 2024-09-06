## Idea of Method of Maximum Likelihood (MLE)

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

Note the maxima position of a function does not change after taking log on the function or multiply it by a constant.  A trick to find the maxima of $L(\theta)$, is take the derivative of the logged $L(\theta)$ function then find the maxima of the logged function.  It is often easier to take derivative of a logged function for function with product terms and involving exponents, which is often the case of Likelihood functions.

The logged likelihood function is often denoted by $\ell(\theta)$

$$
\ell(\theta)= ln (L(\theta))
$$ 

The estimated $\theta$, denoted $\hat\theta$ can be found by solving $\theta$ of the below

$$
\frac {\partial}{\partial \theta} ln(L(\theta))=0
$$

## MLE Properties

### Invariance property of MLE

It can be shown that MLE estimators are invariant under transformations.  That means a function $g$ apply on the MLE estimator of $\hat{\theta}_{MLE}$ is a MLE estimator of $g$ apply on $\theta$.

$$
\begin{alignat*}{4}
&& \widehat{g(\theta)}&= g(\widehat{\theta}_{MLE})  && \\
\end{alignat*}
$$

### Additional MLE properties when certain “regularity conditions” such as those needed for the CRLB are meet

* $\widehat{\theta_n}$ exists and unique

* $\widehat{\theta_n}$ is **_consistent_**, which means $\widehat{\theta_n}$ converge in probability to $\theta$

$$
\widehat{\theta_n} \overset{P}{\to} \theta
$$

* $\widehat{\theta_n}$ is is an **asymptotically unbiased estimator** of $\theta$

$$
\lim_{n \to \infty} E[\widehat{\theta_n}] = \theta
$$

* $\widehat{\theta_n}$ is **asymptotically efficient**

$$
\lim_{n \to \infty} \frac {CRLB_\theta} {Var[\widehat{\theta_n}]} = 1
$$

* $\widehat{\theta_n}$ is **normal distributed** with mean $\theta$ and variance equal to the CRLB for estimators of $\theta$

$$
\widehat{\theta_n} \sim N(\theta,CRLB_{\theta})
$$

