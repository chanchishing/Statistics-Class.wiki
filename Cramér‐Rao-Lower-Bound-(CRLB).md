Let $X_𝟣, X_2,..., X_n$  be random samples from some distribution with pdf $f(x;\theta)$
Consider estimating some $\tau (\theta))$

Suppose that $\widehat {\tau(\theta)}$ is any unbiased estimator of $\tau (\theta)$


Then the variance of the estimator cannot be smaller than the CRLB as below

$$
Var[\widehat{\tau(\theta)}] \ge \frac{[\tau^{'}(\theta)]^2} {I_n(\theta)} =CRLB
$$

$I_n(\theta)$ is called the Fisher Information which is

$$
I_n(\theta)=E[\big{(}\frac{\partial}{\partial \theta} ln \space f(\overrightarrow{x};\theta) \big{)}^2]
$$

where $f(\overrightarrow{x};\theta)$ is the joint pdf of $X_𝟣, X_2,..., X_n$, product of $n$ pdf (note the subscript $n$ in $I_n(\theta)$ to and arrow over $f(\overrightarrow{x};\theta)$ denote it is based on a list (vector) of $n$ samples.) 

$$
 f(\overrightarrow{x};\theta) = \prod\limits_{i=1}^{n} f(x_i;\theta)
$$

There are a few computation simplification properities of Fisher Information, which can make finding the CRLB easier.


* Property 1:

$$
E[\frac{\partial}{\partial \theta} ln \space f(\overrightarrow{x};\theta)]=0
$$

&nbsp;

* Property 2:

$$
I_n(\theta)=-E[\frac{\partial^2}{\partial \theta^2} ln \space f(\overrightarrow{x};\theta)]
$$

&nbsp;

* Property 3: (when $X_1,X_2,...X_n$ are iid)

$$
\begin{alignat*}{4}
&&I_n(\theta) &= n \cdot I_1(\theta) && Note\ subscript\ of\ I_1\ is\ 1\\
&& &= n \cdot E\Bigg{[}\Big{(}\frac{\partial}{\partial \theta} ln \space f(x;\theta)\Big{)}^2\Bigg{]} && \\
\end{alignat*}
$$


#### Example

#### Finding CRLB of $\hat{\lambda}$ of exponential using Fisher Information Property 2 of above

below work in progress...

$$
\begin{alignat*}{4}
&& f(x;\lambda) &= \lambda e^{-\lambda x} &&\ \ \ \ PDF\ of\ exponential \\
&& ln\ f(\overrightarrow{x};\lambda) &= ln (\prod\limits_{i=1}^{n} \lambda e^{-\lambda x_i}  ) && \\
&&  &= ln ({\lambda}^{n} e^{-\lambda n \sum\limits_{i=1}^{n} x_i}  ) && \\
&&  &= ln ({\lambda}^{n}) + ln ( e^{-\lambda n \sum\limits_{i=1}^{n} x_i}  ) && \\
&&  &= n\ ln (\lambda) + {-\lambda n \sum\limits_{i=1}^{n} x_i} && \\
&& \frac{\partial}{\partial \lambda}\ ln\ (f(\overrightarrow{x};\lambda)) &= \frac{\partial}{\partial \lambda} (n\ ln (\lambda) -\lambda n \sum\limits_{i=1}^{n} x_i) && \ \ \ \ take\ 1st\ derivative\ of\ ln(f(\overrightarrow{x;\lambda})) \ w.r.t.\ \lambda\\
&&  &= \frac{n} {\lambda} - n \sum\limits_{i=1}^{n} x_i && \\
&& \frac{\partial^2} {\partial \lambda^2}\ ln(f(\overrightarrow{x};\lambda)) &= - \frac{n}{\lambda^2} && \ \ \ \ take\ 2nd\ derivative\ of\ ln(f(\overrightarrow{x};\lambda))\ w.r.t.\ \lambda\\
\\
&& I_n(\lambda) &=-E[\frac{\partial^2}{\partial \lambda^2} ln \space f(\overrightarrow{x};\lambda)] && \ \ \ \ 2nd\ property\ of\ CRLB\ of\ the\ above\\
&& &=-E[-\frac{n}{\lambda^2} ] && \\
&& &= \frac{n}{\lambda^2}  &&\ \ \ \ There\ is\ no\ X_i\ in\ the\ expectation,\ n\ and\ \lambda\ are\ constant\\
\\
&& The\ \lambda\ CRLB\ of\ an\ exponential\ &= \frac{[\tau^{'}(\lambda)]^2} {I_n(\lambda)}&& \\
&&  &= \cfrac {\ 1\ } {\ \cfrac{n}{\lambda^2}\ } &&\ \ \ \ \because \tau(\lambda) =(\lambda),\ \therefore [\tau^{'}(\lambda)]^2=1 \\
&&  &= \cfrac{\lambda^2}{n}  &&  \\
\end{alignat*}
$$

#### Finding CRLB of $\hat{\lambda}$ of exponential using Fisher Information Property 3 of above

$$
\begin{alignat*}{4}
&& f(x;\lambda) &= \lambda e^{-\lambda x} &&\ \ \ \ PDF\ of\ exponential \\
&& ln\ f(x;\lambda) &= ln (\lambda e^{-\lambda x}  ) && \\
&& &= ln (\lambda) + ln( e^{-\lambda x}  ) && \\
&& &= ln (\lambda) + {-\lambda x} && \\
&& \frac {\partial} {\partial \lambda} ln\ f(x;\lambda) &= \frac {\partial} {\partial \lambda} (ln (\lambda) + {-\lambda x}) && \\
&&  &= \frac {1} {\lambda} - x && \\
&& \Big{(} \frac {\partial} {\partial \lambda} ln\ f(x;\lambda)\Big{)}^2 &= (\frac {1} {\lambda} - x)^2 && \\
&&  &= \frac {1} {\lambda^2} -2x\frac {1} {\lambda} + x^2 && \\
&& E\Big{[}\Big{(} \frac {\partial} {\partial \lambda} ln\ f(x;\lambda)\Big{)}^2\Big{]} &= E\Big{[}\frac {1} {\lambda^2} -2x\frac {1} {\lambda} + x^2\Big{]}  && \\
&&  &= E[\frac {1} {\lambda^2}] -E[2x\frac {1} {\lambda}] + E[x^2]  && \\
&&  &= \frac {1} {\lambda^2} -\frac{2} {\lambda} E[x] + E[x^2]  && \ \ \ \ \lambda\ is\ a\ constant\ parameter\ of exponential\\
&&  &= \frac {1} {\lambda^2} -\frac{2} {\lambda} \cdot \frac{1} {\lambda}  + E[x^2]  && \ \ \ \ E[X]\ of\ an\ exponential\ is\ \frac{1} {\lambda}\ and\ x\ is\ a\ sample\ of\ X\\
&&  &= \frac {1} {\lambda^2} -\frac{2} {\lambda^2} + \frac{2} {\lambda^2}  && \ \ \ \ \because Var[X]=E[X^2]-(E[X])^2\\
&&  &                                                                      && \ \ \ \ \ \ E[X^2]=Var[X]+ (E[X])^2\ ;Note\ E[X]\ and\ Var[X]\ of\ exponential\ are\ \frac{1} {\lambda^2},\ \frac{1} {\lambda} respectively\\\
&&  &                                                                      && \ \ \ \ \therefore E[x^2]=\frac{1}{\lambda^2} + {(\frac{1}{\lambda})}^2 \\
&&  &\frac{1}{\lambda^2}                                                                      && \\
\\
&& I_n(\lambda) &=-E[\frac{\partial^2}{\partial \lambda^2} ln \space f(\overrightarrow{x};\lambda)] && \ \ \ \ 2nd\ property\ of\ CRLB\ of\ the\ above\\
&& &=-E[-\frac{n}{\lambda^2} ] && \\
&& &= \frac{n}{\lambda^2}  &&\ \ \ \ There\ is\ no\ X_i\ in\ the\ expectation,\ n\ and\ \lambda\ are\ constant\\
\\
&& The\ \lambda\ CRLB\ of\ an\ exponential\ &= \frac{[\tau^{'}(\lambda)]^2} {I_n(\lambda)}&& \\
&&  &= \cfrac {\ 1\ } {\ \cfrac{n}{\lambda^2}\ } &&\ \ \ \ \because \tau(\lambda) =(\lambda),\ \therefore [\tau^{'}(\lambda)]^2=1 \\
&&  &= \cfrac{\lambda^2}{n}  &&  \\
\end{alignat*}
$$