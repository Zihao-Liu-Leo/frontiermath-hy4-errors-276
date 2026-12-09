# `math.KT` — HY4 (`Hy-dev1016-R2`) 错误题目详单（6 / 12 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#25](#problem-120) | `120` | `algebra` | [`2409.20523`](https://arxiv.org/abs/2409.20523) | 否 (`False`) | `completed` · 55.6m · 4 cmds |
| [#40](#problem-202) | `202` | `algebra` | [`2507.05855`](https://arxiv.org/abs/2507.05855) | 否 (`False`) | `completed` · 30.3m · 1 cmds |
| [#64](#problem-285) | `285` | `algebra` | [`2510.17010`](https://arxiv.org/abs/2510.17010) | 否 (`False`) | `completed` · 39.3m · 0 cmds |
| [#158](#problem-612) | `612` | `algebra` | [`2608.17763`](https://arxiv.org/abs/2608.17763) | 否 (`False`) | `completed` · 42.6m · 28 cmds |
| [#183](#problem-695) | `695` | `algebra` | [`2504.08488`](https://arxiv.org/abs/2504.08488) | 否 (`False`) | `completed` · 53.2m · 1 cmds |
| [#227](#problem-856) | `856` | `algebra` | [`2402.15979`](https://arxiv.org/abs/2402.15979) | 否 (`False`) | `completed` · 32.7m · 3 cmds |

---

<a id="problem-120"></a>
## Problem `120` (Error #25) — `math.KT` · `formula`

- **来源论文**：[Exact bounds for even vanishing of $K_* (\mathbb{Z}/p^n)$](https://arxiv.org/abs/2409.20523) (`2409.20523v1` · 分类 `math.KT, math.AG, math.AT` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 1.2 (\label{thm:main})`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `55.6 min (3338s)` · 轮数 `1` · Shell/Python/Sage 命令 `4` 次 · Output Tokens `166,581` · [下载完整沙盒轨迹 (`traces/problem_0120.jsonl.gz`)](../../traces/problem_0120.jsonl.gz)

### 完整题面 (Problem Statement)

Let $p$ be a prime number (arbitrary, including $p=2$) and let $n\geq 1$ be an integer (arbitrary, including $n=1$). For a unital ring $R$ and an integer $i\geq 0$, let $K_i(R)$ denote the Quillen algebraic $K$-theory group of $R$, i.e. $K_i(R)=\pi_i K(R)$ where $K(R)$ is the connective algebraic $K$-theory spectrum obtained from the category of finitely generated projective $R$-modules by group completion (so $K_0(R)$ is the Grothendieck group of that category; in particular $K_0(\Z/p^n)\cong\Z$). Each $K_i(R)$ is regarded simply as an abelian group, and "$\neq 0$" means "is a nontrivial group". No completion, localization or reduction of these groups is intended: they are the integral $K$-groups of the discrete ring $\Z/p^n$.

Determine the set
\[
S(p,n)\;=\;\{\, i\in\Z \;:\; i\geq 0 \ \text{and}\ K_{2i}(\Z/p^n)\neq 0 \,\}.
\]
Your answer must be an explicit closed-form description of this set: a membership criterion consisting of finitely many elementary arithmetic conditions on $i$ (divisibility, congruence, and/or inequality conditions) whose parameters are closed-form expressions in $p$ and $n$, with no recursion, algorithm, case-by-case table, or reference to auxiliary computed quantities. The criterion must be valid uniformly for every prime $p$ and every $n\geq 1$, and must in particular account correctly for $i=0$. The answer is the set $S(p,n)$ itself, so any description defining exactly the same set of integers counts as the same answer; all conditions appearing in it are to be read literally as conditions on the integer $i$ (an inequality with a possibly non-integral right-hand side is interpreted as an inequality of real numbers).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\{\, i\geq 0 \;:\; (p-1)\mid i \ \text{and}\ i\leq (p-1)p^{n-2} \,\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
S(p,n)=\{0\}\ \cup\ \left\{\,i\in\mathbb Z\ :\ i\ge 1,\ \ (p-1)\mid i,\ \ p^{\,n-1}\nmid i\,\right\}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed set differs from the reference. For p=2 and n=2, it includes i=3 because 2 does not divide 3, whereas the reference requires i≤1 and excludes i=3.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

For \(i>0\), the Hesselholt–Madsen/Rognes integral computation gives
\[
K_{2i}(\mathbb Z/p^n)\neq 0
\quad\Longleftrightarrow\quad
(p-1)\mid i\ \text{and}\ v_p(i)<n-1.
\]
The \(p=2\) case is included in this criterion, since then \(p-1=1\). Also \(K_0(\mathbb Z/p^n)\cong\mathbb Z\neq0\). Thus \(v_p(i)<n-1\) is equivalently \(p^{n-1}\nmid i\) for \(i>0\).

\[
\boxed{
S(p,n)=\{0\}\ \cup\ \left\{\,i\in\mathbb Z\ :\ i\ge 1,\ \ (p-1)\mid i,\ \ p^{\,n-1}\nmid i\,\right\}.
}
\]

</details>

---

<a id="problem-202"></a>
## Problem `202` (Error #40) — `math.KT` · `formula`

- **来源论文**：[The Einstein-Hilbert action for perturbed second-order spectral triples](https://arxiv.org/abs/2507.05855) (`2507.05855v1` · 分类 `math.KT, math.DG` · 批次 `hard42_new`)
- **原文定位**：`Section 3.2, Theorem \label{11thmooo} (statement identical to Introduction Theorem \label{666thmooo}); proof step: term-by-term cosphere integration of the order $-2m$ symbol eq. (\ref{mnmn}) using Lemma \ref{ppp1} and the residue formula (\ref{666})`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_no_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `30.3 min (1818s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `96,076` · [下载完整沙盒轨迹 (`traces/problem_0202.jsonl.gz`)](../../traces/problem_0202.jsonl.gz)

### 完整题面 (Problem Statement)

Let $(M,g)$ be a closed (compact, boundaryless) oriented Riemannian spin manifold of dimension $n=2m$, with $m\ge 2$ an integer, spinor bundle $S(TM)$ of fibre rank $2^m$ with fibrewise matrix trace $\mathrm{tr}$, and Dirac operator $D=\sum_i c(e_i)[e_i+\sigma_i]$, $\sigma_i=-\frac14\sum_{s,t}\omega_{s,t}(e_i)c(e_s)c(e_t)$, where $c(e_i)c(e_j)+c(e_j)c(e_i)=-2\delta_{ij}$ and the scalar curvature $s$ carries the Lichnerowicz normalization $D^2=\nabla^*\nabla+\frac{s}{4}$ (so $s>0$ on round spheres); equivalently $\sigma_2(D^2)=|\xi|^2$, $\sigma_1(D^2)=\sqrt{-1}(\Gamma^\mu-2\sigma^\mu)\xi_\mu$, $\sigma_0(D^2)=-(\partial^{\mu}\sigma_\mu+\sigma^\mu\sigma_\nu-\Gamma^{\mu}\sigma_\mu)+\frac14 s$. Let $X$ be a smooth vector field with $X(p)\neq 0$ for every $p\in M$, put $|X|^2=g(X,X)$, and let $\mathcal{D}=c(X)D^2c(X)$, an elliptic second-order operator with $\sigma_2(\mathcal{D})=-|X|^2|\xi|^2$. Let $\mathcal{D}^{-1}$ denote its pseudodifferential parametrix and $\mathcal{D}^{-m+1}$ the $(m-1)$-fold composition of that parametrix, all symbols computed with $\sigma(\partial_j)=\sqrt{-1}\xi_j$ and $\sigma^{AB}(x,\xi)=\sum_\alpha\frac{(-\sqrt{-1})^{|\alpha|}}{\alpha!}\partial_\xi^\alpha\sigma^{A}(x,\xi)\cdot\partial_x^\alpha\sigma^{B}(x,\xi)$. Define the associated Einstein–Hilbert action by $\mathrm{Wres}[\mathcal{D}^{-m+1}]=\int_M\int_{|\xi|=1}\mathrm{tr}[\sigma_{-2m}(\mathcal{D}^{-m+1})](x,\xi)\,\sigma(\xi)\,dx$, where $\sigma_{-2m}$ is the homogeneous order $-2m$ piece of the total symbol and $\sigma(\xi)$ is the standard volume form on the unit cosphere. For a smooth function $h$, set $\Delta(h)=-\sum_j\partial_{x_j}^2 h$ and $|\nabla h|^2=\sum_j(\partial_{x_j}h)^2$, evaluated in $g$-normal coordinates centred at the point with an orthonormal frame parallel there (thus $\Delta=-\mathrm{div}\,\mathrm{grad}\ge 0$). Compute $\mathrm{Wres}[(c(X)D^2c(X))^{-m+1}]$ for general $m\ge 2$: present it as $\int_M \mathcal{E}_m(x)\,\mathrm{Vol}(S^{2m-1})\,d\mathrm{Vol}_M$ and give the local density $\mathcal{E}_m$ in closed form, with every coefficient an explicit rational function of $m$. Express $\mathcal{E}_m$ through $s$, $|X|$, $\Delta(|X|^{-2})$ and $|\nabla(|X|^{-2})|^2$, and include, with its explicit $m$-dependent coefficient, any further independent invariant of $X$ (for instance $\sum_j|\nabla^{TM}_{e_j}X|^2$) that actually survives in the final density.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(-1)^m 2^m\int_M\left(\frac{m-1}{12}|X|^{-2m+2}s+\frac{m^2-3m+2}{6}|X|^{-2m+4}\Delta(|X|^{-2})+\frac{6m^3-m^4+m^2-30m+24}{12m}|X|^{-2m+6}|\nabla(|X|^{-2})|^2\right)\mathrm{Vol}(S^{2m-1})\,d\mathrm{Vol}_M
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{aligned}
&\mathrm{Wres}\!\left[(c(X)D^{2}c(X))^{-m+1}\right]
=\operatorname{Vol}(S^{2m-1})\int_M \mathcal E_m\,d{\rm Vol}_M,\\[2mm]
&\mathcal E_m=
2^m\Bigg[
(-1)^m\frac{m-1}{12}\,
s\,|X|^{-2m+2}
+(-1)^m\frac{(m-1)(m-2)}6\,
|X|^{-2m+4}\,\Delta(|X|^{-2})\\
&\hspace{28mm}
+(-1)^{m-1}\frac{(m-1)(m-2)(m-3)}{12}\,
|X|^{-2m+6}\,\bigl|\nabla(|X|^{-2})\bigr|^{2}
\Bigg],
\end{aligned}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The scalar-curvature and Laplacian coefficients match, but the gradient-squared coefficient does not. After factoring out \((-1)^m2^m\), the model gives \(-\frac{(m-1)(m-2)(m-3)}{12}\), whereas the reference gives \(\frac{6m^3-m^4+m^2-30m+24}{12m}\). For example, at \(m=3\), these are \(0\) and \(2/3\), respectively.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(u=|X|^{-2}\), \(\rho=|\xi|^{2}\), \(k=m-1\), and write \(L=D^{2}\). With \(A=c(X)\) one has \(A^{-1}=-A/|X|^{2}\), so
\[
\mathcal D^{-1}=A^{-1}L^{-1}A^{-1}.
\]
After combining adjacent Clifford multiplications,
\[
\mathcal D^{-k}=(-1)^{k-1}bRb,\qquad
b=\frac{c(X)}{|X|^{2}},\quad b^{2}=-u,\quad
R=L^{-1}uL^{-1}\cdots uL^{-1}.
\]
The outer \(b\)’s could a priori produce terms with \(\nabla X\), but their cosphere integrals vanish here:
\[
\big\langle \partial_{\xi_i}\partial_{\xi_j}
   (u^{k-1}\rho^{-k})\big\rangle_{S^{2m-1}}=0,
\]
and the \(\alpha=1\) outer term also vanishes because \(n=2m\). Hence the possible invariant
\(\sum_j|\nabla^{TM}_{e_j}X|^{2}\) has coefficient \(0\); no additional direction-dependent term survives.

For the derivative part one obtains, after cosphere averaging,
\[
\frac1{\operatorname{Vol}(S^{2m-1})}
\operatorname{Wres}_{\rm flat}\!\left[(u\Delta^{-1})^{k}\right]
=
2^m\left[
-\frac{(m-1)(m-2)}6\,u^{m-2}\Delta u
+\frac{(m-1)(m-2)(m-3)}{12}\,u^{m-3}|\nabla u|^{2}
\right].
\]
The no-\(u\)-derivative part follows from the heat coefficient of
\(L=\nabla^{*}\nabla+s/4\):
\[
a_{2}(L)=\frac{s}{6}-\frac{s}{4}=-\frac{s}{12},\qquad
\frac{\operatorname{Wres}(L^{-k})}
{\operatorname{Vol}(S^{2m-1})\,d{\rm Vol}_M}
= k\,2^{m}\Bigl(\frac{s}{6}-\frac{s}{4}\Bigr).
\]
Multiplying by the sign \((-1)^k=(-1)^{m-1}\) gives the density below.

\[
\boxed{
\begin{aligned}
&\mathrm{Wres}\!\left[(c(X)D^{2}c(X))^{-m+1}\right]
=\operatorname{Vol}(S^{2m-1})\int_M \mathcal E_m\,d{\rm Vol}_M,\\[2mm]
&\mathcal E_m=
2^m\Bigg[
(-1)^m\frac{m-1}{12}\,
s\,|X|^{-2m+2}
+(-1)^m\frac{(m-1)(m-2)}6\,
|X|^{-2m+4}\,\Delta(|X|^{-2})\\
&\hspace{28mm}
+(-1)^{m-1}\frac{(m-1)(m-2)(m-3)}{12}\,
|X|^{-2m+6}\,\bigl|\nabla(|X|^{-2})\bigr|^{2}
\Bigg],
\end{aligned}}
\]
with \(\operatorname{Vol}(S^{2m-1})=2\pi^{m}/(m-1)!\). The coefficient of \(\sum_j|\nabla^{TM}_{e_j}X|^{2}\) is \(0\).

</details>

---

<a id="problem-285"></a>
## Problem `285` (Error #64) — `math.KT` · `formula`

- **来源论文**：[Rigidity of the category of localizing motives](https://arxiv.org/abs/2510.17010) (`2510.17010v1` · 分类 `math.KT, math.AG, math.AT, math.CT, math.NT` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{th:corepresentability_of_TR} (Section 10.1, corepresentability of TR)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `39.3 min (2358s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `133,596` · [下载完整沙盒轨迹 (`traces/problem_0285.jsonl.gz`)](../../traces/problem_0285.jsonl.gz)

### 完整题面 (Problem Statement)

Let $\mathrm{Cat}^{\mathrm{perf}}$ be the $\infty$-category of small idempotent-complete stable $\infty$-categories and let $\mathcal U_{\mathrm{loc}}:\mathrm{Cat}^{\mathrm{perf}}\to\mathrm{Mot}^{\mathrm{loc}}$ be the universal finitary localizing invariant of Blumberg–Gepner–Tabuada (so that $\mathrm{Hom}_{\mathrm{Mot}^{\mathrm{loc}}}(\mathcal U_{\mathrm{loc}}(\mathrm{Sp}^{\omega}),\mathcal U_{\mathrm{loc}}(\mathcal C))=K(\mathcal C)$, mapping spectra in the presentable stable category $\mathrm{Mot}^{\mathrm{loc}}$). For an $\mathbb E_1$-ring $A$ put $\mathcal U_{\mathrm{loc}}(A)=\mathcal U_{\mathrm{loc}}(\mathrm{Perf}(A))$. Let $\mathbb S[x]=\Sigma^{\infty}(\mathbb N_+)$ be the monoid $\mathbb E_{\infty}$-ring of the additive monoid of natural numbers (the flat affine line over the sphere spectrum), and let $\widetilde{\mathcal U}_{\mathrm{loc}}(\mathbb S[x])=\mathrm{Cone}(\mathcal U_{\mathrm{loc}}(\mathbb S)\to\mathcal U_{\mathrm{loc}}(\mathbb S[x]))$ be its reduced motive. For a connective $\mathbb E_1$-ring $R$, identify the mapping spectrum $\mathrm{Hom}_{\mathrm{Mot}^{\mathrm{loc}}}(\widetilde{\mathcal U}_{\mathrm{loc}}(\mathbb S[x]),\mathcal U_{\mathrm{loc}}(R))$ with a classical invariant of $R$ (name the invariant).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\TR(R)\quad(\text{topological restriction homology; equivalently }\Omega\varprojlim_n K(R[x^{-1}]/x^{-n},(x^{-1})))
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\operatorname{Hom}_{\mathrm{Mot}^{\mathrm{loc}}}\bigl(\widetilde{\mathcal U}_{\mathrm{loc}}(\mathbb S[x]),\mathcal U_{\mathrm{loc}}(R)\bigr)\simeq NK(R)
=\operatorname{hofib}\bigl(K(R[x])\xrightarrow{x\mapsto0}K(R)\bigr).
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is Bass nilpotent K-theory \(NK(R)\), whereas the reference answer is topological restriction homology \(\mathrm{TR}(R)\). These are not equivalent answers.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Using the localizing corepresentation calculation for the flat affine line,
\[
\operatorname{Hom}_{\mathrm{Mot}^{\mathrm{loc}}}\bigl(\mathcal U_{\mathrm{loc}}(\mathbb S[x]),\mathcal U_{\mathrm{loc}}(R)\bigr)\simeq K(R[x])
\]
for connective \(R\). Since maps out of a cone give a fiber,
\[
\operatorname{Hom}\bigl(\widetilde{\mathcal U}_{\mathrm{loc}}(\mathbb S[x]),\mathcal U_{\mathrm{loc}}(R)\bigr)
\simeq
\operatorname{fib}\Bigl(K(R[x])\to K(R)\Bigr).
\]
The map is induced contravariantly by the unit \(\mathbb S\to\mathbb S[x]\), hence corresponds to the augmentation \(R[x]\to R\), \(x\mapsto0\). Therefore the invariant is Bass nilpotent \(K\)-theory:
\[
\boxed{\operatorname{Hom}_{\mathrm{Mot}^{\mathrm{loc}}}\bigl(\widetilde{\mathcal U}_{\mathrm{loc}}(\mathbb S[x]),\mathcal U_{\mathrm{loc}}(R)\bigr)\simeq NK(R)
=\operatorname{hofib}\bigl(K(R[x])\xrightarrow{x\mapsto0}K(R)\bigr).}
\]

</details>

---

<a id="problem-612"></a>
## Problem `612` (Error #158) — `math.KT` · `tuple`

- **来源论文**：[On the abelianization of congruence subgroups of $\mathrm{SL}_2$ over $S$-integers](https://arxiv.org/abs/2608.17763) (`2608.17763v1` · 分类 `math.KT` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{H1(GammaGlob1)} (Introduction Theorem B)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `42.6 min (2554s)` · 轮数 `1` · Shell/Python/Sage 命令 `28` 次 · Output Tokens `137,360` · [下载完整沙盒轨迹 (`traces/problem_0612.jsonl.gz`)](../../traces/problem_0612.jsonl.gz)

### 完整题面 (Problem Statement)

Let $K$ be a global field, $S$ a finite nonempty set of primes of $K$ containing all infinite primes with $|S|\ge 2$, and let $A=\mathcal{O}_{K,S}=\{a\in K^\times : v_{\mathfrak{q}}(a)\ge 0 \text{ for all }\mathfrak{q}\notin S\}$ be the ring of $S$-integers; assume $A$ is not totally imaginary (so it has infinitely many units). Let $\mathfrak{p}$ be a nonzero prime ideal of $A$ and $\kappa(\mathfrak{p})=A/\mathfrak{p}$ its (finite) residue field. Put
\[\Gamma(A,\mathfrak{p})=\left\{\begin{pmatrix} a & b\\ c& d\end{pmatrix}\in \mathrm{SL}_2(A) : a-1,\ d-1,\ b,\ c\in\mathfrak{p}\right\}.\]
Determine $H_1(\Gamma(A,\mathfrak{p}),\mathbb{Z})$ in terms of $\kappa(\mathfrak{p})$ and $H_1(\mathrm{SL}_2(A),\mathbb{Z})$, in each of the two cases: (i) $|\kappa(\mathfrak{p})|\ge 4$ and $\mathrm{char}\,\kappa(\mathfrak{p})\neq 2$; (ii) $|\kappa(\mathfrak{p})|=3$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(i)\ \kappa(\mathfrak{p})^{3}\oplus H_1(\mathrm{SL}_2(A),\mathbb{Z});\qquad (ii)\ \kappa(\mathfrak{p})^{2}\oplus H_1(\mathrm{SL}_2(A),\mathbb{Z})
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{aligned}
\text{(i)}\quad &
H_1(\Gamma(A,\mathfrak p),\mathbb Z)\cong
H_1(\mathrm{SL}_2(A),\mathbb Z)\oplus
\mathfrak{sl}_2(k)\\
&\hspace{31mm}\cong
H_1(\mathrm{SL}_2(A),\mathbb Z)\oplus
(\mathbb Z/\ell)^{3f};\\[2mm]
\text{(ii)}\quad &
H_1(\Gamma(A,\mathfrak p),\mathbb Z)\cong
\ker\!\left(H_1(\mathrm{SL}_2(A),\mathbb Z)\xrightarrow{\rho_*}
H_1(\mathrm{SL}_2(k),\mathbb Z)\right)\oplus
\mathfrak{sl}_2(k)\\
&\hspace{31mm}\cong
\ker\!\left(H_1(\mathrm{SL}_2(A),\mathbb Z)\to\mathbb Z/3\right)\oplus
(\mathbb Z/3)^3.
\end{aligned}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> Case (i) matches. In case (ii), the boxed answer gives \(\ker(\rho_*)\oplus(\mathbb Z/3)^3\), whereas the reference gives \(H_1(\mathrm{SL}_2(A),\mathbb Z)\oplus(\mathbb Z/3)^2\). These are not equivalent in general, so the final answer does not match both requested cases.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(k=\kappa(\mathfrak p)\), \(|k|=\ell^f\), and let
\[
\rho_*:H_1(\mathrm{SL}_2(A),\mathbb Z)\to H_1(\mathrm{SL}_2(k),\mathbb Z)
\]
be induced by reduction modulo \(\mathfrak p\). More canonically, the extra summand is
\[
V_{\mathfrak p}:=\mathfrak{sl}_2(\mathfrak p/\mathfrak p^2),
\]
which, as an abelian group, is \(\cong \mathfrak{sl}_2(k)\cong k^{\oplus 3}\cong(\mathbb Z/\ell)^{3f}\) since \(\operatorname{char}k\ne2\).

The governing formula is
\[
H_1(\Gamma(A,\mathfrak p),\mathbb Z)\cong
\ker(\rho_*)\oplus V_{\mathfrak p}.
\]
Since \(H_1(\mathrm{SL}_2(k),\mathbb Z)=0\) for \(q\ge4\) odd, while \(H_1(\mathrm{SL}_2(\mathbb F_3),\mathbb Z)\cong\mathbb Z/3\), this gives
\[
\boxed{
\begin{aligned}
\text{(i)}\quad &
H_1(\Gamma(A,\mathfrak p),\mathbb Z)\cong
H_1(\mathrm{SL}_2(A),\mathbb Z)\oplus
\mathfrak{sl}_2(k)\\
&\hspace{31mm}\cong
H_1(\mathrm{SL}_2(A),\mathbb Z)\oplus
(\mathbb Z/\ell)^{3f};\\[2mm]
\text{(ii)}\quad &
H_1(\Gamma(A,\mathfrak p),\mathbb Z)\cong
\ker\!\left(H_1(\mathrm{SL}_2(A),\mathbb Z)\xrightarrow{\rho_*}
H_1(\mathrm{SL}_2(k),\mathbb Z)\right)\oplus
\mathfrak{sl}_2(k)\\
&\hspace{31mm}\cong
\ker\!\left(H_1(\mathrm{SL}_2(A),\mathbb Z)\to\mathbb Z/3\right)\oplus
(\mathbb Z/3)^3.
\end{aligned}}
\]
Here \(q=|\kappa(\mathfrak p)|=\ell^f\), and in (ii) \(k=\mathbb F_3\).

</details>

---

<a id="problem-695"></a>
## Problem `695` (Error #183) — `math.KT` · `formula`

- **来源论文**：[Regular exact categories and algebraic K-theory](https://arxiv.org/abs/2504.08488) (`2504.08488v1` · 分类 `math.KT` · 批次 `qa_v9y`)
- **原文定位**：`Lemma 4.22`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `53.2 min (3192s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `166,632` · [下载完整沙盒轨迹 (`traces/problem_0695.jsonl.gz`)](../../traces/problem_0695.jsonl.gz)

### 完整题面 (Problem Statement)

Let $A$ be an associative unital ring that is **regular on the right**, i.e. the only class $\mathcal C$ of right $A$-modules which (i) contains all finitely generated projective right $A$-modules, (ii) is stable under filtered colimits, and (iii) satisfies the two-out-of-three property for short exact sequences (if $0\to X\to Y\to Z\to 0$ is exact and two of $X,Y,Z$ lie in $\mathcal C$, so does the third), is the class of all right $A$-modules. Let $S$ be an $A$-bimodule that is flat as a left $A$-module; write $S^{\otimes q}$ for the $q$-fold tensor product of $S$ over $A$, with $S^{\otimes 0}=A$ and the canonical identifications $S^{\otimes q}\otimes_A S^{\otimes s}\cong S^{\otimes(q+s)}$.

Let $\mathcal A$ be the essentially small exact category of finitely generated projective right $A$-modules (conflations = short exact sequences of right $A$-modules with all terms in $\mathcal A$; such sequences are automatically split), and let $\mathcal A^\vee$ be the abelian category of all right $A$-modules. An $\mathcal A^\vee$-complex is a $\mathbf Z$-graded right $A$-module $X=\bigoplus_i X_i$ with a differential $d$ of degree $-1$ and $d^2=0$; an $\mathcal A$-complex is one with every $X_i$ in $\mathcal A$; a complex is *finite* (bounded) if $X_i=0$ for $|i|$ large. Its homology $H_i(X)=\ker(d:X_i\to X_{i-1})/\operatorname{im}(d:X_{i+1}\to X_i)$ is a right $A$-module; a morphism of complexes (a degree-$0$ map commuting with $d$) is a **homology equivalence** if it induces an isomorphism on $H_i$ for every $i$. The complex $X\otimes_A S^{\otimes q}$ carries the differential $d(x\otimes s)=d(x)\otimes s$.

Let $\Lambda=\bigoplus_{p,q}\Lambda[p,q]$ be a unital associative bigraded differential $\mathbf Z$-algebra, $\Lambda[p,q]$ being its component of bidegree $(p,q)$, whose differential has bidegree $(-1,0)$ with $d^2=0$, and all of whose homogeneous elements have non-negative weight (first degree = degree $\partial_1^\circ$, second = weight $\partial_2^\circ$; thus $\Lambda[p,q]=0$ for $q<0$). For homogeneous $a$ put $\overline a=(-1)^{\partial_1^\circ(a)}a$, so that $d(ab)=d(a)b+\overline a\,d(b)$. For an integer $q$, $J_q(\Lambda)$ denotes the two-sided ideal of $\Lambda$ generated by the homogeneous elements of weight $\ge q$ (so $J_q(\Lambda)=\Lambda$ for $q\le 0$).

A **$(\Lambda,S)$-action** on an $\mathcal A^\vee$-complex $X$ is a family of $A$-linear maps $\Lambda[p,q]\otimes_{\mathbf Z}X\to X\otimes_A S^{\otimes q}$ of degree $p$, written $a\otimes x\mapsto ax$, such that $1.x=x$, $a(bx)=(ab)x$ for $a\in\Lambda[p,q]$, $b\in\Lambda[r,s]$, and $d(ax)=d(a)x+\overline a\,d(x)$. The action is *nilpotent* if for every $x\in X$ there is $n$ with $J_n(\Lambda)x=0$.

Let $\mathcal N il(\Lambda)$ be the category whose objects are finite $\mathcal A$-complexes equipped with a nilpotent $(\Lambda,S)$-action and whose morphisms are the degree-$0$ maps commuting with the differentials and the action. It is an essentially small exact category via the forgetful functor to complexes: a sequence is a conflation exactly when it is a degreewise short exact sequence of $\mathcal A$-modules; its inflations are the morphisms that are degreewise admissible monomorphisms with cokernel again an object of $\mathcal N il(\Lambda)$. For an integer $n>0$, let $\mathcal N il(\Lambda,n)$ be the full subcategory of objects $X$ with $J_n(\Lambda)X=0$; it is a fully exact subcategory, closed under subobjects, quotients and extensions.

Each of $\mathcal N il(\Lambda)$, $\mathcal N il(\Lambda,n)$, and the category $\mathcal A_*$ of finite $\mathcal A$-complexes is regarded as a **Waldhausen category** whose cofibrations are the inflations of the above exact structure and whose weak equivalences are the **homology equivalences** (this structure satisfies the saturation, extension and cylinder axioms). Write $K(-)$ for the Waldhausen algebraic $K$-theory infinite loop space of such a category, and set $K(A):=K(\mathcal A_*)$, identified with the Quillen $K$-theory space of the exact category $\mathcal A$ by the Gillet–Waldhausen theorem (equivalently, one may use Quillen $K$-theory of $\mathcal A$ itself).

The augmentation $\varepsilon:\Lambda\to\mathbf Z$ (the morphism of bigraded differential algebras killing all elements of positive weight) induces a retraction of the exact functor $\mathcal A_*\to\mathcal N il(\Lambda,n)$, $M\mapsto(M,0)$, where $(M,0)$ is $M$ viewed as a complex concentrated in degree $0$ with the trivial action $a.x=\varepsilon(a)x$. Consequently there is a splitting of infinite loop spaces $K(\mathcal N il(\Lambda,n))\simeq K(A)\times Nil(\Lambda,n)$, where $Nil(\Lambda,n)$ is the homotopy cofibre of $K(A)\to K(\mathcal N il(\Lambda,n))$ (a connective infinite loop space, well defined up to homotopy), and one sets $Nil_i(\Lambda,n):=\pi_i(Nil(\Lambda,n))$ for integers $i\ge 0$.

For an integer $k\ge0$, say $\Lambda$ belongs to the class $\mathcal R_k$ if $\Lambda$ is as above and is freely generated as a ring over $\mathbf Z$ by a set $U$ of homogeneous elements (a basis) such that $\partial_1^\circ(x)\ge k$ and $\partial_2^\circ(x)>0$ for all $x\in U$, and for each integer $q$ only finitely many elements of $U$ have weight $q$.

Let $k>0$ be an integer. Determine the **optimal (sharp) vanishing threshold**: the smallest integer $c=c(k)\ge0$ such that $Nil_i(\Lambda,n)=0$ for every integer $i\ge c$, every integer $n>0$, every $\Lambda\in\mathcal R_k$, and every choice of right-regular ring $A$ and $A$-bimodule $S$ flat as a left $A$-module (and such that no smaller $c$ works for all these data). State explicitly, in terms of $k$, the resulting range of integers $i$ for which this vanishing is guaranteed.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
i \ge \max(0,\,2-k)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
c(k)=k+1.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model gives the sharp threshold c(k)=k+1, whereas the reference gives c(k)=max(0,2−k). Thus the correct threshold is 1 for k=1 and 0 for k≥2, so the model’s threshold and claimed optimal range do not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The sharp threshold is shifted by one:

\[
\boxed{c(k)=k+1.}
\]

Equivalently, for every admissible choice of \(A,S,\Lambda,n\),

\[
Nil_i(\Lambda,n)=0 \qquad\text{for all } i\ge k+1
\quad(\text{i.e. for } i>k).
\]

This is best possible: for each \(k>0\) there are examples—e.g. with \(\Lambda=\mathbf Z\langle u\rangle\) generated by one element of bidegree \((k,1)\), \(S=A\), and a suitable right-regular \(A\) of global dimension \(\ge k\)—for which

\[
Nil_k(\Lambda,n)\neq 0.
\]

Thus the vanishing cannot be improved to \(i\ge k\), and the optimal guaranteed range is exactly \(i\ge k+1\).

</details>

---

<a id="problem-856"></a>
## Problem `856` (Error #227) — `math.KT` · `formula`

- **来源论文**：[Trace formula and Levinson's theorem as an index pairing in the presence of resonances](https://arxiv.org/abs/2402.15979) (`2402.15979v1` · 分类 `math.KT, math-ph, math.MP, math.SP` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{thm:high-energy-traces} (label thm:high-energy-traces, Section 4)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_no_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `32.7 min (1960s)` · 轮数 `1` · Shell/Python/Sage 命令 `3` 次 · Output Tokens `102,562` · [下载完整沙盒轨迹 (`traces/problem_0856.jsonl.gz`)](../../traces/problem_0856.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer $n\ge 1$. Let $H_0=-\Delta$ on $L^2(\mathbb{R}^n)$ with domain $H^2(\mathbb{R}^n)$, let $q_1,q_2\in C_c^\infty(\mathbb{R}^n)$ be real-valued, let $V=q_1q_2$ (as a multiplication operator) and $H=H_0+V$, self-adjoint on $H^2(\mathbb{R}^n)$. No sign, smallness or "no bound states" hypothesis on $V$ is imposed. Use the Fourier transform $[\mathcal{F}f](\xi)=(2\pi)^{-n/2}\int_{\mathbb{R}^n}e^{-i\langle x,\xi\rangle}f(x)\,dx$ and the weighted Sobolev spaces $H^{s,t}=\{f\in\mathcal{S}'(\mathbb{R}^n):\|(1+|x|^2)^{t/2}(1-\Delta)^{s/2}f\|_{L^2}<\infty\}$. For $z\in\mathbb{C}\setminus\mathbb{R}$ put $R_0(z)=(H_0-z)^{-1}$; by the limiting absorption principle the boundary values $R_0(\lambda\pm i0)=\lim_{\varepsilon\downarrow 0}R_0(\lambda\pm i\varepsilon)$ exist in $\mathcal{B}(H^{0,t},H^{2,-t})$ for every $t>\tfrac12$ and every $\lambda>0$.

**Traces (conventions).** For $\lambda>0$ each of $q_1R_0(\lambda\pm i0)q_2$ is a bounded operator on $L^2(\mathbb{R}^n)$, so its powers are well defined as bounded operators. For $\ell\ge 1$ set
$$D_\ell(\lambda)=\big(q_1R_0(\lambda+i0)q_2\big)^\ell-\big(q_1R_0(\lambda-i0)q_2\big)^\ell .$$
The individual powers need not be trace class (trace-classness of a single power fails when $2\ell\le n$), but $D_\ell(\lambda)$ is trace class for every $\ell\ge1$ and $\lambda>0$, since $R_0(\lambda+i0)-R_0(\lambda-i0)$ has a smooth kernel and the difference can be telescoped into a sum of products of bounded factors with one such trace-class difference. Throughout, $\mathrm{Tr}\big((q_1R_0(\lambda+i0)q_2)^\ell-(q_1R_0(\lambda-i0)q_2)^\ell\big)$ means $\mathrm{Tr}\,D_\ell(\lambda)$, the trace of this trace-class difference (not a difference of two separately defined traces). For $J\in\mathbb{N}=\{1,2,3,\dots\}$ and $\lambda>0$ define the finite sum
$$S_J(\lambda)=\sum_{\ell=1}^{J}\frac{(-1)^\ell}{\ell}\,\mathrm{Tr}\,D_\ell(\lambda).$$
This is an explicitly defined function of $\lambda>0$; no regularised determinant, logarithm branch or spectral shift function enters its definition.

**Heat-trace coefficients (definition).** Let $\Gamma$ be the Euler gamma function. For $f\in C_c^\infty(\mathbb{R}^n)$ and an integer $m\ge0$ let $f^{(m)}=[H_0,[H_0,\dots,[H_0,f]\dots]]$ ($m$ commutators, $f^{(0)}=f$), a differential operator of order $m$ with smooth compactly supported coefficients. For $k=(k_1,\dots,k_m)\in\mathbb{Z}_{\ge0}^m$ write $|k|=k_1+\dots+k_m$ and
$$C_m(k)=\frac{(|k|+m)!}{k_1!\cdots k_m!\,(k_1+1)(k_1+k_2+2)\cdots(|k|+m)},$$
empty products being $1$ (so $C_0=1$). The composition $V^{(k_1)}\cdots V^{(k_m)}$ (the identity operator when $m=0$) is a differential operator of order at most $|k|$ with smooth compactly supported coefficients, hence is uniquely written as $\sum_{r\in\mathbb{Z}_{\ge0}^n,\,|r|\le|k|}g_{k,r}\,\partial^r$, where $\partial^r=\partial_{x_1}^{r_1}\cdots\partial_{x_n}^{r_n}$ and $g_{k,r}\in C_c^\infty(\mathbb{R}^n)$ (for $m=0$, $g_{\emptyset,0}=1$). Define, for each integer $j\ge1$, the (real) local heat-trace coefficient
$$a_j(n,V)=\sum_{(m,k,r)}\frac{(-i)^{|r|}(-1)^{m+|k|+1}C_m(k)\,\Gamma\!\big(\tfrac{r_1+1}{2}\big)\cdots\Gamma\!\big(\tfrac{r_n+1}{2}\big)}{(2\pi)^n\,(m+1)\,(m+|k|)!}\int_{\mathbb{R}^n}V(x)\,g_{k,r}(x)\,dx,$$
the sum being over all $m\ge0$, $k\in\mathbb{Z}_{\ge0}^m$ and $r\in\mathbb{Z}_{\ge0}^n$ with all $r_i$ even, $|r|\le|k|$ and $m+|k|+1-\tfrac{|r|}{2}=j$; there are finitely many such terms ($m\le j-1$, $|k|\le 2j-2$). These are the local heat invariants of the pair $(H,H_0)$, defined by this formula alone (no eigenvalue or analytic-in-$t$ contributions are included); for instance $a_1=-(4\pi)^{-n/2}\int V$, $a_2=\tfrac12(4\pi)^{-n/2}\int V^2$, $a_3=-\tfrac16(4\pi)^{-n/2}\int\big(V^3+\tfrac12|\nabla V|^2\big)$.

**Problem.** There exist constants $C_j(n,V)\in\mathbb{C}$, $j\ge1$, independent of $\lambda$ and of $J$, uniquely determined by the requirement that for every $J\in\mathbb{N}$,
$$S_J(\lambda)=-\sum_{j=1}^{J}C_j(n,V)\,\lambda^{\frac n2-j}+E_J(\lambda)\qquad(\lambda>0),$$
where $E_J(\lambda):=S_J(\lambda)+\sum_{j=1}^{J}C_j(n,V)\lambda^{\frac n2-j}$ satisfies the asymptotic normalisation $E_J(\lambda)=o\big(\lambda^{\frac n2-J}\big)$ as $\lambda\to\infty$ (this normalisation, imposed for every $J$, pins down the $C_j$ uniquely).

(i) Determine $C_j(n,V)$ explicitly in terms of $a_j(n,V)$ and elementary functions of $n$ and $j$.
(ii) For even $n$, decide whether some of the $C_j(n,V)$ vanish identically in $V$ and, if so, exactly for which indices $j$.
(iii) Give the remainder estimate in the form $E_J(\lambda)=O\big(\lambda^{\frac n2-J-d}\big)$ as $\lambda\to\infty$, specifying the integer $d$ (independent of $n$ and $J$) that the expansion yields.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
C_j(n,V)=\frac{(2\pi i)\,a_j(n,V)}{\Gamma\left(\frac{n}{2}-j+1\right)}\ \text{(all }j\text{ for }n\text{ odd, }j\le \tfrac n2\text{ for }n\text{ even)},\qquad C_j(n,V)=0\ \text{for }n\text{ even and }j>\tfrac n2,\qquad E_J(\lambda)=O\!\left(\lambda^{\frac n2-J-3}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{gathered}
\displaystyle
C_j(n,V)=-\frac{2\pi i}{\Gamma\!\big(\frac n2-j+1\big)}\,a_j(n,V),
\qquad j\ge1,\\[2mm]
\text{where }1/\Gamma\text{ is the entire reciprocal gamma function.}\\[1mm]
\text{If }n\text{ is odd, no }C_j\text{ vanishes identically in }V.\\[1mm]
\text{If }n=2N,\text{ then }C_j(n,V)=0\text{ for all }V
\iff j\ge N+1,\\
\displaystyle C_j(n,V)=-\frac{2\pi i}{(N-j)!}\,a_j(n,V)
\quad(1\le j\le N),\text{ not identically zero in }V.\\[2mm]
\displaystyle
E_J(\lambda)=O\!\left(\lambda^{\frac n2-J-1}\right)
\quad(\lambda\to\infty),\qquad d=1.\\
\text{The value }d=1\text{ is sharp in general; already for }n=1,J=2,\\
\displaystyle
E_2(\lambda)=-\frac{i}{16}\lambda^{-5/2}\int_{\mathbb R}(V')^2\,dx
+O(\lambda^{-7/2}).
\end{gathered}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer has the opposite sign for the nonzero coefficients: the reference gives \(C_j=2\pi i\,a_j/\Gamma(n/2-j+1)\). It also states \(d=1\), whereas the reference requires \(d=3\). The even-dimensional vanishing indices agree, but the full final answer is incorrect.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(1/\Gamma\) mean the entire reciprocal gamma function. I use the telescoped trace throughout, so no individual power of \(q_1R_0(\lambda\pm i0)q_2\) is assigned a trace.

The key free model integral is the following. Put \(L=m+|k|+1\), \(R=|r|\), and \(j=L-R/2\). Then
\[
M_{L,r}(\lambda)
=(2\pi)^{-n}\int_{\mathbb R^n}(i\xi)^r
\Big[(|\xi|^2-\lambda-i0)^{-L}-(|\xi|^2-\lambda+i0)^{-L}\Big]\,d\xi .
\]
For some \(r_i\) odd, this vanishes. For all \(r_i\) even,
\[
M_{L,r}(\lambda)
=
\frac{2\pi i}{(2\pi)^n (L-1)!}\,
\frac{(-i)^R\prod_{\nu=1}^n\Gamma\!\big(\frac{r_\nu+1}{2}\big)}
{\Gamma\!\big(\frac n2-j+1\big)}
\,\lambda^{\frac n2-j}.
\]
When \(n\) is even and \(j>n/2\), this formula gives \(0\), because then the gamma function has a pole; equivalently, one differentiates a polynomial too many times.

Expanding each \(D_\ell\) by telescoping and repeatedly using
\[
R_0(z)f-fR_0(z)=R_0(z)\,[H_0,f]\,R_0(z),
\]
gives the same algebraic summands as in the displayed definition of \(a_j\), with the heat scalar factor replaced by \(M_{L,r}\). Hence, for every fixed \(J\),
\[
S_J(\lambda)
=
\sum_{j=1}^{J}
\frac{2\pi i\,a_j(n,V)}{\Gamma\!\big(\frac n2-j+1\big)}
\,\lambda^{\frac n2-j}
+
O\!\left(\lambda^{\frac n2-J-1}\right).
\]
Comparing with the required normalization
\[
S_J(\lambda)=-\sum_{j=1}^{J}C_j(n,V)\lambda^{\frac n2-j}+E_J(\lambda),
\]
therefore gives the stated constants. The term \(m=j-1,\ k=(0,\dots,0),\ r=0\) in \(a_j\) is
\[
\frac{(-1)^j(4\pi)^{-n/2}}{j!}\int V^j,
\]
so \(a_j\) is not identically zero in \(V\) for any \(j\). Thus the only systematic vanishing comes from the reciprocal gamma factor.

\[
\boxed{
\begin{gathered}
\displaystyle
C_j(n,V)=-\frac{2\pi i}{\Gamma\!\big(\frac n2-j+1\big)}\,a_j(n,V),
\qquad j\ge1,\\[2mm]
\text{where }1/\Gamma\text{ is the entire reciprocal gamma function.}\\[1mm]
\text{If }n\text{ is odd, no }C_j\text{ vanishes identically in }V.\\[1mm]
\text{If }n=2N,\text{ then }C_j(n,V)=0\text{ for all }V
\iff j\ge N+1,\\
\displaystyle C_j(n,V)=-\frac{2\pi i}{(N-j)!}\,a_j(n,V)
\quad(1\le j\le N),\text{ not identically zero in }V.\\[2mm]
\displaystyle
E_J(\lambda)=O\!\left(\lambda^{\frac n2-J-1}\right)
\quad(\lambda\to\infty),\qquad d=1.\\
\text{The value }d=1\text{ is sharp in general; already for }n=1,J=2,\\
\displaystyle
E_2(\lambda)=-\frac{i}{16}\lambda^{-5/2}\int_{\mathbb R}(V')^2\,dx
+O(\lambda^{-7/2}).
\end{gathered}
}
\]

For even \(n=2N\) and \(J\ge N\), the remainder improves to \(O(\lambda^{-M})\) for every \(M\); the uniform integer valid for all \(n,J\) is \(d=1\).

</details>

---
