---
{"dg-publish":true,"permalink":"/sta-2002-probability-and-statistics-ii/regression/","created":"2026-12-19T02:43:24.042+08:00","updated":"2026-12-20T18:21:49.743+08:00","dg-note-properties":{}}
---


To study the relationship between $X$ and $Y$
- $X$: explanatory / predictor / independent variable
- $Y$: response / dependent variable
Use linear equation $\hat y = \alpha + \beta x$ to predict $y$ using $x$
## Least Squares Regression Line
- Residual 残差  $\hat{\epsilon}_i = y_i - \hat{y}_i$ （真实值减去预测值）

> [!important]
> The least squares regression line is $\hat{y} = \alpha_{LS} + \beta_{LS}x$ where $(\alpha_{LS}, \beta_{LS})$ minimizes the sum of squared residuals
> $$
> \sum_{i=1}^{n} (Y_{i} - \hat Y_{i})^2 = \sum_{i=1}^{n}(y_i - (\alpha + \beta x_i))^2
> $$
> $(\alpha_{LS}, \beta_{LS})$ is least square estimators of $(\alpha, \beta)$

To simply derivation, consider lines of the form
$$
\hat{y_{i}} = \alpha_{\text{new}} + \beta(x_{i} - \overline x)
$$
where $\alpha_{\text{new}} - \beta \overline x = \alpha_{\text{old}}$
$$
(\alpha_{LS}, \beta_{LS}) = \arg\min_{\alpha,\beta} \sum^n_{i=1} [Y_{i} - \alpha - \beta(x_{i} - \overline x)]^2
$$
> [!note]
> $\operatorname*{argmin}$（argument of the minimum）和 $\min$ 的区别：
> - $\min f(\theta)$ = 函数 $f$ 的最小值是多少（一个数）；
> - $\operatorname*{argmin}_\theta f(\theta)$ = 在哪个 $\theta$ 处取到最小值（参数值）。

Denote the objective function by $H$
$$
\begin{aligned}
H(\alpha, \beta) &:= \sum^n_{i=1} [Y_{i} - \alpha - \beta(x_{i} - \overline x)]^2 \\
\frac{\partial H(\alpha, \beta)}{\partial \alpha} &= 0 \\
\frac{\partial H(\alpha, \beta)}{\partial \beta} &= 0
\end{aligned}
$$
Simplify the equations
$$
\begin{aligned}
\alpha_{\text{LS}} &= \frac{1}{n} \sum^n_{i=1} Y_{i} \\
&= \overline Y \\
\beta_{\text{LS}}&= \frac{\sum_{i=1}^{n} Y_i (x_i - \bar{x})}{\sum_{i=1}^{n} (x_i - \bar{x})^2}
\end{aligned}
$$

The least squares regression line is  $\hat{Y}_i = \alpha_{LS} + \beta_{LS}(x_i - \bar{x})$

> [!note]
> - 求解优化问题时，我们盯着的是“某个具体取值 $y_i$”（residual 用小写，是算出来的数）；
> - 而在表示估计量（estimator）的公式里用大写 $Y_i$，强调数据是从总体中随机抽取的——换一批样本，$\alpha_{LS}, \beta_{LS}$ 就会变，所以它们本身也是随机变量（random variables）。

## Simple Linear Regression Model
$$Y_i = \alpha + \beta(x_i - \bar{x}) + \epsilon_i$$

|部分|记号|性质|
|---|---|---|
|确定的趋势|$\alpha + \beta(x_i - \bar{x})$|固定的未知参数 $\alpha, \beta$（parameters）|
|随机误差|$\epsilon_i$（epsilon）|i.i.d. $\sim N(0, \sigma^2)$ 的随机变量|
$$Y_i = \underbrace{\alpha + \beta(x_i - \bar{x})}_{\text{常数}} + \epsilon_i \quad\Rightarrow\quad Y_i \sim N\big(\alpha + \beta(x_i-\bar x),\ \sigma^2\big)$$
By MLE,
$$
\begin{aligned}
\hat{\alpha} &= \alpha_{LS} = \bar{Y} \\
\hat{\beta} &= \beta_{LS} = \frac{\sum^n_{i=1} Y_i(x_i-\bar{x})}{\sum^n_{i=1} (x_i-\bar{x})^2} = \boxed{\frac{\sum^n_{i=1} x_i y_i - n\bar x \bar y}{\sum^n_{i=1} x_i^2 - n\bar x^2}}\\
\hat{\sigma}^2 &= \frac{1}{n}\sum_{i=1}^n\Big[Y_i - \hat\alpha - \hat\beta(x_i-\bar x)\Big]^2 = \boxed{\frac{1}{n}\left( \sum^n_{i=1} y_i^2 \right) - \bar y^2 - \hat\beta\cdot\frac{1}{n}\left( \sum^n_{i=1} x_i y_i \right) +\hat\beta\,\bar x \bar y}
\end{aligned}
$$

