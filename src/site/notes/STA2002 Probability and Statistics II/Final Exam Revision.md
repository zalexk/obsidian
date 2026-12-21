---
{"dg-publish":true,"permalink":"/sta-2002-probability-and-statistics-ii/final-exam-revision/","created":"2026-12-20T18:13:26.949+08:00","updated":"2026-12-21T11:58:25.884+08:00","dg-note-properties":{}}
---


## Introduction and Preliminary
$$
\begin{aligned}
\mathbb E(X) &= \sum x f(x) \quad or \quad \int x f_{X}(x)dx \\
Var(X) &= \mathbb E(X^2) - [\mathbb E(X)]^2 = \mathbb E[(X - \mathbb E(X) )^2] \\
Var(X + Y) &= Var (X) + Var(Y) + 2\underbrace{Cov(X,Y)}_{\mathbb E\{[X - \mathbb E(X)][Y-\mathbb E(Y)] \}} \\
\text{If $X$ and $Y$ are independent, } Var (X+ Y) &= Var (X) + Var(Y) \\
Var\left( \sum X_{i} \right) &= \sum Var(X_{i})
\end{aligned}
$$

| Distribution                                                                                                               | PMF                                                                                                                               | MGF                                                                                           | Notations                                                                                                    | Mean &<br />Variance                                                               | Explanation                                                    |
| -------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Binomial Distribution<br />$X \sim B(n,p)$<br />                                                                           | $C^n_x p^x (1-p)^{n-x}$                                                                                                           | $[(1-p)+pe^t]^n$                                                                              | $n$ : No. of trials<br />$x$ : No. of success<br />$p$ : Prob. of success                                    | $\begin{aligned} E(X) &= np\\ Var(X) &= np(1-p) \end{aligned}$<br />               | With replacement (independent event)                           |
| Poisson Distribution<br />$X \sim \text{Poisson}(\lambda)$<br /><br />$B(n, p) \approx \text{Poisson}(\lambda = np)$<br /> | $\frac{\lambda^x e^{-\lambda}}{x!}$                                                                                               | $e^{\lambda (e^t -1)}$                                                                        | $\lambda$ : No. of occurrence in interval<br />$t$ : Length of interval<br />$x$ : Desired no. of occurrence | $\begin{aligned} E(X) &= \lambda\\ Var(X) &= \lambda \end{aligned}$                | 在一個固定的間隔內，某個事件發生次數的概率                                          |
| Geometric Distribution<br />$X \sim \text{Geom}(p)$<br />                                                                  | $(1-p)^{x-1}p$                                                                                                                    | $\frac{pe^t}{1-(1-p)e^t}$                                                                     | $p$ : Prob. of success<br />$x$ : No. of trial required for success                                          | $\begin{aligned} E(X) &= \frac{1}{p}\\ Var(X) &= \frac{1-p}{p^2} \end{aligned}$    | 計算獲得第一次成功所需的總試驗次數<br />(Memoryless Property : 過去的試驗結果不影響未來的試驗) |
| Negative Binomial Distribution<br />$X \sim NB(r,p)$                                                                       | $C^{x-1}_{r-1} p^r (1-p)^{x-r}$                                                                                                   | $\left[  \frac{pe^t}{1-(1-p)e^t} \right]^r$                                                   | $r$ : No. of success<br />$p$ : Prob. of success<br />$x$ : No. of trials required                           | $\begin{aligned} E(X) &= \frac{r}{p}\\ Var(X) &= \frac{r(1-p)}{p^2} \end{aligned}$ | 計算獲得 $r$ 次成功所需的總試驗次數 $X$                                       |
| Distribution                                                                                                               | PDF                                                                                                                               | MGF                                                                                           | Mean &<br />Variance                                                                                         |                                                                                    |                                                                |
| Uniform Distribution<br />$X \sim U(a,b)$                                                                                  | $f(x) =  \frac{1}{b-a},	\quad  a\le x \le b$                                                                                      | $M(t) 	=  \begin{cases} \frac{e^{tb} - e^{ta}}{t(b-a)} \quad &t \ne 0\\ 1 & t= 0 \end{cases}$ | $\begin{aligned} E(X)	&= \frac{a+b}{2} \\ Var(X)	&= \frac{(b-a)^2}{12} \end{aligned}$                        |                                                                                    |                                                                |
| Exponential Distribution<br />$X \sim \text{Exp}(\theta)$                                                                  | $f(x) = \frac{1}{\theta} e^{-\frac{x}{\theta}}, \quad 0 \le x < \infty$                                                           | $M(t)= \frac{1}{1-\theta t}, \quad t <\frac{1}{\theta}$                                       | $\begin{aligned} E(X) &= \theta\\ Var(X) &= \theta^2 \end{aligned}$                                          |                                                                                    |                                                                |
| Gamma Distribution<br />$X \sim \text{Gamma}(\alpha, \theta)$                                                              | $f(x) = \frac{x^{\alpha-1}e^{-\frac{x}{\theta}}} 	{\theta^\alpha (\alpha -1)!}\ , \quad x \ge 0$                                  | $M(t) = \frac{1}{(1-\theta t)^\alpha}, \quad t < \frac{1}{\theta}$                            | $\begin{aligned} E(X) &= \alpha \theta\\ Var(X) &= \alpha \theta^2 \end{aligned}$                            |                                                                                    |                                                                |
| Chi-squared Distribution<br />$X \sim \chi^2(r)$                                                                           | $f(x) = \frac{ 		x^{\frac{r}{2}-1} 		e^{-\frac{x}{2}} 	} 	{ 		\Gamma \left(\frac{r}{2} \right) 		2^\frac{r}{2} 	} , \quad x\ge 0$ | $M(t) = \frac{1}{(1-2t)^\frac{r}{2}} \ , \quad t < \frac{1}{2}$                               | $\begin{aligned} E(X) &= r\\ Var(X) &= 2r \end{aligned}$                                                     |                                                                                    |                                                                |
| Normal Distribution<br />$X \sim N(\mu, \sigma^2)$                                                                         | $f(x) 	= \frac{1} 	{\sigma \sqrt{2 \pi}}\exp\left[ -\frac{(x-\mu)^2}{2 \sigma ^2} \right]  ,  	\quad -\infty < x < \infty$        | $M(t) = \exp \left[ \mu t + \frac{\sigma^2 t^2}{2} \right]$                                   | $\begin{aligned} E(X)	&= \mu\\ Var(X) 	&= \sigma^2 \end{aligned}$                                            |                                                                                    |                                                                |
- Gamma distribution
	- Gamma function
