---
{"dg-publish":true,"permalink":"/sta-2002-probability-and-statistics-ii/one-way-anova-and-f-test/","created":"2026-12-05T20:06:31.884+08:00","updated":"2026-12-06T20:16:18.428+08:00","dg-note-properties":{}}
---


当我们想同时比较 3 组或更多组的平均数（means）是否相等时，就要用 **AN**alysis **O**f **VA**riance（方差分析），而不是两两做 t-test。

Consider $m$ normal distributions with unknown means $\mu_1, \mu_2, \cdots, \mu_m$ and common variance $\sigma^2$

The hypothesis about test of the equality of the $m$ means is 
- $H_0: \mu_1 = \mu_2 = \cdots = \mu_m = \mu$ against
- $H_1:$ any 2 means that are unequal

To test $H_0$, we need to take independent random samples from $m$ distributions respectively
Let $X_{i 1}, X_{i 2}, \cdots, X_{in_{i}}$ represent a random sample of size $n_{i}$ from treatment / group $i$, $i=1,2,\cdots, m$

Assume $X_{ij} \overset{i.i.d.}{\sim} N(\mu_{i}, \sigma^2), \quad j=1, \cdots, n_{i}$
- Sample means 每组的平均值 are $\overline{X_i} = \sum^{n_i}_{j=1} \frac{X_{ij}}{n_{i}}, \quad i=1,2,\cdots, m$
- Grand mean 全部数据的平均值 is $\overline{X_{\cdot \cdot}} = \sum^m_{i=1} \sum^{n_{i}}_{j=1} \frac{X_{ij}}{\underbrace{ n_{1} + n_{2} + \cdots + n_{m} }_{ \text{total sample size} }}$
Total sample size of all random samples is $n=n_1 + n_2 + \cdots + n_m$

> [!important] Student's Theorem
> Let $X_1, \cdots, X_n$ be i.i.d. random variables each having a normal distribution with mean $\mu$ & variance $\sigma^2$.
> Define the random variables 
> $$
> \begin{aligned}
> \overline X&:= \frac{1}{n}\sum^n_{i=1}X_{i} \\
> S^2 &:= \frac{1}{n-1} \sum^n_{i=1} (X_{i} - \overline X)^2
> \end{aligned}
> $$
> Then,
> $$
> \frac{(n-1)S^2}{\sigma^2} \sim \chi^2 (n-1)
> $$

Under $H_0$, consider $X_{ij}$ as a random sample of size $n$ from $N(\mu, \sigma^2)$
Define the total sum of squares 总平方和:
$$
SS(TO):= \sum^{m}_{i=1} \sum^{n_{i}}_{j=1} (X_{ij} - \overline X_{\cdot \cdot})^2
$$
- Under $H_0$, $\frac{SS(TO)}{n-1}$ is the sample variance of $n$ data points
$$
\frac{SS(TO)}{\sigma^2} \sim \chi^2 (n-1)
$$
	- $SS(TO)$ can be partitioned into 2 parts 平方和分解
		- Error sum of square 误差平方和  $SS(E) = \sum^m_{i=1} \sum^{n_i}_{j=1} (X_{ij} - \overline X_{i\cdot})^2$
		- Between-treatment sum of square 处理间平方和 $SS(T) = \sum^m_{i=1} n_i(\overline X_{i\cdot} - \overline X_{\cdot \cdot})^2$
$$
\begin{aligned}
SS(TO) &= SS(E) + SS(T) \\
&= \sum^m_{i=1} \sum^{n_i}_{j=1} (X_{ij} - \overline X_{i\cdot})^2 + \sum^m_{i=1} n_i(\overline X_{i\cdot} - \overline X_{\cdot \cdot})^2
\end{aligned}
$$
The sums of square, $SS(T), SS(E), SS(TO)$, are quadratic forms 二次型 of $X_{ij}$
- Each term in these sums of squares is of second degree in terms of $X_{ij}$

Construct statistic $W_{i}$, which is the sample variance in $i$ -th distribution
$$
W_{i} = \frac{\sum^{n_{i}}_{j=1} (X_{ij} - \overline X_{i\cdot})^2}{n_{i} - 1}, \quad i= 1,2,\cdots, m
$$

