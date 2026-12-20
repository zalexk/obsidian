---
{"dg-publish":true,"permalink":"/sta-2002-probability-and-statistics-ii/two-way-anova/","created":"2026-12-06T20:17:06.032+08:00","updated":"2026-12-20T15:07:37.543+08:00","dg-note-properties":{}}
---


当一个实验结果同时受两个因素影响时（比如汽车的省油程度同时受“车型”和“汽油等级”影响），
1. 把两个因素的所有组合排成一张表格，每个格子（cell）里放一个观测值 $X_{ij}$
2. 假设每个格子的平均值可以拆成三部分相加：总体平均 $\mu$ + 行效应 $\alpha_i$ + 列效应 $\beta_j$
3. 就能检验“行因素有没有影响”和“列因素有没有影响”。
## One Observation per Cell
Assume there are two factor (attributes), 
- Factor 1 has $a$ levels 
- Factor 2 has $b$ levels
There are $n=ab$ possible combinations, each combination is called a cell

Take one observation per cell & Denote the observation in $i$-th row & $j$-th column by $X_{ij}$

Assume $X_{ij} \sim N(\underbrace{ \mu_{ij} }_{ \text{cell mean} }, \sigma^2)$. 
Then, $ab$ random variables are independent

Assume the means $\mu_{ij}$ are composed of a row effect, a column effect and an overall effect in some additive way
$$
\mu_{ij} = \mu + \alpha_{i} + \beta_{j}
$$
- $\alpha_{i}$: the $i$ th row effect with $\sum^a_{i=1} \alpha_i = 0$
- $\beta_j$: the $j$ th column effect with $\sum^b_{j=1} \beta_j = 0$

To test the hypothesis that there is no row effect
$$
H_{A} : \alpha_{1} = \alpha_{2} = \cdots = \alpha_{a} = 0
$$
Similarly, to test the hypothesis that there is no column effect,
$$
H_{B} : \beta_{1} = \beta_{2} = \cdots = \beta_{b} = 0
$$
- Row means (means of factor A) at level $i, i=1,2,\cdots, a$
$$
\overline X_{i\cdot} := \frac{1}{b}\sum^b_{j=1} X_{ij} \sim N\left( \mu + \alpha_{i}, \frac{\sigma^2}{b} \right) 
$$
- Column means (means of factor B) at level $j, j=1,2,\cdots, b$
$$
\overline X_{\cdot j} := \frac{1}{a} \sum^a_{i=1} X_{ij} \sim N\left( \mu+\beta_{j}, \frac{\sigma^2}{a} \right)
$$
- Grand mean 总平均
$$
\overline X_{\cdot \cdot} := \frac{1}{ab}\sum^a_{i=1} \sum^b_{j=1} X_{ij} \sim N\left( \mu, \frac{\sigma^2}{ab} \right)
$$
Decompose the total sum of square SS(TO)
$$
SS(TO) = SS(A) + SS(B) + SS(E)
$$

| 记号      | 名称                         | 衡量什么        | 类比                      |
| ------- | -------------------------- | ----------- | ----------------------- |
| $SS(A)$ | 行间平方和                      | 行平均离总平均有多远  | 行效应 $\alpha_i$ 的大小      |
| $SS(B)$ | 列间平方和                      | 列平均离总平均有多远  | 列效应 $\beta_j$ 的大小       |
| $SS(E)$ | 误差平方和（error / residual SS） | 扣除行、列效应后剩多少 | 随机噪声 $\varepsilon_{ij}$ |

Under $H_A$ and $H_B$, regard $X_{ij}$ as 1 random sample of size $n=ab$ from $N(\mu, \sigma^2)$
- The sample variance is $\dfrac{SS(TO)}{ab-1}$
- By Student's Theorem, $\frac{(n-1)S^2}{\sigma^2} \sim \chi^2(n-1)$, then
$$
\frac{SS(TO)}{\sigma^2} \sim \chi^2(n-1) 
$$
with
$$
\begin{aligned}
\mathbb  E\left[ \frac{SS(TO)}{\sigma^2} \right] &= ab-1 \\
\mathbb  E\left[ \frac{SS(TO)}{ab-1} \right] &= \sigma^2
\end{aligned}
$$
Then, 
- Under $H_A$, regard $\overline X_{i\cdot}$ as random sample of size $a$
$$
\frac{SS(A)}{\sigma^2} = \sum^a_{i=1} \frac{(\overline X_{i\cdot} - \overline X_{\cdot \cdot})^2}{\frac{\sigma^2}{b}}\sim \chi^2(a-1)
$$
- Under $H_B$, regard $\overline X_{\cdot j}$ as random sample of size $b$
$$
\frac{SS(B)}{\sigma^2} = \sum^b_{j=1} \frac{(\overline X_{\cdot j} - \overline X_{\cdot \cdot})^2}{\frac{\sigma^2}{a}}\sim \chi^2(b-1)
$$
SS(TO), SS(A), SS(B), SS(E) are quadratic forms in terms of $X_{ij}$
$$
SS(E)=\sum^a_{i=1}\sum^b_{j=1}\big(X_{ij}-\bar X_{i\cdot}-\bar X_{\cdot j}+\bar X_{\cdot\cdot}\big)^2\ \ge\ 0
$$
> [!important] Theorem for Quadratic Theorem
> Let $Q = Q_1 + Q_2 + \cdots +Q_k$ where $Q,Q_1, Q_2, \cdots, Q_k$ are $k+1$ real quadratic forms in mutually independent random variables  normally distributed with same variance $\sigma^2$
> Let
> - $\frac{Q}{\sigma^2}\sim\chi^2(r)$
> - $\frac{Q_1}{\sigma^2}\sim\chi^2(r_1),\dots,\frac{Q_{k-1}}{\sigma^2}\sim\chi^2(r_{k-1})$
> - $Q_k \ge 0$
> 
> Then,
> - $Q_1,\dots,Q_k$ are mutually independent
> - $\frac{Q_k}{\sigma^2} \sim\chi^2(r_k)$, where $r_k = r-(r_1+\cdots+r_{k-1})$

