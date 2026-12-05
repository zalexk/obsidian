---
{"dg-publish":true,"permalink":"/sta-2002-probability-and-statistics-ii/goodness-of-fit-test/","created":"2026-12-02T20:22:45.225+08:00","updated":"2026-12-03T16:43:23.916+08:00","dg-note-properties":{}}
---


To assess whether a sample comes from a specific distribution, we use goodness-of-fit test
## Discrete Distribution
Suppose an experiment has $k$ diff. possible results, $A_1, A_2, \cdots, A_k$
Let the prob. of $A_{i}$ occurring $\Pr(A_i) = p_{i}$.
$$
\sum^k_{i=1} p_{i} = 1
$$
To test $H_{0}:p_i = p_{i 0}$ against $H_1: \text{Any one of } p_{i} \ne p_{i0}$ （$p_{i0}​$ 为真实概率）
Repeat the experiment $n$ times & Let $Y_i$ denote the frequency of $A_i$ occurring in $n$ experiments.

Then, the joint distribution of $Y_1, \cdots, Y_k$ corresponding to a multinomial distribution.
> [!important] Multinomial Distribution
> Let $\mathbf Y=(Y_1, \cdots, Y_k)^T$ be a random vector s.t. $0\le Y_i \le n$ and $\sum^k_{i=1} Y_i = n$ for some positive integer $n$
> If PMF of $\mathbf Y$ is given by
> $$
> \Pr(Y_{1} = y_{1}, Y_{2} = y_{2}, \cdots, Y_{k} = y_{k}) = \frac{n!}{y_{1}! y_{2}!\cdots y_{k}!}p^{y_{1}}_{1} p^{y_{2}}_{2} \cdots p^{y_{k}}_{k}
> $$
> $$\mathbf Y \sim \text{Multinomial}(n, \underbrace{ p_{1}, \cdots, p_{k} }_{ \mathbf p })$$
> - $\mathbf p = (p_1, \cdots, p_k)^T$
> - $p_{i} \ge 0, \text{for } i=1,2,\cdots, k$
> - $\sum^k_{i=1}p_i = 1$

> [!important]
> If 
> - $(Y_1, Y_2, \cdots, Y_k)^T \sim \text{Multinomial}(n, p_1, \cdots, p_k)$, and 
> - $n$ is large, and 
> - $np_i \ge 5$ for $i=1,2,\cdots, k$, 
> 
> then
> $$
> Q_{k} = \sum^k_{i=1} \frac{(Y_{i} - np_{i})^2}{np_{i}}\overset{\text{approx}}{\sim} \chi^2(k-1)
> $$
> > [!note]
> > 自由度是 $k-1$ 而不是 $k$，因为 $k$ 个频数中只有 $k-1$ 个是“自由”的--最后一个被总和 $\sum Y_i = n$ 锁死了。

Construct the Chi-square test statistic as
$$
Q_{k} = \sum^k_{i=1} \frac{(Y_{i} - np_{i_{0}})^2}{np_{i_{0}}}
$$
Under $H_{0}$,  for large $n$ & $np_i \ge 5$,
$$
Q_{k} \overset{\text{approx}}{\sim} \chi^2(k-1)
$$
Once data is collected, calculate the realized test statistic
$$
q_{k} = \sum^k_{i=1} \frac{(y_{i} - np_{i_{0}})^2}{np_{i_{0}}} = \sum^k_{i=1}\frac{(O_{i}- E_{i})^2}{E_{i}}
$$
- $O_i = y_i$: Observed frequency of result $A_i$
- $E_i = np_{i 0}$: Expected frequency of result $A_i$ under $H_0$

As large value of $Q_k$ favour $H_1$, so the critical region at significance level $\alpha$ is 
$$
C =\{(y_{1}, y_{2}, \cdots, y_{k}) | q_{k} \ge \chi^2_{\alpha} (k-1) \}
$$
where $\chi^2_\alpha(k-1)$ is the $(1-\alpha)$-th quantile of $\chi^2(k-1)$

$p$-value is 
$$
\begin{aligned}
p &= \Pr(Q_{k} \ge q_{k}; H_{0})  \\
&= \Pr\{Q_{k} \ge q_{k}; Q_{k} \sim \chi^2(k-1)\}
\end{aligned}
$$
#### Example
> Let $X$ denote the number of heads that occur when four coins are tossed at random. 
> Under the assumption that the four coins are independent and the probability of heads on each coin is $1/2$, that is, 
> $$X\sim\mathrm{Binomial}\left( 4, \frac{1}{2} \right)$$
> If we repeat the experiment 100 times and observe 0, 1, 2, 3, and 4 heads in 7, 18, 40, 31, and 4 trials, respectively. 
> Should we support or oppose the assumption?

We need to check whether $\mathrm{Binomial}\left( 4, \frac{1}{2} \right)$ is a reasonable model for the distribution of $X$

