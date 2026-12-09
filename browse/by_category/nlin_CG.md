# `nlin.CG` — HY4 (`Hy-dev1016-R2`) 错误题目详单（1 / 1 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#13](#problem-49) | `49` | `other` | [`2312.15078`](https://arxiv.org/abs/2312.15078) | 是 (`True`) | `completed` · 17.1m · 16 cmds |

---

<a id="problem-49"></a>
## Problem `49` (Error #13) — `nlin.CG` · `asymptotic_order`

- **来源论文**：[On elementary cellular automata asymptotic (a)synchronism sensitivity and complexity](https://arxiv.org/abs/2312.15078) (`2312.15078v1` · 分类 `nlin.CG, cs.DM, math.DS` · 批次 `qa_v9y`)
- **原文定位**：`Theorem \ref{thm:156BIP} (label thm:156BIP)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `17.1 min (1024s)` · 轮数 `1` · Shell/Python/Sage 命令 `16` 次 · Output Tokens `54,347` · [下载完整沙盒轨迹 (`traces/problem_0049.jsonl.gz`)](../../traces/problem_0049.jsonl.gz)

### 完整题面 (Problem Statement)

Work on the ring $\mathbb{Z}/n\mathbb{Z}$ with $n$ even, Boolean states $\{0,1\}$, and the elementary cellular automaton given by Wolfram rule $156$: the local function is $f(000)=0$, $f(001)=0$, $f(010)=1$, $f(011)=1$, $f(100)=1$, $f(101)=0$, $f(110)=0$, $f(111)=1$, applied to the neighborhood $(x_{i-1},x_i,x_{i+1})$ of cell $i$ (indices mod $n$). Consider a bipartite update mode, i.e. the block-sequential mode with the two blocks $B_0=\{i: i\equiv 0 \bmod 2\}$ and $B_1=\{i: i\equiv 1 \bmod 2\}$: one time step is the map $F=f_{B_1}\circ f_{B_0}$, where $f_{B}(x)_i=f(x_{i-1},x_i,x_{i+1})$ if $i\in B$ and $x_i$ otherwise. A limit cycle is a cycle of the transition graph of $F$ on $\{0,1\}^n$, its length being counted in steps (full periods). Give the asymptotic order, as a function of $n$, of the length of the largest limit cycle of this system.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\Theta\!\left(2^{\sqrt{n\log n}}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle L_{\max}(n)
=\exp\!\left((1+o(1))\sqrt{n\log n}\right)
=e^{\Theta\!\left(\sqrt{n\log n}\right)}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer gives \(\exp((1+o(1))\sqrt{n\log n})\), which is not equivalent to the reference \(\Theta(2^{\sqrt{n\log n}})\). Constants in the exponent matter for the requested multiplicative \(\Theta\) bound; the broader statement \(e^{\Theta(\sqrt{n\log n})}\) does not establish it.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let  
\[
R_i(x)=1_{\{x_i=0,\ x_{i+1}=1\}},\qquad D_i(x)=1_{\{x_i=1,\ x_{i+1}=0\}}
\]
denote rising and falling edges.

Rule 156 satisfies
\[
f(a,b,c)=b\oplus a(1-c),
\]
so a cell flips exactly when its two neighbors form the pattern \(1\,0\).

### Invariant decomposition

For \(n\ge 4\), updating an endpoint of a rising edge \(01\) cannot flip it:

- updating the left \(0\) sees right neighbor \(1\);
- updating the right \(1\) sees left neighbor \(0\).

Thus the set of rising edges is preserved by both block updates, and hence by \(F\).

Suppose the consecutive rising edges enclose an arc of \(L\) vertices. Without a rising edge inside, that arc has the form
\[
1^k0^{L-k},\qquad 1\le k\le L-1,
\]
so it contains exactly one falling edge. The falling edges of different arcs evolve independently.

Let the possible falling-edge labels of one arc be the integer interval
\[
[\ell,r],\qquad r-\ell+1=L-1.
\]
During the even update, an even falling-edge label attempts to move left, while an odd label attempts to move right; during the odd update the same direction is attempted again, unless the edge is at an arc boundary. More precisely, for \(L>2\),
\[
F(d)=
\begin{cases}
d+1,&d=\ell\text{ even},\\
d-1,&d=\ell+1\text{ even},\\
d-2,&d\text{ even otherwise},\\
d+2,&d\text{ odd otherwise},\\
d+1,&d=r-1\text{ odd},\\
d-1,&d=r\text{ odd}.
\end{cases}
\]
Consequently \(F\) cyclically traverses the ordered list
\[
\ell,\quad
\text{odd labels in increasing order},\quad
\text{even labels in decreasing order},
\]
with \(\ell\) omitted from whichever sublist would contain it. Hence this arc has period exactly \(L-1\). For \(L=2\), its unique falling edge is fixed, also giving period \(1=L-1\).

Therefore, if the rising edges divide the ring into arcs of lengths \(L_1,\ldots,L_s\), then
\[
\operatorname{per}(x)=\operatorname{lcm}(L_1-1,\ldots,L_s-1),
\qquad L_j\ge2,\quad \sum_jL_j=n.
\]
Conversely, every such collection of arc lengths is realizable. Thus, writing \(a_j=L_j-1\),
\[
L_{\max}(n)=
\max_{\substack{s\ge1,\ a_j\ge1\\\sum_j(a_j+1)=n}}
\operatorname{lcm}(a_1,\ldots,a_s). \tag{1}
\]

### Asymptotic optimization

Since \(\sum_j a_j\le n\), (1) is at most Landau’s function
\[
g(n)=\max_{\sum b_j\le n}\operatorname{lcm}(b_1,\ldots,b_s),
\]
for which
\[
\log g(n)\sim\sqrt{n\log n}.
\]

For the matching lower bound, fix \(\varepsilon>0\) and put
\[
y=(1-\varepsilon)\sqrt{n\log n}.
\]
Take an arc of length \(p+1\) for every prime \(p\le y\), and one extra arc of length \(3\). Their total length
\[
C(y)=3+\sum_{p\le y}(p+1)
   \sim\frac{y^2}{2\log y}
   \sim(1-\varepsilon)^2n
\]
is even. Since \(n\) is even, \(n-C(y)\) is either zero or an even integer at least \(2\); in the latter case add one further arc of that length. This realizes exactly \(n\), and the resulting period is divisible by \(\prod_{p\le y}p\). Hence
\[
\log L_{\max}(n)\ge \vartheta(y)\sim y
=(1-\varepsilon)\sqrt{n\log n}.
\]
Letting \(\varepsilon\downarrow0\), together with the Landau upper bound, gives
\[
\log L_{\max}(n)\sim\sqrt{n\log n}.
\]

\[
\boxed{\displaystyle L_{\max}(n)
=\exp\!\left((1+o(1))\sqrt{n\log n}\right)
=e^{\Theta\!\left(\sqrt{n\log n}\right)}}
\]

</details>

---
