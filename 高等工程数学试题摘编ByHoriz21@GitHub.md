---
tags:
  - 数学
authors:
  - 南京理工大学数学与统计学院
  - Horiz21
abstarct: 摘录 2018-2021 年每年 2 套试卷及 2022, 2023 年每年各一套试卷. 依考点划分.
references:
  - 南京理工大学高等工程数学Ⅰ历年试卷
type: 试题
created: 2024-12-10
modified: 2024-12-16
status: FINALIZED
---

> [!note] 本文档摘录 2018-2021 年每年 2 套试卷及 2022, 2023 年每年各一套试卷并依考点划分. 仅作整理, 试题版权归属高等工程数学历年试卷命题组. 如果这份资源对您有帮助, 请在 [GitHub](https://github.com/Horiz21/njust-aem-quiz) 或 [Gitee](https://gitee.com/Horiz21/njust-aem-quiz) 上点个 Star 以示支持.

# 高等工程数学试题摘编 (2018-2023)

## 距离与范数

### 范数、条件数

> [!tip] 矩阵的常用范数
> 
> 1. 矩阵的元素范数:
>    1. $m_1$ 范数: 各元素模长之和.
>    2. $m_2$ 范数(F 范数): 各元素模长的平方和开根. 具有酉不变性.
>    3. $m_\infty$ 范数: 各元素模长中最大的绝对值乘以方阵阶数 $n$.
> 2. 矩阵的算子范数: $\|\boldsymbol{A}\|_m=\max_{\|\boldsymbol{x}\|_m=1}\|\boldsymbol{A}\boldsymbol{x}\|> _m$.
>    1. $1$ 范数: 极大列和范数.
>    2. $2$ 范数(谱范数): $\boldsymbol{A}^{\rm H}\boldsymbol{A}$ 按模最大特征值的模开根. **正规矩阵**的谱范数是**按模最大特征值的模长**.
>    3. $\infty$ 范数: 极大行和范数.

1. `2018-A` 设 $\boldsymbol{x}=\begin{bmatrix}-1\\i\\2\end{bmatrix}$ 及 $\boldsymbol{A}=\begin{bmatrix}2&-2&0\\-2&0&2\\0&2&2\end{bmatrix}$, 计算 $\|\boldsymbol{x}\|_1$, $\max_{\|\boldsymbol{x}\|_\infty=4}\|\boldsymbol{A}\boldsymbol{x}\|_\infty$, $\operatorname{cond}_2(\boldsymbol{A})$.
2. `2019-A` 设 $\boldsymbol{A}=\begin{bmatrix}2&1&0\\1&2&0\\0&0&3\end{bmatrix}$ 计算 $\rho(\boldsymbol{A})$, $\max_{\|\boldsymbol{x}\|_2=5}\left\|\boldsymbol{A}\boldsymbol{x}\right\|_2$, $\operatorname{cond}_2\left(\boldsymbol{A}\right)$.
3. `2020-A` 设 $\boldsymbol{A}=\begin{bmatrix}0&i&0\\-i&1&-i\\0&i&0\end{bmatrix}$, 求 $\min\{\begin{Vmatrix}\boldsymbol{A}\end{Vmatrix}_1, \begin{Vmatrix}\boldsymbol{A}\end{Vmatrix}_2, \begin{Vmatrix}\boldsymbol{A}\end{Vmatrix}_\infty\}$.
4. `2020-B` 设 $\boldsymbol{A}=\begin{bmatrix}0.1&0.7\\0.3&0.6\end{bmatrix}$, 求 $\operatorname{cond}_\infty(\boldsymbol{A})$ 和矩阵幂级数 $\sum_{k=0}^\infty\boldsymbol{A}^k$.
5. `2021-B` 设 $\boldsymbol{x}=\begin{bmatrix}1\\1\\0\\-1\end{bmatrix}$, 计算 $\left\|\boldsymbol{x}\right\|_\infty$, $\max_{\left\|\boldsymbol{y}\right\|_2=3}\left\|\boldsymbol{x}\boldsymbol{x}^{\rm T}\boldsymbol{y}\right\|_2$, $\left(\boldsymbol{x}\boldsymbol{x}^{\rm T}\right)^+$.
6. `2022-A` 设 $\boldsymbol{A}=\begin{bmatrix}4&0&0\\0&3&1\\0&1&3\end{bmatrix}$, 计算 $\|\boldsymbol{A}\|_F$, $\max_{\|\boldsymbol{x}\|_\infty=5}\|\boldsymbol{A}\boldsymbol{x}\|_\infty$, $\operatorname{cond}_2(\boldsymbol{A})$.

### 误差估计

> [!tip] 误差估计问题的一般求解策略
> 
> 1. 根据是否有明确的 $\boldsymbol{b}$, 选用公式 $\dfrac{\|\hat{\boldsymbol{x}}-\boldsymbol{x}\|}{\|\boldsymbol{x}\|}\le\dfrac{\operatorname{cond}(\boldsymbol{A})}{1-\operatorname{cond}(\boldsymbol{A})\cdot\frac{\|\delta \boldsymbol{A}\|}{\|\boldsymbol{A}\|}}\cdot\dfrac{\|\delta \boldsymbol{A}\|}{\|\boldsymbol{A}\|}$ 或 $\dfrac{\|\hat{\boldsymbol{x}}-\boldsymbol{x}\|}{\|\boldsymbol{x}\|}\le\dfrac{\operatorname{cond}(\boldsymbol{A})}{1-\operatorname{cond}(\boldsymbol{A})\cdot\frac{\|\delta \boldsymbol{A}\|}{\|\boldsymbol{A}\|}}\cdot\left(\dfrac{\|\delta \boldsymbol{A}\|}{\|\boldsymbol{A}\|}+\dfrac{\|\delta \boldsymbol{b}\|}{\|\boldsymbol{b}\|}\right)$.
> 2. 确认题设中需要求解范围的对象, 例如 $\dfrac{\|\hat{\boldsymbol{x}}-\boldsymbol{x}\|}{\|\boldsymbol{x}\|}$, $\dfrac{\|\delta \boldsymbol{A}\|}{\|\boldsymbol{A}\|}$ 或 $\|\delta \boldsymbol{A}\|$.
> 3. 根据已知条件, 求解不等式其余可计算部分的具体值.
> 4. 将具体值代入不等式, 解得题设中需要求解的对象的范围.

1. `2018-B` 设 $\boldsymbol{A}=\begin{bmatrix}2&-1&-1\\-1&2&1\\-1&1&2\end{bmatrix}$, 若给 $\boldsymbol{A}$ 以扰动 $\delta\boldsymbol{A}\in\mathbb R^{3\times3}$, 并设 $\boldsymbol{X}$, $\overline{\boldsymbol{X}}$ 分别为方程组 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ 与 $(\boldsymbol{A}+\delta\boldsymbol{A})\boldsymbol{x}=\boldsymbol{b}$ 的唯一解, 这里 $\boldsymbol{b}\in\mathbb R^3$, $\boldsymbol{b}\neq\boldsymbol{0}$, 若 $\dfrac{\|\boldsymbol{X}-\overline{\boldsymbol{X}}\|_2}{\|\boldsymbol{X}\|_2}\le10^{-4}$, 估计 $\dfrac{\|\delta\boldsymbol{A}\|_2}{\|\boldsymbol{A}\|_2}$ 应不超过何值?
2. `2021-A` 设 $\boldsymbol{A}=\begin{bmatrix}1&-2&2\\-2&-2&4\\2&4&-2\end{bmatrix}$, 若给 $\boldsymbol{A}$ 以扰动 $\delta \boldsymbol{A}\in\mathbb{R}^{3\times3}$, 使 $\dfrac{\left\|\delta\boldsymbol{A}\right\|_2}{\left\|\boldsymbol{A}\right\|_2}\le0.001$, 并设 $\boldsymbol{X}$, $\overline{\boldsymbol{X}}$ 分别为方程组 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ 与 $(\boldsymbol{A}+\delta\boldsymbol{A})\boldsymbol{x}=\boldsymbol{b}$ 的唯一解, 试估计 $\dfrac{\|\boldsymbol{X}-\overline{\boldsymbol{X}}\|_2}{\|\boldsymbol{X}\|_2}$ 的范围, 这里 $\boldsymbol{b}\in\mathbb{R}^3$, $\boldsymbol{b}\neq\boldsymbol{0}$.
3. `2023-A` 设 $\boldsymbol{x}$, $\boldsymbol{y}$ 分别是 $\boldsymbol{A}\boldsymbol{x}=\begin{bmatrix}3\\3\\4\end{bmatrix}$, $(\boldsymbol{A}+\delta{\boldsymbol{A}})\boldsymbol{y}=\begin{bmatrix}3.001\\3.002\\4.001\end{bmatrix}$ 的解, 其中 $\boldsymbol{A}=\begin{bmatrix}30&0&0\\0&2&1\\0&1&2\end{bmatrix}$, 相对误差 $\dfrac{\left\|\boldsymbol{x}-\boldsymbol{y}\right\|_1}{\left\|\boldsymbol{x}\right\|_1}\le0.02$, 则系数矩阵 $\boldsymbol{A}$ 的扰动 $\delta\boldsymbol{A}$ 应满足什么条件?

### 矩阵的敛散性

> [!tip] 矩阵幂级数收敛时, 使用 $\sum_{k=0}^{+\infty}\boldsymbol{A}^k=(\boldsymbol{I}-\boldsymbol{A})^{-1}$ 求解具体值.

1. `2020-A` 判断矩阵幂级数 $\sum_{k=0}^{+\infty}(k+1)\begin{bmatrix}0.4&-0.25&0.01\\-0.2&-0.5&0.02\\0.35&0.2&-0.3\end{bmatrix}^k$ 的敛散性.

## 标准型与特征值 

### 标准型

> [!tip] 求解相似变换矩阵 $\boldsymbol{P}$ 的方法.
> 
> 1. 根据 $\boldsymbol{P}^{-1}\boldsymbol{A}\boldsymbol{P}=\boldsymbol{J}$, 得 $\boldsymbol{A}\boldsymbol{P}=\boldsymbol{P}\boldsymbol{J}$.
> 2. 令 $\boldsymbol{P}=\left[\boldsymbol{p}_1,\boldsymbol{p}_2,\dots,\boldsymbol{p}_n\right]$, 得到 $n$ 个线性方程, 按顺序求解出 $\boldsymbol{p}_1,\boldsymbol{p}_2,\dots,\boldsymbol{p}_n$ 的值.
> 3. 综合 $\boldsymbol{p}_1,\boldsymbol{p}_2,\dots,\boldsymbol{p}_n$, 得到 $\boldsymbol{P}$.

1. `2018-A` 求矩阵 $\boldsymbol{A}=\begin{bmatrix}-3&3&-2\\0&-1&0\\8&6&5\end{bmatrix}$ 的不变因子, 初等因子和 Jordan 标准型.
2. `2018-B` 设 $\boldsymbol{A}= \begin{bmatrix}3&1&-1\\-2&0&2\\-1&-1&3\end{bmatrix}$.
    1. 求 $\boldsymbol{A}$ 的 Jordan 标准形 $\boldsymbol{J}$.
    2. $\boldsymbol{A}$ 能否进行 Doolittle 分解, 为什么?
3. `2019-A` 已知矩阵 $\boldsymbol{A}=\begin{bmatrix}-2&0&0\\2&2&6\\0&4&4\end{bmatrix}$, 求 $\boldsymbol{A}$ 的 Jordan 标准型及 $\boldsymbol{P}$, 使得 $\boldsymbol{P}^{-1}\boldsymbol{A}\boldsymbol{P}$ 为 $\boldsymbol{A}$ 的 Jordan 标准型.
4. `2019-B` 已知矩阵 $\boldsymbol{A}=\begin{bmatrix}-1&0&0\\1&1&3\\0&2&2\end{bmatrix}$.
    1. 试求 $\boldsymbol{\boldsymbol{A}}$ 的不变因子, 初等因子, Jordan 标准形 $\boldsymbol{J}$, 并求相似矩阵 $\boldsymbol{P}$, 使得 $\boldsymbol{P}^{-1}\boldsymbol{\boldsymbol{A}P}= \boldsymbol{J}$.
    2. 计算 $\boldsymbol{\boldsymbol{A}}$ 的谱半径 $\rho(\boldsymbol{\boldsymbol{A}})$, $\left\|\boldsymbol{\boldsymbol{A}}\right\|_1$, $\operatorname{cond}_1\left\| \boldsymbol{\boldsymbol{A}}\right\|$.
5. `2020-A` 已知矩阵 $\boldsymbol{A}=\begin{bmatrix}0&-1&2\\3&-4&6\\1&-1&1\end{bmatrix}$, 求 $\boldsymbol{A}$ 的 Jordan 标准型.
6. `2020-B` 已知矩阵 $\boldsymbol{A}=\begin{bmatrix}1&a&b&0\\0&1&c&0\\0&0&2&0\\0&0&0&1\end{bmatrix}$, 其中 $a$, $b$, $c$ 为实数.
    1. 求 $\boldsymbol{A}$ 所有可能的 Jordan 标准型.
    2. 给出 $\boldsymbol{A}$ 可对角化的条件.
7. `2021-A` 已知矩阵 $\boldsymbol{B}=\begin{bmatrix}1&1&0\\-4&5&0\\-2&1&3\end{bmatrix}$, 求 $\boldsymbol{B}$ 的 Jordan 标准型.
8. `2020-B` 已知矩阵 $\boldsymbol{A}=\begin{bmatrix}0&0&2\\0&0&0\\0&0&0\end{bmatrix}$, 求 $\boldsymbol{A}$ 的 Jordan 标准型.
9. `2022-A` 求矩阵 $\boldsymbol{A}=\begin{bmatrix}17&0&-25\\0&3&0\\9&0&-13\end{bmatrix}$ 的不变因子, 初等因子和 Jordan 标准型.
10. `2023-A` 求矩阵 $\boldsymbol{A}=\begin{bmatrix}2&-1&1\\2&2&-1\\1&2&-1\end{bmatrix}$ 的不变因子, 初等因子和 Jordan 标准型.

### 盖尔圆

> [!tip] 盖尔圆与特征值估计问题的一般求解策略
> 
> - 盖尔圆的计算公式: 令 $R_i=\sum_{j=1,j\ne i}^n|a_{ij}|$, 称复平面上的圆盘 $G_i=\{z\in\mathbb{C}|\left|z-a_ii\right|\le R_i\}$ 为矩阵 $\boldsymbol{A}$ 的第 $i$ 个(行)盖尔圆.
> - 盖尔圆确定特征值的范围: 若矩阵 $\boldsymbol{A}$ 的某一联通部分 $\boldsymbol{S}$ 由 $\boldsymbol{A}$ 的 $k$ 个盖尔圆构成, 则 $\boldsymbol{S}$ 中有且仅有 $\boldsymbol{A}$ 的 $k$ 个特征值.
> - 缩放盖尔圆以进行特征值隔离: 利用相似变换保持特征值不变的特性, 取 $\boldsymbol{D}=\operatorname{diag}(d_1,d_2,\dots,d_n)$, 其中除了一个 $d_i$ 不为 $1$ 以外, 其余 $d_j$ 均为 $1$. 对 $\boldsymbol{A}$ 做相似变换 $\boldsymbol{D}^{-1}\boldsymbol{A}\boldsymbol{D}$, 则得到的新矩阵相比 $\boldsymbol{A}$, 当 $d_i>1$ 时, 第 $i$ 个盖尔圆缩小而其余的 $n-1$ 个盖尔圆放大; 反之, 当 $d_i<1$ 时, 第 $i$ 个盖尔圆放大而其余的 $n-1$ 个盖尔圆缩小.

1. `2018-A` 证明矩阵 $\boldsymbol{A}=\begin{bmatrix}20&5&0.8\\4&10&1\\1&2&10i\end{bmatrix}$ 有 3 个互异特征值.
2. `2019-B` 证明矩阵 $\boldsymbol{\boldsymbol{A}}=\begin{bmatrix}0&0.8&-1\\0.1&2&-0.1\\0.2&0.7&3\end{bmatrix}$ 有 3 个互异特征值.
3. `2020-A` 估计矩阵 $\boldsymbol{A}=\begin{bmatrix}-1&1+i&2\\2i&0&-i\\-2&1&3+i\end{bmatrix}$ 特征值的分布范围.
4. `2020-B` 用盖尔圆定理证明矩阵 $\boldsymbol{A}=\begin{bmatrix}9&i&-1\\1&i&1\\i&1&3\end{bmatrix}$ 有互异特征值.
5. `2021-B` 设 $\boldsymbol{A}=\begin{bmatrix}10&8&-1\\1&20&1\\1&8&30\end{bmatrix}$. 写出 $\boldsymbol{A}$ 的所有行盖尔圆盘, 并从 $\operatorname{diag}(\dfrac12,1,1)$, $\operatorname{diag}(1,\dfrac12,1)$, $\operatorname{diag}(1,1,\dfrac12)$ 中选择一个对角矩阵 $\boldsymbol{D}$, 使得 $\boldsymbol{D}^{-1}\boldsymbol{A}\boldsymbol{D}$ 的行盖尔圆盘两两不相交, 并证明 $\boldsymbol{A}$ 有三个互异实特征值.
6. `2022-A` 证明矩阵 $\boldsymbol{A}=\begin{bmatrix}9&1&1\\1&0&\dfrac{1}{2}\\1&1&3\end{bmatrix}$ 有 3 个互异特征值.

### 幂迭代法与逆幂迭代法

> [!tip] 幂迭代法与逆幂迭代法的规范化公式
> 
> 1. 使用幂迭代法求矩阵的按模最大特征值的规范化公式为 $\begin{cases}\boldsymbol{u}^{(0)}=\boldsymbol{v}^{(0)}\neq\boldsymbol0\\\boldsymbol{v}^{(k)}=\boldsymbol{A}\boldsymbol{u}^{(k-1)}\\m^{(k)}=\max(v^{(k)}_i)\\\boldsymbol{u}^{(k)}=\dfrac{\boldsymbol{v}^{(k)}}{m^{(k)}}\end{cases}$. 迭代结束时, $m^{(k)}$ 是按模最大特征值, 其对应的特征向量为 $\boldsymbol{u}^{(k)}$.
> 2. 使用逆幂迭代法求矩阵的按模最小特征值的规范化公式为 $\begin{cases}\boldsymbol{u}^{(0)}=\boldsymbol{v}^{(0)}\neq\boldsymbol0\\\boldsymbol{A}\boldsymbol{v}^{(k)}=\boldsymbol{u}^{(k-1)}\\m^{(k)}=\max(v^{(k)}_i)\\\boldsymbol{u}^{(k)}=\dfrac{\boldsymbol{v}^{(k)}}{m^{(k)}}\end{cases}$. 迭代结束时, $\dfrac1{m^{(k)}}$ 是按模最小特征值, 其对应的特征向量为 $\boldsymbol{u}^{(k)}$.
> 3. 带原点位移的逆幂迭代法是在给定一个接近于某特征值 $\lambda_i$ 的参数 $p$ 的情况下, 使用带原点位移的逆幂迭代法规范化公式 $\begin{cases}\boldsymbol{u}^{(0)}=\boldsymbol{v}^{(0)}\neq\boldsymbol0\\(\boldsymbol{A}-p\boldsymbol{I})\boldsymbol{v}^{(k)}=\boldsymbol{u}^{(k-1)}\\m^{(k)}=\max(v^{(k)}_i)\\\boldsymbol{u}^{(k)}=\dfrac{\boldsymbol{v}^{(k)}}{m^{(k)}}\end{cases}$ 计算的方法. 迭代结束时, $p+\dfrac1{m^{(k)}}$ 是 $\lambda_i$ 的近似值, 其对应的特征向量为 $\boldsymbol{u}^{(k)}$. 类似但有所差别的, 带原点位移的幂迭代法用于幂迭代法的加速, 但所求的仍然是按模最大的特征值. 该说法成立的一个重要先验知识是: 如果 $\boldsymbol{A}$ 是一个矩阵, 且 $\lambda$ 是其特征值, 那么对于任何可解析函数 $f(\cdot)$, 矩阵 $f(\boldsymbol{A})$ 的特征值是 $f(\lambda)$.

1. `2019-A` 描述求解矩阵 $\boldsymbol{A}$ 的最靠近 $\lambda^*$ 的特征值的步骤.
2. `2021-A` 写出求矩阵 $\boldsymbol{A}=\begin{bmatrix}3&2\\4&5\end{bmatrix}$ 的按模最大特征值及其对应特征向量的规范化幂法公式, 并取初值 $\boldsymbol{u}^{(0)}=\begin{bmatrix}1\\1\end{bmatrix}$ 计算两步. 结果用分数表示.
3. `2023-A` 写出逆幂法计算矩阵 $\boldsymbol{A}=\begin{bmatrix}0.1&0.1&0.1\\2&4&1\\1&1&10\end{bmatrix}$ 按模最小特征值及其对应特征向量的格式, 并以 $\boldsymbol{v}^{(0)}=\begin{bmatrix}0\\1\\2\end{bmatrix}$ 为初始值迭代一次.

## 线性方程组

### 线性方程组的数值解法

1. `2018-B` 用列主元 Gauss 消去法解方程组 $\begin{bmatrix}-6&4&12\\10&-7&0\\-5&1&-5\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}8\\7\\-6\end{bmatrix}$.
2. `2020-A` 用列主元 Gauss 消去法解方程组 $\begin{bmatrix}-1&2&1\\6&-3&5\\5&2&-1\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}6\\15\\6\end{bmatrix}$.

