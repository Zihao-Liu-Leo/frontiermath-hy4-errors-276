# `quant-ph` — HY4 (`Hy-dev1016-R2`) 错误题目详单（3 / 12 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#27](#problem-122) | `122` | `other` | [`2404.08172`](https://arxiv.org/abs/2404.08172) | 是 (`True`) | `completed` · 16.5m · 0 cmds |
| [#133](#problem-531) | `531` | `other` | [`2407.13950`](https://arxiv.org/abs/2407.13950) | 是 (`True`) | `completed` · 3.1m · 0 cmds |
| [#159](#problem-614) | `614` | `other` | [`2608.06235`](https://arxiv.org/abs/2608.06235) | 否 (`False`) | `completed` · 76.3m · 22 cmds |

---

<a id="problem-122"></a>
## Problem `122` (Error #27) — `quant-ph` · `formula`

- **来源论文**：[Optimal Universal Quantum Encoding for Statistical Inference](https://arxiv.org/abs/2404.08172) (`2404.08172v1` · 分类 `quant-ph, cs.LG, eess.SP, math.ST, stat.TH` · 批次 `qa_v9y`)
- **原文定位**：`Corollary 1 (label cor:stats_inference)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `16.5 min (988s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `44,504` · [下载完整沙盒轨迹 (`traces/problem_0122.jsonl.gz`)](../../traces/problem_0122.jsonl.gz)

### 完整题面 (Problem Statement)

Let $X$ and $Z$ be jointly distributed discrete random variables with finite supports $\mathcal{X}$ and $\mathcal{Z}$ and an arbitrary joint law (no assumption that $Z$ is a function of $X$); write $p(x)=\mathbb{P}\{X=x\}$, and let $\mathcal{X}$ be exactly the support of $X$, so $p(x)>0$ for every $x\in\mathcal{X}$. An inference procedure must guess $Z$ (producing $\widehat{Z}\in\mathcal{Z}$) with access only to $X$ and to the joint law, never to the realization of $Z$. Consider the following quantum procedure $(\mathcal{R},\mathcal{N},\mathcal{F},\gamma)$:

1. Encoding: fix a finite-dimensional Hilbert space $\mathcal{H}$ (the input space of the procedure) and an ensemble $\mathcal{R}=\{\rho^x\}_{x\in\mathcal{X}}$ of density operators (positive semi-definite, unit-trace linear operators) on $\mathcal{H}$; on the event $X=x$, the state $\rho^x$ is prepared.
2. Processing: an arbitrary quantum channel, i.e. a completely positive trace-preserving map $\mathcal{N}:\mathcal{S}(\mathcal{H})\to\mathcal{S}(\mathcal{H}')$, where $\mathcal{H}'$ is an arbitrary finite-dimensional Hilbert space whose dimension may differ from $\dim(\mathcal{H})$.
3. Measurement: an arbitrary POVM $\mathcal{F}=\{F_y\}_{y\in\mathcal{Y}}$ on $\mathcal{H}'$ with an arbitrary finite outcome set $\mathcal{Y}$ ($F_y\succeq0$, $\sum_{y\in\mathcal{Y}}F_y=I$), giving outcome $Y$ with $\mathbb{P}\{Y=y\mid X=x\}=\operatorname{tr}(F_y\,\mathcal{N}(\rho^x))$.
4. Classical post-processing: an arbitrary stochastic map $\gamma_{zy}=\mathbb{P}\{\widehat{Z}=z\mid Y=y\}$, $z\in\mathcal{Z}$, $y\in\mathcal{Y}$, producing $\widehat{Z}$. Hence $Z-X-Y-\widehat{Z}$ is a Markov chain.

The accuracy of the procedure is $\mathbb{P}\{\widehat{Z}=Z\}$. Define the maximal quantum leakage of the encoding ensemble by
$$\mathcal{Q}(X\to A)_{\rho}=\sup_{\{F_y\}_{y\in\mathcal{Y}}}\log_2\Big(\sum_{y\in\mathcal{Y}}\max_{x\in\mathcal{X}}\operatorname{tr}(\rho^x F_y)\Big),$$
the supremum being over all POVMs on $\mathcal{H}$ with arbitrary finite outcome sets. You may use as known that every procedure of the above form satisfies
$$\mathbb{P}\{\widehat{Z}=Z\}\le \max_{z\in\mathcal{Z}}\mathbb{P}\{Z=z\}\cdot\mathcal{Q}(X\to A)_{\rho}.$$

Task: bound $\mathcal{Q}(X\to A)_{\rho}$ from above using only the following two ingredients — (i) the number of encoded input symbols $|\mathcal{X}|$, and (ii) the largest number of POVM outcomes on $\mathcal{H}$ that ever needs to be considered, i.e. the maximal cardinality of an extremal POVM on $\mathcal{H}$ — and combine the two resulting estimates in the strongest possible way. State the resulting upper bound on the accuracy $\mathbb{P}\{\widehat{Z}=Z\}$ as an explicit closed-form expression involving only $\max_{z\in\mathcal{Z}}\mathbb{P}\{Z=z\}$, $|\mathcal{X}|$ and $\dim(\mathcal{H})$ (the input-space dimension). The bound must hold universally: for every joint law of $(X,Z)$, every encoding ensemble on $\mathcal{H}$, every channel $\mathcal{N}$ (and every output dimension $\dim(\mathcal{H}')$), every POVM and every classical post-processing. All logarithms are base 2.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\max_{z\in\mathcal{Z}}\mathbb{P}\{Z=z\}\cdot\min\{\log_2(|\mathcal{X}|),\,2\log_2(\dim(\mathcal{H}))\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
\mathbb P\{\widehat Z=Z\}
\le
\min\!\left\{1,\,
\Bigl(\max_z\mathbb P\{Z=z\}\Bigr)
\min\!\left\{|\mathcal X|,\,(\dim\mathcal H)^2\right\}
\right\}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final bound uses the factor \(\min\{|\mathcal X|,(\dim\mathcal H)^2\}\), with a probability cap, while the reference uses \(\min\{\log_2|\mathcal X|,2\log_2\dim\mathcal H\}\). These expressions are not mathematically equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

There is a necessary correction: with \(\mathcal Q\) defined **logarithmically**, the accuracy bound used in the question must involve \(2^{\mathcal Q}\), not \(\mathcal Q\). Indeed, for \(X=Z\) uniform on two symbols encoded in orthogonal states, the displayed inequality would read \(1\le \tfrac12\), which is false.

Let
\[
n:=|\mathcal X|,\qquad d:=\dim\mathcal H,\qquad
\Pi_Z:=\max_{z\in\mathcal Z}\mathbb P\{Z=z\}.
\]

For a POVM \(\mathbf F=\{F_y\}\), define
\[
\Phi(\mathbf F):=\sum_y\max_x\operatorname{tr}(\rho^xF_y).
\]
For each fixed outcome set, \(\Phi\) is convex in \(\mathbf F\). Hence, by decomposing into extremal POVMs, its supremum is attained among extremal POVMs. If \(\mathbf E\) is extremal, its nonzero effects are linearly independent; otherwise a relation \(\sum_y c_yE_y=0\) yields the two distinct POVMs
\[
E_y^\pm=(1\pm\varepsilon c_y)E_y
\]
for sufficiently small \(\varepsilon>0\). Thus an extremal POVM has at most
\[
\dim_{\mathbb R}\operatorname{Herm}(\mathcal H)=d^2
\]
nonzero outcomes. This bound \(d^2\) is sharp: a generic Weyl–Heisenberg orbit gives \(d^2\) linearly independent rank-one effects.

For such an extremal POVM with \(m\le d^2\) nonzero outcomes,
\[
\Phi(\mathbf E)
 \le \sum_y\sum_x\operatorname{tr}(\rho^xE_y)
 = \sum_x\operatorname{tr}\rho^x=n,
\]
and also
\[
\Phi(\mathbf E)\le\sum_y1=m\le d^2.
\]
Therefore the strongest combination of these two cardinality estimates is
\[
\mathcal Q(X\to A)_\rho
 \le \log_2\min\{n,d^2\}.
\]

Moreover, directly from Bayes’ rule and the Markov chain,
\[
\mathbb P\{\widehat Z=Z\}
 \le \Pi_Z\sum_y\max_x\mathbb P\{Y=y\mid X=x\}
 \le \Pi_Z\,2^{\mathcal Q(X\to A)_\rho},
\]
where \(\{\mathcal N^\dagger(F_y)\}\) is a POVM on \(\mathcal H\). Consequently,
\[
\boxed{\displaystyle
\mathbb P\{\widehat Z=Z\}
\le
\min\!\left\{1,\,
\Bigl(\max_z\mathbb P\{Z=z\}\Bigr)
\min\!\left\{|\mathcal X|,\,(\dim\mathcal H)^2\right\}
\right\}.}
\]
Without the harmless probability cap, the leakage-derived estimate is \(\Pi_Z\min\{|\mathcal X|,d^2\}\).

</details>

---

<a id="problem-531"></a>
## Problem `531` (Error #133) — `quant-ph` · `formula`

- **来源论文**：[A time-parallel multiple-shooting method for large-scale quantum optimal control](https://arxiv.org/abs/2407.13950) (`2407.13950v1` · 分类 `quant-ph, math-ph, math.MP` · 批次 `qa_v9y`)
- **原文定位**：`Eq. \eqref{eq_dP-dW} (Section 3.1, derived in Appendix B)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `3.1 min (184s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `9,587` · [下载完整沙盒轨迹 (`traces/problem_0531.jsonl.gz`)](../../traces/problem_0531.jsonl.gz)

### 完整题面 (Problem Statement)

Consider the multiple-shooting quantum optimal control penalty objective ${\cal P}(\alpha,W^1,\dots,W^{M-1})={\cal J}_{\cal V}(U^M(t_M))+\frac{\mu}{2}\sum_{m=1}^{M-1}\|U^m(t_m)-W^m\|_F^2$, where ${\cal J}_{\cal V}(U)=\frac1n\|U\|_F^2-\frac1{n^2}|\mathrm{tr}({\cal V}^\dagger U)|^2$ with ${\cal V}$ unitary in $\mathbb{C}^{n\times n}$, $\mu>0$, and $U^m(t)=S^m(t)W^{m-1}$ solves $\dot U^m+iH(t;\alpha)U^m=0$ on $(t_{m-1},t_m]$ with $U^m(t_{m-1})=W^{m-1}$, $W^0=I$. In each window the adjoint state $\Lambda^m(t)$ solves $\dot\Lambda^m+iH(t;\alpha)\Lambda^m=0$ backwards from the terminal data $\Lambda^m(t_m)=\frac{\mu}{2}(W^m-U^m(t_m))$ for $m=1,\dots,M-1$ and $\Lambda^M(t_M)=\frac{1}{n^2}(\langle{\cal V},U^M(t_M)\rangle_F{\cal V}-nU^M(t_M))$. Decompose complex matrices into real and imaginary parts, $W^m_r=\mathrm{Re}(W^m)$, $W^m_i=\mathrm{Im}(W^m)$, and likewise $U^m_x$, $\Lambda^m_x$ for $x\in\{r,i\}$. Give the closed-form expression, valid uniformly for all $m=1,\dots,M-1$ and both $x=r$ and $x=i$, for $\partial{\cal P}/\partial W^m_x$ that requires no additional differential-equation solves (express it using $\mu$, $W^m_x$, $U^m_x:=U^m_x(t_m)$ and the adjoint state of the neighbouring window evaluated at $t_m$).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\frac{\partial {\cal P}}{\partial W^{m}_{x}} = \mu\left(W^{m}_x - U^{m}_x\right) - \Lambda^{m+1}_x(t_m)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\frac{\partial\mathcal P}{\partial W_x^m}
=
\mu\!\left(W_x^m-U_x^m(t_m)\right)
-2\Lambda_x^{m+1}(t_m),
\qquad
m=1,\ldots,M-1,\quad x\in\{r,i\}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer has \(-2\Lambda_x^{m+1}(t_m)\), while the reference has \(-\Lambda_x^{m+1}(t_m)\). This factor-of-two difference makes the final answer incorrect.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\langle A,B\rangle_F=\operatorname{tr}(A^\dagger B)\). For either terminal cost, the given adjoint data satisfies
\[
\delta C^{m+1}
=-2\operatorname{Re}\!\left\langle
\Lambda^{m+1}(t_{m+1}),\delta U^{m+1}(t_{m+1})
\right\rangle_F .
\]
Since \(\Lambda^{m+1}\) and \(\delta U^{m+1}\) satisfy the same Schrödinger equation and \(H^\dagger=H\),
\[
\langle \Lambda^{m+1}(t),\delta U^{m+1}(t)\rangle_F
\]
is constant in \(t\). Meanwhile, \(W^m\) also enters the preceding penalty directly, giving
\(\mu(W_x^m-U_x^m)\). Therefore, using the already computed left-end value of the neighbouring adjoint,
\[
\boxed{
\frac{\partial\mathcal P}{\partial W_x^m}
=
\mu\!\left(W_x^m-U_x^m(t_m)\right)
-2\Lambda_x^{m+1}(t_m),
\qquad
m=1,\ldots,M-1,\quad x\in\{r,i\}.
}
\]
Here \(\Lambda^{m+1}(t_m)\) is the backward-solved adjoint from \(t_{m+1}\) to \(t_m\); in particular, the formula also applies at \(m=M-1\) with \(\Lambda^{M+1}\) replaced by \(\Lambda^M\). Equivalently,
\[
\frac{\partial\mathcal P}{\partial W_x^m}
=2\Lambda_x^m(t_m)-2\Lambda_x^{m+1}(t_m).
\]

</details>

---

<a id="problem-614"></a>
## Problem `614` (Error #159) — `quant-ph` · `number`

- **来源论文**：[Global vs. Product Observables in Bipartite Quantum Systems: The Sharp Bound](https://arxiv.org/abs/2608.06235) (`2608.06235v1` · 分类 `quant-ph, math.FA` · 批次 `qgen39_v9z`)
- **原文定位**：`Theorem 1.1 (label thm:main), equations (1.2)-(1.3)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `76.3 min (4579s)` · 轮数 `1` · Shell/Python/Sage 命令 `22` 次 · Output Tokens `175,485` · [下载完整沙盒轨迹 (`traces/problem_0614.jsonl.gz`)](../../traces/problem_0614.jsonl.gz)

### 完整题面 (Problem Statement)

Let $M_k$ be the algebra of complex $k\times k$ matrices, identify $M_n\otimes M_m$ with $M_{nm}$, and use unnormalized traces. For $z\in M_n\otimes M_m$ define the trace norm $\|z\|_1=\sup_{\|y\|_\infty\le 1}|\mathrm{tr}(yz)|$ (supremum over all $y\in M_{nm}$ with operator norm at most 1) and the injective tensor norm associated with the trace norms on the two factors, $\|z\|_\varepsilon=\sup_{\|a\otimes b\|_\infty\le 1}|\mathrm{tr}((a\otimes b)z)|$ (supremum over product operators, $a\in M_n$, $b\in M_m$). Set $C_{n,m}=\sup_{0\ne z\in M_n\otimes M_m}\|z\|_1/\|z\|_\varepsilon$. Determine the exact value of $\lim_{n\to\infty}\sup_{m\ge 1} C_{n,m}/\min\{n,m\}$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\sqrt{2}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
1
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(1\), which does not match the authoritative ground-truth answer \(\sqrt{2}\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

By trace duality, with \(\|\cdot\|_\pi\) denoting the projective tensor norm of the operator-norm factors,
\[
C_{n,m}=\sup_{x\ne0}\frac{\|x\|_\pi}{\|x\|_\infty}.
\]
The sharp Varopoulos–Haagerup inequality for matrix algebras gives
\[
\|x\|_\pi\le \min\{n,m\}\,\|x\|_\infty ,
\]
hence \(C_{n,m}\le \min\{n,m\}\).

For the reverse inequality, assuming \(m\ge n\), take the embedded flip
\[
F=\sum_{i,j=1}^n E_{ij}\otimes \widetilde E_{ji}\in M_n\otimes M_m .
\]
Then \(F\) is a partial isometry of rank \(n^2\), so \(\|F\|_1=n^2\). Also
\[
\operatorname{tr}\bigl((a\otimes b)F\bigr)=\operatorname{tr}(a\,b_0),
\]
where \(b_0\) is the upper-left \(n\times n\) compression of \(b\); this gives \(\|F\|_\varepsilon=n\), attained at \(a=I_n\), \(b_0=I_n\). Thus \(C_{n,m}\ge n\). By symmetry, \(C_{n,m}\ge\min\{n,m\}\) in general.

Therefore \(C_{n,m}=\min\{n,m\}\), and so
\[
\lim_{n\to\infty}\sup_{m\ge1}\frac{C_{n,m}}{\min\{n,m\}}=1.
\]

\[
\boxed{1}
\]

</details>

---