Under $H_A$ and $H_B$
- $\frac{SS(E)}{\sigma^2}\sim\chi^2\big((a-1)(b-1)\big)$
- SS(A), SS(B), SS(E) are mutually independent

For $H_A,$
$$
\begin{aligned}
F_{A} &:= \frac{\frac{SS(A)}{a-1}}{\frac{SS(E)}{(a-1)(b-1)}} \\
F_{A}&\sim F(a-1, (a-1)(b-1))
\end{aligned}
$$
If $H_A$ is not true, then the value of ratio statistic $F_A$ tends to become large
- **Critical region:** $C_A=\{x_{ij}: f_A\ge F_\alpha(a-1,(a-1)(b-1))\}$
- **p-value:** $\Pr\big\{F_A>f_A; F_A\sim F(a-1,(a-1)(b-1))\big\}$

For $H_B$,
$$
\begin{aligned}
F_{B}&:= \frac{\frac{SS(B)}{b-1}}{\frac{SS(E)}{(a-1)(b-1)}} \\
F_{B}&\sim F(b-1, (a-1)(b-1))
\end{aligned}
$$
If $H_B$ is not true, then the value of ratio statistic $F_B$ tends to become large
- **Critical region:** $C_B=\{x_{ij}: f_B\ge F_\alpha(b-1,(a-1)(b-1))\}$
- **p-value:** $\Pr\big\{F_B>f_B; F_B\sim F(b-1,(a-1)(b-1))\big\}$

- SS(A) only depends on $\alpha_i$
- SS(B) only depends on $\beta_j$
- SS(E) only depends on error terms
![Pasted image 20261219014838.png](/img/user/Pasted%20image%2020261219014838.png) 
## Two-way ANOVA with Interactions
> [!note]
> 交互作用（interaction）：两个因子的组合效应 ≠ 各自效应的简单相加。用公式说：如果真实模型里有 $\gamma_{ij}\ne0$，那么可加模型 $\mu+\alpha_i+\beta_j$ 就错了。

Assume that $X_{ijk}$ are $n=abc$ mutually independent random variables
- $i=1,\cdots, a$,
- $j=1,\cdots, b$
- $k=1, \cdots ,c$
$$
X_{ijk} \sim N(\mu + \alpha_{i} + \beta_{j} + \gamma_{ij}, \sigma^2)
$$
with common unknown variance $sigma^2$

| 记号                  | 名称            | 含义                 | 约束                                                            | 个数           |
| ------------------- | ------------- | ------------------ | ------------------------------------------------------------- | ------------ |
| $\mu$               | grand mean    | 总体基准水平             | -                                                             | 1            |
| $\alpha_i$          | row effect    | 因子 A（行）第 $i$ 水平的效应 | $\sum_{i=1}^a\alpha_i=0$                                      | $a-1$        |
| $\beta_j$           | column effect | 因子 B（列）第 $j$ 水平的效应 | $\sum_{j=1}^b\beta_j=0$                                       | $b-1$        |
| $\gamma_{ij}$       | interaction   | 格子 $(i,j)$ 特有的交互效应 | $\sum^a_{i=1}\gamma_{ij}=0$ **且** $\sum^b_{j=1}\gamma_{ij}=0$ | $(a-1)(b-1)$ |
| $\varepsilon_{ijk}$ | random error  | 随机误差（模型隐含）         | -                                                             | -            |

