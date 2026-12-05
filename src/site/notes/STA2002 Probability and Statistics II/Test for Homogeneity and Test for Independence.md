---
{"dg-publish":true,"permalink":"/sta-2002-probability-and-statistics-ii/test-for-homogeneity-and-test-for-independence/","created":"2026-12-03T16:40:51.156+08:00","updated":"2026-12-05T20:04:31.109+08:00","dg-note-properties":{}}
---


## Test for Homogeneity
We want to test whether data collected from different groups follow the same distribution

Organize data from each group to follow multinomial distribution & test whether these multinomial distributions are equal

Assume $k$ independent groups & results are classified into $h$ mutually exclusive & exhaustive categories
- $p_{ij}$: Prob. of an observation from group $i$ falling into category $j$
- Homogeneity: Corresponding prob. associated with the $k$ independent multinomial distributions are equal
	- $H_0: p_{1 j} = p_{2 j} = \cdots = p_{kj}$ for $j=1,2,\cdots, h$ against $H_1: \text{all alternative possibilities}$
### Chi-square Test Statistic
Assume $k$ rows & $h$ columns in the contingency table
- **Observed frequency:** $O_{ij} = n_{ij}$, for $i=1,2,\cdots, k$ and $j= 1,2,\cdots, h$
	- Under $H_0$, $p_{ij} = p_{\cdot j}$ estimated by $\hat p_{\cdot j} = \frac{n_{\cdot j}}{n}$
- **Expected frequency:**  $E_{ij} = n_{i\cdot}\hat p_{\cdot j} = \dfrac{n_{i\cdot}n_{\cdot j}}{n}$
Discrepancy between observed & expected frequencies gives the chi-square test statistics
$$
Q = \sum^k_{i=1} \sum^h_{j=1} \frac{(O_{ij} - E_{ij})^2}{E_{ij}} \overset{\text{approx}}{\sim} \chi^2((k-1)(h-1))
$$
- For each row $i$, $(n_{i 1}, n_{i 2}, \cdots, n_{ih})$ follows multinomial distribution with degree of freedom $h-1$
Under $H_0: p_{1j} = p_{2j} = \cdots = p_{kj}$, for $j=1, \cdots, h$, need to solve $(h-1)$ unknown parameter $p_j$, and lose $h-1$ degree of freedom

- Degree of freedom: $k(h-1)-(h-1) = (k-1)(h-1)$
$$
Q\overset{\text{approx}}{\sim} \chi^2((k-1)(h-1))
$$
Reject $H_0$ at significance level $\alpha$ if 
- $q \ge \chi^2_{\alpha}((k-1)(h-1))$

The critical region is 
$$
C := \{ q\ge \chi^2_{\alpha} ((k-1)(h-1))\}
$$
The $p$-value is 
$$
p = \Pr(Q\ge q; H_{0}) \approx \Pr(Q\ge q; Q\sim \chi^2((k-1)(h-1)))
$$

#### Example
> In a health policy study, researchers recruited 100 male patients and 100 female patients from outpatient clinics across multiple hospitals. 
> Each participant was asked to indicate their preferred type of medical care: Chinese or Western.
> Do men and women have different preferences between Chinese and Western medical cares?

| Gender | Chinese              | Western             | Total               |
| ------ | -------------------- | ------------------- | ------------------- |
| Men    | $51\ (n_{11})$       | $49\ (n_{12})$      | $100\ (n_{1\cdot})$ |
| Women  | $70\ (n_{21})$       | $30\ (n_{22})$      | $100\ (n_{2\cdot})$ |
| Total  | $121\ (n_{\cdot 1})$ | $79\ (n_{\cdot 2})$ | $200\ (n)$          |
- $\{ n_{i 1}, n_{i 2}\}, i=1,2$ follow multinomial distribution with parameter $n_i$ and $(p_{i 1}, p_{i 2})$
$H_0:$ Men & women have the same preference distribution for medical care, that's $p_{11} = p_{21}, p_{12} =p_{22}$
Under $H_0$, let $p_1 = p_{11}=p_{21}$, s.t.
$$
n_{\cdot 1} = n_{11} + n_{21} \sim \text{Binomial}(n, p_{1})
$$
Row sums $n_{1\cdot}, n_{2\cdot}$ are pre-determined, column sums $n_{\cdot 1}, n_{\cdot 2}$ are random

Expected frequency for each cell is

