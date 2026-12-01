---
{"dg-publish":true,"permalink":"/sta-2002-probability-and-statistics-ii/distribution-free-confidence-interval/","created":"2026-12-01T14:39:30.229+08:00","updated":"2026-12-01T21:38:35.120+08:00","dg-note-properties":{}}
---


## CI for Median
For a random sample, $X_1, \cdots, X_n \overset{i.i.d.}{\sim} F$, where $F$ is unknown continuous distribution with median $m$.

Confidence level of the interval $(X_{(1)}, X_{(n)})$ is $100\left( 1-\frac{1}{2^{n-1}} \right)\%$ for $m$
$$
\begin{aligned}
\Pr(X_{(1)} < m < X_{(n)}) &= 1-\Pr(X_{(1)} \ge m) - \Pr(X_{(n)} \le m) \\
&= 1-\underbrace{ \Pr(X_{1} \ge m, X_{2} \ge m, \cdots, X_{n} \ge m) }_{ \text{排除大于 $m$ 的数据} } -\underbrace{  \Pr(X_{1} \le m, X_{2} \le m, \cdots, X_{n} \le m) }_{ \text{排除小于 $m$ 的数据} } \\
&= 1- \prod^n_{i=1} \Pr(X_{i} \ge m) - \prod ^n_{i=1} \Pr(X_{i} \le m) \\
&= 1-0.5^n -0.5^n \\
&= 1-\frac{1}{2^{n-1}}
\end{aligned}
$$

Confidence level of the interval $(X_{(i)}, X_{(j)})$, $i<j$ is 
$$
\begin{aligned}
\Pr(X_{(i)} < m < X_{(j)}) &= \Pr(\text{at least $i$ and at most $j-1$ of $X_1, \cdots, X_n$ }<m) \\
&= \Pr(i\le W \le j-1) \\
&= \sum^{j-1}_{k=i} \binom{n}{k} \left( \frac{1}{2} \right)^n
\end{aligned}
$$
Hence, $W =$ number of $X_i < m$.
$$
\begin{aligned}
W &= \sum^n_{i=1} \mathbf 1 (X_{i} < m) \sim \text{Bin}\left(n, \frac{1}{2} \right)
\end{aligned}
$$
Approximate the distribution of $W$ by normal distribution using CLT.
$$
\begin{aligned}
W &\overset{\text{approx}}{\sim} N(\mu, \sigma^2) \\
\Pr(X_{(i)} < m < X_{(j)}) &= \Pr(i \le W \le j-1) \\
&= \Pr\left\{ \frac{i -\mu}{\sigma} < \frac{W-\mu}{\sigma} < \frac{(j-1) -\mu}{\sigma} \right\}  \\
&= \Pr\left\{ \frac{i - 0.5 -\mu}{\sigma} < \frac{W-\mu}{\sigma} < \frac{(j-1) + 0.5-\mu}{\sigma} \right\}\\
&= \Phi \left( \frac{j - 0.5 -\mu}{\sigma} \right) -  \Phi \left( \frac{i - 0.5-\mu}{\sigma} \right)
\end{aligned}
$$
> [!note]
> As binomial distribution is discrete distribution, hence we need to do half-unit correction when approximating $W$ by normal distribution.
## CI for Other Quantiles
Consider other quantile $\pi_p$
Let $W$ be the no. of $X_i < \pi_p$ 
$$
\begin{aligned}
X_{i} &\overset{i.i.d.}{\sim} F \\ 
\Pr(X_i < \pi_p) &= p \\
W &= \sum^n_{i=1} \mathbf 1(X_{i} < \pi_{p}) \sim \text{Bin}(n,p)
\end{aligned}
$$
The confidence level of the confidence interval $(X_{(i)}, X_{(j)})$ is 
$$
\begin{aligned}
\Pr(X_{(i)} < \pi_{p} < X_{(j)}) &= \Pr(\text{at least $i$ and at most $j-1$ of } X_{1}, \cdots, X_{n} < \pi_{p}) \\
&= \Pr(i \le W \le j-1) \\
&= \sum^{j-1}_{k=i} \binom{n}{k} p^k (1-p)^{n-k} \\
W&\overset{\text{approx}}{\sim} N(np, np(1-p)) \\ \\