| 记号                                    | 定义                                      | 平均的个数   | 含义                      |
| ------------------------------------- | --------------------------------------- | ------- | ----------------------- |
| Cell means $\bar X_{ij\cdot}$         | $\frac1c\sum_{k=1}^c X_{ijk}$           | $c$ 个   | 格子 $(i,j)$ 内 $c$ 个重复的平均 |
| Row means $\bar X_{i\cdot\cdot}$      | $\frac1{bc}\sum_j\sum_k X_{ijk}$        | $bc$ 个  | 第 $i$ 行全部 $bc$ 个观测的平均   |
| Column means $\bar X_{\cdot j\cdot}$  | $\frac1{ac}\sum_i\sum_k X_{ijk}$        | $ac$ 个  | 第 $j$ 列全部 $ac$ 个观测的平均   |
| Grand mean $\bar X_{\cdot\cdot\cdot}$ | $\frac1{abc}\sum_i\sum_j\sum_k X_{ijk}$ | $abc$ 个 | 全部观测的平均                 |
$$
SS(TO) = SS(A) + SS(B) + SS(AB) + SS(E)
$$
| 记号       | 名称                        | 量度                  | 自由度          |
| -------- | ------------------------- | ------------------- | ------------ |
| $SS(A)$  | 行间 SS                     | 行均值与总均值的偏差          | $a-1$        |
| $SS(B)$  | 列间 SS                     | 列均值与总均值的偏差          | $b-1$        |
| $SS(AB)$ | **交互 SS（interaction SS）** | 格子均值「扣掉行、列效应后」剩余的模式 | $(a-1)(b-1)$ |
| $SS(E)$  | 误差 SS                     | 每个格子内部、重复观测之间的波动    | $ab(c-1)$    |
- Error sum of squares
$$\frac{SS(E)}{\sigma^2} = \frac{1}{\sigma^2} \sum_{i=1}^{a} \sum_{j=1}^{b} \sum_{k=1}^{c} (X_{ijk} - \bar{X}_{ij.})^2 \sim \chi^2(ab(c-1))$$
- Under $H_A : \alpha_i = 0$ for all $i$,
$$\frac{SS(A)}{\sigma^2} = \frac{bc}{\sigma^2} \sum_{i=1}^{a} (\bar{X}_{i..} - \bar{X}_{...})^2 \sim \chi^2(a-1)$$
- Under $H_B : \beta_j = 0$ for all $j$,
$$\frac{SS(B)}{\sigma^2} = \frac{ac}{\sigma^2} \sum_{j=1}^{b} (\bar{X}_{.j.} - \bar{X}_{...})^2 \sim \chi^2(b-1)$$
- Under $H_{AB} : \gamma_{ij} = 0$ for all $i, j$, $H_A$ and $H_B$
$$\frac{SS(TO)}{\sigma^2} = \sum_{i=1}^{a} \sum_{j=1}^{b} \sum_{k=1}^{c} (X_{ijk} - \bar{X}_{...})^2 \sim \chi^2(abc-1)$$
$$
\begin{aligned}
SS(AB) &= c\sum^a_{i=1} \sum^b_{j=1} (\overline X_{ij\cdot} - \overline X_{i \cdot \cdot} - \overline X_{\cdot j \cdot} + \overline X_{\cdots})^2 \\
&\ge 0 \\
\frac{SS(AB)}{\sigma^2} &\sim \chi^2((a-1)(b-1))
\end{aligned}
$$
- Under $H_{AB}$, SS(AB) and SS(E) are independent
- Under $H_A$, SS(A) and SS(E) are independent
- Under $H_B$, SS(B) and SS(E) are independent

To test for interaction effects, null hypothesis is
$$
H_{AB} : \gamma_{ij} = 0
$$
Under $H_{AB}$,
$$
\begin{aligned}
F_{AB}&=\frac{\frac{SS(AB)}{(a-1)(b-1)}}{\frac{SS(E)}{ab(c-1)}} \\
F_{AB} &\sim F\big((a-1)(b-1),\ ab(c-1)\big)
\end{aligned}
$$
Reject $H_{AB}$ if $f_{AB} \ge F_\alpha [(a-1)(b-1), ab(c-1)]$
> [!note]
> 若 $H_{AB}$ 被拒绝（交互显著），就不再检验 $H_A,H_B$。
> 原因：交互存在意味着因子 A 的效应随因子 B 的水平而变化
> 此时「行平均有没有差异」这个问题失去了统一答案——主效应被交互搅得没有明确的解释

To test for row effects, the null hypothesis is 
$$
H_{A} :\alpha_{1} = \cdots = \alpha_{a} = 0
$$
Under $H_A$,
$$
\begin{aligned}
F_{A} &= \frac{\frac{SS(A)}{a-1}}{\frac{SS(E)}{ab(c-1)}} \\
F_{A} &\sim F(a-1, ab(c-1))
\end{aligned}
$$
- Reject $H_A$ if $f_A\ge F_\alpha\big(a-1,ab(c-1)\big)$
- **Conclusion:** There exists effects from factor A / row effects

To test column effects, the null hypothesis is 
$$
H_{B} :\beta_{1} = \cdots = \beta_{b} = 0
$$
Under $H_B$,
$$
\begin{aligned}
F_{B} &= \frac{\frac{SS(B)}{b-1}}{\frac{SS(E)}{ab(c-1)}} \\
F_{B} &\sim F(b-1, ab(c-1))
\end{aligned}
$$
- Reject $H_B$ if $f_B\ge F_\alpha\big(b-1,ab(c-1)\big)$
- **Conclusion:** There exists effects from factor B / column effects

![Pasted image 20261219021843.png](/img/user/Pasted%20image%2020261219021843.png)
![Pasted image 20261219020431.png](/img/user/Pasted%20image%2020261219020431.png)