We have
$$
\frac{(n_{i} - 1)W_{i}}{\sigma^2} \sim \chi^2(n_{i} - 1)
$$
Note that $W_1, \cdots, W_m$ are independent,
$$
\begin{aligned}
SS(E) &= \sum^m_{i=1}(n_{i} - 1)W_{i} \\
\frac{SS(E)}{\sigma^2} &\sim \chi^2(n-m) \\
\mathbb E\left[ \frac{SS(E)}{\sigma^2} \right] &= n-m \\
\mathbb E\left[ \frac{SS(E)}{n-m} \right] &= \sigma^2
\end{aligned}
$$
Hence, $\frac{SS(E)}{n-m}$ is an unbiased estimator of $\sigma^2$, which is within-group variance (通常记作 $MS(E)$ 或 $MSE$)

Under $H_0$,
$$
\begin{aligned}
\mathbb E\left[ \frac{SS(T)}{\sigma^2} \right] &= \mathbb E\left[ \frac{SS(TO)}{\sigma^2} - \frac{SSE}{\sigma^2} \right] \\
&= (n-1) - (n-m) \\
&= m-1 \\
\mathbb E\left[ \frac{SS(T)}{m-1} \right] &= \sigma^2
\end{aligned}
$$
Hence, $\frac{SS(T)}{m-1}$ is between-group variance

The test statistics depend on within-group variance & between-group variance

|                                   | $H_0$ 真（均值真的相等）    | $H_1$ 真（均值有差异）          |
| --------------------------------- | ------------------ | ----------------------- |
| $\frac{SS(E)}{(n-m)}$             | $\approx\sigma^2$  | $\approx \sigma^2$（不变！） |
| $\frac{SS(T)}{(m-1)}$             | $\approx \sigma^2$ | **被撑大**，> $\sigma^2$    |
| 比值 $SS(T)/(m-1) \div SS(E)/(n-m)$ | $\approx 1$        | **远大于 1**               |

> [!note]
> 这就是 ANOVA 的逻辑：用「组间变异」和「组内变异」谁大来判断均值是否相等。
> 
> 我们明明在检验「均值」，却是靠 variance 来检 —— 所以叫 ANalysis Of VAriance（变异数分析）。

$$
\frac{SS(TO)}{\sigma^2} = \frac{SS(E)}{\sigma^2} + \frac{SS(T)}{\sigma^2}
$$

| 量                          | 分布            | 成立条件                |
| -------------------------- | ------------- | ------------------- |
| $\dfrac{SS(TO)}{\sigma^2}$ | $\chi^2(n-1)$ | 仅 $H_0$ 下           |
| $\dfrac{SS(E)}{\sigma^2}$  | $\chi^2(n-m)$ | **永远**（不论 $H_0$ 真假） |
| $\dfrac{SS(T)}{\sigma^2}$  | （期望值 $m-1$）   | 仅 $H_0$ 下           |
| $SS(E)$ 与 $SS(T)$          | **互相独立**      | 由 Cochran 定理证明      |
- $SS(T) \ge 0$

> [!important]
> Let $Q = Q_1 + \cdots + Q_k$, where $Q, Q_1, \cdots, Q_k$ are $k+1$ real quadratic forms in $n$ mutually independent random variables normally distributed with the same variance $\sigma^2$
> 
> Let $\frac{Q}{\sigma^2}, \frac{Q_{1}}{\sigma^2}, \cdots, \frac{Q_{k-1}}{\sigma^2}$ have chi-square distributions with $r, r_1, \cdots, r_{k-1}$ degrees of freedom, respectively
> 
> If $Q_k$ is non-negative, then
> - $Q_1, \cdots, Q_k$ are mutually independent
> - $\frac{Q_k}{\sigma^2}$ has chi-square distribution with $r-(r_1 + \cdots + r_{k-1}) = r_k$ degrees of freedom

Under $H_0$, apply the theorem with $k=2$ to obtain
$$
\frac{SS(T)}{\sigma^2} \sim \chi^2(m-1)
$$
Test statistic is 
$$
F:= \frac{\frac{SS(T)}{m-1}}{\frac{SS(E)}{n-m}}
$$
> [!note]
> $$F := \frac{SS(T)/(m-1)}{SS(E)/(n-m)} = \frac{MS(T)}{MS(E)}$$
> 除以自由度之后的量叫均方（Mean Square, MS）。

> [!note]
> 为什么必须除以自由度，不能直接用 $\frac{SS(T)}{SS(E)}$？
> 
> 因为 $SS$ 的大小依赖于“你加了几个平方项”——加的项数越多，平方和天然越大。
> 要公平比较，必须先“平均化”：每个自由度贡献多少波动。就像比较两个班的总身高之前，得先知道每班人数，除以人数才公平。

