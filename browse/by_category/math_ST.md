# `math.ST` — HY4 (`Hy-dev1016-R2`) 错误题目详单（6 / 24 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#85](#problem-365) | `365` | `analysis` | [`2410.10649`](https://arxiv.org/abs/2410.10649) | 是 (`True`) | `completed` · 18.5m · 0 cmds |
| [#116](#problem-487) | `487` | `analysis` | [`2403.04248`](https://arxiv.org/abs/2403.04248) | 否 (`False`) | `completed` · 37.6m · 1 cmds |
| [#129](#problem-522) | `522` | `analysis` | [`2303.05024`](https://arxiv.org/abs/2303.05024) | 否 (`False`) | `completed` · 47.3m · 0 cmds |
| [#146](#problem-570) | `570` | `analysis` | [`2602.09240`](https://arxiv.org/abs/2602.09240) | 否 (`False`) | `completed` · 37.8m · 5 cmds |
| [#172](#problem-651) | `651` | `analysis` | [`2310.19136`](https://arxiv.org/abs/2310.19136) | 否 (`False`) | `completed` · 9.6m · 0 cmds |
| [#181](#problem-692) | `692` | `analysis` | [`2405.10412`](https://arxiv.org/abs/2405.10412) | 否 (`False`) | `completed` · 183.4m · 80 cmds |

---

<a id="problem-365"></a>
## Problem `365` (Error #85) — `math.ST` · `asymptotic_order`

- **来源论文**：[Vecchia Gaussian Processes: on probabilistic and statistical properties](https://arxiv.org/abs/2410.10649) (`2410.10649v1` · 分类 `math.ST, stat.ME, stat.TH` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{thm:var} (Theorem 1, Section 4.2.1)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `18.5 min (1110s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `62,468` · [下载完整沙盒轨迹 (`traces/problem_0365.jsonl.gz`)](../../traces/problem_0365.jsonl.gz)

### 完整题面 (Problem Statement)

Let $Z$ be a centered Gaussian process on $\mathbb{R}^d$ with Matérn covariance kernel of regularity $\alpha>0$, i.e. $K(x_1,x_2)\propto\int_{\mathbb{R}^d}e^{-\iota\langle x_1-x_2,\xi\rangle}(1+\|\xi\|_2^2)^{-\alpha-d/2}d\xi$, and let $Z^{\tau,s}_x=sZ_{\tau x}$ be its rescaling with $\tau,s>0$. Write $\underline{\alpha}$ for the largest integer strictly smaller than $\alpha$. Let $\mathcal{X}_n\subset[0,1]^d$ be equipped with a DAG whose vertices are partitioned into layers $\mathcal{N}_0,\dots,\mathcal{N}_J$ such that (i) parents of a point in $\mathcal{N}_j$ lie in $\cup_{j'<j}\mathcal{N}_{j'}$ and (ii) any two points of $\cup_{j'\le j}\mathcal{N}_{j'}$ are at $\ell^\infty$-distance at least $c_d\gamma^{-j}$, for constants $\gamma>1,c_d>0$. Assume further the norming condition: with $m=\binom{\underline{\alpha}+d}{\underline{\alpha}}$, for all $i$ beyond a fixed index $|\mathrm{pa}(X_i)|=m$, and for every $X_i\in\mathcal{N}_j$ there is a $d$-dimensional cube $\mathcal{C}\supset \mathrm{pa}(X_i)\cup\{X_i\}$ of side length at most $c_L\gamma^{-j}$ such that $\mathrm{pa}(X_i)$ is a norming set for polynomials of total degree at most $\underline{\alpha}$ on $\mathcal{C}$ with norming constant $c_N$ (i.e. $\sup_{x\in\mathcal{C}}|P(x)|\le c_N\sup_{x'\in\mathrm{pa}(X_i)}|P(x')|$ for all such $P$), where $c_L,c_N$ do not depend on $n$. Determine the sharp order (matching upper and lower bounds up to universal constant factors) of $\mathrm{Var}\{Z^{\tau,s}_{X_i}-\mathbb{E}[Z^{\tau,s}_{X_i}\mid Z^{\tau,s}_{\mathrm{pa}(X_i)}]\}$ for $X_i\in\mathcal{N}_j$, expressed in terms of $s,\tau,\gamma,j,\alpha$, including the extra factor that appears when $\alpha$ is an integer.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
s^2\tau^{2\alpha}\gamma^{-2\alpha j} (\ln \gamma)^{\mathbbm{1}_{\{\alpha\in\mathbb{N}\}}}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\operatorname{Var}\!\left\{Z^{\tau,s}_{X_i}-\mathbb E[Z^{\tau,s}_{X_i}\mid Z^{\tau,s}_{\mathrm{pa}(X_i)}]\right\}
\asymp
s^{2}\,
\min\!\left\{
1,\;
r_j^{2\alpha}
\Bigl[\log\!\bigl(e+r_j^{-1}\bigr)\Bigr]^{\mathbf 1_{\{\alpha\in\mathbb Z_{>0}\}}}
\right\},
\quad r_j=\tau\gamma^{-j}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer differs from the reference: it introduces a saturation minimum and, for integer α, uses log(e + γ^j/τ) instead of ln γ. These change the dependence on τ and j and are not equivalent up to universal constant factors.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(r_j=\tau\gamma^{-j}\). For every non-exceptional vertex \(X_i\in\mathcal N_j\) (i.e. after the fixed finite initial index where the \(m\)-parent/norming hypothesis is in force), the sharp order is

\[
\boxed{
\operatorname{Var}\!\left\{Z^{\tau,s}_{X_i}-\mathbb E[Z^{\tau,s}_{X_i}\mid Z^{\tau,s}_{\mathrm{pa}(X_i)}]\right\}
\asymp
s^{2}\,
\min\!\left\{
1,\;
r_j^{2\alpha}
\Bigl[\log\!\bigl(e+r_j^{-1}\bigr)\Bigr]^{\mathbf 1_{\{\alpha\in\mathbb Z_{>0}\}}}
\right\},
\quad r_j=\tau\gamma^{-j}.
}
\]

Equivalently, in the usual local regime \(r_j=\tau\gamma^{-j}\ll1\),

\[
\operatorname{Var}(\cdot)
\asymp
s^{2}
\begin{cases}
(\tau\gamma^{-j})^{2\alpha}, & \alpha\notin\mathbb Z_{>0},\\[2mm]
(\tau\gamma^{-j})^{2\alpha}\log\!\bigl(\gamma^{j}/\tau\bigr), & \alpha\in\mathbb Z_{>0},
\end{cases}
\]

while for \(r_j\gtrsim1\) it saturates at order \(s^{2}\). The \(\asymp\)-constants depend only on fixed structural quantities \(d,\alpha,\gamma,c_d,c_L,c_N\) and the Matérn normalization, not on \(n,i,j,\tau,s\).

Sketch of the reason: after translating \(X_i\) to \(0\) and scaling by \(\delta=\gamma^{-j}\), the parents become \(y_\ell\) with \(0\) and \(y_\ell\) uniformly separated and bounded. The RKHS identity gives

\[
V=s^2 r_j^{2\alpha}\inf_b
\int_{\mathbb R^d}
\left|1-\sum_{\ell=1}^m b_\ell e^{-i\langle y_\ell,\eta\rangle}\right|^2
(r_j^2+\|\eta\|^2)^{-\alpha-d/2}\,d\eta .
\]

Norming gives bounded interpolation weights reproducing all polynomials of degree \(\le a=\underline\alpha\), so the displayed exponential has Taylor order \(O(\|\eta\|^{a+1})\) at \(0\). If \(\alpha\notin\mathbb Z\), then \(a+1>\alpha\), giving the upper bound \(r_j^{2\alpha}\); if \(\alpha=q\in\mathbb Z\), then \(a+1=q\), giving \(r_j^{2q}\log(e+r_j^{-1})\). The matching lower bounds come from uniform linear independence on fixed balls in the non-integer case, and from a dyadic shell argument in the integer case. The latter uses that \(m=\dim\mathcal P_{q-1}\) and \(A\cup\{0\}\) cannot have the same evaluation rank in degrees \(q-1\) and \(q\); hence the degree-\(q\) interpolation error cannot vanish, producing one equal contribution per dyadic scale and therefore the logarithmic factor.

</details>

---

<a id="problem-487"></a>
## Problem `487` (Error #116) — `math.ST` · `tuple`

- **来源论文**：[Asymptotic Theory for Linear Functionals of Kernel Ridge Regression](https://arxiv.org/abs/2403.04248) (`2403.04248v1` · 分类 `math.ST, stat.TH` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{Th:KRRlower}, equations (\ref{KRRlowern}) and (\ref{KRRlowerH})`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `37.6 min (2255s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `117,612` · [下载完整沙盒轨迹 (`traces/problem_0487.jsonl.gz`)](../../traces/problem_0487.jsonl.gz)

### 完整题面 (Problem Statement)

**Setup and notation.**
Let $d\ge 1$ be an integer and $m>d/2$ a real number. Let $\Omega\subset\mathbb{R}^d$ be convex and compact with nonempty interior, and let $H^m(\Omega)$ be the Sobolev space of (possibly fractional) order $m$ on $\Omega$ (the restriction to $\Omega$ of $H^m(\mathbb{R}^d)$, with its standard norm). Let $K:\Omega\times\Omega\to\mathbb{R}$ be a symmetric positive definite kernel whose reproducing kernel Hilbert space (RKHS) $\mathcal{H}$, with norm $\|\cdot\|_{\mathcal H}$ and inner product $\langle\cdot,\cdot\rangle_{\mathcal H}$, satisfies $\mathcal{H}=H^m(\Omega)$ as vector spaces with equivalent norms. Since $m>d/2$, elements of $\mathcal H$ are continuous, so point evaluations are well defined. Throughout, $\|v\|_{L_2}:=\left(\int_\Omega v(x)^2\,dx\right)^{1/2}$, the **unnormalized Lebesgue** $L_2$ norm on $\Omega$ (not the sampling measure).

**Design and probability convention.** All randomness is that of the design only (the regression problem below is noiseless). Fix a probability space $(\Theta,\mathcal F,\mathbb P)$ carrying, for each sample size $n\ge 1$, a random vector $X^{(n)}=(x_1,\dots,x_n)\in\Omega^n$; deterministic designs are allowed as the degenerate case where $X^{(n)}$ is $\mathbb P$-almost surely constant. Write $\|v\|_n^2:=\frac1n\sum_{i=1}^n v(x_i)^2$.

Given $g\in\mathcal H$ and $\lambda>0$, the *noiseless kernel ridge regression* estimator is the (unique, since $\lambda>0$) minimizer
$$\hat g=\operatorname*{argmin}_{v\in\mathcal H}\ \frac1n\sum_{i=1}^n\big(g(x_i)-v(x_i)\big)^2+\lambda\|v\|_{\mathcal H}^2 .$$

**Assumptions (with fixed constants).** Fix $\delta\in(0,1]$, $\tau\in(0,1]$, $C_g>0$, $C_0>0$, $R_0>0$, $C_1>0$, $\epsilon\in(0,1)$ and $C_\epsilon>0$, and assume:

(i) $|\langle g,v\rangle_{\mathcal H}|\le C_g\|v\|_{L_2}^{\delta}\|v\|_{\mathcal H}^{1-\delta}$ for all $v\in\mathcal H$;

(ii) for every $R\ge R_0$,
$$\sup\Big\{\tfrac{\langle g,v\rangle_{\mathcal H}}{\|v\|_{L_2}}\ :\ v\in\mathcal H,\ v\neq 0,\ \|v\|_{\mathcal H}\le R\|v\|_{L_2}\Big\}>C_0R^{1-\tau}$$
(in particular $g\neq0$; note that (i) and (ii) together force $\delta\le\tau$);

(iii) there is an event $\Xi_\epsilon^{(n)}\in\mathcal F$ with $\mathbb P(\Xi_\epsilon^{(n)})\ge 1-\epsilon$ on which, simultaneously for all $v\in\mathcal H$,
$$\|v\|_{L_2}\le\max\{C_1\|v\|_n,\ C_\epsilon n^{-m/d}\|v\|_{\mathcal H}\},\qquad
\|v\|_n\le\max\{C_1\|v\|_{L_2},\ C_\epsilon n^{-m/d}\|v\|_{\mathcal H}\}.$$
Here the constants $C_1$ and $C_\epsilon$ are independent of $n$, of the realization of the design, and of $g$; the event $\Xi_\epsilon^{(n)}$ may depend on $n$ and on $X^{(n)}$ but not on $g$. For a deterministic design these inequalities are required to hold for every $n$ with $\Xi_\epsilon^{(n)}=\Theta$.

**Sharp exponents.** Call a tuple $(d,m,\Omega,K,g,n,X^{(n)},\lambda)$ *admissible* if it satisfies all of the above with the fixed constants $\delta,\tau,C_g,C_0,R_0,C_1,C_\epsilon,\epsilon$, and let $\mathcal C$ be the collection of all admissible tuples; only consider constant choices for which $\mathcal C$ contains tuples with arbitrarily large $n$. Define
$$\mathcal A_n:=\Big\{a\in\mathbb R:\ \exists A_1,A_2,A_3>0 \text{ depending only on } C_0,C_1,C_g,C_\epsilon,R_0,\delta,\tau,\epsilon \text{ such that for every admissible tuple with } A_1n^{-2m/d}\le\lambda\le A_2,\ \ \|\hat g-g\|_n\ge A_3\lambda^{a}\ \text{ on } \Xi_\epsilon^{(n)}\Big\},$$
and let $\mathcal A_{\mathcal H}$ be defined identically with $\|\hat g-g\|_n\ge A_3\lambda^{a}$ replaced by $\|\hat g-g\|_{\mathcal H}\ge A_3\lambda^{b}$ (the two sets are defined independently of each other; the constants $A_1,A_2,A_3$ must be chosen before the admissible tuple, i.e. uniformly over $\mathcal C$, and in particular may not depend on $n$, $\lambda$, $d$, $m$, $\Omega$, $K$ or $g$).

Note that for $\lambda$ in a fixed bounded range a lower bound of the form $A_3\lambda^{a}$ becomes weaker as the exponent $a$ increases; accordingly, both $\mathcal A_n$ and $\mathcal A_{\mathcal H}$ are upward-closed subsets of $\mathbb R$, and the *sharp* (i.e. strongest) uniformly valid lower-bound exponent is the **smallest** element of the corresponding set. Set
$$a^\ast:=\inf\mathcal A_n,\qquad b^\ast:=\inf\mathcal A_{\mathcal H}$$
(both sets are nonempty and these infima are finite and are attained, i.e. $a^\ast\in\mathcal A_n$ and $b^\ast\in\mathcal A_{\mathcal H}$, so they are exactly the sharp lower-bound exponents valid uniformly over the whole class).

**Question.** For the case $\delta<1$, give the pair $(a^\ast,b^\ast)$ explicitly in terms of $\delta$ and $\tau$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\frac{\delta\tau-\delta+2\tau}{2\tau},\;\frac{2\tau-2\delta+\delta^2-\delta^2\tau}{2\tau(1-\delta)}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
(a^\ast,b^\ast)
=
\left(
\frac{2\tau-\delta+\delta\tau}{2\tau},
\;
\frac{\tau(1-\delta)}{2-\delta-\tau}
\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The first exponent matches the reference, but the second exponent \(\frac{\tau(1-\delta)}{2-\delta-\tau}\) is not generally equivalent to \(\frac{2\tau-2\delta+\delta^2-\delta^2\tau}{2\tau(1-\delta)}\). Thus the boxed pair does not match the ground-truth answer.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let
\[
\mu:=C_\epsilon n^{-m/d},\qquad Q:=C_1/\mu .
\]
After increasing \(A_1\) once and for all we may use \(\mu^2\le \lambda\). Put
\[
p:=\frac{1-\tau}{\tau},\qquad r:=\frac{1+\delta}{\delta}.
\]

**Uniform lower bounds.** For the RKHS norm, the empirical covariance \(T_n\) satisfies, on \(\Xi_\epsilon^{(n)}\),
\[
T_n\preceq C_1^2T+\mu^2 I\preceq C(T+\lambda I).
\]
Hence the empirical KRR error is, up to a fixed constant, no smaller in \(\mathcal H\)-norm than the population KRR error \(e^0=-\lambda(T+\lambda I)^{-1}g\). For \(E_0=\|e^0\|_{L_2}\), \(H_0=\|e^0\|_{\mathcal H}\), the population normal equation gives
\[
E_0^2+\lambda H_0^2=\lambda|\langle g,e^0\rangle_{\mathcal H}|.
\]
Using (i),
\[
E_0\lesssim \lambda^{1/(2-\delta)}H_0^{(1-\delta)/(2-\delta)}.
\]
Using (ii) in the weak equation and choosing \(R\asymp H_0^{-1/\tau}\) gives
\[
E_0\gtrsim \lambda H_0^{-(1-\tau)/\tau}.
\]
Combining yields
\[
H_0\gtrsim \lambda^{\tau(1-\delta)/(2-\delta-\tau)}.
\]
Thus
\[
\|\hat g-g\|_{\mathcal H}\gtrsim \lambda^{b},\qquad
b=\frac{\tau(1-\delta)}{2-\delta-\tau}.
\]

For the design norm, write \(E=\|\hat g-g\|_n\), \(H=\|\hat g-g\|_{\mathcal H}\), \(L=\|\hat g-g\|_{L_2}\). The weak equation and (ii) give
\[
C_0\lambda R^{1-\tau}\le E\max(C_1,\mu R)+\lambda H R .
\]
If \(L\le 2C_1E\), then \(E\gtrsim H^r\). If \(H\gtrsim\mu^\tau\), also \(E\gtrsim\lambda H^{-p}\); otherwise \(E\gtrsim\lambda Q^{1-\tau}\gtrsim\lambda^{(1+\tau)/2}\). This gives
\[
E\gtrsim \lambda^{\tau(1+\delta)/(\delta+\tau)}
\quad\text{or}\quad
E\gtrsim \lambda^{(1+\tau)/2},
\]
and both exponents are \(\le a:=1-\frac{\delta(1-\tau)}{2\tau}\).

If \(L>2C_1E\), then necessarily \(L\le\mu H\), and (i) applied to the normal identity gives \(H\lesssim\mu^\delta\). If \(H\lesssim\mu^\tau\), the previous bound \(E\gtrsim\lambda Q^{1-\tau}\) applies. If \(H\gtrsim\mu^\tau\), then
\[
E\gtrsim \lambda H^{-p}\gtrsim \lambda\mu^{-\delta(1-\tau)/\tau}
\gtrsim \lambda^{1-\delta(1-\tau)/(2\tau)}.
\]
So
\[
\|\hat g-g\|_n\gtrsim \lambda^{a},\qquad
a=1-\frac{\delta(1-\tau)}{2\tau}
=\frac{2\tau-\delta+\delta\tau}{2\tau}.
\]

**Sharpness.** The exponents are attained asymptotically by standard diagonal Sobolev examples. For \(\tau<1\), take a lacunary Mercer sequence with \(L_2\)-weights \(q_k^{-2}\) and
\[
\log q_{k+1}=\Gamma_\rho\log q_k,\qquad
\Gamma_\rho<\Gamma:=\frac{\tau(1-\delta)}{\delta(1-\tau)},
\]
and coefficients \(c_k\asymp q_k^{-\delta}\). Then (i) holds, and (ii) holds because a component at \(q_k\) covers \(R\le q_k^{(1-\delta)/(1-\tau)}\), while the next component covers \(R\ge q_{k+1}^{\delta/\tau}\); the choice \(\Gamma_\rho<\Gamma\) gives a fixed overlap. Deterministic quadrature designs with effective band \(q\lesssim Q\asymp\lambda^{-1/2}\) satisfy (iii) up to fixed constants.

For such examples, aligning \(\lambda\) optimally inside a gap gives
\[
\|\hat g-g\|_{\mathcal H}\asymp
\lambda^{\delta\Gamma_\rho/(2-\delta+\delta\Gamma_\rho)},
\]
and with the thresholded design at \(Q\asymp\lambda^{-1/2}\),
\[
\|\hat g-g\|_n\asymp
\lambda^{1-(1-\delta)/(2\Gamma_\rho)}.
\]
Letting \(\Gamma_\rho\uparrow\Gamma\) shows that no smaller exponent than \(a\) or \(b\) can hold uniformly. The cases \(\delta=\tau\) and \(\tau=1\) are obtained by the same formulas by continuity (or a fixed-ratio sequence / a single low-frequency component).

Therefore
\[
\boxed{
(a^\ast,b^\ast)
=
\left(
\frac{2\tau-\delta+\delta\tau}{2\tau},
\;
\frac{\tau(1-\delta)}{2-\delta-\tau}
\right)
}\, .
\]

</details>

---

<a id="problem-522"></a>
## Problem `522` (Error #129) — `math.ST` · `formula`

- **来源论文**：[Phase transition for detecting a small community in a large network](https://arxiv.org/abs/2303.05024) (`2303.05024v1` · 分类 `math.ST, cs.LG, cs.SI, stat.ML, stat.TH` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 2.5 (label thm:statLB1), Statistical lower bound`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `47.3 min (2839s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `146,801` · [下载完整沙盒轨迹 (`traces/problem_0522.jsonl.gz`)](../../traces/problem_0522.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer $n\to\infty$; all parameters below may depend on $n$. An observed network is a symmetric matrix $A\in\{0,1\}^{n\times n}$ with $A_{ii}=0$ (no self-loops) and with $\{A_{ij}:1\le i<j\le n\}$ independent, $A_{ij}\sim\mathrm{Bernoulli}(\Omega_{ij})$, $\Omega_{ij}\in[0,1]$.

Degree-corrected block model (DCBM) with $K$ communities: given a deterministic vector $\theta\in(0,\infty)^n$, membership vectors $\pi_i\in\mathbb{R}^K$ with nonnegative entries summing to $1$, and a symmetric nonnegative matrix $P\in\mathbb{R}^{K\times K}$, one sets $\Omega_{ij}=\theta_i\theta_j\,\pi_i'P\pi_j$ (here $M'$ denotes transpose). Write $\theta_{\max}=\max_i\theta_i$, $\theta_{\min}=\min_i\theta_i$, and fix a constant $C>1$.

Null hypothesis $H_0$ ($K=1$): $\Omega=\alpha\,\theta\theta'$, where the sparsity level $\alpha>0$ and the vector $\theta$ are unknown nuisance parameters ranging over all values with $\|\theta\|_1=n$, $\theta_{\max}\le C\theta_{\min}$ and $\alpha\theta_{\max}^2\le 1$. In particular $\alpha$ is free (it may coincide with the alternative's average edge density), so $H_0$ is composite.

Alternative hypothesis $H_1$ ($K=2$): let $a,c\in(0,1)$ with $a>c$, and let $N\in[1,n/3)$ satisfy $N=o(n)$ and $Nc/\log n\to\infty$. Memberships are random: $\pi_i=(X_i,1-X_i)$ with $X_i$ i.i.d. Bernoulli$(N/n)$, independent of everything else; thus the small community $\mathcal{C}_1=\{i:X_i=1\}$ has random size with mean $N$ (so $N$ is the expected size, not an exactly realized size), and the other community has expected size $n-N$. Take
$$P=\begin{pmatrix} a&b\\ b&c\end{pmatrix},\qquad b=\frac{c(n-N)-aN}{n-2N},$$
which is exactly the calibration $Ph\propto\mathbf{1}_2$ for $h=(N/n,1-N/n)'$ (equal expected degree per unit $\theta$ across the two communities), and set $\Omega_{ij}=\theta_i\theta_j\,\pi_i'P\pi_j$. Here $\theta$ is again deterministic and unknown, ranging over the same class as under $H_0$: $\|\theta\|_1=n$, $\theta_{\max}\le C\theta_{\min}$, together with the feasibility requirements $b\in[0,1]$ (equivalently $aN\le c(n-N)$) and $a\theta_{\max}^2\le 1$, so that all $\Omega_{ij}\le 1$.

A test is any (possibly randomized) measurable map $\varphi_n(A)\in\{0,1\}$, with $\varphi_n=1$ meaning "reject $H_0$"; there is no computational restriction. Define
$$\text{type-I error}=\sup_{(\alpha,\theta)\in H_0}\mathbb{P}(\varphi_n=1),\qquad \text{type-II error}=\sup_{\theta\in H_1}\mathbb{E}_{\Pi}\big[\mathbb{P}_{\theta,\Pi}(\varphi_n=0)\big],$$
the latter averaging over the Bernoulli memberships. Say $H_0$ and $H_1$ are asymptotically indistinguishable if $\inf_{\varphi_n}\big(\text{type-I error}+\text{type-II error}\big)\to 1$, i.e. the sum of the two errors tends to $1$ for every sequence of tests.

Give the condition under which $H_0$ and $H_1$ are asymptotically indistinguishable in this setting. State it as the convergence to zero of an explicit monomial built only from $N$, $(a-c)$ and $c$ (no other variables), normalized so that the exponent of $(a-c)$ is exactly $1$; this normalization removes the freedom of raising the whole expression to an arbitrary positive power. The condition must be the weakest one of this normalized monomial form: its convergence to zero must imply asymptotic indistinguishability for every admissible parameter sequence as above, whereas for every normalized monomial whose convergence to zero defines a strictly larger set of admissible parameter sequences, indistinguishability must fail along some admissible sequence.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\sqrt{N}(a−c)/\sqrt{c} → 0
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\;N(a-c)\longrightarrow 0\;
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final guess is \(N(a-c)\to0\), whereas the reference is \(\sqrt{N}(a-c)/\sqrt{c}\to0\). These are not mathematically equivalent conditions.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\delta=a-c\). The weakest admissible normalized monomial condition is

\[
\boxed{\;N(a-c)\longrightarrow 0\;}
\]

(i.e. \(N^\alpha \delta c^\beta\to0\) with \((\alpha,\beta)=(1,0)\)).

**Reason.** Under \(H_1\), with \(p=N/n\),

\[
\Omega_{ij}(x)=\theta_i\theta_j\bigl(\lambda+\mu(x_i-p)(x_j-p)\bigr),
\quad 
\lambda=c-\frac{\delta p^2}{1-2p},\quad
\mu=\frac{\delta}{1-2p}.
\]

For the sufficient direction, take the particular alternative \(\theta_i\equiv1\) and the null \((\alpha,\theta)=(\lambda,\mathbf1)\). The second-moment parameter is

\[
\tau=\frac{\mu^2}{\lambda(1-\lambda)}.
\]

Truncating to the event \(|\,|\mathcal C_1|-N\,|\le \sqrt N\log N\), whose probability tends to \(1\), the usual replica/overlap estimate gives total-variation \(o(1)\) whenever \(N\tau\to0\). Now \(N\tau\to0\) follows from \(N\delta\to0\): using \(p=o(1)\), \(a<1\), and \(Nc\to\infty\),

\[
N\tau \lesssim
\begin{cases}
(N\delta)^2/(Nc), & c\le 1/2,\\
N\delta, & c>1/2.
\end{cases}
\]

So type-I + type-II error of every test is at least \(1-o(1)\).

For sharpness, write any other normalized monomial as \(N^t\delta c^u\). Because \(Nc\to\infty\):

- If \(t<1\), choose \(\delta=N^{-\gamma}\) with \(\max(t,0)<\gamma<1\), \(c=1-2\delta\), and \(n=N\exp(\sqrt{N\delta})\). Then \(N^t\delta c^u\to0\), but the degree-corrected scan signal satisfies \(N\tau/\log(n/N)\asymp \sqrt{N\delta}\to\infty\), so the hypotheses are distinguishable.
- If \(t=1,u>0\), choose \(c=N^{-s}\) with \(s<1\) close to \(1\), choose \(\eta\) with \(1-us<\eta<\min\{s,(1+s)/2\}\), set \(\delta=N^{-\eta}\), and choose \(n\) so that \(N/n=c/(2c+\delta)\). Then again \(N^t\delta c^u\to0\), while \(N\tau/\log(n/N)\to\infty\).
- If \(t\ge1\) and \(u\le t-1\), then \(N^t\delta c^u\to0\) already implies \(N\delta\to0\). The remaining case \(t>1,u>t-1\) is also ruled out by the preceding sparse construction.

Thus \(N(a-c)\to0\) is sufficient and maximal among normalized monomial conditions of the requested form.

</details>

---

<a id="problem-570"></a>
## Problem `570` (Error #146) — `math.ST` · `formula`

- **来源论文**：[Optimal Estimation in Orthogonally Invariant Generalized Linear Models: Spectral Initialization and Approximate Message Passing](https://arxiv.org/abs/2602.09240) (`2602.09240v1` · 分类 `math.ST, cs.IT, cs.LG, math.IT, math.PR, stat.ML, stat.TH` · 批次 `qa_v9x`)
- **原文定位**：`Theorem thm:bulk (Section sec:edge3, spectral edge of free multiplicative convolution)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `37.8 min (2269s)` · 轮数 `1` · Shell/Python/Sage 命令 `5` 次 · Output Tokens `123,037` · [下载完整沙盒轨迹 (`traces/problem_0570.jsonl.gz`)](../../traces/problem_0570.jsonl.gz)

### 完整题面 (Problem Statement)

Let (M, <.>) be a tracial W*-probability space and let s, t be free self-adjoint elements with s \ge 0. Assume their spectral measures \mu_s, \mu_t are non-degenerate (not point masses), that sup supp \mu_t > 0, that z \mapsto <s/(s-z)> extends analytically through the origin (so \mu_s is supported in a strictly positive interval up to a possible atom at 0), and the hard-edge conditions lim_{z \downarrow sup supp \mu_s} <s/(s-z)> = -\infty = lim_{z \uparrow inf supp \tilde\mu_s} <s/(z-s)> and lim_{z \downarrow sup supp \mu_t} <t/(t-z)> = -\infty (\tilde\mu_s = \mu_s - \mu_s({0})\delta_0). For w > sup supp \mu_t outside the finite exceptional set where <t/(t-w)> = 0, let \omega(w) be the unique real solution outside (inf supp \tilde\mu_s, sup supp \tilde\mu_s) of <t/(t-w)> = <s/(s-\omega(w))>, and define the (analytically extendable) function \psi(w) = w\,\omega(w)\,(1 - <s/(s-\omega(w))>^{-1})^{-1} = w\,\omega(w)\,(1 - <t/(t-w)>^{-1})^{-1}. Give the exact value of the right edge sup supp of the spectral measure of sqrt(s) t sqrt(s) (i.e. of the free multiplicative convolution \mu_s \boxtimes \mu_t) in terms of \psi.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\psi(a^{\circ}),\quad a^{\circ}=\max\{w>\sup\operatorname{supp}\mu_{t}:\psi'(w)=0\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle 
\sup\operatorname{supp}(\mu_s\boxtimes\mu_t)
=
\left[\inf_{w>B}\psi(w)\right]_+
\;=\;
\max\!\left\{0,\inf_{w>\sup\operatorname{supp}\mu_t}\psi(w)\right\}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s boxed answer uses the positive part of the global infimum of ψ. The reference instead specifies ψ at the largest critical point above sup supp μ_t. These selection rules are not equivalent, so the final answer does not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(B=\sup\operatorname{supp}\mu_t\).  Denote by the same symbol \(\psi\) its analytic extension through the finite zeros of \(\langle t/(t-w)\rangle\); there the value is \(w\langle s\rangle\).  Then

\[
\boxed{\displaystyle 
\sup\operatorname{supp}(\mu_s\boxtimes\mu_t)
=
\left[\inf_{w>B}\psi(w)\right]_+
\;=\;
\max\!\left\{0,\inf_{w>\sup\operatorname{supp}\mu_t}\psi(w)\right\}.
}
\]

Equivalently, since the hard-edge assumptions give
\[
\lim_{w\downarrow B}\psi(w)=
\bigl(\sup\operatorname{supp}\mu_s\bigr)B,
\qquad
\lim_{w\to\infty}\psi(w)=+\infty,
\]
the infimum is the minimum after adjoining \(w=B\) and the exceptional zeros.

The positive part is only needed when \(\mu_s(\{0\})>0\): then \(\omega(w)\) may enter \((0,\inf\operatorname{supp}\tilde\mu_s)\), making \(\psi(w)<0\); in that case the product is non-positive and the right edge is \(0\). If \(\mu_s(\{0\})=0\), the formula reduces to \(\inf_{w>B}\psi(w)\).

</details>

---

<a id="problem-651"></a>
## Problem `651` (Error #172) — `math.ST` · `tuple`

- **来源论文**：[Outlier-robust additive matrix decomposition](https://arxiv.org/abs/2310.19136) (`2310.19136v1` · 分类 `math.ST, stat.TH` · 批次 `hard42_new`)
- **原文定位**：`Lemma \ref{lemma:ATP} (label lemma:ATP) in Section \ref{s:subgaussian:properties} ("Properties for subgaussian distributions"), together with its proof in the Supplement section "Proof of Lemma \ref{lemma:ATP}" (definition of $\alpha,\beta,b$; the sqrt-triangle display lemma:ATP:eq1; the Young bounds on $T_1,T_2$; display lemma:ATP:eq2). The property $\ATP$ itself is Definition \ref{def:design:property}(iv).`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `9.6 min (574s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `33,263` · [下载完整沙盒轨迹 (`traces/problem_0651.jsonl.gz`)](../../traces/problem_0651.jsonl.gz)

### 完整题面 (Problem Statement)

Let $k_1,k_2,n$ be positive integers. Let $X$ be a random matrix in $\mathbb{R}^{k_1\times k_2}$ with distribution $\Pi$ satisfying $\mathbb{E}[\mathrm{tr}(X^\top V)^2]<\infty$ for every $V\in\mathbb{R}^{k_1\times k_2}$, and let $X_1,\dots,X_n$ be i.i.d. copies of $X$ (the design rows). Define the design operator $\mathfrak{X}:\mathbb{R}^{k_1\times k_2}\to\mathbb{R}^n$ by $\mathfrak{X}_i(V)=\mathrm{tr}(X_i^\top V)$, and set $\mathfrak{X}^{(n)}:=\mathfrak{X}/\sqrt{n}$ and $\mathfrak{M}^{(n)}(V+W,u):=\mathfrak{X}^{(n)}(V+W)+u$ for $V,W\in\mathbb{R}^{k_1\times k_2}$, $u\in\mathbb{R}^n$. Write $\langle\cdot,\cdot\rangle$ and $\|\cdot\|_2$ for the Euclidean inner product and norm on $\mathbb{R}^n$, and define
$\langle\!\langle V,W\rangle\!\rangle_n:=\frac1n\sum_{i=1}^n \mathrm{tr}(X_i^\top V)\,\mathrm{tr}(X_i^\top W)=\langle\mathfrak{X}^{(n)}(V),\mathfrak{X}^{(n)}(W)\rangle$,
$\langle\!\langle V,W\rangle\!\rangle_\Pi:=\mathbb{E}[\mathrm{tr}(X^\top V)\mathrm{tr}(X^\top W)]$,
$\|V\|_\Pi:=\langle\!\langle V,V\rangle\!\rangle_\Pi^{1/2}$, $\|[V,W]\|_\Pi:=(\|V\|_\Pi^2+\|W\|_\Pi^2)^{1/2}$, $\|[V,W,u]\|_\Pi:=(\|V\|_\Pi^2+\|W\|_\Pi^2+\|u\|_2^2)^{1/2}$, and $\{t\}_+:=\max(t,0)$.

Let $\mathcal{R},\mathcal{S}$ be norms on $\mathbb{R}^{k_1\times k_2}$ and $\mathcal{Q}$ a norm on $\mathbb{R}^n$. Let $a_1,a_2,\bar a_1,\bar a_2,b_1,b_2,b_3,b_4,c_1,c_2,c_3,c_4,\gamma$ be nonnegative constants with $a_1,\bar a_1\in(0,1)$, $\gamma>0$, $c_4=\gamma c_2c_3$ and $b_1+c_1<\tfrac34 m^2$, where $m:=a_1\wedge\bar a_1=\min(a_1,\bar a_1)$. Fix a realization of the design for which the following four deterministic hypotheses hold simultaneously for every $V,W\in\mathbb{R}^{k_1\times k_2}$ and every $u\in\mathbb{R}^n$:
(1) $\|\mathfrak{X}^{(n)}(V)\|_2\ge a_1\|V\|_\Pi-a_2\mathcal{R}(V)$;
(2) $\|\mathfrak{X}^{(n)}(W)\|_2\ge \bar a_1\|W\|_\Pi-\bar a_2\mathcal{S}(W)$;
(3) $|\langle\!\langle V,W\rangle\!\rangle_n-\langle\!\langle V,W\rangle\!\rangle_\Pi|\le c_1\|V\|_\Pi\|W\|_\Pi+c_2\mathcal{R}(V)\|W\|_\Pi+c_3\|V\|_\Pi\mathcal{S}(W)+c_4\mathcal{R}(V)\mathcal{S}(W)$;
(4) $|\langle u,\mathfrak{X}^{(n)}(V+W)\rangle|\le b_1\|[V,W]\|_\Pi\|u\|_2+b_2\mathcal{R}(V)\|u\|_2+b_3\mathcal{S}(W)\|u\|_2+b_4\|[V,W]\|_\Pi\mathcal{Q}(u)$.

The goal is the inequality
$$\big\{\,\|\mathfrak{M}^{(n)}(V+W,u)\|_2^2-2\langle\!\langle V,W\rangle\!\rangle_\Pi\,\big\}_+^{1/2}\ \ge\ d_1\|[V,W,u]\|_\Pi-d_2\mathcal{R}(V)-d_3\mathcal{S}(W)-d_4\mathcal{Q}(u)\qquad\text{for all }[V,W,u].$$
Since this one-sided inequality alone does not select $(d_2,d_3,d_4)$, these three constants are *defined* to be the coefficients produced by the following mandatory derivation, which is to be carried out literally, with no additional splittings, no rescaling of arguments before applying an elementary inequality, and no optimization of any parameter. Only the two elementary inequalities $2xy\le x^2+y^2$ and $2xy\le \alpha^2x^2+\alpha^{-2}y^2$ (one single parameter $\alpha>0$, the same in every application) may be used for cross terms.

Put $\beta:=b_1+c_1$ and $b:=\beta+2\alpha^2$.

(D1) Set $d_1^2:=m^2-b$. The parameter $\alpha$ is fixed by the normalization $d_1^2=\tfrac34 m^2-\beta$.

(D2) Using (1), (2) and $a_1,\bar a_1\ge m$, write
$d_1^2\|[V,W,u]\|_\Pi^2\le(\|\mathfrak{X}^{(n)}(V)\|_2+a_2\mathcal{R}(V))^2+(\|\mathfrak{X}^{(n)}(W)\|_2+\bar a_2\mathcal{S}(W))^2+\|u\|_2^2-b\|[V,W,u]\|_\Pi^2$.
Apply $\sqrt{(A+B)^2+(\bar A+\bar B)^2+C^2}\le\sqrt{A^2+\bar A^2+C^2}+B+\bar B$ (all quantities nonnegative), then replace $\|u\|_2^2-b\|[V,W,u]\|_\Pi^2$ inside the root by its positive part, and restrict attention to the case $\|u\|_2^2\ge b\|[V,W,u]\|_\Pi^2$ (the complementary case being immediate). This yields
$d_1\|[V,W,u]\|_\Pi\le\{T_0-b\|[V,W,u]\|_\Pi^2\}^{1/2}+a_2\mathcal{R}(V)+\bar a_2\mathcal{S}(W)$, where $T_0:=\|\mathfrak{X}^{(n)}(V)\|_2^2+\|\mathfrak{X}^{(n)}(W)\|_2^2+\|u\|_2^2$.

(D3) Expand $T_0=\|\mathfrak{M}^{(n)}(V+W,u)\|_2^2-2\langle\!\langle V,W\rangle\!\rangle_\Pi+T_1+\big(T_2+2\langle\!\langle V,W\rangle\!\rangle_\Pi\big)$ with $T_1:=-2\langle u,\mathfrak{X}^{(n)}(V+W)\rangle$ and $T_2:=-2\langle\!\langle V,W\rangle\!\rangle_n$. Bound $T_1$ by (4) and $T_2+2\langle\!\langle V,W\rangle\!\rangle_\Pi$ by (3), and split each of the eight resulting products as follows:
• for each of the five products $b_2\mathcal{R}(V)\|u\|_2$, $b_3\mathcal{S}(W)\|u\|_2$, $b_4\|[V,W]\|_\Pi\mathcal{Q}(u)$, $c_2\mathcal{R}(V)\|W\|_\Pi$, $c_3\|V\|_\Pi\mathcal{S}(W)$, use $2xy\le\alpha^2x^2+\alpha^{-2}y^2$ with $x$ the $\Pi$-norm factor and $y$ the $\mathcal{R}$-, $\mathcal{S}$- or $\mathcal{Q}$-norm factor (times its constant);
• for each of the three products $b_1\|[V,W]\|_\Pi\|u\|_2$, $c_1\|V\|_\Pi\|W\|_\Pi$ and $c_4\mathcal{R}(V)\mathcal{S}(W)=\gamma c_2c_3\mathcal{R}(V)\mathcal{S}(W)$, use $2xy\le x^2+y^2$ with the two factors exactly as written.

(D4) Collect all terms proportional to $\|V\|_\Pi^2,\|W\|_\Pi^2,\|[V,W]\|_\Pi^2,\|u\|_2^2$, using $\|V\|_\Pi^2+\|W\|_\Pi^2=\|[V,W]\|_\Pi^2$; the coefficient of $\|[V,W]\|_\Pi^2$ is then exactly $b$, and the coefficient of $\|u\|_2^2$ is at most $b$, so enlarge the latter to $b$. Subtract $b\|[V,W,u]\|_\Pi^2=b(\|[V,W]\|_\Pi^2+\|u\|_2^2)$ and discard all the resulting (nonpositive) $\Pi$-norm and $\|u\|_2$ terms. Only $\|\mathfrak{M}^{(n)}(V+W,u)\|_2^2-2\langle\!\langle V,W\rangle\!\rangle_\Pi$ and terms in $\mathcal{R}(V)^2,\mathcal{S}(W)^2,\mathcal{Q}(u)^2$ remain.

(D5) Take square roots using only monotonicity of $t\mapsto\{t\}_+^{1/2}$ and subadditivity $\sqrt{x+y+z}\le\sqrt{x}+\sqrt{y}+\sqrt{z}$ for $x,y,z\ge0$, keeping the additive terms $a_2\mathcal{R}(V)+\bar a_2\mathcal{S}(W)$ from (D2) outside the roots. The result is the displayed target inequality with $d_1$ as in (D1) and with $d_2,d_3,d_4$ the resulting coefficients of $\mathcal{R}(V),\mathcal{S}(W),\mathcal{Q}(u)$.

Compute this uniquely determined triple $(d_2,d_3,d_4)$ in closed form as a function of $a_1,\bar a_1,a_2,\bar a_2,b_2,b_3,b_4,c_2,c_3,\gamma$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\ \sqrt{\frac{8(b_2^2+c_2^2)}{(a_1\wedge\bar a_1)^2}+\gamma c_2^2}\ +\ a_2\ ,\quad \sqrt{\frac{8(b_3^2+c_3^2)}{(a_1\wedge\bar a_1)^2}+\gamma c_3^2}\ +\ \bar a_2\ ,\quad \frac{2\sqrt{2}\,b_4}{a_1\wedge\bar a_1}\ \right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{aligned}
d_2&=a_2+\sqrt{\frac{8(b_2^2+c_2^2)}{m^2}+\gamma c_2c_3},\\[2mm]
d_3&=\bar a_2+\sqrt{\frac{8(b_3^2+c_3^2)}{m^2}+\gamma c_2c_3},\\[2mm]
d_4&=\frac{2\sqrt2\,b_4}{m},
\qquad m=\min\{a_1,\bar a_1\}.
\end{aligned}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer differs from the reference in both \(d_2\) and \(d_3\): it uses \(\gamma c_2c_3\) where the reference requires \(\gamma c_2^2\) and \(\gamma c_3^2\), respectively. These are not equivalent in general. The expression for \(d_4\) matches.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(m=\min\{a_1,\bar a_1\}\). The normalization in (D1) gives
\[
\alpha^2=\frac{m^2}{8},\qquad \alpha^{-2}=\frac{8}{m^2},\qquad 
d_1^2=\frac34m^2-(b_1+c_1).
\]

Writing \(r=\mathcal R(V)\), \(s=\mathcal S(W)\), \(q=\mathcal Q(u)\), \(v=\|V\|_\Pi\), \(w=\|W\|_\Pi\), \(z=\|u\|_2\), \(P^2=v^2+w^2\), the prescribed split gives
\[
\begin{aligned}
A_R&=\alpha^{-2}(b_2^2+c_2^2)+c_4,\\
A_S&=\alpha^{-2}(b_3^2+c_3^2)+c_4,\\
A_Q&=\alpha^{-2}b_4^2,
\end{aligned}
\]
with \(c_4=\gamma c_2c_3\). Thus (D2) and (D5) add the outside terms \(a_2r+\bar a_2s\), so \(d_2=a_2+\sqrt{A_R}\), \(d_3=\bar a_2+\sqrt{A_S}\), \(d_4=\sqrt{A_Q}\).

Therefore
\[
\boxed{
\begin{aligned}
d_2&=a_2+\sqrt{\frac{8(b_2^2+c_2^2)}{m^2}+\gamma c_2c_3},\\[2mm]
d_3&=\bar a_2+\sqrt{\frac{8(b_3^2+c_3^2)}{m^2}+\gamma c_2c_3},\\[2mm]
d_4&=\frac{2\sqrt2\,b_4}{m},
\qquad m=\min\{a_1,\bar a_1\}.
\end{aligned}}
\]

</details>

---

<a id="problem-692"></a>
## Problem `692` (Error #181) — `math.ST` · `tuple`

- **来源论文**：[Property testing in graphical models: testing small separation numbers](https://arxiv.org/abs/2405.10412) (`2405.10412v1` · 分类 `math.ST, stat.TH` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 4.9 (th:main3)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `183.4 min (11002s)` · 轮数 `1` · Shell/Python/Sage 命令 `80` 次 · Output Tokens `416,712` · [下载完整沙盒轨迹 (`traces/problem_0692.jsonl.gz`)](../../traces/problem_0692.jsonl.gz)

### 完整题面 (Problem Statement)

**Setup and conventions.** Fix integers $n\ge 3$ and $1\le k<n$, and $\epsilon\in(0,1)$. Let $G=([n],E)$ be a connected simple undirected graph with maximum degree $\Delta$; for $B\subseteq[n]$, $G_B$ is the induced subgraph and $G\setminus S:=G_{[n]\setminus S}$. Let $\mathbb S^n_+$ be the set of symmetric positive definite $n\times n$ matrices and
$$M(G)=\{\Sigma\in\mathbb S^n_+:(\Sigma^{-1})_{ij}=0\ \text{whenever } i\ne j,\ ij\notin E\}.$$
For $A,B\subseteq[n]$, $\Sigma_{A,B}$ is the submatrix with rows $A$ and columns $B$ (a matrix with an empty row or column set has rank $0$). For $S\subsetneq[n]$ put $\Sigma^{(S)}=\Sigma_{\bar S,\bar S}-\Sigma_{\bar S,S}\Sigma_{S,S}^{-1}\Sigma_{S,\bar S}$ with $\bar S=[n]\setminus S$, and $\Sigma^{(\emptyset)}=\Sigma$; the same notation is used with a principal submatrix $\Sigma_{V,V}$ in place of $\Sigma$, i.e. $(\Sigma_{V,V})^{(S)}$ for $S\subseteq V$. All logarithms are natural.

A *path* is a sequence of distinct vertices with consecutive vertices adjacent; a single vertex counts as a path. For a graph $H$ and $A,A'\subseteq V(H)$ (not necessarily disjoint), a set $S\subseteq V(H)$ *separates* $A$ from $A'$ in $H$ if every path of $H$ with one endpoint in $A$ and the other in $A'$ contains a vertex of $S$; $S$ is allowed to meet $A\cup A'$. Define $\mathrm{sep}_H(A,A')=\min\{|S|:S\ \text{separates}\ A\ \text{from}\ A'\ \text{in}\ H\}$, a **minimum cardinality** (not inclusion-minimal); it is finite, since $S=A$ always works.

$\Sigma\in M(G)$ is *$k$-strongly faithful to $G$* if for all $A,A'\subseteq[n]$ with $\mathrm{rank}(\Sigma_{A,A'})\le k$ one has $\mathrm{rank}(\Sigma_{A,A'})=\mathrm{sep}_G(A,A')$, separation being measured in the ambient graph $G$.

The *separation number* $\mathrm{sn}(G)$ is the smallest integer $s\ge 0$ such that every $W\subseteq[n]$ with $|W|\ge s+2$ can be partitioned into three pairwise disjoint sets $S,A,A'$ with $A,A'\ne\emptyset$, $|S|\le s$, $\max\{|A|,|A'|\}\le\frac23|W|$ and $S$ separating $A$ from $A'$ in $G_W$; such an $S$ is a $(\frac23,s)$-separator of $W$.

**Standing hypothesis.** $\Sigma\in M(G)$ is $k$-strongly faithful to $G$ (and $G$ is connected). All guarantees must hold for every such $\Sigma$ and every admissible choice in the arbitrary selections below.

**Query model.** The only access to $\Sigma$ is an oracle returning the exact value of one entry $\Sigma_{ij}$ of the global $n\times n$ matrix per query. The *query complexity* of a run is the number of **distinct** entries of $\Sigma$ queried during the whole run, including all recursive calls; every queried entry is cached forever and is never counted twice (in particular, entries reused in descendant calls or in Schur complements are counted once). All other work — sampling, enumeration of partitions, inversion, rank computation, arithmetic — is free. Thus evaluating $\mathrm{rank}(\Sigma_{A,A'})$ costs the queries for the not-yet-cached entries $\Sigma_{ij}$, $i\in A$, $j\in A'$; and one entry of a Schur complement is obtained as $\Sigma^{(S)}_{ij}=\Sigma_{ij}-\Sigma_{i,S}\Sigma_{S,S}^{-1}\Sigma_{S,j}$, i.e. from $\Sigma_{ij}$, the vectors $\Sigma_{i,S},\Sigma_{S,j}$ and the block $\Sigma_{S,S}$ (queried once).

**Subroutines.**

(a) ${\tt Components}(M,W)$, where $W$ is a vertex set and $M$ is a symmetric matrix indexed by vertices available entrywise (either $M=\Sigma_{V,V}$ or $M=(\Sigma_{V,V})^{(S)}$): set $A_0=W$, $\ell=0$; while $A_\ell\ne\emptyset$: pick any $i\in A_\ell$, query the column $M_{A_\ell\setminus\{i\},i}$, set $C_{\ell+1}=\{i\}\cup\{j\in A_\ell\setminus\{i\}:M_{ji}\ne0\}$, $A_{\ell+1}=A_\ell\setminus C_{\ell+1}$, $\ell\leftarrow\ell+1$; return $C_1,\dots,C_\ell$. (Under the standing hypothesis and the good-run assumption below, when $M=(\Sigma_{V,V})^{(S)}$ with $|S|\le k$ and $W=V\setminus S$, these blocks are the vertex sets of the connected components of $G_V\setminus S$.)

(b) ${\tt ABSeparator}(\Sigma_{V,V},A,A')$ for nonempty disjoint $A,A'\subseteq V$: set $r:=\mathrm{rank}(\Sigma_{A,A'})$ and $U:=\{v\in V:\mathrm{rank}(\Sigma_{A\cup\{v\},A'\cup\{v\}})=r\}$ (each rank test done by querying the needed entries). If $U=\emptyset$ return $S=\emptyset$; otherwise pick any $v_0\in U$, set $S:=\{v_0\}$, and for each $u\in U\setminus\{v_0\}$ in an arbitrary order, if $\mathrm{rank}(\Sigma_{A\cup S\cup\{u\},A'\cup S\cup\{u\}})=r$ then $S\leftarrow S\cup\{u\}$. Return $S$.

(c) ${\tt Separator}(\Sigma_{V,V},k)$: draw $W$ by sampling $m$ vertices i.i.d. uniformly from $V$ **with replacement**, independently in each call; $W$ is the list of the $m$ sampled points, so $|W|=m$ counts multiplicities, a partition of $W$ into $A,A'$ is a splitting of the $m$ sampled points into two groups (the pairs $A/A'$ and $A'/A$ are identified), and $\Sigma_{A,A'}$ is the submatrix of $\Sigma$ indexed by the vertices occurring in the two groups. Exhaustively enumerate all such partitions with $A,A'\ne\emptyset$ and $\max\{|A|,|A'|\}\le\frac23 m$, compute $\mathrm{rank}(\Sigma_{A,A'})$ for each, and let $A/A'$ be any minimizer, $r:=\mathrm{rank}(\Sigma_{A,A'})$. If $r>k$, **BREAK**: the entire run aborts immediately. Otherwise return $S:={\tt ABSeparator}(\Sigma_{V,V},A,A')$.

(d) ${\tt test.marginal}(\Sigma_{V,V},k)$, where $V$ is the index set of the matrix passed to that call ($V=[n]$ at the root), with the same $k$ and $m$ in every call: if $|V|\le k$, **STOP** (this call returns). Otherwise run ${\tt Separator}(\Sigma_{V,V},k)$ (which may BREAK the whole run) to obtain $S$, then run ${\tt Components}((\Sigma_{V,V})^{(S)},V\setminus S)$ to obtain $C_1,\dots,C_\ell$; for $i=1,\dots,\ell$ set $B:=C_i\cup S$ and call ${\tt test.marginal}(\Sigma_{B,B},k)$. The run *terminates* if all calls complete without any BREAK.

**Parameters.** Let $\delta=\frac7{30}$, $\delta'=\frac{\epsilon}{10n\log n}$, and let $m$ be the smallest integer with
$$m\ \ge\ \max\Big(\tfrac{110k}{\delta^2}\log\tfrac{88k}{\delta^2},\ \tfrac{2}{\delta^2}\log\tfrac{2}{\delta'}\Big).$$

**Good run.** The realized run is *good* if in every call of ${\tt ABSeparator}$ the returned $S$ satisfies $|S|=r=\mathrm{rank}(\Sigma_{A,A'})$. Assume the run is good; this is a hypothesis on the execution, not an event whose probability is to be estimated. Parts (i) and (ii) below are deterministic consequences of this hypothesis. In part (iii) the probability refers only to the i.i.d. uniform samples $W$ drawn in the calls of ${\tt Separator}$; all other selections (minimizing partition, $v_0$, the order in ${\tt ABSeparator}$, the vertex $i$ in ${\tt Components}$) are arbitrary.

**Question.** Under these hypotheses, state the sharp guarantees for this procedure: (i) the upper bound on $\mathrm{sn}(G)$, in terms of $k$, that is guaranteed if the algorithm terminates; (ii) the lower bound on $\mathrm{sn}(G)$, in terms of $k$, that is guaranteed if it breaks; (iii) the bound on the total query complexity of the run that holds with probability at least $1-\epsilon$, written as an $\mathcal O(\cdot)$ expression expanded in $n,k,\Delta,\epsilon$ with $m$ eliminated.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\mathrm{sn}(G)\le 2k,\quad \mathrm{sn}(G)>\tfrac23 k,\quad \mathcal O\!\left(nk\Delta\log n+nk\log k\log n+n\log^2 n+n\log(n/\epsilon)\right)\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\text{As stated, the procedure has no well-defined sharp guarantee of the requested form.}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s boxed answer rejects the existence of the requested guarantees and does not match the authoritative reference: (i) \(\mathrm{sn}(G)\le 2k\), (ii) \(\mathrm{sn}(G)>\frac23k\), and (iii) \(\mathcal O(nk\Delta\log n+nk\log k\log n+n\log^2 n+n\log(n/\epsilon))\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

\[
\boxed{\text{As stated, the procedure has no well-defined sharp guarantee of the requested form.}}
\]

The main obstruction is literal, not probabilistic:

- `Separator` samples with replacement, while `ABSeparator` is defined only for disjoint vertex sets. If a call samples only one vertex, every balanced split has set-supports \(A=A'\), so the next `ABSeparator` call violates its stated domain.
- Even ignoring that, good runs need not terminate. Take \(G=K_3\), \(k=2\), and a generic \(\Sigma\in M(K_3)\), which is \(2\)-strongly faithful. Any admissible sampled split has \(\mathrm{rank}=\mathrm{sep}=1\), and `ABSeparator` returns one endpoint in the smaller sampled side. Removing one vertex from \(K_3\) leaves \(K_2\), connected, so `Components` returns one component and the recursive call is on the same \(V\). Thus \(|S|=r\) at every `ABSeparator` call, so the run is good, but it loops forever. More generally, at a two-vertex call with \(k=1\) the same stalling occurs.
- Consequently, for \(\epsilon<1\) there is no high-probability guarantee that a finite completed run exists; hence the requested parameter-dependent query bound in (iii) is not available. Under the literal “distinct cached entries” accounting, the only universal bound is the tautological
  \[
  \#\text{queried entries}\le \binom{n+1}{2}=O(n^2),
  \]
  independent of \(k,\Delta,\epsilon,m\). This bound is sharp uniformly over parameters, e.g. a terminating star run with \(k=n-1\) can query all entries with high probability, but it is not the intended nontrivial bound.
- There is also a recursive-model issue: for a concentration graphical model, \(\Sigma_{V,V}\) need not lie in \(M(G_V)\), since
  \[
  (\Sigma_{V,V})^{-1}=K_{V,V}-K_{V,V^c}K_{V^c,V^c}^{-1}K_{V^c,V}
  \]
  can fill in nonedges. Thus the claimed identification of `Components` with components of \(G_V\setminus S\) is not generally valid after the root call.

So the stated algorithm does not support determinate answers to (i) and (ii), nor a nontrivial probabilistic query-complexity guarantee in (iii), without additional repairs such as excluding duplicate-support partitions, changing the stopping rule, and recursing on conditional rather than marginal matrices.

</details>

---
