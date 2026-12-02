---
{"dg-publish":true,"permalink":"/sta-2002-probability-and-statistics-ii/sign-test-wilcoxon-signed-rank-test/","created":"2026-12-01T21:15:50.495+08:00","updated":"2026-12-02T20:22:25.082+08:00","dg-note-properties":{}}
---


Sign Test and Wilcoxon Signed Rank Test are 2 kinds of distribution-free hypothesis testing
## Sign Test
Given random sample $X_1, \cdots, X_n$ from continuous distribution with median $m$.
Test for median $m$ against either
- $H_1: m>m_0$ or
- $H_1: m < m_0$ or
- $H_1: m \ne m_0$
Sign test counts the num. of $X_i$ that favour $H_1$
> [!note]
> 检验对象是 median $m$ ，不是 sample mean $\bar x$
> 
> 中位数对分布形状无偏好，代价是没有 $\bar X$ 那样好用的精确分布

#### Example
> Let $X$ denote the length of time in seconds between two calls entering a call center. 
> Let $m$ be the median of time intervals. 
> Based on a sample of 20 observations, 
> $$6.8, 5.7, 6.9, 5.3, 4.1, 9.8, 1.7, 7.0, 2.1, 19.0, 18.9, 16.9, 10.4, 44.1, 2.9, 2.4, 4.8, 18.9, 4.8, 7.9$$
> We would like to test $H_0:m=6.2$ vs $H_1:m<6.2$ at significance level $\alpha=0.05$.

Denote the number of time intervals less than 6.2 by $W$.
$$
W = \sum^{20}_{i=1} \mathbf 1(X_{i} < 6.2)
$$
Under $H_0$, $m=6.2$ is median so $\Pr(X < 6.2) = \frac{1}{2}$
$$
W \sim \text{Bin}\left( 20, \frac{1}{2} \right)
$$
Based on counting, the realized value is $w= 9$
As large value of $W$ favour $H_1$, so the $p$-value is $\Pr(W\ge 9; H_0)$
> [!note]
> 如果 $W$ 的值很大，就说明数据更支持 $H_1$
> $p$-value 的通用公式是：在 $H_{0}$ 成立的前提下，出现“和观察值一样极端、甚至更极端（朝 $H_1$ 方向 = $W$ 比观察值更大，即 $\Pr(W \ge w) = \Pr(W\ge 9)$）”的概率。

$$
\begin{aligned}
\Pr(W\ge 9; H_{0}) &=\Pr\left\{ W\ge 9; W\sim \text{Bin}\left( 20, \frac{1}{2} \right) \right\} \\
&= 1-\Pr(W \le 8) \\
&= 1-\sum^8_{k=0} \binom{20}{k} \left( \frac{1}{2} \right)^{20} \\
&= 0.748 \\
&> 0.05
\end{aligned}
$$
Hence, we fail to reject $H_0$ at level 5%.
### Type I Error of Sign Test
For the hypothesis test for the median
$$
H_{0}:m=7.2 \text{ versus } H_{1}: m\ne 7.2
$$
The critical region is 
$$
C = \{(x_{1}, \cdots, x_{n}) | w\le 5 \text{ or } w\ge 15 \}
$$
Under $H_0$,
$$
W \sim \text{Bin}\left( 20, \frac{1}{2} \right)
$$
The prob. of type I error is 
$$
\begin{aligned}
\Pr(W \in C; H_{0}) &= \Pr(W \le 5 \text{ or } W \ge 15; H_{0}) \\
&= \Pr\left\{ W\le 5; W\sim \text{Bin}\left( 20, \frac{1}{2} \right) \right\}  + \Pr\left\{ W\ge 15; W \sim \text{Bin}\left( 20, \frac{1}{2} \right) \right\} \\
&= \sum^5_{k=0}\binom{20}{k} \left( \frac{1}{2} \right)^{20} + 1-\Pr(W \le 14) \\
&= \sum^5_{k=0}\binom{20}{k}\left( \frac{1}{2} \right)^{20} + 1 - \sum^{14}_{k=0}\binom{20}{k}\left( \frac{1}{2} \right)^{20} \\
&= 0.0414
\end{aligned}
$$
## Wilcoxon Signed Rank Test
In sign test, the test statistic is the num. of $X_i$ less than median under null hypothesis
> [!note]
> 符号检验的思路非常朴素：如果 $m_0$ 真的是中位数，那么数据应该大约一半比它大、一半比它小。