- $\hat\sigma^2$ 就是“平均残差平方”：残差（residual）$Y_i - \hat\alpha - \hat\beta(x_i-\bar x)$ 就是直线解释不掉的误差，把它当作 $\epsilon_i$ 的样本，取平方平均来估计 $\sigma^2$。
## Distribution of $\hat \alpha, \hat \beta, \hat \sigma$
> [!important]
> **正态线性组合定理**
> Let $Y_1, \cdots, Y_n$ be $n$ mutually independent normal random variables with means $\mu_1, \cdots, \mu_n$ and variances $\sigma^2_1, \cdots, \sigma^2_n$ respectively.
> Then, the linear combination of $(Y_{1}, \cdots, Y_{n})$
> $$
> \sum^n_{i=1} c_{i} Y_{i} \sim N\left( \sum^n_{i=1} c_{i} \mu_{i}, \sum^n_{i=1} c^2_{i} \sigma^2_{i} \right)
> $$

For each $i$, $\mathbb E[Y_i] = \alpha + \beta (x_{i} - \overline x)$ and $Var(Y_{i}) = \sigma^2$
Take $c_i = \frac{1}{n}$,
$$
\begin{aligned}
\mathbb E(\hat{ \alpha }) &= \frac{1}{n} \sum^n_{i=1} \mathbb E(Y_{i}) \\
&= \alpha + \frac{\beta}{n} \sum^n_{i=1} (x_{i} - \bar{x})  \\
&= \alpha \\
Var(\hat \alpha) &= \sum^n_{i=1} \frac{1}{n^2} \sigma^2 \\
&= n\left( \frac{\sigma^2}{n^2} \right) \\
&= \frac{\sigma^2}{n} \\
\hat \alpha &= \boxed{\overline Y \sim N\left( \alpha, \frac{\sigma^2}{n} \right)}
\end{aligned}
$$
Take $c_i = \dfrac{x_i - \bar{ x}}{\sum^n_{i=1} (x_{i} - \bar{ x})^2}$,
$$
\begin{aligned}
\mathbb E(\hat \beta) &= \frac{\sum^n_{i=1} (x_{i} - \bar{ x})[\alpha + \beta (x_{i} - \bar{ x})]}{\sum^n_{i=1} (x_{i} - \bar{ x})^2} \\
&= \beta \\
Var(\hat{ \beta })&= \sum^n_{i=1} \frac{(x_{i} - \bar{ x})^2 \sigma^2}{\left[ \sum^n_{i=1} (x_{i} - \bar{ x })^2 \right]^2} \\
&= \frac{\sigma^2}{\sum^n_{i=1}(x_{i} - \bar{ x })^2} \\
\hat{ \beta }&= \boxed{\frac{\sum^n_{i=1} Y_{i} (x_{i} - \bar{ x})}{\sum^n_{i=1}(x_{i} - \bar{ x})^2} \sim N\left( \beta, \frac{\sigma^2}{\sum^n_{i=1}(x_{i} - \bar{ x })^2}  \right)}
\end{aligned}
$$
Given that
$$
\begin{aligned}
Y_{i} &\sim N(\alpha + \beta (x_{i} - \bar{ x}), \sigma^2) \\
\hat{ \alpha } &\sim N\left( \alpha, \frac{\sigma^2}{n} \right) \\
\hat{ \beta } &\sim N\left( \beta, \frac{\sigma^2}{\sum^n_{i=1} (x_{i} - \bar{ x})^2} \right)
\end{aligned}
$$
Correspondingly,
$$
\begin{aligned}
Q &:= \sum^n_{i=1} \left( \frac{Y_{i} - \alpha - \beta(x_{i}- \bar{ x})}{\sigma} \right)^2 \sim \chi^2(n) \\
Q_{1} &:= \left( \frac{\hat{ \alpha } - \alpha}{\frac{\sigma}{\sqrt{ n }}} \right)^2 \sim \chi^2(1) \\
Q_{2} &:= \left( \frac{\hat{ \beta } - \beta}{\sigma/\sqrt{ \sum^n_{i=1} (x_{i} - \bar{ x})^2 }} \right)^2 \sim \chi^2(1)
\end{aligned}
$$
All quadratic forms in terms of $\epsilon_{i} = Y_{i} - \alpha - \beta(x_{i} - \bar{ x})$ 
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