|正面个数 $i$|0|1|2|3|4|
|---|---|---|---|---|---|
|观察频数 $O_i$|7|18|40|31|4|

Assume $X\sim\mathrm{Binomial}\left( 4, \frac{1}{2} \right)$.
Let $p_{i 0}$ denote the assumed prob. of $i$ heads in one toss
$$
\begin{aligned}
p_{00} &= \binom{4}{0} \left( \frac{1}{2} \right)^4 \\
&= \frac{1}{16} \\
p_{10} &= \binom{4}{1} \left( \frac{1}{2} \right)^4 \\
&= \frac{1}{4} \\
p_{20} &= \binom{4}{2} \left( \frac{1}{2} \right)^4 \\
&= \frac{3}{8} \\
p_{30} &= \binom{4}{3}\left( \frac{1}{2} \right)^4 \\
&= \binom{4}{1} \left( \frac{1}{2} \right)^4 \\
&= p_{10} \\
&= \frac{1}{4} \\
p_{40} &= \binom{4}{4} \left( \frac{1}{2} \right)^4 \\
&= \binom{4}{0} \left( \frac{1}{2} \right)^4 \\
&= p_{00} \\
&= \frac{1}{16}
\end{aligned}
$$
Let $Y_i$ denote the frequency of trials with $i$ heads in 100 tosses
$$
(Y_{0}, Y_{1}, Y_{2}, Y_{3}, Y_{4})^T \sim \text{Multinomial}(100, p_{00}, p_{10}, p_{20}, p_{30}, p_{40})
$$
The hypothesis are proposed as $H_0: p_i = p_0$ for $i=0,1,2,3,4$ against $H_1: \text{any one of } p_{i} \ne p_{i0}$
The test statistics is 
$$
Q_{5} = \sum^4_{i=0} \frac{(Y_{i} - np_{i0})^2}{np_{i0}}
$$
The realized value of test statistic $Q_5$ is
$$
\begin{aligned}
q_{5} &= \frac{\left[ 7-100\left( \frac{1}{16} \right) \right]^2}{100\left( \frac{1}{16} \right)} + \frac{\left[ 18-100\left( \frac{1}{4} \right) \right]^2}{100\left( \frac{1}{4} \right)} + \frac{\left[ 40-100\left( \frac{3}{8} \right) \right]^2}{100\left( \frac{3}{8} \right)} + \frac{\left[ 31-100\left( \frac{1}{4} \right) \right]^2}{100\left( \frac{1}{4} \right)} + \frac{\left[ 4-100\left( \frac{1}{16} \right) \right]^2}{100\left( \frac{1}{16} \right)} \\
&= 4.47
\end{aligned}
$$
- Critical region approach
	- At significance level $\alpha = 0.05$, $\chi^2_{0.05} (4) = 9.488$.
$$
\begin{aligned}
q_{5} &= 4.47  \\
&\le \chi^2_{0.05}(4)
\end{aligned}
$$
	- We fail to reject $H_0$
- $p$-value approach
$$
\begin{aligned}
\Pr\{Q_{5} \ge q_{5}; Q_{5} \sim \chi^2(4)\} &= 0.346 \\
&\ge 0.05
\end{aligned}
$$
	- We fail to reject $H_0$
> [!note]
> 卡方分布的一个重要性质：$\mathbb E[\chi^2(\nu)] = \nu$（均值 = 自由度）。 
> 
> 所以在 $H_0$ 下，$Q_5$ 的“平均水平”就是 $E(Q_5) = 4$。
> 
> 我们算出的 $q_5 = 4.47$ 只比 4 高一点点——数据的表现和“$H_0$ 为真的典型表现”几乎一样好，这是“不拒绝”最直观的 Sanity Check（合理性检查）。

$\mathrm{Binomial}\left( 4, \frac{1}{2} \right)$ is reasonable probabilistic model for $X$ 

## Continuous Distribution
Partition the support of the target distribution into several bins

> Given 105 observations of the times in minutes between calls to 911.
> Conduct goodness-of-fit test to see whether or not the exponential distribution with $\theta = 20$ is an appropriate model for the time $X$ between two calls
```
30 17 65  8 38 35  4 19  7 14 12  4  5  4  2 7  5 12 50 33 10 15  2 10  1  5 30 41 21 31
 1 18 12  5 24  7  6 31  1  3  2 22  1 30  2 1  3 12 12  9 28  6 50 63  5 17 11 23  2 46
90 13 21 55 43  5 19 47 24  4  6 27  4  6 37 16 41 68 9  5 28 42  3 42  8 52 2 11  41  4
35 21  3 17 10 16  1 68 105 45 23 5 10 12 17
```