| Gender | Chinese                                                                    | Western                                                                 | Total         |
| ------ | -------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------- |
| Men    | $E_{11} = \dfrac{n_{1\cdot}n_{\cdot 1}}{n} = \dfrac{100(121)}{200} =60.5$  | $E_{12} = \dfrac{n_{1\cdot}n_{\cdot 2}}{n} = \dfrac{100(79)}{200}=39.5$ | $n_{1\cdot}$  |
| Women  | $E_{21} = \dfrac{n_{2\cdot}n_{\cdot 1}}{n} = \dfrac{100(121)}{200} = 60.5$ | $E_{22} = \dfrac{n_{2\cdot}n_{\cdot 2}}{n} = \dfrac{100(79)}{200}=39.5$ | $n_{2\cdot }$ |
| Total  | $n_{\cdot 1}$                                                              | $n_{\cdot 2}$                                                           | $n$           |


| Cell          | Observed | Expected |
| ------------- | -------- | -------- |
| Men-Chinese   | 51       | 60.5     |
| Men-Western   | 49       | 39.5     |
| Women-Chinese | 70       | 60.5     |
| Women-Western | 30       | 39.5     |
The realized value of $Q$ is 
$$
\begin{aligned}
q &= \frac{(51-60.5)^2}{60.5} + \frac{(49-39.5)^2}{39.5} + \frac{(70-60.5)^2}{60.5} + \frac{(30-39.5)^2}{39.5} \\
&= 7.554
\end{aligned}
$$
The critical value at level 0.05 is $\chi^2_{0.05}(1) = 3.841$
As $H_1$ favour large value of $Q$, $q = 7.554 > \chi^2_{0.05}(1)$
Reject $H_0$ at significance level $\alpha = 0.05$

> Select, at random, 20 cars of each of three comparable major-brand models (Brand U, Brand V, Brand W). 
> They are driven many miles over very poor roads in a short time, and their failure times (in weeks) are recorded as follows:

| 品牌  | 失效时间（20 辆）                                                                     |
| --- | ------------------------------------------------------------------------------ |
| U   | 25, 31, 20, 42, 39, 19, 35, 36, 44, 26, 38, 31, 29, 41, 43, 36, 28, 31, 25, 38 |
| V   | 28, 17, 33, 25, 31, 21, 16, 19, 31, 27, 23, 19, 25, 22, 29, 32, 24, 20, 34, 26 |
| W   | 30, 22, 27, 35, 29, 24, 32, 26, 37, 21, 28, 25, 31, 23, 33, 27, 29, 30, 26, 34 |
> Based on the data, do the three brands have different distributions for the length of life under accelerated life testing? 
> Is one brand significantly better than the others?

As chi-square approximation needs $E_{ij} \ge 5$ for each cell, evenly separate 60 cars into 3 categories
Take 25.5 and 32.5 as two dividing marks and summarized the data into 3 intervals

| Brand | $A_1：[0,25.5)$ | $A_2：[25.5,32.5)$ | $A_3：[32.5,\infty)$ | Total |
| ----- | -------------- | ----------------- | ------------------- | ----- |
| U     | 4              | 6                 | 10                  | 20    |
| V     | 11             | 7                 | 2                   | 20    |
| W     | 5              | 11                | 4                   | 20    |
| Total | 20             | 24                | 16                  | 60    |
The homogeneity test gives the hypothesis 
- $H_0$: The 3 brands have the same distribution across intervals
- $H_1$: At least 1 brand has a different distribution

The expected frequencies are

| 品牌  | $A_1$ | $A_2$ | $A_3$ |
| --- | ----- | ----- | ----- |
| U   | 6.67  | 8.00  | 5.33  |
| V   | 6.67  | 8.00  | 5.33  |
| W   | 6.67  | 8.00  | 5.33  |
- The realized value of test statistic is
$$
\begin{aligned}
q &= \frac{(4-6.67)^2}{6.67} + \frac{(6-8)^2}{8} + \frac{(10-5.33)^2}{5.33} + \cdots + \frac{(4-5.33)^2}{5.33} \\
&= 12.55
\end{aligned}
$$
- The critical value is $\chi^2_{0.05}(4) = 9.48 \le q$
- Hence, we reject $H_0$ at significance level 0.05
- **Conclusion:** There is significant evidence that the three bands have different lifetime distributions. Brand U appears to be the most durable, while Brand V is the least.
## Test for Independence
Suppose a random experiment results in outcomes classified by 2 diff. attributes (e.g. height & weight)
- First attribute falls into only one of $k$ mutually exclusive & exhaustive events $A_1, \cdots, A_k$
- Second attribute falls into only one of $h$ mutually exclusive & exhaustive events $B_1, \cdots, B_h$

