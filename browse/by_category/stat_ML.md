# `stat.ML` — HY4 (`Hy-dev1016-R2`) 错误题目详单（4 / 7 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#8](#problem-34) | `34` | `other` | [`2408.03733`](https://arxiv.org/abs/2408.03733) | 否 (`False`) | `completed` · 151.5m · 34 cmds |
| [#36](#problem-180) | `180` | `other` | [`2406.19958`](https://arxiv.org/abs/2406.19958) | 否 (`False`) | `completed` · 69.9m · 17 cmds |
| [#75](#problem-319) | `319` | `other` | [`2511.08401`](https://arxiv.org/abs/2511.08401) | 否 (`False`) | `completed` · 11.7m · 4 cmds |
| [#236](#problem-882) | `882` | `other` | [`2308.01853`](https://arxiv.org/abs/2308.01853) | 否 (`False`) | `completed` · 30.1m · 1 cmds |

---

<a id="problem-34"></a>
## Problem `34` (Error #8) — `stat.ML` · `exact_symbolic`

- **来源论文**：[Bayes-optimal learning of an extensive-width neural network from quadratically many samples](https://arxiv.org/abs/2408.03733) (`2408.03733v1` · 分类 `stat.ML, cond-mat.dis-nn, cs.IT, cs.LG, math.IT, math.PR` · 批次 `qa_ma23`)
- **原文定位**：`The question targets the slope of the Bayes-optimal error at the noiseless perfect-recovery threshold, announced in the discussion of the Bayes-optimal estimator and derived in the appendix section on the derivative of the error at the perfect recovery threshold. From the state-evolution pair (MMSE = 2ακ/ĥq together with the free-convolution fixed-point equation), the authors expand t∫μ_t³ to first order in t, accounting both for the semicircular component of mass 1−κ near zero and for the Marchenko–Pastur bulk, yielding −2−4/κ+12/(1+κ) for κ≤1. This needs the paper's new MMSE characterization plus a delicate second-order edge expansion; unlike α_PR itself, it does not follow from degrees-of-freedom counting.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `151.5 min (9092s)` · 轮数 `1` · Shell/Python/Sage 命令 `34` 次 · Output Tokens `475,593` · [下载完整沙盒轨迹 (`traces/problem_0034.jsonl.gz`)](../../traces/problem_0034.jsonl.gz)

### 完整题面 (Problem Statement)

Consider the following noiseless teacher–student model. Let $d,m,n$ be positive integers, let $\bx_1,\dots,\bx_n$ be i.i.d. standard Gaussian vectors in $\mathbb{R}^d$ (law $\mathcal{N}(0,I_d)$), and independently let $\bw^*_1,\dots,\bw^*_m$ be i.i.d. $\mathcal{N}(0,I_d)$. Labels are generated without noise by
$$y_i=\frac{1}{m}\sum_{k=1}^m\Big(\frac{(\bw^*_k)^{\mathsf T}\bx_i}{\sqrt d}\Big)^2 .$$
The learner knows $d$, $m$, the Gaussian prior of the weights and the functional form of the target, but not the realization of $W^*=(\bw^*_1,\dots,\bw^*_m)$. Given the dataset $\mathcal D=\{(y_i,\bx_i)\}_{i=1}^n$ and a fresh test input $\bx_{\rm test}\sim\mathcal N(0,I_d)$ whose label $y_{\rm test}$ is produced by the same formula with the same $W^*$, the Bayes-optimal predictor is $\hat y_{\mathcal D}(\bx_{\rm test})=\mathbb E[y_{\rm test}\mid \bx_{\rm test},\mathcal D]$, the expectation being over the posterior of $W^*$ under the correct Gaussian prior. Define
$$\mathrm{MMSE}_d:=\frac{m}{2}\,\mathbb E\big[(y_{\rm test}-\hat y_{\mathcal D}(\bx_{\rm test}))^2\big],$$
the expectation being over $W^*$, $\mathcal D$ and $\bx_{\rm test}$. Take the limit $d\to\infty$ with $m/d\to\kappa\in(0,1)$ and $n/d^2\to\alpha>0$ held fixed, and write $\mathrm{MMSE}(\alpha,\kappa)=\lim_{d\to\infty}\mathrm{MMSE}_d$. In this limit $\mathrm{MMSE}(\cdot,\kappa)$ decreases continuously from the value $1$ at $\alpha=0$ down to $0$, the threshold $\alpha_{\rm PR}(\kappa):=\inf\{\alpha>0:\mathrm{MMSE}(\alpha,\kappa)=0\}$ is finite and strictly positive, and $\mathrm{MMSE}$ is differentiable in $\alpha$ on $(0,\alpha_{\rm PR}(\kappa))$.

Compute the one-sided derivative $\lim_{\alpha\uparrow\alpha_{\rm PR}(\kappa)}\partial\,\mathrm{MMSE}(\alpha,\kappa)/\partial\alpha$ as an explicit closed-form function of $\kappa$, valid for every $\kappa\in(0,1)$. The answer must contain no integrals, no implicit equations, and no spectral densities.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
-2-\frac{4}{\kappa}+\frac{12}{1+\kappa}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\lim_{\alpha\uparrow\alpha_{\rm PR}(\kappa)}
\frac{\partial}{\partial\alpha}\mathrm{MMSE}(\alpha,\kappa)
=
-\frac{16\pi\left(1-\frac{\kappa}{2}\right)}
{4\pi\kappa+(1+\sqrt{\kappa})^2\Big[(2-\lambda)K(\lambda)-2E(\lambda)\Big]}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed elliptic-integral expression is not equivalent to the reference answer \(-2-\frac{4}{\kappa}+\frac{12}{1+\kappa}\) on \(\kappa\in(0,1)\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(r=\sqrt{\kappa}\) and define
\[
\lambda=\frac{8r(1+r^2)}{(1+r)^4}
=\frac{8\sqrt{\kappa}(1+\kappa)}{(1+\sqrt{\kappa})^4}.
\]
Use the **parameter convention** for complete elliptic integrals \(K(\lambda),E(\lambda)\). Then the one-sided slope is

\[
\boxed{
\lim_{\alpha\uparrow\alpha_{\rm PR}(\kappa)}
\frac{\partial}{\partial\alpha}\mathrm{MMSE}(\alpha,\kappa)
=
-\frac{16\pi\left(1-\frac{\kappa}{2}\right)}
{4\pi\kappa+(1+\sqrt{\kappa})^2\Big[(2-\lambda)K(\lambda)-2E(\lambda)\Big]}
}
\]

Sketch of derivation: \(S=m^{-1}W^*W^{*T}\) is a rank-\(m\) Wishart matrix and the relevant manifold dimension is
\[
p=dm-\frac{m(m-1)}2,\qquad \alpha_{\rm PR}=\lim p/d^2=\kappa-\frac{\kappa^2}{2}.
\]
Near \(p-n=o(d^2)\) the posterior is governed by the tangent linearization. In the eigenbasis of a typical \(S\), the local prior variances are \(2s_a/m\) in cross directions and \(2(s_a+s_b)/m\) in within-range off-diagonal directions. Hence, with \(c=p-n\),
\[
\mathrm{tr}\,C_{\rm post}
\sim \frac{cp}{\mathrm{tr}\,\Sigma^{-1}},
\]
so
\[
\mathrm{MMSE}(\alpha,\kappa)
\sim
\frac{\kappa\alpha_{\rm PR}}{\mathcal C_\kappa}(\alpha_{\rm PR}-\alpha),
\quad
\mathcal C_\kappa=\lim d^{-3}\mathrm{tr}\,\Sigma^{-1}.
\]
Evaluating \(\mathcal C_\kappa\) using the Marchenko–Pastur limits and then reducing the resulting two-point resolvent to \(K,E\) gives the boxed expression above.

</details>

---

<a id="problem-180"></a>
## Problem `180` (Error #36) — `stat.ML` · `tuple`

- **来源论文**：[On the Computational Efficiency of Bayesian Additive Regression Trees: An Asymptotic Analysis](https://arxiv.org/abs/2406.19958) (`2406.19958v1` · 分类 `stat.ML, cs.LG, math.ST, stat.TH` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 5.1 (\ref{thm:additive}, "Lower bound for additive model")`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `69.9 min (4192s)` · 轮数 `1` · Shell/Python/Sage 命令 `17` 次 · Output Tokens `204,510` · [下载完整沙盒轨迹 (`traces/problem_0180.jsonl.gz`)](../../traces/problem_0180.jsonl.gz)

### 完整题面 (Problem Statement)

**Setting (every object listed below is fixed, i.e. does not depend on the sample size $n$; only $n\to\infty$).**

*Covariates and data.* Fix integers $b\ge 2$, $d\ge 1$, let $\mathcal{X}=\{1,\dots,b\}^d$ and let $\nu$ be a probability measure on $\mathcal{X}$ with full support ($\nu(\mathbf{x})>0$ for every $\mathbf{x}$). The training data are $\mathcal{D}_n=\{(\mathbf{x}_i,y_i)\}_{i=1}^n$ i.i.d. with $\mathbf{x}_i\sim\nu$ and $y_i=f^*(\mathbf{x}_i)+\epsilon_i$, where the $\epsilon_i$ are i.i.d. mean-zero sub-Gaussian with a fixed finite variance proxy and fixed law, independent of the covariates. Write $\mathbb{P}_n,\mathbb{E}_n$ for probability/expectation over $\mathcal{D}_n$, and $\mathbf{y}=(y_1,\dots,y_n)^T$, $\mathbf{X}$ the design matrix of covariates.

*Regression function.* $f^*(\mathbf{x})=f_1(x_1)+\cdots+f_{m'}(x_{m'})$ with $m'\ge 2$ fixed, each $f_i:\{1,\dots,b\}\to\mathbb{R}$ a nonconstant (hence step) function whose constant pieces are unions of cells of $\{1,\dots,b\}$, and with the coordinates $x_1,\dots,x_{m'}$ independent under $\nu$. A *knot* of $f_i$ is a $t\in\{1,\dots,b-1\}$ with $f_i(t)\neq f_i(t+1)$; let $q_i:=1+\#\{\text{knots of }f_i\}\ge 2$ be the number of maximal constant pieces of $f_i$ (equivalently $q_i=\dim_1(f_i)$ in the notation below), $q_{\max}=\max_i q_i$, $q_{\min}=\min_i q_i$. Assume $q_{\min}\ge 4$. (Since $\mathcal{X}$ is finite and $f^*$ is fixed, all jumps of all $f_i$ are automatically bounded away from $0$ and $\|f^*\|_\infty<\infty$; no further separation condition is imposed.)

*Trees and ensembles.* A tree structure is a rooted binary planar tree whose internal nodes carry splitting rules $(v,t)$, $v\in\{1,\dots,d\}$, $t\in\{1,\dots,b-1\}$, splitting a node's rectangle into $\{x_v\le t\}$ and $\{x_v>t\}$; rules producing an empty child are forbidden. The trivial tree has a single node. Its leaves partition $\mathcal{X}$ into rectangles. $\Omega_{\mathrm{TSE},m}$ is the finite set of ordered $m$-tuples $\mathfrak{E}=(\mathfrak{T}_1,\dots,\mathfrak{T}_m)$ of tree structures (a TSE), $m$ fixed.

*Bayesian model.* Fix $m$ with $2\le m\le m'$, and fix hyperparameters $\sigma^2>0$ (the sampler's noise variance; it need not equal $\mathrm{Var}(\epsilon)$) and $\lambda>0$. Given $\mathfrak{E}$, the model is $\mathbf{y}=\boldsymbol{\Psi}\boldsymbol{\mu}+\mathbf{e}$, $\mathbf{e}\sim\mathcal{N}(0,\sigma^2 I_n)$, where $\boldsymbol{\Psi}$ has one column per leaf of every tree of $\mathfrak{E}$, equal to that leaf's indicator evaluated on the training covariates, and the leaf-parameter prior is $\boldsymbol{\mu}\mid\mathfrak{E}\sim\mathcal{N}(0,(\sigma^2/\lambda)I)$. The marginal likelihood is $p(\mathbf{y}\mid\mathfrak{E})=\int \mathcal{N}(\mathbf{y};\boldsymbol{\Psi}\boldsymbol{\mu},\sigma^2 I)\,\mathcal{N}(\boldsymbol{\mu};0,(\sigma^2/\lambda)I)\,d\boldsymbol{\mu}$. The prior $p_{TSE}$ on $\Omega_{\mathrm{TSE},m}$ is an arbitrary fixed distribution with full support ($p_{TSE}(\mathfrak{E})>0$ for all $\mathfrak{E}$); no product or branching-process form is assumed. The marginal posterior is $p(\mathfrak{E}\mid\mathbf{y})\propto p(\mathbf{y}\mid\mathfrak{E})p_{TSE}(\mathfrak{E})$.

*Complexity and target sets.* $\mathcal{F}(\mathfrak{E})\subset L^2(\nu)$ is the linear span of the indicators of all leaves of all trees of $\mathfrak{E}$; $\mathrm{df}(\mathfrak{E})=\dim\mathcal{F}(\mathfrak{E})$ (independent of $\nu$ because $\nu$ has full support); $\dim_m(f)=\min\{\mathrm{df}(\mathfrak{E}):\mathfrak{E}\in\Omega_{\mathrm{TSE},m},\ f\in\mathcal{F}(\mathfrak{E})\}$; for an integer $k\ge0$, $\mathrm{OPT}_m(f,k)=\{\mathfrak{E}\in\Omega_{\mathrm{TSE},m}: f\in\mathcal{F}(\mathfrak{E}),\ \mathrm{df}(\mathfrak{E})\le\dim_m(f)+k\}$ (and $\mathrm{OPT}_m(f,k)=\emptyset$ for $k<0$).

*Sampler.* One iteration: pick $k\sim\mathrm{Unif}\{1,\dots,m\}$; pick a move type with fixed probabilities $\pi_g,\pi_p,\pi_c,\pi_s\ge0$ summing to $1$; propose a modification of $\mathfrak{T}_k$ only, as follows (all choices uniform over the admissible sets, and any proposal creating an empty leaf is inadmissible):
- grow: pick a leaf of $\mathfrak{T}_k$ uniformly, then a splitting rule uniformly among the rules admissible at that leaf, and split it;
- prune: pick uniformly an internal node both of whose children are leaves, and collapse it to a leaf;
- change: pick an internal node uniformly and a new splitting rule uniformly among the rules admissible at that node;
- swap: pick uniformly a parent–child pair of internal nodes and exchange their splitting rules; if both children of the parent carry the same rule, exchange the parent's rule with that of both children.
If no admissible move of the selected type exists, the state is unchanged. The proposal $\mathfrak{E}^*$ is accepted with probability $\min\{Q(\mathfrak{E}^*,\mathfrak{E})p(\mathfrak{E}^*\mid\mathbf{y})/(Q(\mathfrak{E},\mathfrak{E}^*)p(\mathfrak{E}\mid\mathbf{y})),1\}$, where $Q$ is the resulting proposal kernel (tree index, move type and uniform choices included); otherwise the state is unchanged. The chain $(\mathfrak{E}_t)_{t\ge0}$ starts at $\mathfrak{E}_0=$ the ensemble of $m$ trivial trees. For $\mathcal{A}\subset\Omega_{\mathrm{TSE},m}$, $\tau_{\mathcal{A}}=\min\{t\ge0:\mathfrak{E}_t\in\mathcal{A}\}$ (no burn-in discarded). $P$ and $E$ denote probability and expectation over the algorithmic randomness **with the data $\mathcal{D}_n$ held fixed**; thus $E[\tau_{\mathcal{A}}]$ is a random variable measurable with respect to $\mathcal{D}_n$.

*The two settings.* Fix $0<\delta<1$.
(i) $2\le m\le m'$, all four move types allowed ($\pi_g,\pi_p,\pi_c,\pi_s>0$), and $\sigma^2,\lambda,\boldsymbol{\pi},p_{TSE}$ otherwise arbitrary fixed choices as above; target $\mathcal{A}=\mathrm{OPT}_m(f^*,(q_{\max}-2)(q_{\min}-2)-2)$ (note $q_{\min}\ge4$ makes this tolerance $\ge2$).
(ii) $2\le m<m'$, change and swap disallowed ($\pi_c=\pi_s=0$, $\pi_g,\pi_p>0$), and additionally $q_{\max}\ge q_{\min}+1$; target $\mathcal{A}=\mathrm{OPT}_m(f^*,q_{\max}-q_{\min}-1)$ (tolerance $\ge0$).

*What is asked.* In each setting the guarantee has the form: there exist $N<\infty$ and $c>0$, depending only on the fixed quantities $b,d,\nu,f^*,m,m',q_1,\dots,q_{m'},\sigma^2,\lambda,\boldsymbol{\pi},p_{TSE}$, the noise law and $\delta$ (but **not** on $n$), such that for all $n\ge N$, with $\mathbb{P}_n$-probability at least $1-\delta$,
$$E[\tau_{\mathcal{A}}]\ \ge\ c\,n^{a},$$
with the exponent $a$ a constant in $n$ (it may depend on the fixed parameters, e.g. on $q_1,\dots,q_{m'}$). Determine, for setting (i) and for setting (ii), the **largest** such exponent $a$ for which this guarantee is valid simultaneously for every admissible fixed configuration described above (with $b,d,m,m',q_i$, etc. held fixed as $n\to\infty$). Report the answer as the pair of sharp lower-bound orders $\big(\Omega(n^{a_{(i)}}),\ \Omega(n^{a_{(ii)}})\big)$, with no logarithmic factors and with any dependence on the fixed parameters displayed explicitly in the exponent.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(\Omega(n^{1/2}),\ \Omega(n^{q_{\min}/2-1}))
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\left(\Omega\!\left(n^{\frac{q_--1}{2}\left\lceil \frac{q_+}{q_--1}\right\rceil}\right),\ 
\Omega\!\left(n^{\frac{q_--1}{2}\left((q_-+2)(q_+-1)+q_--1\right)}\right)\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed pair does not match the reference pair \((\Omega(n^{1/2}),\Omega(n^{q_{\min}/2-1}))\). Both proposed exponents differ from the authoritative exponents.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(q_-=q_{\min}\) and \(q_+=q_{\max}\). My best-guess sharp uniform lower-bound orders are

\[
\boxed{\left(\Omega\!\left(n^{\frac{q_--1}{2}\left\lceil \frac{q_+}{q_--1}\right\rceil}\right),\ 
\Omega\!\left(n^{\frac{q_--1}{2}\left((q_-+2)(q_+-1)+q_--1\right)}\right)\right)} .
\]

Equivalently, the exponents are
\[
a_{(i)}=\frac{q_--1}{2}\left\lceil \frac{q_+}{q_--1}\right\rceil,\qquad
a_{(ii)}=\frac{q_--1}{2}\left((q_-+2)(q_+-1)+q_--1\right).
\]

I reached these by tracking the hardest polynomially reachable metastable tree shapes: each required block of redundant same-fit grows contributes a factor \(n^{1/2}\), and the chosen target tolerances make the relevant “last intermediate” state lie just outside \(\mathrm{OPT}_m(\cdot)\).

</details>

---

<a id="problem-319"></a>
## Problem `319` (Error #75) — `stat.ML` · `formula`

- **来源论文**：[Source-Optimal Training is Transfer-Suboptimal](https://arxiv.org/abs/2511.08401) (`2511.08401v1` · 分类 `stat.ML, cs.LG, math.ST, stat.TH` · 批次 `qa_v9x`)
- **原文定位**：`Corollary \ref{isotropic-asymptotic-benefit} (isotropic asymptotic transfer boundary), Section 3.2`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `11.7 min (704s)` · 轮数 `1` · Shell/Python/Sage 命令 `4` 次 · Output Tokens `36,421` · [下载完整沙盒轨迹 (`traces/problem_0319.jsonl.gz`)](../../traces/problem_0319.jsonl.gz)

### 完整题面 (Problem Statement)

In the L2-SP ridge transfer setting, let $X_i=Z_i\Sigma_i^{1/2}$ with $\Sigma_0=\Sigma_1=I$ and $Z_i$ having i.i.d. mean-zero, variance-one entries with finite $2+\epsilon$ moments (Bai–Silverstein conditions), $y_i=X_iw_i+\epsilon_i$, $\epsilon_i\sim N(0,\sigma_i^2I)$ independent. Take $p,n_i\to\infty$ with $p/n_i\to\gamma_i>1$ and ridge penalties scaled as $\lambda_i=\tau_i n_i$ with $\tau_i>0$ fixed. The estimators are $\hat\beta_0(\lambda_0)=(X_0^\top X_0+\lambda_0I)^{-1}X_0^\top y_0$, the from-scratch $\hat\beta_1^{S}(\lambda_1)=(X_1^\top X_1+\lambda_1I)^{-1}X_1^\top y_1$, and the transfer estimator $\hat\beta_1^{TL}(\lambda_1)=(X_1^\top X_1+\lambda_1I)^{-1}(X_1^\top y_1+\lambda_1\hat\beta_0(\lambda_0))$; risks are $\mathbb{E}\|\hat\beta-w_1\|^2$. In this deterministic-equivalent limit the transfer-benefit condition $R^{TL}(\lambda_1)<R^{S}(\lambda_1)$ reduces to $2\langle w_0,w_1\rangle > T$, where $T$ is independent of $\tau_1,\gamma_1,\sigma_1$. Give $T$ in closed form using only elementary functions of $\tau_0,\gamma_0,\|w_0\|^2,\sigma_0^2$ (no resolvents, fixed-point quantities, or limits).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\|w_0\|^2\left(1+\frac{\tau_0^2-\tau_0\sqrt{\tau_0^2+4\gamma_0}}{2\gamma_0}\right)+\frac{\sigma_0^2}{2}\left(\sqrt{\tau_0^2+4\gamma_0}-\tau_0\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
T=
\left(1-\frac{\tau_0}
{\sqrt{(\gamma_0+\tau_0+1)^2-4\gamma_0}}\right)\|w_0\|^2
+\frac{\gamma_0\sigma_0^2}
{\sqrt{(\gamma_0+\tau_0+1)^2-4\gamma_0}}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed threshold is not mathematically equivalent to the reference. Both the coefficient of \(\|w_0\|^2\) and the coefficient of \(\sigma_0^2\) differ from those in the ground-truth expression.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(C_i=X_i^\top X_i/n_i\) and \(Q_i=(C_i+\tau_iI)^{-1}\), so that \(\lambda_iA_i=\tau_iQ_i\). At deterministic-equivalent order, independence of the two designs gives
\[
R^{TL}-R^{S}
=\kappa_1\left(\mathbb E\|\hat\beta_0\|^2
-2\left\langle\mathbb E\hat\beta_0,w_1\right\rangle\right),
\qquad
\kappa_1=\tau_1^2\lim_{p\to\infty}\frac1p\operatorname{tr}Q_1^2>0.
\]

For the source, define
\[
\alpha=\lim\frac1p\operatorname{tr}(I-\tau_0Q_0).
\]
The Marchenko–Pastur law, including its atom at zero, gives
\[
\alpha=\frac{\gamma_0+1+\tau_0-d_0}{2\gamma_0},\qquad
d_0=\sqrt{(\gamma_0+1+\tau_0)^2-4\gamma_0}.
\]
Since \(\alpha'=-\alpha/d_0\),
\[
\lim\frac1p\operatorname{tr}(I-\tau_0Q_0)^2
=\alpha\left(1-\frac{\tau_0}{d_0}\right),\qquad
\lim\frac1{n_0}\operatorname{tr}(C_0Q_0^2)
=\frac{\gamma_0\alpha}{d_0}.
\]
Consequently,
\[
\mathbb E\hat\beta_0\sim\alpha w_0,\qquad
\mathbb E\|\hat\beta_0\|^2\sim
\alpha\left(1-\frac{\tau_0}{d_0}\right)\|w_0\|^2
+\frac{\gamma_0\alpha}{d_0}\sigma_0^2.
\]
Because \(\alpha,\kappa_1>0\), dividing the benefit inequality by \(\alpha\kappa_1\) yields the requested threshold:
\[
\boxed{\displaystyle
T=
\left(1-\frac{\tau_0}
{\sqrt{(\gamma_0+\tau_0+1)^2-4\gamma_0}}\right)\|w_0\|^2
+\frac{\gamma_0\sigma_0^2}
{\sqrt{(\gamma_0+\tau_0+1)^2-4\gamma_0}}
}.
\]

</details>

---

<a id="problem-882"></a>
## Problem `882` (Error #236) — `stat.ML` · `tuple`

- **来源论文**：[Minimax Statistical Estimation under Wasserstein Contamination](https://arxiv.org/abs/2308.01853) (`2308.01853v1` · 分类 `stat.ML, cs.LG, math.ST, stat.TH` · 批次 `qa_v9y`)
- **原文定位**：`Theorem \ref{thm: pointwise density bounds} (Pointwise Density Distribution Shift)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `30.1 min (1808s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `97,018` · [下载完整沙盒轨迹 (`traces/problem_0882.jsonl.gz`)](../../traces/problem_0882.jsonl.gz)

### 完整题面 (Problem Statement)

For $s,L>0$ let $l=\lfloor s\rfloor$ and let $\Sigma(s,L)=\{f:\mathbb{R}\to\mathbb{R}: |f^{(l)}(x)-f^{(l)}(x')|\le L|x-x'|^{s-l}\ \forall x,x'\}$, and let $\mathcal{P}(s,L)$ be the probability densities in $\Sigma(s,L)$. Let $f\in\mathcal{P}(s,L)$ be the clean density and suppose one observes $X_1',\dots,X_n'\sim_{iid}\tilde f$ with $\tilde f\in\mathcal{P}(s,L)$ and $W_2(f,\tilde f)\le\ep\le1$. The goal is to estimate $f(x_0)$ at a fixed $x_0$ under squared error loss, with minimax risk $\mathcal{M}_I(\ep;n,s,L)$. Give the lower and upper bounds established for this risk, up to constant factors, as expressions in $n$, $\ep$ and $s$ (each is a maximum of two terms).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
$n^{-2s/(2s+1)}\vee \ep^{4s/(2s+1)}\ \lesssim\ \mathcal{M}_I(\ep;n,s,L)\ \lesssim\ n^{-2s/(2s+1)}\vee \ep^{2s/(s+2)}$
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
c_{s,L}\left(
n^{-\frac{2s}{2s+1}}\ \vee\ \ep^{\frac{4s}{2s+3}}
\right)
\;\le\;
\mathcal M_I(\ep;n,s,L)
\;\le\;
C_{s,L}\left(
n^{-\frac{2s}{2s+1}}\ \vee\ \ep^{\frac{2s}{s+2}}
\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The lower-bound contamination term is \(\epsilon^{4s/(2s+3)}\) in the model’s final answer, but the reference requires \(\epsilon^{4s/(2s+1)}\). The sampling term and upper bound match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

With constants depending only on \(s,L\), the established bounds are

\[
\boxed{
c_{s,L}\left(
n^{-\frac{2s}{2s+1}}\ \vee\ \ep^{\frac{4s}{2s+3}}
\right)
\;\le\;
\mathcal M_I(\ep;n,s,L)
\;\le\;
C_{s,L}\left(
n^{-\frac{2s}{2s+1}}\ \vee\ \ep^{\frac{2s}{s+2}}
\right)
}
\]

i.e. the lower bound is the max of the usual sampling term and \(\ep^{4s/(2s+3)}\), while the known upper bound is the max of the usual sampling term and \(\ep^{2s/(s+2)}\).

</details>

---