CDF of exponential distribution is
$$
F(x; \theta) = 1-\exp\left( -\frac{x}{\theta} \right), \quad x>0, \theta>0
$$
Partition $(0, \infty)$ into $k$ intervals by $k-1$ knots $a_i,\quad i=1,2,\cdots, k-1$
Denote the $i$-th possible result $A_i$ as 
$$
A_{i} = \{X\in (a_{i-1}, a_{i}] \}, \quad \text{ for } i=1,2,\cdots, k
$$
with $a_0 = 0, a_k = \infty$

The prob. of observing $A_i$ is
$$
\begin{aligned}
p_{i} &= \Pr(A_{i})  \\
&= F(a_{i}; \theta) - F(a_{i-1}; \theta)
\end{aligned}
$$
Let $Y_i$ denote the frequency of times falling into the interval $(a_{i-1}, a_i]$ in $n$ trials
$$
(Y_{1}, Y_{2}, \cdots, Y_{k})^T \sim \text{Multinomial}(n, p_{1}, \cdots, p_{k})
$$
Given $\theta = 20$, set $k=9$ and the 8 knots

| Interval            | $p_{i0}$                                                    | $E_i = np_{i0}$ | $O_i$ | $E_i \geq 5$? |
| ------------------- | ----------------------------------------------------------- | --------------- | ----- | ------------- |
| $A_1: (0, 9]$       | $F(9) - F(0) = 1-\exp\left( -\frac{9}{20} \right) = 0.3624$ | 38.05           | 41    | ✓             |
| $A_2: (9, 18]$      | 0.2311                                                      | 24.27           | 22    | ✓             |
| $A_3: (18, 27]$     | 0.1473                                                      | 15.47           | 11    | ✓             |
| $A_4: (27, 36]$     | 0.0939                                                      | 9.86            | 10    | ✓             |
| $A_5: (36, 45]$     | 0.0599                                                      | 6.29            | 9     | ✓             |
| $A_6: (45, 54]$     | 0.0382                                                      | 4.01            | 5     | ✗             |
| $A_7: (54, 63]$     | 0.0244                                                      | 2.56            | 2     | ✗             |
| $A_8: (63, 72]$     | 0.0155                                                      | 1.63            | 3     | ✗             |
| $A_9: (72, \infty)$ | 0.0273                                                      | 2.87            | 2     | ✗             |
As $E_{6},E_ 7, E_8, E_9 <5$, it doesn't follow the condition of chi-square approximation.
Hence, simply combine these intervals by letting
$$
A_6^* = \bigcup_{i=6}^{9} A_i = \{X \in (45, \infty)\}
$$

| 区间                   | $p_{i0}$ | $E_i$ | $O_i$ |
| -------------------- | -------- | ----- | ----- |
| $A_1: (0,9]$         | 0.3624   | 38.05 | 41    |
| $A_2: (9,18]$        | 0.2311   | 24.27 | 22    |
| $A_3: (18,27]$       | 0.1473   | 15.47 | 11    |
| $A_4: (27,36]$       | 0.0939   | 9.86  | 10    |
| $A_5: (36,45]$       | 0.0599   | 6.29  | 9     |
| $A_6^*: (45,\infty)$ | 0.1054   | 11.07 | 12    |
To assess whether $X \sim \text{Exp}(\theta = 20)$, the hypothesis are proposed as $H_{0} : p_{i} = p_{i0}$ versus $H_1: \text{any one of }p_i \ne p_{i 0}$
The test statistics is 
$$
Q_{6} = \sum^6_{i=1} \frac{(O_{i} -E_{i})^2}{E_{i}}
$$
Under $H_0$,
$$
Q_{6} \overset{\text{approx}}{\sim} \chi^2(5)
$$
The realized value of chi-square goodness-of-fit statistic is 
$$
\begin{aligned}
q_{6} &= \frac{(41-38.0520)^2}{38.0520} + \frac{(22-24.2655)^2}{24.2655} + \cdots + \frac{(12-11.0669)^2}{11.0669} \\
&= 2.9797
\end{aligned}
$$
The critical value at significance level $\alpha = 0.05$ is $\chi^2_{0.05} (5) = 11.071 > q_6$
Hence, we fail to reject $H_0$
So exponential distribution with $\theta =20$ is good fit
## Goodness-of-fit with Unknown Parameters
To assess whether a sample comes from the distribution $F$ with unknown parameter $\theta \in \Omega$,
1. Partition the support 取值范围 of $F$ into $k$ intervals $\{A_i, i = 1,\cdots, k\}$
	- Under $H_0: X\sim F$,  $(Y_{1}, \cdots, Y_{k})^T \sim \text{Multinomial}(n, p_{1}(\theta), \cdots, p_{k}(\theta))$, with $p_i(\theta) = \Pr(X\in A_i; X\sim F)$