$$
W=\sum^n_{i=1} \mathbf 1(X_{i} < m_{0})
$$
Sign test only consider the sign of the difference between $X_i$ & $m_0$ but ignore the magnitude of the difference
Wilcoxon signed rank test considers both the sign & magnitude of the difference between $X_i$ & $m_0$

> [!note]
> 符号检验只看数据“偏大还是偏小”（方向）
> Wilcoxon 符号秩检验（Wilcoxon Signed Rank Test）则同时看“偏大偏小的方向 + 偏了多少（差距大小）”

- **Assumption:** $X_1, \cdots, X_n$ are i.i.d. random samples from a symmetric & continuous distribution with median $m$

> [!note]
> - **Continuous：** 保证 $X_i \neq m_0$、且绝对值不会相等（即并列排名不会出现）。 
> - **Symmetric：** 对称分布的中位数 = 对称中心，所以“检验中位数”等价于“检验对称中心”，$X_i - m_0$ 在 $H_0$ 下正负机会均等、且大小的分布也对称。
- **Null hypothesis:** $H_0:m=m_ 0$, where $m_0$ is a given constant
To build test statistics, 
$$
\text{sign}(z) = \begin{cases}
1, \quad &z>0 \\
-1, &z<0
\end{cases}
$$
1. Rank abs. values $|X_1 - m_0|, |X_2 - m_0|, \cdots, |X_n - m_0|$ in ascending order
	- Denote rank of $|X_k - m_0|$ by $R_k$
2. For each $R_k$, associate the sign of difference $X_k - m_0$:
$$
\begin{cases}
X_{k} - m_{0} > 0&\Rightarrow R_{k}\\
X_{k} - m_{0} <0 &\Rightarrow -R_{k}
\end{cases}
$$
	- **Sign rank:** $\text{sign}(X_k - m_0) \cdot R_{k}$
- Construct Wilcoxon signed rank statistic $W$
$$
W:= \sum^n_{k=1} \text{sign}(X_{k} - m_{0}) \cdot R_{k}
$$
#### Example
> Suppose the lengths of $n=10$ sunfish are 
> $$5.0, 3.9, 5.2, 5.5, 2.8, 6.1, 6.4, 2.6, 1.7, 4.3$$
> We shall test $H_0:m=3.7$ against $H_1:m>3.7$.


|     | $x_k - m_0$ | $\vert x_k - m_0\vert$ | Ranks | Signed ranks |
| --- | ----------- | ---------------------- | ----- | ------------ |
| 5.0 | 1.3         | 1.3                    | 5     | 5            |
| 3.9 | 0.2         | 0.2                    | 1     | 1            |
| 5.2 | 1.5         | 1.5                    | 6     | 6            |
| 5.5 | 1.8         | 1.8                    | 7     | 7            |
| 2.8 | -0.9        | 0.9                    | 3     | -3           |
| 6.1 | 2.4         | 2.4                    | 9     | 9            |
| 6.4 | 2.7         | 2.7                    | 10    | 10           |
| 2.6 | -1.1        | 1.1                    | 4     | -4           |
| 1.7 | -2          | 2                      | 8     | -8           |
| 4.3 | 0.6         | 0.6                    | 2     | 2            |

The realized Wilcoxon signed rank statistic is 
$$
\begin{aligned}
w &= 5+1+6+7-3+9+10-4-8+2  \\
&= 25
\end{aligned}
$$
### Null Distribution of $W$
Consider $V = \sum^n_{k=1} V_k$, where
- $v_1, \cdots, v_k, \cdots, v_{n}$ are independent, and
$$
v_{k} = \begin{cases}
k, \quad &\text{with prob. } = \frac{1}{2} \\
-k &\text{with prob. } = \frac{1}{2}
\end{cases}
$$
- $V$ is sum of integer $1,2,\cdots, n$, each of which independently received their pos. / neg. signs
The distribution of $W$ under $H_0$ is same as $V$
- $W$ is sum that contains the integers $1,2, \cdots, n$, each with a pos. / neg. sign （跟 $V$ 一样）
- The assignments of these $n$ signs are independent as $X_1, \cdots, X_n$ are mutually independent
- Under $H_0$, both the prob. of pos. / neg. sign are $\frac{1}{2}$

> [!note]
> **动机**
> 要查 $p$ 值，我们必须知道：如果 $H_0$ 是真的，$W$ 通常会落在哪、极端到什么程度算罕见？
>  这就需要 $W$ 在 $H_0$ 下的概率分布（null distribution，零分布）。
> 
> 难点在于：$W$ 是数据的函数，数据来自未知总体 $F$，看起来分布会随 $F$ 改变。
> 
> Wilcoxon 检验的妙处在于：秩把数据的信息压缩成了 $1 \sim n$ 的整数，而符号在 $H_0$ 下退化成 fair coin，于是总体 $F$ 的具体形状被“洗掉”了。