|                  | 同质性检验（Homogeneity）               | 独立性检验（Independence）   |
| ---------------- | -------------------------------- | --------------------- |
| 抽样方式             | $k$ 个组**分别**抽样（如招 100 男 + 100 女） | **一次**实验重复 $n$ 次，一份样本 |
| 行的含义             | 不同的**群体**（总体）                    | 同一群人的属性 A             |
| 行合计 $n_{i\cdot}$ | **事先固定**（设计决定）                   | **随机**（数据出来才知道）       |
| 检验的问题            | 各群体的分布是否相同                       | 两个属性是否相互独立            |
| 计算公式             | 完全相同                             | 完全相同                  |

The contingency table is 

|           | $B_1$        | $B_2$        | $\cdots$ | $B_h$         | Total        |
| --------- | ------------ | ------------ | -------- | ------------- | ------------ |
| $A_1$     | $y_{11}$     | $y_{12}$     | $\cdots$ | $y_{1h}$      | $y_{1\cdot}$ |
| $A_2$     | $y_{21}$     | $y_{22}$     | $\cdots$ | $y_{2h}$      | $y_{2\cdot}$ |
| $\vdots$  |              |              | $\ddots$ |               | $\vdots$     |
| $A_k$     | $y_{k1}$     | $y_{k2}$     | $\cdots$ | $y_{kh}$      | $y_{k\cdot}$ |
| **Total** | $y_{\cdot1}$ | $y_{\cdot2}$ | $\cdots$ | $y_{\cdot h}$ | $n$          |
- $p_{ij} = \Pr(A_i \cap B_j)$: The prob. of $A_i$ and $B_j$ occurring simultaneously
	- $\sum^h_{j=1} \sum^k_{i=1} p_{ij} = 1$
	- $\Pr(A_{i} \cap B_{j}) = \Pr(A_{i})\Pr(B_{j})$ if $A_i$ and $B_j$ are independent
- Denote $\Pr(A_i) = p_{i\cdot}$ & $\Pr(B_j) = p_{\cdot j}$
$$
\begin{aligned}
p_{i\cdot} &= \sum^h_{j=1} p_{ij} = \Pr(A_{i}) \\
p_{\cdot j} &= \sum^k_{i=1} p_{ij} = \Pr(B_{j})
\end{aligned}
$$
	- $\sum^k_{i=1} p_{i\cdot} = \sum^h_{j=1} p_{\cdot j} = 1$

Hypothesis for independence of two attributes: $H_0: p_{ij} = p_{i\cdot}p_{\cdot j}$ versus $H_1: \text{all alternative prob.}$
> [!note]
> 独立性的数学定义就是：联合概率 = 两个边缘概率的乘积。
> $$P(A_i \text{ 且 } B_j) = P(A_i) \times P(B_j)$$

Repeat the experiment $n$ times independently
- $Y_{ij}$: frequency of $A_i$ and $B_j$ occurring simultaneously 实际观测到的频数 
	- $\sum^h_{j=1} \sum^k_{i=1} Y_{ij} = n$
- $(Y_{11}, Y_{12}, \cdots, Y_{1h}, Y_{21}, \cdots, Y_{kh}) \sim \text{Multinomial}\big(n;\ p_{11}, p_{12}, \cdots, p_{kh}\big)$
- $\mathbb E(Y_{ij}) = np_{ij}$
> [!note]
> $np_{ij}$：如果独立，理论上“应该”出现的频数（expected frequency）
### Chi-square Test Statistic
Under $H_0, p_{ij} = p_{i \cdot} p_{\cdot j}$
The test statistics is 
$$
\begin{aligned}
Q&= \sum^h_{j=1} \sum^k_{i=1} \frac{(Y_{ij} - np_{ij})^2}{np_{ij}} \\
&= \sum^h_{j=1} \sum^k_{i=1} \frac{(Y_{ij} - np_{i\cdot}p_{\cdot j})^2}{np_{i\cdot}p_{\cdot j}}
\end{aligned}
$$
The expected frequency $E_{ij} = np_{ij}$ relies on unknown parameters  $(p_{1\cdot}, \ldots, p_{k\cdot})$ and $(p_{\cdot 1}, \ldots, p_{\cdot h})$