Define 
$$
\begin{aligned}
Q_{3} &:= \frac{n\hat \sigma^2}{\sigma^2} \\
&= \frac{1}{\sigma^2} \sum^n_{i=1} [Y_{i} - \hat \alpha - \hat{ \beta }(x_{i} - \bar{ x})]^2 \\
&\ge 0
\end{aligned}
$$
Hence, decompose $Q$ by
$$
\begin{aligned}
Q &= \sum^n_{i=1} \left( \frac{Y_{i} - \alpha - \beta(x_{i}- \bar{ x})}{\sigma} \right)^2 \\
&= Q_{1} + Q_{2} + Q_{3} \\
&= \frac{n}{\sigma^2} (\hat{ \alpha } - \alpha)^2 + \frac{\sum^n_{i=1} (x_{i} - \bar{ x})^2}{\sigma^2} (\hat{ \beta } - \beta)^2  + \frac{1}{\sigma^2} \sum^n_{i=1}[Y_{i} - \hat{ \alpha } - \hat{\beta}(x_{i} - \bar{ x})]^2
\end{aligned}
$$
- $\hat{\alpha}, \hat{\beta}, \hat{\sigma^2}$ are independent
- Scaled estimator follows chi-square distribution with $(n-2)$ d.f.
$$
 \frac{n\hat\sigma^2}{\sigma^2} = \frac{1}{\sigma^2}\sum^n_{i=1}[Y_{i} - \hat{\alpha} - \hat\beta(x_{i} - \bar{ x })]^2 \sim \chi^2(n-2)
 $$


Note that
$$
\mathbb E(\hat \sigma^2) = \sigma^2 \left( \frac{n-2}{n} \right)
$$
Thus, $\hat \sigma^2$ is biased estimator of $\sigma^2$

Define the mean of squared errors is unbiased estimator of $\sigma^2$
$$
\begin{aligned}
S^2_{R} &=\frac{n\hat \sigma^2}{n-2} \\
&= \frac{1}{n-2} \sum^n_{i=1}[Y_{i} - \hat{\alpha} - \hat{\beta}(x_{i} - \bar{ x})]^2
\end{aligned}
$$
Equivalently,
$$
\frac{(n-2)S^2_{R}}{\sigma^2} \sim \chi^2(n-2)
$$

![Pasted image 20261219025658.png](/img/user/Pasted%20image%2020261219025658.png)
## Distribution of Estimators
The response variables $Y_i, i=1,2, \cdots, n$ are random variables & satisfy
$$
Y_{i} = \alpha + \beta (x_{i} - \bar{ x }) + \epsilon_{i}
$$
with $\epsilon_1, \cdots, \epsilon_{n} \overset{i.i.d.}{\sim} N(0, \sigma^2)$

$\hat{\alpha}, \hat{\beta}, S^2_{R} = \frac{n\hat \sigma^2}{n-2}$ are mutually independent & unbiased estimators