### 线性方程组的迭代解法

> [!tip] 迭代法的收敛性
>
> 对于迭代法解线性方程组的一般形式, 即 $\boldsymbol{x}^{(k+1)}=\boldsymbol{B}\boldsymbol{x}^{(k)}+\boldsymbol{f}$, 其收敛的充要条件是迭代矩阵 $\boldsymbol{B}$ 收敛.
> 
> 特别地, 对于 Jacobi 迭代法与 Gauss-Seidel 迭代法, 将系数矩阵 $\boldsymbol{A}$ 拆分为严格下三角矩阵, 对角矩阵和严格上三角矩阵, 即 $\boldsymbol{L}+\boldsymbol{D}+\boldsymbol{U}$, 则:
> 
> - Jacobi 迭代法收敛的条件是 $\boldsymbol{B}_J$ 收敛, 等价于特征方程 $|\lambda\boldsymbol{D}+\boldsymbol{L}+\boldsymbol{U}|=0$ 求出按模最大特征值作为谱半径.
> - Gauss-Seidel 迭代法收敛的条件是 $\boldsymbol{B}_G$ 收敛, 等价于特征方程 $|\lambda(\boldsymbol{D}+\boldsymbol{L})+\boldsymbol{U}|=0$ 求出按模最大特征值作为谱半径.