> [!important] **Lyapunov's Central Limit Theorem**
>> [!note]
>> 最常见的 CLT 要求 $X_1,\dots,X_n$ 独立同分布（i.i.d.）。但我们的 $V_1,\dots,V_n$ 虽然独立，却不同分布
>> 
>> $V_1$ 只能取 $\pm 1$，$V_2$ 取 $\pm 2$ ……方差一个比一个大。
>> 
>> Lyapunov CLT 放宽了“同分布”的要求：只要每个都有有限的均值、方差，以及稍高阶的矩 （moment），标准化后的和就趋于标准正态。
> 
> Let $X_1, \cdots, X_n$ be independent random variables with
> - Finite means $\mathbb E(X_k) = \mu_k$
> - Finite variance $Var(X_k) = \sigma^2_k$
> - Finite $(2+\delta)$-th moments for some $\delta >0$
> $$
> \frac{T_{n}}{s_{n}} = \frac{\sum^n_{k=1} (X_{k} - \mu_{k})}{\sqrt{ \sum^n_{k=1} \sigma^2_{k} }} \overset{d}{\to} N(0,1)
> $$
> where $s^2_n  = \sum^n_{k=1} \sigma^2_k, \quad T_n = \sum^n_{k=1} (X_k - \mu_k)$

The distribution of $V$,
- For each $v_k$,
$$
\begin{aligned}
\mathbb E(v_{k}) &= 0 \\
Var(v_{k}) &= k^{2} \\
\underbrace{ \mathbb E(v_{k}^3) }_{ \text{third moment} } &= 0
\end{aligned}
$$
	- 3 conditions of Lyapunov's CLT hold
- We have
$$
\begin{aligned}
T_{n} &= \sum^n_{k=1} [v_{k} - \mathbb E(v_{k})]  \\
&= \sum^n_{k=1}v_{k} \\
&=V \\
s_{n}^2 &= \sum^n_{k=1}Var(v_{k}) \\
&= \sum^n_{k=1} k^2 \\
&= \frac{n(n+1)(2n+1)}{6}
\end{aligned}
$$
- Under $H_0$, 
$$
\frac{W}{\sqrt{ \frac{n(n+1)(2n+1)}{6} }} \overset{\text{approx}}{\sim} N(0,1)
$$
As the step of $W$ is 2, apply whole-unit correction for $W$
> [!note]
> $W = \sum \pm k$，把某一项 $+k$ 翻成 $-k$，总和改变 $2k$ —— 永远是偶数变化。
> 
> 所以 $W$ 的可能取值不是“每隔 1”，而是“每隔 2”排成一列（且奇偶性固定）。
> 格子间距从 1 变成 2，修正量就从半个单位 （half-unit correction）变成整个单位（whole-unit correction）。


$$
\Pr(W \le k) \approx \Phi\left( \frac{k+1}{\sqrt{ \frac{n(n+1)(2n+1)}{6} }} \right)
$$
#### Example
In previous example, consider the test $H_0:m=3.7$ against $H_1:m>3.7$.
$$
\begin{aligned}
n &= 10 \\
\frac{n(n+1)(2n+1)}{6} &= 385 \\
W &\overset{\text{approx}}{\sim} N(0, 385)
\end{aligned}
$$
As large values of $W$ favors $H_1$, the $p$-value is 
$$
\begin{aligned}
\Pr(W \ge 25; H_{0}) &= 1-\Pr(W \le 23; H_{0}) \\
&\approx 1-\Phi\left( \frac{24}{\sqrt{ 385 }} \right) \\
&= 0.11
\end{aligned}
$$
Hence, we fail to reject $H_0$ at 5% significance level.
> [!note]
> 因为 $n=10$ 时 $W$ 的所有可取值都是奇数（步长为 2），24 根本不是 $W$ 能取到的值，所以事件 $\{W \le 24\}$ 和 $\{W \le 23\}$ 是同一个事件，写 23 或 24 精确概率上没区别。
> 
> 但 Lecture PPT 写 23（25 以下最大的可取值），因为接下来的连续性修正规则是“可取值 $k$ → 边界 $k+1$”：$23 + 1 = 24$，正好得到 $\Phi\left( \frac{24}{\sqrt{385}} \right)$。
> 
> 如果先写 24 再机械地套“$k+1$”，就会变成 $\Phi\left( \frac{25}{\sqrt{385}} \right)$，把修正做了两次，$p$ 值算错。