Under $H_0$,
$$
F\sim F(m-1, n-m)
$$
$\mu_1, \cdots, \mu_m$ begin to differ, the value of ratio statistic $F$ tends to become large.

Large value of $F$ favour $H_1$
- Critical region at significance level $\alpha$
$$
C := \{(x_{11}, x_{12}, \cdots, x_{mn_{m}}) : f\ge F_{\alpha} (m-1, n-m)\}
$$
- $p$-value is 
$$
\begin{aligned}
p &= \Pr(F > f; H_{0}) \\
&= \Pr(F > f; F \sim F(m-1,n-m))
\end{aligned}
$$
#### Example
> A window that is manufactured for an automobile has five studs for attaching it.
> A company that manufactures these windows performs "pullout tests" to determine the force needed to pull a stud out of the window.

|           | Observations                      | $\sum^7_{j=1}x_{ij}$ | $\sum^7_{j=1}x_{ij}^2$ |
| --------- | --------------------------------- | -------------------- | ---------------------- |
| $x_{1 j}$ | 92, 90, 87, 105, 86, 83, 102      | 645                  | 59,847                 |
| $x_{2 j}$ | 100, 108, 98, 110, 114, 97, 94    | 721                  | 74,609                 |
| $x_{3 j}$ | 143, 149, 138, 136, 139, 120, 145 | 970                  | 134,936                |
| $x_{4 j}$ | 147, 144, 160, 149, 152, 131, 134 | 1,017                | 148,367                |
| $x_{5 j}$ | 142, 155, 119, 134, 133, 146, 152 | 981                  | 138,415                |
| Total     | --                                | **4,334**            | **556,174**            |
> Let $X_{ij}, i=1,2,\cdots, 5, j=1,2,\cdots, 7$ equal the force required of trial $j$ at position $i$.
> Assume $X_{ij} \sim N(\mu_{i}, \sigma^2)$.
> Please conclude whether the pullout force of five positions are the same or not at significance level 0.01.

The null hypothesis is 
$$
H_{0}: \mu_{1} = \mu_{2} = \mu_{3} = \mu_{4} = \mu_{5}
$$
Based on the observation, we build the ANOVA table

| Source    | Sum of Squares (SS)                                                                       | D.F.            | Mean Square (MS)                      | F                               |
| --------- | ----------------------------------------------------------------------------------------- | --------------- | ------------------------------------- | ------------------------------- |
| Treatment | $SS(T) = \frac{645^2 + 721^2 + \cdots + 981^2}{7} - \frac{4334^2}{5 \times 7} = 16672.11$ | $m-1=4$         | $MS(T) =\frac{16672.11}{4} = 4168.03$ | $\frac{4168.03}{94.30} = 44.20$ |
| Error     | $SS(E) = 19500.97 - 16672.11 = 2828.86$                                                   | $n-m = 35-5=30$ | $MS(E)=\frac{2828.86}{30} = 94.30$    |                                 |
| Total     | $556174-\frac{4334^2}{5 \times 7} = 19500.97$                                             | $n-1 = 34$      |                                       |                                 |
The realized value is
$$
\begin{aligned}
f&= \frac{\frac{16672.11}{4}}{\frac{2828.86}{30}} \\
&= \frac{MS(T)}{MS(E)} \\
&= \frac{4168.03}{94.30}  \\
&= 44.20
\end{aligned}
$$
As critical value $F_{0.01}(m-1, n-m) = F_{0.01}(4,30) = 4.02 < f$
Hence, we reject $H_0$ at significance level 0.01.
It implies that different positions require distinct pullout forces.
## Summary
- Assumptions
	- Independence of observation (with-group & between-group)
	- Normally distributed
	- Common variance across groups
- Hypotheses
	- $H_0:\mu_ 1 = \mu_2 = \cdots = \mu_m$ against
	- $H_1:$ Any of two means are unequal
- Test statistics
$$
F = \frac{\frac{SS(T)}{m-1}}{\frac{SS(E)}{n-m}} \sim F(m-1, n-m)
$$
- Decision rule: Reject $H_{0}$ at significance level $\alpha$
	- $f \ge F_\alpha(m-1, n-m)$
	- $\Pr(F > f; F\sim F(m-1, n-m)) \le \alpha$