1. `2018-B` 写出解方程组 $\begin{bmatrix}2&-1&3\\1&1&1\\1&1&-2\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}1\\1\\1\end{bmatrix}$ 的 Gauss-Seidel 迭代格式, 并讨论其敛散性.
2. `2019-B` 若 $\boldsymbol{\boldsymbol{A}}\in\mathbb{R}^{n\times n}$, 且 $\boldsymbol{\boldsymbol{A}}$ 对称正定, 最大和最小特征值分别为 $\lambda_{\max}$ 和 $\lambda_{\min}$. 现用迭代方法 $\boldsymbol{x}^{(k+1)}=\boldsymbol{x}^{(k)}-\alpha(\boldsymbol{\boldsymbol{A}}\boldsymbol{x}^{(k)}-\boldsymbol{b})$ 求解 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$.
    1. 证明迭代法收敛的充要条件是 $0<\alpha<2\lambda_{\max}^{-1}$.
    2. 问 $\alpha$ 为何值时, 迭代法收敛最快?
3. `2020-A` 写出求解线性方程组 $\begin{bmatrix}-2&2&3\\-4&2&1\\1&2&3\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}1\\1\\1\end{bmatrix}$ 的 Gauss-Seidel 迭代格式, 并讨论其敛散性.
4. `2020-B` 令 $\boldsymbol{A}=\begin{bmatrix}2&-1&0\\-1&2&a\\0&-1&2\end{bmatrix}$, 找出实数 $a$ 的最大范围使得 Gauss-Seidel 迭代法和 Jacobi 迭代法求解以 $\boldsymbol{A}$ 为系数的方程组同时收敛.
5. `2021-A` 写出求解线性方程组 $\begin{bmatrix}-2&1&0\\1&-2&1\\0&1&-2\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}-2\\1\\-4\end{bmatrix}$ 的 Jacobi 迭代格式, 并讨论其敛散性.
6. `2021-B` 考虑线性方程组 $\begin{bmatrix}3&1&-1\\-3&5&-1\\-3&11&15\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}4\\-12\\-2\end{bmatrix}$.
    1. 用 Doolittle 方法求解该线性方程组.
    2. 写出求解该线性方程组的 Gauss-Seidel 迭代格式, 判断它的敛散性并说明理由.
