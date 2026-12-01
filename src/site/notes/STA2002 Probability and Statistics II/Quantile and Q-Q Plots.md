---
{"dg-publish":true,"permalink":"/sta-2002-probability-and-statistics-ii/quantile-and-q-q-plots/","created":"2026-11-22T00:48:06.604+08:00","updated":"2026-12-01T15:13:51.795+08:00","dg-note-properties":{}}
---


## Quantile
> [!important]
> The $p$-th quantile / 100 $p$-th percentile of  a distribution with CDF $F$ is the value $\pi_p$ s.t. 
> $$F(\pi_{p}) = \Pr(X\le \pi_{p}; X\sim F) = p$$

The critical value $z_\alpha$ is the $(1-\alpha)$-th quantile of a standard normal distribution

| 记号          | 含义                                |
| ----------- | --------------------------------- |
| $z_{0.05}$  | $\Pr(Z>z_{0.05})=0.05$，即 0.95 分位数 |
| $z_{0.025}$ | 0.975 分位数                         |
| $z_{0.5}$   | 0.5 分位数 = 中位数                     |
| $z_{1-p}$   | $p$ 分位数                           |

Consider the $p$-th quantile of $X$, where $X\sim N(\mu, \sigma^2)$
$$
\begin{aligned}
p &= \Pr(X \le \pi_{p})  \\
&= \Pr\left\{ Z\le \frac{\pi_{p} - \mu}{\sigma}; Z \sim N(0,1) \right\} \\
\frac{\pi_{p} - \mu}{\sigma} &= z_{1-p} \\
\pi_{p} &= \boxed{\sigma \cdot z_{1-p}  + \mu}
\end{aligned}
$$
When CDF is known, the quantile is
$$
\begin{aligned}
F(\pi_{p}) &= p  \\
\Rightarrow \pi_{p} &= F^{-1}(p)
\end{aligned}
$$
### Sample Quantile
Given a sample / observed data without knowing the distribution,
Recall $F(X_{(k)}) \sim \text{Beta}(k, n-k+1)$,
$$
\begin{aligned}
\mathbb E[ F(X_{(k)})] &= \frac{k}{n+1} \\
x_{(k)} &\approx F^{-1}\left( \frac{k}{n+1} \right)
\end{aligned}
$$
A good & natural estimate for $\pi_\frac{k}{n+1}$ is $x_{(k)}$
$$
\hat{\pi}_{k/(n+1)} = x_{(k)}
$$

For any $p \in \left[ \frac{1}{n+1} , \frac{n}{n+1}\right]$, let $k = \lfloor p(n+1) \rfloor$, then
$$
\frac{k}{n+1}\le p \le \frac{k+1}{n+1}
$$
Consider the linear interpolation 线性插值 between $\hat \pi_\frac{k}{n+1} = x_{(k)}$ and $\hat\pi_\frac{{k+1}}{n+1} = x_{(k+1)}$
> [!note]
> 把两个锚点 $\left(\hat \pi_\frac{k}{n+1} = x_{(k)}, \hat\pi_\frac{{k+1}}{n+1} = x_{(k+1)}\right)$ 用一条直线段连起来，线段上的点就是"中间那些 $p$"的估计值。
> 
> 用"两点式"或"斜率相等"写出方程，解出 $\hat\pi_p$ 就得最终定义公式。

> [!tip]
> 过 $A\big(\frac{k}{n+1},x_{(k)}\big)$ 和 $B\big(\frac{k+1}{n+1},x_{(k+1)}\big)$ 两点画直线，线上任意一点都满足"斜率相等"。


$$
\begin{aligned}
\underbrace{\frac{\hat\pi_p-x_{(k)}}{p-\frac{k}{n+1}}}_{\text{A 到目标点的斜率}}&=\underbrace{\frac{x_{(k+1)}-x_{(k)}}{\frac{k+1}{n+1}-\frac{k}{n+1}}}_{\text{A 到 B 的斜率}} \\
\frac{\hat\pi_{p} - x_{(k)}}{p-\frac{k}{n+1}} &= \frac{x_{(k+1)} - x_{(k)}}{\frac{1}{n+1}} \\
\frac{\hat\pi_{p} - x_{(k)}}{p-\frac{k}{n+1}} &= (n+1)(x_{(k+1)} - x_{(k)})  \\
\hat\pi_{p} - x_{(k)} &= \left( p - \frac{k}{n+1} \right)(n+1)(x_{(k+1)} - x_{(k)}) \\
&= \frac{p(n+1)-k}{n+1}(n+1)(x_{(k+1)} - x_{(k)}) \\
&= [p(n+1) - k](x_{(k+1)} - x_{(k)}) \\
\hat \pi &= \boxed{x_{(k)} + [p(n+1) - k](x_{(k+1)} - x_{(k)})}
\end{aligned}
$$