> [!note]
> - 把分布 $F$ 的取值范围（support，支持集）切成 $k$ 个互斥穷尽的小区间 $A_1,\ldots,A_k$
> - 数每个区间落了多少次观察，得到频数向量 $(Y_1,\ldots,Y_k)$ ——它服从多项分布
> - 但注意概率 $p_i(\theta)$ 是参数 $\theta$ 的函数，不是一个固定数字，因为 $\theta$ 还未知。
2. Find MLE $\hat \theta$
3. Validate $np_i(\hat \theta) \ge 5$, otherwise combine the intervals with $np_i (\hat \theta) < 5$
4. Under $H_0: X\sim F$,
$$
Q_{k}(\hat{\theta}) = \sum^k_{i=1} \frac{[Y_{i} - np_{i}(\hat \theta)]^2}{np_{i}(\hat{\theta})} \overset{\text{approx}}{\sim} \chi^2(k-1-d)
$$
	- $d$: no. of unknown parameter to estimate
		- If $F$ is Poisson distribution with unknown $\lambda \Rightarrow d=1$
		- If $F$ is normal distribution with unknown mean $\mu$ & variance $\sigma^2 \Rightarrow d=2$
#### Example
> Let $X$ denote the number of alpha particles emitted by barium-133 in one tenth of a second. The following 50 observations of $X$ were taken with a Geiger counter in a fixed position:
```
7  4  3  6  4  4  5  3  5  3
5  5  3  2  5  4  3  3  7  6
6  4  3 11  9  6  7  4  5  4
7  3  2  8  6  7  4  1  9  8
4  8  9  3  9  7  7  9  3 10
```
> We want to construct a test for the assumption that $X\sim \text{Poisson}(\lambda)$, $\lambda$ is unknown

The hypothesis are $H_{0}: X\sim \text{Poisson}(\lambda)$ versus $H_1: X\text{ doesn't follow Poisson distribution}$.

Partition the support of Poisson random variable into several subsets
$$
A_1 = \{0,1,2,3\}, \quad A_2 = \{4\}, \quad A_3 = \{5\}, \quad A_4 = \{6\}, \quad A_5 = \{7\}, \quad A_6 = \{8, 9, 10, \ldots\}
$$
Let $Y_i$, $i=1,2,\cdots, 6$ be frequency of observations falling into set $A_i$

MLE of $\lambda$ in $\text{Poisson}(\lambda)$ is $\hat \lambda = \bar X$
Hence, the realized sample mean is $\hat \lambda = \bar x = 5.4$

|                                   | $A_1$                                             | $A_2$                                | $A_3$ | $A_4$ | $A_5$ | $A_6$ |
| --------------------------------- | ------------------------------------------------- | ------------------------------------ | ----- | ----- | ----- | ----- |
| Probability $p_i(\hat{\lambda})$  | $\sum^3_{i=0} \frac{(5.4)^i}{i!}e^{-5.4} = 0.213$ | $\frac{(5.4)^4}{4!}e^{-5.4} = 0.160$ | 0.173 | 0.156 | 0.120 | 0.178 |
| Expectation $np_i(\hat{\lambda})$ | $50(0.213) = 10.65$                               | 8.00                                 | 8.65  | 7.80  | 6.00  | 8.90  |
| Frequency $Y_i$                   | 13                                                | 9                                    | 6     | 5     | 7     | 10    |
The realized value of $Q_6$
$$
\begin{aligned}
Q_{6} &= \sum^6_{i=1} \frac{[Y_{i} - np_{i}(\hat \lambda)]^2}{np_{i}(\hat \lambda)} \\
q_{6} &= \frac{(13-10.65)^2}{10.65} + \cdots + \frac{(10-8.90)^2}{8.90} \\
&= 2.763 \\
&< \chi^2_{0.05}(4) \\
&= 9.488
\end{aligned}
$$
We fail to reject $H_0$.
Thus, the sample is likely to come from Poisson distribution.

## Summary
- Null hypothesis $H_0:$ data follow specific distribution $F$ with parameter $\theta$
- Partition the support of $F$ into $k$ bins, $A_1, \cdots, A_k$
- Chi-square test statistics
$$
Q_{k} = \sum^k_{i=1} \frac{(O_{i} - E_{i})^2}{E_{i}} = \sum^k_{i=1} \frac{[Y_{i} - np_{i}(\hat \theta)]^2}{np_{i}(\hat \theta)}
$$
- $E_i \ge 5$ for all $i$
- Under $H_0$, 
$$
Q_{k} \overset{\text{approx}}{\sim} \chi^2(q), \quad q = \begin{cases}
k-1, \quad &\theta \text{ is known} \\
k-1-d, &\theta \text{ has $d$ unknown terms}
\end{cases}
$$
- Decision rules: Reject $H_0$ if $q_k > \chi^2_\alpha(q)$ or $p$-value $p=\Pr(Q_k > q_k) < \alpha$
