# `cs.DS` — HY4 (`Hy-dev1016-R2`) 错误题目详单（4 / 8 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#7](#problem-33) | `33` | `other` | [`2309.05206`](https://arxiv.org/abs/2309.05206) | 是 (`True`) | `completed` · 32.1m · 0 cmds |
| [#135](#problem-536) | `536` | `other` | [`2606.12179`](https://arxiv.org/abs/2606.12179) | 是 (`True`) | `completed` · 19.7m · 0 cmds |
| [#201](#problem-780) | `780` | `other` | [`2608.00840`](https://arxiv.org/abs/2608.00840) | 否 (`False`) | `completed` · 5.0m · 0 cmds |
| [#242](#problem-900) | `900` | `other` | [`2408.08486`](https://arxiv.org/abs/2408.08486) | 否 (`False`) | `completed` · 2.7m · 0 cmds |

---

<a id="problem-33"></a>
## Problem `33` (Error #7) — `cs.DS` · `tuple`

- **来源论文**：[Influence Maximization in Ising Models](https://arxiv.org/abs/2309.05206) (`2309.05206v1` · 分类 `cs.DS, cs.SI, math.PR` · 批次 `qa_extract17`)
- **原文定位**：`Lemma 3.8 (lem:step1), Step 1 of the algorithm`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_no_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `32.1 min (1924s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `96,541` · [下载完整沙盒轨迹 (`traces/problem_0033.jsonl.gz`)](../../traces/problem_0033.jsonl.gz)

### 完整题面 (Problem Statement)

Fix integers $\Delta\ge 3$ and $k\ge 2$, both regarded as absolute constants (all hidden constants below may depend on $\Delta$ and $k$, but on nothing else).

Let $G=(V,E)$ be a finite simple undirected unweighted graph with $|V|=n$ and maximum degree at most $\Delta$; $G$ need not be connected. Write $\mathrm{dist}_G(u,v)$ for the number of edges on a shortest $u$–$v$ path in $G$ (and $+\infty$ if $u,v$ lie in different components), and for non-empty $A,B\subseteq V$ put $\mathrm{dist}_G(A,B)=\min_{u\in A,\,v\in B}\mathrm{dist}_G(u,v)$. For an integer $t\ge 1$, $G^{\le t}$ denotes the graph on the same vertex set $V$ in which distinct $u,v$ are adjacent iff $\mathrm{dist}_G(u,v)\le t$; for $S\subseteq V$, $G[S]$ denotes the subgraph induced by $S$.

Fix a radius $r\in\mathbb{N}^+$ and define a graph $H=(V_H,E_H)$ by:
- $V_H$ consists of all non-empty subsets $T\subseteq V$ with $|T|\le k$ such that $G^{\le 2r+1}[T]$ is connected;
- two distinct $T_1,T_2\in V_H$ are adjacent iff $G^{\le 2r+1}[T_1\cup T_2]$ is connected, equivalently iff $\mathrm{dist}_G(T_1,T_2)\le 2r+1$.

Computational model and task. The input is $G$ alone, given by adjacency lists with the vertices labelled $1,\dots,n$; no auxiliary structure (in particular, not $G^{\le 2r+1}$, and no distances) is provided, and everything needed must be derived from $G$ within the running time counted. The machine is a deterministic word RAM with words of $\Theta(\log(n+r))$ bits, on which arithmetic, comparisons, and indirect addressing (array indexing) take unit time. The required output is an explicit representation of $H$: a list of all vertices of $H$, each labelled by the at most $k$ vertex indices forming its subset $T$, together with the adjacency lists of $H$; thus any algorithm must spend time at least proportional to the size of this output. Let $T_{\mathrm{construct}}$ denote the minimum, over deterministic algorithms performing this task, of their worst-case running time on inputs $G$ with $n$ vertices of maximum degree at most $\Delta$ and the given $r$.

Let $N=|V_H|$ and let $D$ be the maximum degree of $H$.

Give asymptotic upper bounds on $N$, on $D$, and on $T_{\mathrm{construct}}$, as functions of $n$ and $r$, in the joint regime $n,r\to\infty$. The bounds on $N$ and $D$ must hold for every admissible $G$ (worst case, uniform in $n$ and $r$), not just for a particular instance.

Optimality requirement (to make the answer unique): each of the three bounds must be the tightest possible, i.e. it must be valid for all admissible inputs and must not be replaceable by an asymptotically smaller function of $(n,r)$; concretely, for each of the three quantities there must exist families of admissible inputs with $n,r\to\infty$ whose value matches your stated bound up to the constants hidden by the $O(\cdot)$ symbols appearing anywhere in your expression. Two expressions describing the same class of bounding functions count as the same answer.

Report your answer as the triple $(N,\,D,\,T_{\mathrm{construct}})$ of asymptotic expressions in $n$ and $r$ using $O(\cdot)$ notation.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(N,\,D,\,T_{\mathrm{construct}})=\left(O(n)\cdot e^{O(r)},\; e^{O(r)},\; O(n)\cdot e^{O(r)}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\left(
O\!\left(n\min\{n,(\Delta-1)^{2r}\}^{k-1}\right),\;
O\!\left(\min\{n,(\Delta-1)^{2r}\}^{k}\right),\;
O\!\left(n\min\{n,(\Delta-1)^{2r}\}^{2k-1}\right)
\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer is not equivalent to the reference triple. Its min{n, (Δ−1)^(2r)} factors impose polynomial caps in n and fixed exponential rates, whereas the reference specifies O(n)e^{O(r)}, e^{O(r)}, and O(n)e^{O(r)}. These describe different classes of bounds in the joint regime.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(b=\Delta-1\) and \(B=b^{2r}\). This is the same \(O\)-class as \(b^{2r+1}\), the maximum possible size of a radius-\((2r+1)\) ball up to \(\Delta\)-dependent constants.

**Upper bounds.** For any \(s\le k\), a connected \(s\)-set in \(G^{\le 2r+1}\) has an ordering where each new vertex is within \(G\)-distance \(2r+1\) of an earlier one. Thus
\[
N_s=O\!\left(n^s\right),\qquad N_s=O\!\left(nB^{s-1}\right),
\]
so the \(s=k\) term dominates:
\[
N=O\!\left(n\min\{n,B\}^{k-1}\right).
\]

For fixed \(T\in V_H\), an adjacent \(S\) of size \(u\) can be ordered starting with a vertex in \(\bigcup_{t\in T}B_G(t,2r+1)\), then extending similarly. Hence
\[
\deg_H(T)=O\!\left(\sum_{u\le k}\min\{n^u,B^u\}\right)
=O\!\left(\min\{n,B\}^k\right),
\]
so
\[
D=O\!\left(\min\{n,B\}^k\right).
\]
Consequently the output has
\[
O\!\left(N+ND\right)
=
O\!\left(n\min\{n,B\}^{2k-1}\right)
\]
list entries.

**Tightness and construction.** The bounds are attained up to constants by bounded-degree graphs whose \((2r+1)\)-st power has linear edge density on \(\Theta(B)\) vertices: for small sizes use a depth-\(r\) \((\Delta-1)\)-ary ball; for larger sizes \(m\le cB\), a standard non-backtracking-walk second-moment argument for random \(\Delta\)-regular graphs gives \(\mathbb E|B_G(v,2r+1)|=\Omega(m)\). Pruning gives a linear-size induced subgraph in the power with linear minimum degree. Path counting then gives \(\Omega(m^k)\) vertices of \(H\), \(\Omega(m^k)\) degree for some vertex, and \(\Omega(m^{2k})\) edges of \(H\). Using one such graph when \(n=O(B)\), and disjoint copies of one of size \(\Theta(B)\) when \(n\gtrsim B\), plus harmless rounding/parity adjustments, matches all three bounds.

The upper time bound is achievable deterministically without building \(G^{\le 2r+1}\): enumerate balls in \(G\) by BFS with local visited marks; grow ordered connected subsets, charging each BFS scan to its distinct extensions (multiplicity \(\le k\)); pad subsets to length \(k\) and radix-sort/deduplicate; then do the same enumeration from each \(T\) to list its neighbors. Since \(k\) is fixed, every admissible set/neighbor is generated only \(O(1)\) times before sorting, so the running time is linear in the actual output size. Thus the worst-case output size above is a matching construction time.

\[
\boxed{
\left(
O\!\left(n\min\{n,(\Delta-1)^{2r}\}^{k-1}\right),\;
O\!\left(\min\{n,(\Delta-1)^{2r}\}^{k}\right),\;
O\!\left(n\min\{n,(\Delta-1)^{2r}\}^{2k-1}\right)
\right)
}
\]

</details>

---

<a id="problem-536"></a>
## Problem `536` (Error #135) — `cs.DS` · `asymptotic_order`

- **来源论文**：[Nearly Instance Optimal Sparse Matrix Approximation from Matrix-Vector Products](https://arxiv.org/abs/2606.12179) (`2606.12179v1` · 分类 `cs.DS, cs.NA, math.NA` · 批次 `qa_v9y`)
- **原文定位**：`Theorem \ref{thm:main_upper} (Upper Bound)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `19.7 min (1179s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `63,050` · [下载完整沙盒轨迹 (`traces/problem_0536.jsonl.gz`)](../../traces/problem_0536.jsonl.gz)

### 完整题面 (Problem Statement)

**Notation and query model.** Fix integers $n,m\ge 1$. For a binary matrix $\bv{S}\in\{0,1\}^{n\times m}$ and a positive integer $k$, repeatedly delete every row and every column of the current matrix that contains $\le k$ ones (all counts taken inside the currently surviving submatrix), until no further row or column can be deleted; $\bv{S}$ is *$k$-degenerate* if this process ends with an empty matrix, and $\degen(\bv{S})$ is the smallest such $k$. Write $d=\degen(\bv{S})$ and assume $\bv{S}\neq\bv{0}$, so $d\ge 1$.

An unknown matrix $\bv{A}\in\R^{n\times m}$ is accessible only through *matrix-vector (matvec) queries*: the algorithm may pick $\bv{x}\in\R^{m}$ and receive $\bv{A}\bv{x}$, or pick $\bv{x}\in\R^{n}$ and receive $\bv{A}^T\bv{x}$. The pattern $\bv{S}$ is known, and $\epsilon,\delta\in(0,1)$ are given. Here $\circ$ is the entrywise product, $\|\bv{M}\|_F=(\sum_{i,j}M_{i,j}^2)^{1/2}$, $\|\bv{u}\|_2$ is the Euclidean norm, $\nnz$ counts nonzeros, and $\bv{M}^+$ is the Moore–Penrose pseudoinverse. Row and column slices $\bv{M}_{r,:},\bv{M}_{:,c}$ are treated as column vectors. For a binary vector $\bv{s}\in\{0,1\}^N$ let $|\bv{s}|$ be its number of ones and $\mathrm{supp}(\bv{s})$ its support; $\bv{I}_{\bv{s}}^T\in\R^{N\times|\bv{s}|}$ is the extension operator that places the coordinates of a length-$|\bv{s}|$ vector at the indices of $\mathrm{supp}(\bv{s})$ (in increasing order) and zeros elsewhere; for $\bv{H}\in\R^{q\times N}$, $\bv{H}_{:,\bv{s}}\in\R^{q\times|\bv{s}|}$ is the submatrix of columns indexed by $\mathrm{supp}(\bv{s})$.

**Fact (Gaussian sketching of a sparse vector).** Let $\bv{y}\in\R^N$, $\bv{s}\in\{0,1\}^N$, and let $\bv{H}\in\R^{q\times N}$ have i.i.d. standard Gaussian entries with $q\ge|\bv{s}|+2$. Put $\hat{\bv{y}}=\bv{I}_{\bv{s}}^T(\bv{H}_{:,\bv{s}})^+\bv{H}\bv{y}$. Then
$$\E\big[\|\hat{\bv{y}}-\bv{s}\circ\bv{y}\|_2^2\big]\le\frac{|\bv{s}|}{q-|\bv{s}|-1}\,\|\bv{y}-\bv{s}\circ\bv{y}\|_2^2 .$$

**The algorithm.** Input: $\bv{S}$, matvec access to $\bv{A}$, $\epsilon$, $\delta$.
1. Compute $d=\degen(\bv{S})$. Let $q$ be the smallest positive integer such that the bound in the Fact above guarantees $\E[\|\hat{\bv{y}}-\bv{s}\circ\bv{y}\|_2^2]\le\frac{\epsilon\delta}{2}\|\bv{y}-\bv{s}\circ\bv{y}\|_2^2$ simultaneously for every $\bv{y}$ and every binary pattern $\bv{s}$ with $|\bv{s}|\le 4d$.
2. Set $t\gets 1$, $\mathcal{R}^{done}=\mathcal{C}^{done}=\emptyset$, and work on a copy of $\bv{S}$. While $\nnz(\bv{S})>0$ (this loop only prepares query vectors; no queries are issued yet):
   * $\bv{S}^{t,1}\gets\bv{S}$; let $\mathcal{R}^t$ be the indices of all rows of the current $\bv{S}$ with $\le 4d$ ones. Draw $\bv{Z}^t\in\R^{m\times q}$ with i.i.d. standard Gaussian entries and set its rows indexed by $\mathcal{C}^{done}$ to zero. Update $\mathcal{R}^{done}\gets\mathcal{R}^{done}\cup\mathcal{R}^t$ and zero out the rows $\mathcal{R}^t$ of $\bv{S}$.
   * $\bv{S}^{t,2}\gets\bv{S}$; let $\mathcal{C}^t$ be the indices of all columns of the current $\bv{S}$ with $\le 4d$ ones. Draw $\bv{W}^t\in\R^{n\times q}$ with i.i.d. standard Gaussian entries and set its rows indexed by $\mathcal{R}^{done}$ to zero. Update $\mathcal{C}^{done}\gets\mathcal{C}^{done}\cup\mathcal{C}^t$ and zero out the columns $\mathcal{C}^t$ of $\bv{S}$.
   * $t\gets t+1$.
   Let $T$ be the number of completed iterations of this loop.
3. Issue all $2qT$ queries at once (non-adaptively): $\bv{R}^i\gets\bv{A}\bv{Z}^i$ and $\bv{L}^i\gets\bv{A}^T\bv{W}^i$ for $i=1,\dots,T$.
4. Initialize $\tilde{\bv{B}}\gets\bv{0}$. For $i=1,\dots,T$: for each $r\in\mathcal{R}^i$, set $\bv{s}\gets\bv{S}^{i,1}_{r,:}$, $\bv{H}\gets(\bv{Z}^i)^T$ and $\tilde{\bv{B}}_{r,:}\gets\bv{I}_{\bv{s}}^T(\bv{H}_{:,\bv{s}})^+\bv{R}^i_{r,:}$; for each $c\in\mathcal{C}^i$, set $\bv{s}\gets\bv{S}^{i,2}_{:,c}$, $\bv{H}\gets(\bv{W}^i)^T$ and $\tilde{\bv{B}}_{:,c}\gets\bv{I}_{\bv{s}}^T(\bv{H}_{:,\bv{s}})^+\bv{L}^i_{c,:}$. Return $\tilde{\bv{B}}$.

This algorithm runs in time polynomial in $n,m$ and, with probability $1-\delta$, returns $\tilde{\bv{B}}=\bv{S}\circ\tilde{\bv{B}}$ with $\|\bv{A}-\tilde{\bv{B}}\|_F\le(1+\epsilon)\|\bv{A}-\bv{S}\circ\bv{A}\|_F$.

**Question.** The total number of matvec queries issued is $2qT$. Determine this total as one simplified big-$O$ expression in $d,\epsilon,\delta,n,m$, using the smallest admissible $q$ from Step 1 and the worst-case bound on the number of rounds $T$ that the $\le 4d$ peeling rule guarantees for every pattern $\bv{S}\in\{0,1\}^{n\times m}$ with $\degen(\bv{S})=d$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
O\!\left(\frac{d}{\epsilon\delta}\log(n+m)\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\,2qT=O\!\left(\frac{d}{\epsilon\delta}\left(1+\log\frac{\min\{n,m\}}{d}\right)\right)\,
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer has a factor \(1+\log(\min\{n,m\}/d)\), whereas the reference has \(\log(n+m)\). These factors are not asymptotically equivalent across the allowed parameters, so the final answer does not match the reference.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(K=4d\) and \(M=\min\{n,m\}\).

- From the sketching fact, the worst case among \(|s|\le K\) is \(|s|=K\), so
\[
q_{\min}=\left\lceil K+1+\frac{2K}{\epsilon\delta}\right\rceil
=\left\lceil 4d+1+\frac{8d}{\epsilon\delta}\right\rceil
=\Theta\!\left(\frac d{\epsilon\delta}\right).
\]

- For \(T\), use that \(\degen(S)=d\) implies every current \(r\times c\) submatrix has at most \(d(r+c)\) nonzeros.

Let \(r_t,c_t\) be the surviving row/column counts at the start of round \(t\). After a row-peeling step, any surviving row has degree \(>K\), hence
\[
(K+1)r_{t+1}\le d(r_{t+1}+c_t)
\quad\Rightarrow\quad
r_{t+1}<\frac{c_t}{3}.
\]
In particular \(r_2<\frac m3\) and \(r_2\le n\), so \(r_2\le M\).

For \(t\ge2\), every surviving column survived the previous column-peeling step, so it also has degree \(>K\):
\[
(K+1)c_t\le d(r_t+c_t)
\quad\Rightarrow\quad
c_t<\frac{r_t}{3}.
\]
Thus for \(t\ge2\),
\[
r_{t+1}<\frac{c_t}{3}<\frac{r_t}{9}.
\]
If the process has not ended after round \(t\), then at the next round there are columns of degree \(>K\), so \(r_{t+1}>K\). Hence
\[
K<r_T<\frac{r_2}{9^{T-2}}\le \frac{M}{9^{T-2}},
\]
giving
\[
T=O\!\left(1+\log\frac{M}{d}\right)
=O\!\left(1+\log\frac{\min\{n,m\}}{d}\right).
\]
This logarithmic order is tight up to constants by layered \(d\)-degenerate examples.

Therefore
\[
2qT
=O\!\left(\frac d{\epsilon\delta}\left(1+\log\frac{\min\{n,m\}}d\right)\right).
\]

\[
\boxed{\,2qT=O\!\left(\frac{d}{\epsilon\delta}\left(1+\log\frac{\min\{n,m\}}{d}\right)\right)\,}
\]

</details>

---

<a id="problem-780"></a>
## Problem `780` (Error #201) — `cs.DS` · `tuple`

- **来源论文**：[Sublinear Time Eigenvector Approximation via Column Sampling](https://arxiv.org/abs/2608.00840) (`2608.00840v1` · 分类 `cs.DS, cs.NA, math.NA` · 批次 `qgen39_v9z`)
- **原文定位**：`Theorem \ref{thm:sq-eigvec} (Section \ref{sec:qram})`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `5.0 min (298s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `13,511` · [下载完整沙盒轨迹 (`traces/problem_0780.jsonl.gz`)](../../traces/problem_0780.jsonl.gz)

### 完整题面 (Problem Statement)

**Access model.** Let $\mathbf{A}\in\mathbb{R}^{n\times n}$ be symmetric with $\|\mathbf{A}\|_F>0$ and eigenvalues $\lambda_1(\mathbf{A})\ge\dots\ge\lambda_n(\mathbf{A})$. Sampling-and-query access $\mathrm{SQ}(\mathbf{A})$ means that each of the following operations costs one query: (a) query any entry $\mathbf{A}_{ij}$; (b) query any row norm $\|\mathbf{A}_{i,:}\|_2$; (c) query $\|\mathbf{A}\|_F$; (d) draw an index $i\in[n]$ with probability $p_i:=\|\mathbf{A}_{i,:}\|_2^2/\|\mathbf{A}\|_F^2$; (e) draw a pair $(i,j)$ with probability $\mathbf{A}_{ij}^2/\|\mathbf{A}\|_F^2$. All samples are independent. Let $\epsilon,\delta\in(0,1)$.

**The algorithm whose complexity is asked about.** Fix an expected sample size $s\ge 1$ and a sufficiently large absolute constant $c>0$, and run:
1. Draw $K\sim\mathrm{Poisson}(s)$, then draw $K$ i.i.d. indices $i_1,\dots,i_K$ from $(p_1,\dots,p_n)$; let $S=(i_1,\dots,i_K)$ be the ordered list (repetitions allowed).
2. Define $\mathbf{C}\in\mathbb{R}^{n\times K}$ by, for $j\in[n]$, $q\in[K]$,
\[\mathbf{C}_{jq}=\begin{cases}0,& j=i_q,\\ 0,& j\ne i_q\ \text{and}\ \|\mathbf{A}_{j,:}\|_2^2\|\mathbf{A}_{i_q,:}\|_2^2\le \dfrac{\epsilon^2\|\mathbf{A}\|_F^2|\mathbf{A}_{j i_q}|^2}{c\log^4 n},\\[4pt] \dfrac{\mathbf{A}_{j i_q}}{\sqrt{s\,p_{i_q}}},&\text{otherwise,}\end{cases}\]
and define the symmetric $K\times K$ matrix $\mathbf{B}$ by $\mathbf{B}_{pq}=\mathbf{C}_{i_p q}/\sqrt{s\,p_{i_p}}$.
3. Compute all eigenpairs $(\tilde\lambda_i,\mathbf{x}_i)$ of $\mathbf{B}$ with $\|\mathbf{x}_i\|_2=1$, keep exactly those with $|\tilde\lambda_i|\ge \epsilon\|\mathbf{A}\|_F/2$, let $m$ be the number kept (an algorithm-determined quantity, not an input), and set $\mathbf{v}_i=\mathbf{C}\mathbf{x}_i/|\tilde\lambda_i|\in\mathbb{R}^n$.
4. *Entry query:* given $i\in[m]$ and $j\in[n]$, output the exact value $(\mathbf{v}_i)_j=\big(\sum_{q}\mathbf{C}_{jq}(\mathbf{x}_i)_q\big)/|\tilde\lambda_i|$ by querying the needed entries of row $j$ of $\mathbf{A}$ and the needed row norms.
5. *Sampling access:* to draw $j\in[n]$ from $\mathcal{D}_{\mathbf{v}_i}(j)=(\mathbf{v}_i)_j^2/\|\mathbf{v}_i\|_2^2$, use rejection sampling: repeatedly draw $j$ from $(p_1,\dots,p_n)$, compute $(\mathbf{v}_i)_j^2$ as in step 4, and accept with probability $\frac{(\mathbf{v}_i)_j^2/p_j}{M}$, where $M$ is a bound, valid on the success event below, on $\max_{j\in[n]}(\mathbf{v}_i)_j^2/p_j$; the algorithm uses the sharpest such bound $M$ that is known to hold.
No norm queries on the outputs are required: $\|\mathbf{v}_i\|_2$ need only be known up to a constant factor.

**Required guarantee.** With probability at least $1-\delta$ over the randomness of steps 1–3 (the "success event"), there is an absolute constant $C>1$ with $\|\mathbf{v}_i\|_2\in[1/C,C]$ for all $i\in[m]$, and, writing $\mathbf{u}_i=\mathbf{v}_i/\|\mathbf{v}_i\|_2$, $m_+=\#\{i:\tilde\lambda_i>0\}$, $m_-=\#\{i:\tilde\lambda_i<0\}$ (so $m=m_++m_-$), there is a bijection $\pi$ from $[m]$ onto the multiset $\{\lambda_1(\mathbf{A}),\dots,\lambda_{m_+}(\mathbf{A})\}\cup\{\lambda_{n-m_-+1}(\mathbf{A}),\dots,\lambda_n(\mathbf{A})\}$ (multiplicities counted) such that for every $i\in[m]$,
\[|\lambda_{\pi(i)}(\mathbf{A})-\tilde\lambda_i|\le \epsilon\|\mathbf{A}\|_F,\qquad \|\mathbf{A}\mathbf{u}_i-\lambda_{\pi(i)}(\mathbf{A})\mathbf{u}_i\|_2\le \epsilon\|\mathbf{A}\|_F,\]
and every eigenvalue of $\mathbf{A}$ outside this matched multiset has magnitude $<\epsilon\|\mathbf{A}\|_F$. (Adjusting $\epsilon$, $\delta$ and $c$ by absolute constant factors is allowed; the residual bound is stated for the unit-normalized vectors $\mathbf{u}_i$, which fixes the normalization.)

**Question.** Take $s$ to be the smallest expected sample size, up to constant factors, for which the above guarantee is known to hold for every symmetric $\mathbf{A}$ with $\mathrm{SQ}(\mathbf{A})$. For this algorithm, give the sharpest known query complexities to $\mathrm{SQ}(\mathbf{A})$, up to absolute constant factors, as an ordered triple: (i) the total number of preprocessing queries (steps 1–3, i.e. until all $\tilde\lambda_i$ and $\mathbf{x}_i$ are available); (ii) the additional queries needed to answer one entry query $(\mathbf{v}_i)_j$ for a specified $i\in[m]$, $j\in[n]$; (iii) the expected number of queries to draw one sample from $\mathcal{D}_{\mathbf{v}_i}$. Bounds (i) and (ii) are required to hold on the success event. Express each of the three quantities as an explicit function of $n,\epsilon,\delta$ only (not of $m$ or $K$), writing every logarithmic factor explicitly as a power of $\log n$ times a power of $\log\frac{1}{\epsilon\delta}$; do not suppress any logarithmic factors.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\frac{\log^{8} n}{\epsilon^{8}\delta^{2}}\log^{6}\frac{1}{\epsilon\delta},\ \frac{\log^{4} n}{\epsilon^{4}\delta}\log^{3}\frac{1}{\epsilon\delta},\ \frac{\log^{4} n}{\epsilon^{6}\delta}\log^{3}\frac{1}{\epsilon\delta}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\text{No such }s\text{ exists; the requested complexity triple is undefined.}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer says no such sample size exists and the complexity triple is undefined. This does not match the authoritative ground-truth triple of explicit query complexities.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

As stated, there is no such expected sample size \(s\).

Take any \(n\ge 2\) and let
\[
\mathbf A=\operatorname{diag}(1,\alpha,\ldots,\alpha),
\qquad 
0<\alpha<\sqrt{\frac{\epsilon^{-2}-1}{2(n-1)}} .
\]
Then
\[
\|\mathbf A\|_F^2=1+(n-1)\alpha^2<\epsilon^{-2},
\]
so \(\lambda_1(\mathbf A)=1>\epsilon\|\mathbf A\|_F\). Thus the required guarantee must output at least this eigenvalue.

But for every sampled column \(i_q\):

- if \(j=i_q\), the definition forces \(\mathbf C_{j q}=0\);
- if \(j\ne i_q\), then \(\mathbf A_{j i_q}=0\), hence the assigned value is also \(0\).

So \(\mathbf C=\mathbf 0\) and therefore \(\mathbf B=\mathbf 0\), regardless of \(K\) and \(s\). Step 3 keeps no eigenpairs, so \(m=0\) with probability \(1\). The unmatched eigenvalues are then all eigenvalues of \(\mathbf A\), including \(1\), but the guarantee would require \(1<\epsilon\|\mathbf A\|_F\), contradicting the choice of \(\alpha\).

Hence the success event has probability \(0\) for every \(s\ge1\), and no finite expected sample size satisfies the stated guarantee.

\[
\boxed{\text{No such }s\text{ exists; the requested complexity triple is undefined.}}
\]

</details>

---

<a id="problem-900"></a>
## Problem `900` (Error #242) — `cs.DS` · `formula`

- **来源论文**：[Accelerating Spectral Clustering on Quantum and Analog Platforms](https://arxiv.org/abs/2408.08486) (`2408.08486v1` · 分类 `cs.DS, math.DS, math.SP` · 批次 `qa_extract17`)
- **原文定位**：`Theorem 1 (label thm:analog_stb) and its proof`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `2.7 min (159s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `7,353` · [下载完整沙盒轨迹 (`traces/problem_0900.jsonl.gz`)](../../traces/problem_0900.jsonl.gz)

### 完整题面 (Problem Statement)

A circuit-based analog computer performs matrix–vector multiplication through the continuous-time dynamics dx(t)/dt = L_0 ω_0 U (A y − x(t)), where A is the (nonnegative) conductance matrix storing the matrix to be multiplied, y is the input vector, L_0 is the DC loop gain, ω_0 is the 3-dB bandwidth, and U = D = diag_j( 1/(1+Σ_i A_{ji}) ). Every component starts from the same value x_j(0) = x_0. Give the exact expression for the minimum time T after which the deviation of every component from its own steady-state value is at most the error tolerance ε, written in terms of L_0, ω_0, A, y, x_0 and ε (explicitly define any auxiliary constants you introduce).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
T=\max_{j}\frac{1}{\beta_j}\ln\!\left(\frac{x_{0}\beta_j-\alpha_j}{\epsilon}\right),\quad \beta_j=\frac{L_{0}\omega_{0}}{1+\sum_{i}A_{ji}},\quad \alpha_j=L_0\omega_0\frac{\sum_{i}A_{ji}y_{i}}{1+\sum_{i}A_{ji}}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
T=\frac{1}{L_0\omega_0}\max_j (1+s_j)\,
\ln_+\!\left(\frac{|x_0-b_j|}{\varepsilon}\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed expression is not equivalent to the reference. Since \(\alpha_j=\beta_j b_j\), the reference uses \(\ln(\beta_j(x_0-b_j)/\epsilon)\), whereas the model uses \(\ln_+(|x_0-b_j|/\epsilon)\). The model omits the factor \(\beta_j\) inside the logarithm and introduces an absolute value and truncation at zero.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Since \(U=D\) is diagonal, the components decouple. For each row \(j\), define
\[
s_j:=\sum_i A_{ji},\qquad b_j:=(Ay)_j=\sum_i A_{ji}y_i,
\qquad \ln_+ r:=\ln(\max\{1,r\})\quad(r\ge 0).
\]
Then \(x_j^\star=b_j\) and
\[
x_j(t)-x_j^\star=(x_0-b_j)\exp\!\left(-\frac{L_0\omega_0}{1+s_j}t\right).
\]
Thus the exact earliest settling time is
\[
\boxed{\displaystyle
T=\frac{1}{L_0\omega_0}\max_j (1+s_j)\,
\ln_+\!\left(\frac{|x_0-b_j|}{\varepsilon}\right)
}
\]
assuming \(L_0>0,\omega_0>0,\varepsilon>0\). This returns \(T=0\) when all components are already within tolerance.

</details>

---
