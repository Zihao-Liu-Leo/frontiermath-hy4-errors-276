# `cs.DM` — HY4 (`Hy-dev1016-R2`) 错误题目详单（3 / 16 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#20](#problem-100) | `100` | `unknown` | [`2505.23162`](https://arxiv.org/abs/2505.23162) | 否 (`False`) | `completed` · 47.3m · 19 cmds |
| [#46](#problem-224) | `224` | `discrete` | [`2506.19284`](https://arxiv.org/abs/2506.19284) | 是 (`True`) | `completed` · 20.5m · 2 cmds |
| [#62](#problem-283) | `283` | `discrete` | [`2308.11033`](https://arxiv.org/abs/2308.11033) | 是 (`True`) | `completed` · 17.7m · 0 cmds |

---

<a id="problem-100"></a>
## Problem `100` (Error #20) — `cs.DM` · `formula`

- **来源论文**：[Large induced subgraph with a given pathwidth in outerplanar graphs](https://arxiv.org/abs/2505.23162) (`2505.23162v1` · 分类 `cs.DM, math.CO` · 批次 `hard42_new`)
- **原文定位**：`Section 1 (Introduction), the paragraph deriving the upper bound $M_3\le 23$ via weak dual trees, Scheffler's pathwidth-of-trees characterization and the face count of outerplanar graphs; instantiated in the table row $k=3$ ($M_3\le 23$).`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_no_answer(effort=max), attempt#2:fail_no_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `47.3 min (2839s)` · 轮数 `1` · Shell/Python/Sage 命令 `19` 次 · Output Tokens `118,536` · [下载完整沙盒轨迹 (`traces/problem_0100.jsonl.gz`)](../../traces/problem_0100.jsonl.gz)

### 完整题面 (Problem Statement)

All graphs are finite, simple and undirected. A graph is outerplanar if it has a plane embedding in which every vertex lies on the boundary of the outer face. For a 2-connected outerplane graph $G$, its weak dual $T$ is the graph whose vertices are the bounded (internal) faces of $G$, two faces being adjacent exactly when their boundaries share an edge (for 2-connected outerplane graphs $T$ is a tree). A path-decomposition of a graph $H$ is a sequence $X_1,\dots,X_m$ of subsets of $V(H)$ such that (i) every edge of $H$ has both ends in some $X_i$, and (ii) $X_i\cap X_k\subseteq X_j$ whenever $i\le j\le k$; its width is $\max_i|X_i|-1$, and the pathwidth $pw(H)$ is the minimum width of a path-decomposition of $H$. For an integer $p\ge 1$, let $N(p)$ be the minimum number of vertices of a 2-connected outerplanar graph $G$ whose weak dual tree $T$ satisfies $pw(T)\ge p$. Determine a closed-form expression for $N(p)$ valid for every $p\ge 1$ (in particular it must give the correct value at $p=3$).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
N(p)=\frac{5\cdot 3^{\,p-1}+3}{2}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
N(3)=18
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final formula differs from the reference \(N(p)=(5\cdot3^{p-1}+3)/2\). In particular, the model gives \(N(3)=18\), while the reference gives \(N(3)=24\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\rho(T,r)\) denote the following invariant of a rooted tree: if
\(r\) is the only vertex, set \(\rho(T,r)=0\); otherwise, let
\[
a_1\ge a_2\ge\cdots
\]
be the invariants of the components obtained by deleting \(r\), rooted at the neighbours of \(r\), and put
\[
\rho(T,r)=\max\{1,a_1,a_2+1\},
\]
where \(a_2=0\) if there is only one component.

We use the standard tree-pathwidth identity
\[
\operatorname{pw}(T)=\min_{r\in V(T)}\rho(T,r). \tag{1}
\]
This is the rooted pathwidth/Horton–Strahler formula. One direction follows by concatenating depth-first layouts; the reverse follows by the usual uncrossing of the component intervals in an optimal path-decomposition.

### Reduction to subcubic trees

If \(G\) has weak dual \(T\) with \(t\) vertices, then
\[
|V(G)|\ge t+2+\sum_{v\in V(T)}\max\{0,\deg_T(v)-3\}. \tag{2}
\]
Indeed, a face corresponding to \(v\) has length at least \(\max\{3,\deg_T(v)\}\), and gluing the faces successively along distinct outer edges gives equality.

Conversely, every tree \(T\) can be given a high-degree vertex \(v\) replaced by two cubic vertices joined by an edge, distributing two incident edges to one and the rest to the other. This replacement preserves the right side of (2) and can only increase pathwidth, since contracting the new edge recovers \(T\). Iterating gives a subcubic \(T'\) with
\[
\operatorname{pw}(T')\ge\operatorname{pw}(T),\qquad
|V(T')|+2=|V(T)|+2+\sum_v\max\{0,\deg_T(v)-3\}.
\]
Therefore
\[
N(p)=2+U(p), \tag{3}
\]
where \(U(p)\) is the minimum number of vertices in a subcubic tree with pathwidth at least \(p\).

### Minimum subcubic tree

Let \(R_q\) be the minimum size of a rooted subcubic component with rooted invariant at least \(q\), where the root has an implicit parent and hence at most two children. Then
\[
R_0=1,\qquad R_1=2,\qquad R_q=1+2R_{q-1}\quad(q\ge2),
\]
so
\[
R_q=3\cdot2^{q-1}-1\qquad(q\ge1). \tag{4}
\]

Fix \(p\ge2\). Consider an “arm” \(A\) with root attached to an incoming component of rooted rank \(s\). Suppose the arm itself has rooted rank at least \(p\), and every vertex becomes valid of rank at least \(p\) after the attachment. Let \(M(s)\) be its minimum size.

First observe that an arm of rank \(<p\) requires incoming rank exactly \(p\): otherwise, at its root two incoming component-ranks must equal \(p-1\); tracing into the corresponding child gives an induction contradiction.

Consequently,
\[
M(p)=M(p-1)=R_p. \tag{5}
\]
For \(1\le s\le p-2\), a minimum arm must have a child \(X\) of rank at least \(p\). If its other child has rank \(y<s\), then deletion of the root leaves a smaller arm still valid at level \(s\), so this cannot be minimal. The remaining possibilities give
\[
M(s)=1+M(s+1)+R_s.
\]
The reverse inequality is obtained by attaching \(X\) realizing \(M(s+1)\) and a second child realizing \(R_s\). Similarly,
\[
M(0)=1+M(1).
\]
Thus, for \(1\le s\le p-1\),
\[
M(s)=R_p+\sum_{i=s}^{p-2}(1+R_i)
    =9\cdot2^{p-2}-1-3\cdot2^{s-1},
\]
and hence
\[
M(0)=M(1)+1=9\cdot2^{p-2}-3. \tag{6}
\]

For any subcubic \(T\) with \(\operatorname{pw}(T)\ge p\), root at a leaf \(\ell\). The remainder is an arm of rank at least \(p\) valid with incoming rank \(0\), so
\[
|V(T)|\ge M(0)+1=9\cdot2^{p-2}-2.
\]
Equality is attained by a central vertex with three copies of \(R_{p-1}\), whose order is
\[
1+3R_{p-1}=9\cdot2^{p-2}-2.
\]
Thus
\[
U(1)=2,\qquad U(p)=9\cdot2^{p-2}-2\quad(p\ge2).
\]

Combining with (3), and noting \(U(1)=2\) is attained by \(K_2\),
\[
\boxed{\displaystyle
N(p)=
\begin{cases}
4,&p=1,\\[2mm]
9\cdot2^{p-2},&p\ge2.
\end{cases}}
\]
In particular, \(\boxed{N(3)=18}\).

</details>

---

<a id="problem-224"></a>
## Problem `224` (Error #46) — `cs.DM` · `tuple`

- **来源论文**：[Local Search Improvements for Soft Happy Colouring](https://arxiv.org/abs/2506.19284) (`2506.19284v1` · 分类 `cs.DM, math.CO` · 批次 `qa_v9x`)
- **原文定位**：`Section 5 (Improvement algorithms), Algorithms 1–3 (labels alg:ls, alg:rls, alg:els)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `20.5 min (1232s)` · 轮数 `1` · Shell/Python/Sage 命令 `2` 次 · Output Tokens `58,823` · [下载完整沙盒轨迹 (`traces/problem_0224.jsonl.gz`)](../../traces/problem_0224.jsonl.gz)

### 完整题面 (Problem Statement)

**Setting (all conventions fixed below).** Let $G$ be a finite simple connected graph with vertex set $V=\{1,\dots,n\}$, $n\ge 2$, and $m$ edges (so $m\ge n-1$, i.e. $n=\mathcal{O}(m)$), stored as adjacency lists; $N(v)$ is the neighbourhood and $\deg(v)=|N(v)|$ counts *all* neighbours, coloured or not. Let $k\ge 2$ be an integer and let the colours be $\{1,\dots,k\}$; colourings are **arbitrary**, not required to be proper. Let $V'\subseteq V$ be a nonempty set of *precoloured* vertices, whose colours are given and are never changed by any algorithm; the vertices of $V\setminus V'$ are the *free* vertices. A (possibly partial) $k$-colouring $\tau$ assigns each precoloured vertex a colour and each free vertex either a colour or the value $\bot$ (uncoloured). Fix $\rho\in[0,1]$.

For a coloured vertex $v$, $v$ is *$\rho$-happy* in $\tau$ iff $|\{w\in N(v):\tau(w)=\tau(v)\neq\bot\}|\ge\lceil\rho\deg(v)\rceil$; uncoloured neighbours never count towards this number. An uncoloured vertex is by convention never $\rho$-happy. $H_\rho(\tau)$ is the number of $\rho$-happy vertices of $G$ under $\tau$. All three algorithms below take $(G,\sigma,V',\rho)$, where $\sigma$ is the input (possibly partial) $k$-colouring, and return a colouring $\tilde\sigma$ with $H_\rho(\tilde\sigma)\ge H_\rho(\sigma)$.

**Cost model.** Unit-cost RAM. Reading or writing one vertex's colour costs $\mathcal{O}(1)$. Scanning $N(u)$, counting the colours of its coloured neighbours and selecting a most frequent one costs $\mathcal{O}(\deg(u))$ (a $k$-entry counter array with timestamps is initialised once). Computing the set of $\rho$-unhappy free vertices of a colouring, or evaluating $H_\rho$ over all of $V$, is a full recomputation costing $\Theta(m+n)=\Theta(m)$; no incremental or partial-update shortcuts are used. Copying a colouring costs $\Theta(n)$. In all algorithms, colour assignments are committed immediately and are visible to all subsequent operations. Ties for "most frequent colour among the coloured neighbours" are broken by choosing the smallest colour index; vertices are always processed in increasing vertex index.

**(A) LS.** Set $\tilde\sigma\gets\sigma$ and $U\gets$ the set of $\rho$-unhappy free vertices of $\tilde\sigma$ (uncoloured free vertices belong to $U$). While $U\neq\emptyset$: let $u$ be the smallest-index element of $U$ and scan $N(u)$. If at least one neighbour of $u$ is coloured in the current $\tilde\sigma$, set $\tilde\sigma(u)$ to the most frequent colour among the coloured neighbours of $u$ and delete $u$ from $U$ permanently. Otherwise delete $u$ from $U$, leave $\tilde\sigma(u)=\bot$, and mark $u$ *deferred*. A deferred vertex is re-inserted into $U$ exactly once, namely at the moment its first neighbour receives a colour; at that moment it has a coloured neighbour, so it is then coloured and deleted permanently. (Since $G$ is connected and $V'\neq\emptyset$, every free vertex is eventually coloured and the loop terminates.) At the end, if $H_\rho(\tilde\sigma)<H_\rho(\sigma)$, reset $\tilde\sigma\gets\sigma$. Return $\tilde\sigma$.

**(B) RLS.** Set $\tilde\sigma\gets\sigma$ and $U\gets$ the set of $\rho$-unhappy free vertices of $\tilde\sigma$. Perform *sweeps*: in one sweep, process the vertices of the current $U$ in increasing index order, one after another, setting $\tilde\sigma(u)$ to the most frequent colour among the coloured neighbours of $u$ in the current $\tilde\sigma$; if no neighbour of $u$ is coloured, $u$ keeps its current colour. After the sweep, recompute $U'\gets$ the set of $\rho$-unhappy free vertices of the current $\tilde\sigma$ (full recomputation). Stop if $U'=U$ (the set used in that sweep) or $U'=\emptyset$; otherwise set $U\gets U'$ and perform another sweep. As a termination guarantee, the procedure halts after at most $m$ sweeps even if the sets keep changing. At the end, if $H_\rho(\tilde\sigma)<H_\rho(\sigma)$, reset $\tilde\sigma\gets\sigma$. Return $\tilde\sigma$.

**(C) ELS.** Set $\tilde\sigma\gets\sigma$ and $U\gets$ the set of $\rho$-unhappy free vertices of $\tilde\sigma$, computed once ($U$ is never recomputed). For each $u\in U$ in increasing index order, and for each $q\in\{1,\dots,k\}$ in increasing order: test *locally*, on the current $\tilde\sigma$, whether $|\{w\in N(u):\tilde\sigma(w)=q\}|\ge\lceil\rho\deg(u)\rceil$. If this holds, form the candidate $c$ = copy of the current $\tilde\sigma$ with $c(u)=q$, evaluate $H_\rho(c)$ by a full recomputation over all of $V$, and compare it with $H_\rho(\tilde\sigma)$ (the current colouring). If $H_\rho(c)>H_\rho(\tilde\sigma)$, commit $\tilde\sigma(u)\gets q$ immediately; all later tests and comparisons use the updated $\tilde\sigma$. If no colour passes the local test, or none strictly improves $H_\rho$, then $u$ keeps its current colour. There is a single pass and no final reset. Return $\tilde\sigma$.

**Task.** For each of (A), (B), (C), determine the tightest worst-case running-time upper bound guaranteed by the specification above, in big-$\mathcal{O}$ notation, the worst case being over all inputs $G,\sigma,V',\rho$ with the given parameters. Express the bounds in terms of $m$, $n$ and $k$, simplifying with $n=\mathcal{O}(m)$ (valid since $G$ is connected) wherever this eliminates $n$. Give the answer as the triple (bound for (A), bound for (B), bound for (C)).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(\mathcal{O}(m),\ \mathcal{O}(m^{2}),\ \mathcal{O}(mnk))
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\left(\mathcal O(m+k),\ \mathcal O(m^2+k),\ \mathcal O(km^2)\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed triple does not match the reference \((\mathcal O(m),\mathcal O(m^2),\mathcal O(mnk))\). The first two bounds add \(k\)-dependent terms, and the third replaces \(\mathcal O(mnk)\) with the generally weaker \(\mathcal O(km^2)\). The reference bounds mentioned elsewhere are not the model’s final boxed guess.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Counting the one-time timestamp-array initialization literally as \(\Theta(k)\) per run; if that setup is considered already included in the stipulated \(O(\deg)\) scan primitive, delete the \(+k\) terms.

- **LS:** each vertex in the initial \(U\) is scanned at most twice (once before deferral, once when first triggered). Thus scans cost \(O(\sum_{v\in U}\deg v)=O(m)\). Copying, initial \(U\), and final \(H\)-checks cost \(O(m+n)=O(m)\). Hence \(O(m+k)\), tight by the mandatory recomputation and initialization.
- **RLS:** there are at most \(m\) sweeps. In each sweep, scans cost \(O(\sum_{v\in U}\deg v)=O(m)\), and recomputing \(U'\) costs \(\Theta(m)\). Hence \(O(m^2+k)\). Tightly: for the path \(1-\cdots-n\), \(V'=\{n\}\), \(\rho=0\), all other vertices uncoloured, increasing-order sweeps colour exactly one new vertex per sweep; there are \(m=n-1\) sweeps.
- **ELS:** local tests cost \(O(k\sum_{v\in U}\deg v)=O(km)\). There are at most \(k|U|\le kn\) locally passing tests, each costing copy plus full recomputation \(O(n+m)\), so the parameter-sensitive bound is \(O(k n m)\). Using the requested \(n=O(m)\) simplification gives \(O(km^2)\). This is tight: with the same path and \(\rho=0\), every \(q\) passes the local test for every free vertex, so \(k(n-1)=\Theta(km)\) full candidate evaluations/copies occur.

\[
\boxed{\left(\mathcal O(m+k),\ \mathcal O(m^2+k),\ \mathcal O(km^2)\right)}
\]

</details>

---

<a id="problem-283"></a>
## Problem `283` (Error #62) — `cs.DM` · `finite_set`

- **来源论文**：[Cost-effective network robustness](https://arxiv.org/abs/2308.11033) (`2308.11033v1` · 分类 `cs.DM, math.CO` · 批次 `qa_v9y`)
- **原文定位**：`Appendix subsection "The only uniformly most reliable network is a star graph" (subsec:The-only-uniformly)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_no_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `17.7 min (1061s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `48,525` · [下载完整沙盒轨迹 (`traces/problem_0283.jsonl.gz`)](../../traces/problem_0283.jsonl.gz)

### 完整题面 (Problem Statement)

Let $G_{n,m}$ be the family of networks (multigraphs allowed) with $n$ nodes, $m$ edges and a designated source $s$, in which nodes are reliable and every edge fails independently with probability $p$; set $F_G(p)=\sum_{v}\Pr_G(s\ \text{not connected to}\ v)$ (the SAIDI index). Call $G\in G_{n,m}$ uniformly most reliable if $F_G(p)=\min_{H\in G_{n,m}}F_H(p)$ for every $p\in[0,1]$. Determine exactly the set of parameter pairs $(n,m)$ for which a uniformly most reliable network exists, and name the extremal network.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\{(n,m):m=n-1\}\cup\{(n,m):n=2\};\ \text{the star (multi-star with edge multiplicities differing by at most }1\text{) centred at the source}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{gathered}
\text{Among admissible pairs, a uniformly most reliable network exists}
\iff n\le2\ \text{or}\ m<n.\\
\text{For }n\ge2\text{ it is, uniquely up to relabeling, the balanced star centered at }s;\\
\text{explicitly, if }n\ge3\text{ and }m<n,\text{ it is }K_{1,m}\text{ centered at }s\\
\text{together with }n-m-1\text{ isolated vertices},\\
\text{while for }n=2\text{ it consists of }m\text{ parallel }s\text{-to-}v\text{ edges}.
\end{gathered}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed final answer includes pairs with n≥3 and m<n−1, whereas the reference permits only m=n−1 or n=2. The later conditional statement does not replace the boxed guess, so the parameter sets do not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(q=1-p\) and define
\[
C_G(q)=\mathbb E_G\!\left[\lvert K_s\rvert\right]
      =\sum_v\Pr_G(s\leftrightarrow v).
\]
Then \(F_G(p)=n-C_G(1-p)\), so a uniformly most reliable network is precisely a graph maximizing \(C_G(q)\) for every \(q\in[0,1]\). Put \(N=n-1\).

For \(v\ne s\), let \(a_v\) be the number of parallel \(sv\)-edges. As \(q\to0^+\),
\[
C_G(q)=1+\Bigl(\sum_{v\ne s}a_v\Bigr)q+O(q^2).
\]
Consequently, a uniform maximizer must have all \(m\) edges incident with \(s\). For such a source-star,
\[
C_G(q)=1+\sum_{v\ne s}\bigl(1-(1-q)^{a_v}\bigr)
      =1+mq-\sum_{v\ne s}\binom{a_v}{2}q^2+O(q^3).
\]
Since moving an edge from \(a_i\) to \(a_j\), where \(a_i\ge a_j+2\), decreases
\[
\binom{a_i}{2}+\binom{a_j}{2}
\quad\text{by}\quad a_i-a_j-1>0,
\]
the only possible uniform maximizer is the **balanced source-star**
\[
a_v\in\left\{\left\lfloor\frac mN\right\rfloor,
\left\lceil\frac mN\right\rceil\right\}.
\tag{1}
\]

If \(m\le N\), this candidate has one edge from \(s\) to each of \(m\) distinct vertices; the other \(n-m-1\) vertices are isolated. For any operational state, if \(X\) is the total number of working edges and \(K_s\) is the source component, then
\[
|K_s|-1\le X.
\]
Hence
\[
C_G(q)\le 1+\mathbb E[X]=1+mq.
\]
The source-star above attains \(C_G(q)=1+mq\) identically, so it is uniformly optimal.

Now suppose \(N\ge2\) and \(m>N\). Write \(m=Nr+t\), \(0\le t<N\); thus \(r\ge1\), and \(r\ge2\) when \(t=0\). Consider the candidate \(B\) in (1).

For the three-vertex gadget having \(x\) parallel \(su\)-edges, \(y\) parallel \(sw\)-edges, and one \(uw\)-edge, the two disconnection probabilities add to
\[
E_{x,y}(p)
=p^{x+1}+p^{y+1}+2p^{x+y}-2p^{x+y+1}.
\tag{2}
\]

- If \(t>0\), choose terminals with multiplicities \(r\) and \(r+1\), and move one edge from the latter to join the two terminals. Using (2) with \(x=y=r\),
  \[
  F_B-F_H=(p^r+p^{r+1})-E_{r,r}
         =(1-p)p^r(1-2p^r)>0
  \]
  for all sufficiently small \(p>0\).

- If \(t=0\), choose two terminals of multiplicity \(r\) and again replace one source edge by the edge between them. Now (2) has \(x=r,\ y=r-1\), and
  \[
  F_B-F_H=2p^r-E_{r,r-1}
         =(1-p)p^r(1-2p^{r-1})>0
  \]
  for all sufficiently small \(p>0\), since \(r\ge2\).

Thus the unique possible candidate (1) is beaten near \(p=0\), so no uniform optimum exists when \(n\ge3\) and \(m\ge n\).

For \(n=2\), the only useful topology puts all \(m\) edges between the source and the other vertex, so it is uniformly optimal for every \(m\). The case \(n=1\) is trivial whenever such a multigraph is admissible.

\[
\boxed{
\begin{gathered}
\text{Among admissible pairs, a uniformly most reliable network exists}
\iff n\le2\ \text{or}\ m<n.\\
\text{For }n\ge2\text{ it is, uniquely up to relabeling, the balanced star centered at }s;\\
\text{explicitly, if }n\ge3\text{ and }m<n,\text{ it is }K_{1,m}\text{ centered at }s\\
\text{together with }n-m-1\text{ isolated vertices},\\
\text{while for }n=2\text{ it consists of }m\text{ parallel }s\text{-to-}v\text{ edges}.
\end{gathered}}
\]

If “network” were intended to mean initially connected, the infeasible range \(m<n-1\) is omitted; within that convention the answer reduces to \(m=n-1\) for \(n\ge3\), plus all feasible \(n=2\) pairs.

</details>

---