Under $H_0$, the MLE are
$$
\begin{aligned}
\hat p_{i\cdot} &= \frac{\sum^h_{j=1} y_{ij}}{n} = \frac{y_{i\cdot}}{n} \\
\hat p_{\cdot j} &= \frac{\sum^k_{i=1} y_{ij}}{n} = \frac{y_{\cdot j}}{n}
\end{aligned}
$$
Degree of freedom for $\{Y_{ij} \}^{j = 1,\cdots, h}_{i= 1,\cdots, k}$ is $(kh-1)$
> [!note]
> $\{Y_{ij}\}$ 一共有 $kh$ 个格子，但受一个约束：$\sum_{i,j} Y_{ij} = n$（总数固定）。
> 
> 所以只有 $kh - 1$ 个格子可以自由变动——最后一个格的值取决于其他格。
> 
> 例子： $2 \times 2$ 表中，知道前三个格子是 90、10、40，第四个必然是 $200 - 90 - 10 - 40 = 60$，没有自由。
- As $\sum^k_{i=1} p_{i \cdot} = 1$, $(k-1)$ unknown parameters in $(p_{1\cdot}, \ldots, p_{k\cdot})$ to estimate
- As $\sum^h_{j=1} p_{\cdot j} = 1$, $(h-1)$ unknown parameters in $(p_{\cdot 1}, \ldots, p_{\cdot h})$ to estimate

> [!note]
> 自由度 = (类别数 − 1) − (用数据估计的参数个数)
> 
> 每用一个估计量 $\hat{p}$ 替换公式里的未知真值 $p$，就损失一个自由度。


$$
\begin{aligned}
\text{df} &= \underbrace{(kh - 1)}_{\text{格子本身的自由度}} - \underbrace{[(k-1) + (h-1)]}_{\text{被估计参数吃掉的}}  \\
&= kh-1-k+1-h+1 \\
&= kh - k - h + 1  \\
&= (k-1)(h-1)
\end{aligned}
$$
Critical region with significance level $\alpha$:
$$
C:= \{q\ge \chi^2_{\alpha} ((k-1)(h-1)) \}
$$
As large value of $Q$ favour $H_1$,
$$
\text{$p$-value} \approx \Pr(Q\ge q; Q\sim \chi^2 ((k-1)(h-1)))
$$
#### Example
> The 400 undergraduate students in a random sample at a university were classified according to college enrollment and gender. 
> Based on data, please conclude whether or not the college in which a student enrolls is independent of the gender of that student at significance level $0.01$?

| Gender | Science | Engineering | Business | Medicine | Art | Total |
| ------ | ------- | ----------- | -------- | -------- | --- | ----- |
| Male   | 21      | 16          | 145      | 2        | 6   | 190   |
| Female | 14      | 4           | 175      | 13       | 4   | 210   |
| Total  | 35      | 20          | 320      | 15       | 10  | 400   |
The expected frequency is 

| Gender | Science                        | Engineering                 | Business | Medicine | Art  | Total |
| ------ | ------------------------------ | --------------------------- | -------- | -------- | ---- | ----- |
| Male   | $\frac{190(35)}{400} = 16.625$ | $\frac{190(20)}{400} = 9.5$ | 152      | 7.125    | 4.75 | 190   |
| Female | $\frac{210(35)}{400} = 18.375$ | 10.5                        | 168      | 7.875    | 5.25 | 210   |
| Total  | 35                             | 20                          | 320      | 15       | 10   | 400   |
- The realized value is 
$$
\begin{aligned}
q &= \frac{(21-16.625)^2}{16.625} + \frac{(16-9.5)^2}{9.5} + \cdots + \frac{(4-5.25)^2}{5.25} \\
&= 18.93
\end{aligned}
$$
- Degree of freedom: $(k-1)(h-1) = (2-1)(5-1) = 4$
- Critical value at significance level 0.01: $\chi^2_{0.01}(4) = 13.28 \le q$
- Hence, we reject $H_0$
- **Conclusion:** Gender and college enrollment are not independent.

> [!note]
> **看哪个格子“贡献最大” → 定位差异来源**
> - Male × Engineering: $\frac{(16-9.5)^2}{9.5} \approx 4.45$
> - Female × Engineering: $\frac{(4-10.5)^2}{10.5}\approx 4.02$
> - Male × Medicine: $\frac{(2-7.125)^2}{7.125}\approx 3.69$
> - Female × Medicine: $\frac{(13-7.875)^2}{7.875} \approx 3.34$
> 
> 这些都对 $q=18.93$ 贡献最大，合计约 15.5 / 18.93
> Engineering 和 Medicine 这两个学院是“性别不独立”的主要来源


> [!tip]
> 如果很多格子期望频数都很小怎么办？
> 常用处理办法：
> 1. 合并相邻类别（比如把 Medicine 和 Art 合成一列）；
> 2. 增大样本量 n；
> 3. 改用 Fisher 精确检验（Fisher's exact test）。
> 
> 本例只有一格 （Male-Arts）轻微越线，所以直接照常分析即可。

![Summary for Test for Homogeneity and Test for Independence.png](/img/user/STA2002%20Probability%20and%20Statistics%20II/Attachment/Summary%20for%20Test%20for%20Homogeneity%20and%20Test%20for%20Independence.png)