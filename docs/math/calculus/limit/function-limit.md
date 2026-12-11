# 函数极限

## 从数列极限到函数极限

数列极限研究的是**离散变量** $n \to \infty$ 的情形，而函数极限研究的是**连续变量** $x \to \infty$ 或 $x \to a$ 的情形。

## $x \to \infty$ 时的极限

设函数 $f(x)$ 在 $|x|$ 足够大时有定义，若存在常数 $A$，对于**任意**给定的正数 $\varepsilon$，总存在正数 $X$，使得当 $|x| > X$ 时，恒有

$$
|f(x) - A| < \varepsilon
$$

则称 $A$ 为 $f(x)$ 当 $x \to \infty$ 时的极限，记作

$$
\lim_{x \to \infty} f(x) = A
$$

## $x \to a$ 时的极限（ε-δ 语言）

设函数 $f(x)$ 在点 $a$ 的某个**去心邻域**内有定义，若存在常数 $A$，对于**任意**给定的正数 $\varepsilon$，总存在正数 $\delta$，使得当 $0 < |x - a| < \delta$ 时，恒有

$$
|f(x) - A| < \varepsilon
$$

则称 $A$ 为 $f(x)$ 当 $x \to a$ 时的极限，记作

$$
\lim_{x \to a} f(x) = A
$$

::: tip 直观理解
无论你要求 $f(x)$ 与 $A$ 多接近（只要不是 $0$），我都能找到 $x$ 与 $a$ 的一个足够小的距离 $\delta$，使得在此范围内 $f(x)$ 与 $A$ 的接近程度满足你的要求。
:::

## 为什么要"去心"？

极限描述的是 $x$ **无限接近** $a$ 时 $f(x)$ 的行为，而不是 $x = a$ 时点的函数值。一个函数在 $x = a$ 处可能没有定义，但仍然可以有极限。

## 单侧极限

### 左极限

当 $x$ 从左侧趋近于 $a$ 时的极限：

$$
\lim_{x \to a^-} f(x) = A
$$

### 右极限

当 $x$ 从右侧趋近于 $a$ 时的极限：

$$
\lim_{x \to a^+} f(x) = A
$$

### 极限存在的充要条件

$$
\lim_{x \to a} f(x) = A \quad \Leftrightarrow \quad \lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x) = A
$$

## 例题

### 例 1：用 ε-δ 语言证明 $\lim\limits_{x \to 2} (2x + 1) = 5$

**证明**：对任意 $\varepsilon > 0$，要使 $|(2x + 1) - 5| < \varepsilon$，即：
$$
|2x - 4| < \varepsilon \Rightarrow |x - 2| < \frac{\varepsilon}{2}
$$

取 $\delta = \frac{\varepsilon}{2}$，则当 $0 < |x - 2| < \delta$ 时，恒有 $|(2x + 1) - 5| < \varepsilon$。因此：
$$
\lim_{x \to 2} (2x + 1) = 5
$$

### 例 2：分段函数的极限

设 $f(x) = \begin{cases} x^2, & x < 0 \\ \sin x, & x \geq 0 \end{cases}$，求 $\lim\limits_{x \to 0} f(x)$。

**解**：分别计算左极限和右极限：
- 左极限：$\lim\limits_{x \to 0^-} f(x) = \lim\limits_{x \to 0^-} x^2 = 0$
- 右极限：$\lim\limits_{x \to 0^+} f(x) = \lim\limits_{x \to 0^+} \sin x = 0$

由于左极限等于右极限，故 $\lim\limits_{x \to 0} f(x) = 0$。

## 无穷小与无穷大

### 无穷小

若 $\lim\limits_{x \to a} f(x) = 0$，则称 $f(x)$ 为 $x \to a$ 时的**无穷小**。

### 无穷小的比较

设 $\alpha(x)$ 和 $\beta(x)$ 都是 $x \to a$ 时的无穷小，且 $\beta(x) \neq 0$：

1. **高阶无穷小**：若 $\lim\limits_{x \to a} \frac{\alpha(x)}{\beta(x)} = 0$，则称 $\alpha(x)$ 是 $\beta(x)$ 的高阶无穷小，记作 $\alpha(x) = o(\beta(x))$

2. **同阶无穷小**：若 $\lim\limits_{x \to a} \frac{\alpha(x)}{\beta(x)} = C$（$C \neq 0$），则称 $\alpha(x)$ 与 $\beta(x)$ 是同阶无穷小

3. **等价无穷小**：若 $\lim\limits_{x \to a} \frac{\alpha(x)}{\beta(x)} = 1$，则称 $\alpha(x)$ 与 $\beta(x)$ 是等价无穷小，记作 $\alpha(x) \sim \beta(x)$

::: tip 直观理解
高阶无穷小趋于0的速度比低阶无穷小更快；同阶无穷小趋于0的速度大致相同；等价无穷小趋于0的速度完全相同。
:::

### 无穷大

若 $\lim_{x \to a} f(x) = \infty$，则称 $f(x)$ 为 $x \to a$ 时的**无穷大**。

::: warning 注意
无穷大不是数，而是描述函数变化趋势的一种方式。
:::

## 函数极限的性质

### 性质 1：唯一性

**内容**：若极限存在，则极限值唯一。

::: tip 直观理解
如果一个函数在 $x \to a$ 时既趋近于 $A$ 又趋近于 $B$，那么 $A$ 和 $B$ 必须相等，否则函数在 $a$ 附近的行为会产生矛盾。
:::

### 性质 2：局部有界性

**内容**：若 $\lim\limits_{x \to a} f(x)$ 存在，则 $f(x)$ 在 $a$ 的某去心邻域内有界。

::: tip 直观理解
如果函数在 $x \to a$ 时有极限，那么在 $a$ 附近函数值不会无限波动，必然被限制在某个范围内。
:::

### 性质 3：局部保号性

**内容**：若 $\lim\limits_{x \to a} f(x) = A$ 且 $A > 0$，则存在 $\delta > 0$，使得当 $0 < |x-a| < \delta$ 时 $f(x) > 0$。

::: tip 直观理解
如果函数极限大于0，那么在 $a$ 附近函数值必然都是正数；同理，若极限小于0，则附近函数值都是负数。这体现了极限的"保号"特性。
:::

### 性质 4：保不等式性

**内容**：若 $\lim\limits_{x \to a} f(x) = A$，$\lim\limits_{x \to a} g(x) = B$，且在 $a$ 的某去心邻域内 $f(x) \leq g(x)$，则 $A \leq B$。

### 性质 5：复合函数极限法则

**内容**：若 $\lim\limits_{x \to a} g(x) = u_0$，且在 $a$ 的某去心邻域内 $g(x) \neq u_0$，$\lim\limits_{u \to u_0} f(u) = A$，则：
$$
\lim_{x \to a} f(g(x)) = A
$$

::: tip 直观理解
复合函数的极限可以"层层剥离"，先求内层函数的极限，再求外层函数在该极限点的值。
:::

## 思考

- 为什么函数极限的定义要去掉 $x = a$ 这个点？
- 左极限和右极限在什么时候会不一样？