> [!important]
> The $p$-th sample quantile is defined as 
> $$
> \hat \pi = x_{(k)} + [p(n+1) - k][x_{(k+1)} - x_{(k)}],
> $$
> where $k = \lfloor p(n+1) \rfloor$ and $p \in \left[ \frac{1}{n+1} , \frac{n}{n+1}\right]$

$$
\hat\pi_p=
\begin{cases}

x_{(1)}, & p<\dfrac{1}{n+1}\\[6pt]

x_{(k)}+\big[p(n+1)-k\big]\big(x_{(k+1)}-x_{(k)}\big), & \dfrac{1}{n+1}\le p\le\dfrac{n}{n+1},\ k=\lfloor p(n+1)\rfloor\\[10pt]

x_{(n)}, & p>\dfrac{n}{n+1}

\end{cases}
$$
Consider the median $\pi_{1/2}$,
- When $n$ is odd and $p=\frac{1}{2}$, then $p(n+1) = \frac{n+1}{2}$ is integer
$$
\hat \pi_{\frac{1}{2}} = X_{\left( \frac{n+1}{2} \right)}
$$
- When $n$ is even and $p=\frac{1}{2}$, then $k=\lfloor p(n+1) \rfloor = \left\lfloor  \frac{n+1}{2}  \right\rfloor = \frac{n}{2}$
$$
\hat \pi_{\frac{1}{2}} = \frac{X_{\left( \frac{n}{2} \right)}  + X_{\left( \frac{n}{2} + 1 \right)}}{2}
$$

In summary,
$$
\hat \pi_{\frac{1}{2}} = \begin{cases}
X_{\left( \frac{n+1}{2} \right)}, \quad &n= 2k+1  \\
\frac{X_{\left( \frac{n}{2} \right)}  + X_{\left( \frac{n}{2} + 1 \right)}}{2}, &n=2k
\end{cases}
$$
#### Example
> Compute sample quantile.

| i   | $x_{(i)}$ | $\frac{i}{n+1}$ |
| --- | --------- | --------------- |
| 1   | -3.9      | 1/6             |
| 2   | -2.0      | 2/6             |
| 3   | 1.7       | 3/6             |
| 4   | 7.3       | 4/6             |
| 5   | 11.7      | 5/6             |

$$
\begin{aligned}
k &= \lfloor 0.4(6) \rfloor \\
&= \lfloor 2.4 \rfloor \\
&= 2 \\
\hat \pi_{0.4} &= x_{(2)} + (0.4 \times 6 - 2)(x_{(3)} - x_{(2)}) \\
&= -2.0 + 0.4(1.7 + 2.0) \\
&= -0.52
\end{aligned}
$$
> [!note] Extended Discussion
> $$
> \begin{aligned}
> \mathbb E[F(X_{(k)})] &= \frac{k}{n+1} \\
> \mathbb E[X_{(k)}] &\ne F^{-1} \left( \frac{k}{n+1} \right)
> \end{aligned}
> $$
>> [!note]
>> - $\mathbb{E}[F(X_{(k)})]=\frac{k}{n+1}$ 是"概率的平均值是 $\frac{k}{n+1}$"；
>> - $\mathbb{E}[X_{(k)}]$ 是“数值的平均值”。
> > 
> > 把“平均后的概率”再翻译回数值，和“先把每个数值翻译回概率、再平均”，顺序不同，结果不同。
>> 
>> 期望不能穿过非线性函数，只有当线性函数，才可以得出 $\mathbb{E}[aX+b]=a\mathbb{E}[X]+b$
>> 如果函数并非线性，$\mathbb{E}[g(X)]\ne g[\mathbb{E}(X)]$
> 
> Then, sample quantile $\hat \pi_p$ may not be an unbiased estimator for $\pi_p$

> Let $X_1, X_2, X_3, X_4, X_5 \overset{i.i.d.}{\sim} \text{Exp}(1)$
> Show the sample median $X_{(3)}$ is not an unbiased estimator of $m=\pi_{\frac{1}{2}}$