\Pr(X_{(i)} < \pi_{p} < X_{(j)}) &= \Pr(i \le W \le j-1) \\
&= \Pr(i-0.5 \le W \le j-1+0.5) \\
&= \Pr\left\{ \frac{i-0.5 -np}{\sqrt{ np(1-p) }} \le \frac{W-np}{\sqrt{ np(1-p) }} \le \frac{j-0.5 - np}{\sqrt{ np(1-p) }} \right\} \\
&= \Phi\left( \frac{j-0.5-np}{\sqrt{ np(1-p) }} \right) - \Phi\left( \frac{i-0.5-np}{\sqrt{ np(1-p) }} \right)
\end{aligned}
$$

#### Example
> You are a data analyst for a mid-sized tech company located in a metropolitan area. 
> HR wants to understand employee commute patterns ... You collected the daily one-way commute time (in minutes) for 16 randomly selected employees. 
> 
> We collect a sorted sample of 16 commute times (in minutes): $$13.3, 17.4, 20.7, 27.6, 28.8, 29.6, 35.8, 38.2, 41.1, 42.2, 43.8, 50.4, 50.6, 72.0, 78.1, 84.7$$
> Estimate the 30-th percentile $\pi_{0.3}$ of commute time, 
> Compute the confidence level of the interval $(x_{(2)},x_{(9)})=(17.4,41.1)$.

$$
\begin{aligned}
n &= 16 \\
p &= 0.3 \\
k &= \lfloor p(n+1)\rfloor  \\
&= \lfloor 17(0.3)\rfloor \\
&= 5 \\
\hat \pi_{0.3} &= x_{(5)} + [17(0.3)-5](x_{(6)} - x_{(5)}) \\
&= 28.8 + 0.1(29.6-28.8) \\
&= 28.88
\end{aligned}
$$
Thus, about 70% employees have commute time above 28.88 minutes

Denote the number of commute time less than $\pi_{0.3}$ by $W$.
The confidence level of $(x_{(2)},x_{(9)})$ is
$$
\begin{aligned}
\Pr(X_{(2)} \le \pi_{0.3} \le X_{(9)}) &= \Pr(2 \le W \le 9-1) \\
&= \Pr(2 \le W \le 8)
\end{aligned}
$$
By CLT,
$$
\begin{aligned}
\mu &= 16(0.3) \\
&= 4.8 \\
\sigma^2 &= 4.8(1-0.3) \\
&= 3.36 \\
W &\overset{\text{approx}}{\sim} N(4.8, 3.36) \\
\Pr(2 \le W \le 8)&= \Pr(2-0.5 \le W \le 8+0.5) \\
&=  \Pr(1.5 \le W \le 8.5) \\
&= \Pr \left\{ \frac{1.5-4.8}{\sqrt{3.36}} \le \frac{W-4.8}{\sqrt{ 3.36 }} \le \frac{8.5-4.8}{\sqrt{ 3.36 }}  \right\} \\
&= \Pr \left\{ -1.8 \le \frac{W-4.8}{\sqrt{ 3.36 }} \le 2.019 \right\} \\
&= \Phi(2.019) - \Phi(-1.8) \\
&= 0.9423
\end{aligned}
$$
The 30th percentile of commute times has an approximate probability of 94.23% to lie between 17.4 and 41.1 minutes.
## Summary
- **Point estimator:** 
$$
\hat \pi_{p} = X_{(a)} + [p(n+1)-a](X_{(a+1)} - X_{(a)})
$$
	for $a = \lfloor p(n+1) \rfloor$
- **Interval estimation:** $(X_{(i)}, X_{(j)})$ is CI for $\pi_p$ with confidence level $\Pr(i \le W \le j-1)$
- $W = \sum^n_{i=1} \mathbf 1(X_{i} < \pi_{p}) \sim \text{Bin}(n,p)$ or $W \approx N(np, np(1-p))$