7. `2022-A` 设 $\boldsymbol{A}=\begin{bmatrix}1&3&-3\\1&1&1\\3&3&1\end{bmatrix}$, 判断使用 Gauss-Seidel 迭代法和 Jacobi 迭代法求解以 $\boldsymbol{A}$ 为系数的方程组的收敛性.
8. `2023-A` 对线性方程组 $\begin{bmatrix}2&2&1\\1&2&-2\\1&1&1\end{bmatrix}\boldsymbol{x}=\begin{bmatrix}1\\-3\\1\end{bmatrix}$, 
    1. 证明其 Jacobi 迭代收敛.
    2. 用 Jacobi 迭代结算近似解, 初始向量 $\boldsymbol{x}^{(0)}=\left(1, 1, 0\right)^{\rm T}$, 迭代 2 次, 结果用分数表示.

### 矩阵分解、广义逆与解线性方程组

> [!tip] 利用矩阵分解和广义逆求解线性方程组
> 
> - 使用 Doolittle 分解求解线性方程组, 即先解 $\boldsymbol{L}\boldsymbol{y}=\boldsymbol{b}$, 再解 $\boldsymbol{U}\boldsymbol{x}=\boldsymbol{y}$.
> - 使用广义逆 $\boldsymbol{A}^+$ 求解线性方程组, 需要先判断 $\boldsymbol{A}\boldsymbol{A}^+\boldsymbol{b}=\boldsymbol{b}$ 是否成立, 然后使用 $\boldsymbol{x}=\boldsymbol{A}^+\boldsymbol{b}$ 求解极小范数解或极小范数最小二乘解.