- Intercept $\alpha$
$$
\hat{\alpha} = \overline{Y } \sim N\left( \alpha, \frac{\sigma^2}{n} \right)
$$
- Slope $\beta$
$$
\hat{\beta} =\frac{\sum^n_{i=1} Y_{i}(x_{i} - \overline x)}{\sum^n_{i=1} (x_{i} - \bar x)^2} \sim N\left( \beta, \frac{\sigma^2}{\sum^n_{i=1} (x_{i} - \bar{ x})^2} \right)
$$
> [!note]
> $x$ 越分散，斜率估计越准
> 
> 因为 $x$ 拉得越开，回归线被「撑」得越紧，斜率的活动余地就越小。
> 
> 方差公式里的 $S_{xx}$ 在分母，就体现了这一点。
- Variance of residuals $\sigma^2$
$$
\begin{aligned}
S^2_{R} &= \frac{n\hat \sigma^2}{n-2} \\
&= \frac{1}{n-2} \sum^n_{i=1} [Y_{i} - \hat{\alpha} - \hat{\beta}(x_{i} - \bar{ x})]^2 \\
\frac{(n-2)S^2_{R}}{\sigma^2} &\sim \chi^2(n-2)
\end{aligned}
$$
> [!important]
> Let $\hat \theta$ be a point estimator for parameter $\theta$, with $\hat \theta \sim N(\theta, c\sigma^2)$ for some known & fixed positive constant $c>0$
> - If $\sigma^2$ is known, then a two-sided $100(1-\alpha)\%$ CI for $\theta$ is 
> $$
> \hat{ \theta } \pm z_{\frac{\alpha}{2}} \sigma \sqrt{ c }
> $$
> - If $\sigma^2$ is unknown, let $S^2$ be unbiased estimator for $\sigma^2$, which is independent of $\hat \theta$ & $\frac{rS^2}{\sigma^2} \sim \chi^2(r)$ for some positive $r$, then a two-sided $100(1-\alpha)\%$ CI for $\theta$ is
> $$
> \hat{\theta} \pm t_{\frac{\alpha}{2}} (r)  S\sqrt{ c }
> $$

## Confidence Interval
- $\hat{\alpha} = \overline Y \sim N\left( \alpha, \frac{\sigma^2}{n} \right)$
	- $S^2_R$ is unbiased estimator of $\sigma^2$ with 
$$
\frac{(n-2)S^2_{R}}{\sigma^2} \sim \chi^2(n-2)
$$
	- $\hat \alpha$ is independent of $S^2_R$
	- With $c= \frac{1}{n}, r = n-2$, $100(1-\alpha)\%$ CI for $\alpha$ is
$$
\hat{\alpha} \pm t_{\frac{\alpha}{2}} (n-2) S_{R} \sqrt{ \frac{1}{n} }
$$
- $\hat \beta \sim N\left( \beta, \frac{\sigma^2}{\sum^n_{i=1} (x_{i} - \bar x)^2} \right)$
	-  $S^2_R$ is unbiased estimator of $\sigma^2$ with
$$
\frac{(n-2)S^2_{R}}{\sigma^2} \sim \chi^2(n-2)
$$
	- $\hat \beta$ is independent of $S^2_R$
	- With $c = \frac{1}{\sum^n_{i=1} (x_i - \bar x)^2}, r=n-2$, $100(1-\alpha)\%$ for $\beta$ is 
$$
\hat{ \beta } \pm t_{\frac{\alpha}{2}} (n-2)S_{R} \sqrt{ \frac{1}{\sum^n_{i=1}(x_{i} - \bar{ x})^2}}
$$
- Construct CI for $\mu(x) = \alpha + \beta(x-\bar{ x })$
	- Denote $\hat{Y} = \hat{\alpha} + \hat{\beta}(x - \bar x)$ as predicted value of $Y$ at $x$
	- Since
$$
\begin{aligned}
\hat{ \alpha } &\sim N\left( \alpha, \frac{\sigma^2}{n} \right) \\
\hat{\beta} &\sim N\left( \beta, \frac{\sigma^2}{\sum^n_{i=1} (x_{i} - \bar{ x})^2} \right)
\end{aligned}
$$
	- We have
$$
\begin{aligned}
\mathbb E(\hat{ Y}) &= \mathbb E[\hat{ \alpha} + \hat{ \beta } (x-\bar{ x})] \\
&= \alpha + \beta (x - \bar{ x}) \\
Var(\hat{ Y}) &= Var(\hat{\alpha}) + (x - \bar{ x })^2 Var(\hat{\beta}) \\
&= \sigma^2 \left[  \frac{1}{n} + \frac{(x-\bar{x})^2}{\sum^n_{i=1}(x_{i} - \bar{ x})^2} \right] \\
\hat Y &\sim N\left( \alpha + \beta (x - \bar x), \sigma^2 \left[ \frac{1}{n} + \frac{(x-\bar{ x})^2}{\sum^n_{i=1} (x_{i} - \bar{ x})^2}\right] \right)
\end{aligned}
$$
	- With $c = \frac{1}{n} + \frac{(x-\bar{ x})^2}{\sum^n_{i=1} (x_{i} - \bar{ x})^2}, r=n-2$, $100(1-\alpha)\%$ for $\alpha + \beta(x-\bar{ x })$ is
