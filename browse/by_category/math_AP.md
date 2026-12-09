# `math.AP` — HY4 (`Hy-dev1016-R2`) 错误题目详单（3 / 26 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#120](#problem-492) | `492` | `analysis` | [`2607.17410`](https://arxiv.org/abs/2607.17410) | 是 (`True`) | `completed` · 8.1m · 0 cmds |
| [#195](#problem-756) | `756` | `analysis` | [`2608.15337`](https://arxiv.org/abs/2608.15337) | 否 (`False`) | `completed` · 11.8m · 0 cmds |
| [#244](#problem-907) | `907` | `analysis` | [`2608.03995`](https://arxiv.org/abs/2608.03995) | 否 (`False`) | `completed` · 7.8m · 0 cmds |

---

<a id="problem-492"></a>
## Problem `492` (Error #120) — `math.AP` · `tuple`

- **来源论文**：[Phase-Field Models, Sharp Interface Limits, and Numerical Schemes for Contact Line Dynamics](https://arxiv.org/abs/2607.17410) (`2607.17410v1` · 分类 `math.AP` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 5.1 (thm:JKO_energy), conditions (eq:AC_convex_dt) and (eq:CH_convex_dt)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `8.1 min (487s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `25,317` · [下载完整沙盒轨迹 (`traces/problem_0492.jsonl.gz`)](../../traces/problem_0492.jsonl.gz)

### 完整题面 (Problem Statement)

**Setting.** Let $\Omega\subset\mathbb R^3$ be a bounded, connected, Lipschitz domain whose boundary contains the flat substrate portion $\Gamma:=\{(x,y,z)\in\partial\Omega:\ z=0\}$, assumed to have positive two-dimensional measure; every integral over $\Gamma$ is taken of traces of $H^1(\Omega)$ functions. Fix constants $\delta,\xi,\zeta,\sigma_{LG}>0$ and $\sigma_{SL},\sigma_{SG}>0$, write $\Delta\sigma:=\sigma_{SL}-\sigma_{SG}$ (either sign, possibly zero), and let $\Delta t>0$.

**Free energy (all integrals exact, no quadrature).**
$$E(\phi)=\frac{3\sqrt2}{4}\sigma_{LG}\int_\Omega\Big[\frac{\delta}{2}|\nabla\phi|^2+\frac1\delta F(\phi)\Big]\,d^3x+\Delta\sigma\int_\Gamma f_w(\phi)\,d^2x,$$
with $F(\phi)=\frac14(\phi^2-1)^2$ on all of $\mathbb R$ (so $F''(\phi)=3\phi^2-1$ and $\inf_{\mathbb R}F''=-1$), and with the $C^2$-extended wall density
$$f_w(\phi)=\begin{cases}\frac34(\phi-1)^2,&\phi>1,\\[2pt] \frac{\phi^3-3\phi}{4}+\frac12,&-1\le\phi\le1,\\[2pt] 1-\frac34(\phi+1)^2,&\phi<-1,\end{cases}$$
so that $\sup_{\mathbb R}|f_w''|=\frac32$ (attained).

**Dissipation functionals.**
$$\mathcal D_{AC}(u,u|_\Gamma)=\frac{3\sqrt2}{4}\frac{\xi\delta}{2}\int_\Omega u^2\,d^3x+\frac{3\sqrt2}{4}\frac{\zeta\delta}{2}\int_\Gamma (u|_\Gamma)^2\,d^2x,$$
$$\mathcal D_{CH}(u,u|_\Gamma)=\frac{3\sqrt2}{4}\frac{\xi}{2}\int_\Omega u\,(-\Delta_N)^{-1}u\,d^3x+\frac{3\sqrt2}{4}\frac{\zeta\delta}{2}\int_\Gamma (u|_\Gamma)^2\,d^2x.$$
Here, for mean-zero $u\in L^2(\Omega)$, $w=(-\Delta_N)^{-1}u$ is the unique mean-zero weak solution of $-\Delta w=u$ in $\Omega$ with $\partial_n w=0$ on $\partial\Omega$ (well defined since $\Omega$ is connected and bounded Lipschitz), and $\|u\|_{H^{-1}_N(\Omega)}^2:=\int_\Omega|\nabla w|^2\,d^3x=\int_\Omega u\,(-\Delta_N)^{-1}u\,d^3x$.

**Discrete spaces and steps.** Let $V_h\subset H^1(\Omega)$ be any finite-dimensional $H^1$-conforming space containing the constants, and $V_{h,0}:=\{v\in V_h:\int_\Omega v\,d^3x=0\}$. In the Cahn--Hilliard step the $H^{-1}$ term may be realized either by the continuum inverse above or by the Galerkin inverse in $V_{h,0}$, i.e. $\|r\|_{H^{-1}_{N,h}}^2:=\int_\Omega|\nabla w_h|^2$ where $w_h\in V_{h,0}$ solves $\int_\Omega\nabla w_h\cdot\nabla\eta_h=\int_\Omega r\,\eta_h$ for all $\eta_h\in V_{h,0}$; in either realization the interpolation inequality
$$\|v\|_{L^2(\Omega)}^2\le\|\nabla v\|_{L^2(\Omega)}\,\|v\|_{H^{-1}_N(\Omega)}\qquad(v\in V_{h,0})$$
holds with the corresponding norm. Given an arbitrary previous state $\phi^{n-1}\in V_h$, the minimizing-movement step is
$$\phi^n=\arg\min\Big\{J(\phi):=E(\phi)+\Delta t\,\mathcal D\big((\phi-\phi^{n-1})/\Delta t,\ (\phi-\phi^{n-1})/\Delta t|_\Gamma\big)\Big\},$$
with $\mathcal D=\mathcal D_{AC}$ and the constraint $\int_\Omega\phi=\int_\Omega\phi^{n-1}$ in the Allen--Cahn case, and $\mathcal D=\mathcal D_{CH}$ with the constraint $\phi-\phi^{n-1}\in V_{h,0}$ in the Cahn--Hilliard case. In both cases the admissible directions are the nonzero $v\in V_{h,0}$, and *strict convexity on the admissible affine space* means $J''(\phi)[v,v]>0$ for every admissible $\phi$ and every nonzero admissible $v$.

**Prescribed estimation framework.** The thresholds must be obtained from the exact second variation $J''(\phi)[v,v]$ using only the following steps, with no Poincaré inequality, no trace inequality, no Neumann eigenvalue information, and no coupling between bulk and wall contributions:
1. Replace $F''(\phi)$ by its global lower bound $\inf_{\mathbb R}F''=-1$ and $\Delta\sigma f_w''(\phi)$ by its global lower bound $-\tfrac32|\Delta\sigma|$, i.e. use only the two global constants above, uniformly in $\phi\in\mathbb R$.
2. Require the resulting constant bulk zeroth-order coefficient and the resulting constant wall coefficient each to be **nonnegative** separately. In the Allen--Cahn case the bulk zeroth-order condition is imposed with the gradient term $\frac{3\sqrt2}{4}\sigma_{LG}\delta\|\nabla v\|_{L^2(\Omega)}^2$ discarded; that gradient term is then retained solely to supply strict positivity, using that a nonzero mean-zero $v$ on a connected $\Omega$ has $\nabla v\neq0$.
3. In the Cahn--Hilliard case, bound the bulk part of $J''$ from below by
$$\frac{3\sqrt2}{4}\Big[\sigma_{LG}\delta\,a^2-\frac{\sigma_{LG}}{\delta}\|v\|_{L^2(\Omega)}^2+\frac{\xi}{\Delta t}\,b^2\Big],\qquad a:=\|\nabla v\|_{L^2(\Omega)},\quad b:=\|v\|_{H^{-1}_N(\Omega)},$$
then apply the interpolation inequality $\|v\|_{L^2}^2\le ab$ and require the resulting quadratic form $Q(a,b)=\sigma_{LG}\delta\,a^2-\frac{\sigma_{LG}}{\delta}ab+\frac{\xi}{\Delta t}b^2$ to be **positive definite** (equivalently $Q(a,b)>0$ for all $a,b\ge0$ not both zero), using the optimal constant in this criterion.

**What to report.** Determine the two largest time-step thresholds obtainable from this framework that are expressed only in terms of $\xi,\zeta,\delta,\sigma_{LG},|\Delta\sigma|$ and that are valid uniformly for every $\Omega,\Gamma$ as above, every such $V_h$ (either $H^{-1}$ realization), every $\phi^{n-1}\in V_h$ and every admissible $\phi$: report the Allen--Cahn threshold and the Cahn--Hilliard threshold. For each, state the condition on $\Delta t$ with the correct inequality type by deciding whether the borderline value still satisfies the requirements of the framework (non-strict inequality) or fails them (strict inequality). Use the convention that a constraint whose denominator vanishes is vacuous, i.e. contributes threshold $+\infty$ and is dropped from any minimum.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\Delta t\le\min\left\{\frac{\xi\delta^2}{\sigma_{LG}},\ \frac{\zeta\delta}{\sqrt2\,|\sigma_{SL}-\sigma_{SG}|}\right\}\ (\text{Allen--Cahn}),\quad \Delta t<\min\left\{\frac{4\xi\delta^3}{\sigma_{LG}},\ \frac{\zeta\delta}{\sqrt2\,|\sigma_{SL}-\sigma_{SG}|}\right\}\ (\text{Cahn--Hilliard})\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{gathered}
W:=\begin{cases}
\dfrac{\zeta\delta}{\sqrt2\,|\Delta\sigma|},& |\Delta\sigma|>0,\\[4pt]
+\infty,& |\Delta\sigma|=0,
\end{cases}
\quad
A:=\frac{\xi\delta^2}{\sigma_{LG}},\quad
B:=\frac{4\xi\delta^3}{\sigma_{LG}}.\\[4pt]
\text{Allen--Cahn: }\quad 0<\Delta t\le \min\{A,W\}.\\[4pt]
\text{Cahn--Hilliard: }\quad 0<\Delta t<B\ \text{ and }\ 0<\Delta t\le W.\\[4pt]
\text{Equivalently, for }T_{CH}:=\min\{B,W\}:
\quad
\begin{cases}
0<\Delta t\le T_{CH},& W<B,\\
0<\Delta t<T_{CH},& B\le W.
\end{cases}
\end{gathered}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The Allen–Cahn answer matches. The Cahn–Hilliard answer differs: the reference requires Δt &lt; min{B,W} in all cases, while the model’s boxed answer permits Δt = W when W &lt; B. Thus its final condition is not equivalent to the authoritative reference.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(C:=\frac{3\sqrt2}{4}\). For \(v\in V_{h,0}\), the Allen–Cahn second variation satisfies, after the prescribed global replacements,
\[
J''_{AC}[v,v]\ge C\sigma_{LG}\delta\|\nabla v\|^2
+C\Big(\frac{\xi\delta}{\Delta t}-\frac{\sigma_{LG}}{\delta}\Big)\|v\|_{L^2(\Omega)}^2
+\Big(\frac{C\zeta\delta}{\Delta t}-\frac32|\Delta\sigma|\Big)\|v\|_{L^2(\Gamma)}^2 .
\]
Thus the separate nonnegativity tests give
\[
\Delta t\le \frac{\xi\delta^2}{\sigma_{LG}},
\qquad
\Delta t\le \frac{C\zeta\delta}{(3/2)|\Delta\sigma|}
=\frac{\zeta\delta}{\sqrt2\,|\Delta\sigma|},
\]
with the wall constraint vacuous if \(|\Delta\sigma|=0\). Equality is allowed, since for nonzero \(v\in V_{h,0}\) connectedness gives \(\|\nabla v\|_{L^2(\Omega)}>0\).

For Cahn–Hilliard, the wall test is the same. The bulk part becomes
\[
C\,Q(a,b),\qquad
Q(a,b)=\sigma_{LG}\delta a^2-\frac{\sigma_{LG}}{\delta}ab+\frac{\xi}{\Delta t}b^2,
\]
using \(\|v\|_{L^2}^2\le ab\). Completing the square,
\[
Q(a,b)=\sigma_{LG}\delta\Big(a-\frac{b}{2\delta^2}\Big)^2
+\Big(\frac{\xi}{\Delta t}-\frac{\sigma_{LG}}{4\delta^3}\Big)b^2.
\]
So \(Q\) is positive definite iff
\[
\Delta t<\frac{4\xi\delta^3}{\sigma_{LG}}.
\]
The borderline fails the stipulated positive-definiteness requirement, since \(Q(b/(2\delta^2),b)=0\).

\[
\boxed{
\begin{gathered}
W:=\begin{cases}
\dfrac{\zeta\delta}{\sqrt2\,|\Delta\sigma|},& |\Delta\sigma|>0,\\[4pt]
+\infty,& |\Delta\sigma|=0,
\end{cases}
\quad
A:=\frac{\xi\delta^2}{\sigma_{LG}},\quad
B:=\frac{4\xi\delta^3}{\sigma_{LG}}.\\[4pt]
\text{Allen--Cahn: }\quad 0<\Delta t\le \min\{A,W\}.\\[4pt]
\text{Cahn--Hilliard: }\quad 0<\Delta t<B\ \text{ and }\ 0<\Delta t\le W.\\[4pt]
\text{Equivalently, for }T_{CH}:=\min\{B,W\}:
\quad
\begin{cases}
0<\Delta t\le T_{CH},& W<B,\\
0<\Delta t<T_{CH},& B\le W.
\end{cases}
\end{gathered}
}
\]

</details>

---

<a id="problem-756"></a>
## Problem `756` (Error #195) — `math.AP` · `tuple`

- **来源论文**：[The Physical Cutoff Does Not Restore Homogenization: Phase-Dependent Burning in the Strain G-Equation](https://arxiv.org/abs/2608.15337) (`2608.15337v1` · 分类 `math.AP, cs.LG` · 批次 `hard42_new`)
- **原文定位**：`Section 5.1 (Lemma 5.1 Coordinate Rectangular Domination and the definition of $a_1,a_2,\widehat H$), Section 6 'The Cellular Comparison Channel' (vanishing transverse coefficient, endpoint values, $\kappa$), Corollary 6.2 / Theorem 2.1 eq. (slow-main); proof overview Section 2.3, moves 2-3`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `11.8 min (706s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `39,075` · [下载完整沙盒轨迹 (`traces/problem_0756.jsonl.gz`)](../../traces/problem_0756.jsonl.gz)

### 完整题面 (Problem Statement)

Work on $\mathbb R^2$ with the $2\pi$-periodic cellular flow $V_0(x)=(-\sin x_1\cos x_2,\ \cos x_1\sin x_2)$, $V_A=A V_0$ with $A>0$, strain tensor $S_{V_A}=\tfrac12(DV_A+DV_A^{\mathsf T})$, and Markstein parameter $d>0$ subject only to $\mu:=Ad>1$. Write $(a)_+=\max\{a,0\}$ and let
$$H(x,q)=\Big(1+d\frac{q^{\mathsf T}S_{V_A}(x)q}{|q|^2}\Big)_+|q|+V_A(x)\cdot q\quad(q\neq0),\qquad H(x,0)=0,$$
be the physical positive-part strain Hamiltonian. For a unit vector $p=(p_1,p_2)$ let $G_+^p$ be the unique viscosity solution of $G_t+H(x,DG)=0$, $G(x,0)=p\cdot x$, in the planar periodic class ($G(x,t)-p\cdot x$ is $2\pi\mathbb Z^2$-periodic).

Consider comparison Hamiltonians of the coordinate-decoupled form
$$\widehat H_b(x,q)=V_A(x)\cdot q+b_1(x)|q_1|+b_2(x)|q_2|,$$
where $b_1,b_2:\mathbb R^2\to[0,\infty)$ are continuous and $2\pi$-periodic in each variable; call the pair $b=(b_1,b_2)$ *admissible* if $H(x,q)\le\widehat H_b(x,q)$ for all $x\in\mathbb R^2,q\in\mathbb R^2$. Let $\mathcal K_b(x)$ be the compact convex set whose support function is $\widehat H_b(x,\cdot)$, and consider the reversed controlled inclusion $\dot X(t)\in-\mathcal K_b(X(t))$, i.e. $\dot X=-V_A(X)+b_1(X)\eta_1(t)e_1+b_2(X)\eta_2(t)e_2$ with arbitrary measurable $\eta_i(t)\in[-1,1]$ (Carathéodory solutions). For $0<r\le\pi/2$ put $D_r=[\pi-r,\pi+r]\times\{0\}$ and call $D_r$ *trapped for $b$* if every such trajectory starting in $D_r$ remains in $D_r$ for all $t\ge0$.

Compute exactly, in terms of $A,d$ (and $p$ where relevant):
(i) the pointwise minimal admissible pair $(b_1,b_2)$, as explicit formulas in $x$;
(ii) the exact set of parameters $(A,d)$ with $Ad>1$ for which $D_r$ is trapped for some admissible $b$ and some $r>0$;
(iii) the maximal trapped half-width $r^*$ (attained, and realized by the minimal pair), and the uniform inward speed margin $\kappa>0$ available at the two endpoints of $D_{r^*}$;
(iv) the largest constant $B(p,A,d)$ for which this certificate yields $G_+^p(x,t)\ge B(p,A,d)$ for all $x\in D_{r^*}$ and all $t\ge0$.

Give all five items as exact closed-form expressions (no asymptotics, no unspecified constants).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\Big(b_1(x)=\big(1-Ad\cos x_1\cos x_2\big)_+,\ b_2(x)=\big(1+Ad\cos x_1\cos x_2\big)_+;\quad Ad>\sqrt{1+4d^2};\quad r^*=\arccos\frac{1}{Ad};\quad \kappa=\frac{\sqrt{(Ad)^2-1}}{d}-2;\quad B(p,A,d)=\pi p_1-\arccos\frac{1}{Ad}\,|p_1|\Big)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{aligned}
\text{(i)}\quad&
\underline b_1(x)=(1-Ad\cos x_1\cos x_2)_+,\quad
\underline b_2(x)=(1+Ad\cos x_1\cos x_2)_+;\\[2mm]
\text{(ii)}\quad&
D_r\text{ is trapped for some admissible }b,\ r>0
\iff A>2,\ d\ge (A^2-4)^{-1/2};\\[2mm]
\text{(iii)}\quad&
r^*=\arccos\frac1{Ad},\qquad
\kappa=\sqrt{A^2-\frac1{d^2}}-2
\quad(\kappa>0\iff d>(A^2-4)^{-1/2});\\[2mm]
\text{(iv)}\quad&
B(p,A,d)=\pi p_1-\arccos\!\Big(\frac1{Ad}\Big)|p_1|.
\end{aligned}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final parameter set includes the equality case \(d=(A^2-4)^{-1/2}\), whereas the reference requires the strict inequality \(Ad>\sqrt{1+4d^2}\). It also permits \(\kappa=0\) on that boundary, while the reference requires \(\kappa>0\). The other formulas match, but these differing conditions make the final answer incorrect.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\mu=Ad\) and \(z=\cos x_1\cos x_2\). I find a small boundary-convention issue: under the stated non-strict definition of “trapped,” the invariant interval exists also when the endpoint inward margin is zero. Thus \(\kappa>0\) only on the strict subset. I record both.

For \(q\neq0\),
\[
H(x,q)-V_A(x)\cdot q
=\frac{\big((1-\mu z)q_1^2+(1+\mu z)q_2^2\big)_+}{|q|}.
\]
Put \(u=|q_1|,\ v=|q_2|,\ R=(u^2+v^2)^{1/2}\), \(a=1-\mu z,\ c=1+\mu z\). Since \(a u^2\le a_+uR\) and \(c v^2\le c_+vR\), we get
\[
\frac{(a u^2+c v^2)_+}{R}\le a_+u+c_+v.
\]
Equality along \(q=e_1,e_2\) forces the same lower bounds, so the pointwise minimal admissible pair is
\[
\underline b_1(x)=(1-\mu\cos x_1\cos x_2)_+,\qquad
\underline b_2(x)=(1+\mu\cos x_1\cos x_2)_+.
\]

On \(D_r\), write \(u=|x_1-\pi|\le r\). Then
\[
\underline b_1=(1+\mu\cos u)_+,\qquad
\underline b_2=(1-\mu\cos u)_+.
\]
Strong invariance of \(D_r\) forces \(\underline b_2=0\) throughout \(D_r\), hence
\[
r\le \alpha:=\arccos\frac1\mu.
\]
It also forces no outward horizontal velocity at the endpoints:
\[
A\sin r\ge \underline b_1(\pi\pm r,0)=1+\mu\cos r.
\]
The function \(\phi(r)=A\sin r-\mu\cos r\) is strictly increasing on \((0,\pi/2]\). Hence some \(r>0\) works iff
\[
\phi(\alpha)\ge1
\iff A\sin\alpha\ge2
\iff A^2-\frac1{d^2}\ge4.
\]
Since this already implies \(Ad>1\), the exact non-strict trapping parameter set is
\[
\mathcal P=\left\{(A,d):A>2,\ d\ge \frac1{\sqrt{A^2-4}}\right\}.
\]
For these parameters, every trapped radius is \(\le\alpha\), and \(r=\alpha\) is trapped for \(\underline b\), so
\[
r^*=\alpha=\arccos\frac1{Ad}.
\]
The endpoint inward margin for \(\underline b\) is
\[
\kappa=A\sin\alpha-2
=\sqrt{A^2-\frac1{d^2}}-2.
\]
Thus \(\kappa>0\) exactly on the strict set
\[
\mathcal P_+=\left\{A>2,\ d>\frac1{\sqrt{A^2-4}}\right\},
\]
while on the boundary \(A^2-d^{-2}=4\) the interval is still trapped under the stated definition but \(\kappa=0\).

For the certificate, \(\widehat G_{\underline b}\) has the representation
\[
\widehat G_{\underline b}(x,t)
=\inf p\cdot X(t),\qquad
\dot X=-V_A(X)+\underline b_1(X)\eta_1e_1+\underline b_2(X)\eta_2e_2,\quad X(0)=x.
\]
Trapping gives \(\widehat G_{\underline b}(x,t)\ge \min_{y\in D_{r^*}}p\cdot y\), and comparison gives \(G_+^p\ge \widehat G_{\underline b}\). Since \(t=0\) gives the matching upper limitation,
\[
B(p,A,d)=\min_{y\in D_{r^*}}p\cdot y
=\pi p_1-r^*|p_1|.
\]

\[
\boxed{
\begin{aligned}
\text{(i)}\quad&
\underline b_1(x)=(1-Ad\cos x_1\cos x_2)_+,\quad
\underline b_2(x)=(1+Ad\cos x_1\cos x_2)_+;\\[2mm]
\text{(ii)}\quad&
D_r\text{ is trapped for some admissible }b,\ r>0
\iff A>2,\ d\ge (A^2-4)^{-1/2};\\[2mm]
\text{(iii)}\quad&
r^*=\arccos\frac1{Ad},\qquad
\kappa=\sqrt{A^2-\frac1{d^2}}-2
\quad(\kappa>0\iff d>(A^2-4)^{-1/2});\\[2mm]
\text{(iv)}\quad&
B(p,A,d)=\pi p_1-\arccos\!\Big(\frac1{Ad}\Big)|p_1|.
\end{aligned}}
\]

</details>

---

<a id="problem-907"></a>
## Problem `907` (Error #244) — `math.AP` · `tuple`

- **来源论文**：[Refraction laws in spatio-temporal media](https://arxiv.org/abs/2608.03995) (`2608.03995v1` · 分类 `math.AP, math-ph, math.MP, physics.optics` · 批次 `hard42_new`)
- **原文定位**：`Section \ref{sec:amplitude_calculation}, Subsection \ref{subsec:amplitude_example} (oblique-incidence example): equations \eqref{eq:example-material-constants}--\eqref{eq:example-unit-directions}, the reduced system \eqref{eq:example-reduced-scalar-system} and its solution \eqref{eq:example-scalar-solution}--\eqref{eq:example-vector-amplitudes}, obtained from the full system \eqref{eq:amplitude-system} of Subsection \ref{subsec:full_amplitude_system}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `7.8 min (468s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `23,075` · [下载完整沙盒轨迹 (`traces/problem_0907.jsonl.gz`)](../../traces/problem_0907.jsonl.gz)

### 完整题面 (Problem Statement)

Work in CGS units with the source-free Maxwell system \nabla\cdot(\varepsilon\mathbf E)=0, \nabla\cdot(\mu\mathbf H)=0, \nabla\times\mathbf E=-\frac1c\partial_t(\mu\mathbf H), \nabla\times\mathbf H=\frac1c\partial_t(\varepsilon\mathbf E), imposed in the sense of space-time distributions on \mathbb R^3\times\mathbb R (fields are piecewise smooth, with possible jumps only at t=0 and on \Gamma). Let \Omega_1=\{x_3<0\}, \Omega_2=\{x_3>0\}, \Gamma=\{x_3=0\} with unit normal \mathbf n=(0,0,1) oriented from \Omega_1 to \Omega_2. The material parameters are \varepsilon=\mu=1 for all x when t<0, and for t>0 they are (\varepsilon,\mu)=(2,2) in \Omega_1 and (\varepsilon,\mu)=(2,6) in \Omega_2; set v=1/\sqrt{\varepsilon\mu} in each region (v_-, v_+^1, v_+^2). Fix t_0=0, \omega_1>0 and E_0\in\mathbb C\setminus\{0\}, and prescribe for t<0 in all of \mathbb R^3
\mathbf E=\mathbf I e^{i\omega_1(\kappa_i\cdot x/v_- -t)} with \mathbf I=E_0\mathbf e_2 and \kappa_i=\frac{\sqrt3}{2}\mathbf e_1+\frac12\mathbf e_3.
For t>0 the field in \Omega_1 is
\mathbf T e^{i\omega_3(\kappa_t^1\cdot x/v_+^1-t)}+\mathbf R e^{i\omega_2(\kappa_r^1\cdot x/v_+^1-t)}+\mathbf R_1 e^{i\omega_3(\mathbf m_r^1\cdot x/v_+^1-t)}+\mathbf R_2 e^{i\omega_2(\mathbf m_r^2\cdot x/v_+^1-t)},
and the field in \Omega_2 is
\mathbf T_1 e^{i\omega_3(\mathbf m_t^1\cdot x/v_+^2-t)}+\mathbf T_2 e^{i\omega_2(\mathbf m_t^2\cdot x/v_+^2-t)}.
Here \omega_2,\omega_3>0 and the unit vectors \kappa_t^1,\kappa_r^1 are to be determined from the temporal jump conditions at t=0, while
\mathbf m_t^1=\frac12\mathbf e_1+\frac{\sqrt3}{2}\mathbf e_3, \mathbf m_t^2=\frac12\mathbf e_1-\frac{\sqrt3}{2}\mathbf e_3, \mathbf m_r^1=\frac{\sqrt3}{2}\mathbf e_1+\frac12\mathbf e_3, \mathbf m_r^2=\frac{\sqrt3}{2}\mathbf e_1-\frac12\mathbf e_3
are prescribed. The magnetic field of each plane-wave component is obtained from Faraday's law by integrating in t, with the time-independent (x-only) integration term set to zero; the total \mathbf H in each region is the corresponding sum of components. All six amplitudes \mathbf T,\mathbf R,\mathbf T_1,\mathbf T_2,\mathbf R_1,\mathbf R_2 are constant vectors in \mathbb C^3, each orthogonal to its own phase unit vector. The distributional Maxwell system is imposed across t=0 separately in \Omega_1 (incident versus the \mathbf T,\mathbf R branches) and in \Omega_2 (incident versus the \mathbf T_1,\mathbf T_2 branches), and across \Gamma for all t>0 with the full four-term \Omega_1 field and two-term \Omega_2 field. Convention: the \omega_3 and \omega_2 branches are treated as independent, i.e. every interface identity for t>0 on \Gamma is imposed by equating the coefficients of e^{-i\omega_3 t} and of e^{-i\omega_2 t} separately, even if the two frequencies turn out to coincide.
Compute the unique tuple (\mathbf T,\mathbf R,\mathbf T_1,\mathbf T_2,\mathbf R_1,\mathbf R_2) in terms of E_0 and the standard basis \mathbf e_1,\mathbf e_2,\mathbf e_3.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(\mathbf T,\mathbf R,\mathbf T_1,\mathbf T_2,\mathbf R_1,\mathbf R_2)=\left(\tfrac{E_0}{2}\mathbf e_2,\ \mathbf 0,\ \tfrac{E_0}{3}\mathbf e_2,\ \tfrac{E_0}{6}\mathbf e_2,\ -\tfrac{E_0}{6}\mathbf e_2,\ \tfrac{E_0}{6}\mathbf e_2\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\text{No such tuple }(\mathbf T,\mathbf R,\mathbf T_1,\mathbf T_2,\mathbf R_1,\mathbf R_2)\text{ exists for }E_0\ne0.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s boxed final answer states that no such tuple exists, whereas the authoritative reference gives a specific tuple of six amplitudes. These answers do not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

In \(\Omega_2\), write \(\Theta=\Theta(t)\). Ampère’s law contains
\[
\frac1c\partial_t(\varepsilon\mathbf E)
 =\cdots+\frac{\delta(t)}c\,[\varepsilon\mathbf E]_{t=0^-}^{t=0^+},
\]
while \(\nabla\times\mathbf H\) has no \(\delta(t)\). Hence
\[
[\varepsilon\mathbf E]_{t=0^-}^{t=0^+}=0
\qquad\text{in }\Omega_2.
\]

Since \(v_+^2=1/(2\sqrt3)\), this condition becomes
\[
2\mathbf T_1e^{i\mathbf K_1\cdot x}
+2\mathbf T_2e^{i\mathbf K_2\cdot x}
=E_0\mathbf e_2e^{i\mathbf K_i\cdot x},
\]
where
\[
\mathbf K_i=\omega_1\left(\frac{\sqrt3}{2},0,\frac12\right),\quad
\mathbf K_1=(\sqrt3\omega_3,0,3\omega_3),\quad
\mathbf K_2=(\sqrt3\omega_2,0,-3\omega_2).
\]
For positive frequencies, \(\mathbf K_1\ne\mathbf K_i\) because equality would require simultaneously \(\omega_3=\omega_1/2\) and \(\omega_3=\omega_1/6\); likewise \(\mathbf K_2\ne\mathbf K_i\), and \(\mathbf K_1\ne\mathbf K_2\). Thus these exponentials are linearly independent on the open set \(\Omega_2\). The nonzero coefficient of \(e^{i\mathbf K_i\cdot x}\) then cannot be matched.

Therefore the stated ansatz contradicts the distributional Maxwell equations, regardless of the interface amplitudes or the stipulated branch convention:
\[
\boxed{\text{No such tuple }(\mathbf T,\mathbf R,\mathbf T_1,\mathbf T_2,\mathbf R_1,\mathbf R_2)\text{ exists for }E_0\ne0.}
\]

</details>

---