> 奇异值分解的步骤
> 
> - 计算 $\boldsymbol{A}^{\rm H}\boldsymbol{A}$ 的特征值和特征向量. 特征值开根得奇异值对角矩阵 $\boldsymbol{\Sigma}$.
> - 计算 $\boldsymbol{U}_1=\boldsymbol{A}\boldsymbol{V}_1\boldsymbol{\Sigma}^{-1}$. 将 $\boldsymbol{U}_1$ 增补为酉矩阵 $\boldsymbol{U}$.
> - $\boldsymbol{A}$ 的奇异值分解为 $\boldsymbol{A}=\boldsymbol{U}\begin{bmatrix}\boldsymbol{\Sigma}&0\\0&0\end{bmatrix}\boldsymbol{V}^\mathrm{H}$.
> - 通过奇异值分解推导广义逆 $\boldsymbol{A}^+$ 的公式为 $\boldsymbol{A}^+=\boldsymbol{V}\begin{bmatrix}\boldsymbol{\Sigma}^{-1}&0\\0&0\end{bmatrix}\boldsymbol{U}^\mathrm{H}$

1. `2018-A` 已知 $\boldsymbol{A}=\begin{bmatrix}1&0&-1&1\\0&2&2&2\\-1&4&5&3\end{bmatrix}$, $\boldsymbol{b}=\begin{bmatrix}4\\-2\\-2\end{bmatrix}$.
    1. 求 $\boldsymbol{A}$ 的满秩分解.
    2. 求 $\boldsymbol{A}^+$.
    3. 判断 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ 是否有解. 有解时, 求通解及极小范数解; 无解时, 求最小二乘解及极小范数最小二乘解.
