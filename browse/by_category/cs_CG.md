# `cs.CG` — HY4 (`Hy-dev1016-R2`) 错误题目详单（1 / 1 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#10](#problem-45) | `45` | `other` | [`2301.03321`](https://arxiv.org/abs/2301.03321) | 是 (`True`) | `completed` · 51.8m · 2 cmds |

---

<a id="problem-45"></a>
## Problem `45` (Error #10) — `cs.CG` · `asymptotic_order`

- **来源论文**：[Dimensionality Reduction for Persistent Homology with Gaussian Kernels](https://arxiv.org/abs/2301.03321) (`2301.03321v1` · 分类 `cs.CG, math.GN` · 批次 `qa_extract17`)
- **原文定位**：`Theorem \ref{thm:gauss-kern-dimred}, case (ii)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `51.8 min (3110s)` · 轮数 `1` · Shell/Python/Sage 命令 `2` 次 · Output Tokens `147,577` · [下载完整沙盒轨迹 (`traces/problem_0045.jsonl.gz`)](../../traces/problem_0045.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer $D\ge 2$, a bandwidth $\sigma>0$, parameters $\e,\delta\in(0,1/2]$, and a parameter $r\ge 1$.

**Kernel and kernel distance.** Let $K(x,y)=\exp\pth{-\|x-y\|^2/(2\sigma^2)}$ be the Gaussian kernel on $\R^D$ (with $\|\cdot\|$ the Euclidean norm), and let the associated squared kernel distance be $D_K^2(x,y)=2\pth{1-K(x,y)}$.

**Weights and Gaussian kernel power distance (GKPD).** For a finite set $P\subset\R^D$ with $n=|P|\ge 1$, define the weight of $p\in P$ by
$$w(p)\;=\;-\pth{\frac{1}{n}\sum_{y\in P}D_K^2(p,y)\;-\;\frac{1}{2n^2}\sum_{x,y\in P}D_K^2(x,y)},$$
and the GKPD of a query point $x\in\R^D$ to $P$ by $f_P(x)^2=\min_{p\in P}\pth{D_K^2(x,p)-w(p)}$. Write $\widehat p=(p,w(p))$ and $\widehat P=\{\widehat p: p\in P\}$; an unweighted query point $x$ carries weight $0$, so its power distance to $\widehat p$ is $D_K^2(x,p)-w(p)$.

**Weighted Čech filtration (parameterized by radius, not squared radius).** For a nonempty $\sigma\subseteq P$ set
$$\rad^2(\widehat\sigma)\;=\;\min_{x\in\R^D}\;\max_{p\in\sigma}\pth{D_K^2(x,p)-w(p)},$$
and for $\alpha\ge 0$ define $\check C_\alpha(\widehat P)=\{\emptyset\neq\sigma\subseteq P:\ \rad^2(\widehat\sigma)\le\alpha^2\}$, a simplicial complex; these complexes form the weighted Čech filtration of $\widehat P$ under the GKPD.

**Random Fourier Features (RFF) map.** Let $t$ be an even positive integer, draw $\omega_1,\dots,\omega_{t/2}$ i.i.d. from $\calN(0,\sigma^{-2}I_D)$, and define the (nonlinear) map $f:\R^D\to\R^t$ by
$$f(x)=\sqrt{\tfrac{2}{t}}\Big(\cos\langle\omega_1,x\rangle,\ \sin\langle\omega_1,x\rangle,\ \dots,\ \cos\langle\omega_{t/2},x\rangle,\ \sin\langle\omega_{t/2},x\rangle\Big),$$
so that $\E\|f(x)-f(y)\|^2=D_K^2(x,y)$.

**Image-space filtration with recomputed weights.** In $\R^t$ use the Euclidean distance and recompute the weights from the image points:
$$w_t(p)\;=\;-\pth{\frac{1}{n}\sum_{y\in P}\|f(p)-f(y)\|^2-\frac{1}{2n^2}\sum_{x,y\in P}\|f(x)-f(y)\|^2}.$$
Let $\check C_\alpha(\widehat{f(P)})$ be the weighted Čech filtration of $\{(f(p),w_t(p)):p\in P\}$, i.e. $\sigma\in\check C_\alpha(\widehat{f(P)})$ iff $\min_{z\in\R^t}\max_{p\in\sigma}\pth{\|z-f(p)\|^2-w_t(p)}\le\alpha^2$.

**Guarantee (relative accuracy $\e$).** The two filtrations are required to satisfy, simultaneously for all $\alpha\ge 0$,
$$\check C_{\alpha\sqrt{1-\e}}(\widehat P)\ \subseteq\ \check C_{\alpha}(\widehat{f(P)})\ \subseteq\ \check C_{\alpha\sqrt{1+\e}}(\widehat P),$$
equivalently they are multiplicatively $\pth{(1-\e)^{-1}+o(1)}$-interleaved, where multiplicative $\beta$-interleaving of filtrations $(G_\alpha),(H_\alpha)$ means $G_{\alpha/\beta}\subseteq H_\alpha\subseteq G_{\alpha\beta}$ for all $\alpha$.

**Problem.** Let $P\subset\R^D$ be an arbitrary finite point set, of any cardinality $n$, whose Euclidean diameter is at most $r\sigma$. Determine the asymptotic target dimension $t$ — stated as a big-$\Omega$ lower bound on the number of RFF dimensions that suffices — for which the guarantee above holds with probability at least $1-\delta$ over the draw of $\omega_1,\dots,\omega_{t/2}$ only ($P$ is fixed before the draw, but the bound must be valid for every such $P$ and every cardinality $n$).

**Required form of the answer.** Give a single expression in $\Omega(\cdot)$-notation, written in terms of the parameters of the setup, with every factor and the complete argument of each logarithm displayed explicitly: no dependence may be suppressed inside $O$, $\Theta$, $o(1)$ or "up to log factors", and no auxiliary quantities may be introduced. The expression must not involve $n$ (the guarantee is required to be cardinality-independent) and must not involve $\sigma$, since the entire setup is invariant under the rescaling $(P,\sigma)\mapsto(\lambda P,\lambda\sigma)$, $\lambda>0$. Two expressions differing only by absolute constant factors (multiplying the whole bound, or multiplying/dividing the argument of a logarithm) count as the same answer.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\Omega\pth{D\e^{-2}\log (Dr/\e\delta)}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\text{No such finite }t\text{ exists in general; hence no expression of the required }\Omega(\cdot)\text{ form exists.}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer states that no finite target dimension exists, which does not match the authoritative reference bound \(\Omega\!\left(D\epsilon^{-2}\log\!\left(\frac{Dr}{\epsilon\delta}\right)\right)\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The requested bound cannot exist on the stated parameter range. Normalize \(\sigma=1\) and take \(P=\{p,q\}\) with \(d=\|p-q\|\le r\). Put
\[
L=2(1-e^{-d^2/2}),\qquad M=2(1-e^{-d^2/8}),\qquad
\widetilde L=\|f(p)-f(q)\|^2.
\]
For \(n=2\), both weights equal \(-L/4\) in the original and \(-\widetilde L/4\) in the image. Hence
\[
\rad^2(\{p,q\})=M+\frac L4,\qquad
\rad^2(\{f(p),f(q)\})=\frac{\widetilde L}{2}.
\]
The vertex and edge inclusions force, respectively,
\[
\frac{L}{1+\e}\le\widetilde L\le\frac{L}{1-\e},
\qquad
\frac{2\rad^2(\{p,q\})}{1+\e}\le\widetilde L
\le\frac{2\rad^2(\{p,q\})}{1-\e}.
\]
Defining
\[
K_d=\frac{2\rad^2(\{p,q\})}{L}
=\frac12+\frac{2}{1+x+x^2+x^3},\qquad x=e^{-d^2/8}>0,
\]
these conditions are incompatible unless
\[
K_d\le\frac{1+\e}{1-\e}
\quad\Longleftrightarrow\quad
\e\ge\frac{4-(1+x+x^2+x^3)}{4+3(1+x+x^2+x^3)}.
\]
For every \(r\ge1\), \(K_r>1\), so sufficiently small permitted \(\e\) violates this condition. Concretely, \(r=3,\e=1/4\) gives \(K_3\approx1.866>5/3\), so no realization of \(\widetilde L\)—and thus no \(t\)—works already for two points.

Therefore the premises demanding a finite asymptotic expression are inconsistent:

\[
\boxed{\text{No such finite }t\text{ exists in general; hence no expression of the required }\Omega(\cdot)\text{ form exists.}}
\]

</details>

---
