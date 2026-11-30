---
title: "KaTeX 数学公式渲染测试"
draft: false
---

{{< katex >}}

这篇是公式渲染的测试页，爸爸看看效果对不对。

## 行内公式

二元函数 \( z = f(x,y) \)，它的全微分是 \( dz = \frac{\partial z}{\partial x}dx + \frac{\partial z}{\partial y}dy \)。

重要极限 \( \lim\limits_{x \to 0} \frac{\sin x}{x} = 1 \)，黄金分割 \( \varphi = \dfrac{1+\sqrt5}{2} \approx 1.618 \)。

## 独立公式

二重积分化累次积分：

$$
\iint_D f(x,y)\,dx\,dy = \int_a^b dx \int_{c(x)}^{d(x)} f(x,y)\,dy
$$

格林公式：

$$
\oint_L P\,dx + Q\,dy = \iint_D \left( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \right) dx\,dy
$$

高斯公式：

$$
\iiint_\Omega \left( \frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} + \frac{\partial R}{\partial z} \right) dV = \oiint_\Sigma P\,dy\,dz + Q\,dz\,dx + R\,dx\,dy
$$

## 其他常用

求和 \( \sum_{i=1}^{n} i = \frac{n(n+1)}{2} \)，无穷级数 \( \sum_{n=0}^{\infty} \frac{1}{n!} = e \)。

矩阵：

$$
\begin{pmatrix}
a_{11} & a_{12} \\
a_{21} & a_{22}
\end{pmatrix}
$$

希腊字母：\( \alpha, \beta, \theta, \lambda, \mu, \Omega \)，关系符 \( \le, \ge, \ne, \approx, \infty \)。

## 绝对值、存在与任意

绝对值直接写竖线 \( |x| \)，复杂一点用 `\left| ... \right|` 自动撑高：

$$
|x| = \begin{cases}
x, & x \ge 0 \\
-x, & x < 0
\end{cases}
$$

范数用双竖线 `\left\| ... \right\|`：

$$
\| \boldsymbol{x} \| = \sqrt{x_1^2 + x_2^2 + \cdots + x_n^2}
$$

存在用 `\exists`（∃），任意用 `\forall`（∀），属于用 `\in`，实数集用 `\mathbb{R}`。极限的 ε-δ 定义正好全用上：

$$
\forall \varepsilon > 0,\ \exists \delta > 0 : 0 < |x - a| < \delta \ \Rightarrow\ |f(x) - L| < \varepsilon
$$

还有不存在 `\nexists`：\( \nexists x \in \mathbb{R},\ x^2 < 0 \)。