$$
\begin{align*}
\Gamma (t) &= \begin{cases}
1 \quad &t=1\\
(t-1)! &t\in \mathbb Z^+
\end{cases}
\end{align*}
$$
	- Connection to exponential distribution $X \sim \text{Exp}(\theta) \iff X \sim \text{Gamma} (1,\theta)$
	- Summation
$$
\begin{aligned}
X_{1} &\sim \text{Gamma} (\alpha_1,\theta) \\
X_{2} &\sim \text{Gamma} (\alpha_{2},\theta) \\
\Rightarrow X_{1} + X_2 &\sim \text{Gamma} (\alpha_{1} + \alpha_{2},\theta)
\end{aligned}
$$
- Normal distribution
$$
\begin{aligned}
Z = \frac{X - \mu}{\sigma} &\sim N(0,1) \\
Z^2 = \frac{(X-\mu)^2}{\sigma^2} &\sim \chi^2(1)
\end{aligned}
$$
### MGF
$$
\begin{aligned}
M_{X}(t) &= \mathbb E (e^{tX}) \\
\mathbb E(X) &= M'_{X}(0) \\
Var(X) &= M''_{X}(0) - [M'_{X}(0)]^2
\end{aligned}
$$
### Student $t$-distribution
$$
T:= \frac{Z}{\sqrt{\frac{U}{r}}}
$$
- $Z \sim N(0,1)$
- $U\sim \chi^2(r)$

> [!note]
> - $r$ 越大，关于波动的信息越多，估计越准，$t$ 分布就越接近正态分布
> - $t$ 分布 = "总体标准差 $\sigma$ 不知道，只好用样本标准差 $s$ 顶替"时，标准化之后得到的分布

### F-distribution
$$
F:= \frac{\frac{U}{r_{1}} }{\frac{V}{r_{2}}}
$$
- $U\sim \chi^2(r_1)$
- $V\sim \chi^2 (r_2)$
- $U,V$ are independent


### Central Limit Theorem
$$
W=\frac{\bar{X} - \mu}{\frac{\sigma}{\sqrt{n}}} \sim N(0,1)
$$
For approximating discrete distribution by normal distribution
1. Change $>/<$ to $\ge / \le$
2. Lower value $−0.5$ and Upper value $+0.5$
### Student Theorem
$$
\begin{align*}
\bar{X} &= \frac{1}{n} \sum^n_{i=1}X_i\\
\bar X &\sim N\left( \mu, \frac{\sigma^2}{n} \right) \\
S^2 &= \frac{1}{n-1} \sum^n_{i=1} \left(X_i-\bar{X}\right)^2 \\
\\
\frac{(n-1)S^2}{\sigma^2} &\sim \chi^2(n-1) \\
\frac{\bar X - \mu}{\frac{S}{\sqrt{n}}} &\sim t(n-1)
\end{align*}
$$

## Parameter Estimation
### MoM
$$
\begin{cases}
\dfrac1n\sum_{i=1}^n x_i = E_{\theta}(X) \\[6pt]
\dfrac1n\sum_{i=1}^n x_i^2 = E_{\theta}(X^2) \\
\vdots \\
\dfrac1n\sum_{i=1}^n x_i^k = E_{\theta}(X^k)
\end{cases}
$$
#### Example
> Let $X$ be a discrete random variable with the following probability mass function
> $\Pr(X = x; \theta) = \begin{cases} \theta^2 & x = 1 \\ 2\theta(1-\theta) & x = 2 \\ (1-\theta)^2 & x = 3 \end{cases}$
> where $0 < \theta < 1$. If $X_1, \dots, X_n$ are $n$ i.i.d. observations on $X$, derive a method of moment estimator for $\theta$


$$
\begin{aligned}
\mathbb E(x) &= \sum^3_{n=1} x P(x) \\
&= \theta^2 + 2[2\theta(1-\theta)] + 3(1-\theta)^2 \\
&= 3-2\theta \\
\frac{1}{n}\sum_{i=1}^n x_{i} &= 3-2\theta\\
\bar x &= 3-2\theta \\
\hat \theta &= -\frac{\bar x - 3}{2} \\
&= \frac{3-\bar x}{2}
\end{aligned}
$$

### Unbiased Estimator
$$
\hat\theta \text{ is unbiased for } \theta \iff \mathbb{E}(\hat\theta)=\theta
$$
#### Example
> Suppose $\mathbb{E}(X) = \mu$ and $Var(X) = \sigma^2$, and $X_1$, $X_2$, and $X_3$ are three i.i.d. observations on $X$.
> Show that $\frac{1}{6}(X_1 - X_2)^2 + \frac{1}{6}(X_2 - X_3)^2 + \frac{1}{6}(X_3 - X_1)^2$ is an unbiased estimator of $\sigma^2$.

**Goal:** Prove $\mathbb E[\frac{1}{6}(X_1 - X_2)^2 + \frac{1}{6}(X_2 - X_3)^2 + \frac{1}{6}(X_3 - X_1)^2] = \sigma^2$

$$
\begin{aligned}
\mathbb E\left[\frac{1}{6}(X_1 - X_2)^2 + \frac{1}{6}(X_2 - X_3)^2 + \frac{1}{6}(X_3 - X_1)^2 \right] &= \frac{1}{6}\mathbb E[(X_{1} - X_{2})^2] + \frac{1}{6}\mathbb E[(X_{2} - X_{3})^2] + \frac{1}{6}\mathbb E[(X_{3} - X_{1})^2]
\end{aligned}
$$
我们要算 $E(X_{i} - X_{j})^2$ 的值
$$
\begin{aligned}
Var(X) &= \mathbb E(X^2)  - [\mathbb E(X)]^2 \\
Var(X_{i} - X_{j}) &=  \mathbb E[(X_{i} - X_{j})^2]  - [\mathbb E(X_{i} - X_{j})]^2 \\
\mathbb E(X_{i} - X_{j}) &= \mu - \mu , \quad i\ne j \\
&= 0 \\
Var(X_{i} - X_{j}) &= Var(X_{i}) + (-1)^2 Var(X_{j}) + \underbrace{Cov(X_{i}, X_{j})}_{\text{indepdendent} \to 0} \\
&= \sigma^2 + \sigma^2 \\
&= 2\sigma^2 \\
[\mathbb E(X_{i} - X_{j})^2] &= Var(X_{i} - X_{j}) + [\mathbb E(X_{i} - X_{j})]^2 \\
&= 2\sigma^2 \\
 \\
\frac{1}{6}\mathbb E[(X_{1} - X_{2})^2] + \frac{1}{6}\mathbb E[(X_{2} - X_{3})^2] + \frac{1}{6}\mathbb E[(X_{3} - X_{1})^2] &= \frac{1}{6}2\sigma^2 + \frac{1}{6}2\sigma^2 + \frac{1}{6}2\sigma^2 \\
&= \sigma^2
\end{aligned}
$$
Hence, it is unbiased.
## Confidence Interval
### Confidence Interval for Mean $\mu$

| Fixed                                               | Change                                                                        | Width                                               |
| --------------------------------------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------- |
| $\alpha, \sigma$                                    | $n\uparrow$                                                                   | $\downarrow$                                        |
| $\sigma, n$                                         | $\alpha \downarrow$                                                           | $\uparrow$                                          |
| $\alpha, n$                                         | $\sigma \uparrow$                                                             | $\uparrow$                                          |
| Distribution of $X_i$                               | Distribution                                                                  | Two-sided $1-\alpha$ CI                             |
| $N(\mu, \sigma^2)$, $\sigma^2$ known                | $\dfrac{\bar{X} - \mu}{\sigma/\sqrt{n}} \sim N(0,1)$                          | $\bar{x} \pm z_{\alpha/2} \dfrac{\sigma}{\sqrt{n}}$ |
| Any distribution with large $n$, $\sigma^2$ known   | $\dfrac{\bar{X} - \mu}{\sigma/\sqrt{n}} \overset{\text{approx}}{\sim} N(0,1)$ | $\bar{x} \pm z_{\alpha/2} \dfrac{\sigma}{\sqrt{n}}$ |
| $N(\mu, \sigma^2)$, $\sigma^2$ unknown              | $\dfrac{\bar{X} - \mu}{S/\sqrt{n}} \sim t(n-1)$                               | $\bar{x} \pm t_{\alpha/2}(n-1) \dfrac{s}{\sqrt{n}}$ |
| Any distribution with large $n$, $\sigma^2$ unknown | $\dfrac{\bar{X} - \mu}{S/\sqrt{n}} \overset{\text{approx}}{\sim} t(n-1)$      | $\bar{x} \pm t_{\alpha/2}(n-1) \dfrac{s}{\sqrt{n}}$ |
For Normal distribution and $\sigma^2$ known,
- CI is centred at $\bar x$
- **Width:** $2 z_{\frac{\alpha}{2}} \frac{\sigma}{\sqrt{n}}$
#### One-sided Confidence Interval
$$
\begin{aligned}
\left[ \bar{x} - z_{\alpha} \dfrac{\sigma}{\sqrt{n}}, \infty \right) \quad or \quad \left(-\infty,  \bar{x} + z_{\alpha} \dfrac{\sigma}{\sqrt{n}} \right]
\end{aligned}
$$
### Confidence Intervals for Difference in Two Means

| Distribution of $X_i, Y_i$                                     | $t$-interval         | Two-sided $1-\alpha$ CI                                                                    |
| -------------------------------------------------------------- | -------------------- | ------------------------------------------------------------------------------------------ |
| $\sigma^2_X = \sigma^2_Y = \sigma^2$ but $\sigma^2$ is unknown | Pooled $t$-interval  | $\bar X - \bar Y \pm t_{\frac{\alpha}{2}}(n+m-2)S_{p}\sqrt{\frac{1}{n} + \frac{1}{m}}$     |
| $\sigma_X^2 \ne \sigma^2_Y$ & both unknown                     | Welch's $t$-interval | $\bar X - \bar Y \pm t_{\frac{\alpha}{2}}(r) \sqrt{\frac{S^2_{X}}{n} + \frac{S^2_{Y}}{m}}$ |
| $\sigma_X^2$ and $\sigma_Y^2$ are unknown                      | Paired $t$-interval  | $\bar D \pm t_{\frac{\alpha}{2}} (n-1) \frac{S_{D}}{\sqrt{n}}$                             |
- **Pooled $t$-interval:** $S_p^2$ is pooled estimator of $\sigma^2$, which is unbiased estimator of $\sigma^2$
$$
S^2_{p} = \frac{(n-1)S^2_{X} + (m-1)S^2_{Y}}{n+m-2} = \frac{\sum_{i=1}^n (X_{i} - \bar X)^2 + \sum^m_{i=1}(Y_{i} - \bar Y)^2}{n+m-2}
$$
- **Welch's $t$-interval:**
$$
r=\left\lfloor\frac{\left(\dfrac{S_X^2}{n}+\dfrac{S_Y^2}{m}\right)^2}{\dfrac{1}{n-1}\left(\dfrac{S_X^2}{n}\right)^2+\dfrac{1}{m-1}\left(\dfrac{S_Y^2}{m}\right)^2}\right\rfloor
$$
- **Paired $t$-interval:**
$$
\begin{align}
\bar D &= \frac{1}{n}\sum^n_{i=1}D_{i} \\
S^2_{D} &= \frac{1}{n-1} \sum^n_{i=1}(D_{i} - \bar D)^2
\end{align}
$$
## Confidence Interval for Proportions
$$
\begin{aligned}
\hat p &\pm z_{\frac{\alpha}{2}} \sqrt{\frac{\hat p(1- \hat p)}{n}}\\
\hat p_{1} - \hat p_{2} &\pm z_{\frac{\alpha}{2}} {\sqrt{\frac{\hat p_{1}(1- \hat p_{1})}{n_{1}} + \frac{\hat p_{2}(1-\hat p_{2})}{n_{2}}}}
\end{aligned}
$$
### Sample Size Determination

| Distribution                             | Sample Size $n$                                                      |
| ---------------------------------------- | -------------------------------------------------------------------- |
| Normal distribution ($\sigma^2$ known)   | $n \ge z_{\frac{\alpha}{2}}^2\dfrac{\sigma ^2}{\epsilon^ 2}$         |
| Normal distribution ($\sigma^2$ unknown) | $n\ge z^2_{\frac{\alpha}{2}} \dfrac{ (s^2_{p})}{\epsilon ^2}$        |
| Proportion                               | $n \ge z^2_{\frac{\alpha}{2}} \dfrac{\hat p (1-\hat p)}{\epsilon^2}$ |
For proportion, $\hat p$ can come from
- Prior estimate $p^*$
- The max. variance $\left( \hat p = \frac{1}{2} \right)$

## Hypothesis Testing
### Errors
$$
\begin{aligned}
\alpha &= P(\text{Type I error}) = P(T\in C; H_{0}) \\
\beta &= P(\text{Type II error}) = P(T\notin C; H_{1})
\end{aligned}
$$
### Hypothesis Testings for One Mean
![Hypothesis testing for one mean.png](/img/user/STA2002%20Probability%20and%20Statistics%20II/Attachment/Hypothesis%20testing%20for%20one%20mean.png)

### Hypothesis Testing for Equality of Two Means

| Distribution                                 | Cases            |
| -------------------------------------------- | ---------------- |
| $\sigma^2_X = \sigma^2_Y = \sigma^2$ unknown | Pooled $t$-test  |
| $\sigma^2_X \ne \sigma^2_Y$ unknown          | Welch's $t$-test |
| $(X_i, Y_i)$ are independent paris           | Paired $t$-test  |

![Hypothesis Testing for Equality of Two Means.png](/img/user/STA2002%20Probability%20and%20Statistics%20II/Attachment/Hypothesis%20Testing%20for%20Equality%20of%20Two%20Means.png)

### Hypothesis Testing for Equality of Two Normal Variances
$$
\begin{aligned}
U &= \frac{(n-1)S_{X}^2}{\sigma_{X}^2} \sim \chi^2(n-1) \\
V &= \frac{(m-1)S_{Y}^2}{\sigma^2_{Y}} \sim \chi^2(m-1)
\end{aligned}
$$
$$
F:= \frac{\frac{U}{n-1}}{\frac{V}{m-1}} = \frac{\frac{S^2_{X}}{\sigma_{X}^2}}{\frac{S^2_{Y}}{\sigma_{Y}^2}}
$$
Under $H_0: \sigma^2_X = \sigma^2_Y$ versus $H_1: \sigma^2_X \ne \sigma^2_Y$,
$$
F = \frac{S_{X}^2}{S^2_{Y}} \sim F(n-1, m-1)
$$

| $H_0$                     | $H_1$                       | $p$-value                                                                   | Critical region                                                                            |
| ------------------------- | --------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| $\sigma^2_X = \sigma^2_Y$ | $\sigma^2_X \ne \sigma^2_Y$ | $f>1:  2\Pr(F>f; F\sim F(n-1, m-1))$<br>$f<1: 2\Pr(F<f; F\sim F(n-1, m-1))$ | $f \ge F_{\frac{\alpha}{2}} (n-1, m-1) \text{ or } f\le F_{1-\frac{\alpha}{2}} (n-1, m-1)$ |
> [!tip]
> $$
> F_{1-\frac{\alpha}{2}} (n-1, m-1) = \frac{1}{F_{\frac{\alpha}{2}} (m-1,n-1)}
> $$

#### Example
> Two training programs, Program A and Program B, are designed to improve employee productivity.
> A company randomly assigns 16 employees to Program A and another 16 employees to Program B.
> Assume that the productivity scores independently follow normal distributions.
> After completing the program A, the sample mean and sample variance of productivity scores is 82.5 and 36, respectively.
> After completing the program B, the sample mean and sample variance of productivity scores is 78.2 and 64, respectively.
> First we would like to test whether the variances of the two programs are equal at significance level $\alpha = 0.05$.
> Please state the hypotheses, the null distribution and your conclusion clearly.

**Analysis the question**

|     | n   | $\bar x$ | $s$ |
| --- | --- | -------- | --- |
| A   | 16  | 82.5     | 36  |
| B   | 16  | 78.2     | 64  |
$$
\begin{aligned}
H_{0}: s_{A} &= s_{B} \\
H_{1} : s_{A} &\ne s_{B} \\
 \\
f &= \frac{36}{64}  \\
&= 0.5625 \\
\text{Critical region of } f &\le f_{1-\frac{0.05}{2}}(15,15) \quad or \quad f\ge   f_{\frac{0.05}{2}}(15,15)  \\
&= \frac{1}{f_{\frac{\alpha}{2}} (15,15)} \quad or \quad  2.86 \\
&= 0.35 \quad or \quad 2.86  \\
f &\in [0.35, 2.86]
\end{aligned}
$$
Hence, we fail to reject $H_0$.

### Hypothesis Testing for Proportions
![Hypothesis Testing for Proportions.png](/img/user/STA2002%20Probability%20and%20Statistics%20II/Attachment/Hypothesis%20Testing%20for%20Proportions.png)
### Power Function
$$
\begin{aligned}
K(\mu_{0}) &= \alpha \\
K(\mu_{1}) &= 1-\beta(\mu_{1})
\end{aligned}
$$

| Change                                   | Change in power |
| ---------------------------------------- | --------------- |
| $\alpha\downarrow \to z_\alpha \uparrow$ | $\downarrow$    |
| $(\mu_1 - \mu_0 )\uparrow$               | $\uparrow$      |
| $\sigma\uparrow$                         | $\downarrow$    |
| $n\uparrow$                              | $\uparrow$      |

![Pasted image 20261220195402.png](/img/user/Pasted%20image%2020261220195402.png)
#### Example
> A factory claimed that the defective rate of its production line is at most 10%.
> A quality control engineer suspects that the defective rate is higher than the claimed.
> To verify this, she randomly samples 400 items from the production line and finds that 48 items are defective.
>
> 1. Can the engineer reject the null hypothesis $H_0$ at the significance level $\alpha = 0.05$?
>    How many defective items are observed such that the engineer can conclude that the defective rate is higher than 10%?
> 2. Suppose the true defective rate is actually $p = 0.15$. Please represent the power of the test at this alternative hypothesis by the CDF Φ(·) of a standard normal distribution

For Q.1
$$
\begin{aligned}
\hat p &= \frac{48}{400} \\
&= 0.12 \\
t &= \frac{0.12-0.10}{\sqrt{\frac{0.1(1-0.1)}{400}}} \\
&= \frac{4}{3} \\
z_{0.5} &= 1.645 \\
&> z
\end{aligned}
$$
Hence, the engineer cannot reject null hypothesis $H_0$ at $\alpha = 0.05$
$$
\begin{aligned}
\frac{p-0.10}{\sqrt{\frac{0.1(1-0.1)}{400}}} &> z_{0.5} \\
p&> 0.124675 \\
\frac{x}{400}&> 0.124675 \\
x &> 49.87
\end{aligned}
$$
Hence, the engineer can conclude the defective rate when he observed 50 defective items.
For Q 2,
$$
\begin{aligned}
\hat p &\sim N\left( 0.15, \frac{0.15(1-0.15)}{400} \right) \\
&\sim N(0.15, 0.00031875) \\
\sigma &= \sqrt{ 0.00031875 }\\ 
&= 0.01786 \\
K(0.15)&= \Pr\left( \frac{\hat p -0.10}{0.015}\ge z_{0.05}; p =0.15 \right) \\
&= \Pr(\hat p \ge 0.124675; p=0.15) \\
&= \Pr\left( \frac{\hat p - 0.15}{0.01786}  \ge \frac{0.124675-0.15}{0.01786}\right) \\
&=\Pr(Z \ge -1.42) \\
&= 1-\Phi(-1.42)  \\
&= \Phi(1.42)
\end{aligned}
$$
## Order Statistics
$$
\begin{aligned}
F_{X_{(k)}}(x) &= \sum^n_{l=k} \binom{n}{l} F(x)^l [1-F(x)]^{n-l} \\
f_{X_{(k)}}(x) &= \frac{n!}{(k-1)!1! (n-k)!} [F(x)]^{k-1} f(x) [1-F(x)]^{n-k}
\end{aligned}
$$
## Quantile
![Pasted image 20261220234520.png](/img/user/Pasted%20image%2020261220234520.png)
## Distribution-free CI
$$
\begin{aligned}
\Pr(X_{(i)} < \pi_{p} < X_{(j)}) &= \Pr(i \le W \le j-1) \\
&= \sum^{j-1}_{k=i} \binom{n}{k} p^k (1-p)^{n-k} \\
W&\overset{\text{approx}}{\sim} N(np, np(1-p)) \\ \\

\Pr(X_{(i)} < \pi_{p} < X_{(j)}) &= \Pr(i \le W \le j-1) \\
&= \Pr\left\{ \frac{i-0.5 -np}{\sqrt{ np(1-p) }} \le \frac{W-np}{\sqrt{ np(1-p) }} \le \frac{j-0.5 - np}{\sqrt{ np(1-p) }} \right\} \\
&= \Phi\left( \frac{j-0.5-np}{\sqrt{ np(1-p) }} \right) - \Phi\left( \frac{i-0.5-np}{\sqrt{ np(1-p) }} \right)
\end{aligned}
$$
![Pasted image 20261220234640.png](/img/user/Pasted%20image%2020261220234640.png)
## Sign Test
![Pasted image 20261220234735.png](/img/user/Pasted%20image%2020261220234735.png)
## Goodness-of-fit Test
![Pasted image 20261220234811.png](/img/user/Pasted%20image%2020261220234811.png)
## Test for Homogeneity & Independence
![Pasted image 20261220234911.png](/img/user/Pasted%20image%2020261220234911.png) 
## ANOVA
$$
\begin{aligned}
\frac{SS(TO)}{\sigma^2} &= \frac{SS(E)}{\sigma^2} + \frac{SS(T)}{\sigma^2}
\end{aligned}
$$

| 量                          | 分布            | 成立条件                |
| -------------------------- | ------------- | ------------------- |
| $\dfrac{SS(TO)}{\sigma^2}$ | $\chi^2(n-1)$ | 仅 $H_0$ 下           |
| $\dfrac{SS(E)}{\sigma^2}$  | $\chi^2(n-m)$ | **永远**（不论 $H_0$ 真假） |
| $\dfrac{SS(T)}{\sigma^2}$  | （期望值 $m-1$）   | 仅 $H_0$ 下           |
| $SS(E)$ 与 $SS(T)$          | **互相独立**      | 由 Cochran 定理证明      |

| Source    | Sum of Squares (SS)                                                            | D.F.  | Mean Square (MS)           | F                     |
| --------- | ------------------------------------------------------------------------------ | ----- | -------------------------- | --------------------- |
| Treatment | $SS(T) = \sum^m_{i=1} n_i(\overline X_{i\cdot} - \overline X_{\cdot \cdot})^2$ | $m-1$ | $MS(T) =\frac{SS(T)}{m-1}$ | $\frac{MS(T)}{MS(E)}$ |
| Error     | $SS(E) = \sum^m_{i=1} \sum^{n_i}_{j=1} (X_{ij} - \overline X_{i\cdot})^2$      | $n-m$ | $MS(E)=\frac{SS(E)}{n-m}$  |                       |
| Total     | $SS(T) + SS(E)$                                                                | $n-1$ |                            |                       |
![Pasted image 20261221013655.png](/img/user/Pasted%20image%2020261221013655.png)
$$\boxed{\mu_i \text{ 的 } (1-\alpha)\% \text{ CI} = \bar X_i \pm t_{\alpha/2}(n-k)\sqrt{\frac{\text{MSE}}{n_i}}}$$
![Pasted image 20261220235118.png](/img/user/Pasted%20image%2020261220235118.png)
![Pasted image 20261220235105.png](/img/user/Pasted%20image%2020261220235105.png) 
> [!note]
> A 是行 → 用行总和；
> B 是列 → 用列总和
> 
> 除数 = 每一行（列）里的数据个数

- Factor 1 has $a$ levels
- Factor 2 has $b$ levels
$$
\begin{aligned}
SS(A) &= bc\sum_{i=1}^{a} (\bar{X}_{i..} - \bar{X}_{...})^2  \\
SS(B) &= ac\sum_{j=1}^{b} (\bar{X}_{.j.} - \bar{X}_{...})^2 \\
SS(AB) &= c\sum^a_{i=1} \sum^b_{j=1} (\overline X_{ij\cdot} - \overline X_{i \cdot \cdot} - \overline X_{\cdot j \cdot} + \overline X_{\cdots})^2  \\
&= SS(TO) - SS(A) - SS(B) - SS(E)\\
SS(E) &= \sum_{i=1}^{a} \sum_{j=1}^{b} \sum_{k=1}^{c} (X_{ijk} - \bar{X}_{ij.})^2 \\
&= \sum X^2_{ijk} - \frac{1}{c}\sum X^2_{ij}
\end{aligned}
$$
$$\text{SS} = \underbrace{\sum (\text{某一层总和})^2 \div \text{该层每组的数据个数}}_{\text{“如果把每个数都换成它所属小组的总和”}} - \underbrace{\frac{(\sum X)^2}{N}}_{CF}$$
## Regression
![Pasted image 20261220235141.png](/img/user/Pasted%20image%2020261220235141.png)
![Pasted image 20261220235156.png](/img/user/Pasted%20image%2020261220235156.png)