For $\text{Exp}(1)$, the CDF and PDF of $X_i$ is
$$
\begin{aligned}
F(x) &= 1-e^{-x}, \quad x> 0 \\
f(x) &= e^{-x}
\end{aligned}
$$
$X_{(3)}$ is the median of $X_i$.
For $k=3, n=5$, the PDF of $X_{(3)}$ is 
$$
\begin{aligned}
f_{X_{(3)}}(x) &= \frac{5!}{2!(2!)} (1-e^{-x})^2 (e^{-x})^2 e^{-x} \\
&= 30(1-2e^{-x} + e^{-2x}) e^{-3x} \\
&= 30(e^{-3x} - 2e^{-4x} + e^{-5x}) \\
\mathbb E[X_{{(3)}}] &= \int^\infty_{0} x\cdot 30(e^{-3x} - 2e^{-4x} + e^{-5x}) \ dx \\
&= 30\left[ \int^\infty_{0} xe^{-3x} dx -2\int^\infty_{0} xe^{-4x} dx + \int^\infty_{0} xe^{-5x}\right] \\
\text{Recall } \int^{\infty}_{0}x e^{-ax} dx &= \frac{1}{a^2}, \quad a>0 \\
\mathbb E[X_{(3)}] &= 30\left[ \frac{1}{3^2} -\frac{2}{4^2} + \frac{1}{5^2}  \right] \\
&= \frac{47}{60}
\end{aligned}
$$
True population median of $\text{Exp}(1)$ is
$$
\begin{aligned}
F(m) &= 1-e^{-m} \\
1-e^{-m} &= \frac{1}{2} \\
m &= \ln(2) \\
&\approx 0.69
\end{aligned}
$$

> [!tip]
> 中位数的定义：$F(m) = \frac12$（一半概率在左边）

Therefore, the sample median $X_{(3)}$ is a biased estimator for $m$

## Q-Q Plots
Given a sample $\{ x_1, \cdots, x_n\}$, we suspect whether they are coming from a common distribution, e.g. normal, exponential, gamma distribution.

Recall if $X_1, \cdots, X_n \overset{i.i.d.}{\sim} F$, then
$$
\begin{aligned}
F(X_{(i)}) &\sim \text{Beta}(i, n-k+1) \\
\mathbb E[F(X_{(i)})] &= \frac{i}{n+1} 
\end{aligned}
$$
> [!note]
> $F$ 就是 CDF 的记号，数据来自分布 $F$ 是指数据服从某个以 $F$ 为 CDF 的概率分布。
> 
> $F(x) = P(X \le x)$，即随机变量 $X$ 取值不超过 $x$ 的概率。
> 输入一个数，输出一个 $[0,1]$ 之间的概率

If the sample comes from distribution $F$, then the scatter plot of the pairs $\left( F(X_{(i)}), \frac{i}{n+1} \right)$ should be closed to line $y=x$
$$\left(\ \underbrace{F(x_{(i)})}_{\text{实际观测的“概率位置”}}\ ,\quad \underbrace{\frac{i}{n+1}}_{\text{理论期望的“概率位置”}}\ \right), \quad i = 1, \dots, n$$

- **横坐标 $F(x_{(i)})$：** 数据实际给出的概率值；
- **纵坐标 $\frac{i}{n+1}$：** 如果数据完美服从 $F$，第 $i$ 小的点“应该”在的概率位置。

In reality, we apply $F^{-1}$ on these pairs and draw the scatter plots of 
$$\left(\ \underbrace{x_{(i)}}_{\text{Sample quantile 样本分位数}}\ ,\quad \underbrace{F^{-1}\!\left(\frac{i}{n+1}\right) = \pi_{\frac{i}{n+1}}}_{\text{Theoretical quantile 理论分位数}}\ \right)_{i=1}^{n}$$
> [!tip]
> 直接画 $\left(F(x_{(i)}), \frac{i}{n+1}\right)$ 有一个实际困难：你得先知道并指定 $F$ 才能算 $F(x_{(i)})$
> 
> 而且这种图不便于对比不同分布。




> [!note] Summary
> - Theoretical $p$-th quantile:
> $$ F(\pi_{p}) = \Pr(X\le\pi_{p}; X\sim F) = p $$
> - Sample $p$-th quantile:
> $$ \hat \pi_{p} = x_{(k)} + [p(n+1) - k](x_{(k+1)} - x_{(k)}) $$
> where $k = \lfloor p(n+1) \rfloor$
> - If Q-Q plot between sample quantiles of observed data & theoretical quantiles of a distribution is closed to diagonal line $y=x$, then the data is likely to follow the assumed distribution.