2. `2018-B` 已知 $\boldsymbol{A}=\begin{bmatrix}1&0&0\\0&1&-1\\1&0&0\\2&1&-1\end{bmatrix}$.
    1. 求 $\boldsymbol{A}$ 的满秩分解.
    2. 求 $\boldsymbol{A}^+$.
3. `2019-A` 已知 $\boldsymbol{A}=\begin{bmatrix}2&4&1&1\\1&2&-1&2\\-1&-2&-2&1\end{bmatrix}$, $\boldsymbol{b}=\begin{bmatrix}1\\2\\1\end{bmatrix}$.
    1. 求 $\boldsymbol{A}$ 的满秩分解.
    2. 求 $\boldsymbol{A}^+$.
    3. 判断 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ 是否有解. 有解时, 求极小范数解; 无解时, 求极小范数最小二乘解.
4. `2019-B` 已知 $\boldsymbol{A}=\begin{bmatrix}1&1&0&1\\0&1&1&0\\1&2&1&1\end{bmatrix}$, $b=\begin{bmatrix}1\\1\\2\end{bmatrix}$.
    1. 求 $\boldsymbol{A}$ 的满秩分解.
    2. 求 $\boldsymbol{A}^+$.
    3. 判断 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ 是否有解. 有解时, 求极小范数解; 无解时, 求极小范数最小二乘解.
5. `2020-A` 已知 $\boldsymbol{A}=\begin{bmatrix}1&2&2&-1\\1&1&1&-1\\-2&-1&-1&2\end{bmatrix}$, $\boldsymbol{b}=\begin{bmatrix}1\\1\\1\end{bmatrix}$.
    1. 求 $\boldsymbol{A}$ 的满秩分解.
    2. 求 $\boldsymbol{A}^+$.
    3. 求线性方程组 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ 的极小范数解或极小范数最小二乘解.
6. `2020-B` 已知 $\boldsymbol{A}=\begin{bmatrix}2&1&1\\1&2&1\\0&3&2\end{bmatrix}$, $b=\begin{bmatrix}1\\0\\0\end{bmatrix}.$
    1. 求 $\boldsymbol{A}$ 的 Doolittle 分解.
    2. 用 LU 分解法求解方程组 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$.
7. `2020-B` 已知 $\boldsymbol{A}=\begin{bmatrix}1&2&0\\0&0&1\\2&4&0\end{bmatrix}$, $b=\begin{bmatrix}0\\1\\1\end{bmatrix}$.
    1. 求 $\boldsymbol{A}$ 的奇异值分解.
    2. 求 $\boldsymbol{A}^+$.
    3. 求矛盾方程组 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ 的极小范数最小二乘解.
8. `2021-A` 已知 $\boldsymbol{A}=\begin{bmatrix}1&2&2&1\\1&1&1&1\\2&1&1&2\end{bmatrix}$.
    1. 求 $\boldsymbol{A}$ 的满秩分解.
    2. 求 $\boldsymbol{A}^+$.
9. `2022-A` 已知 $\boldsymbol{A}=\begin{bmatrix}1&-2&2\\-2&4&-4\\-1&2&-2\end{bmatrix}$, $\boldsymbol{b}=\begin{bmatrix}1\\-2\\-1\end{bmatrix}$.
    1. 求 $\boldsymbol{A}$ 的满秩分解.
    2. 求 $\boldsymbol{A}^+$.
    3. 判断 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ 是否有解. 有解时, 求极小范数解; 无解时, 求极小范数最小二乘解.
