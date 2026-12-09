# `math.MG` — HY4 (`Hy-dev1016-R2`) 错误题目详单（3 / 27 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#66](#problem-295) | `295` | `discrete` | [`2608.26059`](https://arxiv.org/abs/2608.26059) | 是 (`True`) | `completed` · 22.5m · 0 cmds |
| [#99](#problem-401) | `401` | `discrete` | [`2412.00572`](https://arxiv.org/abs/2412.00572) | 是 (`True`) | `completed` · 4.9m · 0 cmds |
| [#268](#problem-982) | `982` | `discrete` | [`2607.00690`](https://arxiv.org/abs/2607.00690) | 是 (`True`) | `completed` · 19.1m · 2 cmds |

---

<a id="problem-295"></a>
## Problem `295` (Error #66) — `math.MG` · `formula`

- **来源论文**：[Linear isoperimetric filling inequalities in Hadamard spaces at and above the asymptotic rank](https://arxiv.org/abs/2608.26059) (`2608.26059v1` · 分类 `math.MG, math.GR, math.GT` · 批次 `qa_v9x`)
- **原文定位**：`Corollary 6.1 (Another characterization of asymptotic rank)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `22.5 min (1350s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `64,204` · [下载完整沙盒轨迹 (`traces/problem_0295.jsonl.gz`)](../../traces/problem_0295.jsonl.gz)

### 完整题面 (Problem Statement)

Let $X$ be a complete $\mathrm{CAT}(0)$-space. For $T\in\mathbf{I}_k(X)$ (Ambrosio–Kirchheim integral $k$-currents of finite mass) with $\partial T=0$, put $\mathbf{F}_X(T):=\inf\{\mathbf{M}(V):V\in\mathbf{I}_{k+1}(X),\ \partial V=T\}$ and $\mathrm{FV}_{k+1}^X(r):=\sup\{\mathbf{F}_X(T):T\in\mathbf{I}_k(X),\ \partial T=0,\ \mathbf{M}(T)\le r\}$, where $\mathbf{M}$ is the mass. The asymptotic rank of $X$ is at least $m\ge1$ if there exist $r_i\to\infty$ and subsets $A_i\subseteq X$ with $(A_i,d/r_i)$ Gromov–Hausdorff converging to the unit ball of $\mathbb{R}^m$; $X$ has asymptotic Nagata dimension at most $n$ if there are $s_0,c>0$ such that for each $s>s_0$ there is a cover of $X$ by sets of diameter $\le cs$ with the property that every set of diameter $\le s$ meets at most $n+1$ members. Assume $X$ has finite asymptotic Nagata dimension and finite asymptotic rank $\nu\ge1$. Give an exact expression for $\nu$ solely in terms of the family of filling volume functions $\mathrm{FV}_{k+1}^X$, $k\ge1$, and their growth as $r\to\infty$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\nu=\min\{k\geq 1:\ \mathrm{FV}^X_{k+1}(r)=\mathcal{O}(r)\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
\nu=
\sup\!\left(\{1\}\cup
\left\{k+1:\ k\ge1,\ 
\limsup_{r\to\infty}
\frac{\mathrm{FV}_{k+1}^{X}(r)}{r^{(k+1)/k}}>0
\right\}\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The reference identifies ν as the smallest k with linear growth, FVᵡₖ₊₁(r) = O(r). The model instead uses a threshold for sub-Euclidean growth, o(r^((k+1)/k)). These are different growth conditions; the boxed expression does not match the reference criterion.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let  
\[
E_X:=\left\{k\ge 1:\ \limsup_{r\to\infty}
\frac{\mathrm{FV}_{k+1}^{X}(r)}{r^{(k+1)/k}}>0\right\}.
\]
The filling characterization of asymptotic rank gives
\[
\operatorname{asrk}(X)\ge k+1 \iff k\in E_X
\iff \mathrm{FV}_{k+1}^{X}(r)\ne o\!\left(r^{(k+1)/k}\right).
\]
Hence, if \(\operatorname{asrk}(X)=\nu\), then \(E_X=\{1,\dots,\nu-1\}\) and for \(k\ge\nu\) the corresponding filling function is \(o(r^{(k+1)/k})\). Therefore
\[
\boxed{\displaystyle
\nu=
\sup\!\left(\{1\}\cup
\left\{k+1:\ k\ge1,\ 
\limsup_{r\to\infty}
\frac{\mathrm{FV}_{k+1}^{X}(r)}{r^{(k+1)/k}}>0
\right\}\right)}
\]
Equivalently, with the convention \(\sup\varnothing=0\),
\[
\nu=1+\sup\left\{k\ge1:\ 
\lim_{r\to\infty}\frac{\mathrm{FV}_{k+1}^X(r)}{r^{(k+1)/k}}\neq 0
\text{ along a sequence, i.e. } \limsup>0\right\}.
\]

</details>

---

<a id="problem-401"></a>
## Problem `401` (Error #99) — `math.MG` · `number`

- **来源论文**：[On Nearly Optimal Paper Moebius Bands](https://arxiv.org/abs/2412.00572) (`2412.00572v1` · 分类 `math.MG` · 批次 `qa_v9y`)
- **原文定位**：`Theorem \ref{eff} (Theorem 1.1)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `4.9 min (292s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `14,736` · [下载完整沙盒轨迹 (`traces/problem_0401.jsonl.gz`)](../../traces/problem_0401.jsonl.gz)

### 完整题面 (Problem Statement)

**Notation and definitions.** For $\lambda>0$ let $M_\lambda=\big([0,\lambda]\times[0,1]\big)/\!\sim$, where $(0,y)\sim(\lambda,1-y)$ (the two length-$1$ sides are glued with a flip), equipped with the flat metric inherited from the Euclidean rectangle; $\lambda$ is the *aspect ratio*. Its boundary $\partial M_\lambda$ is a single circle of length $2\lambda$, parametrized by arclength $s\in\mathbb{R}/(2\lambda\mathbb{Z})$ so that $s\in[0,\lambda]$ corresponds to $(s,0)$ and $s\in[\lambda,2\lambda]$ to $(s-\lambda,1)$. A *smooth embedded paper Moebius band* is a $C^\infty$ isometric embedding $I:M_\lambda\to\mathbb{R}^3$ (an injective immersion, a homeomorphism onto its image, preserving the length of every curve); put $\Omega=I(M_\lambda)$. Write $\ell(\cdot)$ for arclength. A *bend* of $\Omega$ is a straight line segment contained in $\Omega$ meeting $\partial\Omega$ exactly in its two endpoints; a *$T$-pattern* is a pair of bends of $\Omega$ lying in perpendicular intersecting lines.

Fix such an $I$ together with a $T$-pattern $(T,B)$. Let $p_1,p_3\in\partial M_\lambda$ be the endpoints of $I^{-1}(T)$ and $p_2,p_4$ the endpoints of $I^{-1}(B)$, labelled so that $p_1,p_2,p_3,p_4$ occur in this cyclic order in the arclength parametrization, and let $E_1,E_2,E_3,E_4$ be the four closed arcs they cut out ($E_i$ runs from $p_i$ to $p_{i+1}$, indices mod $4$). Since $I$ is isometric, $I|_{E_i}$ is a unit-speed map for the arclength parametrization of $E_i$. Let $I_*:\partial M_\lambda\to\mathbb{R}^3$ be the unique map that is affine (constant speed) on each $E_i$ and agrees with $I$ at $p_1,p_2,p_3,p_4$.

**Reference configuration.** On $\partial M_{\sqrt3}$ (a circle of length $2\sqrt3$) let $p^0_1,p^0_2,p^0_3,p^0_4$ be the points with arclength parameters $0,\ 2/\sqrt3,\ 4/\sqrt3,\ 5/\sqrt3$. Let $I_0:M_{\sqrt3}\to\mathbb{R}^3$ be any map whose restriction to $\partial M_{\sqrt3}$ is affine on each of the four arcs $p^0_ip^0_{i+1}$ and satisfies
$$I_0(p^0_1)=(-1/\sqrt3,0,0),\quad I_0(p^0_2)=(0,-1,0),\quad I_0(p^0_3)=(1/\sqrt3,0,0),\quad I_0(p^0_4)=(0,0,0).$$
Thus $I_0$ maps $\partial M_{\sqrt3}$ isometrically onto the boundary of the equilateral triangle with vertices $(-1/\sqrt3,0,0),(0,-1,0),(1/\sqrt3,0,0)$, of perimeter $2\sqrt3$; this boundary map is the boundary map of the *triangular Moebius band*, the piecewise-isometric (non-smooth) limiting configuration whose image is that triangle. Only the boundary values of $I_0$ enter anything below, so the choice of extension to the interior is irrelevant. For $f:M_{\sqrt3}\to\mathbb{R}^3$ set
$$\|I_0-f\|_\infty=\sup_{p\in\partial M_{\sqrt3}}\|I_0(p)-f(p)\|\qquad(\text{sup over the boundary only}).$$
Let $\phi:\partial M_{\sqrt3}\to\partial M_\lambda$ be the homeomorphism with $\phi(p^0_i)=p_i$ that is affine on each of the four arcs.

**Hypotheses.** Assume $0<\epsilon<1/4$ and $\lambda<\sqrt3+\epsilon$, and assume the following three facts:

(F1) For every segment $S\subset\mathbb{R}$ with $\ell(S)<3$ and every unit-speed $C^1$ map $J:S\to\mathbb{R}^3$, letting $J_*:S\to\mathbb{R}^3$ be the affine map agreeing with $J$ at the two endpoints of $S$: if $\sup_{x\in S}\|J(x)-J_*(x)\|\ge 3\sqrt\epsilon$, then $\ell(J(S))>\ell(J_*(S))+\epsilon$.

(F2) For each $i=1,2,3,4$: $\ell(E_i)<3$ and $\ell(I(E_i))<\|I(p_{i+1})-I(p_i)\|+\epsilon$.

(F3) There is an isometry $\psi:\mathbb{R}^3\to\mathbb{R}^3$ such that $\|\psi(I(p_i))-I_0(p^0_i)\|\le\sqrt{13\epsilon/2+\epsilon^2}$ for $i=1,2,3,4$.

**Question.** Split the boundary deviation as
$$\|I_0-\psi\circ I\circ\phi\|_\infty\ \le\ \|I_0-\psi\circ I_*\circ\phi\|_\infty+\|\psi\circ I_*\circ\phi-\psi\circ I\circ\phi\|_\infty,$$
and bound each of the two terms separately using (F1)–(F3) (for the first term, use that both maps are affine on each arc, so their difference attains its maximum at an endpoint). This yields an estimate $\|I_0-\psi\circ I\circ\phi\|_\infty<C\sqrt\epsilon$ holding for every $\epsilon\in(0,1/4)$ and every band as above. Determine the smallest explicit numerical constant $C$ obtained in this way.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
6
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
C=3+\frac{3\sqrt3}{2}=\frac32(2+\sqrt3)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s boxed final answer is \(3+\frac{3\sqrt3}{2}\), which is not equal to the authoritative ground-truth answer \(6\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

For each boundary arc \(E_i\), apply (F1) to the unit-speed curve \(I|_{E_i}\). If
\[
\sup_{E_i}\|I-I_*\|\ge 3\sqrt\epsilon,
\]
then (F1) gives
\[
\ell(I(E_i))>\ell(I_*(E_i))+\epsilon
=\|I(p_{i+1})-I(p_i)\|+\epsilon,
\]
contradicting (F2). Hence
\[
\|\psi\circ I_*\circ\phi-\psi\circ I\circ\phi\|_\infty
=\max_i\sup_{E_i}\|I_*-I\|<3\sqrt\epsilon.
\]

For the affine term, the difference between \(I_0\) and \(\psi\circ I_*\circ\phi\) is affine on each \(p_i^0p_{i+1}^0\), so its norm is maximized at an endpoint. Thus by (F3),
\[
\|I_0-\psi\circ I_*\circ\phi\|_\infty
\le \max_i\|I_0(p_i^0)-\psi(I(p_i))\|
\le \sqrt{\frac{13\epsilon}{2}+\epsilon^2}.
\]
Therefore
\[
\|I_0-\psi\circ I\circ\phi\|_\infty
<
\left(3+\sqrt{\frac{13}{2}+\epsilon}\right)\sqrt\epsilon.
\]
Since \(0<\epsilon<1/4\),
\[
\sqrt{\frac{13}{2}+\epsilon}
<
\sqrt{\frac{13}{2}+\frac14}
=
\sqrt{\frac{27}{4}}
=
\frac{3\sqrt3}{2}.
\]
The sharp uniform constant delivered by this separate-bound argument is the supremum as \(\epsilon\uparrow 1/4\), namely
\[
\boxed{C=3+\frac{3\sqrt3}{2}=\frac32(2+\sqrt3)}.
\]

</details>

---

<a id="problem-982"></a>
## Problem `982` (Error #268) — `math.MG` · `formula`

- **来源论文**：[The regular n-flake dust in $\mathbb{R}^2$ is not Minkowski measurable](https://arxiv.org/abs/2607.00690) (`2607.00690v1` · 分类 `math.MG` · 批次 `qa_v9x`)
- **原文定位**：`Lemma \ref{lemma:holefunction} (Section 4, "Main Result"), with value established in its proof via equations \eqref{eq:T''(g)} and \eqref{eq:S''(g)}`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `19.1 min (1146s)` · 轮数 `1` · Shell/Python/Sage 命令 `2` 次 · Output Tokens `61,548` · [下载完整沙盒轨迹 (`traces/problem_0982.jsonl.gz`)](../../traces/problem_0982.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer $n\geq 3$, a real number $\gg>0$ and an angle $\theta\in[0,\pi/n)$. Let $P_1,\dots,P_n\in\RR^2$ be the vertices of a regular $n$-gon with circumradius $\gg$ centred at its centroid $O$, and let $Q_1,\dots,Q_n$ be the vertices of the same $n$-gon rotated counter-clockwise by $\theta$ (so $Q_i$ is the rotation of $P_i$). For $p\in\RR^2$ and $\delta\in\RR$ write $B(p,\delta):=\{x\in\RR^2:\|x-p\|\leq\delta\}$, and for $\epsilon>\tfrac12\,\dist(Q_1,P_n)$ define
$$\mathbb{B}(\epsilon):=\mathbb{B}_{n,\gg,\theta}(\epsilon):=B(O,\gg)\setminus\bigcup_{i=1}^n\Big(B(P_i,\epsilon)\cup B(Q_i,\epsilon)\Big),\qquad H(\epsilon):=\lambda^2(\mathbb{B}(\epsilon)),$$
where $\lambda^2$ is planar Lebesgue measure (note $H(\epsilon)=0$ for $\epsilon\geq\gg$, and $H(\epsilon)>0$ for $\tfrac12\dist(Q_1,P_n)<\epsilon<\gg$). Determine, in closed form in terms of $n$ and $\theta$, the second left derivative of $H$ at $\epsilon=\gg$, i.e. $\lim_{\epsilon\uparrow\gg}H''(\epsilon)$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
2n\sin(\pi/n)\sec(\pi/n-\theta/2)\sec(\theta/2)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\lim_{\epsilon\uparrow\gg}H''(\epsilon)=
\begin{cases}
14\sqrt3, & (n,\theta)=(3,0),\\[2mm]
\dfrac{2n\sin(\pi/n)}
{\cos(\theta/2)\cos\!\left(\pi/n-\theta/2\right)}, & \text{otherwise.}
\end{cases}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model matches the reference except at the allowed case \(n=3,\theta=0\). There, the reference gives \(6\sqrt3\), while the model’s boxed answer gives \(14\sqrt3\). Thus the final answer is incorrect.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(R=\gg\). Since \(H_{R}(\epsilon)=R^{2}H_{1}(\epsilon/R)\), we have \(H_{R}''(\epsilon)=H_{1}''(\epsilon/R)\). So it suffices to take \(R=1\).

Set \(h=\pi/n\), and for \(x=rv\), \(v=(\cos\phi,\sin\phi)\), define
\[
M(\phi):=\max_j v\cdot c_j,
\]
where \(c_j\) are the unit circle centers \(P_i,Q_i\). For \(\epsilon=1-u\), put
\[
a:=u-\frac{u^2}{2}.
\]
Then \(x\in\mathbb B(1-u)\) iff
\[
rM(\phi)-\frac{r^2}{2}<a.
\]
For fixed \(M\), this gives
\[
r<r_-:=M-\sqrt{M^2-2a}
\quad\text{or}\quad
r>r_+:=M+\sqrt{M^2-2a}.
\]
The second interval meets \(r\le1\) iff \(M<\tfrac12+a\).

Also
\[
\min_\phi M(\phi)=\cos\!\left(h-\frac\theta2\right),
\]
with equality \(1/2\) only when \(n=3,\theta=0\).

If \(\mathcal A(a)\) is the above area and \(\mathcal A(a)=a^2\beta(a)\) with \(\beta\) \(C^2\) up to \(0\), then for \(F(u):=H(1-u)\),
\[
F(u)=\mathcal A\!\left(u-\frac{u^2}{2}\right)
=u^2\left(1-\frac u2\right)^2\beta\!\left(u-\frac{u^2}{2}\right),
\]
so \(\lim_{u\downarrow0}H''(1-u)=2\beta(0)\).

For all non-exceptional cases, \(\min M>1/2\), so the \(r>r_+\) interval is absent for small \(a\). Thus
\[
\beta(0)=\frac12\int_0^{2\pi}\frac{d\phi}{M(\phi)^2}.
\]
Using one \(2h\)-period, with intervals \([-\!h+\theta/2,\theta/2]\) and \([-\!\theta/2,h-\theta/2]\),
\[
\beta(0)
=n\left(\tan\frac\theta2+\tan\!\left(h-\frac\theta2\right)\right).
\]
Hence the limit is
\[
2\beta(0)=
2n\left(\tan\frac\theta2+\tan\!\left(\frac\pi n-\frac\theta2\right)\right)
=
\frac{2n\sin(\pi/n)}
{\cos(\theta/2)\cos(\pi/n-\theta/2)}.
\]

The exceptional case \(n=3,\theta=0\) has additional boundary pockets. The central part contributes \(\beta_c(0)=3\sqrt3\). For each of the three circumcircle tangency points, writing \(h=\pi/3\), \(t_a=\arccos(1/2+a)\), the outer contribution is
\[
\mathcal A_+(a)
=3\int_{t_a}^{h}\left[1-\left(\cos t+\sqrt{\cos^2t-2a}\right)^2\right]dt.
\]
With \(z=(\cos t-\tfrac12)/a\),
\[
\mathcal A_+(a)=a^2\beta_+(a),\qquad
\beta_+(0)=3\int_0^1 \frac{4(1-z)}{\sin h}\,dz=4\sqrt3.
\]
Thus \(\beta(0)=3\sqrt3+4\sqrt3=7\sqrt3\), and the derivative limit is \(2\beta(0)=14\sqrt3\).

\[
\boxed{
\lim_{\epsilon\uparrow\gg}H''(\epsilon)=
\begin{cases}
14\sqrt3, & (n,\theta)=(3,0),\\[2mm]
\dfrac{2n\sin(\pi/n)}
{\cos(\theta/2)\cos\!\left(\pi/n-\theta/2\right)}, & \text{otherwise.}
\end{cases}}
\]

</details>

---
