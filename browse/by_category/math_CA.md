# `math.CA` — HY4 (`Hy-dev1016-R2`) 错误题目详单（3 / 13 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#189](#problem-718) | `718` | `analysis` | [`2409.02656`](https://arxiv.org/abs/2409.02656) | 否 (`False`) | `completed` · 25.6m · 3 cmds |
| [#206](#problem-795) | `795` | `analysis` | [`2608.18693`](https://arxiv.org/abs/2608.18693) | 否 (`False`) | `completed` · 22.2m · 0 cmds |
| [#256](#problem-947) | `947` | `analysis` | [`2406.06876`](https://arxiv.org/abs/2406.06876) | 否 (`False`) | `completed` · 45.6m · 0 cmds |

---

<a id="problem-718"></a>
## Problem `718` (Error #189) — `math.CA` · `finite_set`

- **来源论文**：[Classification of exceptional Jacobi polynomials](https://arxiv.org/abs/2409.02656) (`2409.02656v1` · 分类 `math.CA, math-ph, math.MP` · 批次 `qa_v9x`)
- **原文定位**：`Proposition with label prop:classqr (Section 5, subsection "Spectral functions of classical operators")`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `25.6 min (1536s)` · 轮数 `1` · Shell/Python/Sage 命令 `3` 次 · Output Tokens `79,975` · [下载完整沙盒轨迹 (`traces/problem_0718.jsonl.gz`)](../../traces/problem_0718.jsonl.gz)

### 完整题面 (Problem Statement)

Call a function $\rho$ quasi-rational if its logarithmic derivative $\rho'/\rho$ is a rational function. For real parameters $a,b$, consider the formal antiderivative $\rho(x)=\int (1-x)^a(1+x)^b\,dx$ (i.e. any function with $\rho'(x)=(1-x)^a(1+x)^b$). Give the complete list of mutually exclusive conditions on $(a,b)$ characterizing exactly when $\rho$ can be taken to be a quasi-rational function. (Here $\mathbb{N}_0$ denotes the nonnegative integers and $\mathbb{Z}_-$ the strictly negative integers.)

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(A) $a\in\mathbb{N}_0,\ b\notin\mathbb{Z}_-$, or $b\in\mathbb{N}_0,\ a\notin\mathbb{Z}_-$;  (C) $a+b+1\in\mathbb{Z}_-$ and $a,b\notin\mathbb{Z}_-$;  (H) $a+b+1\in\mathbb{Z}_-$ and $a,b\in\mathbb{Z}$ with opposite signs
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{gathered}
\text{Let }P_+=\mathbb N_0\setminus\{0\}. \text{ Exactly one of the following holds:}\\[2mm]
\begin{array}{ll}
\mathrm{(i)} & ab=0\ \text{and}\ a+b\ne -1;\\[1mm]
\mathrm{(ii)} & a,b\in P_+;\\[1mm]
\mathrm{(iii)} & b=p\in P_+,\quad a\notin\mathbb N_0\cup\{-1,-2,\ldots,-(p+1)\};\\[1mm]
\mathrm{(iv)} & a=p\in P_+,\quad b\notin\mathbb N_0\cup\{-1,-2,\ldots,-(p+1)\};\\[1mm]
\mathrm{(v)} & a,b\notin\mathbb N_0,\quad a+b\in\mathbb Z_-\setminus\{-1\},\quad \text{and not both }a,b\in\mathbb Z_-.
\end{array}
\end{gathered}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s case (i) includes \((a,b)=(0,-2)\), since \(ab=0\) and \(a+b\ne-1\). This pair satisfies none of the reference conditions: (A) and (C) exclude the negative-integer parameter, and (H) requires opposite signs, which zero does not have.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(z=(x+1)/2\). This affine change and constant scaling preserve quasi-rationality, so I work with
\[
f=z^b(1-z)^a.
\]
If \(\rho'=f\), put \(u=\rho/f\). Then \(\rho\) is quasi-rational iff \(u\) is rational, and
\[
u'+\left(\frac bz-\frac a{1-z}\right)u=1. \tag{1}
\]

Key points:

- At any point other than \(0,1\), a rational solution \(u\) cannot have a pole.
- At \(z=0\), a pole of order \(r>0\) forces \(r=b\); at \(z=1\), a pole of order \(s>0\) forces \(s=a\).
- If \(a,b\notin\mathbb N_0\), then \(u\) must be a polynomial. Comparing degrees at infinity in (1): degree \(1\) solutions force \(a=0\) or \(b=0\), while degree \(d\ge2\) forces \(a+b=-d\).

For \(b=p\in\mathbb N_0\setminus\{0\}\), expanding \((1-(1-z))^p\) gives a quasi-rational antiderivative
\[
\rho=-\sum_{j=0}^p(-1)^j\binom pj\frac{(1-z)^{a+j+1}}{a+j+1}
\]
unless \(a=-1,-2,\ldots,-(p+1)\). In the excluded cases \(f\) is rational with a nonzero residue at \(z=1\), so no rational (hence no quasi-rational) primitive exists. The symmetric statement holds when \(a\) is a positive integer.

For the remaining case \(a,b\notin\mathbb N_0\), write \(n=-(a+b)\ge2\). If both \(a,b\in\mathbb Z_-\), then \(f=z^b(1-z)^a\) is rational with nonzero residue at \(0\), so no quasi-rational primitive exists. If not both are negative integers, then \(b\notin\{-1,\ldots,-(n-1)\}\); with \(t=z/(1-z)\),
\[
f\,dz=t^b(1+t)^{n-2}\,dt,
\]
so termwise integration gives \(\rho=fP(z)\) with
\[
P(z)=\sum_{j=0}^{n-2}\binom{n-2}{j}\frac{z^{j+1}(1-z)^{n-j-1}}{b+j+1},
\]
a polynomial. Hence \(u=P(z)\) is rational.

Thus the complete disjoint characterization is:

\[
\boxed{
\begin{gathered}
\text{Let }P_+=\mathbb N_0\setminus\{0\}. \text{ Exactly one of the following holds:}\\[2mm]
\begin{array}{ll}
\mathrm{(i)} & ab=0\ \text{and}\ a+b\ne -1;\\[1mm]
\mathrm{(ii)} & a,b\in P_+;\\[1mm]
\mathrm{(iii)} & b=p\in P_+,\quad a\notin\mathbb N_0\cup\{-1,-2,\ldots,-(p+1)\};\\[1mm]
\mathrm{(iv)} & a=p\in P_+,\quad b\notin\mathbb N_0\cup\{-1,-2,\ldots,-(p+1)\};\\[1mm]
\mathrm{(v)} & a,b\notin\mathbb N_0,\quad a+b\in\mathbb Z_-\setminus\{-1\},\quad \text{and not both }a,b\in\mathbb Z_-.
\end{array}
\end{gathered}}
\]

</details>

---

<a id="problem-795"></a>
## Problem `795` (Error #206) — `math.CA` · `formula`

- **来源论文**：[Profile-Stable Buffered Multiplicity Factoring in Four Dimensions](https://arxiv.org/abs/2608.18693) (`2608.18693v1` · 分类 `math.CA` · 批次 `qgen39_v9z`)
- **原文定位**：`Corollary 4.4 (cor:condition-independent-degree), based on Lemma 4.3(iii) (lem:parameter-packing)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `22.2 min (1329s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `65,340` · [下载完整沙盒轨迹 (`traces/problem_0795.jsonl.gz`)](../../traces/problem_0795.jsonl.gz)

### 完整题面 (Problem Statement)

In $\mathbb{R}^3$ put $C=[-1,1]^3$ and, for a fixed positive diagonal matrix $D$, let $B(c,U)=c+UDC$ for $c\in\mathbb{R}^3$, $U\in SO(3)$; a box of shape $D$ is a set of this form. Let
$$H_D=\{S\in SO(3):SDC=DC\},$$
the orientation-preserving signed-permutation symmetry group of the box (a finite group, of order at most $24$). Two frame representations $(c,U)$, $(c',U')$ describe the same geometric box exactly when $c=c'$ and $U'=US$ for some $S\in H_D$; only this right action on frames preserves the box, and it is the only action used below.

For two frame representations set
$$A=D^{-1}U^TU'D,\qquad b=D^{-1}U^T(c'-c),$$
(both well defined, $A$ invertible since $\det A=1$), and
$$d_0\big((c,U),(c',U')\big)=\max\{\|A-I\|,\ \|A^{-1}-I\|,\ |b|,\ |A^{-1}b|\},$$
where $|\cdot|$ is the Euclidean norm on vectors and $\|\cdot\|$ the Euclidean induced operator norm on matrices; these norms are fixed before $D$ is chosen, so no condition-number-dependent normalization is hidden in them. Define the gauge on geometric boxes of shape $D$ by minimizing over the right action of $H_D$ on each of the two frames separately:
$$d_D\big(B(c,U),B(c',U')\big)=\min_{S,S'\in H_D} d_0\big((c,US),(c',U'S')\big).$$
(This is independent of the chosen frame representations and symmetric in the two boxes.)

Fix $0<\zeta\le 1$ and a finite family of boxes all of shape $D$ that is $\zeta$-separated in the sense that $d_D(B_\beta,B_\gamma)>\zeta$ for every two distinct members $\beta\ne\gamma$. Form the graph on this family joining two distinct boxes $B,B'$ whenever their intersection has Lebesgue measure greater than half the volume of either box, i.e. $|B\cap B'|>\tfrac12\max(|B|,|B'|)$ (all boxes of shape $D$ have the same volume).

Determine the smallest exponent $p>0$ for which the maximum degree of this graph is at most $C\zeta^{-p}$, where $C$ is an absolute constant depending only on the dimension $3$ — in particular independent of $D$ (hence of the condition number $\|D\|\,\|D^{-1}\|$), of $\zeta$, and of the number of boxes. Give the resulting bound on the maximum degree in the form $O(\zeta^{-p})$ with this smallest $p$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
O(\zeta^{-12})
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
p_{\min}=6,\qquad \Delta_{\max}=O(\zeta^{-6})
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(O(\zeta^{-6})\) with smallest exponent \(6\), whereas the authoritative ground-truth answer is \(O(\zeta^{-12})\). The exponents do not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The smallest exponent is \(6\).

**Upper bound**

Choose one arbitrary frame for each box, and fix a vertex \(B_0=B(c_0,U_0)\). For a neighbor \(B_\alpha=B(c_\alpha,U_\alpha)\), write
\[
A_\alpha=D^{-1}U_0^TU_\alpha D,\qquad
b_\alpha=D^{-1}U_0^T(c_\alpha-c_0).
\]
Since \(d_D\) is a minimum over frame representatives,
\[
d_D(B_\alpha,B_\beta)>\zeta
\quad\Longrightarrow\quad
d_0\big((c_\alpha,U_\alpha),(c_\beta,U_\beta)\big)>\zeta .
\]

After the normalization \(x\mapsto D^{-1}U_0^T(x-c_0)\), \(B_0\) becomes \(C\), and \(B_\alpha\) becomes \(b_\alpha+A_\alpha C\). If \(B_\alpha\) is adjacent to \(B_0\), then
\[
|C\cap(b_\alpha+A_\alpha C)|>4.
\]

A uniform estimate follows. Let \(A\) have singular values \(\sigma_i\) and SVD \(A=\sum\sigma_i u_i v_i^T\). For
\[
E=C\cap(b+AC),
\]
the projection length of \(E\) onto \(u_i\) is at most
\[
2\min\{\|u_i\|_1,\ \sigma_i\|v_i\|_1\}.
\]
Thus
\[
4<|E|\le 8\prod_i\min\{\|u_i\|_1,\sigma_i\|v_i\|_1\}.
\]
Since \(1\le \|u_i\|_1,\|v_i\|_1\le \sqrt3\) and \(\prod_i\sigma_i=\det A=1\),
\[
\sigma_{\max}<2\cdot 3^{3/2},\qquad
\sigma_{\min}>\bigl(2\cdot 3^{3/2}\bigr)^{-1}.
\]
Hence \(\|A\|,\|A^{-1}\|\) are bounded by an absolute constant. Since \(E\neq\varnothing\), also \(|b|\) and \(|A^{-1}b|\) are bounded absolutely. Therefore every neighbor of \(B_0\) lies in a set
\[
\|A-I\|\le R,\quad \|A^{-1}-I\|\le R,\quad |b|\le R
\]
for an absolute \(R\).

It remains to pack such pairs \((A,b)\) under \(d_0\). Write
\[
G_D=D^{-1}SO(3)D,\qquad \mathfrak g_D=D^{-1}\mathfrak{so}(3)D.
\]
Cover the fixed matrix ball \(\|A-I\|\le R\) by finitely many cells of small diameter, depending only on \(R\). In one occupied cell choose an anchor \(A_*\). For \(A\) in that cell,
\[
A_*^{-1}A\in G_D,\qquad \|A_*^{-1}A-I\|<1/2,
\]
so \(A=A_*e^H\) with \(H\in\mathfrak g_D\) and \(\|H\|\le \varepsilon\), where \(\varepsilon\) is absolute.

For \(H\in\mathfrak g_D\), its entries satisfy
\[
H_{ij}=\frac{d_j}{d_i}K_{ij},\qquad
H_{ji}=-\frac{d_i}{d_j}K_{ij}
\]
with \(K\) skew-symmetric. Use as coordinates \(x_{12},x_{13},x_{23}\) the larger of the two conjugate coefficients for each pair \((i,j)\). Then \(|x_{ij}|\le \|H\|\), and
\[
\|H-H'\|\le C\|x-x'\|_\infty
\]
with \(C\) absolute. Thus the \(H\)-parameters are uniformly \(3\)-dimensional.

Inside one such cell, if two points have \(H\)-coordinates within \(O(\rho)\) and translations within \(O(\rho)\), then uniform Lipschitz bounds for \(\exp\) on \(\|H\|\le\varepsilon\) give
\[
d_0\le C\bigl(\|H-H'\|+|b-b'|\bigr)<\rho,
\]
provided the implied constants are chosen suitably. Hence a \(\rho=\zeta\)-separated set contains at most
\[
O(\zeta^{-3})
\]
possible orientations per cell times
\[
O(\zeta^{-3})
\]
possible translations. The number of cells is absolute. Therefore every vertex has degree
\[
O(\zeta^{-6}),
\]
with constant independent of \(D,\zeta\).

**Sharpness**

Take \(D=I\). For small \(r>0\), for all \(|t|_\infty\le r\) and small skew \(X\), the box \(t+e^X C\) still overlaps \(C\) in volume \(>4\). Choose a grid
\[
t=h_t n,\qquad h_t=2\zeta,\qquad \|n\|_\infty\le c r/\zeta,
\]
and a rotation grid
\[
R_m=e^{X(h m)},\qquad h=L\zeta,\qquad \|m\|_\infty\le c r/\zeta,\quad m\ne0,
\]
where \(L\) is a large absolute constant. Shrinking \(r\) if necessary,
\[
\operatorname{dist}_{H_I}(e^{-X(hm)}e^{X(hm')},I)\asymp h\|m-m'\|
\]
for \(m\ne m'\), and the nearest element of \(H_I\) is \(I\). For \(D=I\),
\[
d_I\big(t+R_mC,\ t'+R_{m'}C\big)
=
\max\{\operatorname{dist}_{H_I}(R_m^TR_{m'}),\ |t-t'|\}.
\]
Thus the boxes are pairwise \(d_I>\zeta\)-separated, while all are adjacent to the central box \(C\). Their number is
\[
\gtrsim \zeta^{-3}\cdot \zeta^{-3}=\zeta^{-6}.
\]
So no exponent \(p<6\) can hold uniformly.

\[
\boxed{p_{\min}=6,\qquad \Delta_{\max}=O(\zeta^{-6})}
\]

</details>

---

<a id="problem-947"></a>
## Problem `947` (Error #256) — `math.CA` · `formula`

- **来源论文**：[Maximal functions related to homogeneous hypersurfaces in $\mathbb{R}^3$](https://arxiv.org/abs/2406.06876) (`2406.06876v1` · 分类 `math.CA` · 批次 `qa_v9y`)
- **原文定位**：`Theorem 1.5 (label mainth7)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `45.6 min (2734s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `148,723` · [下载完整沙盒轨迹 (`traces/problem_0947.jsonl.gz`)](../../traces/problem_0947.jsonl.gz)

### 完整题面 (Problem Statement)

**Setting.** Fix an integer $m\ge 2$ and a real polynomial $\Phi:\mathbb{R}^2\to\mathbb{R}$ which is homogeneous of degree $m$, i.e. $\Phi(\lambda x)=\lambda^m\Phi(x)$ for all $\lambda>0$ (equivalently $\Phi(\lambda^{1/m}\cdot)=\lambda\Phi(\cdot)$). Write its factorization
$$\Phi(x_1,x_2)=c_\Phi\,x_1^{\nu_1}x_2^{\nu_2}\prod_{h=1}^{N}(x_2-\lambda_h x_1)^{n_h},$$
with $c_\Phi\neq0$, distinct $\lambda_h\in\mathbb{C}\setminus\{0\}$, integers $\nu_1,\nu_2\ge0$, $n_h\ge1$, $\nu_1+\nu_2+\sum_h n_h=m$, and assume $0\le\nu_1<m$, $0\le\nu_2<m$ and $0\le n_h<m$ for every $h$ (no single factor exhausts the degree). Let $U\subset\mathbb{R}^2$ be a small neighborhood of the origin, let $c\in\mathbb{R}$, and identify $\mathbb{R}^3=\mathbb{R}^2\times\mathbb{R}$ to define the hypersurface
$$S:=\{(x_1,x_2,\Phi(x_1,x_2)+c):(x_1,x_2)\in U\}\subset\mathbb{R}^3 .$$
Let $\eta\in C_0^\infty(S)$ be non-negative with compact support and let $d\sigma$ be the surface measure on $S$. For $t>0$ put
$$A_tf(y)=\int_S f(y-tx)\,\eta(x)\,d\sigma(x),\qquad \mathcal{M}f:=\sup_{t>0}|A_tf|.$$

**Geometric quantities.** For $x\in S^1$ (the unit circle of $\mathbb{R}^2$) let $\mathsf{ordd}\,\Phi(x)$ be the smallest non-negative integer $j$ such that the $j$-th order total derivative of $\Phi$ at $x$ is non-zero, set $\mathsf{ordd}\,\Phi=\sup_{x\in S^1}\mathsf{ordd}\,\Phi(x)$, and define the height $h_\Phi:=\max\{m/2,\ \mathsf{ordd}\,\Phi\}$. Let $Z_\Phi=\{x\in\mathbb{R}^2:\Phi(x)=0\}$, let $H\Phi=\det\big(\partial^2\Phi/\partial x_i\partial x_j\big)_{i,j=1,2}$ and $Z_{H\Phi}$ its zero set. Distinguish:
*Case A:* $Z_{H\Phi}\subset Z_\Phi$. *Case B:* $Z_{H\Phi}\cap Z_\Phi\subsetneqq Z_{H\Phi}$; in Case B assume in addition that the level set $\{(x_1,x_2):\Phi(x_1,x_2)=1\}$ determines a curve of finite type $M$ near each straight line through the origin contained in $Z_{H\Phi}\setminus Z_\Phi$, with $2\le M\le m$; here "finite type $M$ at a point" means that the contact order of the curve with its tangent line there is exactly $M$ (in a local graph representation over the tangent line, the derivatives of orders $2,\dots,M-1$ vanish and the $M$-th does not).

**Regions in the $(\tfrac1p,\tfrac1q)$-plane.** Let $\Delta_0$ be the interior of the quadrilateral with vertices $(0,0),(2/3,2/3),(2/3,1/3),(3/5,1/5)$, together with the segment from $P_1=(0,0)$ to $P_2=(2/3,2/3)$, $P_1$ included and $P_2$ excluded. For $M=2$ set $\Delta_M:=\Delta_0$. For $M\ge3$ let $\Delta_M$ be the interior of the quadrilateral with vertices $P_1=(0,0)$, $P_2=\big(\tfrac{M+1}{2M},\tfrac{M+1}{2M}\big)$, $P_3$, $P_4$, together with the segment $P_1P_2$ ($P_1$ included, $P_2$ excluded), where
- $M\ge6$: $P_3=\big(\tfrac{4}{M+2},\tfrac{2}{M+2}\big)$, $P_4=\big(\tfrac{3}{M+2},\tfrac{1}{M+2}\big)$;
- $4\le M\le5$: $P_3=\big(\tfrac{2M+4}{5M+2},\tfrac{M+2}{5M+2}\big)$, $P_4=\big(\tfrac{3}{M+2},\tfrac{1}{M+2}\big)$;
- $M=3$: $P_3=\big(\tfrac{2M+4}{5M+2},\tfrac{M+2}{5M+2}\big)$, $P_4=\big(\tfrac{3M+6}{8M+4},\tfrac{M+2}{8M+4}\big)$.

Call the pair $(p,q)$ *admissible* if it falls into one of the following four situations:
1. $c=0$, Case A, and $(\tfrac1p,\tfrac1q)\in\widetilde{\Delta_1}:=\{(\tfrac1p,\tfrac1q)\in\Delta_0:\ \tfrac{h_\Phi+1}{p}-\tfrac{h_\Phi+1}{q}-1<0\}$;
2. $c\neq0$, Case A, and $(\tfrac1p,\tfrac1q)\in\widetilde{\Delta_2}:=\{(\tfrac1p,\tfrac1q)\in\Delta_0:\ \tfrac{h_\Phi+1}{p}-\tfrac{1}{q}-1<0\}$;
3. $c=0$, Case B, and $(\tfrac1p,\tfrac1q)\in\widetilde{\Delta_3}:=\{(\tfrac1p,\tfrac1q)\in\Delta_M:\ \tfrac{h_\Phi+1}{p}-\tfrac{h_\Phi+1}{q}-1<0\}$;
4. $c\neq0$, Case B, and $(\tfrac1p,\tfrac1q)\in\widetilde{\Delta_4}:=\{(\tfrac1p,\tfrac1q)\in\Delta_M:\ \tfrac{h_\Phi+1}{p}-\tfrac{1}{q}-1<0\}$.

**Weights.** A weight $\omega$ is a non-negative locally integrable function on $\mathbb{R}^3$, positive a.e. For $s>1$ and $t>1$ set, with suprema over all cubes $Q\subset\mathbb{R}^3$ with sides parallel to the axes,
$$[\omega]_{A_s}:=\sup_Q\Big(\frac1{|Q|}\int_Q\omega\Big)\Big(\frac1{|Q|}\int_Q\omega^{-\frac1{s-1}}\Big)^{s-1},\qquad
[\omega]_{RH_t}:=\sup_Q\frac{\big(\frac1{|Q|}\int_Q\omega^{t}\big)^{1/t}}{\frac1{|Q|}\int_Q\omega},$$
and $A_s$, $RH_t$ denote the classes where the respective constant is finite; both constants are $\ge1$. Write $\|f\|_{L^r(\omega)}=\big(\int_{\mathbb{R}^3}|f|^r\omega\big)^{1/r}$, and let $s'=s/(s-1)$ denote the conjugate exponent, so $(q/r)'=q/(q-r)$.

**Question.** Let $0<p<r<q<\infty$ with $(p,q)$ admissible in one of the four situations above (so $r/p>1$ and $(q/r)'>1$), and let $\omega\in A_{\frac rp}\cap RH_{(\frac qr)'}$. The global maximal operator then satisfies a quantitative weighted bound of the form
$$\big\|\sup_{t>0}|A_t|\big\|_{L^r(\omega)\to L^r(\omega)}\ \le\ C\,\Big([\omega]_{A_{\frac rp}}\,[\omega]_{RH_{(\frac qr)'}}\Big)^{\alpha},$$
where a *single* power $\alpha$ is applied to the *product* of the two characteristics and $C$ depends only on $p,q,r$ and the fixed data $m,\Phi,U,c,\eta$, but not on $\omega$.

Determine explicitly, in terms of $p,q,r$, the optimal (i.e. smallest) exponent $\alpha$ for which this estimate is valid for every $\omega\in A_{\frac rp}\cap RH_{(\frac qr)'}$, uniformly in all four admissible situations.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\alpha=\max\left(\frac{1}{r-p},\ \frac{q-1}{q-r}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\alpha=\frac1r
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(\alpha=1/r\), which does not match the reference \(\alpha=\max\{1/(r-p),(q-1)/(q-r)\}\). Since \(0<p<r\), we have \(1/(r-p)>1/r\), so the expressions are not equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let
\[
s=\frac rp,\qquad \tau=\left(\frac qr\right)'=\frac{q}{q-r}.
\]

The admissibility assumptions give, in particular, the diagonal unweighted bounds on the whole interval \(p\le \rho\le q\). Indeed, the diagonal segment is contained in \(\Delta_M\), and in the cases \(c\neq0\) the extra inequality forces \(1/p<1/h_\Phi\), hence also \(1/\rho<1/h_\Phi\). Thus the sharp limited-range extrapolation theorem applies uniformly in all four cases and yields
\[
\|\mathcal M f\|_{L^r(\omega)}
\le C\,[\omega]_{A_s}^{1/r}\,[\omega]_{RH_\tau}^{1/r}\,\|f\|_{L^r(\omega)}.
\]
Equivalently,
\[
\|\mathcal M\|_{L^r(\omega)\to L^r(\omega)}
\le C\,\Big([\omega]_{A_{r/p}}\,[\omega]_{RH_{(q/r)'}}\Big)^{1/r}.
\]

Since both characteristics are \(\ge1\), this is exactly a bound with a single product power \(\alpha=1/r\).

Sharpness follows from the standard endpoint degenerations of the extrapolation theorem: approaching the \(A_{r/p}\)-endpoint gives growth
\[
[\omega]_{A_{r/p}}^{\,1/r},
\]
and approaching the \(RH_{(q/r)'}\)-endpoint also gives growth
\[
[\omega]_{RH_{(q/r)'}}^{\,1/r}.
\]
Hence no smaller single exponent can hold uniformly. The geometric case only changes the constant \(C\), not this exponent.

Therefore
\[
\boxed{\alpha=\frac1r}.
\]

</details>

---