10. `2023-A` 已知 $\boldsymbol{A}=\begin{bmatrix}1&1&0&1\\0&1&1&0\\1&2&1&1\end{bmatrix}$, $\boldsymbol{b}=\begin{bmatrix}1\\2\\2\end{bmatrix}$.
    1. 求 $\boldsymbol{A}$ 的满秩分解.
    2. 求 $\boldsymbol{A}^+$.
    3. 判断 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ 是否有解. 有解时, 求极小范数解; 无解时, 求极小范数最小二乘解.

## 线性规划问题

> [!tip] 注意事项
>
> 如果将原目标化为标准型时, 将 $\max$ 任务通过取反化为了 $\min$ 任务, 则需要在求得 $\min$ 的目标后取反回到 $\max$ 任务.
> 
> 二阶段法:
> 
> 1. 第一阶段结束的条件是: 判别数都非正, 人工变量变为非基变量.
> 2. 第二阶段**不考虑**人工变量.

### 单纯形法

1. `2018-A` 用单纯形表法求解 $\begin{cases}\min&-10x_1-6x_2-4x_3\\s.t.&x_1+x_2+x_3\le100\\&10x_1+4x_2+5x_3\le600\\&2x_1+2x_2+6x_3\le300\\&x_1, x_2, x_3\ge0\end{cases}$.
2. `2018-B` 用单纯形表法求解 $\begin{cases}\min&-4x_1-6x_2-18x_3\\s.t.&x_1+3x_3\le3\\&x_2+2x_3\le5\\&x_1\ge0, x_2\ge0, x_3\ge0\end{cases}$.
3. `2019-A` 用单纯形表法求解 $\begin{cases}\min&x_1-2x_2+x_3\\s.t.&2x_1+x_2-x_3\le5\\&4x_1-2x_2+3x_3\le2\\&-x_1+x_2-x_3\le1\\&x_1, x_2, x_3\ge0\end{cases}$.
4. `2020-A` 用单纯形表法求解 $\begin{cases}\min&-2x_1-x_2\\s.t.&x_1+x_2\le5\\&-x_1+x_2\le0\\&6x_1+2x_2\le21\\&x_i\ge0, j=1, 2\end{cases}$.
5. `2021-A` 用单纯形表法求解 $\begin{cases}\min&-3x_1-5x_2\\s.t.&x_1\le4\\&x_2\le6\\&3x_1+2x_2\le18\\&x_j\ge0, j=1, 2\end{cases}$.
6. `2021-B` 用单纯形表法求解 $\begin{cases}\min&-x_1-2x_2\\s.t&x_2\le3\\&3x_1+x_2\le12\\&x_1+x_2\le5\\&x_1,x_2\ge0.\end{cases}$.
7. `2022-A` 用单纯形表法求解 $\begin{cases}\min&-50x_1-30x_2\\s.t.&4x_1+3x_2\le120\\&2x_1+x_2\le50\\&x_1, x_2\ge0\end{cases}$.
8. `2023-A` 用单纯形表法求解 $\begin{cases}\max&x_1-2x_2+x_3\\s.t.&-x_1+x_2+x_3=2\\&4x_1+3x_2\le6\\&2x_1-x_2\le2\\&x_1, x_2, x_3\ge0\end{cases}$.

### 二阶段法

1. `2019-A` 说明该问题的求解思路: $\begin{cases}\min&x_1-2x_2+3x_3\\s.t.&2x_1+x_2-x_3\ge5\\&4x_1-2x_2+3x_3\ge3\\&-x_1+x_2-x_3=2\\&x_1, x_2, x_3\ge0\end{cases}$.
2. `2019-B` 用二阶段法求解 $\begin{cases}\min&x_1-2x_2+x_3\\s.t&x_1+x_2-2x_3+x_4=10\\&2x_1-x_2+4x_3\le8\\&-x_1+2x_2-4x_3\le4\\&x_1, x_2, x_3, x_4\ge0\end{cases}$.
3. `2020-B` 用二阶段法求解 $\begin{cases}\min&3x_1-2x_2+x_3\\s.t.&2x_1-3x_2+x_3=1\\&2x_1+3x_2\ge8\\&x_1, x_2, x_3\ge0\end{cases}$.

### 最速下降法

1. `2019-B` 利用最速下降法求解 $\min(x_1-1)^2+x_2^2$, 初始点取为 $x^{(1)}=\begin{bmatrix}1\\1\end{bmatrix}$, 迭代两次.
2. `2020-A` 利用最速下降法求解 $\min f(x)=2x_1^2+x_2^2-2x_1x_2$, 初始点取为 $x^{(1)}=\begin{bmatrix}1\\-1\end{bmatrix}$.

### 牛顿法

1. `2022-A` 写出求解无约束优化问题 $\min_{\boldsymbol{x}\in \mathbb R^n}f(\boldsymbol{x})$ 的牛顿法迭代公式, 给出算法收敛阶数.

### 共轭梯度法

1. `2018-A` 用 FR 共轭梯度法求解 $\min2x_1^2+x_2^2$, 初始点取为 $x^{(1)}=\begin{bmatrix}2\\2\end{bmatrix}$.
2. `2021-B` 用 FR 共轭梯度法求解 $\min f(x)=\frac{1}{2}x_1^2-x_1x_2+x_2^2-x_1$, 初始点取为 $x^{(1)}=\begin{bmatrix}0\\0\end{bmatrix}$.

## 非线性规划问题

### 罚函数法

#### 外点罚函数

