# `math.SG` — HY4 (`Hy-dev1016-R2`) 错误题目详单（12 / 27 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#30](#problem-150) | `150` | `geometry` | [`2307.01140`](https://arxiv.org/abs/2307.01140) | 是 (`True`) | `completed` · 85.3m · 4 cmds |
| [#38](#problem-185) | `185` | `geometry` | [`2509.23740`](https://arxiv.org/abs/2509.23740) | 否 (`False`) | `completed` · 34.8m · 0 cmds |
| [#67](#problem-296) | `296` | `geometry` | [`2608.20177`](https://arxiv.org/abs/2608.20177) | 否 (`False`) | `completed` · 50.1m · 0 cmds |
| [#78](#problem-327) | `327` | `geometry` | [`2301.00266`](https://arxiv.org/abs/2301.00266) | 是 (`True`) | `completed` · 14.4m · 0 cmds |
| [#124](#problem-507) | `507` | `geometry` | [`2608.04691`](https://arxiv.org/abs/2608.04691) | 是 (`True`) | `completed` · 60.8m · 1 cmds |
| [#142](#problem-554) | `554` | `geometry` | [`2402.16884`](https://arxiv.org/abs/2402.16884) | 是 (`True`) | `completed` · 15.1m · 0 cmds |
| [#163](#problem-623) | `623` | `geometry` | [`2305.09912`](https://arxiv.org/abs/2305.09912) | 否 (`False`) | `completed` · 6.7m · 0 cmds |
| [#180](#problem-691) | `691` | `unknown` | [`2509.12856`](https://arxiv.org/abs/2509.12856) | 否 (`False`) | `completed` · 19.9m · 0 cmds |
| [#208](#problem-802) | `802` | `geometry` | [`2606.31674`](https://arxiv.org/abs/2606.31674) | 否 (`False`) | `completed` · 41.5m · 0 cmds |
| [#233](#problem-876) | `876` | `geometry` | [`2603.14784`](https://arxiv.org/abs/2603.14784) | 否 (`False`) | `completed` · 47.4m · 25 cmds |
| [#245](#problem-911) | `911` | `geometry` | [`2606.20290`](https://arxiv.org/abs/2606.20290) | 否 (`False`) | `completed` · 17.2m · 0 cmds |
| [#269](#problem-983) | `983` | `unknown` | [`2502.03324`](https://arxiv.org/abs/2502.03324) | 否 (`False`) | `completed` · 41.0m · 0 cmds |

---

<a id="problem-150"></a>
## Problem `150` (Error #30) — `math.SG` · `exact_symbolic`

- **来源论文**：[Boundaries of open symplectic manifolds and the failure of packing stability](https://arxiv.org/abs/2307.01140) (`2307.01140v1` · 分类 `math.SG` · 批次 `qa_ma23`)
- **原文定位**：`The question targets the sharp quantitative obstruction behind the paper's counterexamples to the packing stability conjecture: Theorem thm:general (Section 5) states that if a relatively compact open subset Y of a symplectic manifold fully packs X_f with decay rate 1<p<2, then the inner Minkowski dimension of Y is at least 2+2/p; Theorem main3 is its corollary for symplectic boundaries. Sharpness comes from Proposition prop:minkowski together with Proposition prop:bound, realizing int(X_p) as a bounded domain of inner Minkowski dimension max(2+2/p,3). The derivation needs the subleading ECH asymptotics e_k(X_p) of order -k^{1/2p} (Proposition ekfordecay2) and the general lower bound e_k > -C k^{(2-q)/4} (Theorem bdrygrowth).`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_no_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `85.3 min (5119s)` · 轮数 `1` · Shell/Python/Sage 命令 `4` 次 · Output Tokens `217,888` · [下载完整沙盒轨迹 (`traces/problem_0150.jsonl.gz`)](../../traces/problem_0150.jsonl.gz)

### 完整题面 (Problem Statement)

Work in dimension four. For a symplectic 4-manifold $(M,\omega)$ put $\mathrm{vol}(M,\omega)=\tfrac12\int_M\omega\wedge\omega$. For a Riemannian metric $g$ on $M$ and a relatively compact open subset $U\subset M$ (i.e. $U$ is contained in a compact subset of $M$), let $V_d(U)$ be the $g$-volume of $\{x\in U:\mathrm{dist}_g(x,\partial U)<d\}$, and define the inner Minkowski dimension of $U$ by
$$\dim_{\mathrm{inner}}(U)=4-\liminf_{d\to 0}\frac{\ln V_d(U)}{\ln d},$$
a quantity independent of the choice of $g$.

Fix a real number $p$ with $1<p<2$ and let
$$U_p=\{(z,w)\in\mathbb{C}^2:\ \pi|w|^2<(1+\pi|z|^2)^{-p}\},$$
equipped with the standard symplectic form $\omega_0=dx\wedge dy+du\wedge dv$ (so $\mathrm{vol}(U_p,\omega_0)=1/(p-1)<\infty$).

Say that a nonempty relatively compact open subset $Y$ of a symplectic 4-manifold $(N,\omega)$ (possibly with infinitely many connected components) fully packs $U_p$ if
$$\sup\{\mathrm{vol}(Y,c\omega):\ c>0\ \text{and}\ (Y,c\omega)\ \text{admits a symplectic embedding into}\ (U_p,\omega_0)\}=\mathrm{vol}(U_p,\omega_0).$$

Let $D(p)$ be the largest real number such that every nonempty relatively compact open subset $Y$ of a symplectic 4-manifold that fully packs $U_p$ satisfies $\dim_{\mathrm{inner}}(Y)\ge D(p)$; this optimal bound is attained by some such $Y$. Determine $D(p)$ as an explicit expression in $p$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
2+\frac{2}{p}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
D(p)=4-\frac{2(p-1)}{p+1}
=\frac{2p+6}{p+1}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer, \(\frac{2p+6}{p+1}\), is not equivalent to the reference answer \(2+\frac{2}{p}\) for \(1<p<2\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Write \(x=\pi |z|^2\), \(y=\pi |w|^2\). The Euclidean tail of \(U_p\) satisfies
\[
\operatorname{vol}\bigl(U_p\setminus\{|z|<R\}\bigr)\asymp R^{-2(p-1)}.
\]

For a four-dimensional target whose tail is \(\asymp R^{-\alpha}\) with \(0<\alpha<2\), the sharp packing–Minkowski estimate is
\[
\inf_{\substack{Y\Subset(N,\omega)\\Y\text{ fully packs}}}\dim_{\mathrm{inner}}(Y)
=
4-\frac{2\alpha}{\alpha+4}.
\]
Here \(\alpha=2(p-1)<2\). Sharpness comes from cutting the angular variables into sectors. On consecutive \(x\)-intervals choose an integer
\[
m(x)\approx x(\log x)^\kappa,\qquad \kappa>1,
\]
and use, with \(A'=-1/m\),
\[
A(x)=\int_x^\infty\frac{ds}{m(s)},\qquad
B(x,y)=m(x)y,
\]
together with the reciprocal angular map, one sector at a time. This is symplectic and identifies the complement of the angular cuts with a relatively compact open subset of \(\mathbb C^2\). Since both cuts have measure zero, the resulting set has the same volume as \(U_p\), and hence fully packs it at \(c=1\).

For this packing set,
\[
V_d(Y)=d^{\,\frac{2(p-1)}{p+1}+o(1)}.
\]
Indeed, at \(x\), the \(w\)-plane is divided into \(m(x)\sim x\) sectors, so its relevant width is
\[
\frac{\sqrt{m(x)(1+x)^{-p}}}{m(x)}
\sim x^{-(p+1)/2}.
\]
Thus the part sent into the \(d\)-collar begins at \(x\sim d^{-2/(p+1)}\), whose volume is
\[
\int_{x\gtrsim d^{-2/(p+1)}}(1+x)^{-p}\,dx
= d^{\,\frac{2(p-1)}{p+1}+o(1)}.
\]
The estimates for the complementary collars give the same power, while the logarithmic factors disappear in the liminf.

Consequently,
\[
\boxed{\displaystyle
D(p)=4-\frac{2(p-1)}{p+1}
=\frac{2p+6}{p+1}}.
\]

</details>

---

<a id="problem-185"></a>
## Problem `185` (Error #38) — `math.SG` · `exact_scalar`

- **来源论文**：[Hyperbolic contact symplectic lifts](https://arxiv.org/abs/2509.23740) (`2509.23740v1` · 分类 `math.SG, math.CV, math.DG` · 批次 `qa_ma23`)
- **原文定位**：`The question targets the classification theorem of the final section (thm:classification3), announced as Thm:class-3 in the introduction: for a V-hyperbolic Reeb manifold of complex dimension 3 one has 2 <= dim_R Aut_V M <= 7, and every value 2,...,7 occurs. The proof uses the contact symplectic lift structure (lemma:Reeb.to.csl, Thm:Reeb-principal-bdle), the estimate dim_R Aut_V M <= 2 + dim_R Aut_{C-omega} S, Isaev's classification of hyperbolic surfaces and of proper high-dimensional actions, and cor:no.5 ruling out the bidisc. The value 7 is realized by the lift of the ball with form 2/(1-z)^3 dz wedge dw, sharpening the general bound 10.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_no_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `34.8 min (2087s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `95,848` · [下载完整沙盒轨迹 (`traces/problem_0185.jsonl.gz`)](../../traces/problem_0185.jsonl.gz)

### 完整题面 (Problem Statement)

Let $M$ be a connected complex manifold with $\dim_{\mathbb C} M = 3$. A holomorphic contact structure on $M$ is a rank-$2$ holomorphic subbundle $V\subset TM$ which is locally the kernel of a holomorphic $1$-form $\xi$ satisfying $\xi\wedge d\xi\neq 0$ everywhere. Write $\mathbb D=\{\zeta\in\mathbb C:|\zeta|<1\}$. A holomorphic map $\varphi:\mathbb D\to M$ is called a $V$-disc if $\varphi'(\zeta)\in V_{\varphi(\zeta)}$ for every $\zeta\in\mathbb D$. For $p\in M$ and $u\in V_p\setminus\{0\}$ define $\kappa_V(p;u)=\inf\,1/|\lambda|$, the infimum being over all $V$-discs $\varphi$ and all $\lambda\in\mathbb C\setminus\{0\}$ with $\varphi(0)=p$ and $\varphi'(0)=\lambda u$; set $\kappa_V(p;0)=0$. For $p,q\in M$ let $k_V(p,q)$ be the infimum of $\int_0^1\kappa_V(\gamma(t);\gamma'(t))\,dt$ over all piecewise smooth curves $\gamma:[0,1]\to M$ with $\gamma(0)=p$, $\gamma(1)=q$ and $\gamma'(t)\in V_{\gamma(t)}$ for almost every $t$. Assume that $M$ is $V$-hyperbolic, meaning $k_V(p,q)>0$ whenever $p\neq q$. Let $\mathrm{Aut}_V M$ denote the group of biholomorphisms $F:M\to M$ with $dF(V)=V$; in this setting it is a finite-dimensional real Lie group. Assume moreover that $M$ carries a holomorphic vector field $v$ such that $v(p)\notin V_p$ for every $p\in M$, the flow of $v$ preserves $V$, $v$ is $\mathbb C$-complete, and the resulting holomorphic $\mathbb C$-action on $M$ is free. Determine the maximum possible value of $\dim_{\mathbb R}\mathrm{Aut}_V M$ over all such data $(M,V,v)$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
7
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
6
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is 6, which does not match the authoritative ground-truth answer of 7.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The maximum is attained and is finite. I will use the standard quotient consequences of \(V\)-hyperbolicity for this transverse \(\mathbb C\)-action: the orbit space is a hyperbolic complex surface and \(V\)-automorphisms descend to it.

Let \(\eta\) be the global contact form determined by
\[
\ker\eta=V,\qquad \eta(v)=1.
\]
Since the flow of \(v\) preserves \(V\), \(\mathcal L_v\eta=0\), hence
\[
i_vd\eta=0.
\]
Thus, on the quotient surface \(N=M/\mathbb C\), there is a holomorphic symplectic form \(\omega\) such that
\[
d\eta=\pi^*\omega .
\]

For an automorphism \(F\in\operatorname{Aut}_VM\) descending to \(f:N\to N\), locally over \(N\),
\[
F(t,z)=(A(z)t+B(z),f(z)).
\]
The condition \(F^*\eta=\mu\eta\) compares the \(t\,dA\)-term and gives \(dA=0\). Hence \(A\in\mathbb C^*\), and
\[
f^*\omega=A\,\omega .
\]
If \(f=\mathrm{id}\), then \(A=1\) and \(B\) is constant, so the kernel is exactly the vertical \(\mathbb C\)-action. Therefore
\[
\dim_{\mathbb R}\operatorname{Aut}_VM
\le 2+\dim_{\mathbb R}G_\omega(N),
\]
where
\[
G_\omega(N)=\{f\in\operatorname{Aut}N:\ f^*\omega=c_f\omega,\ c_f\in\mathbb C^*\}.
\]

For a hyperbolic complex surface, the standard isotropy calculation gives
\[
\dim_{\mathbb R}G_\omega(N)\le 4.
\]
Indeed, if the isotropy at a point is trivial, the orbit has real dimension at most \(4\). If the isotropy \(K\neq0\), linearize \(K\) at the fixed point; writing
\[
\omega=\phi(z_1,z_2)\,dz_1\wedge dz_2,\qquad \phi(0)\neq0,
\]
one has \(\phi\circ k=\phi\) for \(k\in K\). The contact-symplectic condition for infinitesimal automorphisms,
\[
X(\log\phi)+\operatorname{div}X=\text{constant},
\]
forces the orbit directions to lie in the \(K\)-fixed subspace. Since \(K\subset U(2)\), this yields
\[
\dim G_\omega\le \dim K+\dim \operatorname{Fix}(K)\le4.
\]
Thus
\[
\dim_{\mathbb R}\operatorname{Aut}_VM\le 2+4=6.
\]

This bound is sharp. Take
\[
M=\mathbb C_t\times\mathbb B^2,\qquad
\eta=dt+x\,dy,\quad (x,y)\in\mathbb B^2,\qquad v=\partial_t .
\]
Then \(V=\ker\eta\), the \(\mathbb C\)-action is \(t\mapsto t+s\), and \(M\) is \(V\)-hyperbolic: \(V\)-discs project to discs in \(\mathbb B^2\), and conversely every disc in \(\mathbb B^2\) lifts horizontally. For two points with different \(\mathbb B^2\)-coordinates, the length is bounded below by \(k_{\mathbb B^2}\). For two points over the same base point, a loop \(\gamma\) satisfies
\[
\Delta t=-\int_\gamma x\,dy,
\]
and the cone filling in the ball gives
\[
|\Delta t|\le C\int_\gamma \kappa_{\mathbb B^2},
\]
so the distance is positive.

For this example, every automorphism preserves the \(\mathbb B^2\)-factor. It has the form
\[
F(t,z)=\bigl((\det A)t+b_A(z)+c,\ Az\bigr),
\]
where \(A\in U(2)\), \(c\in\mathbb C\), and \(b_A\) is chosen so that
\[
db_A=(\det A)\,x\,dy-A^*(x\,dy).
\]
Thus
\[
\dim_{\mathbb R}\operatorname{Aut}_VM=\dim_{\mathbb R}U(2)+\dim_{\mathbb R}\mathbb C=4+2=6.
\]

\[
\boxed{6}
\]

</details>

---

<a id="problem-296"></a>
## Problem `296` (Error #67) — `math.SG` · `exact_symbolic`

- **来源论文**：[Hofer-Zehnder capacity as a geodesic selector](https://arxiv.org/abs/2608.20177) (`2608.20177v1` · 分类 `math.SG` · 批次 `qa_ma23`)
- **原文定位**：`Targets Theorem A, proved in Sections 2-4: for an ellipsoid the Hofer--Zehnder capacity of the unit disk (co)tangent bundle equals min{length of a shortest Morse-index-3 closed geodesic, twice the systole}. The systole is the minor principal ellipse, of Morse index 1 (Section 2.1), so it equals L_1, while the index-3 geodesic is described in Lemma 2.6 and Appendix B. The lower bound is Proposition 1.5 via admissible billiard trajectories on the ellipsoid cut along the umbilical segment L; the upper bounds are Corollary 1.8 (neck-stretching) and Theorem 1.9 (pair-of-pants, 2 dias = 2 sys). Using index-graded minimal lengths L_k hides both the index and the factor.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `50.1 min (3004s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `147,849` · [下载完整沙盒轨迹 (`traces/problem_0296.jsonl.gz`)](../../traces/problem_0296.jsonl.gz)

### 完整题面 (Problem Statement)

Let $a>b>c>0$ and let
$$E=E(a,b,c)=\{(x,y,z)\in\mathbb{R}^3\ :\ x^2/a^2+y^2/b^2+z^2/c^2=1\}$$
carry the Riemannian metric $g$ induced by the Euclidean metric of $\mathbb{R}^3$. Use the metric isomorphism $TE\to T^*E$ to pull back the canonical symplectic form $d\lambda_{\mathrm{taut}}$ of $T^*E$ to $TE$, and let $D_1E=\{(p,v)\in TE:\ |v|_g\le 1\}$ be the closed unit disk bundle equipped with the resulting symplectic form $d\lambda$.

For a symplectic manifold $(M,\omega)$ with boundary, call $H\in C^\infty(M,\mathbb{R}_{\ge 0})$ admissible if $H$ vanishes on a nonempty open subset of $M$, equals its maximum outside a compact subset of the interior of $M$, and has no nonconstant periodic Hamiltonian orbit whose minimal period is $\le 1$. The Hofer--Zehnder capacity is
$$c_{HZ}(M,\omega)=\sup\{\max H-\min H\ :\ H\ \text{admissible}\}.$$

Regard every nonconstant closed geodesic $\gamma:\mathbb{R}/\mathbb{Z}\to E$, parametrized proportionally to arclength and including all iterates of prime closed geodesics, as a critical point of the energy functional $\mathcal{E}(\gamma)=\int_0^1|\dot\gamma(t)|_g^2\,dt$ on the free loop space $W^{1,2}(S^1,E)$. Let $\mathrm{ind}(\gamma)$ be its Morse index, i.e. the maximal dimension of a subspace on which the Hessian of $\mathcal{E}$ at $\gamma$ is negative definite, and let $\ell(\gamma)$ be its length. For each integer $k\ge 1$ set
$$L_k=\inf\{\ell(\gamma)\ :\ \mathrm{ind}(\gamma)=k\},$$
with $L_k=\infty$ if no closed geodesic of index $k$ exists.

Determine $c_{HZ}(D_1E,d\lambda)$: give one formula whose only ingredients are numerical constants and the quantities $L_1,L_2,L_3,\dots$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\min\{2L_{1},L_{3}\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
c_{HZ}(D_1E,d\lambda)
=\inf_{k\ge2}\frac{L_k}{\lfloor k/2\rfloor}
=\liminf_{k\to\infty}\frac{2L_k}{k}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer gives an infimum over k ≥ 2 and an asymptotic limit inferior, rather than the reference formula min{2L₁, L₃}. These are not mathematically equivalent expressions for the requested answer.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\widehat{\operatorname{ind}}(\gamma)=\lim_{m\to\infty}\operatorname{ind}(\gamma^m)/m\) denote the mean index. For a closed Riemannian two-sphere, the Hofer–Zehnder capacity of the absolute unit cotangent disk bundle satisfies
\[
c_{HZ}(D_1S^2,d\lambda)
=\inf_{\gamma\ \mathrm{prime}}\frac{2\ell(\gamma)}{\widehat{\operatorname{ind}}(\gamma)}.
\]
Since the ellipsoid has positive Gauss curvature, Bott’s iteration formula gives, for each prime \(\gamma\),
\[
\inf_m\frac{\ell(\gamma^m)}{\left\lfloor \operatorname{ind}(\gamma^m)/2\right\rfloor}
=\frac{2\ell(\gamma)}{\widehat{\operatorname{ind}}(\gamma)} ,
\]
with terms for which the denominator is \(0\) omitted. Translating this into the exact-index minima \(L_k\) yields
\[
\boxed{\displaystyle
c_{HZ}(D_1E,d\lambda)
=\inf_{k\ge2}\frac{L_k}{\lfloor k/2\rfloor}
=\liminf_{k\to\infty}\frac{2L_k}{k}}
\]
where \(L_k=\infty\) is interpreted in the usual extended sense.

</details>

---

<a id="problem-327"></a>
## Problem `327` (Error #78) — `math.SG` · `formula`

- **来源论文**：[Action-angle coordinates and KAM theory for singular symplectic manifolds](https://arxiv.org/abs/2301.00266) (`2301.00266v1` · 分类 `math.SG, math.DS` · 批次 `qa_v9x`)
- **原文定位**：`Theorem A (Action-angle coordinates for $b^m$-symplectic manifolds), Chapter 'An action-angle theorem for $b^m$-symplectic manifolds', section 'Action-angle coordinates on $b^m$-symplectic manifolds'`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `14.4 min (861s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `45,224` · [下载完整沙盒轨迹 (`traces/problem_0327.jsonl.gz`)](../../traces/problem_0327.jsonl.gz)

### 完整题面 (Problem Statement)

Fix integers $m\ge 2$ and $n\ge 1$. Let $M$ be a smooth $2n$-manifold, $Z\subset M$ an embedded hypersurface, and $x$ a defining function for $Z$ on a neighbourhood of $Z$ (so $Z=\{x=0\}$ and $dx\neq 0$ on $Z$); only the order-$m$ jet of $x$ along $Z$ is regarded as part of the data. All conventions are fixed as follows.

(a) The $b^m$-tangent bundle $^{b^m}TM$ is the vector bundle whose smooth sections are the vector fields $v$ with $v(x)$ vanishing to order $m$ along $Z$; in local coordinates $(x,x_2,\dots,x_{2n})$ near a point of $Z$ it is framed by $x^m\partial_x,\partial_{x_2},\dots,\partial_{x_{2n}}$, and its dual $^{b^m}T^*M$ by $dx/x^m,dx_2,\dots,dx_{2n}$. A $b^m$-$k$-form is a section of $\Lambda^k(^{b^m}T^*M)$, locally written $\alpha\wedge \frac{dx}{x^m}+\beta$ with $\alpha,\beta$ smooth de Rham forms, and its differential is $d\big(\alpha\wedge\frac{dx}{x^m}+\beta\big)=d\alpha\wedge\frac{dx}{x^m}+d\beta$. If $S\subset M$ is a submanifold transverse to $Z$ for which $x|_S$ is a defining function of $S\cap Z$, the pullback of a $b^m$-form to $S$ is the $b^m$-form on $(S,S\cap Z,x|_S)$ obtained by pulling back the smooth coefficients $\alpha,\beta$ in such a local expression.

(b) $\omega$ is $b^m$-symplectic: a closed $b^m$-$2$-form having maximal rank as an element of $\Lambda^2(^{b^m}T^*_pM)$ at every $p\in M$, including $p\in Z$. Let $\Pi$ denote the dual Poisson bivector (the inverse of $\omega$ as a nondegenerate pairing on $^{b^m}TM$).

(c) Hamiltonian vector fields are normalized by $\iota_{X_f}\omega=-df$, and $\{f,g\}:=\omega(X_f,X_g)$.

(d) The $b^m$-functions are the functions $f=a_0\log|x|+\sum_{j=1}^{m-1}a_j x^{-j}+h$ with $a_0\in\mathbb R$, $a_j$ smooth functions of $x$ alone, and $h$ smooth; for these $df$ is a well-defined $b^m$-$1$-form and $X_f$ is a smooth vector field.

(e) $F=(f_1,\dots,f_n)$ is a $b^m$-integrable system if the $f_i$ are $b^m$-functions, pairwise Poisson-commute, and $df_1\wedge\dots\wedge df_n\neq 0$ as a section of $\Lambda^n(^{b^m}T^*M)$ on a dense subset of $M$ and at every point of $Z$; points where this non-vanishing holds are called regular. Two such systems are equivalent if they are related by a $b^m$-symplectomorphism, i.e. a diffeomorphism preserving $\omega$, $Z$ and the order-$m$ jet of $x$.

(f) Modular period. Fix once and for all a tubular neighbourhood of the connected component $Z_0$ of $Z$ in question: an open set $V\supset Z_0$ together with a smooth submersion $\pi:V\to Z_0$ with $\pi|_{Z_0}=\mathrm{id}$, coming from a tubular neighbourhood embedding of the normal bundle of $Z_0$ in $M$ in which $x$ is the fibre coordinate (so $\pi^*$ of a form on $Z_0$ is annihilated by $\partial_x$). On a possibly smaller neighbourhood, a closed $b^m$-$2$-form admits a Laurent decomposition $\omega=\sum_{j=1}^{m}\frac{dx}{x^j}\wedge\pi^*\alpha_j+\beta$, with $\alpha_j$ closed smooth de Rham $1$-forms on $Z_0$ and $\beta$ a smooth de Rham $2$-form; the top coefficient $\alpha_m$ does not depend on the choices made. Put $\mathbb L=x^m\partial_x$ along $Z$ (a well-defined nowhere-vanishing section of $^{b^m}TM|_Z$, determined by the order-$m$ jet of $x$) and $\alpha_{\mathrm{res}}:=(\iota_{\mathbb L}\omega)|_{Z_0}=\alpha_m$; this is a nowhere-vanishing closed smooth $1$-form on $Z_0$. Assume $Z_0$ is compact and that its foliation by symplectic leaves of $\Pi|_{Z_0}$ is a fibration over $S^1$ with connected fibres, annihilated by $\alpha_{\mathrm{res}}$. The modular period of $Z_0$ is $c:=\int_\gamma\alpha_{\mathrm{res}}>0$, where $\gamma$ is any loop in $Z_0$ projecting with degree $+1$ to the base circle oriented by $\alpha_{\mathrm{res}}$.

Let $F=(f_1,\dots,f_n)$ be a $b^m$-integrable system on $(M^{2n},x,Z,\omega)$ with $f_1=a_0\log|x|+\sum_{j=1}^{m-1}a_j x^{-j}$ (no smooth part, $a_0\in\mathbb R$, $a_j$ smooth functions of $x$) and $f_2,\dots,f_n$ smooth, subject to the normalization that the coefficient of $x^{-m}$ in $df_1$ equals $1$, i.e. $(m-1)a_{m-1}=-1$ (arranged by a constant rescaling of the system). Let $p\in Z_0$ be a regular point whose integral manifold for the distribution spanned by $X_{f_1},\dots,X_{f_n}$ is compact, and let $\mathcal F_p\cong\mathbb T^n\subset Z_0$ be this Liouville torus; let $c>0$ be the modular period of $Z_0$ as in (f).

Assume given a neighbourhood $\mathcal U$ of $\mathcal F_p$ and coordinates $(\theta_1,\dots,\theta_n,\sigma_1,\dots,\sigma_n):\mathcal U\to\mathbb T^n\times B^n$, where $\mathbb T^n=\mathbb R^n/\mathbb Z^n$ (each $\theta_i$ of period $1$), $B^n\subset\mathbb R^n$ is a ball around $0$, $\mathcal F_p=\mathbb T^n\times\{0\}$, the leaves of the distribution are the tori $\mathbb T^n\times\{\sigma\}$, and $\sigma_1=x$. Assume also given an equivalent integrable system $F'=(f_1',\dots,f_n')$ with $f_1'=a_0'\log|x|+\sum_{j=1}^{m-1}a_j' x^{-j}$, all $a_0',\dots,a_{m-1}'\in\mathbb R$ constants obeying the same normalization $(m-1)a_{m-1}'=-1$, and $f_2',\dots,f_n'$ smooth, such that each $\sigma_i$ depends only on $F'$.

The coordinates are normalized by all of the following conditions, which are assumed to hold on all of $\mathcal U$:

(i) the $\mathbb T^n$-action by translations in $\theta$ acts by $b^m$-symplectomorphisms (so $\omega|_{\mathcal U}$ is invariant under it), and its fundamental vector fields for the standard basis of $\mathbb R^n/\mathbb Z^n$ are $\partial/\partial\theta_1,\dots,\partial/\partial\theta_n$;

(ii) $\partial/\partial\theta_1=c\,X_{f_1'}$ identically on $\mathcal U$, where $X_{f_1'}$ is the Hamiltonian vector field of $f_1'$ with the convention (c) (in particular this holds along $Z_0$, consistently with (f));

(iii) $\iota_{\partial/\partial\theta_i}\omega=-d\sigma_i$ for $i=2,\dots,n$;

(iv) the local section $\Sigma:=\{\theta_1=\dots=\theta_n=0\}\subset\mathcal U$, an $n$-dimensional submanifold transverse to $Z$ on which $\sigma_1=x$ is a defining function of $\Sigma\cap Z$, is isotropic: the pullback of $\omega$ to $\Sigma$, understood as a $b^m$-$2$-form on $(\Sigma,\Sigma\cap Z,x|_\Sigma)$ as in (a), vanishes identically.

These conditions determine $\omega|_{\mathcal U}$ uniquely. Determine $\omega|_{\mathcal U}$ explicitly in terms of $c$, the constants $a_0',\dots,a_{m-1}'$ and the coordinates $(\theta,\sigma)$. (Empty sums are $0$ when $n=1$.)

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
$\omega|_{\mathcal U}=\left(\sum_{j=1}^{m}\big(-(j-1)a_{j-1}'\big)\frac{c}{\sigma_1^{j}}\,d\sigma_1\wedge d\theta_1\right)+\sum_{i=2}^{n}d\sigma_i\wedge d\theta_i$
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{aligned}
\omega|_{\mathcal U}
&=c\,df_1'\wedge d\theta_1+\sum_{i=2}^n d\sigma_i\wedge d\theta_i\\
&=c\left(a_0'\sigma_1^{m-1}-\sum_{j=1}^{m-1}j a_j'\sigma_1^{m-j-1}\right)
\frac{d\sigma_1}{\sigma_1^m}\wedge d\theta_1
+\sum_{i=2}^n d\sigma_i\wedge d\theta_i .
\end{aligned}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer includes the term \(c a_0'\,\frac{d\sigma_1}{\sigma_1}\wedge d\theta_1\). The reference has no such term, since its \(j=1\) coefficient is \(0\). As \(a_0'\) is not assumed to vanish, the answers are not equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\eta=\dfrac{d\sigma_1}{\sigma_1^m}\). Then
\[
df_1'=Q(\sigma_1)\eta,\qquad
Q(s)=a_0's^{m-1}-\sum_{j=1}^{m-1}j a_j's^{m-j-1},
\]
and the normalization gives \(Q(0)=1\).

Using the intrinsic frame \(\eta,d\theta_1,\dots,d\theta_n,d\sigma_2,\dots,d\sigma_n\), translation-invariance makes all coefficient functions independent of \(\theta\). The contraction assumptions force:
\[
\iota_{\partial_{\theta_1}}\omega=-c\,df_1',\qquad
\iota_{\partial_{\theta_i}}\omega=-d\sigma_i\quad(i\ge2),
\]
so the only possible \((\eta,d\theta_1)\)-coefficient is \(cQ(\sigma_1)\), and the only possible \((d\theta_i,d\sigma_i)\)-coefficients for \(i\ge2\) are those of \(d\sigma_i\wedge d\theta_i\). The section condition \(\Sigma\) isotropic, together with \(\theta\)-invariance, kills all remaining \(\eta\wedge d\sigma_r\) and \(d\sigma_r\wedge d\sigma_s\) terms. Hence
\[
\boxed{
\begin{aligned}
\omega|_{\mathcal U}
&=c\,df_1'\wedge d\theta_1+\sum_{i=2}^n d\sigma_i\wedge d\theta_i\\
&=c\left(a_0'\sigma_1^{m-1}-\sum_{j=1}^{m-1}j a_j'\sigma_1^{m-j-1}\right)
\frac{d\sigma_1}{\sigma_1^m}\wedge d\theta_1
+\sum_{i=2}^n d\sigma_i\wedge d\theta_i .
\end{aligned}}
\]
Equivalently, using \(-(m-1)a_{m-1}'=1\), the bracket is
\[
1+a_0'\sigma_1^{m-1}-\sum_{j=1}^{m-2}j a_j'\sigma_1^{m-j-1}.
\]
For \(n=1\), the final sum is omitted.

</details>

---

<a id="problem-507"></a>
## Problem `507` (Error #124) — `math.SG` · `formula`

- **来源论文**：[Resonances and string point invertibility for compact rank one symmetric spaces](https://arxiv.org/abs/2608.04691) (`2608.04691v1` · 分类 `math.SG, math.AT` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{thm: dense} (Density theorem), stated as Theorem C in the introduction`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `60.8 min (3647s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `155,970` · [下载完整沙盒轨迹 (`traces/problem_0507.jsonl.gz`)](../../traces/problem_0507.jsonl.gz)

### 完整题面 (Problem Statement)

Let $M$ be one of the compact rank one symmetric spaces $\mathbb{C}P^d$ ($d\ge 2$), $\mathbb{H}P^d$ ($d\ge 1$), or $\mathbb{O}P^2$ (in which case set $d=2$), and set $i=2,4,8$ respectively, so that $n=\dim M=id$. Assume $d+1$ is prime and let $\mathbb{K}$ be a coefficient field of characteristic $d+1$. Let $V\subset T^*M$ be a fiberwise starshaped domain, and let $\eta$ be the local system on $\Lambda T^*M$ obtained by transgressing $w_2(M)$. Under these hypotheses the resonance theorem holds: there are constants $\alpha,C>0$ (the global mean frequency $\alpha$ and $C$) such that $|\deg(X)-\alpha\,\mathrm{Cr}(X)|\le C$ for every nonzero homogeneous $X\in SH_*(V;\eta)\cong H_*(\Lambda M;\mathbb{K})$, where $\mathrm{Cr}$ is the filtered critical level. For a closed Reeb orbit $\gamma$ on $\partial V$ let $\ell(\gamma)$ be its action, $i(\gamma)$ its Bott–Long index, $\hat{i}(\gamma)=\lim_{k\to\infty} i(\gamma^k)/k$ its average index, and $\alpha(\gamma)=\hat{i}(\gamma)/\ell(\gamma)$ its mean frequency. For $\varepsilon>0$ let $\mathcal{S}_\varepsilon$ be the set of geometrically distinct simple closed Reeb orbits $\gamma$ with $\alpha(\gamma)\in(\alpha-\varepsilon,\alpha+\varepsilon)$. What is the lower bound, expressed in terms of $n$ and $i$, that is proved for $\sum_{\gamma\in\mathcal{S}_\varepsilon} 1/\hat{i}(\gamma)$, valid for every $\varepsilon>0$?

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\sum_{\gamma\in\mathcal{S}_\varepsilon} \frac{1}{\hat{i}(\gamma)} \geq \frac{1}{n+i-2}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle \sum_{\gamma\in\mathcal S_\varepsilon}\frac1{\hat i(\gamma)}
\ge \frac{n+i}{i(n+i-2)}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed bound is \(\frac{n+i}{i(n+i-2)}=\frac{d+1}{n+i-2}\), whereas the reference bound is \(\frac{1}{n+i-2}\). The extra factor \(d+1\) makes the final answer inequivalent to the reference.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

At characteristic \(p=d+1\), the loop homology has Poincaré series
\[
P_{H_*(\Lambda M)}(t)=
\frac{(1+t^{i-1})(1+t^i+\cdots+t^{id})}{1-t^{\,id+i-2}}.
\]
Thus its asymptotic Betti-number density is
\[
\frac{2(d+1)}{n+i-2}.
\]
The filtered resonance argument gives one half of this density: each iterate of a closed Reeb orbit contributes at most two local Floer generators, shifted by one degree. Consequently,
\[
\sum_{\gamma\in\mathcal S_\varepsilon}\frac1{\hat i(\gamma)}
\ge \frac{d+1}{n+i-2}.
\]
Using \(d=n/i\), the required bound is
\[
\boxed{\displaystyle \sum_{\gamma\in\mathcal S_\varepsilon}\frac1{\hat i(\gamma)}
\ge \frac{n+i}{i(n+i-2)}}.
\]

</details>

---

<a id="problem-554"></a>
## Problem `554` (Error #142) — `math.SG` · `finite_set`

- **来源论文**：[Submanifolds with corners in Delzant polytopes associated to affine subspaces](https://arxiv.org/abs/2402.16884) (`2402.16884v1` · 分类 `math.SG, math.DG` · 批次 `qa_v9x`)
- **原文定位**：`Section 4 (\label{subsec: classification of submanifolds in delzant}), final determination of $\mathcal{V}=\mathcal{V}_{\lambda}\cap\mathcal{V}_{\mu}\cap\mathcal{V}_{\sigma}$ for $\mathbb{C}P^{2}$ (using Definition \ref{def: trivial local model}, Example \ref{eg: standard local model n=2, k=1} and Proposition \ref{prop: local models to global})`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `15.1 min (908s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `46,170` · [下载完整沙盒轨迹 (`traces/problem_0554.jsonl.gz`)](../../traces/problem_0554.jsonl.gz)

### 完整题面 (Problem Statement)

Let $\Delta\subset\mathbb{R}^{2}$ be the triangle with vertices $(0,0),(2,0),(0,2)$ (a Delzant polytope of $X=\mathbb{C}P^{2}$). For a primitive vector $p\in\mathbb{Z}^{2}$ put $V=\mathbb{R}p\subset\mathbb{R}^{2}$ and let $q\in\mathbb{Z}^{2}$ be a primitive vector orthogonal to $p$. For each vertex $\lambda$ of $\Delta$ let $v^{\lambda}_{1},v^{\lambda}_{2}$ be the primitive edge-direction vectors from $\lambda$, ordered so that $Q^{\lambda}=[v^{\lambda}_{1}\ v^{\lambda}_{2}]$ has determinant $1$, and let $u^{\lambda}_{1},u^{\lambda}_{2}$ be the primitive inward normal vectors of the two facets containing $\lambda$, labelled so that $\langle u^{\lambda}_{i},v^{\lambda}_{j}\rangle=\delta_{ij}$. Put $L^{\lambda}_{i}(\xi)=\langle u^{\lambda}_{i},\xi\rangle-\langle u^{\lambda}_{i},\lambda\rangle$, $\Delta_{\lambda}=\{\xi\mid L^{\lambda}_{1}(\xi)\ge 0,\ L^{\lambda}_{2}(\xi)\ge 0\}$, and $q^{\lambda}=Q^{\lambda}q$. Define on $\Delta_{\lambda}$
$$g^{\lambda}(\xi)=\prod_{i:\,\langle u^{\lambda}_{i},q^{\lambda}\rangle\ge 0}\bigl(eL^{\lambda}_{i}(\xi)\bigr)^{\langle u^{\lambda}_{i},q^{\lambda}\rangle}-\prod_{i:\,\langle u^{\lambda}_{i},q^{\lambda}\rangle\le 0}\bigl(eL^{\lambda}_{i}(\xi)\bigr)^{-\langle u^{\lambda}_{i},q^{\lambda}\rangle}$$
(empty products equal $1$; here $e$ is the base of the natural logarithm). The associated set $\overline{D(V)}\subset\Delta$ (the moment-map image of the compactified subtorus $\overline{C(V)}$) is a $1$-dimensional submanifold with boundary and corners of $\Delta$ exactly when, for every vertex $\lambda$, the gradient of $g^{\lambda}$ is nonzero at every point of $\{\xi\in\Delta_{\lambda}\mid g^{\lambda}(\xi)=0\}$. Determine all primitive $p$ for which this holds, listing each direction once by the representative whose first nonzero coordinate is positive.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left\{\binom{1}{0},\ \binom{0}{1},\ \binom{1}{1},\ \binom{1}{-1},\ \binom{2}{1},\ \binom{1}{2}\right\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\{(1,0),(0,1)\}
\;\cup\;
\{(m,-n):m,n\in\mathbb Z_{>0},\ \gcd(m,n)=1\}
\;\cup\;
\{(1,n):n\in\mathbb Z_{>0}\}
\;\cup\;
\{(n,1):n\in\mathbb Z_{>0}\}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer is an infinite set, whereas the reference contains exactly six directions. It includes additional directions such as (1,3) and (2,-1), so it does not match the ground-truth answer.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Using the displayed definition \(q^\lambda=Q^\lambda q\) literally, let \(U^\lambda=[u^\lambda_1\ u^\lambda_2]\). Since \((U^\lambda)^TQ^\lambda=I\), the exponent vector at every vertex is
\[
\bigl(\langle u^\lambda_1,q^\lambda\rangle,\langle u^\lambda_2,q^\lambda\rangle\bigr)=q.
\]
So the same local test applies at all three vertices.

Write \(q=(a,b)\). In local cone coordinates \(x=L_1\ge0,\ y=L_2\ge0\),
\[
g=(ex)^{a_+}(ey)^{b_+}-(ex)^{(-a)_+}(ey)^{(-b)_+}.
\]
If \(ab\ge0\), every zero is smooth. If \(ab<0\), say \(a=A>0,\ b=-B<0\), then
\[
g=e^A x^A-e^B y^B.
\]
Away from \((0,0)\), the gradient is nonzero; at \((0,0)\), it is nonzero iff \(A=1\) or \(B=1\). Hence the criterion is
\[
ab\ge0\quad\text{or}\quad \bigl(ab<0\text{ and }\min(|a|,|b|)=1\bigr).
\]

For \(p=(r,s)\), choose \(q=(-s,r)\). Then this becomes
\[
rs\le0\quad\text{or}\quad \bigl(rs>0\text{ and }\min(|r|,|s|)=1\bigr).
\]
With the requested choice of representative, the answer is
\[
\boxed{
\{(1,0),(0,1)\}
\;\cup\;
\{(m,-n):m,n\in\mathbb Z_{>0},\ \gcd(m,n)=1\}
\;\cup\;
\{(1,n):n\in\mathbb Z_{>0}\}
\;\cup\;
\{(n,1):n\in\mathbb Z_{>0}\}
}.
\]

</details>

---

<a id="problem-623"></a>
## Problem `623` (Error #163) — `math.SG` · `formula`

- **来源论文**：[On knot types of clean Lagrangian intersections in $T^*\mathbb{R}^3$](https://arxiv.org/abs/2305.09912) (`2305.09912v1` · 分类 `math.SG, math.GT` · 批次 `hard42_new`)
- **原文定位**：`Section 4 (\section{sec-knot}), Corollary \ref{cor-aug}(2) and its proof, via Proposition \ref{prop-kcDGA-map} and the spin-change isomorphism (\ref{spin-change})`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `6.7 min (402s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `20,835` · [下载完整沙盒轨迹 (`traces/problem_0623.jsonl.gz`)](../../traces/problem_0623.jsonl.gz)

### 完整题面 (Problem Statement)

Work in $T^*\R^3$ with the zero section identified with $\R^3$. For an oriented knot $K\subset\R^3$ let $L_K$ be its conormal Lagrangian and $\Lambda_K\subset U^*\R^3$ its unit conormal Legendrian torus. Let $l\colon K\to\Lambda_K$ be a zero-framed longitude (linking number $0$ with $K$) and $m\colon S^1\to\Lambda_K$ a meridian of this framing, so $\{[l],[m]\}$ is a basis of $H_1(\Lambda_K)$; write $\lambda=e^{[l]}$, $\mu=e^{[m]}$ and $R=\Z[\lambda^{\pm},\mu^{\pm}]$. Let $(\mathcal{A}^{\mathrm{fk}}_*(K),\partial_K)$ be Ng's $0$-framed knot DGA over $R$ (with $\lambda^{\pm},\mu^{\pm}$ central); it is stable tame isomorphic to the Chekanov–Eliashberg DGA of $\Lambda_K$ over $\Z[H_1(\Lambda_K)]$ computed with a specific spin structure $\mathfrak{s}_K$.

Let $K_0,K$ be oriented knots and $\varphi\in\mathrm{Ham}_c(T^*\R^3)$ be such that $\R^3$ and $\varphi(L_{K_0})$ intersect cleanly along $K$. Equip $\varphi(L_{K_0})$ with the trivial spin structure transported from $L_{K_0}$ by $\varphi$. The complement $\varphi(L_{K_0})\setminus K$ is an exact Lagrangian cobordism with positive end $\Lambda_{K_0}$ and negative end $\Lambda_K$, via embeddings $i'_+\colon\Lambda_{K_0}\to\varphi(L_{K_0})\setminus K$ and $i'_-\colon\Lambda_K\to\varphi(L_{K_0})\setminus K$. Put $l_0=i'_+\circ l$ and $m_0=i'_-\circ m$; these form a basis of $H_1(\varphi(L_{K_0})\setminus K)\cong\Z^2$. Write $\lambda_0=e^{[l_0]}$, $\mu_0=e^{[m_0]}$, $R_0=\Z[\lambda_0^{\pm},\mu_0^{\pm}]$, and let $R_+=R_-=\Z[\lambda^{\pm},\mu^{\pm}]$ be the coefficient rings of the positive and negative ends. The induced maps on first homology are $(i'_+)_*[l]=[l_0]$, $(i'_+)_*[m]=a[m_0]$, $(i'_-)_*[l]=a[l_0]+b[m_0]$, $(i'_-)_*[m]=[m_0]$, where $a\neq 0$ and $b$ are integers. The spin structures induced on $\Lambda_{K_0}$ and $\Lambda_K$ as boundaries of the cobordism are $\mathfrak{s}'_{K_0}$ and $\mathfrak{s}'_K$, and the difference classes $d(\mathfrak{s}_{K_0},\mathfrak{s}'_{K_0})$, $d(\mathfrak{s}_K,\mathfrak{s}'_K)\in H^1(\,\cdot\,;\Z/2)$ each evaluate to $0$ on $[l]$ and to $1$ on $[m]$; changing the spin structure from $\mathfrak{s}$ to $\mathfrak{s}'$ modifies the Chekanov–Eliashberg DGA by the graded ring isomorphism fixing all Reeb chord generators and sending $e^A\mapsto(-1)^{\langle d(\mathfrak{s},\mathfrak{s}'),A\rangle}e^A$ on the group ring.

With these conventions the cobordism induces a DGA map $\Phi\colon\mathcal{A}^{\mathrm{fk}}_*(K_0)\to\mathcal{A}^{\mathrm{fk}}_*(K)\otimes_{R_-}R_0$, where the target is a DGA over $R_+$ through ring maps $I_+\colon R_+\to R_0$ and $I_-\colon R_-\to R_0$ built from $(i'_\pm)_*$ and the spin-structure comparison above. For a field $\boldsymbol{k}$ let $\mathrm{aug}(K;\boldsymbol{k})$ be the set of ring maps $\epsilon\colon\mathcal{A}^{\mathrm{fk}}_0(K)\to\boldsymbol{k}$ with $\epsilon(1)=1$ and $\epsilon\circ\partial_K(a)=0$ for all $a\in\mathcal{A}^{\mathrm{fk}}_1(K)$, and let $V_{\mathrm{aug}}(K)=\{(\epsilon(\lambda),\epsilon(\mu))\mid\epsilon\in\mathrm{aug}(K;\C)\}\subset(\C^*)^2$.

Determine exactly which points $(x',y')=(\epsilon'(\lambda),\epsilon'(\mu))$ this construction produces in $V_{\mathrm{aug}}(K_0)$ from points $(x,y)\in V_{\mathrm{aug}}(K)$: give the subset of $(\C^*)^2$ guaranteed to lie in $V_{\mathrm{aug}}(K_0)$ as an explicit condition on $(x',y')$ in terms of $a$, $b$ and $(x,y)\in V_{\mathrm{aug}}(K)$, with every sign and exponent made explicit (do not just assert existence of some algebraic correspondence).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\{(x',y')\in(\C^*)^2 \mid \exists\,(x,y)\in V_{\mathrm{aug}}(K)\ \text{with}\ (x')^a=-x(-y)^{-b}\ \text{and}\ y'=-(-y)^a\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
V_{\mathrm{aug}}(K_0)\ \supseteq\
\bigcup_{(x,y)\in V_{\mathrm{aug}}(K)}
\left\{(x',y')\in(\C^*)^2:
\ (x')^a(-y)^b=x,\qquad y'=-(-y)^a
\right\}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer gives \((x')^a=x(-y)^{-b}\), while the reference requires \((x')^a=-x(-y)^{-b}\). This missing minus sign makes the answers inequivalent. The condition on \(y'\) matches.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The spin comparison is applied to the end classes before inclusion, so
\[
I_+(\lambda)=\lambda_0,\quad I_+(\mu)=-\mu_0^a,\qquad
I_-(\lambda)=\lambda_0^a\mu_0^b,\quad I_-(\mu)=-\mu_0.
\]

Let \(\rho:R_0\to\C\) write \(u=\rho(\lambda_0)\), \(v=\rho(\mu_0)\). Extension of \(\epsilon\) to the tensor product requires
\[
x=u^av^b,\qquad y=-v.
\]
The induced augmentation on \(K_0\) then has
\[
x'=u,\qquad y'=-v^a.
\]
Conversely, every solution \(u\) of \(u^a(-y)^b=x\) gives such an extension; there are \(|a|\) choices since \(a\neq0\). Therefore the construction produces exactly
\[
\boxed{
V_{\mathrm{aug}}(K_0)\ \supseteq\
\bigcup_{(x,y)\in V_{\mathrm{aug}}(K)}
\left\{(x',y')\in(\C^*)^2:
\ (x')^a(-y)^b=x,\qquad y'=-(-y)^a
\right\}.
}
\]
Equivalently, \(y'=(-1)^{a+1}y^a\) and \((x')^a=x(-y)^{-b}=(-1)^bxy^{-b}\); for \(a<0\), the first equation is understood as a Laurent-power equation. The displayed union is precisely the set of pullback points, while \(V_{\mathrm{aug}}(K_0)\) may contain additional points.

</details>

---

<a id="problem-691"></a>
## Problem `691` (Error #180) — `math.SG` · `tuple`

- **来源论文**：[Spectral selectors on strongly orderable contact manifolds and applications](https://arxiv.org/abs/2509.12856) (`2509.12856v1` · 分类 `math.SG, math.DG` · 批次 `hard42_new`)
- **原文定位**：`Corollaries \ref{cor:2} and \ref{cor:3} (geodesics of the discriminant and oscillation norms), proved in Sections 5.2--5.3 via Lemma \ref{lem:discriminant}, Lemma \ref{cor:disc}, Lemma \ref{cor:osc} and equations \eqref{eq:longueur discriminante}, \eqref{eq:norm disc}, \eqref{eq:longueur osc}, \eqref{eq:norm osc}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `19.9 min (1196s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `62,065` · [下载完整沙盒轨迹 (`traces/problem_0691.jsonl.gz`)](../../traces/problem_0691.jsonl.gz)

### 完整题面 (Problem Statement)

Let $(M,\xi)$ be a closed strongly orderable contact manifold (strong orderability means: for $\Delta=\{(x,x,0)\}\subset G(M)=M\times M\times\mathbb{R}$ endowed with $\beta_\alpha=\mathrm{pr}_2^*\alpha-e^{\theta}\mathrm{pr}_1^*\alpha$, the universal cover of the space of Legendrians isotopic to $\Delta$, with its natural relation $\preceq$, is a partial order), and let $\alpha$ be a contact form supporting $\xi$ whose Reeb flow $(\varphi_\alpha^t)_{t\in\mathbb{R}}$ is $T$-periodic for some $T>0$ and all of whose Reeb orbits have minimal period exactly $T$.

Conventions. $\widetilde{\mathrm{Cont}}_0(M,\xi)$ is the group of contact isotopies $(\varphi_t)_{t\in[0,1]}$ with $\varphi_0=\mathrm{id}$, modulo homotopy rel endpoints, with timewise composition, and $\Pi([(
\varphi_t)])=\varphi_1$. For $\tilde\varphi$ in this group put $\mathrm{spec}^\alpha(\tilde\varphi)=\{t\in\mathbb{R}\ :\ \exists x\in M,\ \Pi(\tilde\varphi)(x)=\varphi_\alpha^t(x),\ (\Pi(\tilde\varphi)^*\alpha)_x=\alpha_x\}$ and $\tilde\varphi_\alpha^s=[(\varphi_\alpha^{ts})_{t\in[0,1]}]$. Write $\tilde\varphi\preceq\tilde\psi$ if $\tilde\psi\tilde\varphi^{-1}$ is represented by a non-negative isotopy ($\alpha(\tfrac{d}{dt}\varphi_t)\ge 0$); $\preceq$ is bi-invariant, transitive and reflexive. A contact isotopy $(\varphi_t)_{t\in[a,b]}$ is embedded if $0\notin\mathrm{spec}^\alpha(\varphi_t\circ\varphi_s^{-1})$ for all $s\ne t$ in $[a,b]$, monotone if $\alpha(\tfrac{d}{dt}\varphi_t)\ne 0$, and positive if $\alpha(\tfrac{d}{dt}\varphi_t)>0$. The discriminant length $\mathcal{L}_{\mathrm{disc}}$ of $(\varphi_t)_{t\in[0,1]}$ is the least number $k$ of pieces of a subdivision $0=t_0<\dots<t_k=1$ such that every $(\varphi_t)_{t\in[t_{i-1},t_i]}$ is embedded (and $0$ for the constant isotopy); $\nu_{\mathrm{disc}}(\tilde\varphi)=\inf\{\mathcal{L}_{\mathrm{disc}}((\varphi_t))\ :\ [(
\varphi_t)]=\tilde\varphi\}$. $\nu^+_{\mathrm{osc}}(\tilde\varphi)$ is the least $k$ such that $\tilde\varphi=[(\varphi^1_t\circ\dots\circ\varphi^N_t)]$ for some $N$ embedded monotone isotopies starting at $\mathrm{id}$, exactly $k$ of which are positive; $\nu_{\mathrm{osc}}(\tilde\varphi)=\nu^+_{\mathrm{osc}}(\tilde\varphi)+\nu^+_{\mathrm{osc}}(\tilde\varphi^{-1})$. $\mathcal{L}^+_{\mathrm{osc}}$ of $(\varphi_t)_{t\in[0,1]}$ is the least $k$ such that for some subdivision $0=t_0<\dots<t_N=1$ each $(\varphi_t)_{t\in(t_{i-1},t_i)}$ is embedded and monotone and exactly $k$ of them are positive; $\mathcal{L}_{\mathrm{osc}}((\varphi_t))=\mathcal{L}^+_{\mathrm{osc}}((\varphi_t))+\mathcal{L}^+_{\mathrm{osc}}((\varphi_{1-t}))$.

Assume given continuous maps $C^\alpha_-\le C^\alpha_+:\widetilde{\mathrm{Cont}}_0(M,\xi)\to\mathbb{R}$ satisfying, for all $\tilde\varphi,\tilde\psi$ and all $s\in\mathbb{R}$: (i) $C^\alpha_\pm(\tilde\varphi)\in\mathrm{spec}^\alpha(\tilde\varphi)$; (ii) $C^\alpha_\pm(\widetilde{\mathrm{id}})=0$ and $C^\alpha_\pm(\tilde\varphi^s_\alpha\cdot\tilde\varphi)=s+C^\alpha_\pm(\tilde\varphi)$; (iii) $\tilde\varphi\preceq\tilde\psi$ implies $C^\alpha_\pm(\tilde\varphi)\le C^\alpha_\pm(\tilde\psi)$; (iv) $C^\alpha_+(\tilde\varphi\cdot\tilde\psi)\le C^\alpha_+(\tilde\varphi)+\lceil C^\alpha_+(\tilde\psi)\rceil_T$ and $C^\alpha_-(\tilde\varphi\cdot\tilde\psi)\ge C^\alpha_-(\tilde\varphi)+\lfloor C^\alpha_-(\tilde\psi)\rfloor_T$, where $\lceil x\rceil_T=T\lceil x/T\rceil$ and $\lfloor x\rfloor_T=T\lfloor x/T\rfloor$.

For every real $s>0$, compute exactly, in terms of $s$ and $T$, the four quantities $\nu_{\mathrm{disc}}(\tilde\varphi_\alpha^s)$, $\mathcal{L}_{\mathrm{disc}}((\varphi_\alpha^{ts})_{t\in[0,1]})$, $\nu_{\mathrm{osc}}(\tilde\varphi_\alpha^s)$, $\mathcal{L}_{\mathrm{osc}}((\varphi_\alpha^{ts})_{t\in[0,1]})$, and report them as a $4$-tuple in this order. The expressions must be valid for all $s>0$, in particular when $s/T$ is a positive integer.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\left\lfloor \frac{s}{T}\right\rfloor+1,\ \left\lfloor \frac{s}{T}\right\rfloor+1,\ \left\lfloor \frac{s}{T}\right\rfloor+1,\ \left\lfloor \frac{s}{T}\right\rfloor+1\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\left(
\left\lfloor\frac{s}{T}\right\rfloor+1,\ 
\left\lfloor\frac{s}{T}\right\rfloor+1,\ 
\left\lfloor\frac{s}{T}\right\rfloor+1,\ 
\left\lceil\frac{s}{T}\right\rceil
\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The fourth component differs from the reference when s/T is a positive integer: the model gives ⌈s/T⌉ = s/T, while the reference gives ⌊s/T⌋ + 1 = s/T + 1. The first three components match, but the tuple is not correct for all s > 0.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(x=s/T\) and \(K=\lfloor x\rfloor+1\).

For a subinterval of the Reeb path \(t\mapsto\varphi_\alpha^{ts}\), write its parameter length as \(\Delta\). Since all Reeb orbits have minimal period \(T\),
\[
\operatorname{spec}^\alpha(\varphi_\alpha^{a})=a+T\mathbb Z,
\]
so \(0\in\operatorname{spec}^\alpha(\varphi_\alpha^{s(u-v)})\) iff \(s(u-v)\in T\mathbb Z\).

Thus:
- a closed subinterval is embedded iff \(s\Delta<T\), giving
  \[
  \mathcal L_{\mathrm{disc}}((\varphi_\alpha^{ts}))=K;
  \]
- an open subinterval is embedded iff \(s\Delta\le T\), giving
  \[
  \mathcal L^+_{\mathrm{osc}}((\varphi_\alpha^{ts}))=\lceil x\rceil,\qquad
  \mathcal L^+_{\mathrm{osc}}((\varphi_\alpha^{s(1-t)}))=0,
  \]
  hence \(\mathcal L_{\mathrm{osc}}=\lceil x\rceil\).

Also \(C_\pm(\tilde\varphi_\alpha^s)=s\) by assumption. Periodicity implies \(mT\in\operatorname{spec}^\alpha(\tilde\phi)\iff 0\in\operatorname{spec}^\alpha(\tilde\phi)\). Hence an embedded isotopy starting at \(\mathrm{id}\) has \(C_+\in(-T,T)\); if it is positive then \(C_+\in(0,T)\), and if negative then \(C_+\in(-T,0)\).

For any ordered product \(\tilde\phi=\tilde h_1\cdots\tilde h_N\) of such embedded pieces,
\[
C_+(\tilde\phi)\le C_+(\tilde h_1)+\sum_{i=2}^N\lceil C_+(\tilde h_i)\rceil_T<NT.
\]
Applying this to a discriminant subdivision gives \(s<C_+(\tilde\varphi_\alpha^s)=s<NT\), so \(N>x\); therefore \(\nu_{\mathrm{disc}}=K\). Applying it to a monotone decomposition with \(p\) positive factors gives \(s<pT\), so \(\nu^+_{\mathrm{osc}}(\tilde\varphi_\alpha^s)\ge K\). Equality is achieved by \(K\) positive Reeb factors of time \(s/K<T\). Finally, \(\tilde\varphi_\alpha^{-s}\) is represented by \(K\) negative Reeb factors, so \(\nu^+_{\mathrm{osc}}(\tilde\varphi_\alpha^{-s})=0\), and \(\nu_{\mathrm{osc}}=K\).

Therefore
\[
\boxed{\left(
\left\lfloor\frac{s}{T}\right\rfloor+1,\ 
\left\lfloor\frac{s}{T}\right\rfloor+1,\ 
\left\lfloor\frac{s}{T}\right\rfloor+1,\ 
\left\lceil\frac{s}{T}\right\rceil
\right)}.
\]

</details>

---

<a id="problem-802"></a>
## Problem `802` (Error #208) — `math.SG` · `formula`

- **来源论文**：[Rabinowitz Floer homology for Legendrian submanifolds in prequantization bundles](https://arxiv.org/abs/2606.31674) (`2606.31674v1` · 分类 `math.SG` · 批次 `qa_v9x`)
- **原文定位**：`Proposition prop:QH_flag (Section 1.2; proved in Section 6.1.3 as Proposition prop:algebra_iso_for_complex_proj_space)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_no_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `41.5 min (2489s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `123,379` · [下载完整沙盒轨迹 (`traces/problem_0802.jsonl.gz`)](../../traces/problem_0802.jsonl.gz)

### 完整题面 (Problem Statement)

Let $k\geq 2$ and let $F=F_{1,2}(\mathbb{C}^{k+1})=\{([z],[w])\in\mathbb{CP}^k\times\mathbb{CP}^k \mid \langle z,w\rangle=0\}$ be the two-step flag manifold equipped with $\omega_F=(\omega_{\mathrm{FS}}\oplus-\omega_{\mathrm{FS}})|_F$ ($\langle\cdot,\cdot\rangle$ the Hermitian inner product). Let $L_{\mathbb{CP}^k}=\{([z],[w])\in F\mid z_0=w_0=1,\ z_i=-w_i \text{ for } 1\leq i\leq k\}$, a monotone Lagrangian sphere of dimension $2k-1$ with minimal Maslov number $2k$ (it is the projection of a unit cotangent fibre of $\mathbb{CP}^k$ under the prequantization bundle $S\mathbb{CP}^k\to F$). Let $b\in H^2(F;\mathbb{Z}_2)$ satisfy $b\in\{0,[\omega_F]_{\mathbb{Z}_2}\}$ if $k$ is odd and $b\notin\{0,[\omega_F]_{\mathbb{Z}_2}\}$ if $k$ is even, and let $\sigma$ be the unique relative $\mathrm{Spin}$-structure on $L_{\mathbb{CP}^k}$ with background class $b$. Determine the Lagrangian quantum homology ring $\mathrm{QH}_*(L_{\mathbb{CP}^k}^{\sigma})[2k-1]$ (degree shift $\mathrm{QH}_{*+2k-1}$, so that the product has degree $0$) with $\mathbb{Z}$-coefficients: give a ring presentation and the degrees of its generators.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\mathbb{Z}[x,y,y^{-1}]/(x^2),\quad \deg x=1,\ \deg y=2k
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\;
\mathrm{QH}_*\bigl(L_{\mathbb{CP}^k}^{\sigma}\bigr)[2k-1]
\;\cong\;
\mathbb Z[\alpha]/(\alpha^2),
\qquad
|\alpha|=1\in \mathbb Z/2k\mathbb Z
\quad(\text{equivalently }|\alpha|=-(2k-1)).
\;
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer omits the invertible Laurent generator and gives only a cyclic grading, so it does not match the reference ring. The later unboxed Laurent presentation is equivalent to the reference, but it is not the designated boxed guess.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(n=2k-1\), so \(N_L=n+1=2k\). With the prescribed relative spin structure, the minimal Maslov disks cancel over \(\mathbb Z\), so \(L_{\mathbb{CP}^k}^{\sigma}\) is \(\mathbb Z\)-wide.

Here is the key disk count. Write \(x,y\in H^2(F;\mathbb Z)\) for the two factor classes in the \(CP^k\times \overline{CP^k}\) convention, so \([\omega_F]=x+y\). A \(J_F\)-holomorphic disk is determined by a polynomial \(Z(\zeta)\) in the first factor, with second factor obtained by Schwarz reflection; if \(\deg Z=d\), its Maslov index is
\[
\mu=c_1(TF)(\text{double})=k(x+y)\cdot d(x+y)=2kd .
\]
Thus the Maslov-\(2k\) disks are exactly the \(d=1\) disks. Through two fixed boundary points there are precisely two of them: the two sides of the unique projective line through those points.

For antipodal marked points, representatives are
\[
u_+(\zeta)=\bigl([1:\zeta:0\ldots],[\bar\zeta:-1:0\ldots]\bigr),\qquad
u_-(\zeta)=\bigl([\zeta:1:0\ldots],[1:-\bar\zeta:0\ldots]\bigr).
\]
Their orientation signs satisfy
\[
\frac{\epsilon(u_-)}{\epsilon(u_+)}
=
(-1)^k\,(-1)^{\langle b,A_+\rangle+\langle b,A_-\rangle}.
\]
The relative evaluations are
\[
\langle x,A_+\rangle=0,\quad \langle x,A_-\rangle=1,\quad
\langle y,A_+\rangle=1,\quad \langle y,A_-\rangle=0,
\]
and \(\langle x+y,A_\pm\rangle=1\). Hence the imposed condition on \(b\) gives in both parities
\[
\epsilon(u_-)=-\epsilon(u_+),
\]
so the only possible pearl differential \(d([{\rm pt}])=m[L]\) has \(m=0\). No higher differential or quantum product correction is possible for degree reasons. Therefore the shifted quantum homology is the shifted ordinary homology of \(S^{2k-1}\).

\[
\boxed{\;
\mathrm{QH}_*\bigl(L_{\mathbb{CP}^k}^{\sigma}\bigr)[2k-1]
\;\cong\;
\mathbb Z[\alpha]/(\alpha^2),
\qquad
|\alpha|=1\in \mathbb Z/2k\mathbb Z
\quad(\text{equivalently }|\alpha|=-(2k-1)).
\;}
\]

If one uses the absolute \(\mathbb Z\)-graded Laurent-Novikov convention, this reads
\[
\mathbb Z[T,T^{-1},\alpha]/(\alpha^2),\qquad |T|=-2k,\quad |\alpha|=-(2k-1).
\]

</details>

---

<a id="problem-876"></a>
## Problem `876` (Error #233) — `math.SG` · `formula`

- **来源论文**：[Lagrangian Floer theory on Woodward's multiplicity-free $U(2)$-manifolds](https://arxiv.org/abs/2603.14784) (`2603.14784v1` · 分类 `math.SG` · 批次 `qa_v9x`)
- **原文定位**：`Proposition \ref{Proposition Probe-nondisplaceable set}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `47.4 min (2846s)` · 轮数 `1` · Shell/Python/Sage 命令 `25` 次 · Output Tokens `117,902` · [下载完整沙盒轨迹 (`traces/problem_0876.jsonl.gz`)](../../traces/problem_0876.jsonl.gz)

### 完整题面 (Problem Statement)

Let $\lambda_1>\lambda_2>\lambda_3$ be real numbers, $n>2$ an integer, and $r$ with $\lambda_2<r<\lambda_1$ and $\frac{\lambda_2-\lambda_3}{r-\lambda_2}<\frac{1}{n+1}$. Let $M$ be Woodward's multiplicity-free $U(2)$-manifold, i.e. the symplectic cut at level $r+n\lambda_3$ of the moment map $\mu=u_1+nu_2$ on the $U(3)$-coadjoint orbit of $\mathrm{diag}(\lambda_1,\lambda_2,\lambda_3)$, where $u_1,u_2$ are the largest and smallest eigenvalues of the upper-left $2\times2$ principal minor and $u_3$ is the $(1,1)$-entry. The induced Gelfand–Cetlin map $\Phi=(u_1,u_2,u_3):M\to\Delta\subset\mathbb{R}^3$ has image $\Delta$ cut out by $u_1-\lambda_2\ge0$, $\lambda_2-u_2\ge0$, $u_2-\lambda_3\ge0$, $u_1-u_3\ge0$, $u_3-u_2\ge0$, $-u_1-nu_2+r+n\lambda_3\ge0$, and $\Delta\setminus\{(\lambda_2,\lambda_2,\lambda_2)\}$ is a smooth toric moment polytope for the Gelfand–Cetlin $T^3$-action, so McDuff's probe method applies. Besides the single interior point $u_0$ carrying the non-displaceable fiber found via critical points of the potential, the probe argument leaves exactly one one-parameter family of interior Gelfand–Cetlin fibers whose displaceability is not detected. Give this family explicitly as a parametrized segment in the coordinates $(u_1,u_2,u_3)$, including the exact range of the parameter.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left\{\left(\frac{3\lambda_2-\lambda_3}{2}-t,\ \frac{\lambda_2+\lambda_3}{2}+t,\ \lambda_2\right)\ :\ 0\le t\le \frac{\lambda_2-\lambda_3}{2}\right\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\;
\left\{\,
\left(\lambda_2+t,\ \lambda_2-t,\ \lambda_2\right)
:\ 0<t\le \frac{\lambda_2-\lambda_3}{2}
\,\right\}.
\;
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The parametrizations describe the same segment except for one endpoint. The reference includes \((\lambda_2,\lambda_2,\lambda_2)\), while the model excludes it by requiring \(t>0\). Thus the parameter ranges are not equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Set \(a=\lambda_2-\lambda_3>0\). Translating and normalizing,
\[
x=u_1-\lambda_2,\qquad y=\lambda_2-u_2,\qquad z=\lambda_2-u_3.
\]
The undetected locus is \(x=y\), \(z=0\). For \(x=y=t\le a/2\), every admissible normalized probe either has its starting point outside the relative interior of a facet or has the fiber at its midpoint; hence no strict probe criterion applies. For \(t>a/2\), the vertical probe from \(y=a\) displaces it. Thus the exceptional segment is

\[
\boxed{\;
\left\{\,
\left(\lambda_2+t,\ \lambda_2-t,\ \lambda_2\right)
:\ 0<t\le \frac{\lambda_2-\lambda_3}{2}
\,\right\}.
\;}

</details>

---

<a id="problem-911"></a>
## Problem `911` (Error #245) — `math.SG` · `tuple`

- **来源论文**：[Fourier-Helgason transform as infinite geodesic time limit in geometric quantization](https://arxiv.org/abs/2606.20290) (`2606.20290v1` · 分类 `math.SG, math-ph, math.MP` · 批次 `hard42_new`)
- **原文定位**：`Appendix A ("Volume forms and normalizing constants"): Remark rem:c0 and the final remark computing $c_1$, via Remark rem:cN ($c_{\bar N}$) and Remark rem:c_G ($c_G=c_{\bar N}c_Mc_Ac_N$); these are the constants of Lemma \ref{newlemma23} and Lemma \ref{lemmadb}, which enter Proposition \ref{PP1} and Theorem \ref{ThQG}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_no_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `17.2 min (1033s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `56,197` · [下载完整沙盒轨迹 (`traces/problem_0911.jsonl.gz`)](../../traces/problem_0911.jsonl.gz)

### 完整题面 (Problem Statement)

Let $G$ be a connected noncompact semisimple Lie group with finite center, $\sigma$ a Cartan involution, $\mathfrak g=\mathfrak k\oplus\mathfrak s$ the Cartan decomposition, $\mathfrak a\subset\mathfrak s$ maximal abelian, $K\subset G$ the (connected) analytic subgroup with Lie algebra $\mathfrak k$, $X=G/K$, $r=\dim\mathfrak a=\mathrm{rank}(X)$. Let $\Sigma$ be the restricted roots of $(\mathfrak g,\mathfrak a)$, $\Sigma^+$ a positive system, $\mathfrak g_\alpha$ the root spaces, $\mathfrak n=\sum_{\alpha\in\Sigma^+}\mathfrak g_\alpha$, $\bar{\mathfrak n}=\sigma(\mathfrak n)$, $N=\exp\mathfrak n$, $\bar N=\exp\bar{\mathfrak n}$, $A=\exp\mathfrak a$, $\mathfrak m=\mathfrak z_{\mathfrak k}(\mathfrak a)$, $M=Z_K(A)$, $B=G/MAN\cong K/M$, and $\rho=\frac12\sum_{\alpha\in\Sigma^+}m_\alpha\alpha$ with $m_\alpha=\dim\mathfrak g_\alpha$. Write $N_{\mathrm{tot}}:=\dim\mathfrak n=\sum_{\alpha\in\Sigma^+}m_\alpha=\dim(K/M)$ (positive roots counted with multiplicities).

Let $\kappa$ be the Killing form and $B_\sigma(v,w)=-\kappa(v,\sigma w)$ the associated Euclidean inner product on $\mathfrak g$; use it to define left-invariant Riemannian metrics and Riemannian volume forms $d\mathrm{vol}$ on $G$ and its closed subgroups, and the Riemannian metrics/volumes of $X=G/K$ (via $T_{eK}X\cong\mathfrak s$) and of $B=K/M$ (via $T_{eM}(K/M)\cong\mathfrak m^{\perp_{B_\sigma}}\cap\mathfrak k$). Denote by $\mathrm{vol}(K),\mathrm{vol}(M),\mathrm{vol}(K/M)$ the total Riemannian volumes for these metrics.

Choose root vectors $E_\alpha$ (one for each positive root counted with multiplicity) spanning $\mathfrak n$, put $E_{-\alpha}=\sigma(E_\alpha)$, and choose bases $\{A_j\}_{j=1}^r$ of $\mathfrak a$ and $\{M_i\}_{i=1}^{\dim\mathfrak m}$ of $\mathfrak m$ so that $\{E_\alpha,E_{-\alpha},A_j,M_i\}$ is a $B_\sigma$-orthonormal basis of $\mathfrak g$ (the Bruhat decomposition $\mathfrak g=\bar{\mathfrak n}\oplus\mathfrak m\oplus\mathfrak a\oplus\mathfrak n$ is $B_\sigma$-orthogonal). Let $\Theta$ be the left-invariant Maurer–Cartan $\mathfrak g$-valued form on $G$, expanded as
$$\Theta=\sum_{\alpha\in\Sigma^+}(\eta_\alpha E_\alpha+\eta_{-\alpha}E_{-\alpha})+\sum_{j=1}^r\eta^A_jA_j+\sum_i\eta^M_iM_i
=\sum_{\alpha\in\Sigma^+}\eta^K_\alpha E^K_\alpha+\sum_i\eta^M_iM_i+\sum_{\alpha\in\Sigma^+}\eta^{\mathfrak s}_\alpha E^{\mathfrak s}_\alpha+\sum_{j=1}^r\eta^A_jA_j,$$
where $E^K_\alpha=E_\alpha+E_{-\alpha}$, $E^{\mathfrak s}_\alpha=E_\alpha-E_{-\alpha}$, and all coefficient forms are left-invariant $1$-forms on $G$ dual at $e$ to the corresponding basis vectors.

Normalize measures exactly as follows: $dk$ and $dm$ are the probability Haar measures on $K$ and $M$; $db$ on $B$ is determined by $\int_Kf\,dk=\int_B(\int_Mf(km)\,dm)\,db$; $da=(2\pi)^{-r/2}d\mathrm{vol}_{\mathfrak a}$ on $A$; $d\bar n$ on $\bar N$ is normalized by $\int_{K/M}F\,db=\int_{\bar N}F(k_1(\bar n)M)\,e^{-2\rho(H(\bar n))}\,d\bar n$ for $F\in C(B)$, where $g=k_1(g)e^{H(g)}n_1(g)$ is the Iwasawa decomposition $G=KAN$; $dg$ is determined by $\int_Gf\,dg=\int_{\bar N\times M\times A\times N}f(\bar nman)e^{2\rho(\log a)}\,d\bar n\,dm\,da\,dn$ (with $dn$ the image of $d\bar n$ under $\sigma$); and $dx$ on $X$ by $\int_Gf\,dg=\int_X(\int_Kf(gk)\,dk)\,dx$. Write $A(x,b)=-H(g^{-1}k)$ for $x=gK$, $b=kM$ (so $A(gK,k_1(g)M)=H(g)$), and let $p_X:G\to X$, $p_B:G\to B$ be the canonical projections, $dx$ and $db$ also denoting the corresponding invariant top-degree forms.

Define the constants $c_0>0$ and $c_1>0$ by the identities of differential forms on $G$
$$p_X^*\,dx=c_0\bigwedge_{\alpha\in\Sigma^+}\eta^{\mathfrak s}_\alpha\wedge\bigwedge_{j=1}^r\eta^A_j,\qquad
p_B^*\,db=c_1\,e^{-2\rho(A(x,b))}\bigwedge_{\alpha\in\Sigma^+}\eta_{-\alpha},$$
with the wedge orderings fixed so that both constants are positive.

Compute the pair $(c_0,c_1)$ explicitly in terms of $r$, $N_{\mathrm{tot}}$ and $\mathrm{vol}(K/M)$ only.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(c_0,c_1)=\left( (2\pi)^{-r/2}\,2^{\frac{3}{2}N_{\mathrm{tot}}}\,\mathrm{vol}(K/M)^{-1},\ 2^{-\frac{1}{2}N_{\mathrm{tot}}}\right),\quad N_{\mathrm{tot}}=\dim\mathfrak n=\dim(K/M)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\left(c_0,c_1\right)=
\left(
\frac{2^{(3N_{\mathrm{tot}}-r)/2}}{\pi^{r/2}\,\mathrm{vol}(K/M)},
\frac{2^{N_{\mathrm{tot}}/2}}{\mathrm{vol}(K/M)}
\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The final expression for \(c_0\) matches the reference, but \(c_1=2^{N_{\mathrm{tot}}/2}/\mathrm{vol}(K/M)\) does not match the reference value \(2^{-N_{\mathrm{tot}}/2}\). Thus the ordered pair is incorrect.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(N=N_{\mathrm{tot}}\) and \(V=\mathrm{vol}(K/M)\). Write \(\omega_\bullet\) for Riemannian volume forms. Since \(dk,dm\) are probability measures and \(K\to K/M\) is a Riemannian submersion,
\[
db=\frac{1}{V}\omega_B,\qquad dm=\frac{1}{\mathrm{vol}(M)}\omega_M,\qquad \mathrm{vol}(K)=V\,\mathrm{vol}(M).
\]

At the identity,
\[
E_{-\alpha}=E^K_\alpha-E_\alpha,\qquad E^K_\alpha\in\mathfrak k,\ E_\alpha\in\mathfrak n,
\]
so \(Dp_B(E_{-\alpha})=E^K_\alpha\). Since \(\|E_{-\alpha}\|=1\) while \(\|E^K_\alpha\|=\sqrt2\),
\[
(p_B^*\omega_B)_e=2^{N/2}\bigwedge_{\alpha>0}\eta_{-\alpha}\big|_e,
\]
and hence
\[
c_1=\frac{2^{N/2}}{V}.
\]

Restricting the identity for \(p_B^*db\) to \(\bar N\), comparing with the normalization of \(d\bar n\), and using \(A(\bar nK,k_1(\bar n)M)=H(\bar n)\), gives
\[
d\bar n=c_1\bigwedge_{\alpha>0}\eta_{-\alpha}\big|_{\bar N},\qquad
dn=c_1\bigwedge_{\alpha>0}\eta_\alpha\big|_N .
\]
For the Bruhat coordinates \(\Phi(\bar n,m,a,n)=\bar nman\), comparison at the identity gives
\[
dg=\frac{c_1^2}{\mathrm{vol}(M)}(2\pi)^{-r/2}\omega_G.
\]
Thus, from the quotient definition of \(dx\),
\[
dx=\frac{c_1^2\,\mathrm{vol}(K)}{\mathrm{vol}(M)}(2\pi)^{-r/2}\omega_X
=Vc_1^2(2\pi)^{-r/2}\omega_X
=\frac{2^N}{V}(2\pi)^{-r/2}\omega_X.
\]

Finally, since \(\|E^{\mathfrak s}_\alpha\|=\sqrt2\) and \(\|A_j\|=1\),
\[
p_X^*\omega_X=2^{N/2}\bigwedge_{\alpha>0}\eta^{\mathfrak s}_\alpha\wedge\bigwedge_{j=1}^r\eta^A_j.
\]
Therefore
\[
c_0=\frac{2^N}{V}(2\pi)^{-r/2}\,2^{N/2}
=\frac{2^{(3N-r)/2}}{\pi^{r/2}V}.
\]

\[
\boxed{\left(c_0,c_1\right)=
\left(
\frac{2^{(3N_{\mathrm{tot}}-r)/2}}{\pi^{r/2}\,\mathrm{vol}(K/M)},
\frac{2^{N_{\mathrm{tot}}/2}}{\mathrm{vol}(K/M)}
\right)}
\]

</details>

---

<a id="problem-983"></a>
## Problem `983` (Error #269) — `math.SG` · `formula`

- **来源论文**：[Lagrangian split tori in $S^2 \times S^2$ and billiards](https://arxiv.org/abs/2502.03324) (`2502.03324v1` · 分类 `math.SG, math.DS` · 批次 `hard42_new`)
- **原文定位**：`Section 5 (Lagrangian packing): Proposition \ref{prop:toricpacking} (prop:toricpacking), rational case (eq:bthird), via Corollary \ref{cor:lowerbound} ($b(x,y)=\#_{TP}(L)$) and the classification Theorem \ref{thm:main2}(3); proof of prop:toricpacking`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_no_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `41.0 min (2461s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `114,809` · [下载完整沙盒轨迹 (`traces/problem_0983.jsonl.gz`)](../../traces/problem_0983.jsonl.gz)

### 完整题面 (Problem Statement)

Let $\alpha>0$ and let $X_{\alpha}=(S^2\times S^2,\omega_{\alpha})$ with $\omega_{\alpha}=2(\alpha+1)\omega_{S^2}\oplus 2\alpha\,\omega_{S^2}$, where $\omega_{S^2}$ is an area form with $\int_{S^2}\omega_{S^2}=1$. In $S^2(a)=(S^2,a\,\omega_{S^2})$, for $h\in(-a/2,a/2)$ let $S^1_h$ denote the circle of constant height such that the annulus bounded by the equator and $S^1_h$ has signed symplectic area $h$. For $(x,y)$ in the interior of $\square_{\alpha}:=[-1-\alpha,1+\alpha]\times[-\alpha,\alpha]$, the split torus is $T(x,y)=S^1_x\times S^1_y\subset X_{\alpha}$. Write $T(x,y)\cong T(x',y')$ if some $\phi\in\operatorname{Ham}(X_{\alpha})$ maps one onto the other.

Define $N(x,y)$ to be the maximal number of pairwise disjoint split tori $L_1,\dots,L_N\subset X_{\alpha}$ with $L_i\cong T(x,y)$ for every $i$. (Distinct split tori are disjoint, so equivalently $N(x,y)=\#\{(x',y')\in\operatorname{Int}\square_{\alpha}\ :\ T(x',y')\cong T(x,y)\}$.)

Assume $y\in\mathbb{Q}$, written $y=\frac{p}{q}$ with $p\in\mathbb{Z}_{\geqslant 1}$, $q\in\mathbb{Z}_{\geqslant 1}$ coprime, and assume $0<y<\alpha$ and $|x|<1+y$. Compute $N(x,y)$ exactly: give a closed-form piecewise expression in $p$ and $q$, stating precisely the arithmetic conditions on $x$ that separate the cases. The expression must be valid for every such $(x,y)$ and every $\alpha>y$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
N(x,y)=\begin{cases}4p+2q-4, & qx\in\mathbb{Z}\ \text{and}\ qx\equiv p+q \pmod 2,\\[2pt] 4p+2q, & qx\in\mathbb{Z}\ \text{and}\ qx\not\equiv p+q \pmod 2,\\[2pt] 8p+4q, & qx\notin\mathbb{Z}.\end{cases}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
N(x,y)=
\begin{cases}
4(p+q),&
qx\notin\mathbb Z,\\[1mm]
2(p+q),&
qx\in\mathbb Z\ \text{and}\ qx\not\equiv p+q\pmod2,\\[1mm]
2(p+q-1),&
qx\in\mathbb Z\ \text{and}\ qx\equiv p+q\pmod2.
\end{cases}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed piecewise formula does not match the reference. For nonintegral qx it gives 4p+4q instead of 8p+4q; for integral qx of opposite parity it gives 2p+2q instead of 4p+2q; and for matching parity it gives 2p+2q−2 instead of 4p+2q−4. Thus it is not correct for all allowed inputs.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(y=p/q\) be in lowest terms. The rational-chamber classification of split tori gives
\[
T(x,y)\cong T(x',y')
\iff
\begin{cases}
y'=\pm y,\\[1mm]
|x'|<1+|y'|,\\[1mm]
x'=\pm x+\dfrac{2k}{q}\quad\text{for some }k\in\mathbb Z.
\end{cases}
\]
The strict inequality on \(x'\) is essential: points with \(|x'|=1+|y'|\) lie in \(\operatorname{Int}\square_\alpha\), but are not Hamiltonian equivalent to an interior point of the chamber. Thus \(\alpha>y\) introduces no further cutoff.

Put
\[
m=p+q,\qquad z=qx\in(-m,m).
\]
For one choice of sign of \(x'\), the possible values correspond to
\[
z'\equiv z\pmod 2,\qquad |z'|<m.
\]
There are \(m-1\) such integers if \(z\equiv m\pmod2\), and \(m\) otherwise. The two signs of \(x'\) give distinct progressions unless \(z\in\mathbb Z\), and the sign of \(y'\) always doubles the count. Equivalently, since \(p+q\equiv p-q\pmod2\), the final answer is
\[
\boxed{
N(x,y)=
\begin{cases}
4(p+q),&
qx\notin\mathbb Z,\\[1mm]
2(p+q),&
qx\in\mathbb Z\ \text{and}\ qx\not\equiv p+q\pmod2,\\[1mm]
2(p+q-1),&
qx\in\mathbb Z\ \text{and}\ qx\equiv p+q\pmod2.
\end{cases}}
\]
In the last case the arithmetic progression reaches the chamber boundary \(x'=\pm(1+y)\), so one potential translate is lost; this accounts for the extra distinction among integral \(qx\).

</details>

---
