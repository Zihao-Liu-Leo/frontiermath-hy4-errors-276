# `math.PR` — HY4 (`Hy-dev1016-R2`) 错误题目详单（6 / 23 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#69](#problem-298) | `298` | `analysis` | [`2510.05850`](https://arxiv.org/abs/2510.05850) | 否 (`False`) | `completed` · 48.6m · 3 cmds |
| [#93](#problem-383) | `383` | `analysis` | [`2605.03151`](https://arxiv.org/abs/2605.03151) | 是 (`True`) | `completed` · 25.8m · 7 cmds |
| [#166](#problem-638) | `638` | `unknown` | [`2411.11345`](https://arxiv.org/abs/2411.11345) | 否 (`False`) | `completed` · 7.2m · 1 cmds |
| [#226](#problem-849) | `849` | `analysis` | [`2608.12415`](https://arxiv.org/abs/2608.12415) | 否 (`False`) | `completed` · 40.3m · 18 cmds |
| [#252](#problem-933) | `933` | `analysis` | [`2608.21125`](https://arxiv.org/abs/2608.21125) | 否 (`False`) | `completed` · 30.1m · 1 cmds |
| [#267](#problem-974) | `974` | `analysis` | [`2608.09856`](https://arxiv.org/abs/2608.09856) | 否 (`False`) | `completed` · 28.7m · 0 cmds |

---

<a id="problem-298"></a>
## Problem `298` (Error #69) — `math.PR` · `exact_symbolic`

- **来源论文**：[Three-point connectivity constant for $q$-state Potts spin clusters](https://arxiv.org/abs/2510.05850) (`2510.05850v1` · 分类 `math.PR` · 批次 `qa_ma23`)
- **原文定位**：`The question targets the explicit constant C(q)=sqrt(kappa/2)·sin(kappa·pi/2)/sin(4pi/kappa) of Theorem thm:main and Theorem thm:value, which identifies the continuum fuzzy Potts three-point connectivity constant as C(q) times the imaginary DOZZ value at beta=2/sqrt(kappa), alpha=1/(4beta)-beta/2. Section 4.2 evaluates it from the logarithmic conformal-radius drifts of the interfaces L_{R->B} and L_{B->R}, whose moments are computed in Proposition prop:cr-moment-intro from BCLE formulas. Theorem thm:connectivity and equation eq:change identify the same constant with the normalized discrete three-point connectivity ratio under the scaling-limit conjecture, supplying the question's discrete formulation and the ImDOZZ normalization.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `48.6 min (2914s)` · 轮数 `1` · Shell/Python/Sage 命令 `3` 次 · Output Tokens `138,252` · [下载完整沙盒轨迹 (`traces/problem_0298.jsonl.gz`)](../../traces/problem_0298.jsonl.gz)

### 完整题面 (Problem Statement)

Fix a real number $q\in(1,4)$ and set $\kappa=\frac{4}{\pi}\arccos(-\sqrt{q}/2)\in(8/3,4)$.

For $\delta>0$ (with $\delta\to0$ along $\delta=1/m$, $m\in\mathbb{N}$), define the fuzzy Potts configuration on the graph $\delta\mathbb{Z}^2$ (vertices $\delta\mathbb{Z}^2$, edges between nearest neighbours at Euclidean distance $\delta$) with parameters $(q,1/q)$ by: (i) sampling the infinite-volume critical random-cluster (FK) measure with cluster weight $q$ and edge parameter $p_c=\sqrt{q}/(1+\sqrt{q})$ — on a finite subgraph $G=(V,E)$ this measure assigns to $\omega\in\{0,1\}^{E}$ probability proportional to $(p_c/(1-p_c))^{o(\omega)}q^{k(\omega)}$, where $o(\omega)$ is the number of open edges and $k(\omega)$ the number of connected components of the subgraph of $G$ with vertex set $V$ and edge set $\{e:\omega_e=1\}$, with free boundary conditions; for $q\in(1,4)$ the infinite-volume limit is unique, so the measure on $\delta\mathbb{Z}^2$ is well defined — and (ii) coloring each FK cluster (connected component of the open-edge subgraph, including isolated vertices) independently red with probability $1/q$ and blue with probability $1-1/q$, and giving each vertex the color of its cluster. A red cluster is a connected component of the set of red vertices for nearest-neighbour adjacency in $\delta\mathbb{Z}^2$.

For distinct $z_1,\ldots,z_n\in\mathbb{C}$, let $z_i^\delta\in\delta\mathbb{Z}^2$ be a lattice approximation with $|z_i^\delta-z_i|\le\delta$ (any such choice, fixed for each $\delta$). Let $P_n^\delta(z_1,\ldots,z_n)$ be the probability that $z_1^\delta,\ldots,z_n^\delta$ all lie in the same red cluster, and let $\pi_\delta$ be the probability that there is a path of red vertices, consecutive ones being nearest neighbours in $\delta\mathbb{Z}^2$, starting at the origin $0\in\delta\mathbb{Z}^2$ and ending at some vertex of Euclidean norm $\ge1$. Assume that the limits $P_n(z_1,\ldots,z_n)=\lim_{\delta\to0}\pi_\delta^{-n}P_n^\delta(z_1,\ldots,z_n)$ exist in $(0,\infty)$ for $n=2,3$ and every choice of distinct points, and that the ratio $R(q)=P_3(z_1,z_2,z_3)/\sqrt{P_2(z_1,z_2)P_2(z_2,z_3)P_2(z_1,z_3)}$ does not depend on the choice of the three distinct points.

For $\beta>0$ put $Q=\beta+\beta^{-1}$ and define Zamolodchikov's function $\Upsilon_\beta$ by the convergent integral
$$\ln\Upsilon_\beta(z)=\int_0^\infty\Big[\Big(\frac{Q}{2}-z\Big)^2 e^{-t}-\frac{\sinh^2\big((\frac{Q}{2}-z)\frac{t}{2}\big)}{\sinh\big(\frac{\beta t}{2}\big)\sinh\big(\frac{t}{2\beta}\big)}\Big]\frac{dt}{t},\qquad 0<\mathrm{Re}(z)<Q,$$
(the integrand is $O(1)$ as $t\to0$ and decays exponentially as $t\to\infty$ on this strip), with $\Upsilon_\beta(z)>0$ for real $z\in(0,Q)$, extended analytically to $\mathbb{C}$. The imaginary DOZZ constant is
$$C_\beta^{\rm ImDOZZ}(\alpha_1,\alpha_2,\alpha_3)=A\,\Upsilon_\beta\Big(2\beta-\beta^{-1}+\sum_{j=1}^3\alpha_j\Big)\prod_{i=1}^3\frac{\Upsilon_\beta(\alpha_1+\alpha_2+\alpha_3-2\alpha_i+\beta)}{[\Upsilon_\beta(2\alpha_i+\beta)\,\Upsilon_\beta(2\alpha_i+2\beta-\beta^{-1})]^{1/2}},$$
for real $\alpha_1,\alpha_2,\alpha_3$, where $A$ is a constant independent of $(\alpha_1,\alpha_2,\alpha_3)$ fixed by the normalization $C_\beta^{\rm ImDOZZ}(\alpha,\alpha,0)=1$, and all square roots are the positive ones when the arguments are real and positive.

Take $\beta=2/\sqrt{\kappa}$ and $\alpha=\frac{1}{4\beta}-\frac{\beta}{2}$ (all $\Upsilon_\beta$ arguments occurring in $C_\beta^{\rm ImDOZZ}(\alpha,\alpha,\alpha)$ and in $A$ then lie in $(0,Q)$). Determine the exact value of the ratio $R(q)/C_\beta^{\rm ImDOZZ}(\alpha,\alpha,\alpha)$, expressed in closed form as an elementary function of $\kappa$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\sqrt{\frac{\kappa}{2}}\frac{\sin(\frac{\pi\kappa}{2})}{\sin(\frac{4\pi}{\kappa})}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
-\,2\cos\!\left(\frac{\pi\kappa}{4}\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer \(-2\cos(\pi\kappa/4)\) is not mathematically equivalent to the reference answer \(\sqrt{\kappa/2}\,\sin(\pi\kappa/2)/\sin(4\pi/\kappa)\) on the specified domain.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The normalization is the key point. Define the color-summed Potts connectivity
\[
\widehat P_n^\delta=q\,P_n^\delta,\qquad \widehat\pi_\delta=q\,\pi_\delta ,
\]
which is the analytic continuation of summing over the \(q\) possible spin colors. Then
\[
\widehat P_n=q^{\,1-n}P_n,\qquad
\widehat R
= \frac{\widehat P_3}{\sqrt{\widehat P_2(z_1,z_2)\widehat P_2(z_2,z_3)\widehat P_2(z_1,z_3)}}
= q^{-1/2}R(q).
\]
The imaginary DOZZ constant in the stated normalization is the structure constant for this color-summed Potts cluster observable, so
\[
\widehat R(q)=C_\beta^{\rm ImDOZZ}(\alpha,\alpha,\alpha).
\]
Hence
\[
\frac{R(q)}{C_\beta^{\rm ImDOZZ}(\alpha,\alpha,\alpha)}=\sqrt q.
\]
Using \(\cos(\pi\kappa/4)=-\sqrt q/2\), this is
\[
\boxed{-\,2\cos\!\left(\frac{\pi\kappa}{4}\right)}.
\]

</details>

---

<a id="problem-383"></a>
## Problem `383` (Error #93) — `math.PR` · `formula`

- **来源论文**：[Giants through higher-order paths in random simplicial complexes](https://arxiv.org/abs/2605.03151) (`2605.03151v1` · 分类 `math.PR` · 批次 `qa_v9x`)
- **原文定位**：`Proposition \ref{prop: number of components in MRSC} (Section 3.3, label prop: number of components in MRSC)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `25.8 min (1549s)` · 轮数 `1` · Shell/Python/Sage 命令 `7` 次 · Output Tokens `83,814` · [下载完整沙盒轨迹 (`traces/problem_0383.jsonl.gz`)](../../traces/problem_0383.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer d ≥ 2. A simplicial complex X is a family of finite sets closed under passing to non-empty subsets; a k-simplex is a member of size k+1, S_k(X) denotes the set of k-simplices and s_k(X) = |S_k(X)|. Two (d−1)-simplices of X are adjacent if some d-simplex of X contains both; the equivalence classes of the resulting relation on S_{d−1}(X) are called the d-dimensional connected components of X. The multi-parameter random simplicial complex X_n ~ MRSC_d(n; (p_1,…,p_d)) on vertex set [n] is built recursively: every pair of vertices is an edge with probability p_1 independently, and for each k every potential k-simplex whose (k−1)-faces are all already present is included with probability p_k, independently of the others. Set q_d = ∏_{k=1}^{d−1} p_k^{C(d,k+1)} and r_d = ∏_{k=1}^{d} p_k^{C(d,k)}, and assume n^d q_d → ∞ and n r_d → λ for a constant λ > 0. Let C_n be the number of d-dimensional connected components of X_n, and let γ_λ be the extinction probability of a Galton–Watson branching process whose offspring law is the sum of d independent Poisson(λ) variables. Determine the limit in probability of C_n / s_{d−1}(X_n) in closed form in terms of d, λ and γ_λ.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\gamma_{\lambda} - \frac{d\lambda}{d+1}\,\gamma_{\lambda}^{\,d+1}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
\lim_{n\to\infty}\frac{C_n}{s_{d-1}(X_n)}
=
\gamma_\lambda^{1/d}
-\frac{d\lambda}{d+1}\gamma_\lambda^{(d+1)/d}
=
\gamma_\lambda^{1/d}\!\left(1-\frac{d\lambda}{d+1}\gamma_\lambda\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer uses \(\gamma_\lambda^{1/d}-\frac{d\lambda}{d+1}\gamma_\lambda^{(d+1)/d}\), whereas the reference is \(\gamma_\lambda-\frac{d\lambda}{d+1}\gamma_\lambda^{d+1}\). These are not equivalent in general.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(N_n=s_{d-1}(X_n)\) and \(M_n=s_d(X_n)\). A second-moment count gives
\[
\frac{M_n}{N_n}\xrightarrow{\ \mathbb P\ }\frac{\lambda}{d+1}.
\]

The component exploration from a \((d-1)\)-face has a Poisson\((\lambda)\) number of incident \(d\)-simplices, and each such simplex contributes \(d\) new \((d-1)\)-faces. Thus its extinction probability \(\rho\) satisfies
\[
\rho=\mathbb E[\rho^{dZ}]
=\exp\{\lambda(\rho^d-1)\},\qquad Z\sim{\rm Pois}(\lambda).
\]
The \(\gamma_\lambda\) in the question satisfies
\[
\gamma_\lambda=\exp\{d\lambda(\gamma_\lambda-1)\}.
\]
Comparing the two equations shows
\[
\rho^d=\gamma_\lambda,\qquad\text{so}\qquad \rho=\gamma_\lambda^{1/d}.
\]

Now use the incidence-graph Euler relation. For a \(d\)-component \(K\) with \(v_K\) \((d-1)\)-faces and \(m_K\) \(d\)-simplices, set
\[
\ell_K=dm_K-v_K+1\ge 0.
\]
Then
\[
C_n=N_n-dM_n+\sum_K \ell_K.
\]
All non-giant components have total excess \(\sum\ell_K=o_{\mathbb P}(N_n)\). The giant, if present, has
\[
\frac{V_{\rm gi}}{N_n}\to 1-\rho,\qquad
\frac{M_{\rm gi}}{M_n}\to 1-\rho^{d+1},
\]
with these fractions interpreted as \(0\) when \(\lambda\le 1/d\). Hence
\[
\frac{C_n}{N_n}
\to
1-\frac{d\lambda}{d+1}
+\frac{d\lambda}{d+1}(1-\rho^{d+1})
-(1-\rho)
=
\rho-\frac{d\lambda}{d+1}\rho^{d+1}.
\]
Substituting \(\rho=\gamma_\lambda^{1/d}\) gives the limit.

\[
\boxed{\displaystyle
\lim_{n\to\infty}\frac{C_n}{s_{d-1}(X_n)}
=
\gamma_\lambda^{1/d}
-\frac{d\lambda}{d+1}\gamma_\lambda^{(d+1)/d}
=
\gamma_\lambda^{1/d}\!\left(1-\frac{d\lambda}{d+1}\gamma_\lambda\right)
}
\]

</details>

---

<a id="problem-638"></a>
## Problem `638` (Error #166) — `math.PR` · `formula`

- **来源论文**：[Real Gaussian exponential sums via a real moment map](https://arxiv.org/abs/2411.11345) (`2411.11345v1` · 分类 `math.PR, math.MG` · 批次 `hard42_new`)
- **原文定位**：`Section 3.2 "Local monotonicity of GRFs": Definition \ref{def:tau Psi} (τ and Ψ), Lemma \ref{lem:g0x} and Theorem \ref{thm:Psi} (with Proposition \ref{prop:ATmetric} and Lemma \ref{lem:volQ+u^2})`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `7.2 min (434s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `21,736` · [下载完整沙盒轨迹 (`traces/problem_0638.jsonl.gz`)](../../traces/problem_0638.jsonl.gz)

### 完整题面 (Problem Statement)

Let $M$ be a smooth manifold of dimension $m$ and let $X$ be a centered Gaussian random field on $M$ that is admissible and non-degenerate in the following sense: $X$ belongs almost surely to a finite-dimensional subspace $\mathscr{F}\subset C^\infty(M)$ such that for every $x\in M$ there is $f\in\mathscr{F}$ with $f(x)\neq 0$, and the quadratic form $g_x$ defined below is positive definite for every $x$. Write $\mathrm{K}(x):=\mathbb{E}[X(x)^2]>0$, $\mathrm{K}(x,y):=\mathbb{E}[X(x)X(y)]$, $\Phi(x):=\tfrac12\log \mathrm{K}(x)$, and let the moment map be the one-form $\mu(x):=D_x\Phi=\mathbb{E}[X(x)D_xX]/\mathrm{K}(x)\in T_x^*M$. The Adler–Taylor metric is the Riemannian metric on $M$ given by the quadratic form on $T_xM$$$
g_x(v)=\frac{1}{\mathrm{K}(x)}\,\mathbb{E}\big[(D_xX(v))^2\big]-\langle\mu(x),v\rangle^2 ,
$$and $g^x:=(g_x)^\circ$ denotes the dual quadratic form on $T_x^*M$, i.e. $g^x(u)=\sup\{\langle u,v\rangle^2 : g_x(v)\le 1\}$. For a one-form $u\in T^*_xM$ we write $u^2$ for the quadratic form $v\mapsto\langle u,v\rangle^2$. We use the convention (Adler–Taylor / Kac–Rice) that for $X_1,\dots,X_m$ i.i.d. copies of $X$ and any open $U\subset M$,$$
\mathbb{E}\#\{x\in U: X_1(x)=\cdots=X_m(x)=0\}=\frac{2}{s_m}\int_U \mathrm{d}\mathrm{vol}_g ,
$$where $s_m$ is the $m$-dimensional volume of the unit sphere $S^m\subset\mathbb{R}^{m+1}$ and $\mathrm{d}\mathrm{vol}_g$ is the Riemannian volume density of $g$ (in local coordinates, $\sqrt{\det g_x}\,\mathrm{d}x$).

Now fix $f_0\in C^\infty(M)\setminus\mathscr{F}$ and let $X_0:=X+\xi_0 f_0$, where $\xi_0$ is a standard real Gaussian variable independent of $X$; let $g_0$ be the Adler–Taylor metric of $X_0$, defined by exactly the same formulas applied to $X_0$ (so its diagonal covariance is $\mathrm{K}(x)+f_0(x)^2$).

Determine the unique smooth function $\Psi:M\to\mathbb{R}_{>0}$ with $\mathrm{d}\mathrm{vol}_{g_0}=\Psi\,\mathrm{d}\mathrm{vol}_g$, i.e. such that for every open $U\subset M$$$
\mathbb{E}\#\{x\in U: X_{0,1}(x)=\cdots=X_{0,m}(x)=0\}-\mathbb{E}\#\{x\in U: X_1(x)=\cdots=X_m(x)=0\}=\frac{2}{s_m}\int_U(\Psi(x)-1)\,\mathrm{d}\mathrm{vol}_g,
$$with $X_{0,1},\dots,X_{0,m}$ i.i.d. copies of $X_0$. Give $\Psi(x)$ as an explicit closed-form expression involving only $m$, $\mathrm{K}(x)$, $f_0(x)$, $\mu(x)$, $D_xf_0$ and the dual form $g^x$ (no $g_0$, no auxiliary undefined symbols).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\Psi(x)=\left(\frac{\mathrm{K}(x)}{\mathrm{K}(x)+f_0(x)^2}\right)^{\frac{m}{2}}\sqrt{1+g^x\!\left(\frac{f_0(x)\mu(x)-D_xf_0}{\sqrt{\mathrm{K}(x)}}\right)}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\Psi(x)=
\left(\frac{\mathrm K(x)}{\mathrm K(x)+f_0(x)^2}\right)^{m/2}
\left(
1+\frac{
g^x\!\left(D_xf_0-f_0(x)\mu(x)\right)
}{
\mathrm K(x)+f_0(x)^2
}
\right)^{1/2}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer divides \(g^x(D_xf_0-f_0(x)\mu(x))\) by \(\mathrm K(x)+f_0(x)^2\), whereas the reference divides it by \(\mathrm K(x)\). The sign change inside the quadratic form is harmless, but the denominators differ, so the final expressions are not equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

At a fixed \(x\), write \(K=\mathrm K(x)\), \(f=f_0(x)\), \(Q=K+f^2\). For \(v\in T_xM\), set
\[
a=\langle \mu(x),v\rangle,\qquad b=\langle D_xf_0,v\rangle .
\]
Then
\[
\mathbb E[(D_xX(v))^2]=K\bigl(g_x(v)+a^2\bigr),
\]
and, by independence of \(\xi_0\),
\[
\mathrm K_0(x)=Q,\qquad
\mu_0(x)(v)=\frac{Ka+fb}{Q},\qquad
\mathbb E[(D_xX_0(v))^2]=K(g_x(v)+a^2)+b^2 .
\]
Thus
\[
\begin{aligned}
g_{0,x}(v)
&=\frac{K(g_x(v)+a^2)+b^2}{Q}
-\left(\frac{Ka+fb}{Q}\right)^2 \\
&=\frac{K}{Q}g_x(v)+\frac{K}{Q^2}(b-fa)^2 .
\end{aligned}
\]
Equivalently, with \(\ell_x=D_xf_0-f\,\mu(x)\),
\[
g_0=\frac{K}{Q}\left(g+\frac{\ell_x^2}{Q}\right).
\]
This also shows \(g_0\) is positive definite. In a \(g_x\)-orthonormal frame, \(\ell_x\) has Euclidean squared norm \(g^x(\ell_x)\), so the determinant lemma gives
\[
\frac{\mathrm d\mathrm{vol}_{g_0}}{\mathrm d\mathrm{vol}_g}(x)
=
\left(\frac{K}{Q}\right)^{m/2}
\left(1+\frac{g^x(\ell_x)}{Q}\right)^{1/2}.
\]
Hence the required unique smooth function is
\[
\boxed{
\Psi(x)=
\left(\frac{\mathrm K(x)}{\mathrm K(x)+f_0(x)^2}\right)^{m/2}
\left(
1+\frac{
g^x\!\left(D_xf_0-f_0(x)\mu(x)\right)
}{
\mathrm K(x)+f_0(x)^2
}
\right)^{1/2}
}.
\]
Applying the stated Kac–Rice convention to \(X\) and \(X_0\) yields the displayed zero-count identity with this \(\Psi\); uniqueness follows from equality of smooth densities on every open set.

</details>

---

<a id="problem-849"></a>
## Problem `849` (Error #226) — `math.PR` · `tuple`

- **来源论文**：[Sharp Phase Transition for Ellipsoid Fitting](https://arxiv.org/abs/2608.12415) (`2608.12415v1` · 分类 `math.PR` · 批次 `hard42_new`)
- **原文定位**：`Section 3.2 "Woodbury Identity: Moving Inverse from $A$ to $M$", Lemma \ref{lem:hyper-parameter-bounds} (Scalar bounds) together with its proof in Appendix B.1 ("Analysis for $r$/$s$/$u$"), and Claim \ref{clm:concentration-eta-A-eta} ($\frac1d\E[\eta^\top A^{-1}\eta]=\gamma+o_d(1)$); the expansion used is $lpha$/$eta$ MP-polynomial inversion of $A$ (Claim \ref{clm:inverse-expansion}, Eq. \eqref{eq:poly-expansion-A}).`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_no_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `40.3 min (2416s)` · 轮数 `1` · Shell/Python/Sage 命令 `18` 次 · Output Tokens `105,322` · [下载完整沙盒轨迹 (`traces/problem_0849.jsonl.gz`)](../../traces/problem_0849.jsonl.gz)

### 完整题面 (Problem Statement)

Fix a constant $\gamma\in(0,1)$ and set $m=m(d)=\lfloor \gamma d^2/2\rfloor$. Let $v_1,\dots,v_m\in\mathbb R^d$ be i.i.d. $\mathcal N(0,\tfrac1d I_d)$, write $v_i[a]$ for the $a$-th coordinate of $v_i$, and let $\eta\in\mathbb R^m$ be the vector $\eta[i]=\|v_i\|_2^2-1$. Define the following $m\times m$ matrices: $M_\alpha$ has zero diagonal and, for $i\neq j$, $M_\alpha[i,j]=\sum_{a\neq b\in[d]}v_i[a]v_i[b]v_j[a]v_j[b]$ (ordered pairs, so each unordered pair is counted twice); $M_\beta$ has zero diagonal and, for $i\neq j$, $M_\beta[i,j]=\sum_{a\in[d]}\bigl(v_i[a]^2-\tfrac1d\bigr)\bigl(v_j[a]^2-\tfrac1d\bigr)$; $M_D$ is diagonal with $M_D[i,i]=\|v_i\|_2^4-\tfrac2d\|v_i\|_2^2-1$; and $A=\bigl(1+\tfrac1d\bigr)I_m+M_\alpha+M_\beta+M_D$. You may assume that $A$ is invertible with probability $1-o_d(1)$. Consider the three scalars
\[ R_d=\frac{1}{m}\mathbf 1_m^\top A^{-1}\mathbf 1_m,\qquad S_d=\frac{1}{d}\eta^\top A^{-1}\mathbf 1_m,\qquad U_d=\frac{1}{d}\eta^\top A^{-1}\eta .\]
Each converges in probability, as $d\to\infty$ with $\gamma$ fixed, to a deterministic function of $\gamma$ alone. Compute the exact triple $(\lim_d R_d,\ \lim_d S_d,\ \lim_d U_d)$ as closed-form expressions in $\gamma$ (no proof required, but the values must be exact, including all constant factors).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\frac{1}{1-\gamma},\ 0,\ \gamma\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\left(\lim_d R_d,\ \lim_d S_d,\ \lim_d U_d\right)
=\left(\frac{1}{1-\gamma},\ -2\gamma,\ \gamma\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed triple has second component \(-2\gamma\), whereas the reference has \(0\). These differ for every \(\gamma\in(0,1)\), so the final answer is incorrect.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

A useful reduction is to write \(q_i=\|v_i\|^2\), so
\[
A_{ij}=(v_i^\top v_j)^2-\frac{q_i+q_j}{d}+\frac1d
=\Big\langle v_iv_i^\top-\frac Id,\ v_jv_j^\top-\frac Id\Big\rangle_F .
\]
Set \(u_i=v_i/\sqrt{q_i}\), \(T_i=u_iu_i^\top-I/d\), and \(K_{ij}=\langle T_i,T_j\rangle_F\). Then
\[
A=\operatorname{diag}(q)K\operatorname{diag}(q)+yy^\top,\qquad y=\eta/\sqrt d.
\]
Writing \(B=K^{-1}\), \(\rho_i=q_i^{-1}\), \(w_i=1-\rho_i\), exact block algebra gives
\[
R_d=\frac1m\left(\rho^\top B\rho-\frac{(w^\top B\rho)^2}{d+w^\top Bw}\right),\quad
S_d=\frac{w^\top B\rho}{d+w^\top Bw},\quad
U_d=\frac{w^\top Bw/d}{1+w^\top Bw/d}.
\]

The fixed-radius traceless Gram matrix \(K\) lives in dimension
\[
N=\frac{d(d+1)}2-1,
\]
with \(m/N\to\gamma\), so its MP deterministic equivalent gives
\[
\frac1m\mathbf1^\top B\mathbf1\to \frac1{1-\gamma},\qquad
\frac1m\operatorname{tr}B\to \frac1{1-\gamma}.
\]
Also, independently of \(K\),
\[
\mathbb E\rho_i=1+\frac2d+O(d^{-2}),\qquad
\mathbb E w_i=-\frac2d+O(d^{-2}),\qquad
\mathbb E w_i^2=\frac2d+O(d^{-2}).
\]
Hence, with \(r_\gamma=(1-\gamma)^{-1}\),
\[
\frac1d w^\top Bw\to \gamma r_\gamma,\qquad
\frac1d w^\top B\mathbf1\to -\gamma r_\gamma,\qquad
\frac1d w^\top B\rho\to -2\gamma r_\gamma,\qquad
\frac1m\rho^\top B\rho\to r_\gamma.
\]
Substituting,
\[
R_d\to r_\gamma,\qquad
S_d\to \frac{-2\gamma r_\gamma}{1+\gamma r_\gamma}=-2\gamma,\qquad
U_d\to \frac{\gamma r_\gamma}{1+\gamma r_\gamma}=\gamma.
\]

\[
\boxed{\left(\lim_d R_d,\ \lim_d S_d,\ \lim_d U_d\right)
=\left(\frac{1}{1-\gamma},\ -2\gamma,\ \gamma\right)}
\]

</details>

---

<a id="problem-933"></a>
## Problem `933` (Error #252) — `math.PR` · `formula`

- **来源论文**：[Two problems for threshold cascades of interacting diffusions on unimodular random trees: front propagation with a Bramson correction, and the continuous-type limit theory](https://arxiv.org/abs/2608.21125) (`2608.21125v1` · 分类 `math.PR` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{thm:lln} (Law of large numbers for the front), with Definition \ref{def:speed}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `30.1 min (1806s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `80,735` · [下载完整沙盒轨迹 (`traces/problem_0933.jsonl.gz`)](../../traces/problem_0933.jsonl.gz)

### 完整题面 (Problem Statement)

Consider a supercritical multitype Galton–Watson tree with finite type set $\mathcal{D}$ and mean offspring matrix $M_{d,d'} = m_*\, q(d')\, p_{d,d'}$ (irreducible, Perron root $\rho(M)>1$), where $m_*$ is the mean forward degree, $q$ a probability weight on types and $p_{d,d'}\in[0,1]$ transmission probabilities. Attach to each edge $e$ joining a type-$d$ parent to a type-$d'$ child an activation time $A_e\ge 0$ which, conditionally on the types, are independent with law depending only on $(d,d')$; write $\varphi_{d,d'}(\theta):=\mathbb{E}[e^{-\theta A_e}\mid d,d']$ and assume $\varphi_{d,d'}(-\theta_0)<\infty$ for some $\theta_0>0$ and all $d,d'$. For a vertex $v$ let $T_v:=\sum_{e\in o\to v}A_e$ be the sum of activation times along the root-to-$v$ path and $|v|$ its depth, and define the front position $F(t):=\max\{|v| : T_v\le t\}$ (deepest reached depth by time $t$). Define the tilted matrix $B(\theta)_{d,d'}:=m_*\,q(d')\,p_{d,d'}\,\varphi_{d,d'}(\theta)$ with Perron root $\rho(B(\theta))$. Determine the almost sure limit of $F(t)/t$ as $t\to\infty$ on survival, as an explicit variational expression in $\rho(B(\theta))$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\inf_{\theta>0}\frac{\log \rho(B(\theta))}{\theta}\right)^{-1}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{aligned}
\lim_{t\to\infty}\frac{F(t)}t
&=
\left(
\sup_{\theta>0}\frac{-\log\rho(B(\theta))}{\theta}
\right)^{-1}\\[2mm]
&=
\begin{cases}
\displaystyle
\inf_{\substack{\theta>0\\ \rho(B(\theta))<1}}
\frac{\theta}{-\log\rho(B(\theta))},
&\text{if }\rho(B(\theta))<1
\text{ for some }\theta>0,\\[4mm]
+\infty,&\text{otherwise},
\end{cases}
\end{aligned}
\qquad\text{a.s. on survival}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer uses \(\left(\sup_{\theta>0}-\log\rho(B(\theta))/\theta\right)^{-1}\), whereas the reference uses \(\left(\inf_{\theta>0}\log\rho(B(\theta))/\theta\right)^{-1}\). The supremum in the model’s expression is the negative of the reference’s infimum, so the expressions are not mathematically equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let
\[
\ell(\theta):=\log \rho(B(\theta)),\qquad
L_n:=\min_{|v|=n}T_v,
\]
with \(L_n=\infty\) if generation \(n\) is empty. Since \(A_e\ge0\), \(L_n\) is nondecreasing on survival and
\[
F(t)=\sup\{n:L_n\le t\}.
\]

Define
\[
\Gamma:=\sup_{\theta>0}\frac{-\ell(\theta)}{\theta}.
\]
The moment assumption makes \(\ell\) finite and differentiable on a neighborhood of \([0,\infty)\); moreover \(\ell\) is convex. Also \(B(\theta)\le B(0)\) gives \(\Gamma\ge0\), and a cyclewise lower bound on \(B(\theta)\) gives \(\Gamma<\infty\).

**Upper bound.** If \(0<s<\Gamma\), choose \(\theta>0\) such that
\[
\theta s+\ell(\theta)<0.
\]
Then
\[
\mathbb P(L_n\le sn)
 \le \mathbb E\!\sum_{|v|=n}\mathbf 1_{\{T_v\le sn\}}
 \le e^{\theta sn}\,\mathbf 1_{\mathrm{root}}^{\!\top}B(\theta)^n\mathbf 1
 \le C e^{n[\theta s+\ell(\theta)]}.
\]
Hence, by Borel–Cantelli, \(L_n>sn\) eventually a.s.

**Lower bound.** For \(x>\Gamma\), put
\[
r(x):=\inf_{\theta\ge0}\{\ell(\theta)+\theta x\}.
\]
Since \(\ell(\theta)+\theta x=\theta(x+\ell(\theta)/\theta)\) and \(\ell(0)>0\), one has \(r(x)>0\).

Let
\[
C_n(x)_{d,d'}:=
\mathbb E_d\!\sum_{\substack{|v|=n\\ \mathrm{type}(v)=d'}}
\mathbf 1_{\{T_v\le nx\}}.
\]
A Markov-additive Cramér estimate gives, for \(x>\Gamma\),
\[
\liminf_{n\to\infty}\frac1n
 \log \sum_{d'}C_n(x)_{d,d'}>0.
\]
Indeed, using the Perron eigenvectors of \(B(0)\), expected path counts reduce, up to bounded factors, to probabilities for a finite-state Markov additive walk. Restricting to multiples of the period and appending a common-length, bounded-cost return path yields, for every type \(d\), some \(N=N(d,x)\) with
\[
C_N(x)_{d,d}>1.
\]

Now retain only descendants of the same type at distance \(N\) whose additional activation time is at most \(Nx\). Distinct retained vertices have independent descendant trees, so their numbers form an ordinary Galton–Watson process with mean \(C_N(x)_{d,d}>1\), hence positive survival probability. Starting such a construction from every vertex of depth \(n\), conditional independence and \(Z_n\to\infty\) a.s. on survival show that at least one construction survives a.s. Surviving construction provides an infinite path satisfying
\[
T_{u_k}\le T_{u_0}+kMx
\]
at depths \(|u_k|=|u_0|+kM\). Looking at its ancestors therefore gives
\[
\limsup_{n\to\infty}\frac{L_n}{n}\le x.
\]
Letting rational \(x\downarrow\Gamma\), together with the upper bound and \(L_n\ge0\), establishes
\[
\frac{L_n}{n}\longrightarrow \Gamma
 \qquad\text{a.s. on survival}.
\]

If \(\Gamma>0\), inverting the monotone sequence \(L_n\) gives
\[
\frac{F(t)}t\longrightarrow \frac1\Gamma.
\]
If \(\Gamma=0\), then \(L_n/n\to0\), and for every \(s>0\) the inequality \(L_n\le sn\) eventually holds, so \(F(t)/t\to+\infty\).

Finally, because
\[
\frac{-\log\rho(B(\theta))}{\theta}>0
\quad\Longleftrightarrow\quad
\rho(B(\theta))<1,
\]
positive terms alone contribute to \(\Gamma\). Thus the result is

\[
\boxed{
\begin{aligned}
\lim_{t\to\infty}\frac{F(t)}t
&=
\left(
\sup_{\theta>0}\frac{-\log\rho(B(\theta))}{\theta}
\right)^{-1}\\[2mm]
&=
\begin{cases}
\displaystyle
\inf_{\substack{\theta>0\\ \rho(B(\theta))<1}}
\frac{\theta}{-\log\rho(B(\theta))},
&\text{if }\rho(B(\theta))<1
\text{ for some }\theta>0,\\[4mm]
+\infty,&\text{otherwise},
\end{cases}
\end{aligned}
\qquad\text{a.s. on survival}.
}
\]

The \(+\infty\) case is necessary under the stated \(A_e\ge0\) assumption: for example, \(A_e\equiv0\) gives \(\Gamma=0\). It may also arise when the zero-edge matrix is critical. Here \(F(t)\) is interpreted in the extended sense; if \(F(t)\) is required to be finite, an additional non-explosion hypothesis is needed.

</details>

---

<a id="problem-974"></a>
## Problem `974` (Error #267) — `math.PR` · `formula`

- **来源论文**：[Mass erasure on measured $\mathbb{R}$-trees, applications to Lévy forests](https://arxiv.org/abs/2608.09856) (`2608.09856v1` · 分类 `math.PR` · 批次 `hard42_new`)
- **原文定位**：`Section 5.2 (Mass erasure of Galton--Watson $\mathbb{R}$-forests), Proposition \ref{prop:eraGW}(i), identity (\ref{charaQera}); proof steps (\ref{Qpstep}), (\ref{compuLstep}), (\ref{compuLstep2}), (\ref{compuparamstep}), (\ref{Compustepstep}), with Lemma \ref{ballGWmass}(ii-a)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `28.7 min (1721s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `95,462` · [下载完整沙盒轨迹 (`traces/problem_0974.jsonl.gz`)](../../traces/problem_0974.jsonl.gz)

### 完整题面 (Problem Statement)

Fix the following setting (all measures are finite Borel measures).

(A) For a rooted compact measured $\mathbb{R}$-tree $(T,d,\rho,\mu)$ and $\sigma\in T$, let $\theta_\sigma T=\{\sigma'\in T:\sigma\in[\![\rho,\sigma']\!]\}$ be the fringe subtree above $\sigma$, and let $\langle\mu\rangle=\mu(T)$. For $h>0$, the $h$-mass erasure $\mathcal{E}_h\mu$ is the unique finite Borel measure on $T$ satisfying $(\mathcal{E}_h\mu)(\theta_\sigma T)=(\mu(\theta_\sigma T)-h)_+$ for every $\sigma\in T$, and $\mathcal{E}_h(T,d,\rho,\mu)$ is the rooted measured tree $(T_{\mu,h+},d,\rho,\mathcal{E}_h\mu)$, where $T_{\mu,h}=\{\rho\}\cup\{\sigma:\mu(\theta_\sigma T)\ge h\}$ and $T_{\mu,h+}$ is the closure of $\bigcup_{h'>h}T_{\mu,h'}$.

(B) Parameters: $\xi$ a probability distribution on $\mathbb{N}=\{0,1,2,\dots\}$ with $\xi(1)=0$ and $\sum_k k\xi(k)\le 1$; $c>0$; $\phi(y)=\kappa y+\int_{(0,\infty)}(1-e^{-yz})\Gamma(dz)$ the Laplace exponent of a conservative subordinator ($\kappa\ge0$, $\int(1\wedge z)\Gamma(dz)<\infty$); $\Lambda=(\Lambda_n)_{n\in\mathbb{N}}$ probability laws on $[0,\infty)$.

(C) The measured Galton--Watson tree law $Q=Q_{\xi,c,\phi,\Lambda}$: sample a discrete rooted ordered GW($\xi$) tree $\tau$ (each vertex $u$ has $k_u(\tau)$ children); conditionally on $\tau$, independently over vertices $u\in\tau$, take an edge length $\ell(u)\sim\mathrm{Exp}(c)$, an independent subordinator $S^{(u)}$ with exponent $\phi$ whose Stieltjes measure restricted to $[0,\ell(u)]$ is carried by the edge below $u$, and an atom at the lower endpoint $\sigma_u$ of that edge with law $\Lambda_{k_u(\tau)}$. The tree is realized in $\ell_1(\mathbb{U})$ rooted at the origin, edges being pairwise orthogonal segments of the prescribed lengths, and $\mu$ is the sum of the edge measures and the atoms; $\langle\mu\rangle=\mu(T)$ is its total mass.

(D) Notation: $\widehat{\Lambda}_n(y)=\int e^{-yz}\Lambda_n(dz)$, $F(s,y)=c\sum_{n\in\mathbb{N}}\xi(n)s^n\widehat{\Lambda}_n(y)$ for $s\in[0,1],y\ge0$, $\partial_1F=\partial F/\partial s$, and $\alpha_h(y)=Q\big[e^{-y\langle\mu\rangle}\mathbf{1}_{\{\langle\mu\rangle\le h\}}\big]$, $\alpha=\alpha_h(0)$.

Fix $h>0$ with $Q(\langle\mu\rangle>h)>0$. The law of $\mathcal{E}_h$ under $Q(\,\cdot\mid\langle\mu\rangle>h)$ is again a measured GW tree law $Q_{\xi^*,c^*,\phi^*,\Lambda^*}$ of the above form. Compute, for all $s\in[0,1]$ and all $y\ge0$, the two quantities
$$c^*+\phi^*(y)\qquad\text{and}\qquad F^*(s,y):=c^*\sum_{n\in\mathbb{N}}\xi^*(n)s^n\widehat{\Lambda}^*_n(y),$$
as explicit expressions in $c,\phi,F,\partial_1F,h,\alpha,\alpha_h(y)$ (no other unknown quantities).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
c^*+\phi^*(y)=c+\phi(y)-\partial_1F(\alpha_h(y),y),\qquad F^*(s,y)=\frac{F\big((1-\alpha)e^{-hy}s+\alpha_h(y),\,y\big)-\alpha_h(y)\big(c+\phi(y)\big)-(1-\alpha)e^{-hy}s\,\partial_1F(\alpha_h(y),y)}{(1-\alpha)e^{-hy}}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\text{No such }Q_{\xi^*,c^*,\phi^*,\Lambda^*}\text{ exists in general; hence }c^*+\phi^*\text{ and }F^*\text{ are undefined.}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer claims the quantities are undefined and provides neither requested expression. This does not match the authoritative reference, which gives explicit formulas for both \(c^*+\phi^*(y)\) and \(F^*(s,y)\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The stated invariance is not valid as written, so the requested quantities are not defined in general.

Taking (C) literally, the root has an edge. Choose
\[
\xi=\delta_0,\qquad c=1,\qquad \phi\equiv0,\qquad \Lambda_0=\delta_1 .
\]
Then \(T\) is a non-degenerate segment with \(\mu=\delta_\rho\), so \(\langle\mu\rangle=1\). For \(h=1/2\),
\[
\mu(\theta_\sigma T)=0\quad(\sigma\ne\rho),
\]
hence \(T_{\mu,h+}=\{\rho\}\), and
\[
\mathcal E_h(T,d,\rho,\mu)
\]
is the one-point measured tree with mass \(1/2\). This occurs with conditional probability \(1\).

But any \(Q_{\xi^*,c^*,\phi^*,\Lambda^*}\) of the stated form with \(c^*>0\) has a positive-length root edge almost surely. Therefore it cannot equal this degenerate one-point tree law.

If one instead repairs (C) by omitting the edge below the root while keeping atoms at lower endpoints, a similar counterexample is \(\xi(0)=\xi(2)=1/2\), \(\phi\equiv0\), \(\Lambda_0=\delta_1\), \(h=1/2\). On the event that the root has two leaf children, the old total mass is \(2\), and erasure leaves a one-point tree of mass \(3/2\); under the repaired lower-endpoint convention, a leaf-root tree has mass \(0\), so again no law of the stated form can produce this output.

Thus the premise fails, and the parameters \(c^*,\phi^*,\Lambda^*,\xi^*\) do not exist in general.

\[
\boxed{\text{No such }Q_{\xi^*,c^*,\phi^*,\Lambda^*}\text{ exists in general; hence }c^*+\phi^*\text{ and }F^*\text{ are undefined.}}
\]

</details>

---