> [!tip] 外点罚函数的一般求解策略
>
> 1. 构造罚函数 $F(\boldsymbol{x}, \sigma)=f(\boldsymbol{x})+\sigma[\max(0,-g(\boldsymbol{x}))]^2$.
> 2. 分为 $0$ 更大和 $-g(\boldsymbol{x})$ 更大两种情况讨论.
>     1. $0$ 更大时, $F(\boldsymbol{x}, \sigma)=f(\boldsymbol{x})$. 令 $\nabla F(\boldsymbol{x})=0$ 直接解出 $\boldsymbol{x}$. 检查是否满足约束.
>     2. $-g(\boldsymbol{x})$ 更大时, 令 $\nabla F(\boldsymbol{x})=0$, 写出 $\boldsymbol{x}(\sigma)$ 并将其代入 $\nabla^2 F(\boldsymbol{x})=0$ 检查正定性. 若正定则 $\boldsymbol{x}(\sigma)$ 是极小值点, 令 $\sigma\to+\infty$ 得到 $\boldsymbol{x}^*$.

1. `2021-A` 用外点罚函数法求解 $\begin{cases}\min&(x_1-2)^2+x_2^2\\s.t.&x_2-1\ge0&\end{cases}$.
2. `2022-A` 用外点罚函数法求解 $\begin{cases}\min&\frac{1}{2}x_1^2+\frac{1}{6}x_2^2\\s.t.&x_1+x_2\ge1&\end{cases}$.

#### 内点罚函数

> [!tip] 内点罚函数问题的一般求解策略
> 
> 1. 将题设化为标准型: 最小化问题 $\min f(\boldsymbol{x})$ 与 $g_i(\boldsymbol{x})\ge0$ 条件. 
> 2. 建立罚函数 $F(\boldsymbol{x}, \mu)=f(\boldsymbol{x})-\mu\sum_ig_i(\boldsymbol{x})$ 和条件 $\begin{cases}g_i(\boldsymbol{x})\ge0\\\mu\ge0\end{cases}$.
> 3. 令 $\nabla F=0$, 得到所有可能的驻点, 并根据条件筛选出符合条件的驻点 $\boldsymbol{x}(\mu)$.
> 4. 证明 $\nabla F^2(\boldsymbol{x}(\mu))$ 正定.
> 5. 令 $\mu\to0$, 得到最优解 $\boldsymbol{x}^*$ 和最优值 $f_{\min}$.

1. `2018-A` 用倒数障碍内点罚函数法求解 $\begin{cases}\min&x_1^2-6x_1+2x_2+9\\s.t.&x_1\ge3\\&x_2\ge3\end{cases}$.
2. `2018-B` 考虑极小化问题 $\begin{cases}\min&x\\s.t.&x^2\ge0\\&x+1\ge0\end{cases}$, 写出该问题的对数障碍罚函数, 并用解析法找出局部极小点.
3. `2019-A` 用对数障碍内点罚函数法求解 $\begin{cases}\min&x_1^2-4x_1+3x_2\\s.t.&x_1\ge2\\&x_2\ge3\end{cases}$.
4. `2019-B` 用对数障碍内点罚函数法求解 $\begin{cases}\min&\frac{1}{8}(x_1-1)^2+x_2\\s.t.&x_1+1\ge0\\&x_2\ge0.\end{cases}$.
5. `2020-A` 用对数障碍内点罚函数法求解 $\begin{cases}\min&x_1^2+x_2^2\\s.t.&x_1\ge1\\&x_2\ge0\end{cases}$.
6. `2020-B` 用对数障碍内点罚函数法求解 $\begin{cases}\min&\frac{1}{2}x_1^2+\frac{1}{2}x_2^2-x_1\\s.t.&x_1+1\ge0\\&x_2\ge0\end{cases}$.
7. `2023-A` 用对数障碍内点罚函数法求解 $\begin{cases}\min&(x_1-2)^2+(x_2-1)^2\\s.t.&x_1+x_2\le2\end{cases}$.

### K-K-T

1. `2018-B` 求极小化问题的 K-K-T 点: $\begin{cases}\min&(x_1-4)^2+(x_2-4)^2\\s.t.&-x_1-x_2+4\ge0\\&-x_1-3x_2+9\ge0\end{cases}$.
2. `2020-B` 考虑非线性优化问题 $\begin{cases}\min&(x_1-1)(x_2+1)\\s.t.&x_1-x_2\ge0\\&x_2\ge0\end{cases}$.
    1. 求 K-K-T 点.
    2. 判断 K-K-T 点是否是局部最优解.

## 组合优化问题

### 模拟退火算法

> [!tip] 模拟退火算法的知识要点
> 
> - 模拟退火算法的计算步骤
> - Metropolis 接受准则

1. `2018-B` 试描述模拟退火算法中内循环终止准则.
2. `2021-A` 设初始解为 $x_0$ , 初始温度为 $t_0$, 给出模拟退火算法的计算步骤. 要有内循环和外循环的执行过程.
3. `2022-A` 简述模拟退火算法的规律, 并给出降温的常用方法.

### 遗传算法

> [!tip] 遗传算法的知识要点
>
> - 基本遗传算法的算法流程, 轮盘赌的实施方法.
> - 遗传算法中交叉运算/变异运算如何进行.

1. `2018-A` 给出遗传算法中变异运算的常用方法.
2. `2019-A` 讲述一下基本遗传算法的算法流程.
3. `2019-B` 简述遗传算法中轮盘赌选择过程的实施方法.
4. `2021-B` 在基本遗传算法中, 有通过轮盘赌的方法来选择染色体的过程, 请问轮盘赌如何实施?
