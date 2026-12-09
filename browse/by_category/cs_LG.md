# `cs.LG` — HY4 (`Hy-dev1016-R2`) 错误题目详单（9 / 12 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#5](#problem-26) | `26` | `unknown` | [`2311.07498`](https://arxiv.org/abs/2311.07498) | 否 (`False`) | `completed` · 10.9m · 1 cmds |
| [#26](#problem-121) | `121` | `other` | [`2606.26705`](https://arxiv.org/abs/2606.26705) | 否 (`False`) | `completed` · 33.2m · 0 cmds |
| [#41](#problem-203) | `203` | `unknown` | [`2501.08040`](https://arxiv.org/abs/2501.08040) | 否 (`False`) | `completed` · 15.9m · 1 cmds |
| [#65](#problem-286) | `286` | `unknown` | [`2412.01936`](https://arxiv.org/abs/2412.01936) | 否 (`False`) | `completed` · 5.5m · 0 cmds |
| [#86](#problem-369) | `369` | `unknown` | [`2410.10679`](https://arxiv.org/abs/2410.10679) | 否 (`False`) | `completed` · 6.5m · 0 cmds |
| [#107](#problem-448) | `448` | `other` | [`2608.26288`](https://arxiv.org/abs/2608.26288) | 是 (`True`) | `completed` · 31.5m · 1 cmds |
| [#132](#problem-530) | `530` | `other` | [`2605.04046`](https://arxiv.org/abs/2605.04046) | 是 (`True`) | `completed` · 4.9m · 0 cmds |
| [#184](#problem-696) | `696` | `other` | [`2506.11336`](https://arxiv.org/abs/2506.11336) | 是 (`True`) | `completed` · 20.7m · 1 cmds |
| [#254](#problem-940) | `940` | `other` | [`2412.13754`](https://arxiv.org/abs/2412.13754) | 否 (`False`) | `completed` · 33.5m · 1 cmds |

---

<a id="problem-26"></a>
## Problem `26` (Error #5) — `cs.LG` · `formula`

- **来源论文**：[Reducing the Need for Backpropagation and Discovering Better Optima With Explicit Optimizations of Neural Networks](https://arxiv.org/abs/2311.07498) (`2311.07498v1` · 分类 `cs.LG, math.PR, physics.data-an, stat.ML` · 批次 `hard42_new`)
- **原文定位**：`Theorem and Eq. (eq:solution) in Sec. 2.1, proved in Appendix A (Proof of explicit feed-forward optimization, stationarity of Upsilon and the proportionality w_i ∝ f_i^{(1-K)/K}); combined with the noise model Eq. (eq:noise) in Sec. 3.1.1 and the Sum featurization / co-occurrence definition in Sec. 3.1.2 and Eq. (eq:comat)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `10.9 min (654s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `34,255` · [下载完整沙盒轨迹 (`traces/problem_0026.jsonl.gz`)](../../traces/problem_0026.jsonl.gz)

### 完整题面 (Problem Statement)

Compute, in closed form, the paper's explicit (backpropagation-free) decoder for the noise-densified single-layer **Sum** language model, expressed purely in terms of corpus context counts.

Conventions and hypotheses. Fix integers N >= 2, M >= 1, K >= 1. Vocabulary {1,...,N} with a distinguished padding index pad. A corpus is a target-index sequence i in {1,...,N}^M, extended by i_t := pad for every t <= 0. Targets: Y in {0,1}^{M x N} with Y_{m,:} equal to the standard basis row vector e^{(i_m)}; token counts f_i := sum_{m=1}^M Y_{m,i} (so sum_i f_i = M); assume 1 <= f_i <= M-1 for every i. All logs are natural.

Embedding (noise model). Start from the identity embedding E^{(0)} = I_N. Let ebar := (1/M) sum_{n=1}^N f_n e^{(n)} in R^N, p := (1 - ebar)/||1 - ebar||_1 (entrywise), q_n := f_n/(f_n+1), and finalize E_{n,:} := q_n e^{(n)} + (1 - q_n) p for every n.

Features (Sum, radius K). X_{m,k,:} := E_{i_{m-k},:} for k = 1,...,K, and H_{m,:} := sum_{k=1}^K X_{m,k,:} in R^{1 x N} (so D = N, H >= 0 entrywise, and ||H_{m,:}||_1 = K).

Model and loss. U in R^{N x N}, Yhat_{m,:} := softmax(H_{m,:} U), L(U) := -sum_{m=1}^M log Yhat_{m,i_m}. Generalized co-occurrences: F := H^T Y, i.e. F_{j,i} = sum_{m=1}^M H_{m,j} Y_{m,i}.

Definition of the explicit solution to be computed. Restrict to decoders of the form U_{j,i} = log(w_i F_{j,i}) with column weights w_i > 0, and fix the weights by the stationarity condition dL/dw_i = 0 for all i, evaluated under the paper's two approximations: writing G_{m,i} := (prod_{d=1}^N F_{d,i}^{H_{m,d}})^{1/K}, (i) after differentiating, the softmax normalizer sum_{n=1}^N w_n^K G_{m,n}^K is replaced by a constant c independent of m; (ii) the K-power mean <<G_i>> := ((1/M) sum_{m=1}^M G_{m,i}^K)^{1/K} equals kappa * f_i with kappa independent of i. Fix the remaining free global scale by requiring each w_i to be exactly a power of f_i (no extra multiplicative constant).

Corpus statistic. Define the radius-K context counts B_{j,i} := sum_{k=1}^K #{ m in {1,...,M} : i_{m-k} = j and i_m = i }.

Task. Give one closed-form expression for U_{j,i}, valid for all j,i, using only K, M, N, the counts f and B, and elementary functions. The column-normalization term must be evaluated exactly (no unevaluated sum over the feature dimension d), and the symbols E, q, p, F, H, G, w, c, kappa must not appear.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
U_{j,i} = \ln\left[\frac{f_j\,B_{j,i}}{f_j+1} + \frac{M-f_j}{M(N-1)}\sum_{n=1}^{N}\frac{B_{n,i}}{f_n+1}\right] - \frac{K-1}{K}\,\ln\!\left(K f_i\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
U_{j,i}
=
\log\!\left[
f_i^{\frac{1}{K}-1}
\left(
\frac{f_j}{f_j+1}B_{j,i}
+
\frac{M-f_j}{M(N-1)}
\sum_{\ell=1}^{N}\frac{B_{\ell,i}}{f_\ell+1}
\right)
\right].
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model omits the reference’s additive term \(-\frac{K-1}{K}\ln K\). Its answer agrees when \(K=1\), but is not equivalent for general \(K\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The stationarity calculation gives the column multiplier \(f_i^{1/K-1}\) after discarding the free global scale. The \(L_1\) normalization of the noise vector is exactly \(N-1\), so a raw context occurrence of token \(\ell\) contributes to feature coordinate \(j\) the amount
\[
\frac{f_j}{f_j+1}\mathbf 1_{\{\ell=j\}}
+
\frac{1}{f_\ell+1}\frac{M-f_j}{M(N-1)}.
\]
Summing this against the counts \(B_{\ell,i}\) gives the required dense co-occurrence. Thus, for all \(j,i\),
\[
\boxed{
U_{j,i}
=
\log\!\left[
f_i^{\frac{1}{K}-1}
\left(
\frac{f_j}{f_j+1}B_{j,i}
+
\frac{M-f_j}{M(N-1)}
\sum_{\ell=1}^{N}\frac{B_{\ell,i}}{f_\ell+1}
\right)
\right].
}
\]

</details>

---

<a id="problem-121"></a>
## Problem `121` (Error #26) — `cs.LG` · `tuple`

- **来源论文**：[Algorithmic Foundations of Deep Learning: Complexity-Theoretic Rates and a Characterization of Universal Approximation](https://arxiv.org/abs/2606.26705) (`2606.26705v1` · 分类 `cs.LG, cs.AI, cs.LO, cs.NA, math.NA` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{thrm:Besov_cube_Lp_ANN} ($L^p$-Approximation of Besov Functions)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `33.2 min (1990s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `95,485` · [下载完整沙盒轨迹 (`traces/problem_0121.jsonl.gz`)](../../traces/problem_0121.jsonl.gz)

### 完整题面 (Problem Statement)

**Conventions and definitions (all are in force below).**

*1. Tameness.* A *structure expanding the real field* is a family $\mathcal S=(S_n)_{n\ge1}$, where each $S_n$ is a collection of subsets of $\mathbb R^n$ such that: every algebraic subset of $\mathbb R^n$ lies in $S_n$; each $S_n$ is a Boolean subalgebra of $\mathcal P(\mathbb R^n)$; $A\in S_m, B\in S_n\Rightarrow A\times B\in S_{m+n}$; and $S_{n+m}$ is closed under the projection onto the first $n$ coordinates. The structure is *o-minimal* if every element of $S_1$ is a finite union of points and open intervals. A map $g:A\to\mathbb R^p$, $A\subseteq\mathbb R^n$, is *definable in $\mathcal S$* if its graph belongs to $S_{n+p}$. Throughout, $\mathcal S$ is a fixed o-minimal expansion of $(\mathbb R,+,\times,0,1,\le)$ and "definable" means definable in $\mathcal S$. A definable $g:\mathbb R^n\to\mathbb R$ is *piecewise linear* if there is a finite partition of $\mathbb R^n$ into definable sets on each of which $g$ is affine (the pieces need not be polyhedral).

*2. Dictionary of nonlinearities.* Let $\mathcal A\subseteq\bigcup_{n\ge1}C(\mathbb R^n,\mathbb R)$ be a family of continuous **scalar-valued** functions on Euclidean spaces of arbitrary finite dimension (multivariate arguments are allowed), such that:
(i) every $f\in\mathcal A$ is definable in $\mathcal S$;
(ii) *(parallelizability / closure under concatenation)* for every $K\in\mathbb N_+$ and $f_1,\dots,f_K\in\mathcal A$ with $f_k:\mathbb R^{n_k}\to\mathbb R$, there exist $f^{\parallel:1},\dots,f^{\parallel:K}\in\mathcal A$, $f^{\parallel:j}:\mathbb R^{\sum_k n_k}\to\mathbb R$, with $\big(f^{\parallel:j}(x_1,\dots,x_K)\big)_{j=1}^K=\big(f_1(x_1),\dots,f_K(x_K)\big)$ for all $x_k\in\mathbb R^{n_k}$;
(iii) some $f\in\mathcal A$ is **not** piecewise linear.
Such an $\mathcal A$ is called *admissible*. No further structure of $\mathcal A$ may be assumed (in particular $\mathcal A$ need not contain the identity or any affine map, and no specific activation such as $x\mapsto x^2$ or $\mathrm{ReLU}$ is assumed to be present).

*3. Networks and their complexity.* For $d_{\mathrm{in}},d_{\mathrm{out}}\in\mathbb N_+$, a map $F:\mathbb R^{d_{\mathrm{in}}}\to\mathbb R^{d_{\mathrm{out}}}$ is an *$\mathcal A$NN* if it admits a representation
$$F(x)=A^{(L+1)}x^{(L+1)}+b^{(L+1)},\qquad x^{(l+1)}=\big[\varsigma^{(l,i)}\big(A^{(l)}x^{(l)}+b^{(l)}\big)\big]_{i=1}^{d_{l+1}}\ (l=0,\dots,L),\qquad x^{(0)}=x,$$
where $L\in\mathbb N$, $d_0=d_{\mathrm{in}}$, $d_1,\dots,d_{L+1}\in\mathbb N_+$, $d_{L+1}=d_{\mathrm{out}}$, $A^{(l)},b^{(l)}$ are real matrices/vectors of the matching sizes, and each $\varsigma^{(l,i)}:\mathbb R^{d_{l+1}}\to\mathbb R$ belongs to $\mathcal A$ (one dictionary element per neuron; it may depend on all coordinates of its layer). Every affine map is regarded as an $\mathcal A$NN with $L=0$. For a given representation define
$$\text{depth}=L\ (\text{number of hidden layers}),\qquad \text{width}=\max_{1\le l\le L}d_l\quad(\max\{d_{\mathrm{in}},d_{\mathrm{out}}\}\text{ if }L=0),$$
$$\text{size}=\#\{\text{non-zero entries among all }A^{(l)},b^{(l)},\ l=0,\dots,L+1\},$$
so the input and output affine maps contribute to the size but not to the depth; the depth, width and size of a map $F$ are understood as those of the representation being exhibited. Weights are arbitrary real numbers; no bit-precision, conditioning or training cost is counted.

*4. Domains.* An open set $\mathcal X\subseteq\mathbb R^d$ is an *$(\varepsilon_{\mathcal X},\delta_{\mathcal X})$-domain* (locally uniform domain) if there are $\varepsilon_{\mathcal X},\delta_{\mathcal X}>0$ and $C_0\ge1$ such that for all $x,y\in\mathcal X$ with $\|x-y\|\le\delta_{\mathcal X}$ there is a rectifiable curve $\gamma:[0,1]\to\mathcal X$ with $\gamma(0)=x$, $\gamma(1)=y$, of length at most $C_0\|x-y\|$, and
$$\inf_{u\in\partial\mathcal X}\|\gamma(t)-u\|\ \ge\ \varepsilon_{\mathcal X}\min\{\|\gamma(t)-x\|,\|\gamma(t)-y\|\}\qquad\text{for all }t\in[0,1].$$

*5. Besov spaces via $r$-th differences.* Let $d\in\mathbb N_+$, $1\le p<\infty$, $0<q<\infty$, $s>0$, and let $r\in\mathbb N_+$ satisfy $r\ge2$ and $s<\min\{r,\,r-1+\tfrac1p\}$. For $h\in\mathbb R^d$ put $\Delta_h^r f(x)=\sum_{j=0}^r(-1)^j\binom rj f(x+jh)$ and $\mathcal X_{h,r}=\{x\in\mathcal X:\ x+jh\in\mathcal X\text{ for }j=0,\dots,r\}$. Set
$$\omega_{r,\mathcal X}(f,t)_p=\sup_{0<\|h\|_2\le t}\Big(\int_{\mathcal X_{h,r}}|\Delta_h^r f(x)|^p\,dx\Big)^{1/p},\qquad
\|f\|_{B^s_{p,q}(\mathcal X)}=\Big(\int_0^\infty \omega_{r,\mathcal X}(f,t)_p^q\,t^{-qs-1}\,dt\Big)^{1/q}+\|f\|_{L^p(\mathcal X)},$$
and $B^s_{p,q}(\mathcal X)=\{f\in L^p(\mathcal X):\|f\|_{B^s_{p,q}(\mathcal X)}<\infty\}$ (the same order $r$ is used in the differences and in the hypotheses above).

**Problem.** Fix $d,p,q,s,r$ as in 5 and let $\mathcal X\subseteq(0,1)^d$ be a bounded $(\varepsilon_{\mathcal X},\delta_{\mathcal X})$-domain with geometric constants $\varepsilon_{\mathcal X},\delta_{\mathcal X},C_0$. It is a fact that for every admissible dictionary $\mathcal A$, every $f\in B^s_{p,q}(\mathcal X)$ and every $0<\varepsilon\le1$ there exists an $\mathcal A$NN $\Phi_{\varepsilon,f}:\mathbb R^d\to\mathbb R$ with
$$\int_{\mathcal X}|f(x)-\Phi_{\varepsilon,f}(x)|^p\,dx\ \le\ \varepsilon$$
(convention: $\varepsilon$ bounds the **$p$-th power** of the $L^p(\mathcal X)$ error).

Call a triple $(D,W,S)$ of functions $(0,1]\to[1,\infty)$, whose expressions may involve $d,s,p$ as parameters but no other quantities besides $\varepsilon$, an *admissible complexity triple* if:

(a) for every admissible dictionary $\mathcal A$ (together with its o-minimal structure $\mathcal S$), every $f\in B^s_{p,q}(\mathcal X)$ and every $0<\varepsilon\le1$, there is an $\mathcal A$NN $\Phi_{\varepsilon,f}:\mathbb R^d\to\mathbb R$ satisfying the displayed error bound and, simultaneously,
$$\text{depth}\le C\,D(\varepsilon),\qquad \text{width}\le C\,W(\varepsilon),\qquad \text{size}\le C\,S(\varepsilon),$$
where $C$ may depend only on $d,p,q,s,r$, on $\varepsilon_{\mathcal X},\delta_{\mathcal X},C_0$, on the fixed dictionary $\mathcal A$ and its structure $\mathcal S$, and on $\|f\|_{B^s_{p,q}(\mathcal X)}$ — never on $\varepsilon$. Only assumptions (i)–(iii) on $\mathcal A$ may be used, and the three bounds must be realized by one and the same network for each $(\mathcal A,f,\varepsilon)$.

Among all admissible complexity triples, report one that is *coordinatewise minimal up to constant factors*, i.e. an admissible triple $(D,W,S)$ such that for **every** admissible complexity triple $(D',W',S')$ (allowing $D',W',S'$ to be arbitrary functions of $\varepsilon$, and allowing their validity constants the same dependences as in (a)) one has
$$D(\varepsilon)=\mathcal O\big(D'(\varepsilon)\big),\qquad W(\varepsilon)=\mathcal O\big(W'(\varepsilon)\big),\qquad S(\varepsilon)=\mathcal O\big(S'(\varepsilon)\big)\qquad(\varepsilon\downarrow0),$$
with implicit constants independent of $\varepsilon$. Thus minimality is imposed on each of the three entries separately, but only over triples that are jointly valid in the sense of (a); no lower bound for individual networks, and no optimality for any single fixed dictionary, is being asserted. It is a fact that such a coordinatewise minimal admissible complexity triple exists, and that it is unique up to constant factors in each entry.

State this triple as a triple of $\mathcal O(\cdot)$ expressions in the order (depth, width, size), written in terms of $\varepsilon,d,s,p$ only.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\mathcal{O}\big(\log^2(\varepsilon^{-1})\big),\ \mathcal{O}\big(\varepsilon^{-d/(sp)}\big),\ \mathcal{O}\big(\varepsilon^{-d/(sp)}\log^2(\varepsilon^{-1})\big)\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\text{No coordinatewise minimal admissible complexity triple exists.}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer asserts that no coordinatewise minimal admissible triple exists. This does not match the authoritative reference triple \(\left(\mathcal O(\log^2(\varepsilon^{-1})),\mathcal O(\varepsilon^{-d/(sp)}),\mathcal O(\varepsilon^{-d/(sp)}\log^2(\varepsilon^{-1}))\right)\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

I cannot honestly state the requested triple: under the conventions as written, the asserted existence of a coordinatewise least admissible triple fails.

Sketch of the obstruction:

- From any admissible \(\mathcal A\), choose a line restriction \(\psi\) of some non-piecewise-linear dictionary element. Since \(\psi\) is definable and non-piecewise-linear, there is \(t_0\) with \(\psi'(t_0)\psi''(t_0)\ne0\). Hence, by using arbitrarily small affine scalings in the weights, one obtains constant-size \(\mathcal A\)-network “gadgets” for
  \[
  z\mapsto z+O(\eta),\qquad
  (u,v)\mapsto uv+O(\eta),
  \]
  with error \(\eta\) chosen as a function of \(\varepsilon\); this changes weights only, not depth/width/size.

- Jackson’s inequality on \((\varepsilon_{\mathcal X},\delta_{\mathcal X})\)-domains gives a polynomial \(P_m\) of total degree \(m\asymp \varepsilon^{-1/(sp)}\) with \(\|f-P_m\|_{L^p(\mathcal X)}^p\lesssim \varepsilon\).

  Evaluating \(P_m\) sequentially with fixed-width registers \(x_1,\dots,x_d\), current monomial, and accumulator gives the admissible triple
  \[
  \left(\mathcal O\!\left(\varepsilon^{-(d+1)/(sp)}\right),\ \mathcal O(1),\
  \mathcal O\!\left(\varepsilon^{-(d+1)/(sp)}\right)\right).
  \]

  Evaluating all \(M\asymp m^d\) monomials in parallel by repeated squaring/doubling gives the admissible triple
  \[
  \left(\mathcal O(\log(1/\varepsilon)),\
  \mathcal O\!\left(\varepsilon^{-d/(sp)}\right),\
  \mathcal O\!\left(\varepsilon^{-d/(sp)}\right)\right).
  \]

- If a coordinatewise least triple existed, the first admissible triple would force its width to be \(\mathcal O(1)\), while the second would force its depth to be \(\mathcal O(\log(1/\varepsilon))\). For the fixed dictionary generated by \(x^2\), and uniformly over the Besov unit ball, such networks have only \(O(\log(1/\varepsilon))\) weights.

- This is impossible. Take \(M\asymp \varepsilon^{-d/(sp+d)}\) disjoint smooth bumps of side \(h\asymp \varepsilon^{1/(sp+d)}\) and amplitude \(A\asymp \varepsilon^{1/p}h^{-d/p}\). The \(2^M\) sign combinations have uniformly bounded \(B^s_{p,q}\)-norm, and any \(\varepsilon\)-accurate \(L^p\)-approximant determines all \(M\) signs. A square network with width \(O(1)\) and depth \(O(\log(1/\varepsilon))\) has \(R=O(\log(1/\varepsilon))\) weights and weight-degree \(2^{O(\log(1/\varepsilon))}\); Warren’s bound gives only \(\exp(O(\log^2(1/\varepsilon)))\) possible sign patterns, not \(2^M\).

Thus the claimed least admissible complexity triple does not exist under the stated definitions.

\[
\boxed{\text{No coordinatewise minimal admissible complexity triple exists.}}
\]

</details>

---

<a id="problem-203"></a>
## Problem `203` (Error #41) — `cs.LG` · `tuple`

- **来源论文**：[Convergence Analysis of Real-time Recurrent Learning (RTRL) for a class of Recurrent Neural Networks](https://arxiv.org/abs/2501.08040) (`2501.08040v1` · 分类 `cs.LG, math.PR, stat.ML` · 批次 `hard42_new`)
- **原文定位**：`Section 3 (Fixed Point Analysis), subsection 'Bounds for Gradient Process': Lemma L:UniformBoundsParameters (first-derivative bounds) and Lemma L:UniformBoundsSecondDerivativesParameters with its proof constants a_{AA,max}, a_{WA,max}, a_{WW,max} and the hyper-rectangle R`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `15.9 min (954s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `49,729` · [下载完整沙盒轨迹 (`traces/problem_0203.jsonl.gz`)](../../traces/problem_0203.jsonl.gz)

### 完整题面 (Problem Statement)

Fix positive integers $N,d$ and a FIXED parameter pair $\theta=(A,W)$, $A\in\mathbb{R}^{N\times d}$, $W\in\mathbb{R}^{N\times N}$ (no online parameter updates). Let $\sigma(z)=(1+e^{-z})^{-1}$ and let $\phi\in C^2_b(\mathbb{R})$ satisfy $\sup|\phi|\le C_\phi<4$, $\sup|\phi'|\le C_{\phi'}$, $\sup|\phi''|\le C_{\phi''}$. Let $(X_t)_{t\ge0}\subset\mathbb{R}^d$ be any input sequence with $\max_j|X_t^j|\le 1$ for all $t$. The hidden layer is
$$S_{t+1}^k=\sigma\Big(\tfrac1d\sum_{j=1}^d\phi(A^{kj})X_t^j+\tfrac1N\sum_{j=1}^N\phi(W^{kj})S_t^j\Big),\qquad S_0\in[0,1]^N \text{ arbitrary},$$
so $S_t\in(0,1)^N$. Define the forward derivatives $\tilde S_t^{A^{ij},k}=\partial S_t^k/\partial A^{ij}$, $\tilde S_t^{W^{ij},k}=\partial S_t^k/\partial W^{ij}$ and the second derivatives $\tilde\tilde S_t^{A^{nm},A^{ij},k}=\partial^2 S_t^k/\partial A^{nm}\partial A^{ij}$, $\tilde\tilde S_t^{W^{nm},A^{ij},k}$, $\tilde\tilde S_t^{W^{nm},W^{ij},k}$, all equal to $0$ at $t=0$; they obey the exact chain-rule recursions obtained by differentiating the display above. For a tensor $T$, $\|T\|_{\max}=\max_{\text{all entries}}|T|$.

Estimation convention: bound the recursions term by term using only the triangle inequality and sup-norm bounds, i.e. replace each Kronecker-delta term by its full magnitude, and use $S\in(0,1)$, $\max_j|X^j|\le1$, $\sup|\sigma'|\le 1/4$, $\sup|\sigma''|\le 1/10$, $\sup|\phi|\le C_\phi$, $\sup|\phi'|\le C_{\phi'}$, $\sup|\phi''|\le C_{\phi''}$ (no cancellation, no sharper sigmoid constants). First obtain the time-uniform max-norm bounds for the two first-derivative blocks $\tilde S^A,\tilde S^W$ as fixed points of their scalar geometric recursions; then substitute these into the second-derivative recursions and take the fixed points of the resulting scalar recursions.

Report the resulting three uniform-in-$t$ bounds $\big(B_{AA},B_{WA},B_{WW}\big)$, i.e. $\sup_{t\ge0}\|\tilde\tilde S^{AA}_t\|_{\max}\le B_{AA}$, $\sup_{t\ge0}\|\tilde\tilde S^{WA}_t\|_{\max}\le B_{WA}$, $\sup_{t\ge0}\|\tilde\tilde S^{WW}_t\|_{\max}\le B_{WW}$, as explicit rational expressions in $N,d,C_\phi,C_{\phi'},C_{\phi''}$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\dfrac{32C_{\phi'}^2}{5d^2(4-C_\phi)^3}+\dfrac{C_{\phi''}}{d(4-C_\phi)},\;\dfrac{32C_{\phi'}^2}{5Nd(4-C_\phi)^3}+\dfrac{C_{\phi'}^2}{Nd(4-C_\phi)^2},\;\dfrac{32C_{\phi'}^2}{5N^2(4-C_\phi)^3}+\dfrac{C_{\phi''}}{N(4-C_\phi)}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{aligned}
B_{AA}&=\frac{C_{\phi''}}{d(4-C_\phi)}
+\frac{32C_{\phi'}^2}{5d^2(4-C_\phi)^3},\\[1mm]
B_{WA}&=\frac{C_{\phi'}^2}{dN(4-C_\phi)^2}
+\frac{32C_{\phi'}^2}{5dN(4-C_\phi)^3},\\[1mm]
B_{WW}&=\frac{C_{\phi''}}{N(4-C_\phi)}
+\frac{2C_{\phi'}^2}{N^2(4-C_\phi)^2}
+\frac{32C_{\phi'}^2}{5N^2(4-C_\phi)^3}.
\end{aligned}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed \(B_{AA}\) and \(B_{WA}\) match the reference, but \(B_{WW}\) includes the additional term \(\frac{2C_{\phi'}^2}{N^2(4-C_\phi)^2}\), which is absent from the ground truth. Thus the final tuple does not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(C=C_\phi\), \(P=C_{\phi'}\), \(Q=C_{\phi''}\), and \(D=4-C\). The first-derivative scalar fixed points are
\[
\bar a=\frac{P}{dD},\qquad \bar w=\frac{P}{ND}.
\]
Thus the preactivation derivative envelopes used in the \(\sigma''\)-terms are
\[
H_A=\frac{P}{d}+C\bar a=\frac{4P}{dD},\qquad
H_W=\frac{P}{N}+C\bar w=\frac{4P}{ND}.
\]
The second-derivative scalar recursions are
\[
\begin{aligned}
x_{AA,t+1}&\le \frac C4x_{AA,t}+\frac1{10}H_A^2+\frac{Q}{4d},\\
x_{WA,t+1}&\le \frac C4x_{WA,t}+\frac1{10}H_AH_W+\frac{P\bar a}{4N},\\
x_{WW,t+1}&\le \frac C4x_{WW,t}+\frac1{10}H_W^2+\frac14\!\left(\frac QN+\frac{2P\bar w}{N}\right).
\end{aligned}
\]
Taking the fixed points gives
\[
\boxed{
\begin{aligned}
B_{AA}&=\frac{C_{\phi''}}{d(4-C_\phi)}
+\frac{32C_{\phi'}^2}{5d^2(4-C_\phi)^3},\\[1mm]
B_{WA}&=\frac{C_{\phi'}^2}{dN(4-C_\phi)^2}
+\frac{32C_{\phi'}^2}{5dN(4-C_\phi)^3},\\[1mm]
B_{WW}&=\frac{C_{\phi''}}{N(4-C_\phi)}
+\frac{2C_{\phi'}^2}{N^2(4-C_\phi)^2}
+\frac{32C_{\phi'}^2}{5N^2(4-C_\phi)^3}.
\end{aligned}}
\]

</details>

---

<a id="problem-286"></a>
## Problem `286` (Error #65) — `cs.LG` · `formula`

- **来源论文**：[Kernel-Free Universum Quadratic Surface Twin Support Vector Machines for Imbalanced Data](https://arxiv.org/abs/2412.01936) (`2412.01936v1` · 分类 `cs.LG, cs.AI, math.OC` · 批次 `hard42_new`)
- **原文定位**：`Section "Theoretical Properties of Proposed Models": the second Theorem (uniqueness of the optimum of (Im-LS-$\mathfrak{U}$-QTSVM) iff affine independence) and its proof; combined with the sample-size design $|\tilde B|=|\mathcal I_1|$ and $g=\lceil |\mathcal I_1|/2\rceil$ fixed in Section "Imbalanced Universum Quadratic Twin Support Vector Machines".`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `5.5 min (332s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `17,194` · [下载完整沙盒轨迹 (`traces/problem_0286.jsonl.gz`)](../../traces/problem_0286.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer $n\ge 1$. For an integer $m\ge 1$ put $g:=\lceil m/2\rceil$, and consider the following data in $\mathbb R^n$:

* $x_1,\dots,x_m\in\mathbb R^n$ (a minority, i.e. positive, class of size $m$);
* $\tilde x_1,\dots,\tilde x_m\in\mathbb R^n$ (a reduced sample of the majority, i.e. negative, class, of the same cardinality $m$);
* $\hat u_1,\dots,\hat u_g\in\mathbb R^n$ (a reduced Universum sample, i.e. unlabeled points belonging to neither class).

All $2m+g$ points $x_i,\tilde x_i,\hat u_j$ are arbitrary points of $\mathbb R^n$: they need not be distinct, need not be in general position, and are subject to no other restriction. Fix parameters $C_1>0$, $C_{\hat u}>0$, $\lambda_1>0$ and $\varepsilon\in(0,1)$, and consider the optimization problem

$$\min_{W\in\mathbb S^n,\, b\in\mathbb R^n,\, c\in\mathbb R,\, \xi\in\mathbb R^{m},\, \psi\in\mathbb R^{g}} \ \frac12\sum_{i=1}^m\Big(\frac12 x_i^TWx_i+b^Tx_i+c\Big)^2+\frac{C_1}{2}\sum_{i=1}^m\xi_i^2+\frac{C_{\hat u}}{2}\sum_{j=1}^g\psi_j^2+\frac{\lambda_1}{2}\sum_{i\le j}W_{ij}^2$$

subject to the equality constraints
$$1+\frac12\tilde x_i^TW\tilde x_i+b^T\tilde x_i+c=\xi_i \quad (i=1,\dots,m),$$
$$-1+\varepsilon-\big(\tfrac12\hat u_j^TW\hat u_j+b^T\hat u_j+c\big)=\psi_j \quad (j=1,\dots,g).$$

Here $\mathbb S^n$ is the set of real symmetric $n\times n$ matrices; the last objective sum runs over the upper-triangular entries of $W$ including the diagonal, i.e. it equals $\|\mathrm{hvec}(W)\|_2^2$ where $\mathrm{hvec}(W)=[w_{11},\dots,w_{n1},w_{22},\dots,w_{n2},\dots,w_{nn}]^T\in\mathbb R^{n(n+1)/2}$; and the slack vectors $\xi\in\mathbb R^m$, $\psi\in\mathbb R^g$ are sign-free (no nonnegativity constraints are imposed). The equality constraints determine $\xi$ and $\psi$ uniquely from $(W,b,c)$, so the problem is the minimization of a convex quadratic function over an affine subspace; a global minimizer always exists, but it need not be unique.

Call a configuration of the $2m+g$ points in $\mathbb R^n$ *uniqueness-admissible* if this problem has exactly one global minimizer $(W,b,c,\xi,\psi)\in\mathbb S^n\times\mathbb R^n\times\mathbb R\times\mathbb R^m\times\mathbb R^g$. Let
$$M(n):=\{m\in\mathbb Z,\ m\ge 1:\ \text{some configuration of the }2m+\lceil m/2\rceil\text{ points in }\mathbb R^n\text{ is uniqueness-admissible}\}.$$

Determine $\sup M(n)$ as a closed-form expression in $n$, using the convention that the answer is $0$ when $M(n)=\emptyset$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left\lfloor \dfrac{2(n+1)}{5} \right\rfloor
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
+\infty
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(+\infty\), which does not match the authoritative reference answer \(\left\lfloor \frac{2(n+1)}{5}\right\rfloor\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(S\) be the multiset of all labelled point occurrences, with \(|S|=T_m=2m+\lceil m/2\rceil\).

After eliminating \(\xi,\psi\), write
\[
q_{W,b,c}(z)=\tfrac12 z^TWz+b^Tz+c.
\]
For a variation \(\delta=(V,a,d)\), the quadratic form of the Hessian is
\[
\sum_i q_\delta(x_i)^2
+C_1\sum_i q_\delta(\tilde x_i)^2
+C_{\hat u}\sum_j q_\delta(\hat u_j)^2
+\lambda_1\sum_{i\le j}V_{ij}^2,
\]
where \(q_\delta(z)=\frac12 z^TVz+a^Tz+d\).

Since \(C_1,C_{\hat u},\lambda_1>0\), this form vanishes iff \(V=0\) and
\[
a^Tz+d=0\qquad\text{for every }z\in S.
\]
Thus, for a fixed configuration, uniqueness holds exactly when no nonzero affine function vanishes on all the points, i.e. exactly when
\[
\operatorname{aff}(S)=\mathbb R^n.
\]

Therefore, for a given \(m\), some uniqueness-admissible configuration exists iff it is possible to choose \(T_m\) labelled points whose affine span is \(\mathbb R^n\). This is possible iff
\[
T_m\ge n+1.
\]
Indeed, if \(T_m\ge n+1\), assign \(0,e_1,\dots,e_n\) to \(n+1\) labelled slots and duplicate \(0\) in the rest. If \(T_m<n+1\), the homogeneous equations \(a^Tz+d=0\) have more unknowns than equations, so a nonzero affine annihilator always exists.

Now
\[
T_m=2m+\left\lceil\frac m2\right\rceil
=\left\lceil\frac{5m}{2}\right\rceil.
\]
Hence
\[
M(n)=\left\{m\ge1:\left\lceil\frac{5m}{2}\right\rceil\ge n+1\right\}
=\left\{m\ge1:m>\frac{2n}{5}\right\}
=\left\{\left\lfloor\frac{2n}{5}\right\rfloor+1,\left\lfloor\frac{2n}{5}\right\rfloor+2,\dots\right\}.
\]
So \(M(n)\) is nonempty and unbounded above for every \(n\ge1\). Therefore
\[
\boxed{+\infty}.
\]

</details>

---

<a id="problem-369"></a>
## Problem `369` (Error #86) — `cs.LG` · `tuple`

- **来源论文**：[Combinatorial Multi-armed Bandits: Arm Selection via Group Testing](https://arxiv.org/abs/2410.10679) (`2410.10679v1` · 分类 `cs.LG, cs.AI, cs.IT, math.IT, stat.ML` · 批次 `hard42_new`)
- **原文定位**：`Lemma 1 (number of tests), Eq. (eq: number of tests), and its proof in Appendix A: the expectation computation (eq:tests1)–(eq:tests2), Hoeffding step (eq: tests5), and the final union bound over K(m-K) pairs`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `6.5 min (391s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `22,037` · [下载完整沙盒轨迹 (`traces/problem_0369.jsonl.gz`)](../../traces/problem_0369.jsonl.gz)

### 完整题面 (Problem Statement)

Consider the group-testing oracle of the GT+QTS combinatorial semi-bandit algorithm, with the following setup and conventions (all quantities at a fixed round $t$, so write $q:=q(t)$ and $\boldsymbol{\theta}:=\boldsymbol{\theta}(t)$).

• There are $m$ base arms, $[m]=\{1,\dots,m\}$, and the optimal super-arm $\mathcal{S}^\star(\boldsymbol{\theta})$ has cardinality $K$. Fix an optimal arm $s\in\mathcal{S}^\star(\boldsymbol{\theta})$ and a sub-optimal arm $\tilde{s}\notin\mathcal{S}^\star(\boldsymbol{\theta})$.
• The reward satisfies $r(\mathcal{S};\boldsymbol{\theta})\in[0,M]$ for every $\mathcal{S}\subseteq[m]$, with $M$ known.
• The test matrix is $\mathbf{A}\in\{0,1\}^{\ell\times m}$ with i.i.d. entries $A_{j,i}\sim\mathrm{Bern}(p)$, $p\in(0,1)$; row $j$ is identified with the pooled set $\mathbf{A}_j\subseteq[m]$.
• Scores are quantized rewards: $\rho_j:=Q(r(\mathbf{A}_j;\boldsymbol{\theta}))$, where $Q$ is the uniform quantizer of $[0,M]$ whose levels are the multiples of the step $\Delta/(2B)$ (i.e. $\mathcal{L}=\{\Delta/(2B),2\Delta/(2B),\dots\}$ up to $M$, the last interval possibly shorter), and $Q(x)=\arg\min_{\iota\in\mathcal{L}}|x-\iota|$. Here $B$ is the Lipschitz constant of $r$ and $\Delta>0$ the quantization level.
• Grades are $\boldsymbol{\phi}=\mathbf{A}^{\top}\boldsymbol{\rho}$, and the per-test contribution to the grade gap is $Z_j:=(A_{j,s}-A_{j,\tilde{s}})\rho_j$, so $\phi_s-\phi_{\tilde{s}}=\sum_{j=1}^{\ell}Z_j$ with $Z_j\in[-M,M]$ i.i.d. across $j$.
• $\mathcal{I}_{\mathrm{nr}}(t)$ is the set of tests with non-repeated quantized scores (any two distinct pooled sets of equal cardinality in it have different quantized scores), and $q:=\mathbb{P}(\mathbf{A}_j\in\mathcal{I}_{\mathrm{nr}}(t))$. Use the convention that the event $\{\mathbf{A}_j\in\mathcal{I}_{\mathrm{nr}}(t)\}$ is independent of the individual arm-inclusion indicators, so that $\mathbb{P}(\mathbf{A}_j\in\mathcal{I}_{\mathrm{nr}}(t),\,s\in\mathbf{A}_j)=pq$.
• Separability hypothesis used in the analysis: for every $\mathcal{S}\subseteq[m]\setminus\{s,\tilde{s}\}$, $Q(r(\mathcal{S}\cup\{s\};\boldsymbol{\theta}))-Q(r(\mathcal{S}\cup\{\tilde{s}\};\boldsymbol{\theta}))\ge \Delta/(2B)$ if $\mathcal{S}\cup\{s\}\in\mathcal{I}_{\mathrm{nr}}(t)$, and $\ge 0$ otherwise.

Compute the following two quantities exactly, in closed form:
(i) the lower bound on $\mathbb{E}[Z_j]$ that results from averaging over the Bernoulli$(p)$ test design under the above hypothesis, expressed solely in terms of $\Delta,B,p,q$ (all subset-sum terms must be evaluated in closed form);
(ii) the resulting exact number of tests $\ell$ (no asymptotic notation, no ceilings) obtained by applying Hoeffding's inequality to $\sum_{j\le\ell}Z_j$ with $Z_j\in[-M,M]$ and a union bound over all optimal/sub-optimal arm pairs, so that the top-$K$ grades are exactly $\mathcal{S}^\star(\boldsymbol{\theta})$ with probability at least $1-\delta$, expressed in terms of $M,B,\Delta,p,q,K,m,\delta$.

Report the answer as the tuple (bound in (i), $\ell$ in (ii)).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\dfrac{\Delta}{2B}\,p^{2}(1-p)\,q,\;\; \dfrac{8M^{2}B^{2}}{\Delta^{2}p^{4}(1-p)^{2}q^{2}}\,\log\!\left(\dfrac{K(m-K)}{\delta}\right)\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\left(
\frac{\Delta\,p(1-p)q}{2B},\;
\frac{8M^2B^2}{\Delta^2p^2(1-p)^2q^2}
\log\!\frac{K(m-K)}{\delta}
\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed tuple does not match the reference: the first component has p instead of p², and the second has p² instead of p⁴ in the denominator. These expressions are not equivalent for p∈(0,1).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\eta:=\Delta/(2B)\). Pairing the two cases \(A_s=1,A_{\tilde s}=0\) and \(A_s=0,A_{\tilde s}=1\) with the same \(R\subseteq[m]\setminus\{s,\tilde s\}\),

\[
\mathbb E[Z_j]
=p(1-p)\sum_R p^{|R|}(1-p)^{m-2-|R|}
\Bigl(\rho(R\cup\{s\})-\rho(R\cup\{\tilde s\})\Bigr).
\]

By the separability hypothesis,

\[
\mathbb E[Z_j]\ge p(1-p)\eta
\sum_R p^{|R|}(1-p)^{m-2-|R|}
\mathbf 1\{R\cup\{s\}\in\mathcal I_{\rm nr}\}.
\]

Using the stated independence convention applied to both inclusion indicators,

\[
\sum_R p^{|R|}(1-p)^{m-2-|R|}
\mathbf 1\{R\cup\{s\}\in\mathcal I_{\rm nr}\}
=\mathbb P(A_j\in\mathcal I_{\rm nr}\mid A_s=1,A_{\tilde s}=0)=q.
\]

Hence \(\mathbb E[Z_j]\ge \alpha\) with  
\[
\alpha=\frac{\Delta}{2B}\,p(1-p)q.
\]

One-sided Hoeffding gives, for each optimal/sub-optimal pair,

\[
\mathbb P(\phi_s-\phi_{\tilde s}\le 0)
\le \exp\!\left(-\frac{\ell\alpha^2}{2M^2}\right).
\]

A union bound over \(K(m-K)\) pairs and setting the bound equal to \(\delta\) gives the no-ceiling threshold

\[
\ell=\frac{2M^2}{\alpha^2}\log\frac{K(m-K)}{\delta}
=\frac{8M^2B^2}{\Delta^2p^2(1-p)^2q^2}
\log\frac{K(m-K)}{\delta}.
\]

Assuming \(q>0\), the requested tuple is

\[
\boxed{\left(
\frac{\Delta\,p(1-p)q}{2B},\;
\frac{8M^2B^2}{\Delta^2p^2(1-p)^2q^2}
\log\!\frac{K(m-K)}{\delta}
\right)}.
\]

</details>

---

<a id="problem-448"></a>
## Problem `448` (Error #107) — `cs.LG` · `asymptotic_order`

- **来源论文**：[Muon with Finite Newton-Schulz: The Smoothing Benefit in Nonsmooth Nonconvex Optimization](https://arxiv.org/abs/2608.26288) (`2608.26288v1` · 分类 `cs.LG, math.OC, stat.ML` · 批次 `qgen39_v9z`)
- **原文定位**：`Theorem thm:smooth-stationarity, Eq. (eq:smooth-complexity)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `31.5 min (1889s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `92,707` · [下载完整沙盒轨迹 (`traces/problem_0448.jsonl.gz`)](../../traces/problem_0448.jsonl.gz)

### 完整题面 (Problem Statement)

**Setting and notation.** Let $1\le m\le n$ be integers and $r:=\min\{m,n\}=m$. For $X\in\mathbb R^{m\times n}$ with singular values $\sigma_1(X)\ge\dots\ge\sigma_r(X)\ge0$, write $\|X\|_{\mathrm{op}}:=\sigma_1(X)$, $\|X\|_{\mathrm F}:=(\sum_{i=1}^r\sigma_i(X)^2)^{1/2}$, and $\|X\|_*:=\sum_{i=1}^r\sigma_i(X)$ (the nuclear norm, dual to $\|\cdot\|_{\mathrm{op}}$), and $\langle X,Y\rangle:=\operatorname{tr}(X^\top Y)$.

**Objective and oracle.** Let $\mathcal L:\mathbb R^{m\times n}\to\mathbb R$ be differentiable and bounded below, let $W_0\in\mathbb R^{m\times n}$ be the initial point and $\Delta_{\mathcal L}:=\mathcal L(W_0)-\inf_W\mathcal L(W)<\infty$. At every query point $W$ a stochastic gradient oracle, using a random seed independent of the preceding history, returns $G$ with
$$\mathbb E[G\mid W]=\nabla\mathcal L(W),\qquad \mathbb E[\|G\|_{\mathrm F}^2\mid W]\le\Gamma^2,\qquad \mathbb E[\|G-\nabla\mathcal L(W)\|_{\mathrm F}^2\mid W]\le\sigma^2,$$
where $\Gamma>0$ and $\sigma\ge0$; in addition $\|G\|_{\mathrm{op}}\le G_{\mathrm{op}}$ almost surely at every query, where $G_{\mathrm{op}}>0$ is a fixed constant known before the run, and we assume without loss of generality $\Gamma\le\sqrt r\,G_{\mathrm{op}}$. Assume furthermore the operator-norm smoothness
$$\|\nabla\mathcal L(W)-\nabla\mathcal L(W')\|_*\le L_{\mathrm{op}}\|W-W'\|_{\mathrm{op}}\qquad\text{for all }W,W'\in\mathbb R^{m\times n},$$
with a constant $L_{\mathrm{op}}>0$.

**Algorithm (discounted online-to-nonconvex conversion driven by a Muon online learner).** Fix a horizon $T\in\mathbb N$, a discount $\beta\in(0,1)$, a radius $D>0$ and an integer depth $q\ge0$. Initialize $M_0:=0$ and $X_1:=0$. For $t=1,\dots,T$:
1. set $W_t:=W_{t-1}+X_t$ (the action satisfies $\|X_t\|_{\mathrm{op}}\le D$ and depends only on $G_1,\dots,G_{t-1}$);
2. draw $u_t\sim\mathrm{Unif}[0,1]$ independently and set the query point $\widetilde W_t:=W_{t-1}+u_tX_t$;
3. query the oracle exactly once, at $\widetilde W_t$, obtaining $G_t$ satisfying the above oracle conditions with $W=\widetilde W_t$;
4. update the momentum $M_t:=\beta M_{t-1}+(1-\beta)G_t$, normalize $Y:=M_t/G_{\mathrm{op}}$ (so $\|Y\|_{\mathrm{op}}\le1$), and apply $q$ Newton–Schulz steps $Y\leftarrow\frac{15}{8}Y-\frac54(YY^\top)Y+\frac38(YY^\top)^2Y$ (equivalently, each singular value $x\in[0,1]$ of $M_t/G_{\mathrm{op}}$ is replaced by $h_q(x)=f^{\circ q}(x)$ with $f(x)=\frac{15}{8}x-\frac54x^3+\frac38x^5$, $f^{\circ0}=\mathrm{id}$);
5. set the next action $X_{t+1}:=-DY$.

The linear losses fed to the online learner are $\ell_t^{[\beta]}(X):=\beta^{-t}\langle G_t,X\rangle$ over the feasible set $\{X:\|X\|_{\mathrm{op}}\le D\}$; its discounted regret at time $t$ is $\operatorname{Reg}^{[\beta]}_t(D):=\max_{\|X\|_{\mathrm{op}}\le D}\sum_{s=1}^t\beta^{t-s}\langle G_s,X_s-X\rangle$, and the stationarity guarantee is obtained by bounding these discounted regrets inside the conversion.

**Output rule.** After the $T$ rounds, form the exponentially weighted averages of the *query points*,
$$\bar W_t:=\frac{1-\beta}{1-\beta^t}\sum_{s=1}^t\beta^{t-s}\widetilde W_s,\qquad t=1,\dots,T,$$
and return $\bar W_\tau$, where $\tau\in\{1,\dots,T\}$ is drawn independently of all other randomness with
$$\mathbb P(\tau=t)=\frac{1-\beta^t}{T}\ \ (1\le t<T),\qquad \mathbb P(\tau=T)=\frac{1-\beta^T}{(1-\beta)T}.$$

**Parameter tuning.** For a target accuracy $\epsilon>0$ use
$$1-\beta=\min\Big\{\tfrac12,\ \frac{\epsilon^2}{144\,r\sigma^2}\Big\},\qquad D=\frac{(1-\beta)\,\epsilon}{48\,\beta\,L_{\mathrm{op}}},\qquad q=\Big\lceil\log_{15/8}\max\Big\{1,\ \frac{12\,r\,G_{\mathrm{op}}}{\epsilon}\Big\}\Big\rceil,$$
with the convention that $\epsilon^2/(144r\sigma^2)=+\infty$ when $\sigma=0$ (so $1-\beta=1/2$ in the deterministic case).

**Question.** Define the gradient-oracle complexity $T$ as the total number of stochastic gradient queries, which here equals the number of rounds (exactly one query per round). Give the gradient-oracle complexity $T$ that guarantees $\mathbb E[\|\nabla\mathcal L(\bar W_\tau)\|_*]\le\epsilon$ for every $\epsilon>0$, as a big-$O$ expression with absolute constants written only in terms of $L_{\mathrm{op}},\Delta_{\mathcal L},r,\sigma,\epsilon$ (the quantities $\Gamma$ and $G_{\mathrm{op}}$ must not appear in it).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
T=O\left(\max\left\{\frac{L_{\mathrm{op}}\Delta_{\mathcal L}}{\epsilon^2},\ \frac{r\sigma^2}{\epsilon^2},\ \frac{r\sigma^2L_{\mathrm{op}}\Delta_{\mathcal L}}{\epsilon^4}\right\}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
T=O\!\left(
1+\frac{L_{\mathrm{op}}\Delta_{\mathcal L}}{\epsilon^{2}}
+\frac{L_{\mathrm{op}}\Delta_{\mathcal L}\,r\sigma^{2}}{\epsilon^{4}}
\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer omits the required \(r\sigma^2/\epsilon^2\) term. This term is not generally bounded by the included terms when \(L_{\mathrm{op}}\Delta_{\mathcal L}/\epsilon^2\) is small, so the stated complexity is not equivalent to the reference answer.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\alpha:=1-\beta\). The conversion bound leaves the dominant \(T\)-dependent term
\[
O\!\left(\frac{\Delta_{\mathcal L}}{D T}\right)
=O\!\left(\frac{L_{\mathrm{op}}\Delta_{\mathcal L}}{\alpha\,\epsilon\,T}\right),
\]
while the remaining smoothness, variance, terminal-averaging, and Newton–Schulz terms are bounded by an absolute fraction of \(\epsilon\). Thus it suffices to take \(T\gtrsim L_{\mathrm{op}}\Delta_{\mathcal L}/(\alpha\epsilon^2)\), with the trivial \(T=1\) option if \(W_0\) is already \(\epsilon\)-stationary.

Since
\[
\frac1\alpha
=\max\!\left\{2,\frac{144\,r\sigma^2}{\epsilon^2}\right\}
=O\!\left(1+\frac{r\sigma^2}{\epsilon^2}\right),
\]
the query complexity contains no \(\Gamma\) or \(G_{\mathrm{op}}\) term:
\[
\boxed{
T=O\!\left(
1+\frac{L_{\mathrm{op}}\Delta_{\mathcal L}}{\epsilon^{2}}
+\frac{L_{\mathrm{op}}\Delta_{\mathcal L}\,r\sigma^{2}}{\epsilon^{4}}
\right)
}.
\]

</details>

---

<a id="problem-530"></a>
## Problem `530` (Error #132) — `cs.LG` · `tuple`

- **来源论文**：[A Closed-Form Adaptive-Landmark Kernel for Certified Point-Cloud and Graph Classification](https://arxiv.org/abs/2605.04046) (`2605.04046v1` · 分类 `cs.LG, math.AT` · 批次 `qa_v9y`)
- **原文定位**：`Theorem \ref{thm:lower_bound} (Minimax lower bound in the RKHS), Section 3.3, eq. \eqref{eq:lb_rate}`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `4.9 min (296s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `15,286` · [下载完整沙盒轨迹 (`traces/problem_0530.jsonl.gz`)](../../traces/problem_0530.jsonl.gz)

### 完整题面 (Problem Statement)

Let $\mathcal H$ be a real Hilbert space with $\dim\mathcal H\ge 2$. For $K\in\mathbb N$ and $\gamma>0$ with $\gamma\le\sqrt K/3$, let $\Pi(K,\gamma)$ be the class of Borel probability distributions $\mathbb Q$ on $\mathcal H\times\{\pm1\}$ such that, writing $\mathbb Q_{\pm1}$ for the conditional law of the feature $Z$ given the label $Y=\pm1$ and $\mu_{\pm1}:=\int z\,d\mathbb Q_{\pm1}(z)$ for the class means, one has
$$\sup\{\|z\|_{\mathcal H}: z\in\mathrm{supp}\,\mathbb Q_{+1}\cup\mathrm{supp}\,\mathbb Q_{-1}\}\le\sqrt K,\qquad \|\mu_{+1}-\mu_{-1}\|_{\mathcal H}=2\gamma$$
(no restriction is placed on the label priors).

A learning rule at sample size $m\in\mathbb N$ is a measurable map $\hat f:\mathcal H^m\times\mathcal H\to\{\pm1\}$, $(S,z)\mapsto\hat f(S,z)$, applied to an i.i.d. training sample $S=((Z_1,Y_1),\dots,(Z_m,Y_m))\sim\mathbb Q^{\otimes m}$ and an independent test pair $(Z,Y)\sim\mathbb Q$. Its risk is $\mathcal R(\hat f;\mathbb Q):=\Pr[\hat f(S,Z)\ne Y]$, the Bayes risk is $\mathcal R^\ast(\mathbb Q):=\inf_{g:\mathcal H\to\{\pm1\}\text{ measurable}}\Pr[g(Z)\ne Y]$, and the excess $0$-$1$ risk is $\mathcal E(\hat f;\mathbb Q):=\mathcal R(\hat f;\mathbb Q)-\mathcal R^\ast(\mathbb Q)$. The quantity of interest is $\inf_{\hat f}\sup_{\mathbb Q\in\Pi(K,\gamma)}\mathcal E(\hat f;\mathbb Q)$, the infimum being over all learning rules at sample size $m$.

Normalization of divergences: for probability measures $P,Q$ with densities $p,q$ with respect to a common dominating measure $\nu$, put
$$H^2(P,Q):=\tfrac12\int(\sqrt p-\sqrt q)^2\,d\nu=1-\int\sqrt{pq}\,d\nu,\qquad \mathrm{TV}(P,Q):=\tfrac12\int|p-q|\,d\nu .$$
Let $c_2$ be an absolute constant (independent of $r$ and of the displacement) such that for every $r>0$ and every $\mu\in\mathbb R^2$ with $\|\mu\|\le r/2$, the uniform distributions $U_+,U_-$ on the closed Euclidean disks $B(\mu,r),B(-\mu,r)\subset\mathbb R^2$ (centers at distance $2\|\mu\|$) satisfy
$$H^2(U_+,U_-)\;=\;1-\frac{\mathrm{area}\big(B(\mu,r)\cap B(-\mu,r)\big)}{\pi r^2}\;\le\;c_2\,\frac{\|\mu\|}{r}.$$
Keep $c_2$ as a symbol in the answer.

Use the following standard facts: (a) $H^2(P^{\otimes m},Q^{\otimes m})\le m\,H^2(P,Q)$; (b) $\mathrm{TV}\le\sqrt{2H^2}$; (c) Le Cam's two-point bound in the form
$$\inf_{\hat f}\ \sup_{\mathbb Q\in\Pi(K,\gamma)}\mathcal E(\hat f;\mathbb Q)\;\ge\;\tfrac14\big(1-\mathrm{TV}(\mathbb Q_{+1}^{\otimes m},\mathbb Q_{-1}^{\otimes m})\big)$$
for any pair of class-conditional feature laws $\mathbb Q_{\pm1}$ arising from a member of $\Pi(K,\gamma)$ with label priors $(\tfrac12,\tfrac12)$.

Use exactly the following two-point construction and relaxation. Fix a unit vector $e\in\mathcal H$ and a two-dimensional linear subspace $V\subset\mathcal H$ containing $e$, identified isometrically with $\mathbb R^2$. Set $\mu:=\gamma e$ and $r:=\sqrt K-\gamma$, let $\mathbb Q_{+1}:=\mathrm{Unif}\big(B_V(+\mu,r)\big)$ and $\mathbb Q_{-1}:=\mathrm{Unif}\big(B_V(-\mu,r)\big)$ be the uniform (two-dimensional Lebesgue) laws on these disks, and let $\mathbb Q$ be the joint law with label priors $(\tfrac12,\tfrac12)$ and $Z\mid Y=\pm1\sim\mathbb Q_{\pm1}$; then $\mu_{\pm1}=\pm\mu$ and $\mathbb Q\in\Pi(K,\gamma)$. In the disk Hellinger bound above use $\|\mu\|=\gamma\le r/2$ (legitimate because $\gamma\le\sqrt K/3$), and then relax the radius by $r=\sqrt K-\gamma\ge\tfrac23\sqrt K$, i.e. replace $1/r$ by $3/(2\sqrt K)$; do not use any sharper estimate of $H^2$, of $\mathrm{TV}$, or of $r$.

Determine, in terms of $K,\gamma,c_2$, the largest sample-size threshold $m_\star$ for which this chain of bounds yields $\mathrm{TV}(\mathbb Q_{+1}^{\otimes m},\mathbb Q_{-1}^{\otimes m})\le\tfrac12$ for every $m\le m_\star$, and give the resulting explicit constant lower bound on $\inf_{\hat f}\sup_{\mathbb Q\in\Pi(K,\gamma)}\mathcal E(\hat f;\mathbb Q)$ that follows from (c), valid for every integer $1\le m\le m_\star$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(m_\star=\dfrac{\sqrt K}{12\,c_2\,\gamma},\;\;\inf_{\hat f}\sup_{\mathbb Q}\mathcal E(\hat f)\ge\tfrac18\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\frac18
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The lower bound \(1/8\) matches, but the boxed threshold is \(\left\lfloor\sqrt K/(12c_2\gamma)\right\rfloor\), whereas the reference gives \(m_\star=\sqrt K/(12c_2\gamma)\). These are not generally equal. The reference threshold is mentioned as a real cutoff but is not the model’s final boxed choice for \(m_\star\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Using the prescribed disk estimate,
\[
H^2(\mathbb Q_{+1},\mathbb Q_{-1})
\le c_2\frac{\gamma}{r}
\le c_2\gamma\frac{3}{2\sqrt K}
=\frac{3c_2\gamma}{2\sqrt K}.
\]
Hence
\[
H^2(\mathbb Q_{+1}^{\otimes m},\mathbb Q_{-1}^{\otimes m})
\le \frac{3mc_2\gamma}{2\sqrt K},
\]
and therefore
\[
\mathrm{TV}(\mathbb Q_{+1}^{\otimes m},\mathbb Q_{-1}^{\otimes m})
\le \sqrt{2H^2}
\le \sqrt{\frac{3c_2\gamma m}{\sqrt K}}.
\]
This upper bound is at most \(1/2\) iff
\[
\frac{3c_2\gamma m}{\sqrt K}\le \frac14
\quad\Longleftrightarrow\quad
m\le \frac{\sqrt K}{12c_2\gamma}.
\]
Thus the integer cutoff is as follows:
\[
\boxed{
m_\star=\left\lfloor \frac{\sqrt K}{12c_2\gamma}\right\rfloor
}
\]
(with real cutoff \(\sqrt K/(12c_2\gamma)\); if the floor is \(0\), this chain covers no positive integer sample size). Le Cam then gives, for every integer \(1\le m\le m_\star\),
\[
\inf_{\hat f}\sup_{\mathbb Q\in\Pi(K,\gamma)}\mathcal E(\hat f;\mathbb Q)
\ge \frac14\bigl(1-\mathrm{TV}\bigr)
\ge \frac14\left(1-\frac12\right)
=\boxed{\frac18}.
\]

</details>

---

<a id="problem-696"></a>
## Problem `696` (Error #184) — `cs.LG` · `formula`

- **来源论文**：[The Sample Complexity of Parameter-Free Stochastic Convex Optimization](https://arxiv.org/abs/2506.11336) (`2506.11336v1` · 分类 `cs.LG, math.OC` · 批次 `qa_v9y`)
- **原文定位**：`Theorem \ref{example:combine-methods} (example:combine-methods)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `20.7 min (1240s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `58,649` · [下载完整沙盒轨迹 (`traces/problem_0696.jsonl.gz`)](../../traces/problem_0696.jsonl.gz)

### 完整题面 (Problem Statement)

Let $\mathcal{X}\subseteq\mathbb{R}^d$ be closed convex, $F(x)=\mathbb{E}[f(x;S)]$ with $f$ convex and differentiable in $x$, $F^\star=\inf_{\mathcal{X}}F$, $\mathcal{X}^\star=\arg\min_{\mathcal{X}}F$. Assume known constants $\hat L,\hat{\mathbf{L}}$ with $\|\nabla f(x;S)\|_2\le L\le\hat L$ and $|\nabla_j f(x;S)|\le \mathbf{L}_j\le\hat{\mathbf{L}}_j$ a.s. for all $j\le d$, $x\in\mathcal{X}$. Let $\delta\in(0,1/2]$ and suppose $\hat L\le L\sqrt{n/\ln(1/\delta)}$ and $\hat{\mathbf{L}}_j\le\mathbf{L}_j\sqrt{n/\ln(d/\delta)}$ for all $j$. The paper constructs a parameter-free algorithm that uses $n$ samples and requires no knowledge of the distance to optimality, yet returns $z$ whose suboptimality is, with probability at least $1-\delta$, bounded (up to a universal constant factor) simultaneously by the optimal known-parameter rates of the Euclidean, $\ell_1$ and $\ell_\infty$ geometries. State this bound explicitly in terms of $L$, $\mathbf{L}$, $\|x^\star\|_2$, $\|x^\star\|_1$, $\|x^\star\|_\infty$, $n$, $d$, $\delta$ (minimized over $x^\star\in\mathcal{X}^\star$).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\min_{x^\star\in\mathcal{X}^\star} O\Bigg(\frac{L\|x^\star\|_2\sqrt{\ln\frac{1}{\delta}}}{\sqrt{n}}\ \wedge\ \frac{\|\mathbf{L}\|_{\infty}\|x^\star\|_{1}\sqrt{\ln\frac{d}{\delta}}}{\sqrt{n}}\ \wedge\ \frac{\|\mathbf{L}\|_{1}\|x^\star\|_{\infty}\sqrt{\ln\frac{1}{\delta}}}{\sqrt{n}}\Bigg)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\Pr\!\left[
F(z)-F^\star
\le C\!\min_{x^\star\in\mathcal X^\star}\!
\min\!\left\{
L\|x^\star\|_2\sqrt{\frac{\ln(1/\delta)}{n}},
\;
G_\infty\|x^\star\|_1\sqrt{\frac{\ln(d/\delta)}{n}},
\;
G_1\|x^\star\|_\infty\sqrt{\frac{\ln(d/\delta)}{n}}
\right\}\right]\ge 1-\delta ,
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The third term uses \(\sqrt{\ln(d/\delta)}\), whereas the reference requires \(\sqrt{\ln(1/\delta)}\). This introduces a dimension-dependent factor that cannot be absorbed into a universal constant.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(G_\infty=\max_{j\le d}\mathbf L_j\) and \(G_1=\sum_{j=1}^d\mathbf L_j\). The simultaneous guarantee is

\[
\boxed{
\Pr\!\left[
F(z)-F^\star
\le C\!\min_{x^\star\in\mathcal X^\star}\!
\min\!\left\{
L\|x^\star\|_2\sqrt{\frac{\ln(1/\delta)}{n}},
\;
G_\infty\|x^\star\|_1\sqrt{\frac{\ln(d/\delta)}{n}},
\;
G_1\|x^\star\|_\infty\sqrt{\frac{\ln(d/\delta)}{n}}
\right\}\right]\ge 1-\delta ,
}
\]

where \(C>0\) is universal. These are respectively the known-radius high-probability rates for the Euclidean, \(\ell_1\), and \(\ell_\infty\) geometries; the stated oversupply assumptions make the \(\hat L,\hat{\mathbf L}\)-dependent parameter-free terms lower order.

</details>

---

<a id="problem-940"></a>
## Problem `940` (Error #254) — `cs.LG` · `formula`

- **来源论文**：[Optimal Exact Recovery in Semi-Supervised Learning: A Study of Spectral Methods and Graph Convolutional Networks](https://arxiv.org/abs/2412.13754) (`2412.13754v1` · 分类 `cs.LG, math.PR, math.ST, stat.ML, stat.TH` · 批次 `qa_v9y`)
- **原文定位**：`Theorem 3.2 (thm:ITlowerbounds_CSBM) together with Theorem 3.4 (thm:achievability_CSBM) and eq. (3.2) rate_I_abc_tau`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `33.5 min (2010s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `92,639` · [下载完整沙盒轨迹 (`traces/problem_0940.jsonl.gz`)](../../traces/problem_0940.jsonl.gz)

### 完整题面 (Problem Statement)

Consider the semi-supervised contextual stochastic block model (CSBM) with $N$ nodes. The label vector $\mathbf y\in\{\pm1\}^N$ satisfies $\mathbf 1^\top\mathbf y=0$; the first $n=\tau N$ labels are revealed ($\tau\in(0,1)$ fixed), the remaining $m=N-n=(1-\tau)N$ labels are unknown, and the revealed and unrevealed label vectors are each balanced. Given $\mathbf y$, the symmetric zero-diagonal adjacency matrix $\mathbf A$ has independent edges with $\mathbb P(A_{ij}=1)=\alpha=a q_m/m$ if $y_i=y_j$ and $\beta=b q_m/m$ otherwise, where $a\neq b$ are fixed positive constants and $q_m\to\infty$; independently, the feature matrix has rows $\mathbf x_i=\theta y_i\boldsymbol\mu+\mathbf z_i\in\mathbb R^d$ with $\boldsymbol\mu$ uniform on the unit sphere, $\mathbf z_i$ i.i.d. $\mathcal N(0,\mathbf I_d)$, and $\theta>0$ such that $c_\tau:=\theta^4[q_m(\theta^2+(1-\tau)d/m)]^{-1}$ is a fixed positive constant as $m\to\infty$. An estimator $\widehat{\mathbf y}_{\mathcal U}$ of the $m$ unknown labels is any function of $\mathbf A$, $\mathbf X$ and the revealed labels, and its mismatch ratio is $\psi_m(\mathbf y_{\mathcal U},\widehat{\mathbf y}_{\mathcal U})=\frac1m\min_{s\in\{\pm1\}}|\{i:(\mathbf y_{\mathcal U})_i\neq s(\widehat{\mathbf y}_{\mathcal U})_i\}|$. Determine the exact information-theoretic error exponent $R=R(a,b,\tau,c_\tau)$, i.e. the constant such that every sequence of estimators satisfies $\liminf_{m\to\infty}q_m^{-1}\log\mathbb E\,\psi_m\ge -R$, and such that this exponent is attained (matching $\limsup\le -R$) by a PCA-type spectral estimator when $q_m\gtrsim\log m$. Give $R$ explicitly in terms of $a,b,\tau,c_\tau$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\frac{1}{2}\left(\frac{(\sqrt{a}-\sqrt{b})^{2}}{1-\tau}+c_{\tau}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
R(a,b,\tau,c_\tau)
=
\frac{(\sqrt a-\sqrt b)^2}{1-\tau}
+
c_\tau
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed final answer is twice the ground-truth exponent: it omits the required factor of \(1/2\). The correct expression appears earlier in the response but is not the final guess.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\Delta=(\sqrt a-\sqrt b)^2\). The Chernoff exponent for one incorrectly flipped unrevealed node, with all other labels and the global sign fixed, is

\[
\frac{1}{2(1-\tau)}\Delta+\frac12 c_\tau .
\]

Indeed:

- unknown-unknown edges contribute \(\frac12\Delta\);
- revealed-unknown edges contribute \(\frac{n}{m}\frac12\Delta
=\frac{\tau}{1-\tau}\frac12\Delta\);
- the Gaussian features contribute
\[
\frac12\frac{\theta^4}{\theta^2+d/N}
=\frac12 c_\tau q_m ,
\qquad N=\frac{m}{1-\tau}.
\]

Because the unrevealed labels are balanced, the closest nontrivial admissible alternative is a swap of one \(+\) and one \(-\) node, so the exponent doubles. Alternatives with \(o(m)\) swaps cost multiples of this, while their polynomial multiplicity is negligible on the \(q_m\)-scale under the standard super-logarithmic sparsity regime.

Thus, assuming the usual implicit sparse reading \(q_m=o(m)\) and \(q_m/\log m\to\infty\),

\[
\boxed{\displaystyle
R(a,b,\tau,c_\tau)
=
\frac{(\sqrt a-\sqrt b)^2}{1-\tau}
+
c_\tau }.
\]

Strictly speaking, if one allows \(q_m\asymp m\) or only \(q_m=C\log m\), the statement is not sequence-independent as written: the exact Bernoulli affinity depends on \(q_m/m\), and the balanced two-swap entropy contributes an extra \(\log m/q_m\) term. Under the standard intended sparse super-log regime, the boxed value is the exact exponent.

</details>

---
