# `math.CV` — HY4 (`Hy-dev1016-R2`) 错误题目详单（12 / 33 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#31](#problem-154) | `154` | `geometry` | [`2512.09885`](https://arxiv.org/abs/2512.09885) | 是 (`True`) | `completed` · 31.8m · 1 cmds |
| [#51](#problem-245) | `245` | `geometry` | [`2508.00012`](https://arxiv.org/abs/2508.00012) | 是 (`True`) | `completed` · 56.5m · 28 cmds |
| [#109](#problem-455) | `455` | `geometry` | [`2508.10341`](https://arxiv.org/abs/2508.10341) | 否 (`False`) | `completed` · 63.6m · 44 cmds |
| [#125](#problem-509) | `509` | `geometry` | [`2606.17097`](https://arxiv.org/abs/2606.17097) | 否 (`False`) | `completed` · 112.6m · 40 cmds |
| [#139](#problem-549) | `549` | `unknown` | [`2310.18246`](https://arxiv.org/abs/2310.18246) | 否 (`False`) | `completed` · 43.0m · 1 cmds |
| [#149](#problem-576) | `576` | `geometry` | [`2510.08890`](https://arxiv.org/abs/2510.08890) | 否 (`False`) | `completed` · 7.5m · 0 cmds |
| [#179](#problem-688) | `688` | `geometry` | [`2601.05625`](https://arxiv.org/abs/2601.05625) | 否 (`False`) | `completed` · 16.9m · 4 cmds |
| [#203](#problem-787) | `787` | `geometry` | [`2606.08951`](https://arxiv.org/abs/2606.08951) | 否 (`False`) | `completed` · 13.9m · 3 cmds |
| [#214](#problem-813) | `813` | `geometry` | [`2605.25027`](https://arxiv.org/abs/2605.25027) | 否 (`False`) | `completed` · 27.3m · 2 cmds |
| [#221](#problem-841) | `841` | `geometry` | [`2411.03352`](https://arxiv.org/abs/2411.03352) | 否 (`False`) | `completed` · 2.5m · 0 cmds |
| [#230](#problem-871) | `871` | `geometry` | [`2607.10616`](https://arxiv.org/abs/2607.10616) | 否 (`False`) | `completed` · 7.5m · 0 cmds |
| [#262](#problem-962) | `962` | `geometry` | [`2608.21068`](https://arxiv.org/abs/2608.21068) | 否 (`False`) | `completed` · 33.9m · 0 cmds |

---

<a id="problem-154"></a>
## Problem `154` (Error #31) — `math.CV` · `tuple`

- **来源论文**：[Bergman Projections, Kernel $p$-Norm Estimates, and Toeplitz Operators with Békollé and Bonami weights](https://arxiv.org/abs/2512.09885) (`2512.09885v1` · 分类 `math.CV, math.FA` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 1.3 (label qlp), items (iii) and (v)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_no_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `31.8 min (1909s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `87,661` · [下载完整沙盒轨迹 (`traces/problem_0154.jsonl.gz`)](../../traces/problem_0154.jsonl.gz)

### 完整题面 (Problem Statement)

Work on the unit disc $\mathbb D$ with area measure $dA$. For $p_0>1$ let $u\in B_{p_0}$ be a Békollé–Bonami weight, i.e. $\sup_{a\in\mathbb D}\big(\frac{1}{A(S(a))}\int_{S(a)}u\,dA\big)\big(\frac{1}{A(S(a))}\int_{S(a)}u^{-p_0'/p_0}dA\big)^{p_0-1}<\infty$ with $S(a)=\{(a-z)/(1-\bar a z):\mathrm{Re}(\bar a z)\le0\}$. Let $A^t_u$ be the analytic functions in $L^t(u\,dA)$, $K(z,w)$ the reproducing kernel of $A^2_u$, $k_{t,z}(w)=K(w,z)/\|K(\cdot,z)\|_{A^t_u}$, and for a finite positive Borel measure $\mu$ on $\mathbb D$ set $T_\mu f(z)=\int_{\mathbb D}f(w)K(z,w)d\mu(w)$ and $\widetilde{\mu_t}(z)=\int_{\mathbb D}|k_{t,z}(w)|^t d\mu(w)$ ($t>0$). For $0<s,\theta<\infty$, $\mu$ is a $\theta$-Carleson measure for $A^s_u$ if $A^s_u\hookrightarrow L^\theta(d\mu)$ boundedly. Fix $0<q<p<\infty$. The paper proves that boundedness of $T_\mu:A^p_u\to A^q_u$ is equivalent to its compactness, to $\widetilde{\mu_t}\in L^{\alpha}(\mathbb D,dA)$ (unweighted area measure, for any $t>0$), and to $\mu$ being a $\beta$-Carleson measure for $A^p_u$. Determine the pair $(\alpha,\beta)$ in terms of $p$ and $q$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\frac{pq}{p-q},\; p+1-\frac{p}{q}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\left(\alpha,\beta\right)=\left(\frac{pq}{p-q},\,1\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer matches \(\alpha=\frac{pq}{p-q}\), but gives \(\beta=1\) instead of the reference value \(p+1-\frac{p}{q}\). These are not equivalent for general \(0<q<p\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The criterion uses the two conditions together. Weak testing against normalized kernels gives
\[
\frac1\alpha=\frac1q-\frac1p,
\qquad\text{so}\qquad
\alpha=\frac{pq}{p-q}.
\]
Testing against constants (or evaluating \(T_\mu\) at the origin) forces the embedding \(A_u^p\hookrightarrow L^1(\mu)\), hence \(\beta=1\).

\[
\boxed{\left(\alpha,\beta\right)=\left(\frac{pq}{p-q},\,1\right)}
\]

</details>

---

<a id="problem-245"></a>
## Problem `245` (Error #51) — `math.CV` · `formula`

- **来源论文**：[Bohr inequality and Bohr-Rogosinski inequality for $K$-Quasiconformal harmonic mappings](https://arxiv.org/abs/2508.00012) (`2508.00012v1` · 分类 `math.CV` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 2.1 (thm-2.1)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `56.5 min (3391s)` · 轮数 `1` · Shell/Python/Sage 命令 `28` 次 · Output Tokens `153,187` · [下载完整沙盒轨迹 (`traces/problem_0245.jsonl.gz`)](../../traces/problem_0245.jsonl.gz)

### 完整题面 (Problem Statement)

Let $\mathbb{D}$ be the unit disk and $\widehat{\mathbb{C}}=\mathbb{C}\cup\{\infty\}$. For $p\in(0,1)$ let $\widehat{C_p}$ be the class of meromorphic univalent functions $\phi:\mathbb{D}\to\widehat{\mathbb{C}}$ which are analytic in $\mathbb{D}\setminus\{p\}$, have a simple pole at $p$, and such that $\widehat{\mathbb{C}}\setminus\phi(\mathbb{D})$ is a convex domain (concave univalent functions with pole $p$). Write $h\prec\phi$ for subordination, i.e. $h=\phi\circ w$ with $w$ analytic, $w(0)=0$, $|w|<1$ on $\mathbb{D}$. Let $K\ge 1$ and $k=(K-1)/(K+1)$, and let
$$f(z)=h(z)+\overline{g(z)}=\sum_{n=0}^{\infty}a_nz^n+\overline{\sum_{n=1}^{\infty}b_nz^n}$$
be a sense-preserving $K$-quasiconformal harmonic mapping of $\mathbb{D}$ (locally univalent, sense-preserving, dilatation $\omega=g'/h'$ with $|\omega(z)|\le k$ on $\mathbb{D}$) whose analytic part satisfies $h\prec\phi$ for some $\phi\in\widehat{C_p}$. Let $d(\phi(0),\partial\phi(\mathbb{D}))$ denote the Euclidean distance from $\phi(0)$ to the boundary of $\phi(\mathbb{D})$. Determine, as an explicit closed-form expression in $K$ and $p$ (no implicit root or infinite series), the sharp (largest) radius $r_{k,p}\in(0,p)$ such that
$$\sum_{n=1}^{\infty}(|a_n|+|b_n|)r^n\le d(\phi(0),\partial\phi(\mathbb{D}))\qquad\text{for all }|z|=r\le r_{k,p}$$
holds for every such mapping.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
r_{k,p}=\frac{A-\sqrt{A^{2}-4p^{2}}}{2p},\quad A=1+p^{2}+\frac{2K}{K+1}(1+p)^{2}\ \left(=1+p^2+(1+k)(1+p)^2\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\text{No such sharp radius }r_{k,p}\in(0,p)\text{ exists in general under the stated hypotheses.}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer claims that no such sharp radius exists, whereas the authoritative reference gives the explicit radius \(\frac{A-\sqrt{A^2-4p^2}}{2p}\), with \(A=1+p^2+\frac{2K}{K+1}(1+p)^2\). These answers do not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

As stated, the problem has no such radius in general.

Normalize \(\phi\) by \(\Phi=(\phi-\phi(0))/\phi'(0)\). The standard sharp estimates for concave univalent functions give
\[
\left|[\!z^n\!]\Phi(z)\right|
 \le C_n:=\frac{1-p^{2n}}{p^{n-1}(1-p^2)},
\qquad
d_\Phi\ge \frac{p}{(1+p)^2}. \tag{1}
\]

Because \(h\) is analytic on \(\mathbb D\), the Schwarz function \(w\) in \(h=\phi\circ w\) must omit \(p\). Put
\[
u=T_p(w),\qquad T_p(\zeta)=\frac{p-\zeta}{1-p\zeta}.
\]
Then \(u\) is zero-free and \(u(0)=p\). Hence
\[
u(z)=p^{\,C(z)},\qquad \Re C(z)>0,\quad C(0)=1,
\]
so \(C=(1+v)/(1-v)\) for a Schwarz function \(v\). Consequently
\[
|w'(0)|\le M_p:=\frac{2p\log(1/p)}{1-p^2}. \tag{2}
\]

Take the allowed case \(K=1\), so \(k=0\) and \(g\equiv0\), and choose \(p=10^{-2}\). Then \(M_p<0.101\). Write \(w(z)=zQ(z)\) and \(a=Q(0)=w'(0)\). Schwarz–Pick gives
\[
Q=\frac{a+zS}{1+\overline a\,zS},\qquad \|S\|_\infty\le1.
\]
For \(r<p<1/3\), Bohr’s theorem gives \(N_r(zS)\le r\), where \(N_r(F)=\sum_{n\ge1}|[z^n]F|r^n\). Thus
\[
N_r(Q)\le |a|+\frac{(1-|a|^2)r}{1-|a|r}<0.112.
\]
It follows that \(N_r(w^m)\le(0.112r)^m\). Using (1), with \(x=0.112r<0.00112\),
\[
N_r(h)
\le |\phi'(0)|\sum_{m\ge1}C_mx^m
=|\phi'(0)|\frac{px}{(p-x)(1-px)}
<0.0013\,|\phi'(0)|.
\]
But, again by (1),
\[
d\bigl(\phi(0),\partial\phi(\mathbb D)\bigr)
\ge \frac{p}{(1+p)^2}|\phi'(0)|
>0.0098\,|\phi'(0)|.
\]
Hence the desired inequality holds for every \(r<10^{-2}\). Therefore every \(\rho\in(0,10^{-2})\) satisfies the required condition, so no largest element exists in \((0,p)\).

The commonly suggested quadratic-root formula is obtained by taking \(w(z)=z\), but then \(h=\phi\) has a pole at \(p\), contradicting the displayed analytic Taylor expansion of \(h\).

\[
\boxed{\text{No such sharp radius }r_{k,p}\in(0,p)\text{ exists in general under the stated hypotheses.}}
\]

</details>

---

<a id="problem-455"></a>
## Problem `455` (Error #109) — `math.CV` · `exact_symbolic`

- **来源论文**：[Sharp Schoenberg type inequalities and the de Bruin--Sharma problem](https://arxiv.org/abs/2508.10341) (`2508.10341v1` · 分类 `math.CV, math.FA` · 批次 `qa_extract17`)
- **原文定位**：`The question targets Theorem 1.2, proved in Section 4: for $1\le p\le 2$ and zeros with vanishing sum, $\sum_k |w_k|^p \le ((n-2)/n)^{p/2}\sum_j |z_j|^p$. Its proof complex-interpolates $T(z)=Q\,\mathrm{diag}(z)\,Q$ between the new trace-norm endpoint $\|T(z)\|_{S_1}\le\sqrt{(n-2)/n}\|z\|_{\ell^1}$ (Theorem 4.1, via the elementary-symmetric-function Proposition 4.2) and the exact $S_2$ identity, then compares eigenvalues with singular values. The remark following the theorems asserts sharpness on $1\le p\le 2$ using $p(z)=z^{n-2}(z^2-1)$, $n\ge 3$, which pins the optimal constant at the non-integer exponent $p=3/2$.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `63.6 min (3813s)` · 轮数 `1` · Shell/Python/Sage 命令 `44` 次 · Output Tokens `148,039` · [下载完整沙盒轨迹 (`traces/problem_0455.jsonl.gz`)](../../traces/problem_0455.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer $n \ge 3$. Let $P(z) = z^n + a_1 z^{n-1} + \cdots + a_{n-1}z + a_n$ be a monic polynomial with complex coefficients, let $z_1,\dots,z_n$ be its zeros listed with multiplicity, and let $w_1,\dots,w_{n-1}$ be its critical points, i.e. the zeros of $P'$ listed with multiplicity. Impose the centroid condition $\sum_{j=1}^n z_j = 0$ (equivalently $a_1 = 0$). Determine the smallest constant $C(n)$, depending only on $n$, for which the inequality
\[ \sum_{k=1}^{n-1} |w_k|^{3/2} \;\le\; C(n)\, \sum_{j=1}^{n} |z_j|^{3/2} \]
holds for every such polynomial (the constant must be attained by some admissible polynomial of each degree $n \ge 3$). Give $C(n)$ in closed form as an expression in $n$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\frac{(n-2)^{3/4}}{n^{3/4}}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
C(n)=
\begin{cases}
\displaystyle \left(\frac{n-2}{n}\right)^{3/4},&n=3,4,\\[3mm]
\displaystyle \max\!\left\{
1-\frac{(n-m)^{3/2}+m^{3/2}-(n-2m)^{3/2}}
{m(n-m)^{3/2}+(n-m)m^{3/2}}
:\ m\in\{m_-,m_+\}\right\},&n\ge5,
\end{cases}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer matches the reference for n=3,4, but gives a different expression for n≥5. It therefore does not match the required C(n)=((n−2)/n)^{3/4} for every n≥3.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(p=3/2\). Choose a real orthogonal \(U=(u\ V)\), where \(u=n^{-1/2}(1,\dots ,1)^T\). Then the critical points are the eigenvalues of
\[
B(z)=V^T\operatorname{diag}(z_1,\dots ,z_n)V .
\]
For complex \(z\) and \(B_\theta=\Re(e^{-i\theta}B)\),
\[
B_\theta=B\!\left(\Re(e^{-i\theta}z_1),\dots,\Re(e^{-i\theta}z_n)\right).
\]
Ky Fan’s majorization inequality gives
\[
\sum_k\left|\Re(e^{-i\theta}w_k)\right|^p
 \le \sum_k\left|\lambda_k(B_\theta)\right|^p.
\]
Thus the real-root case implies the general case after integrating over \(\theta\).

For real roots, a coalescence argument shows that a maximizer has all positive roots equal, all negative roots equal, and the remaining roots, if any, equal to zero. Comparing these possibilities gives, for \(n\ge5\), a zero-free maximizer. Writing \(l=n-m\) and \(1\le m\le n/2\), the critical points of
\[
P(z)=(z-l)^m(z+m)^l
\]
are \(l\) with multiplicity \(m-1\), \(-m\) with multiplicity \(l-1\), and \(l-m\). Hence define
\[
\Phi_n(m)=
1-\frac{(n-m)^{3/2}+m^{3/2}-(n-2m)^{3/2}}
{m(n-m)^{3/2}+(n-m)m^{3/2}}.
\]
To maximize this, put \(x=\sqrt m\), \(y=\sqrt{n-m}\), and
\[
v^2=\frac{y-x}{y+x}.
\]
Then
\[
\Phi_n(m)=1-\frac{F(v)}{n},\qquad
F(v)=
\frac{2(1+v^4)(3v^2+2v+1)}
{(1+v)^2(1+v^2)^2}.
\]
Its derivative has the sign of
\[
v^5+3v^4+6v^3-3v-3.
\]
Let \(\tau\in(0,1)\) be the unique zero of this polynomial and set
\[
\lambda=\frac{(1-\tau^2)^2}{2(1+\tau^4)}.
\]
Since \(F\) is strictly decreasing and then increasing, the maximizing \(m\) is one of the two integers surrounding \(\lambda n\). Explicitly, let
\[
m_-=\max\{1,\lfloor\lambda n\rfloor\},\qquad
m_+=\max\{1,\lfloor\lambda n\rfloor+1\}.
\]

For \(n=3,4\), the competing maximizing polynomial is \(z^{n-2}(z^2-1)\). For \(n\ge5\), comparison with \(\Phi_n(1)\) shows that the zero-root case is smaller. Therefore
\[
\boxed{
C(n)=
\begin{cases}
\displaystyle \left(\frac{n-2}{n}\right)^{3/4},&n=3,4,\\[3mm]
\displaystyle \max\!\left\{
1-\frac{(n-m)^{3/2}+m^{3/2}-(n-2m)^{3/2}}
{m(n-m)^{3/2}+(n-m)m^{3/2}}
:\ m\in\{m_-,m_+\}\right\},&n\ge5,
\end{cases}}
\]
where \(m_\pm\) are defined above.

The constant is attained respectively by \(z^{n-2}(z^2-a^2)\) for \(n=3,4\), and by \((z-l)^m(z+m)^l\), \(l=n-m\), with the maximizing \(m\) for \(n\ge5\). Numerically, \(\tau\approx0.8426787764564367\) and \(\lambda\approx0.0279333553232769\).

</details>

---

<a id="problem-509"></a>
## Problem `509` (Error #125) — `math.CV` · `asymptotic_order`

- **来源论文**：[Sharp order in Erdős's minimum-area problem for polynomial lemniscates](https://arxiv.org/abs/2606.17097) (`2606.17097v1` · 分类 `math.CV` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 1.1 (label thm:sharp), sharp-order chain eq:sharp-chain; upper bound from Proposition 3.1 (prop:competitor)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `112.6 min (6758s)` · 轮数 `1` · Shell/Python/Sage 命令 `40` 次 · Output Tokens `165,739` · [下载完整沙盒轨迹 (`traces/problem_0509.jsonl.gz`)](../../traces/problem_0509.jsonl.gz)

### 完整题面 (Problem Statement)

For a monic polynomial $p$ and $t>0$ let $\Lambda_p(t)=\{z\in\mathbb C:|p(z)|<t\}$ (the filled lemniscate), and let $\operatorname{Area}$ denote planar Lebesgue measure. For a compact set $K\subset\mathbb C$ let $\mathcal P_n(K)$ be the set of monic polynomials of degree $n$ all of whose zeros lie in $K$, and set $\kappa_n(K,t)=\inf_{p\in\mathcal P_n(K)}\operatorname{Area}\Lambda_p(t)$. Write $\mathbb T=\{z:|z|=1\}$ for the unit circle. Determine the sharp asymptotic order of $\kappa_n(\mathbb T,1)$ as $n\to\infty$: exhibit a function $f(n)$ and absolute constants $c,C>0$ with $c\,f(n)\le \kappa_n(\mathbb T,1)\le C\,f(n)$ for all $n\ge 3$ (the lower bound being the known one for the larger class $\mathcal P_n(\overline{\mathbb D})$, the upper bound being attained with all zeros on $\mathbb T$). Give $f(n)$ as an asymptotic order.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\Theta\!\left(\frac{1}{\log n}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\kappa_n(\mathbb T,1)\asymp(\log n)^{-1/2}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(\Theta((\log n)^{-1/2})\), whereas the reference is \(\Theta((\log n)^{-1})\). These are different asymptotic orders, since their ratio is \(\sqrt{\log n}\), which is unbounded.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

\[
\boxed{\displaystyle f(n)=\frac{1}{\sqrt{\log n}}}
\qquad\bigl(\text{equivalently }(\log (n+2))^{-1/2}\bigr).
\]

Thus, for absolute constants \(c,C>0\),
\[
\frac{c}{\sqrt{\log n}}
\leq \kappa_n(\mathbb T,1)
\leq \frac{C}{\sqrt{\log n}},
\qquad n\ge3.
\]

The lower estimate is the known estimate for the larger class \(\mathcal P_n(\overline{\mathbb D})\):
\[
\inf_{p\in\mathcal P_n(\overline{\mathbb D})}
\operatorname{Area}\Lambda_p(1)\ge \frac{c}{\sqrt{\log n}}.
\]

For the matching upper estimate, use a Fekete-point refinement. Writing
\[
S_k=\sum_{p(a)=0}a^k,\qquad
\log|p(re^{i\theta})|
=-\sum_{k\ge1}\frac{r^k}{k}
 \Re\!\left(e^{ik\theta}\overline{S_k}\right),
\]
one chooses \(m\) radial layers with \(r_j^2\asymp j/m\) and \(m^2\) Fourier scales. A backward Fejér-kernel construction makes the angular sublevel on each layer have measure \(O(1/m)\), while the disk \(r<r_1\) has area \(O(1/m)\). The required moment data are realized by perturbing \(N\) equally spaced points through a circle diffeomorphism with \(\|\eta'\|_\infty<1\); hence all zeros remain on \(\mathbb T\). Its moment/quantization estimate requires
\[
N\le e^{C m^2},
\]
and the construction gives
\[
\operatorname{Area}\Lambda_{p_{m,N}}(1)\le \frac{C}{m}.
\]
Taking \(m\asymp\sqrt{\log n}\) yields the upper bound. Adjusting constants covers all \(n\ge3\).

Therefore
\[
\boxed{\kappa_n(\mathbb T,1)\asymp(\log n)^{-1/2}}.
\]

</details>

---

<a id="problem-549"></a>
## Problem `549` (Error #139) — `math.CV` · `tuple`

- **来源论文**：[Sharp subelliptic estimates in the $\bar\partial$-Neumann problem via an uncertainty principle](https://arxiv.org/abs/2310.18246) (`2310.18246v1` · 分类 `math.CV, math.CA` · 批次 `hard42_new`)
- **原文定位**：`Section 6.3 ("Case $n=3$"), the example $F(z)=(z_1^2+z_2z_3,z_2^2+z_1z_3,z_3^2)$ and its "direct jet computation" of $\nu_0(\widetilde F\circ\widetilde\psi)$; combined with Theorem 5.3 (thm:main) and Proposition 5.5 (prp:type_comparison), which give $s(\Omega;0)=(2\max\{d,\mathfrak t(\widetilde F)\})^{-1}$`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_no_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `43.0 min (2578s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `125,375` · [下载完整沙盒轨迹 (`traces/problem_0549.jsonl.gz`)](../../traces/problem_0549.jsonl.gz)

### 完整题面 (Problem Statement)

Let $F=(F_1,F_2,F_3):\mathbb{C}^3\to\mathbb{C}^3$ be the homogeneous quadratic map
$$F_1(z)=z_1^2+z_2z_3,\qquad F_2(z)=z_2^2+z_1z_3,\qquad F_3(z)=z_3^2,$$
and let
$$\Omega=\{(z,z_4)\in\mathbb{C}^3\times\mathbb{C}:\ \operatorname{Im}z_4>|F_1(z)|^2+|F_2(z)|^2+|F_3(z)|^2\}.$$
Since $F^{-1}(0)=\{0\}$, $F$ induces a holomorphic self-map $\widetilde F:\mathbb{P}^2\to\mathbb{P}^2$, $[z]\mapsto[F(z)]$.

Conventions. (a) For a holomorphic germ $f$ at $0\in\mathbb{C}$ with values in a complex manifold, set $\nu_0(f)=\sup\{m\ge 0:\ \operatorname{dist}(f(\zeta),f(0))=O(|\zeta|^m)\}$ (distance in any fixed smooth local metric; $\nu_0(f)=+\infty$ if $f$ is constant). For $q\in\mathbb{P}^2$ define the local flatness order
$$t_q:=\sup\{\nu_0(\widetilde F\circ\psi):\ \psi:\mathbb{D}\to\mathbb{P}^2\ \text{holomorphic},\ \psi(0)=q,\ \psi'(0)\neq 0\},$$
the supremum being over nonsingular analytic discs through $q$ (the derivative is read in any chart). All $t_q$ are finite, and $\{q:t_q\ge 3\}$ is a finite set.
(b) On $L^2_{(0,\bullet)}(\Omega)$ (Euclidean metric, Lebesgue measure) let $\bar\partial$ be the maximal closed extension of $\bar\partial$ and $\bar\partial^*$ its Hilbert space adjoint; $\|\cdot\|$ is the $L^2$ norm and $\|\cdot\|_s$ the $L^2$-Sobolev norm of order $s$. The sharp order of subellipticity at the origin is
$$s(\Omega,0)=\sup\Big\{s>0:\ \exists C>0\ \text{and a neighbourhood }V\ni 0\ \text{in }\mathbb{C}^4\ \text{such that}\ \|u\|_s^2\le C\big(\|\bar\partial u\|^2+\|\bar\partial^*u\|^2+\|u\|^2\big)$$
for every $(0,1)$-form $u$ in $\operatorname{dom}(\bar\partial^*)$ whose coefficients lie in $C^\infty_c(\overline\Omega)$ and are supported in $\overline\Omega\cap V\Big\}$.

Determine exactly, with no undetermined constants:
(i) the labelled finite set $\{(q,t_q):\ q\in\mathbb{P}^2,\ t_q\ge 3\}$, each point written in homogeneous coordinates $[(z_1,z_2,z_3)]$ (in particular this asserts $t_q\le 2$ at every other point);
(ii) the exact rational value of $s(\Omega,0)$.

Give the answer as the pair (labelled set, $s(\Omega,0)$).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\Big(\{([(1,0,0)],4),\ ([(0,1,0)],4),\ ([(1,1,2)],3),\ ([(1,\omega,2\omega^{2})],3),\ ([(1,\omega^{2},2\omega)],3)\}\ \text{with}\ \omega=e^{2\pi i/3},\ \tfrac{1}{8}\Big)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\left(
\left\{\big([1:0:0],4\big),\ \big([0:1:0],4\big)\right\},
\ \frac18
\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The final answer gives the correct value \(s(\Omega,0)=1/8\), but its labelled set omits the three required points \([(1,1,2)]\), \([(1,\omega,2\omega^2)]\), and \([(1,\omega^2,2\omega)]\), each with \(t_q=3\). Thus the pair does not match the ground truth.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The projective Jacobian is
\[
\det DF=2z_3(4z_1z_2-z_3^2).
\]
At an unramified point, \(t_q=1\). At a smooth point of either branch component, \(d(\det DF)\neq0\), and the local normal form
\[
(x,y)\longmapsto (x^2,y)
\]
gives \(t_q=2\).

The two components meet only at
\[
A=[1:0:0],\qquad B=[0:1:0].
\]
At \(A\), use \(x=z_2/z_1,\ y=z_3/z_1\). In the target chart \(F_1\neq0\),
\[
\widetilde F(x,y)=
\left[
\frac{x^2+y}{1+xy},\frac{y^2}{1+xy}
\right].
\]
For a regular arc, if \(\operatorname{ord}y=1\), the second coordinate has order \(2\). Thus one needs \(\operatorname{ord}y\ge2\) and \(\operatorname{ord}x=1\), in which case the second coordinate has order at most \(4\). Conversely \(x=\zeta,\ y=-\zeta^2\) gives order \(4\). Hence \(t_A=4\). By the \(z_1\leftrightarrow z_2\) symmetry, \(t_B=4\).

For a homogeneous finite-map model
\[
\Omega_F=\{\Im w>\|F(z)\|^2\},\qquad \deg F=d,
\]
the weighted blow-up/Laplace-transform calculation gives
\[
s(\Omega_F,0)
=\min\left\{\frac1{2d},\ \inf_{q\in\mathbb P^{n-1}}\frac1{2t_q}\right\}
=\frac1{2\max\{d,\sup_qt_q\}}.
\]
The \(1/(2d)\) term comes from the vertex, while \(1/(2t_q)\) comes from the boundary point over \(q\), after the holomorphic shear
\[
w\longmapsto w-i\|F(a)\|^2
-2i\big(\langle F(z),F(a)\rangle-\|F(a)\|^2\big).
\]
Here \(d=2\) and \(\sup_qt_q=4\), so \(s(\Omega,0)=1/8\).

\[
\boxed{\left(
\left\{\big([1:0:0],4\big),\ \big([0:1:0],4\big)\right\},
\ \frac18
\right)}
\]

</details>

---

<a id="problem-576"></a>
## Problem `576` (Error #149) — `math.CV` · `formula`

- **来源论文**：[Quantitative Carleman-type estimates for holomorphic sections over bounded domains](https://arxiv.org/abs/2510.08890) (`2510.08890v1` · 分类 `math.CV, math.DG` · 批次 `hard42_new`)
- **原文定位**：`Section 3, Lemma 3.1 (\label{lem:better estimate}) and its proof: dyadic near-field bound, Hölder tail, optimal splitting radius defining $C_0$, and the maximal-function step`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `7.5 min (452s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `23,590` · [下载完整沙盒轨迹 (`traces/problem_0576.jsonl.gz`)](../../traces/problem_0576.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer $n\geq 2$, a real number $a$ with $0<a<n$, and $p\in(1,\infty)$ with $pa<n$, and set $q:=\frac{np}{n-pa}$. Let $\Omega\subseteq\mathbb{R}^n$ be a nonempty open set, and for $f\in L^p(\Omega)$ (extended by $0$ to all of $\mathbb{R}^n$) define the Riesz potential
$$I_af(x):=\int_{\Omega}\frac{|f(y)|}{|x-y|^{n-a}}\,dV(y),\qquad x\in\Omega .$$
Write $\omega_n:=2\pi^{n/2}/\Gamma(n/2)$ for the surface area of the unit sphere $S^{n-1}\subset\mathbb{R}^n$, let $B(x,r)$ be the open Euclidean ball, and let $\mathcal{M}g(x):=\sup_{r>0}\frac{1}{|B(x,r)|}\int_{B(x,r)}|g|\,dV$ be the Hardy–Littlewood maximal function on $\mathbb{R}^n$. You may use exactly the following inputs and no other quantitative estimates:
(1) $|B(x,r)|\leq \omega_n r^n$ for all $x\in\mathbb{R}^n,\ r>0$;
(2) $\|\mathcal{M}g\|_{L^p(\mathbb{R}^n)}\leq\left(\frac{3^n p}{p-1}\right)^{1/p}\|g\|_{L^p(\mathbb{R}^n)}$ for $g\in L^p(\mathbb{R}^n)$;
(3) $\frac{1}{|B(x,r)|}\int_{B(x,r)}|f|\,dV\leq \mathcal{M}f(x)$.
Consider the bound $\|I_af\|_{L^{q}(\Omega)}\leq C\,\|f\|_{L^p(\Omega)}$ produced by the following scheme, carried out with symbolic parameters (no numerical specialization): for each $x\in\Omega$ split $I_af(x)$ at a radius $r>0$; bound the contribution of $B(x,r)$ by summing over the dyadic annuli $B(x,2^{-k}r)\setminus B(x,2^{-k-1}r)$, $k=0,1,2,\dots$, applying (1) and (3) on each annulus; bound the contribution of $\Omega\setminus B(x,r)$ by Hölder's inequality with exponents $p$ and $p/(p-1)$, enlarging the resulting kernel integral to all of $\mathbb{R}^n\setminus B(x,r)$; choose $r>0$ so that the two bounds are equal; then take $L^{q}(\Omega)$ norms and apply (2).
Give the resulting constant $C=C(n,p,a)$ in closed form as an explicit expression in $n$, $p$, $a$ and $\omega_n$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
C(n,p,a)=2\,\omega_n^{\,1-\frac{a}{n}}\left(\frac{6^{n}p}{(2^{a}-1)(p-1)}\right)^{1-\frac{pa}{n}}\left(\frac{p-1}{n-pa}\right)^{\frac{(p-1)a}{n}}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
C(n,p,a)=
2\left(\frac{2^n\omega_n}{2^a-1}\right)^{\frac{n-pa}{n}}
\left(\frac{\omega_n(p-1)}{n-pa}\right)^{\frac{a(p-1)}{n}}
\left(\frac{3^np}{p-1}\right)^{\frac{n-pa}{np}}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed constant is not equivalent to the reference. After matching the other factors, the model has \(\left(3^n p/(p-1)\right)^{(1-pa/n)/p}\), whereas the reference has \(\left(3^n p/(p-1)\right)^{1-pa/n}\). These differ under the stated assumptions.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(p'=\frac{p}{p-1}\) and \(\theta=\frac{pa}{n}\). For fixed \(x\), put \(M=\mathcal Mf(x)\) and \(F=\|f\|_{L^p(\Omega)}\).

Near part:
\[
\begin{aligned}
\int_{\Omega\cap B(x,r)}\frac{|f(y)|}{|x-y|^{n-a}}\,dy
&\le \sum_{k\ge0} (2^{-k-1}r)^{a-n}\int_{B(x,2^{-k}r)}|f|\\
&\le \omega_n\sum_{k\ge0}2^{(k+1)(n-a)}2^{-kn}r^a M\\
&=\frac{2^{n-a}\omega_n}{1-2^{-a}}\,r^aM
=:A\,r^aM .
\end{aligned}
\]

Far part, using the exact radial integral,
\[
\begin{aligned}
\int_{\Omega\setminus B(x,r)}\frac{|f(y)|}{|x-y|^{n-a}}\,dy
&\le F\left(\int_{\mathbb R^n\setminus B(x,r)}|x-y|^{-(n-a)p'}\,dy\right)^{1/p'}\\
&=F\left(\omega_n\int_r^\infty s^{n-1-(n-a)p'}\,ds\right)^{1/p'}\\
&=\left(\frac{\omega_n(p-1)}{n-pa}\right)^{(p-1)/p}r^{a-n/p}F
=:B\,r^{a-n/p}F .
\end{aligned}
\]

Balancing \(A r^aM=B r^{a-n/p}F\) gives
\[
I_af(x)\le 2A^{1-\theta}B^\theta F^\theta M^{1-\theta}.
\]
Since \((1-\theta)q=p\),
\[
\|I_af\|_{L^q(\Omega)}
\le 2A^{1-\theta}B^\theta F^\theta
\|\mathcal Mf\|_{L^p(\mathbb R^n)}^{1-\theta}.
\]
Applying the given maximal bound adds the factor
\[
\left(\frac{3^np}{p-1}\right)^{(1-\theta)/p}
=
\left(\frac{3^np}{p-1}\right)^{\frac{n-pa}{np}}.
\]
Therefore
\[
\boxed{
C(n,p,a)=
2\left(\frac{2^n\omega_n}{2^a-1}\right)^{\frac{n-pa}{n}}
\left(\frac{\omega_n(p-1)}{n-pa}\right)^{\frac{a(p-1)}{n}}
\left(\frac{3^np}{p-1}\right)^{\frac{n-pa}{np}}
}.
\]

</details>

---

<a id="problem-688"></a>
## Problem `688` (Error #179) — `math.CV` · `formula`

- **来源论文**：[Sharp Coefficient Bounds for certain $q$-Starlike Functions](https://arxiv.org/abs/2601.05625) (`2601.05625v1` · 分类 `math.CV` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 3.2 (label thm2), equation (3.18)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `16.9 min (1011s)` · 轮数 `1` · Shell/Python/Sage 命令 `4` 次 · Output Tokens `59,759` · [下载完整沙盒轨迹 (`traces/problem_0688.jsonl.gz`)](../../traces/problem_0688.jsonl.gz)

### 完整题面 (Problem Statement)

Fix $q\in(0,1)$, let $\mathcal{A}$ consist of analytic $f(z)=z+\sum_{n\ge2}a_nz^n$ on the unit disk $\mathbb{D}$, let $d_qf(z)=\frac{f(z)-f(qz)}{(1-q)z}$ ($z\neq0$), $d_qf(0)=f'(0)$ be the Jackson $q$-derivative, and set $\xi_q(z)=1+\frac{\sin(qz)}{q(1-qz)}$. Consider $$\mathcal{S}^*_{\xi_q}=\Big\{f\in\mathcal{A}:\ \frac{z\,d_qf(z)}{f(z)}\prec\xi_q(z)\Big\}$$ (subordination: $\frac{z\,d_qf(z)}{f(z)}=\xi_q(w(z))$ with $w$ analytic, $w(0)=0$, $|w|<1$). For an arbitrary complex parameter $\mu$, give the sharp Fekete–Szegö bound for $|a_3-\mu a_2^2|$ valid for every $f\in\mathcal{S}^*_{\xi_q}$, as an explicit expression in $q$ and $\mu$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\frac{1}{q(1+q)}\max\left\{1,\ \frac{\left|\mu(1+q)-(1+q+q^{2})\right|}{2q}\right\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{aligned}
&\sup_{f\in\mathcal S^*_{\xi_q}}|a_3-\mu a_2^2|\\
&=
\begin{cases}
\displaystyle 
\max\!\left\{\frac1{q(1+q)},\frac{|\Delta_\mu|}{q^2(1+q)}\right\},
& \sin q\le q^2,\\[2.2ex]
\displaystyle
\max\!\left\{
\frac{2\alpha\sigma}{q(1+q)(1-\alpha^2)},
\frac{2\alpha\sigma}{q^2(1+q)(1-\alpha^2)^2}
\left|q\bigl[(1-\alpha^2)-\sigma(1+\alpha^2)\bigr]
+2\alpha\sigma\Delta_\mu\right|
\right\},
& \sin q>q^2,
\end{cases}
\end{aligned}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed piecewise bound is not mathematically equivalent to the reference expression. In particular, its first case uses \(\left|1+q^2-\mu(1+q)\right|/q\) inside the maximum, whereas the reference uses \(\left|\mu(1+q)-(1+q+q^2)\right|/(2q)\), and the additional second case also differs.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

As stated with \(f\in\mathcal A\), there is an important analytic-existence constraint. Thus the usual Schwarz-function extremal \(w(z)=z\) or \(w(z)=z^2\) is not admissible for all \(q\).

Let
\[
\Delta_\mu:=1+q^2-\mu(1+q).
\]
The sharp value is
\[
\boxed{
\begin{aligned}
&\sup_{f\in\mathcal S^*_{\xi_q}}|a_3-\mu a_2^2|\\
&=
\begin{cases}
\displaystyle 
\max\!\left\{\frac1{q(1+q)},\frac{|\Delta_\mu|}{q^2(1+q)}\right\},
& \sin q\le q^2,\\[2.2ex]
\displaystyle
\max\!\left\{
\frac{2\alpha\sigma}{q(1+q)(1-\alpha^2)},
\frac{2\alpha\sigma}{q^2(1+q)(1-\alpha^2)^2}
\left|q\bigl[(1-\alpha^2)-\sigma(1+\alpha^2)\bigr]
+2\alpha\sigma\Delta_\mu\right|
\right\},
& \sin q>q^2,
\end{cases}
\end{aligned}}
\]
where in the second case \(\alpha=\alpha(q)\in(0,1)\) is the unique solution of
\[
q^2(1-q\alpha)=(1-q)\sin(q\alpha),
\qquad 
\sigma=\log\frac1\alpha .
\]
The changeover occurs at the unique \(q_*\in(0,1)\) with \(\sin q_*=q_*^2\), numerically \(q_*\approx0.8767262154\).

Sketch of derivation:

- Writing \(w(z)=c_1z+c_2z^2+\cdots\), comparison of coefficients gives
\[
a_2=\frac{c_1}{q},\qquad 
a_3=\frac{c_2}{q(1+q)}+\frac{1+q^2}{q^2(1+q)}c_1^2,
\]
hence
\[
a_3-\mu a_2^2=Lc_2+Kc_1^2,
\quad
L=\frac1{q(1+q)},\quad
K=\frac{\Delta_\mu}{q^2(1+q)}.
\]

- For an analytic \(f\), the identity
\[
f(qz)=\bigl[1-(1-q)\xi_q(w(z))\bigr]f(z)
\]
forces \(w\) to avoid the zeros of
\[
\eta_q(\zeta):=1-(1-q)\xi_q(\zeta).
\]
Separating real/imaginary parts in \(\eta_q(\zeta)=0\) shows all such zeros are real, and there is one inside \(\mathbb D\) exactly when \(\sin q>q^2\); it is the above \(\alpha\). If \(\sin q\le q^2\), there is no exceptional value.

- If there is no exceptional value, the classical Schwarz coefficient bound gives the first line. If \(w\) omits \(\alpha\), applying \((\zeta-\alpha)/(1-\alpha\zeta)\), a logarithm, and the Carathéodory representation yields the exact two-coefficient parametrization
\[
c_1=m\beta,\qquad 
c_2=m(1-|\beta|^2)v+\delta\beta^2,\qquad |\beta|,|v|\le1,
\]
with
\[
m=\frac{2\alpha\sigma}{1-\alpha^2},\qquad
\delta=\frac{2\alpha\sigma\bigl[(1-\alpha^2)-\sigma(1+\alpha^2)\bigr]}{(1-\alpha^2)^2}.
\]
Maximizing \( |Lc_2+Kc_1^2| \) gives \(\max\{Lm,|L\delta+Km^2|\}\), which is the second displayed line. The extremal choices are admissible and yield analytic \(f\) by the convergent product
\[
f(z)=z\prod_{n=0}^\infty
\left(\frac{\eta_q(w(q^n z))}{q}\right)^{-1},
\]
so the bound is sharp.

</details>

---

<a id="problem-787"></a>
## Problem `787` (Error #203) — `math.CV` · `formula`

- **来源论文**：[Finite-Degree Probabilistic Zero Certificates for Random Polynomials](https://arxiv.org/abs/2606.08951) (`2606.08951v1` · 分类 `math.CV` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 5.1 (Sharp inverse asymptotics for the Gaussian ratio certificate)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_no_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `13.9 min (831s)` · 轮数 `1` · Shell/Python/Sage 命令 `3` 次 · Output Tokens `44,003` · [下载完整沙盒轨迹 (`traces/problem_0787.jsonl.gz`)](../../traces/problem_0787.jsonl.gz)

### 完整题面 (Problem Statement)

Let $X_0,\ldots,X_n$ be i.i.d. $N(0,1)$ and define $I_n(r)=\mathbb{P}\{\max_{0\le k\le n-1}|X_k/X_n|\le r\}$ for $r\ge0$, together with its generalized inverse $I_n^{-1}(p)=\inf\{r\ge0: I_n(r)\ge p\}$ for $0<p<1$. For fixed $p\in(0,1)$, determine the asymptotic expansion of $I_n^{-1}(p)$ as $n\to\infty$ including both the leading term and the second-order correction term of size $1/\sqrt{\log n}$, with remainder $o(1/\sqrt{\log n})$. Express the answer explicitly in terms of $n$ and $p$ (you may use $\erf^{-1}$).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\frac{1}{\sqrt{2}\,\erf^{-1}(1-p)}\left[\sqrt{2\log n}-\frac{\log\log n+\log\pi}{2\sqrt{2\log n}}+o\left(\frac{1}{\sqrt{\log n}}\right)\right]
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
I_n^{-1}(p)=
\frac{\sqrt{\log n}}{\erf^{-1}(1-p)}
-\frac{\log(\pi\log n)-2\gamma}
{4\,\erf^{-1}(1-p)\sqrt{\log n}}
+o\!\left(\frac1{\sqrt{\log n}}\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer includes an additional term \(\gamma/[2\,\erf^{-1}(1-p)\sqrt{\log n}]\), which is absent from the reference. This difference is of order \(1/\sqrt{\log n}\) and cannot be absorbed into the required little-o remainder.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(L=\log n\), \(q=\erf^{-1}(1-p)\), and \(t=\sqrt2\,q\). Then
\[
2\bar\Phi(t)=p.
\]

For \(M_n=\max_{0\le k<n}|X_k|\),
\[
I_n(r)=\mathbb E\{2\bar\Phi(M_n/r)\}.
\]
Set
\[
S=\sqrt{2L},\qquad B=\frac12\log(\pi L),\qquad
V_n=S(M_n-S)+B .
\]
Mills’ expansion gives, for fixed \(v\),
\[
n\,\erfc\!\left(\frac{S+(v-B)/S}{\sqrt2}\right)\to e^{-v},
\]
hence
\[
V_n\Rightarrow V,\qquad \mathbb P(V\le v)=e^{-e^{-v}},
\]
and the usual tail bounds imply \(\mathbb E V_n\to\mathbb E V=\gamma\) and
\(\mathbb E V_n^2=O(1)\), where \(\gamma\) is Euler’s constant.

For fixed real \(\kappa\), take
\[
r_\kappa=\frac{S+(\kappa-B)/S}{t}.
\]
Writing \(H(x)=2\bar\Phi(x)\), \(H'(t)=-2\varphi(t)\), and using bounded \(H''\),
\[
I_n(r_\kappa)
=p+\frac{2t\varphi(t)}{S^2}(\kappa-\gamma)+o(S^{-2}).
\]
Since \(I_n(r)\) is increasing, bracketing with \(\kappa=\gamma\pm\varepsilon\) and letting
\(\varepsilon\downarrow0\) yields
\[
I_n^{-1}(p)=\frac{S+(\gamma-B)/S+o(S^{-1})}{t}.
\]
Substituting \(S=\sqrt{2\log n}\), \(B=\frac12\log(\pi\log n)\), and
\(t=\sqrt2\,\erf^{-1}(1-p)\),
\[
\boxed{\displaystyle
I_n^{-1}(p)=
\frac{\sqrt{\log n}}{\erf^{-1}(1-p)}
-\frac{\log(\pi\log n)-2\gamma}
{4\,\erf^{-1}(1-p)\sqrt{\log n}}
+o\!\left(\frac1{\sqrt{\log n}}\right)
}
\]
with natural logarithms.

</details>

---

<a id="problem-813"></a>
## Problem `813` (Error #214) — `math.CV` · `formula`

- **来源论文**：[Slices and $m$-Lelong numbers of $m$-subharmonic functions](https://arxiv.org/abs/2605.25027) (`2605.25027v1` · 分类 `math.CV` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 4.4(1) (label t4.4)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `27.3 min (1640s)` · 轮数 `1` · Shell/Python/Sage 命令 `2` 次 · Output Tokens `81,495` · [下载完整沙盒轨迹 (`traces/problem_0813.jsonl.gz`)](../../traces/problem_0813.jsonl.gz)

### 完整题面 (Problem Statement)

Let $n,m,p$ be integers with $1\le p<m<n$ and assume $\frac{mp}{n}$ is an integer; set $q=\frac{mp}{n}$. Let $\Omega=\Omega'\times\Omega''\subset\mathbb{C}^n=\mathbb{C}^p\times\mathbb{C}^{n-p}$ be a bounded domain and $\pi(z',z'')=z'$. Normalize $d^c=i(\bar\partial-\partial)$, $\beta=dd^c|z|^2$, $\beta'=dd^c|z'|^2$, $\beta''=dd^c|z''|^2$. Let $v$ be $m$-subharmonic on $\Omega$ (upper semicontinuous, $\not\equiv-\infty$, subharmonic, with $(dd^cv)^j\wedge\beta^{n-j}\ge0$ as currents for $1\le j\le m$). For $a\in\Omega$ define the $m$-Lelong number of $dd^cv$ by
$$\nu_m(dd^cv,a)=\lim_{r\to0}\frac{1}{r^{2n(1-\frac1m)}}\int_{\mathbb{B}_n(a,r)}dd^cv\wedge\beta^{n-1},$$
and for $x'$ outside a pluripolar exceptional set let $\langle v,\pi,x'\rangle=v_{|\{x'\}\times\Omega''}$ be the slice, which is $(m-q)$-subharmonic on $\Omega''$, with
$$\nu_{m-q}(dd^c\langle v,\pi,x'\rangle,x'')=\lim_{r\to0}\frac{1}{r^{2(n-p)(1-\frac{1}{m-q})}}\int_{\mathbb{B}_{n-p}(x'',r)}dd^c\langle v,\pi,x'\rangle\wedge\beta''^{\,n-p-1}.$$
There is a constant $C(n,m,p)$, depending only on $n,m,p$, such that for every such $v$, every fixed $x''\in\Omega''$ and almost every $x'\in\Omega'$,
$$\nu_m(dd^cv,(x',x''))=C(n,m,p)\,\nu_{m-q}(dd^c\langle v,\pi,x'\rangle,x'').$$
Determine $C(n,m,p)$ in closed form.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\pi^p\binom{n-1}{p}\frac{\Gamma\!\left(n-\frac{n}{m}+1\right)}{\Gamma\!\left(n-\frac{n}{m}+p+1\right)}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
C(n,m,p)=(4\pi)^p\,
\frac{\Gamma(n)\,\Gamma\!\left(n-p+1-\frac nm\right)}
{\Gamma(n-p)\,\Gamma\!\left(n+1-\frac nm\right)}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer does not match the reference: it has a factor of \((4\pi)^p\) and different gamma-function ratios. These expressions are not mathematically equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(k=n-p\), \(s=m-q=\frac{mk}{n}\), and
\[
\alpha:=\frac12\cdot 2k\Bigl(1-\frac1s\Bigr)
=k-\frac{k}{s}
=k-\frac nm .
\]
Then \(2p+2\alpha=2n(1-\frac1m)\), so the powers in the two Lelong limits match.

For a good slice, the contributing term is
\[
\binom{n-1}{p}\,(\beta')^{p}\wedge(\beta'')^{k-1}
\]
paired with the vertical \((1,1)\)-part. Writing the slice trace measure as \(\mu_{x'}\), the ball-slicing Fubini factor gives
\[
\int_{\mathbb B_p(1)}(1-|z'|^2)^{\alpha}\,\beta'^p .
\]
With the normalization \(d^c=i(\bar\partial-\partial)\), \(\beta'^p=4^p p!\,dV_{\mathbb C^p}\), hence
\[
\int_{\mathbb B_p(1)}(1-|z'|^2)^{\alpha}\beta'^p
=(4\pi)^p\frac{\Gamma(p+1)\Gamma(\alpha+1)}
{\Gamma(p+\alpha+1)} .
\]
Therefore
\[
C(n,m,p)
=\binom{n-1}{p}(4\pi)^p
\frac{\Gamma(p+1)\Gamma(k+1-\frac nm)}
{\Gamma(n+1-\frac nm)} .
\]
Since \(k=n-p\), this simplifies to
\[
\boxed{\displaystyle
C(n,m,p)=(4\pi)^p\,
\frac{\Gamma(n)\,\Gamma\!\left(n-p+1-\frac nm\right)}
{\Gamma(n-p)\,\Gamma\!\left(n+1-\frac nm\right)}
}.
\]

</details>

---

<a id="problem-841"></a>
## Problem `841` (Error #221) — `math.CV` · `formula`

- **来源论文**：[The Bohr's Phenomenon for the class of K-quasiconformal harmonic mappings](https://arxiv.org/abs/2411.03352) (`2411.03352v1` · 分类 `math.CV` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 3.1 (label T1)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `2.5 min (149s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `5,988` · [下载完整沙盒轨迹 (`traces/problem_0841.jsonl.gz`)](../../traces/problem_0841.jsonl.gz)

### 完整题面 (Problem Statement)

Let $K\ge 1$ and put $k=(K-1)/(K+1)\in[0,1)$. Consider a sense-preserving $K$-quasiconformal harmonic mapping $f(z)=h(z)+\overline{g(z)}=\sum_{n=0}^{\infty}a_nz^n+\overline{\sum_{n=1}^{\infty}b_nz^n}$ on the unit disk $\mathbb{D}=\{z:|z|<1\}$ (i.e. $h,g$ analytic in $\mathbb{D}$, $h'\neq 0$ and $|g'(z)|\le k|h'(z)|$ in $\mathbb{D}$), with $h$ bounded, $\|h\|_\infty=\sup_{z\in\mathbb{D}}|h(z)|$. For $0<\rho<1$ let $S_\rho(h)=\int_{|z|<\rho}|h'(z)|^2\,dA(z)$ (so $S_\rho(h)/\pi=\sum_{n\ge1}n|a_n|^2\rho^{2n}$). It is known that $\sum_{n=0}^{\infty}|a_n|\rho^n+\sum_{n=1}^{\infty}|b_n|\rho^n\le\|h\|_\infty$ for $\rho\le (K+1)/(5K+1)$. Determine, in closed form as a function of $K$, the largest constant $\lambda=\lambda(K)$ for which the improved inequality
$$\sum_{n=0}^{\infty}|a_n|\rho^n+\sum_{n=1}^{\infty}|b_n|\rho^n+\lambda\,\frac{S_\rho(h)}{\pi}\le \|h\|_\infty$$
holds for every such $f$ and every $\rho\le (K+1)/(5K+1)$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\dfrac{8K^{2}(3K+1)^{2}}{(5K+1)^{2}(K+1)^{2}}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\lambda(K)=0\qquad(K\ge1)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(\lambda(K)=0\), which does not match the authoritative reference \(\frac{8K^{2}(3K+1)^{2}}{(5K+1)^{2}(K+1)^{2}}\), positive for every \(K\ge1\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

As stated, the area term is not homogeneous with \(\|h\|_\infty\), so scaling rules out any positive \(\lambda\).

Let \(R=(K+1)/(5K+1)\), so \(0<R<1\). For \(t>0\), take \(f_t(z)=tz\), i.e. \(h_t(z)=tz\), \(g_t(z)=0\). This is valid for every \(K\ge1\), since \(h_t'=t\ne0\) and \(g_t'=0\). Also
\[
\|h_t\|_\infty=t,\qquad \sum_{n\ge0}|a_n|R^n=tR,\qquad \frac{S_R(h_t)}{\pi}=t^2R^2.
\]
Thus the proposed inequality would require
\[
tR+\lambda t^2R^2\le t,
\]
or, after dividing by \(t>0\),
\[
R+\lambda tR^2\le1
\]
for every \(t>0\). If \(\lambda>0\), this fails for all sufficiently large \(t\), since \(R<1\). Hence \(\lambda\le0\).

On the other hand, \(\lambda=0\) is admissible by the known Bohr inequality stated in the problem. Therefore the largest possible constant is

\[
\boxed{\lambda(K)=0\qquad(K\ge1)}.
\]

</details>

---

<a id="problem-871"></a>
## Problem `871` (Error #230) — `math.CV` · `formula`

- **来源论文**：[Coefficient bounds and growth estimates for a class of pluriharmonic mappings in unit polydisk](https://arxiv.org/abs/2607.10616) (`2607.10616v1` · 分类 `math.CV` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 3.3(i) (\label{Th-1.6}), Section 3 "Main Results"`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `7.5 min (447s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `26,794` · [下载完整沙盒轨迹 (`traces/problem_0871.jsonl.gz`)](../../traces/problem_0871.jsonl.gz)

### 完整题面 (Problem Statement)

Use the same setting: on the unit polydisk in $\mathbb{C}^n$, $\mathcal{H}_n^0$ consists of pluriharmonic $f=h+\overline g$ with $f(0)=0$, $\nabla f(0)=(1,\dots,1)$, $\bar\partial f(0)=0$, and expansions $h(z)=\sum_{j=1}^n z_j+\sum_{m\ge2}\sum_{|\alpha|=m}a_\alpha z^\alpha$, $g(z)=\sum_{m\ge2}\sum_{|\alpha|=m}b_\alpha z^\alpha$. For $M>0$, $\mathcal{P}_{\mathcal{H}_n^0}(M)$ is the subclass where $\sum_{l,j,k=1}^n\Re\big(z_l\partial^2 h/\partial z_j\partial z_k\big)>-M+\sum_{l,j,k=1}^n\big|z_l\partial^2 g/\partial z_j\partial z_k\big|$ throughout the polydisk. Writing $A_m=\sum_{|\alpha|=m}a_\alpha$ and $B_m=\sum_{|\alpha|=m}b_\alpha$, determine the sharp upper bound (valid for every $m\ge2$ and attained) for $|A_m|+|B_m|$, as an explicit expression in $M$, $m$, $n$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\dfrac{2\binom{m+n-1}{n-1}M}{n\,m(m-1)}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle \sup_{f\in\mathcal P_{\mathcal H_n^0}(M)}\bigl(|A_m|+|B_m|\bigr)
=\frac{2M}{n\,m(m-1)}\qquad(m\ge2).
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(2M/[n\,m(m-1)]\), which omits the factor \(\binom{m+n-1}{n-1}\) in the reference answer. The expressions are not equivalent for general \(n\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \({\bf 1}=(1,\dots,1)\), and restrict \(f\) to the diagonal:
\[
\widehat h(\zeta)=h(\zeta{\bf1})=n\zeta+\sum_{r\ge2}A_r\zeta^r,\qquad
\widehat g(\zeta)=g(\zeta{\bf1})=\sum_{r\ge2}B_r\zeta^r.
\]
For \(z=\zeta{\bf1}\),
\[
\widehat h''(\zeta)=\sum_{j,k}h_{z_jz_k}(\zeta{\bf1}),\qquad
\widehat g''(\zeta)=\sum_{j,k}g_{z_jz_k}(\zeta{\bf1}).
\]
Thus the defining inequality gives, with \(C=M/n\),
\[
\Re\{\zeta\widehat h''(\zeta)\}>
-C+|\zeta|\sum_{j,k}|g_{z_jz_k}(\zeta{\bf1})|
\ge -C+|\zeta\widehat g''(\zeta)|.
\]
Set
\[
P(\zeta)=1+\frac{\zeta\widehat h''(\zeta)}{C},\qquad
Q(\zeta)=\frac{\zeta\widehat g''(\zeta)}{C}.
\]
Then \(P(0)=1\), \(Q(0)=0\), and \(\Re P(\zeta)>|Q(\zeta)|\). Hence for every \(\theta\in\mathbb R\),
\[
F_\theta(\zeta)=P(\zeta)+e^{i\theta}Q(\zeta)
\]
has positive real part and \(F_\theta(0)=1\). By the Carathéodory coefficient estimate, every coefficient of \(F_\theta\) has modulus at most \(2\).

For \(N=m-1\), the coefficient of \(\zeta^N\) in \(F_\theta\) is
\[
\frac{m(m-1)}{C}\bigl(A_m+e^{i\theta}B_m\bigr).
\]
Therefore, for every \(\theta\),
\[
|A_m+e^{i\theta}B_m|\le \frac{2C}{m(m-1)}.
\]
Taking the supremum over \(\theta\) gives
\[
|A_m|+|B_m|\le \frac{2C}{m(m-1)}
=\frac{2M}{n\,m(m-1)}.
\]

Sharpness is attained even for all \(m\ge2\) simultaneously. Let
\[
\varphi(\zeta)=\sum_{r=2}^\infty \frac{2M/n}{r(r-1)}\zeta^r,
\qquad s=z_1+\cdots+z_n,
\]
and define
\[
h(z)=s+\varphi(s/n),\qquad g(z)\equiv0.
\]
Then \(\widehat h(\zeta)=n\zeta+\varphi(\zeta)\), so
\[
A_m=\frac{2M/n}{m(m-1)},\qquad B_m=0.
\]
Also
\[
\zeta\varphi''(\zeta)=\frac{M}{n}\left(\frac{1+\zeta}{1-\zeta}-1\right),
\]
and since \((1+\zeta)/(1-\zeta)\) has positive real part in \(\mathbb D\),
\[
\sum_{l,j,k} z_l h_{z_jz_k}(z)
=s\,\varphi''(s/n)
=M\left(\frac{1+s/n}{1-s/n}-1\right),
\]
whose real part is \(>-M\) for \(|s|<n\). Thus \(f=h+\overline g\in\mathcal P_{\mathcal H_n^0}(M)\), and equality holds.

\[
\boxed{\displaystyle \sup_{f\in\mathcal P_{\mathcal H_n^0}(M)}\bigl(|A_m|+|B_m|\bigr)
=\frac{2M}{n\,m(m-1)}\qquad(m\ge2).}
\]

</details>

---

<a id="problem-962"></a>
## Problem `962` (Error #262) — `math.CV` · `tuple`

- **来源论文**：[The Bishop family of holomorphic discs: regularity and higher index](https://arxiv.org/abs/2608.21068) (`2608.21068v1` · 分类 `math.CV, math.DG` · 批次 `hard42_new`)
- **原文定位**：`Section 4: Proposition \ref{p:blowup-n}(b) and its proof (cancellation of $z_1^{n-2}$ followed by the smooth Weierstrass Preparation Theorem), as used in the proof of Theorem \ref{t:3} and stated in Theorem \ref{t:3}(b)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `33.9 min (2035s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `105,895` · [下载完整沙盒轨迹 (`traces/problem_0962.jsonl.gz`)](../../traces/problem_0962.jsonl.gz)

### 完整题面 (Problem Statement)

Fix integers $n\ge 3$ and $k\ge n$, and $\alpha\in(0,1)$. Let $a,b,c\in\mathbb{C}$ with $|b|>|c|>0$, and let $R=R(z,\bar z)$ be of class $C^{k,\alpha}$ on a neighbourhood of $0\in\mathbb{C}$ and vanishing to order $n+1$ there (all partial derivatives of $R$ of order $\le n$ vanish at $0$; write $R=O_{n+1}$). Let $S\subset\mathbb{C}^2_{z,w}$ be the embedded real surface germ at the origin given as a graph
$$S=\{\,w=z^{\,n-2}\big(a z^{2}+2b z\bar z+c\bar z^{2}\big)+R(z,\bar z)\,\},$$
so that $q=0$ is a complex point of $S$ (degenerate for $n\ge 3$) with $T_0S=\{w=0\}$. No hypotheses beyond these are imposed on $a,b,c,R$; the requested regularity statement must hold for **every** such datum.

**Hölder convention.** For an integer $j\ge 0$ and $\gamma\in(0,1)$, $C^{j,\gamma}$ has its usual meaning ($j$ continuous derivatives, the $j$-th ones $\gamma$-Hölder). For a real $m\ge 0$ and $\beta\in(0,1)$ we use the two-index label $C^{m,\beta}$ for the Hölder space of order $m+\beta$, i.e. $C^{j,\gamma}$ with $j=\lfloor m+\beta\rfloor$ and $\gamma=m+\beta-j$; thus half-integral $m$ is allowed.

**1. The covering and its deck involution.** Put
$$F_n:\mathbb{C}^2_{z_1,w_1}\to\mathbb{C}^2_{z,w},\qquad F_n(z_1,w_1)=\big(z_1,\;z_1^{\,n-2}(a z_1^{2}+2b z_1w_1+c w_1^{2})\big),$$
and let $\tau$ be the holomorphic involution
$$\tau(z_1,w_1)=\Big(z_1,\;-\tfrac{2b}{c}z_1-w_1\Big),\qquad \tau\neq\mathrm{id},\quad \tau\circ\tau=\mathrm{id},\quad F_n\circ\tau=F_n,$$
i.e. the deck involution of the quadratic factor $w_1\mapsto az_1^2+2bz_1w_1+cw_1^2$ (it generates a $\mathbb{Z}_2$ subgroup of the deck group of $F_n$).

**2. The two totally real lifts.** Let $L^{+}=\{w_1=\bar z_1\}$ and $L^{-}=\tau(L^{+})=\{w_1=-\tfrac{2b}{c}z_1-\bar z_1\}$; these are transverse totally real planes and $F_n(L^{\pm})\subset S_n:=\{w=z^{n-2}(az^2+2bz\bar z+c\bar z^2)\}$. For small $\epsilon>0$, $F_n^{-1}(S\cap B_\epsilon)$ contains exactly two embedded totally real discs through the origin, written as graphs $\Lambda^{\pm}=\{w_1=w_1^{\pm}(z_1,\bar z_1)\}$ over a small closed disc, namely the two solutions of
$$z_1^{\,n-2}\big(az_1^{2}+2bz_1w_1+cw_1^{2}\big)=z_1^{\,n-2}\big(az_1^{2}+2bz_1\bar z_1+c\bar z_1^{2}\big)+R(z_1,\bar z_1)$$
with $w_1^{+}=\bar z_1+O_2$ and $w_1^{-}=-\tfrac{2b}{c}z_1-\bar z_1+O_2$, so $T_0\Lambda^{\pm}=L^{\pm}$. They meet only at $0$, transversally, and $\tau(\Lambda^{+})=\Lambda^{-}$.

**3. Blow-up.** Realize $\mathrm{Bl}_0(\mathbb{C}^2)$ as the total space of the tautological line bundle $p:\mathrm{Bl}_0(\mathbb{C}^2)\to\mathbb{C}P^1$, with blow-down map $\mathrm{Bl}_0^{-1}$ and exceptional divisor $E\cong\mathbb{C}P^1$ the zero section; on the chart $z_1\neq 0$ use the fibre coordinate $u=w_1/z_1$, which is also the affine coordinate on $E$. Let $\Lambda_0^{\pm}$ be the proper transforms of $\Lambda^{\pm}$, i.e. the closures of the lifts of $\Lambda^{\pm}\setminus\{0\}$: two disjoint embedded totally real Möbius bands with boundary circles $\gamma^{\pm}:=\Lambda_0^{\pm}\cap E$, given in the coordinate $u$ by $\gamma^{+}=\{|u|=1\}$ and $\gamma^{-}=\{|u+\tfrac{2b}{c}|=1\}$. The involution $\tau$ extends holomorphically to $\mathrm{Bl}_0(\mathbb{C}^2)$, preserves $E$, acts there by $u\mapsto-\tfrac{2b}{c}-u$, and has exactly two fixed points on $E$, at $u=-b/c$ and $u=\infty$. Since $|b|>|c|$, the circles $\gamma^{\pm}$ are disjoint and bound disjoint closed discs; let
$$A=\{|u|\ge 1\}\cap\{|u+\tfrac{2b}{c}|\ge 1\}\cup\{\infty\}\subset E$$
be the complementary closed annulus, with $\partial^{+}A=\gamma^{+}$, $\partial^{-}A=\gamma^{-}$. Then $\tau(A)=A$, $\tau(\partial^{\pm}A)=\partial^{\mp}A$, both fixed points of $\tau$ lie in the interior of $A$, and $A/\tau$ is a disc, the quotient map being a double cover branched at those two points.

**4. The $\mathbb{Z}_2$-equivariant Riemann–Hilbert problem.** Restrict $p$ to $A$: this is a complex line bundle $p^{-1}(A)\to A$ (a real plane bundle) with the real line subbundle $\mathcal{R}$ over $\partial A$ whose fibre at $u\in\partial^{\pm}A$ is $p^{-1}(u)\cap T_u\Lambda_0^{\pm}$ (a real line, as $\Lambda_0^{\pm}$ is totally real). After a diffeomorphism of $p^{-1}(A)$ fixing the base $A$ and the zero section, arrange that $\Lambda_0^{\pm}$ near $\gamma^{\pm}$ fibres over $\partial^{\pm}A$ in real line segments. The problem is: find sections $\varphi$ of $p^{-1}(A)$ of Sobolev class $W^{1,\mathfrak{p}}$, $\mathfrak{p}>2$, such that
(i) the graph of $\varphi$ is a holomorphic curve, i.e. $\bar\partial\varphi=0$ for the Cauchy–Riemann operator of the (standard, integrable) complex structure of $\mathrm{Bl}_0(\mathbb{C}^2)$ written in terms of the horizontal/vertical splitting of a Hermitian connection;
(ii) pointwise boundary containment $\varphi(u)\in\Lambda_0^{+}$ for $u\in\partial^{+}A$ and $\varphi(u)\in\Lambda_0^{-}$ for $u\in\partial^{-}A$ (so the boundary of the graph lies in $\Lambda_0^{+}\cup\Lambda_0^{-}$, one circle on each);
(iii) the graph of $\varphi$ is invariant under $\tau$ (equivalently $\varphi$ is a $\tau$-invariant section).
The zero section is a solution; the linearization of (i)–(ii) at it, restricted to $d\tau$-invariant sections with boundary values in $\mathcal{R}$, is Fredholm of real index $1$ and surjective, so the solutions near the zero section form exactly one one-parameter family $\{\varphi_t\}_{0<t<t_0}$ modulo reparametrization, normalized by $\varphi_t\to 0$ (the zero section) as $t\to 0^{+}$. Viewed as unparametrized curves, the images are holomorphic annuli conformally equivalent to $A_r=\{r<|\zeta|<1\}$ with $r=r(t)\in(0,1)$, and they converge to $A\subset E$ as $t\to 0^{+}$.

**5. The hypersurface $N$.** Each $\tau$-invariant annulus of this family quotients by $\tau$ to a disc; pushing down by $F_n\circ\mathrm{Bl}_0^{-1}$ yields a one-parameter family of embedded holomorphic discs with boundary in $S$, shrinking to $q=0$ as $t\to 0^{+}$. Let $N$ be the union of these discs: the germ at $0$ of an embedded Levi-flat real hypersurface with boundary in $S$, foliated by these discs. (It is unique as the germ obtained from the normalized family of 4.)

**Regularity notions.** "$\Lambda^{\pm}$ is $C^{m,\beta}$ up to the origin" means the graphing functions $w_1^{\pm}(z_1,\bar z_1)$ are of class $C^{m,\beta}$ on a closed disc neighbourhood of $z_1=0$, including $0$. "$\Lambda_0^{\pm}$ is $C^{m,\beta}$ up to the boundary" means these Möbius bands are $C^{m,\beta}$ submanifolds-with-boundary of $\mathrm{Bl}_0(\mathbb{C}^2)$, i.e. of class $C^{m,\beta}$ in blow-up charts up to and including their boundary circles $\gamma^{\pm}\subset E$. "$N$ is $C^{m,\beta}$ up to the boundary $S$" means that near each boundary point (including $q=0$) $N$ is, in suitable real coordinates, the graph of a function of class $C^{m,\beta}$ on a closed one-sided neighbourhood, up to and including the points of $S$.

**Question.** Determine the sharp Hölder exponent pair $(m,\beta)$ for which all three statements above hold for every datum $(n,k,\alpha,a,b,c,R)$ as specified. Here "sharp" is the following normalization: $m$ must be an expression in $k$ and $n$ alone, $\beta\in(0,1)$ an expression in $\alpha$ alone, and among all such pairs for which the statements hold, $m$ is maximal and, for that $m$, $\beta$ is maximal. Give the answer as the ordered pair $(m,\beta)$ in the two-index notation $C^{m,\beta}$ fixed above.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\frac{k-n+2}{2},\ \frac{\alpha}{2}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\text{No such sharp pair }(m,\beta)\text{ exists as stated.}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer states that no such pair exists, which does not match the authoritative reference pair \(\left(\frac{k-n+2}{2},\frac{\alpha}{2}\right)\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The proposed sharpness question is not well-posed as stated.

Take the admissible datum \(R=0\). Then \(\Lambda^\pm=L^\pm\). In the blow-up chart,
\[
\Lambda_0^+=\{(se^{i\theta},\,e^{-2i\theta}):s\in\mathbb R\},
\]
with boundary \(s=0\). Hence the boundary real line field is
\[
\mathcal R^+_{e^{-2i\theta}}=e^{i\theta}\mathbb R,
\]
which is the nontrivial real line bundle over \(\gamma^+\cong S^1\) (the Möbius line). Therefore every continuous boundary trace \(\varphi|_{\gamma^+}\) satisfying \(\varphi(u)\in\mathcal R^+_u\) must vanish somewhere on \(\gamma^+\).

For \(R=0\), the Riemann–Hilbert problem is exactly linear homogeneous. Thus if \(\phi\) spans the kernel, the family is \(\varphi_t=t\phi\), and the zero \(u_0\in\gamma^+\) of \(\phi\) is fixed for all \(t>0\). By \(\tau\)-invariance, \(\tau(u_0)\in\gamma^-\) is also a fixed zero. After quotienting by \(\tau\) and blowing down, every disc in the family has \(q=0\) as a boundary point.

Consequently the union \(N\) is not an embedded \(C^0\) hypersurface-with-boundary at \(q\): locally its boundary is a cone over a circle with an entire radial segment crushed to the vertex, so after deleting \(q\) a punctured boundary neighbourhood is not an annulus. Thus \(N\) is not even \(C^{0,\beta}\) up to \(q\) in the graph sense required by the problem, for any \(\beta>0\).

Hence no Hölder exponent pair can satisfy the three asserted regularity statements for every admissible datum.

\[
\boxed{\text{No such sharp pair }(m,\beta)\text{ exists as stated.}}
\]

</details>

---
