### Generalized Likelihood Ratio Test (GLR) Definition

When the UMP does not exists or unable to find solution of UMP, we can try ot make use of Generalized Likelihood Ratio (GLR) Test and Wilk's Theorem to find a approximate solution of the GLR test.

The GLR is based on finding the maxima of the Likelihood function $L(\theta)$ (or log likelihood function $\ell(\theta)$ for mathematical simplicity in solving for finding the maxima) of [Maximum Likelihood Estimation (MLE)](https://github.com/chanchishing/Statistics-Class/wiki/Using-Method-of-Maximum-Likelihood-to-estimate-Distribution-Parameters).

For a test set-up of $n$ samples of $X_1,X_2,..,X_n$ iid samples from a distribution with pdf $f(x;\theta)$ and $\Theta$ is the parameter space of the parameter $\theta$.

$$
H_0: \theta \in \Theta_0 \text{ vs&nbsp;&nbsp;} H_1: \theta \in \Theta - \Theta_0
$$


Let $\hat{\theta}$ be the maximum likelihood estimates for $\theta \in \Theta $.

Let $\hat{\theta}_0$ be the **_restricted estimates_**, meaning $\hat{\theta}_0$ gives the maximum value of $L(\theta)$ assuming $H_0$ is true (i.e. $\hat{\theta}_0 \in \Theta_0$)

The Generalized Likelihood Ration (GLR), denoted as $\lambda(\vec{X})$ is

$$
\lambda(\vec{X}) = \frac {L(\hat{\theta}_0)} {L(\hat{\theta})}
$$