### Data with Ties
The sample is assumed to follow continuous distribution, so theoretically no same data point appears more than once
But it does happen in practice

When there is a tie, 
- If $x_k = m_0$, delete these data & test with reduced sample size 
	- 因为 difference 为 0，既不能算正也不能算负，没有信息
- If $|x_k - m_0| = |x_j - m_0|$ for $k\ne j$, assign the average of corresponding ranks to each observation

> [!note]
> 取平均秩的好处：所有秩的总和不变，仍然是 $\frac{n(n+1)}{2}$

#### Example
> Let $m$ be the median of a symmetric continuous distribution. 
> Consider the hypothesis test $H_0:m=160$ vs $H_1:m>160$. 
> We take a random sample of size $n=16$: 
> $$176.9, 158.3, 152.1, 158.8, 172.4, 169.8, 159.7, 161.2, 156.6, 174.5, 184.4, 165.2, 147.8, 177.8, 160.0, 160.0$$
> Compute the realized value of Wilcoxon signed rank statistic and conclude the test at significance level $\alpha=0.05$. 

Note: Two observations equal 160.0 (equal to $m_0$), and $\lvert158.8-160\rvert=\lvert161.2-160\rvert=1.2$ (tie in absolute differences).
1. Remove observations with $x_k = m_0 \to$ Delete 2 observations, $n=14$
2. Compute absolute difference $|x_k - 160|$, sort and assign ranks

| $x_k$ | $x_k - 160$ | $\vert x_k - 160\vert$ | Rank                  | Signed rank |
| ----- | ----------- | ---------------------- | --------------------- | ----------- |
| 176.9 | 16.9        | 16.9                   | 12                    | 12          |
| 158.3 | -1.7        | 1.7                    | 4                     | -4          |
| 152.1 | -7.9        | 7.9                    | 7                     | -7          |
| 158.8 | -1.2        | 1.2                    | $\frac{2+3}{2} = 2.5$ | -2.5        |
| 172.4 | 12.4        | 12.4                   | 10                    | 10          |
| 169.8 | 9.8         | 9.8                    | 8                     | 8           |
| 159.7 | -0.3        | 0.3                    | 1                     | -1          |
| 161.2 | 1.2         | 1.2                    | $\frac{2+3}{2} = 2.5$ | 2.5         |
| 156.6 | -3.4        | 3.4                    | 5                     | -5          |
| 174.5 | 14.5        | 14.5                   | 11                    | 11          |
| 184.4 | 24.4        | 24.4                   | 14                    | 14          |
| 165.2 | 5.2         | 5.2                    | 6                     | 6           |
| 147.8 | -12.2       | 12.2                   | 9                     | -9          |
| 177.8 | 17.8        | 17.8                   | 13                    | 13          |
 
 The realized value of Wilcoxon signed-rank statistic is
 $$
 \begin{aligned}
 w &= 12-4-7-2.5+10+8-1+2.5-5+11+14+6-9+13 \\
 &= 48
 \end{aligned}
 $$
 Under $H_0$, $W \overset{\text{approx}}{\sim}N(0, \sigma^2_{W})$, where
$$
\begin{aligned}
\sigma^2_W &= \frac{14(14+1)(2\times 14+1)}{6} = 1015 \\
\sigma_{W} &= \sqrt{ 1015 } \\
&= 31.86
\end{aligned}
$$
Critical region for one-tailed test at $\alpha = 0.05$:
- Reject $H_0$ if $w\ge \underbrace{ z_{0.05} \cdot \sigma_w }_{ 1.645 \times 31.86 = 52.41 }$
Since $w < 52.41$, we fail to reject $H_0$ at 5% significance level
## Summary
- **Sign test**
	- **Assumption:** $X_i$ are i.i.d. random sample from unknown continuous distribution $F$
	- **Null distribution:** 
$$
W = \sum^n_{i=1} \mathbf 1(X_{i} < m_{0}) \sim \text{Bin}\left( n, \frac{1}{2} \right)
$$
- **Signed rank test (Wilcoxon test):**
	- **Assumption:** $X_i$ are i.i.d. random sample from unknown continuous & **symmetric** distribution $F$
	- **Null distribution:**
$$
W = \sum^n_{k=1} \text{sign}(X_{k} - m_{0}) \cdot R_{k} \overset{\text{approx}}{\sim}N\left( 0, \frac{n(n+1)(2n+1)}{6} \right)
$$
- **Data with ties**
	- Remove observations $x_k = m_0$ & adjust sample size
	- Assign average ranks to tied absolute differences