$$
\hat{\alpha} + \hat{\beta} (x-\bar{ x }) \pm t_{\frac{\alpha}{2}} (n-2) S_{R}\sqrt{ \frac{1}{n} + \frac{(x-\bar{ x})^2}{\sum^n_{i=1} (x_{i} - \bar{ x })^2} }
$$
## Prediction Intervals

|                      | 目标              | 目标的性质           | 问的问题                        |
| -------------------- | --------------- | --------------- | --------------------------- |
| **CI** for $\mu(x)$  | 平均线的高度 $\mu(x)$ | **非随机但未知**的数    | 「面积 100 平的房子**平均**卖多少？」     |
| **PI** for $Y_{n+1}$ | 某一套具体新房的成交价     | **随机变量**（还没抽出来） | 「这套面积 100 平的**具体房子**大概卖多少？」 |
Hence, construct prediction interval that's probably to lie within
$$Y_{n+1} = \underbrace{\alpha + \beta(x_{n+1}-\bar x)}_{\mu(x_{n+1})} + \epsilon_{n+1}$$
As $\alpha, \beta, \sigma^2$ are unknown, build the prediction interval using the predicted value
$$
\hat{Y} = \hat \mu(x_{n+1}) = \hat{\alpha} + \hat{\beta} (x_{n+1} - \bar{ x})
$$
at $x = x_{n+1}$

Since 
$$
\begin{aligned}
Y_{n+1} &\sim N(\alpha + \beta(x_{n+1} - \bar{ x}), \sigma^2) \\
\hat{ Y } &\sim N\left( \alpha + \beta (x_{n+1} - \bar{ x}), \sigma^2\left[ \frac{1}{n} + \frac{(x_{n+1} - \bar{ x})^2}{\sum^n_{i=1} (x_{i} - \bar{ x})^2} \right] \right)
\end{aligned}
$$
and $\epsilon_{n+1}$ is independent of $\epsilon_{1}, \cdots, \epsilon_{n}$ and $Y_{n+1}$ and $\hat Y$ are mutually independent
Thus, we have
$$
Y_{n+1} - \hat Y \sim N\left( 0, \sigma^2 \left[  1+\frac{1}{n} + \frac{(x_{n+1} - \bar{ x})^2}{\sum^n_{i=1} (x_{i} - \bar{ x})^2} \right] \right)
$$
$Y_{n+1}$ and $\hat Y$ are independent of $S^2_R$ so $Y_{n+1} - \hat Y$ is independent of $S^2_R$
We have
$$
T = \frac{Y_{n+1} - \hat{\alpha} - \hat{\beta}(x_{n+1} - \bar{ x })}{\sigma \sqrt{ 1+\frac{1}{n} + \frac{(x_{n+1} - \bar{ x })^2}{\sum^n_{i=1} (x_{i} - \bar{ x})^2} }} \div \sqrt{ \frac{S^2_{R}}{\sigma^2} } \sim t(n-2)
$$
Therefore, the two-sided $100(1-\alpha)\%$ prediction interval for $Y_{n+1}$ is 
$$
\hat\alpha+\hat\beta(x_{n+1}-\bar x)\ \pm\ t_{\frac{\alpha}{2}}(n-2)\,S_R\,\sqrt{1+\frac1n+\frac{(x_{n+1}-\bar x)^2}{\sum_{i=1}^n(x_i-\bar x)^2}}
$$
**Difference between CI & PI**
- **CI for $\mu(x)$ :** Narrower (parameter uncertainty only)
- **PI:** Wider (both parameter uncertainty & random noise) 

|                  | 根号内的 $c$                                  | 化简后随 $n$ 的变化                                                   |
| ---------------- | ----------------------------------------- | -------------------------------------------------------------- |
| CI for $\mu(x)$  | $\dfrac1n+\dfrac{(x-\bar x)^2}{S_{xx}}$   | $n\to\infty$ 时 $\to 0$，区间**收成一条线**                             |
| PI for $Y_{n+1}$ | $1+\dfrac1n+\dfrac{(x-\bar x)^2}{S_{xx}}$ | $n\to\infty$ 时 $\to 1$，区间**收成 $\pm z_{\alpha/2}\sigma$ **，不再变窄 |

![Pasted image 20261220155938.png](/img/user/Pasted%20image%2020261220155938.png)