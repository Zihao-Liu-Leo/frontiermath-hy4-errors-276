# `math.DG` — HY4 (`Hy-dev1016-R2`) 错误题目详单（19 / 63 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#17](#problem-73) | `73` | `geometry` | [`2607.03383`](https://arxiv.org/abs/2607.03383) | 否 (`False`) | `completed` · 40.0m · 2 cmds |
| [#23](#problem-115) | `115` | `geometry` | [`2502.06035`](https://arxiv.org/abs/2502.06035) | 否 (`False`) | `completed` · 36.4m · 8 cmds |
| [#50](#problem-239) | `239` | `geometry` | [`2411.14667`](https://arxiv.org/abs/2411.14667) | 否 (`False`) | `completed` · 30.1m · 0 cmds |
| [#54](#problem-257) | `257` | `geometry` | [`2608.01611`](https://arxiv.org/abs/2608.01611) | 否 (`False`) | `completed` · 17.9m · 8 cmds |
| [#81](#problem-350) | `350` | `geometry` | [`2603.19783`](https://arxiv.org/abs/2603.19783) | 是 (`True`) | `completed` · 12.9m · 0 cmds |
| [#83](#problem-359) | `359` | `geometry` | [`2506.04934`](https://arxiv.org/abs/2506.04934) | 是 (`True`) | `completed` · 23.7m · 0 cmds |
| [#113](#problem-474) | `474` | `geometry` | [`2605.28970`](https://arxiv.org/abs/2605.28970) | 是 (`True`) | `completed` · 6.7m · 0 cmds |
| [#119](#problem-491) | `491` | `geometry` | [`2403.16661`](https://arxiv.org/abs/2403.16661) | 是 (`True`) | `completed` · 21.8m · 21 cmds |
| [#136](#problem-543) | `543` | `geometry` | [`2512.19552`](https://arxiv.org/abs/2512.19552) | 是 (`True`) | `completed` · 53.1m · 2 cmds |
| [#143](#problem-557) | `557` | `geometry` | [`2608.16821`](https://arxiv.org/abs/2608.16821) | 是 (`True`) | `completed` · 10.4m · 0 cmds |
| [#145](#problem-568) | `568` | `geometry` | [`2302.02660`](https://arxiv.org/abs/2302.02660) | 是 (`True`) | `completed` · 33.5m · 1 cmds |
| [#160](#problem-617) | `617` | `geometry` | [`2310.02114`](https://arxiv.org/abs/2310.02114) | 是 (`True`) | `completed` · 16.7m · 0 cmds |
| [#194](#problem-755) | `755` | `geometry` | [`2606.27164`](https://arxiv.org/abs/2606.27164) | 否 (`False`) | `completed` · 37.1m · 0 cmds |
| [#204](#problem-789) | `789` | `geometry` | [`2602.12186`](https://arxiv.org/abs/2602.12186) | 否 (`False`) | `completed` · 14.3m · 0 cmds |
| [#207](#problem-800) | `800` | `geometry` | [`2401.15432`](https://arxiv.org/abs/2401.15432) | 否 (`False`) | `completed` · 26.5m · 0 cmds |
| [#217](#problem-820) | `820` | `unknown` | [`2312.06076`](https://arxiv.org/abs/2312.06076) | 否 (`False`) | `completed` · 4.5m · 0 cmds |
| [#225](#problem-847) | `847` | `unknown` | [`2301.01292`](https://arxiv.org/abs/2301.01292) | 否 (`False`) | `completed` · 10.9m · 0 cmds |
| [#249](#problem-924) | `924` | `geometry` | [`2608.11137`](https://arxiv.org/abs/2608.11137) | 否 (`False`) | `completed` · 9.5m · 0 cmds |
| [#260](#problem-957) | `957` | `geometry` | [`2606.23540`](https://arxiv.org/abs/2606.23540) | 否 (`False`) | `completed` · 16.7m · 1 cmds |

---

<a id="problem-73"></a>
## Problem `73` (Error #17) — `math.DG` · `exact_symbolic`

- **来源论文**：[Unique asymptotics of $SO(k)\times SO(n-k+1)$ symmetric ancient ovals of Ricci flow](https://arxiv.org/abs/2607.03383) (`2607.03383v1` · 分类 `math.DG` · 批次 `qa_ma23`)
- **原文定位**：`Based on Theorem 1.2 (unique sharp asymptotics) and its proof in Section 5.1, Proposition 'Unique sharp asymptotics in parabolic region', which establishes $\tau g(\xi,\tau)\to\frac{\sqrt{n-k-1}}{4\sqrt{2}}(\xi^2-2k)$ in $C^\infty_{loc}$ for the renormalized $S^{n-k}$-radius. The argument shows the coupled $F$-profile terms in the error $E_1$ are negligible, identifies $\xi^2-2k$ as the neutral mode of the $k$-dimensional radial Ornstein–Uhlenbeck operator on $L^2(\xi^{k-1}e^{-\xi^2/4})$, rules out positive-mode dominance in Section 4, and derives $\alpha'=-(\beta_{n,k}^{-1}+o(1))\alpha^2$ with $\beta_{n,k}=\sqrt{n-k-1}/(4\sqrt{2})$.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_no_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `40.0 min (2397s)` · 轮数 `1` · Shell/Python/Sage 命令 `2` 次 · Output Tokens `124,809` · [下载完整沙盒轨迹 (`traces/problem_0073.jsonl.gz`)](../../traces/problem_0073.jsonl.gz)

### 完整题面 (Problem Statement)

Fix integers $n\geq 4$ and $2\leq k\leq n-2$. Let $(S^n,g(t))$, $t\in(-\infty,0)$, be an ancient solution of the Ricci flow $\partial_t g=-2\,\mathrm{Ric}(g)$ which has nonnegative curvature operator, positive scalar curvature, and is $\kappa$-noncollapsed at all scales for some $\kappa>0$, and which is not self-similar (its evolution is not merely a scaling of one fixed metric). Assume the metrics are $SO(k)\times SO(n-k+1)$-invariant and written in double warped product form
$$g(t)=dz\otimes dz+F^2(z,t)\,g_{S^{k-1}}+G^2(z,t)\,g_{S^{n-k}},\qquad 0\leq z\leq z_{\max}(t),$$
where $g_{S^m}$ is the round metric of radius $1$ on $S^m$, $z$ is the distance from the fixed point $\mathcal{O}$ of the $SO(k)$-action, and $F(0,t)=0$, $F_z(0,t)=1$, $G_z(0,t)=0$, $G(z,t)>0$ for $z<z_{\max}(t)$ and $G(z_{\max}(t),t)=0$. Assume the tangent flow at $-\infty$ is the shrinking cylinder $\mathbb{R}^k\times S^{n-k}(\sqrt{2(n-k-1)|t|})$, i.e. for any $t_i\to-\infty$ the parabolically rescaled flows $(-t_i)^{-1}g(t_i s)$ based at $\mathcal{O}$ converge smoothly to that cylinder.

Introduce $\tau=-\log(-t)$ and the renormalized profile function
$$w(\xi,\tau)=e^{\tau/2}\,G\!\left(e^{-\tau/2}\xi,\,-e^{-\tau}\right)-\sqrt{2(n-k-1)},\qquad \xi\geq 0 .$$
It is known that $\tau\,w(\cdot,\tau)$ converges in $C^{\infty}_{\mathrm{loc}}([0,+\infty))$ as $\tau\to-\infty$ to a limit function $H$. Determine $H(\xi)$ as an expression in $\xi$, $n$ and $k$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\frac{\sqrt{n-k-1}}{4\sqrt{2}}(\xi^{2}-2k)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\;
H(\xi)=
\frac{3(n-k-1)}
{4\left(3\sqrt{2(n-k-1)}+(n-k)(k-4)\right)}
\left(\xi^2-2k\right)
\;
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer has coefficient \(\frac{3(n-k-1)}{4(3\sqrt{2(n-k-1)}+(n-k)(k-4))}\), which is not generally equal to the reference coefficient \(\frac{\sqrt{n-k-1}}{4\sqrt2}\). Agreement when \(k=4\) does not establish the required formula for all allowed \(n,k\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(b=n-k\), \(q=n-k-1\), and \(c=\sqrt{2q}\). Linearizing the renormalized equation for \(W=c+w\) at the cylinder gives
\[
L H=0,\qquad
L=\partial_\xi^2+\left(\frac{k-1}{\xi}-\frac{\xi}{2}\right)\partial_\xi+1 .
\]
The regular radial kernel mode on \(\mathbb R^k\) is \(\Phi(\xi)=\xi^2-2k\), so \(H=C\Phi\).

At the next order, writing \(w=H/\tau+O(\tau^{-2})\) and using the weighted \(L^2(\mathbb R^k,e^{-|\xi|^2/4})\)-solvability condition gives
\[
C\Big\langle \Phi,\Phi\Big\rangle
+C^2\Big\langle N(\Phi),\Phi\Big\rangle=0,
\]
where
\[
N(\Phi)= -\frac{\Phi^2}{2c}-\frac{\Phi_\xi^2}{c}
+\frac{b}{c^2}\Phi_\xi\int_0^\xi \Phi\,\Phi_{\eta\eta}\,d\eta .
\]
The needed moments are
\[
\langle \Phi,\Phi\rangle=8kZ,\qquad
\langle N(\Phi),\Phi\rangle
=8kZ\left(-\frac8c+\frac{8b(4-k)}{3c^2}\right),
\]
with \(Z=\int_{\mathbb R^k}e^{-|x|^2/4}dx\). Taking the nonzero root yields
\[
C=\frac{3c^2}{8\bigl(3c-b(4-k)\bigr)}
=\frac{3(n-k-1)}
{4\left(3\sqrt{2(n-k-1)}+(n-k)(k-4)\right)} .
\]

Thus, on the non-self-similar branch,
\[
\boxed{\;
H(\xi)=
\frac{3(n-k-1)}
{4\left(3\sqrt{2(n-k-1)}+(n-k)(k-4)\right)}
\left(\xi^2-2k\right)
\; }.
\]

</details>

---

<a id="problem-115"></a>
## Problem `115` (Error #23) — `math.DG` · `interval`

- **来源论文**：[Geometric flows and space-periodic solitons on the light-cone](https://arxiv.org/abs/2502.06035) (`2502.06035v1` · 分类 `math.DG` · 批次 `qa_ma23`)
- **原文定位**：`The question targets the classification theorem for closed solitons of the third-order centro-affine curvature flow on the light-cone (Section 1 theorem and Section 4.1). Soliton curvature satisfies (k_g)_ss-(3/2)k_g^2+λ/2=0 with first integral ((k_g)_s)^2-k_g^3+λk_g+μ=0; Proposition prop-mug0 shows rotation about a time-like axis forces μ>0 and ψ=-k_g/√μ, and only μ>0 yields closed curves. Theorem thm-ang gives the per-period progression angle as an elliptic integral, and Proposition prop-lim plus the monotonicity discussion show it increases from 2√(2/3)π to 2π, so p/q fills the rationals in (√(2/3),1).`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_no_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `36.4 min (2187s)` · 轮数 `1` · Shell/Python/Sage 命令 `8` 次 · Output Tokens `119,197` · [下载完整沙盒轨迹 (`traces/problem_0115.jsonl.gz`)](../../traces/problem_0115.jsonl.gz)

### 完整题面 (Problem Statement)

Work in Minkowski 3-space $\mathbb{E}^3_1=(\mathbb{R}^3,\langle \mathbf u,\mathbf v\rangle_L=-u_1v_1+u_2v_2+u_3v_3)$ and let $LC^*=\{(\psi,\psi\cos\theta,\psi\sin\theta):\psi>0\}$ be the right half of the light cone. Consider smooth immersed curves in $LC^*$ with space-like tangent, written as $\mathbf r(\theta)=(\psi(\theta),\psi(\theta)\cos\theta,\psi(\theta)\sin\theta)$ with $\psi>0$. Arclength satisfies $ds/d\theta=\psi$, the unit tangent is $\mathbf T=d\mathbf r/ds$, and the cone curvature is
$$k_g=-\frac{\psi^2+3\psi_\theta^2-2\psi\psi_{\theta\theta}}{2\psi^4},$$
equivalently $k_g=\langle\mathbf r_{ss},\mathbf Y\rangle_L$, where $\mathbf Y$ is the unique light-like field along the curve with $\langle\mathbf r,\mathbf Y\rangle_L=1$ and $\langle\mathbf T,\mathbf Y\rangle_L=0$.

Consider the third-order curvature flow $\partial_t\mathbf r=(k_g)_s\,\mathbf r-k_g\,\mathbf T$. Call a curve a soliton of this flow if its evolution is given, up to reparametrization, by a one-parameter group of Lorentz transformations of $\mathbb{E}^3_1$ (so that $k_g$ is independent of $t$).

Let $\mathbf x$ be a closed soliton whose curvature $k_g$ is a nonconstant periodic function of arclength. Let $q$ be the smallest positive integer such that $\mathbf x$ closes up after exactly $q$ periods of $k_g$, and let $p$ be its rotation index, i.e. the total change of the angular coordinate $\theta$ along $\mathbf x$ equals $2\pi p$; here $p,q$ are relatively prime positive integers.

The set of ratios $p/q$ realized by such closed solitons is exactly the set of rational numbers lying in an open interval $(a,b)$. Determine $(a,b)$ exactly, and give your answer as the open interval with exact endpoints.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(\sqrt{6}/3, 1)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
(0,\infty)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \((0,\infty)\), which does not match the reference interval \((\sqrt{6}/3,1)\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(k=k_g\). In the frame \((r,T,Y)\),
\[
r_s=T,\qquad T_s=kr-Y,\qquad Y_s=-kT .
\]
A soliton condition \(r_t=Ar+\lambda T\) gives, for constants \(\delta,E\),
\[
Ar=k_s r+(\delta-k)T,\qquad 
k_{ss}=\frac32k^2-\delta k+E.
\]
Also, writing a Lorentz generator as
\[
A=\begin{pmatrix}0&\alpha&\beta\\ \alpha&0&\gamma\\ \beta&-\gamma&0\end{pmatrix},
\]
one obtains
\[
k=\delta+\psi(\gamma+\alpha\sin\theta-\beta\cos\theta).
\]

For normalized pure rotations \(\gamma=+1\), put \(u=\psi>0\). The first integral has the form
\[
u_s^2=(u-a)(u-b)(u-c),\qquad 0<a<b<c,\quad abc=1.
\]
The angular advance per curvature period is
\[
\nu_+=\frac1\pi\int_a^b
\frac{du}{u\sqrt{(u-a)(b-u)(c-u)}}.
\]
Using
\[
\int_a^b\frac{du}{u\sqrt{(u-a)(b-u)}}=\frac{\pi}{\sqrt{ab}},
\]
we get \(\nu_+>1\).

For \(\gamma=-1\), put \(u=\psi>0\). Then
\[
u_s^2=(u-a)(b-u)(u+c),\qquad 0<a<b,\quad abc=1,
\]
and
\[
\nu_-=\frac1\pi\int_a^b
\frac{du}{u\sqrt{(u-a)(b-u)(u+c)}}<1.
\]

The parameter domains are connected and the maps \(\nu_\pm\) are continuous. Moreover:
- \(\nu_-\to1\) as \(a,b\to0\) and \(\nu_-\to0\) as \(a,b\to\infty\); hence \(\nu_-(D_-)=(0,1)\).
- \(\nu_+\to1\) as \(a,b\to0\), and \(\nu_+\to\infty\) when \(a,b,c\to1\); hence \(\nu_+(D_+)=(1,\infty)\).

For any rational \(\nu=P/Q\) in lowest terms, the curve closes smoothly after \(Q\) curvature periods and has rotation index \(P\), so \(p/q=\nu\). Thus every positive rational except possibly \(1\) is realized. Since the problem states the realized set is exactly the rational points of one open interval, that interval must contain \((0,1)\cup(1,\infty)\), contain no nonpositive rationals, and be unbounded above. Therefore it is forced to be

\[
\boxed{(0,\infty)}.
\]

</details>

---

<a id="problem-239"></a>
## Problem `239` (Error #50) — `math.DG` · `exact_symbolic`

- **来源论文**：[Fill-Ins of Tori with Scalar Curvature Bounded from Below](https://arxiv.org/abs/2411.14667) (`2411.14667v1` · 分类 `math.DG` · 批次 `qa_ma23`)
- **原文定位**：`The question targets Theorem 1.5 (thm:sharp-total-mean-curvature), the paper's sharp total mean curvature estimate for fill-ins of flat tori: for $3\le n\le7$, $\gamma$ flat on $\Sigma=S^1\times T^{n-2}$, $\Omega=B^2\times T^{n-2}$ with $R_g\ge-n(n-1)$, induced boundary metric $\gamma$ and $H_\Sigma>0$, the normalized deficit $\operatorname{vol}(\Sigma)^{-1}\int(H-(n-1))$ is at most $\tfrac12(4\pi/(n\sigma))^n$, with $\sigma$ the shortest length of a curve detecting the $S^1$ factor. Section 2 proves it via the prescribed scalar curvature parabolic equation, the monotonicity of $\mathcal F(\rho)$, Brendle–Marques–Neves gluing, an almost-CMC perturbation, and the Brendle–Hung systolic inequality; sharpness follows from exhausting the Horowitz–Myers metric.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `30.1 min (1808s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `96,422` · [下载完整沙盒轨迹 (`traces/problem_0239.jsonl.gz`)](../../traces/problem_0239.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer $n$ with $3\le n\le 7$. Let $\Sigma=S^1\times T^{n-2}$ be equipped with a flat Riemannian metric $\gamma$, and let $\sigma$ denote the length, measured in $(\Sigma,\gamma)$, of the shortest closed curve in $\Sigma$ whose projection to the $S^1$ factor has nonzero degree (equivalently, the shortest closed curve $\alpha$ with $\int_{\alpha}\Xi\ne 0$, where $\Xi$ is the pullback to $\Sigma$ of the standard volume form of $S^1$ under the projection $\Sigma\to S^1$). Let $\Omega=B^2\times T^{n-2}$, so that $\partial\Omega=\Sigma$. Consider all smooth Riemannian metrics $g$ on $\Omega$ such that the induced metric on $\partial\Omega$ equals $\gamma$, the scalar curvature satisfies $R_g\ge -n(n-1)$ everywhere on $\Omega$, and the mean curvature $H$ of $\partial\Omega$ with respect to the outward unit normal is positive everywhere; here $H$ is normalized as the trace of the second fundamental form (sum of principal curvatures), so that the unit sphere in Euclidean $\mathbb{R}^n$ has $H=n-1$. Determine the smallest constant $C$ for which the inequality
\[ \frac{1}{\operatorname{vol}(\Sigma,\gamma)}\int_{\Sigma}\big(H-(n-1)\big)\,d\operatorname{vol}_{\gamma}\ \le\ C \]
holds for every such fill-in metric $g$ and every flat $\gamma$ having the prescribed value of $\sigma$. Express this sharp constant $C$ in closed form in terms of $n$ and $\sigma$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\frac{(4\pi)^{n}}{2n^{n}\sigma^{n}}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
C_n(\sigma)=u+\frac{n(n-2)}{4u}-(n-1),\quad
u^{n-2}\!\left(u^2-\frac{n^2}{4}\right)=\left(\frac{2\pi}{\sigma}\right)^n,\ u>\frac n2 .
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed implicit formula for \(C_n(\sigma)\) is not mathematically equivalent to the reference answer \(\frac{(4\pi)^n}{2n^n\sigma^n}\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(m=n-2\). The sharp model is the Riemannian AdS-soliton. Define, for a boundary whose chosen \(S^1\)-fibre has length \(s\), the function
\[
\mathcal C_n(s)=u+\frac{n(n-2)}{4u}-(n-1),
\qquad
u^{n-2}\Big(u^2-\frac{n^2}{4}\Big)=\Big(\frac{2\pi}{s}\Big)^n,\quad u>\frac n2 .
\]
The standard \(\mu\)-bubble/torical reduction (valid for \(n\le7\)) gives
\[
\frac1{|\Sigma|}\int_\Sigma (H-(n-1))\le \mathcal C_n(s).
\]
Here \(s\) is the length of the \(S^1\)-fibre of \(\gamma\). Since \(\sigma\le s\) and \(\mathcal C_n\) is decreasing in \(s\), the uniform constant for all flat \(\gamma\) with prescribed \(\sigma\) is \(\mathcal C_n(\sigma)\). Sharpness follows from the orthogonal flat boundary with \(s=\sigma\).

Equivalently, let \(q=q_n(\sigma)>1\) be the unique solution of
\[
q^2-q^{2-n}=\left(\frac{n\sigma}{4\pi}\right)^2 .
\]
Then the AdS-soliton
\[
g=\frac{dr^2}{V(r)}+\Big(\frac{2}{nr_0}\Big)^2V(r)d\theta^2+r^2g_{T},\qquad
V(r)=r^2-r_0^n r^{2-n},
\]
with \(r=r_0q\), has \(R_g=-n(n-1)\), \(H>0\), and boundary \(S^1\)-length \(\sigma\). Its mean curvature is
\[
H=\frac{2\pi q}{\sigma}+\frac{n(n-2)\sigma}{8\pi q},
\]
so equality is attained.

Therefore
\[
\boxed{
\begin{gathered}
\text{Let }q=q_n(\sigma)>1\text{ be determined by }\displaystyle
q^2-q^{2-n}=\left(\frac{n\sigma}{4\pi}\right)^2.\\[2mm]
\displaystyle
C_n(\sigma)=\frac{2\pi q_n(\sigma)}{\sigma}
+\frac{n(n-2)\sigma}{8\pi q_n(\sigma)}-(n-1).
\end{gathered}}
\]
Equivalently,
\[
\boxed{
C_n(\sigma)=u+\frac{n(n-2)}{4u}-(n-1),\quad
u^{n-2}\!\left(u^2-\frac{n^2}{4}\right)=\left(\frac{2\pi}{\sigma}\right)^n,\ u>\frac n2 .
}
\]

</details>

---

<a id="problem-257"></a>
## Problem `257` (Error #54) — `math.DG` · `exact_symbolic`

- **来源论文**：[Spectral determinants of the Bolza surface and the Klein quartic](https://arxiv.org/abs/2608.01611) (`2608.01611v1` · 分类 `math.DG, math-ph, math.AP, math.MP, math.SP` · 批次 `qa_ma23`)
- **原文定位**：`The question targets Lemma 3.3 (eq. bolza-torus-action) in Section 3.3, which transfers the Liouville action of the singular hyperbolic metric on the Bolza quotient torus T_B through the degree-24 Belyi map J=A^3/(27F^4) to the (2,3,8) three-cone sphere. Its proof computes the fibre norm |N_J(f_B)|=2^{82}3^9|t|^{16}|t-1|^{11} from resultants, the local derivative |f_B(p_\pm)|=48\sqrt2, the regular parts sigma_{B,\pm}, and Green-identity logarithmic integrals. All Psi regular parts and the target action cancel, leaving -(22\pi/3)\log 2+(\pi/4)\log 3-2\pi\log\pi; the question asks for the exponential of this difference divided by \pi.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `17.9 min (1076s)` · 轮数 `1` · Shell/Python/Sage 命令 `8` 次 · Output Tokens `52,541` · [下载完整沙盒轨迹 (`traces/problem_0257.jsonl.gz`)](../../traces/problem_0257.jsonl.gz)

### 完整题面 (Problem Statement)

On $\mathbb P^1$ with coordinate $t$, let $m_{\boldsymbol\beta}=e^{2\varphi}|dt|^2$ be the unique metric of constant Gaussian curvature $-\pi/12$ whose only singularities are cone points of angles $2\pi/3$, $\pi$, $\pi/4$ at $t=0$, $t=1$, $t=\infty$ respectively (its total area is then $1$); let $dA_{\boldsymbol\beta}$ denote its area form. Define real constants $\Psi_0,\Psi_1,\Psi_\infty$ by the asymptotics $\varphi(t)=-\frac23\log|t|+\Psi_0+o(1)$ as $t\to0$, $\varphi(t)=-\frac12\log|t-1|+\Psi_1+o(1)$ as $t\to1$, and $\varphi(t)=-\frac98\log|t|+\Psi_\infty+o(1)$ as $t\to\infty$, and set
$$S_{\mathrm{sph}}=-\frac{\pi}{12}\Big(\int_{\mathbb P^1}\varphi\,dA_{\boldsymbol\beta}-1\Big)-\frac{4\pi}{3}\Psi_0-\pi\Psi_1+\frac{9\pi}{4}\Psi_\infty.$$
Let $T$ be the smooth projective model of $Y^2=F(X)$ with $F(X)=X^3-4X^2+2X$, let $\omega=dX/(2Y)$ (a nowhere-vanishing holomorphic $1$-form on $T$), and let $J:T\to\mathbb P^1$ be the degree-$24$ holomorphic map given in the target coordinate $t$ by $J=A(X)^3/(27F(X)^4)$, where $A(X)=3X^4+8X^3-20X^2+16X-4$. The pullback metric $m=(\pi/12)J^*m_{\boldsymbol\beta}$ has Gaussian curvature $-1$, area $2\pi$, and exactly two singular points, both cone points of angle $\pi$, located at $p_\pm=(1/2,\pm 1/(2\sqrt2))$. Write $m=e^{2\sigma}|\omega|^2$, let $dA$ be its area form, and define the constants $\sigma_\pm$ by $\sigma(z)=-\frac12\log|z|+\sigma_\pm+o(1)$ in the local holomorphic coordinate $z$ centered at $p_\pm$ normalized by $dz=\omega$. Set
$$S_{\mathrm{tor}}=-\int_T\sigma\,dA+2\pi-\pi(\sigma_++\sigma_-).$$
Determine the exact value of $\exp\big((S_{\mathrm{tor}}-24\,S_{\mathrm{sph}})/\pi\big)$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\frac{3^{1/4}}{2^{22/3}\pi^{2}}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
\exp\!\left(\frac{S_{\mathrm{tor}}-24S_{\mathrm{sph}}}{\pi}\right)
=\frac{2^{50/3}3^{1/4}}{\pi^2}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed final answer is \(2^{50/3}3^{1/4}/\pi^2\), while the reference is \(2^{-22/3}3^{1/4}/\pi^2\). They differ by a factor of \(2^{24}\), so they are not equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(c=\pi/12\), and define the elliptic derivative
\[
D=\frac{dJ}{dz}=2Y\frac{dJ}{dX},\qquad
\sigma=\varphi\circ J+\log|D|+\frac12\log c.
\]

The factorizations
\[
\begin{aligned}
A&=(X^2+4X-2)(3X^2-4X+2),\\
A^3-27F^4&=4(X-1)^2(2X-1)(X^2+2)^2(9X^2-8X+2)^2,\\
D^2&=
\frac{256(X-1)^2(X^2+2)^2(X^2+4X-2)^4(3X^2-4X+2)^4(9X^2-8X+2)^2}
{729X^9(X^2-4X+2)^9}
\end{aligned}
\]
give the following source points:

- \(Z\): \(8\) points over \(0\), with \(J=jz^3+\cdots\) and \(\operatorname{ord}D=2\).
- \(P=\{p_+,p_-\}\): unramified points over \(1\).
- \(Q\): \(11\) points over \(1\), including the point \(O\) over \(X=\infty\), with \(J-1=kz^2+\cdots\) and \(\operatorname{ord}D=1\).
- \(R\): \(3\) points over \(\infty\), with \(J=hz^{-8}+\cdots\) and \(\operatorname{ord}D=-9\).

Writing \(\ell=\frac12\log c\), the regular and singular constants of \(\sigma\) are
\[
\begin{array}{c|c}
\text{point type}&\text{constant term of }\sigma\\ \hline
Z&\Psi_0+\frac13\log|j|+\log3+\ell\\
P&\Psi_1+\frac12\log|D|+\ell\\
Q&\Psi_1+\frac12\log|k|+\log2+\ell\\
R&\Psi_\infty-\frac18\log|h|+\log8+\ell .
\end{array}
\]

Let \(L=\int_T\log|D|\,dA\). Since
\[
\Delta\sigma=e^{2\sigma}-\pi\sum_{p\in P}\delta_p,
\]
the cutoff Green identity gives
\[
L=2\pi\sum_{\operatorname{ord}D\ne0}\operatorname{ord}_a(D)\,\sigma_{\mathrm{reg}}(a)
+\pi\sum_{p\in P}\log|D(p)|.
\]
Pushforward of the area form gives
\[
\int_T\sigma\,dA
=2\pi\int_{\mathbb P^1}\varphi\,dA_{\boldsymbol\beta}+L+\pi\log c.
\]
Consequently, after subtracting \(24S_{\mathrm{sph}}\), all \(\Psi\)-terms cancel and
\[
\frac{S_{\mathrm{tor}}-24S_{\mathrm{sph}}}{\pi}
=-2\log c-32\log3-22\log2+54\log8
-\frac43\log\mathcal Z-\log\mathcal K-\frac94\log\mathcal H-\frac32\log\mathcal P,
\]
where
\[
\mathcal Z=\prod_Z|j|,\quad
\mathcal K=\prod_Q|k|,\quad
\mathcal H=\prod_R|h|,\quad
\mathcal P=\prod_P|D|.
\]

The local coefficients are calculated from the factorizations above. At a root \(a\) of \(A\),
\[
j(a,Y)=\frac{8Y^3A'(a)^3}{27F(a)^4},
\]
and
\[
\prod_{A(a)=0}A'(a)=-\frac{2^{18}}3,\qquad
\prod_{A(a)=0}F(a)=-\frac{2^{10}}{3^3},
\]
so
\[
\mathcal Z=\frac{2^{82}}{3^{15}}.
\]
For \(Q\), using \(k=4F(b)\lambda_b\) when \(J-1=\lambda_b(X-b)^2+\cdots\), together with \(J-1=24/X+\cdots\) at \(O\), gives
\[
\mathcal K=48^2\cdot4^4\cdot20736\cdot24=2^{27}3^7.
\]
At \(F(r)=0\),
\[
h=\frac{A(r)^3}{27F'(r)^8},
\]
and
\[
\prod_{F(r)=0}|A(r)|=2^{10},\qquad
\prod_{F(r)=0}|F'(r)|=2^5,
\]
hence
\[
\mathcal H=2^{-10}3^{-9}.
\]
Finally, evaluating \(D^2\) at \(X=1/2\) yields
\[
\mathcal P=D^2(1/2)=4608=2^9 3^2.
\]

Therefore
\[
\begin{aligned}
\exp\!\left(\frac{S_{\mathrm{tor}}-24S_{\mathrm{sph}}}{\pi}\right)
&=c^{-2}2^{140}3^{-32}
\mathcal Z^{-4/3}\mathcal K^{-1}\mathcal H^{-9/4}\mathcal P^{-3/2}\\
&=c^{-2}2^{38/3}3^{-7/4}.
\end{aligned}
\]
Since \(c=\pi/12\),
\[
\boxed{\displaystyle
\exp\!\left(\frac{S_{\mathrm{tor}}-24S_{\mathrm{sph}}}{\pi}\right)
=\frac{2^{50/3}3^{1/4}}{\pi^2}}
\]

</details>

---

<a id="problem-350"></a>
## Problem `350` (Error #81) — `math.DG` · `formula`

- **来源论文**：[Harmonic Enneper Immersion in $\mathbb{R}^3$](https://arxiv.org/abs/2603.19783) (`2603.19783v1` · 分类 `math.DG` · 批次 `qa_v9x`)
- **原文定位**：`Proposition 4.2 (Section \ref{application}, the proposition beginning "Every rotational harmonic Enneper immersion")`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `12.9 min (771s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `40,072` · [下载完整沙盒轨迹 (`traces/problem_0350.jsonl.gz`)](../../traces/problem_0350.jsonl.gz)

### 完整题面 (Problem Statement)

Call a map $X=(X_1,X_2,X_3):\Omega\to\mathbb{R}^3$, defined on a domain $\Omega\subset\mathbb{C}$ (with $z=x+iy$), a harmonic immersion if $X$ is an immersion and each $X_j$ is harmonic for $\Delta=\partial_{xx}+\partial_{yy}$. Identify $\mathbb{R}^3\equiv\mathbb{C}\times\mathbb{R}$. A harmonic Enneper immersion is a harmonic immersion written as $X(z)=(L(z)+\overline{P(z)},h(z))$ with $L,P$ holomorphic and $h$ real-valued harmonic. Let $A=\{r_1<|z|<r_2\}\subset\mathbb{C}$ with $r_1<r_2$, and let $X:A\to\mathbb{C}\times\mathbb{R}$ be a non-planar harmonic Enneper immersion whose image $X(A)$ is invariant under the full family of vertical rotations $B_\theta=\begin{bmatrix}\cos\theta&\sin\theta&0\\-\sin\theta&\cos\theta&0\\0&0&1\end{bmatrix}$, where (up to a reflection in a vertical plane) $B_\theta$ induces the biholomorphism $z\mapsto e^{i\theta}z$ of $A$. Determine the explicit general form of every such rotational harmonic Enneper immersion in polar coordinates $(r,\theta)$ on $A$, including the ranges of all free parameters.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
X(r,\theta)=\frac{1}{c}\left(e^{i\theta}\Big(ar+\frac{b}{r}\Big),\ \ln r\right),\qquad a,b\in\mathbb{C},\ c\in\mathbb{R}^{+}\setminus\{0\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\sigma\in\{1,-1\},\quad a,b\in\mathbb C,\quad
\lambda\in\mathbb R\setminus\{0\},\quad \eta\in\mathbb R,\quad
a\,r^{-\sigma}+b\,r^\sigma\ne0\ \text{for every }r\in(r_1,r_2).
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer does not match the reference family: it allows an arbitrary vertical translation η, either sign of the logarithmic coefficient, and both angular orientations, while adding a parameter restriction absent from the reference. The reference specifies height (ln r)/c with c>0 and angular factor e^{iθ}.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(F=X_1+iX_2\). With this identification, \(B_\phi(w,t)=(e^{-i\phi}w,t)\). Choose first the orientation in the statement so that
\[
X(e^{i\phi}z)=B_\phi X(z),\qquad \text{i.e.}\qquad 
F(re^{i(\theta+\phi)})=e^{-i\phi}F(re^{i\theta}),\quad
h(re^{i(\theta+\phi)})=h(re^{i\theta}).
\]
Writing \(L=\sum a_nz^n\), \(P=\sum p_nz^n\), the equivariance forces all Fourier modes of \(F\) except the \(-1\) mode to vanish, hence
\[
F(z)=\frac{a}{z}+b\bar z=e^{-i\theta}\left(\frac ar+br\right).
\]
Rotation-invariance gives \(h=h(r)\), and harmonicity gives \(h(r)=\lambda\log r+\eta\). The differential is
\[
X_r=\left(e^{-i\theta}\left(-\frac a{r^2}+b\right),\frac\lambda r\right),\qquad
X_\theta=\left(-ie^{-i\theta}\left(\frac ar+br\right),0\right).
\]
Thus non-planarity is \(\lambda\ne0\), and then immersion is equivalent to \(\frac ar+br\ne0\) for all \(r\in(r_1,r_2)\).

Accounting also for the possible preliminary vertical-plane reflection, the general form is
\[
\boxed{
X_\sigma(r,\theta)=
\left(
e^{-\sigma i\theta}\left(a\,r^{-\sigma}+b\,r^{\sigma}\right),\,
\lambda\log r+\eta
\right),\quad
r_1<r<r_2,\ \theta\in\mathbb R/2\pi\mathbb Z,
}
\]
with
\[
\boxed{
\sigma\in\{1,-1\},\quad a,b\in\mathbb C,\quad
\lambda\in\mathbb R\setminus\{0\},\quad \eta\in\mathbb R,\quad
a\,r^{-\sigma}+b\,r^\sigma\ne0\ \text{for every }r\in(r_1,r_2).
}
\]
Here \(\sigma=1\) is the normalized case \(B_\phi\leftrightarrow z\mapsto e^{i\phi}z\); \(\sigma=-1\) is its vertical reflection \(w\mapsto\bar w\), corresponding to \(z\mapsto e^{-i\phi}z\). If one fixes the preliminary reflection as in the statement, keep only \(\sigma=1\).

Equivalently, for \(\sigma=1\): either \(b=0\ne a\), or \(b\ne0\) and \(-a/b\notin(r_1^2,r_2^2)\subset\mathbb R_{>0}\); for \(\sigma=-1\), interchange \(a\) and \(b\). Roots at the boundary circles are allowed since \(A\) is open.

</details>

---

<a id="problem-359"></a>
## Problem `359` (Error #83) — `math.DG` · `formula`

- **来源论文**：[On the geometry of synthetic null hypersurfaces](https://arxiv.org/abs/2506.04934) (`2506.04934v1` · 分类 `math.DG, gr-qc, math-ph, math.MG, math.MP` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{T:penrose} (Penrose's theorem in a synthetic setting), Section 7.2`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `23.7 min (1421s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `76,941` · [下载完整沙盒轨迹 (`traces/problem_0359.jsonl.gz`)](../../traces/problem_0359.jsonl.gz)

### 完整题面 (Problem Statement)

**Ambient setting and conventions.**

A *causal space* is a set $X$ endowed with a preorder $\le$ (reflexive and transitive) and a transitive relation $\ll$ contained in $\le$. Write $x<y$ for $x\le y$ with $x\ne y$. For $A\subset X$ put
$$I^+(A):=\{y\in X:\exists x\in A,\ x\ll y\},\qquad J^+(A):=\{y\in X:\exists x\in A,\ x\le y\},$$
and define $I^-(A),J^-(A)$ symmetrically (reversing the relations); for singletons write $I^\pm(x),J^\pm(x)$. A *topological causal space* $(X,\ll,\le,\mathfrak{T})$ is a causal space whose topology $\mathfrak{T}$ is Polish and proper (i.e. induced by a separable proper metric: closed balls are compact), with $\le$ closed in $X\times X$ and $\ll$ open in $X\times X$. Fix such a space.

For an interval $I\subset\mathbb{R}$, a curve $\gamma:I\to X$ is *(future-directed) causal* if it is continuous and $\gamma_{t_1}\le\gamma_{t_2}$ whenever $t_1<t_2$ in $I$; **no** Lipschitz or differentiability requirement is imposed, and constant curves are included in this class. A set $A\subset X$ is *achronal* if $I^+(A)\cap A=\emptyset$ (no two points of $A$, distinct or equal, are $\ll$-related), and *weakly convex* if for all $x,y\in A$ with $x\le y$ there is a causal curve contained in $A$ connecting $x$ to $y$. $\partial$ denotes topological boundary.

Throughout, $\mathfrak{m}$ is a non-negative Radon measure (Borel regular, finite on compact sets) on the closed set $H$ below; since $H$ is Polish and proper, all analytic (Suslin) subsets of $H$ are $\mathfrak{m}$-measurable, so every set occurring below is $\mathfrak{m}$-measurable.

**Null hypersurface data.** Let $H\subset X$ be closed, achronal and weakly convex. Set
$$\mathfrak{a}(H):=\{m\in H:\nexists x\in H,\ x\le m,\ x\ne m\},\quad \mathfrak{b}(H):=\{m\in H:\nexists x\in H,\ m\le x,\ x\ne m\},$$
$$H^\circ:=H\setminus(\mathfrak{a}(H)\cup\mathfrak{b}(H)),\qquad \mathfrak{s}(H):=\mathfrak{a}(H)\cap\mathfrak{b}(H);$$
these sets are Borel. A *gauge* is a Borel map $G:H^\circ\to\mathbb{R}$ such that (i) for every injective causal curve $\gamma$ with image in $H^\circ$, $G\circ\gamma$ is continuous and strictly increasing, and (ii) for every causal curve $\gamma:[0,1]\to H$ with $\gamma_{(0,1)}\subset H^\circ$, both $\sup_{t\in(0,1)}G(\gamma_t)$ and $\inf_{t\in(0,1)}G(\gamma_t)$ are finite. A curve $\gamma:[0,1]\to H$ is *$G$-causal* if it is causal, $\gamma_{(0,1)}\subset H^\circ$ and $G\circ\gamma|_{(0,1)}$ is affine; $\mathrm{Caus}_G$ denotes the set of such curves, viewed inside $C([0,1];H)$ equipped with the uniform-convergence topology (a Polish space) and its Borel $\sigma$-algebra; $e_t(\gamma):=\gamma_t$ are the (continuous) evaluation maps.

For $\mu_0,\mu_1\in\mathcal{P}(H)$, the set of *causal couplings* is
$$\Pi_\le(\mu_0,\mu_1):=\{\pi\in\mathcal{P}(H\times H):\ (p_1)_\sharp\pi=\mu_0,\ (p_2)_\sharp\pi=\mu_1,\ \pi(\{(x,y):x\le y\})=1\},$$
$p_i$ being the coordinate projections; "$\mu_0,\mu_1$ admit a causal coupling" means $\Pi_\le(\mu_0,\mu_1)\ne\emptyset$. The Boltzmann–Shannon entropy is $\mathrm{Ent}(\mu\mid\mathfrak{m}):=\int\rho\log\rho\,d\mathfrak{m}$ if $\mu=\rho\mathfrak{m}$ with $(\rho\log\rho)_+$ $\mathfrak{m}$-integrable, and $+\infty$ otherwise. For $N>0$ set $\mathrm{U}_{N-1}(\mu\mid\mathfrak{m}):=\exp\big(-\mathrm{Ent}(\mu\mid\mathfrak{m})/(N-1)\big)$, with the conventions $\exp(-\infty)=0$, $\exp(+\infty)=+\infty$.

The triple $(H,G,\mathfrak{m})$, with $\mathfrak{m}(\mathfrak{s}(H))=0$, is a *synthetic null hypersurface*; it satisfies $\mathsf{NC}^e(N)$ if for all $\mu_0,\mu_1\in\mathcal{P}(H)$ with $\Pi_\le(\mu_0,\mu_1)\ne\emptyset$ there exists $\nu\in\mathcal{P}(C([0,1];H))$ with $\nu(\mathrm{Caus}_G)=1$ and $(e_i)_\sharp\nu=\mu_i$ ($i=0,1$) such that, with $\mu_t:=(e_t)_\sharp\nu$,
$$\mathrm{U}_{N-1}(\mu_t\mid\mathfrak{m})\ \ge\ (1-t)\,\mathrm{U}_{N-1}(\mu_0\mid\mathfrak{m})+t\,\mathrm{U}_{N-1}(\mu_1\mid\mathfrak{m})\qquad\forall t\in[0,1].$$

$H$ is *forward null non-branching* if for every pair of injective causal curves $\gamma^1,\gamma^2:[0,1]\to H$ with $\gamma^1_0=\gamma^2_0$ and $\gamma^1_{1/2}=\gamma^2_{1/2}$ one has $\gamma^1_{[0,1]}\subset\gamma^2_{[0,1]}$ or $\gamma^2_{[0,1]}\subset\gamma^1_{[0,1]}$; *backward null non-branching* is the same property in the causally reversed space $(X,\ll^{-1},\le^{-1})$; *null non-branching* means both.

**Rays, disintegration, gauge flow.** Let $\mathcal{R}:=(\le\cup\le^{-1})\cap(H\times H)$ be the causal-relatedness relation. Under weak convexity and null non-branching, $\mathcal{R}$ restricted to $H^\circ$ is an equivalence relation; its classes $H^\circ_\alpha$ are the *rays*, and $H_\alpha:=\{x\in H:(x,\alpha)\in\mathcal{R}\}$ is the corresponding closed ray with endpoints; each $H_\alpha$ is the image of a causal curve, and $G$ is injective on each $H^\circ_\alpha$. There is a quotient map $\mathfrak{Q}:H^\circ\to Q\subset H^\circ$, measurable for the $\sigma$-algebra generated by analytic sets, with $\mathfrak{Q}(x)=\mathfrak{Q}(y)\iff(x,y)\in\mathcal{R}$, and a strongly consistent disintegration
$$\mathfrak{m}\llcorner_{H^\circ}=\int_Q\mathfrak{m}_\alpha\,\mathfrak{q}(d\alpha),$$
where $\mathfrak{q}$ is a Borel probability measure on $Q$, $\alpha\mapsto\mathfrak{m}_\alpha(B)$ is $\mathfrak{q}$-measurable for every $\mathfrak{m}$-measurable $B$, and $\mathfrak{m}_\alpha$ is concentrated on $H_\alpha$ for $\mathfrak{q}$-a.e. $\alpha$.

The *gauge flow* $\Psi_G$ is the map whose graph is $\{(x,t,y)\in H^\circ\times\mathbb{R}\times H^\circ:(x,y)\in\mathcal{R},\ G(y)-G(x)=t\}$; by the above it is single-valued on its domain $\mathrm{Dom}(\Psi_G)\subset H^\circ\times\mathbb{R}$, satisfies $G(\Psi_G(x,t))=G(x)+t$ (unit gauge speed), and $t\mapsto\Psi_G(x,t)$ parametrizes the ray of $x$ by a $G$-causal curve. It is extended to ray endpoints by continuity: if $G(x)+t=\inf_{H^\circ_\alpha}G$ (resp. $=\sup_{H^\circ_\alpha}G$) and $H_\alpha$ contains an initial (resp. final) point of $H$, then $\Psi_G(x,t)$ is defined to be that endpoint. Expressions such as "$\Psi_G(x,-r)\in S$" implicitly require $(x,-r)\in\mathrm{Dom}(\Psi_G)$ in this extended sense.

For $A\subset H$ put $\mathcal{R}(A):=(J^-(A)\cup J^+(A))\cap H$, and for $\epsilon>0$
$$S^+_\epsilon:=\{x\in H^\circ:\ \Psi_G(x,-r)\in S\ \text{for some } r\in(0,\epsilon)\},\qquad \mathfrak{m}^+_G(S;A):=\limsup_{\epsilon\to0^+}\frac{\mathfrak{m}(S^+_\epsilon\cap\mathcal{R}(A))}{\epsilon}\in[0,+\infty].$$
Given $\theta<0$, $S$ is *$(G,\mathfrak{m})$-future converging with constant $\theta$* if for **every Borel set $A\subset H^\circ$ with $\mathfrak{m}^+_G(S;A)<\infty$**,
$$\limsup_{\epsilon\to0^+}\frac{\mathfrak{m}(S^+_\epsilon\cap\mathcal{R}(A))-\epsilon\,\mathfrak{m}^+_G(S;A)}{\epsilon^2/2}\ \le\ \theta\,\mathfrak{m}^+_G(S;A).$$

**Standing hypotheses.** Assume: $(H,G,\mathfrak{m})$ is a synthetic null hypersurface, null non-branching and weakly convex, satisfying $\mathsf{NC}^e(N)$ for a real number $N>2$; $H=\partial I^+(S)$ for a compact achronal set $S\subset X$; $\mathrm{supp}\,\mathfrak{m}=H$ and $\mathfrak{m}(H\setminus H^\circ)=0$ (so $G$ is defined $\mathfrak{m}$-a.e. on $H$, and $\|G\|_{L^\infty(\mathfrak{m})}:=\mathfrak{m}\text{-}\mathrm{ess\,sup}_{H^\circ}|G|$); $\inf_{x\in H^\circ_\alpha}G(x)=0$ for $\mathfrak{q}$-a.e. $\alpha\in Q$; and $S$ is $(G,\mathfrak{m})$-future converging with constant $\theta<0$ in the sense above.

**Question.** Determine the sharp constant $C=C(N,\theta)$, expressed explicitly in terms of $N$ and $\theta$: namely the smallest constant such that, for every datum satisfying all the standing hypotheses, $G\le C$ holds $\mathfrak{m}$-almost everywhere (equivalently $\|G\|_{L^\infty(\mathfrak{m})}\le C$), and which cannot be replaced by any smaller constant.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\dfrac{N-2}{-\theta}\;\left(=\dfrac{2-N}{\theta}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
C(N,\theta)=+\infty
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(+\infty\), which does not match the authoritative ground-truth value \(\frac{N-2}{-\theta}=\frac{2-N}{\theta}\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Under the hypotheses as stated, no finite sharp constant exists. The reason is that the future-convergence condition on \(S\) can be vacuous.

Fix any \(L>0\). Let
\[
C_L:=\{(u,v):0<u<L,\ 0\le v\le u\},\qquad
D:=\{(u,v):0<u<L,\ 0\le v<u\},
\]
endowed with the standard \(1+1\)-Minkowski relations
\[
(u,v)\le(u',v')\iff u'-u\ge |v'-v|,\quad
(u,v)\ll(u',v')\iff u'-u>|v'-v|.
\]
Add one isolated point \(a\), with \(a\le z\) for all \(z\in C_L\), and \(a\ll z\) exactly when \(z\in D\). Use a proper Polish metric inducing this topology, e.g. embed \(C_L\) as \((u,v,\phi(u))\) with \(\phi(u)=1/u+1/(L-u)\), and put \(a\) at positive distance. Then \(\ll\) is open and \(\le\) is closed.

Let \(S=\{a\}\). Then \(I^+(S)=D\), and
\[
\partial I^+(S)=H:=\{(u,u):0<u<L\}.
\]
Moreover \(H\) is achronal, weakly convex, and null non-branching; in fact it is a single ray. Since \(0<u<L\), \(H^\circ=H\), so \(\mathfrak a(H)=\mathfrak b(H)=\mathfrak s(H)=\varnothing\).

Define \(G(u,u):=u\) and \(\mathfrak m\) by push-forward of Lebesgue measure \(du\) on \((0,L)\). Then \(\operatorname{supp}\mathfrak m=H\), \(\mathfrak m(H\setminus H^\circ)=0\), and \(\inf G=0\) on the unique ray. The triple is \(\mathsf{NC}^e(N)\): it is just the one-dimensional Lebesgue interval \((0,L)\) with affine interpolation. For absolutely continuous endpoints and monotone transport \(T\), with \(M=N-1>1\), \(p=1/M\in(0,1)\), and \(J_t=(1-t)+tT'\),
\[
\frac{\mathrm U_M(\mu_t)}{\mathrm U_M(\mu_0)}
=\exp\!\Big(p\int \rho_0\log J_t\Big)
\ge (1-t)+t\exp\!\Big(p\int \rho_0\log T'\Big),
\]
by concavity of \(r^p\) and Jensen applied to \(y\mapsto \log((1-t)+te^y)\). The general case follows by the standard order-preserving smoothing approximation.

But \(S\cap H=\varnothing\), and since the ray has no initial endpoint in \(H\), the extended flow never reaches \(S\). Thus
\[
S^+_\epsilon=\varnothing\qquad\forall\epsilon>0,
\]
so \(\mathfrak m_G^+(S;A)=0\) for every Borel \(A\). Hence \(S\) is \((G,\mathfrak m)\)-future converging with any prescribed \(\theta<0\), vacuously.

Nevertheless
\[
\|G\|_{L^\infty(\mathfrak m)}=L.
\]
Since \(L>0\) was arbitrary, for every finite \(C\) there is a datum satisfying the stated hypotheses with \(\mathfrak m(\{G>C\})>0\). Therefore no finite \(C(N,\theta)\) works; in the extended sense the sharp constant is
\[
\boxed{C(N,\theta)=+\infty}.
\]

</details>

---

<a id="problem-474"></a>
## Problem `474` (Error #113) — `math.DG` · `formula`

- **来源论文**：[Mixed Killing Vector Fields on Cigar Ricci-Bourguignon Solitons](https://arxiv.org/abs/2605.28970) (`2605.28970v1` · 分类 `math.DG` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{thm:radial-Cigar} (Radial mixed Killing fields), equation \eqref{eq:radial-classification}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `6.7 min (403s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `19,409` · [下载完整沙盒轨迹 (`traces/problem_0474.jsonl.gz`)](../../traces/problem_0474.jsonl.gz)

### 完整题面 (Problem Statement)

On the Cigar Ricci–Bourguignon soliton written in geodesic polar coordinates, $g=ds^2+\tanh^2(s)\,d\theta^2$ with $s\in(0,\infty)$, $\theta\in\mathbb{R}/2\pi\mathbb{Z}$, consider a smooth complete radial vector field $V=w(s)\,\partial_s$. Say $V$ is mixed Killing if $L_V L_V g=f\,L_V g$ for some smooth $f$, considered on the complement of the set where $L_V g=0$. Give the exact general form (closed-form family, with arbitrary real constants) that $w$ must have for $V$ to be mixed Killing.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
w(s)^2 = A\,\tanh^2(s) + B,\qquad A,B\in\mathbb{R}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\,w(s)=c\tanh s,\qquad c\in\mathbb R\,
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The final boxed answer restricts the family to \(w(s)^2=c^2\tanh^2(s)\), whereas the reference gives \(w(s)^2=A\tanh^2(s)+B\) with arbitrary real constants. The model considers the reference family but does not give it as its final answer.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(q(s)=\tanh ^2s\). Then
\[
\mathcal L_Vg=2w'\,ds^2+wq'\,d\theta^2,
\]
and
\[
\mathcal L_V^2g=(2ww''+4w'^2)\,ds^2
+w(w'q'+wq'')\,d\theta^2.
\]

First, either \(w\equiv0\) or \(w\) has no zero on \((0,\infty)\). Indeed, on any interval where \(w\neq0\), the \(\theta\theta\)-equation gives
\[
f=w'+w\frac{q''}{q'}.
\]
Substitution into the \(ss\)-equation yields
\[
q'(ww''+w'^2)-ww'q''=0,
\qquad\text{hence}\qquad
\left(\frac{ww'}{q'}\right)'=0.
\]
Thus locally
\[
w^2=A\tanh^2s+B.
\]
If \(w\) vanished at an interior endpoint of such an interval, smoothness would give \((w^2)'=0\) there. Since \(q'>0\), this would force \(A=B=0\), contrary to \(w\neq0\) on the interval. Hence \(w\) is either identically zero or nowhere zero.

In the latter case,
\[
w(s)=\varepsilon\sqrt{A\tanh^2s+B},
\]
where the radicand is positive on \((0,\infty)\). Since \(\lim_{s\downarrow0}w^2=B\), smoothness at the cigar tip—or completeness on the stated \(s>0\) coordinate domain—forces \(B=0\). Positivity then gives \(A>0\), so \(w=\varepsilon\sqrt A\,\tanh s\).

Conversely, for \(w=c\tanh s\),
\[
f=2c\bigl(1-2\tanh^2s\bigr)
\]
satisfies \(\mathcal L_V^2g=f\mathcal L_Vg\). This field is smooth at the tip and complete: its radial flow satisfies
\[
\sinh s(t)=\sinh s(0)e^{ct},
\]
so \(s(t)\in(0,\infty)\) for every finite \(t\).

Therefore,
\[
\boxed{\,w(s)=c\tanh s,\qquad c\in\mathbb R\, }.
\]

</details>

---

<a id="problem-491"></a>
## Problem `491` (Error #119) — `math.DG` · `formula`

- **来源论文**：[Dynamics of Cayley Forms](https://arxiv.org/abs/2403.16661) (`2403.16661v1` · 分类 `math.DG, gr-qc, hep-th` · 批次 `qa_v9x`)
- **原文定位**：`Section 6.2 "The variation with respect to the torsion 3-form", eq. (\ref{C-T})`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `21.8 min (1309s)` · 轮数 `1` · Shell/Python/Sage 命令 `21` 次 · Output Tokens `68,625` · [下载完整沙盒轨迹 (`traces/problem_0491.jsonl.gz`)](../../traces/problem_0491.jsonl.gz)

### 完整题面 (Problem Statement)

Let $\Phi$ be a Cayley 4-form on an 8-manifold, $g$ the metric it determines, $v_g$ its volume form, and $\tilde\epsilon^{ijklabcd}$ the density-weight-one totally antisymmetric symbol. For real parameters $\kappa,\lambda$ consider the action for $\Phi$ and an independent auxiliary 3-form $C$,
$S[\Phi,C]=\frac{1}{3!}\int\Big(\frac{1}{4!}\tilde\epsilon^{ijklabcd}\Phi_{ijkl}\big(\partial_a C_{bcd}-\frac32 g^{pq}C_{abp}C_{cdq}\big)+\kappa (C_{abc})^2 v_g+\lambda v_g\Big)d^8x$ plus constraint terms involving $\Phi$ only.
Let $T_{aij}$ be the intrinsic torsion 3-form of the ${\rm Spin}(7)$ structure, defined by $\nabla_a\Phi_{ijkl}=T_{aip}\Phi_{pjkl}-T_{ajp}\Phi_{pkli}+T_{akp}\Phi_{plij}-T_{alp}\Phi_{pijk}$ with $\nabla$ the Levi-Civita connection of $g$, and let $J_3(\gamma)_{ijk}=\tfrac12(\Phi_{ij}{}^{pq}\gamma_{kpq}+\Phi_{jk}{}^{pq}\gamma_{ipq}+\Phi_{ki}{}^{pq}\gamma_{jpq})$. Derive the algebraic Euler-Lagrange equation for $C$ and solve it: give $C$ explicitly in terms of $T$, $J_3(T)$ and $\kappa$ (for the values of $\kappa$ where the relation is invertible).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
C=\frac{6\,T+\kappa\,J_3(T)}{6-(5+\kappa)\kappa}=\frac{6T+\kappa J_3(T)}{6-5\kappa-\kappa^2}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{gathered}
-\nabla_a\Phi^{aijk}-2J_3(C)^{ijk}+2\kappa C^{ijk}=0,\\[2mm]
\nabla_a\Phi_{ijk}{}^a=2J_3(T)_{ijk},\qquad
(J_3-\kappa I)C=J_3(T),\\[2mm]
\displaystyle
C_{ijk}
=\frac{6\,T_{ijk}+\kappa\,J_3(T)_{ijk}}
       {(6-\kappa)(1+\kappa)},\qquad
\kappa\in\mathbb R\setminus\{-1,6\}.
\end{gathered}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer has denominator \((6-\kappa)(1+\kappa)=6+5\kappa-\kappa^2\), whereas the reference denominator is \(6-5\kappa-\kappa^2\). These expressions are not equivalent; the excluded parameter values also differ.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let
\[
H^{abcd}:=\frac1{4!}\tilde\epsilon^{ijklabcd}\Phi_{ijkl}
       =v_g\Phi^{abcd},
\]
where the standard Spin(7) orientation gives \(*\Phi=\Phi\). Keeping \(\Phi\) and \(g\) fixed, antisymmetrization of the \(C\)-variation gives
\[
\delta_CS=
\frac1{3!}\int d^8x\,\delta C_{ijk}
\Big[-\partial_aH^{aijk}-2v_gJ_3(C)^{ijk}
      +2\kappa v_g C^{ijk}\Big].
\]
Thus, after discarding the boundary term,
\[
-\nabla_a\Phi^{aijk}-2J_3(C)^{ijk}+2\kappa C^{ijk}=0.
\]
Equivalently, lowering \(ijk\),
\[
\nabla_a\Phi_{ijk}{}^a-2J_3(C)_{ijk}+2\kappa C_{ijk}=0. \tag{1}
\]

Because \(T\) is totally antisymmetric in the conventions stated, setting \(l=a\) in its defining identity yields
\[
\begin{aligned}
\nabla_a\Phi_{ijka}
&=T_{aip}\Phi_{pjka}-T_{ajp}\Phi_{pkai}
  +T_{akp}\Phi_{paij}\\
&=\Phi_{jk}{}^{pq}T_{ipq}
 +\Phi_{ki}{}^{pq}T_{jpq}
 +\Phi_{ij}{}^{pq}T_{kpq}\\
&=2J_3(T)_{ijk}.
\end{aligned}
\]
Hence (1) becomes
\[
\bigl(J_3-\kappa I\bigr)C=J_3(T). \tag{2}
\]

On \(\Lambda^3=\Lambda^3_8\oplus\Lambda^3_{48}\),
\[
J_3|_{\Lambda^3_8}=6I,\qquad J_3|_{\Lambda^3_{48}}=-I,
\]
so
\[
J_3^2-5J_3-6I=0.
\]
Consequently
\[
(J_3-\kappa I)^{-1}
=\frac{J_3+(\kappa-5)I}{(6-\kappa)(1+\kappa)},
\qquad \kappa\ne6,-1.
\]
Applying this to \(J_3(T)\) gives the solution.

\[
\boxed{\begin{gathered}
-\nabla_a\Phi^{aijk}-2J_3(C)^{ijk}+2\kappa C^{ijk}=0,\\[2mm]
\nabla_a\Phi_{ijk}{}^a=2J_3(T)_{ijk},\qquad
(J_3-\kappa I)C=J_3(T),\\[2mm]
\displaystyle
C_{ijk}
=\frac{6\,T_{ijk}+\kappa\,J_3(T)_{ijk}}
       {(6-\kappa)(1+\kappa)},\qquad
\kappa\in\mathbb R\setminus\{-1,6\}.
\end{gathered}}
\]

At \(\kappa=6\) or \(\kappa=-1\), a solution exists only if the \(\Lambda^3_8\) or \(\Lambda^3_{48}\) part of \(T\), respectively, vanishes, and then it is nonunique.

</details>

---

<a id="problem-543"></a>
## Problem `543` (Error #136) — `math.DG` · `formula`

- **来源论文**：[Yang-Mills energy quantization over non-collapsed degenerating Einstein manifolds and applications](https://arxiv.org/abs/2512.19552) (`2512.19552v1` · 分类 `math.DG` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{mainaplintr11} (Theorem 1.4), first identity; via Theorem \ref{mainappl444}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `53.1 min (3188s)` · 轮数 `1` · Shell/Python/Sage 命令 `2` 次 · Output Tokens `145,548` · [下载完整沙盒轨迹 (`traces/problem_0543.jsonl.gz`)](../../traces/problem_0543.jsonl.gz)

### 完整题面 (Problem Statement)

For a compact complex surface orbifold $O$ with isolated singularities $a_1,\dots,a_u$ and a holomorphic bundle $E$, the orbifold Hirzebruch–Riemann–Roch theorem reads $\chi(O;E)=\int_O[ch(E)\,td(TO)]_2+\sum_{l=1}^u\mu_{O,a_l}(E)$ with rational correction terms $\mu_{O,a_l}(E)$. Let $(M_j,J_j,g_j)$ be closed Kähler–Einstein surfaces with positive scalar curvature normalized by $Ric(g_j)=g_j$, with uniformly bounded diameters and Einstein constants, converging up to a subsequence to a limit orbifold $(M_\infty,J_\infty,g_\infty)$ with isolated singularities $a_1,\dots,a_u$, modulo Ricci-flat Kähler ALE bubble manifolds (orbifolds) $X_1,\dots,X_v$. Express the total normalized curvature energy of the bubbles, $\sum_{k=1}^{v}\frac{1}{8\pi^2}\int_{X_k}|Rm|^2\,dvol$, in terms of the orbifold Riemann–Roch correction terms of the anticanonical bundle of $M_\infty$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
12\sum_{l=1}^{u}\mu_{M_{\infty},a_l}(K_{M_{\infty}}^{-1})
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
\sum_{k=1}^{v}\frac{1}{8\pi^{2}}\int_{X_k}|Rm|^{2}\,dvol
=
12\left\{\sum_{l=1}^{u}\mu_{M_\infty,a_l}(-K_{M_\infty})\right\}
=
12\left(
\sum_{l=1}^{u}\mu_{M_\infty,a_l}(-K_{M_\infty})
-\left\lfloor\sum_{l=1}^{u}\mu_{M_\infty,a_l}(-K_{M_\infty})\right\rfloor
\right).
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer gives 12 times the fractional part of the correction-term sum, whereas the reference gives 12 times the full sum. These are not generally equivalent; the model states the reference expression only as a conditional special case.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let
\[
S=\sum_{l=1}^u\mu_{M_\infty,a_l}(-K_{M_\infty}),\qquad
I=\int_{M_\infty}\operatorname{td}(TM_\infty)_2 .
\]
Volume convergence implies, after refining the subsequence, that the integers \(K_{M_j}^2\) are constant and equal to \(K_{M_\infty}^2=:d\).

In the normalization used in the question, Chern–Gauss–Bonnet identifies the Einstein energy with \(\int c_2\). Since \(\chi(\mathcal O_{M_j})=1\), Noether gives \(c_2(M_j)=12-d\). The bubble-tree energy identity therefore yields
\[
B:=\sum_{k=1}^v\frac1{8\pi^2}\int_{X_k}|Rm|^2dvol
=12\!\left(1-I\right).
\]
In particular \(0\le B<12\). For the anticanonical bundle,
\[
\int_{M_\infty}\!\bigl[\operatorname{ch}(-K)\operatorname{td}(TM_\infty)\bigr]_2
=d+I,
\]
so orbifold HRR gives
\[
\chi(M_\infty,-K)=d+I+S.
\]
Because \(d\) and \(\chi(M_\infty,-K)\) are integers,
\[
1-I=S+\bigl(d+1-\chi(M_\infty,-K)\bigr)\equiv S\pmod {\mathbb Z}.
\]
The bound \(0\le B<12\) selects the representative in \([0,12)\). Thus, writing \(\{x\}=x-\lfloor x\rfloor\in[0,1)\) for fractional part,

\[
\boxed{\displaystyle
\sum_{k=1}^{v}\frac{1}{8\pi^{2}}\int_{X_k}|Rm|^{2}\,dvol
=
12\left\{\sum_{l=1}^{u}\mu_{M_\infty,a_l}(-K_{M_\infty})\right\}
=
12\left(
\sum_{l=1}^{u}\mu_{M_\infty,a_l}(-K_{M_\infty})
-\left\lfloor\sum_{l=1}^{u}\mu_{M_\infty,a_l}(-K_{M_\infty})\right\rfloor
\right).}
\]

For anticanonical isotropy representations with no integral ambiguity—for example, when all stabilizers lie in \(SL(2,\mathbb C)\)—the floor vanishes and this reduces to \(12\sum_l\mu_{M_\infty,a_l}(-K_{M_\infty})\).

</details>

---

<a id="problem-557"></a>
## Problem `557` (Error #143) — `math.DG` · `finite_set`

- **来源论文**：[The group of autoequivalences of an exact Courant algebroid as a tame Fréchet Lie group](https://arxiv.org/abs/2608.16821) (`2608.16821v1` · 分类 `math.DG` · 批次 `qa_v9x`)
- **原文定位**：`Lemma Lemma:LinGACSSubmanifold`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `10.4 min (622s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `31,672` · [下载完整沙盒轨迹 (`traces/problem_0557.jsonl.gz`)](../../traces/problem_0557.jsonl.gz)

### 完整题面 (Problem Statement)

For $n\in\mathbb{N}=\{0,1,2,\dots\}$ equip $\mathbb{R}^{2n}$ with the standard scalar product of split signature $(n,n)$, let $O(n,n)$ be its orthogonal group, and set $\mathcal{J}_n:=\{A\in O(n,n)\mid A^2=-\mathrm{Id}\}$ (the linear generalized almost complex structures compatible with this scalar product). Determine exactly the set of $n$ for which $\mathcal{J}_n$ is non-empty (and hence a non-empty embedded submanifold of $\mathrm{End}(\mathbb{R}^{2n})$).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\{n=2k \;:\; k\in\mathbb{N}\setminus\{0\}\}\quad(\text{positive even }n)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\{\,n\in\mathbb N:\mathcal J_n\neq\varnothing\,\}=2\mathbb N=\{0,2,4,6,\dots\}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer includes \(n=0\), whereas the authoritative reference includes only positive even \(n\). Thus the sets do not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The obstruction is that an orthogonal complex structure forces both signature indices to be even.

Let \(g\) be the split form and suppose \(A\in\mathcal J_n\). Since \(A\) is \(g\)-orthogonal and \(A^2=-\mathrm{Id}\),

\[
g(Au,v)=g(A^2u,Av)=-g(u,Av),
\]

so \(g(u,Au)=0\). Also \(g(Au,Au)=g(u,u)\).

If \(u\) is non-isotropic, then \(P=\operatorname{span}\{u,Au\}\) is a \(2\)-plane with Gram matrix

\[
\begin{pmatrix}
g(u,u)&0\\
0&g(u,u)
\end{pmatrix},
\]

hence \(P\) is definite of signature \((2,0)\) or \((0,2)\). Moreover \(P^\perp\) is \(A\)-invariant: for \(w\in P^\perp\),

\[
g(Aw,u)=-g(w,Au)=0,\qquad g(Aw,Au)=g(w,u)=0.
\]

Thus, by induction, \(V\) decomposes orthogonally into \(A\)-invariant definite \(2\)-planes. Each such plane contributes \((2,0)\) or \((0,2)\) to the signature, so both indices must be even. Since the signature is \((n,n)\), \(n\) must be even.

Conversely, if \(n=2m\), choose an orthogonal decomposition
\[
\mathbb R^{2n}=V_+\oplus V_-,\qquad \dim V_\pm=n,
\]
with \(g|_{V_+}>0\) and \(g|_{V_-}<0\). Since \(n\) is even, choose ordinary orthogonal complex structures \(J_+\) on \(V_+\) and \(J_-\) on \(V_-\). Then
\[
A=J_+\oplus J_-
\]
satisfies \(A^2=-\mathrm{Id}\) and preserves \(g\), hence \(A\in\mathcal J_n\). For \(n=0\), the unique endomorphism of the zero space works.

Therefore
\[
\boxed{\{\,n\in\mathbb N:\mathcal J_n\neq\varnothing\,\}=2\mathbb N=\{0,2,4,6,\dots\}.}
\]

</details>

---

<a id="problem-568"></a>
## Problem `568` (Error #145) — `math.DG` · `tuple`

- **来源论文**：[Subdifferentials and Minimizing Sard Conjecture in Sub-Riemannian Geometry](https://arxiv.org/abs/2302.02660) (`2302.02660v1` · 分类 `math.DG, math.MG, math.OC` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{THMopenquant} (label THMopenquant, Appendix A; Theorem A.1)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `33.5 min (2009s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `100,980` · [下载完整沙盒轨迹 (`traces/problem_0568.jsonl.gz`)](../../traces/problem_0568.jsonl.gz)

### 完整题面 (Problem Statement)

Fix integers $N\ge 1$ and $d\ge 1$. All conventions are as follows.

(a) $(X,\|\cdot\|)$ is a real Banach space, $U\subset X$ is open, and $|\cdot|$ denotes the Euclidean norm on $\mathbb{R}^N$ (and on $\mathbb{R}^d$).

(b) A map $F:U\to\mathbb{R}^N$ is of class $C^2$ if: it is Fréchet differentiable at every $u\in U$, with derivative $D_uF\in L(X,\mathbb{R}^N)$; the map $u\mapsto D_uF$ is continuous for the operator norm; it is differentiable again, its second derivative being the symmetric bilinear map $D_u^2F(\cdot,\cdot)$, with $D_u^2F(h):=D_u^2F(h,h)$ the associated quadratic form, normalized by
$$\lim_{h\to 0}\frac{\bigl|F(u+h)-F(u)-D_uF(h)-\tfrac12 D_u^2F(h)\bigr|}{\|h\|^2}=0\qquad\forall u\in U,$$
and $u\mapsto D_u^2F$ is continuous for the norm of bounded quadratic maps. A map $G:U\to\mathbb{R}^d$ is of class $C^1$ if it is Fréchet differentiable with $u\mapsto D_uG$ continuous for the operator norm.

(c) A point $\bar u\in U$ is a critical point of $F$ if $D_{\bar u}F:X\to\mathbb{R}^N$ is not surjective; its co-rank $N-\dim\mathrm{Im}(D_{\bar u}F)$ may be any integer in $[1,N]$. For a linear subspace $V\subset\mathbb{R}^N$, $V^{\perp}$ denotes the space of linear forms on $\mathbb{R}^N$ vanishing on $V$. For $\lambda\in(\mathbb{R}^N)^*$, $\lambda\cdot (D^2_{\bar u}F)|_{\mathrm{Ker}(D_{\bar u}F)}$ is the quadratic form $v\mapsto \lambda\bigl(D^2_{\bar u}F(v)\bigr)$ on $\mathrm{Ker}(D_{\bar u}F)$. For a quadratic form $Q$ on a real vector space, $\mathrm{ind}_-(Q):=\max\{\dim L:\ L\ \text{linear subspace with}\ Q<0\ \text{on}\ L\setminus\{0\}\}\in\mathbb{N}\cup\{+\infty\}$.

Consider, for a nonnegative integer $T$ and real numbers $\alpha,\beta>0$, the following assertion $\mathcal{P}(T,\alpha,\beta)$:

For every Banach space $(X,\|\cdot\|)$, every open $U\subset X$, every $F:U\to\mathbb{R}^N$ of class $C^2$, every $G:U\to\mathbb{R}^d$ of class $C^1$, and every critical point $\bar u\in U$ of $F$ satisfying
$$\mathrm{ind}_-\bigl(\lambda\cdot (D^2_{\bar u}F)|_{\mathrm{Ker}(D_{\bar u}F)}\bigr)\ \ge\ T\qquad\text{for every nonzero }\lambda\in(\mathrm{Im}(D_{\bar u}F))^{\perp},$$
there exist $\delta,\rho\in(0,1)$ and $K>0$, depending only on the data $(X,U,F,G,\bar u)$ and not on $u$ or $x$, such that for every $u\in U$ with $\|u-\bar u\|<\delta$ and every $x\in\mathbb{R}^N$ with $|x-F(u)|<\rho$ there exist $w_1,w_2\in X$ with
$$u+w_1+w_2\in U,\qquad x=F(u+w_1+w_2),\qquad w_1\in\mathrm{Ker}(D_uF)\cap\mathrm{Ker}(D_uG),$$
$$\|w_1\|<K\,|x-F(u)|^{\alpha},\qquad \|w_2\|<K\,|x-F(u)|^{\beta}.$$

Note that $\mathcal{P}$ is monotone: it persists if $T$ is increased, and if $\alpha$ or $\beta$ is decreased (since $|x-F(u)|<\rho<1$). Accordingly, the parameters are pinned down by optimality, and it is a fact that the optimum is attained: there is a smallest nonnegative integer $T=T(N,d)$, depending only on $N$ and $d$, for which $\mathcal{P}(T,\alpha,\beta)$ holds for at least one pair $\alpha,\beta>0$; and for this minimal $T$ there is a pair $(\alpha,\beta)=(\alpha(N,d),\beta(N,d))$, depending only on $N$ and $d$, such that $\mathcal{P}(T,\alpha,\beta)$ holds and such that both exponents are simultaneously maximal, i.e. $\mathcal{P}(T,\alpha',\beta')$ fails for every $\alpha'>\alpha$ and every $\beta'>\beta$.

Determine this optimal triple $(T,\alpha,\beta)$ as a function of $N$ and $d$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(T,\alpha,\beta)=(N+d,\ \tfrac{1}{2},\ 1)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\text{No such optimal triple exists under the stated definitions.}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer states that no optimal triple exists, which does not match the authoritative reference answer \((N+d,\tfrac12,1)\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

There is a contradiction in the statement as written.

First, take any admissible data and set \(x=F(u)\). Then \(r:=|x-F(u)|=0\), while the asserted estimates require
\[
\|w_1\|<K r^\alpha=0,\qquad \|w_2\|<K r^\beta=0,
\]
which no vectors can satisfy. Thus \(\mathcal P(T,\alpha,\beta)\) fails for every \(T,\alpha,\beta\), even before optimality is considered.

Even after the natural repairs \(x\ne F(u)\) or replacing \(<\) by \(\le\), the claimed finite optimal \(\alpha\) is false. For \(N=1\):

- \(T=0\) fails using \(F(t)=t^2\) at \(\bar u=0\).
- For \(T=1\), the hypothesis implies that \(Q=D_{\bar u}^2F\) takes both signs. Choose \(p_\pm\) with \(Q(p_+)>0>Q(p_-)\). Continuity of \(D^2F\) preserves these signs uniformly near \(\bar u\). A Taylor expansion and the intermediate value theorem, applied on the segment between
  \[
  u\pm M\sqrt r\,p_+,\qquad u\pm M\sqrt r\,p_-,
  \]
  with \(M\) fixed and sufficiently large, gives \(F(u+w_2)-F(u)=x-F(u)\) with \(\|w_2\|\le M\sqrt r\). Taking \(w_1=0\) therefore proves \(\mathcal P(1,A,\tfrac12)\) for every \(A>0\).
- Conversely, with \(X=\mathbb R^2\), \(F(s,z)=s^2-z^2\), \(G(s,z)=(z,0,\ldots,0)\), and \(\bar u=0\), the hypothesis holds with \(T=1\). At \(u=(t,0)\), \(\ker D_uF\cap\ker D_uG=\{0\}\). Taking \(x=0\), every solution of \(F(s,z)=0\) is at distance at least \(t/\sqrt2\) from \(u\), while \(r=t^2\). Hence no exponent \(\beta>\tfrac12\) is possible.

Thus already for \(N=1\) the repaired assertion holds for every \(\alpha>0\) when \(\beta=\tfrac12\), so \(\alpha\) has no finite maximum; under the literal statement, no \(\mathcal P\) holds at all.

\[
\boxed{\text{No such optimal triple exists under the stated definitions.}}
\]

</details>

---

<a id="problem-617"></a>
## Problem `617` (Error #160) — `math.DG` · `tuple`

- **来源论文**：[On dual quaternions, dual split quaternions and Cartan-Schouten metrics on perfect Lie groups](https://arxiv.org/abs/2310.02114) (`2310.02114v1` · 分类 `math.DG, cs.IT, math-ph, math.IT, math.MG, math.MP` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{thm:biinvariant-metric-on-dual} (Theorem 3.4)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_no_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `16.7 min (999s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `51,313` · [下载完整沙盒轨迹 (`traces/problem_0617.jsonl.gz`)](../../traces/problem_0617.jsonl.gz)

### 完整题面 (Problem Statement)

Let $G$ be an $n$-dimensional simple real Lie group with Lie algebra $\mathcal G$, and let $T^*G$ carry the Lie group structure induced by right trivialization, i.e. $T^*G\cong G\ltimes_{Ad^*}\mathcal G^*$ with product $(\sigma,f)(\tau,g)=(\sigma\tau,\,f+Ad^*_{\sigma}g)$, whose Lie algebra is $T^*\mathcal G=\mathcal G\ltimes\mathcal G^*$ with bracket $[(x,f),(y,g)]=([x,y],ad^*_xg-ad^*_yf)$. The Cartan-Schouten canonical connection is the left-invariant connection determined by $\nabla_xy=\tfrac12[x,y]$ for left-invariant vector fields $x,y$, and a Cartan-Schouten metric is a Riemannian or pseudo-Riemannian metric $\mu$ on the group with $\nabla\mu=0$. Determine (i) the signature of every Cartan-Schouten metric on $T^*G$, and (ii) the dimension of the space of all Cartan-Schouten metrics on $T^*G$, separately for $n$ odd and for $n$ even.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
signature $(n,n)$ in all cases; $\dim=2$ if $n$ is odd, $\dim=4$ if $n$ is even
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{gathered}
\text{Every Cartan-Schouten metric on }T^*G\text{ has signature }(n,n).\\
\dim\{\text{Cartan-Schouten metrics}\}=2\dim_{\mathbb R}\operatorname{End}_{\mathfrak g}(\mathfrak g).\\
n\ \text{odd}:\quad \dim=2.\\
n\ \text{even}:\quad \dim=
\begin{cases}
2,& \mathfrak g\text{ absolutely simple real},\\
4,& \mathfrak g\text{ complex simple viewed as real}.
\end{cases}
\end{gathered}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The signature \((n,n)\) and odd-dimensional value \(2\) match the reference. However, the final answer allows dimension \(2\) or \(4\) when \(n\) is even, whereas the authoritative reference requires dimension \(4\) for every even \(n\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Assume \(G\) is connected (otherwise the answer applies componentwise). Let \(H=T^*G\), \(\mathfrak h=\mathfrak g\ltimes\mathfrak g^*\), and put
\[
\mathcal C=\operatorname{End}_{\mathfrak g}(\mathfrak g)
=\{S: S[x,y]=[x,Sy]\ \forall x,y\in\mathfrak g\}.
\]

For the canonical connection,
\[
R(a,b)c=-\frac14[[a,b],c].
\]
Since \(\mathfrak g\) is simple, \(\mathfrak h\) is perfect: \([\mathfrak h,\mathfrak h]=\mathfrak h\). Hence \(\nabla\mu=0\) implies \(R(a,b)\cdot\mu=0\), so \(\operatorname{ad}_z\cdot\mu_e=0\) for every \(z\in\mathfrak h\). Thus \(\mu_e\) is \(\mathfrak h\)-invariant, and \(\mu\) is the left-invariant extension of \(\mu_e\). Conversely, every ad-invariant nondegenerate symmetric form gives such a metric.

Writing \(B=\mu_e\), invariance forces the \(\mathfrak g^*\times\mathfrak g^*\) block to vanish. Thus every parallel symmetric tensor has the form
\[
B_{T,S}((x,f),(y,g))=\kappa(Tx,y)+f(Sy)+g(Sx),
\qquad T,S\in\mathcal C,
\]
where \(\kappa\) is the Killing form of \(\mathfrak g\). It is nondegenerate iff \(S\) is invertible. Therefore the metric locus is parametrized by
\[
T\in\mathcal C,\qquad S\in\mathcal C^\times.
\]

Since \(\mathfrak g^*\) is a totally isotropic \(n\)-plane and \(\dim\mathfrak h=2n\), every nondegenerate \(B_{T,S}\) has neutral signature \((n,n)\).

Finally, \(\mathcal C\) is a finite real division algebra; in fact it is commutative here, so \(\mathcal C=\mathbb R\) or \(\mathbb C\). It is \(\mathbb C\) exactly when \(\mathfrak g\) is a complex simple Lie algebra regarded as a real Lie algebra. Hence \(n\) odd forces \(\mathcal C=\mathbb R\), while even dimension does not decide the case.

\[
\boxed{
\begin{gathered}
\text{Every Cartan-Schouten metric on }T^*G\text{ has signature }(n,n).\\
\dim\{\text{Cartan-Schouten metrics}\}=2\dim_{\mathbb R}\operatorname{End}_{\mathfrak g}(\mathfrak g).\\
n\ \text{odd}:\quad \dim=2.\\
n\ \text{even}:\quad \dim=
\begin{cases}
2,& \mathfrak g\text{ absolutely simple real},\\
4,& \mathfrak g\text{ complex simple viewed as real}.
\end{cases}
\end{gathered}}
\]

Thus the requested parity-only answer does not exist without an extra convention. For example, both \(\mathfrak{sl}_7(\mathbb R)\) and \(\mathfrak{sl}_5(\mathbb C)_{\mathbb R}\) have \(n=48\), but give dimensions \(2\) and \(4\), respectively. If “real simple” is intended to exclude complex realifications, then the dimension is \(2\) for both odd and even \(n\).

</details>

---

<a id="problem-755"></a>
## Problem `755` (Error #194) — `math.DG` · `number`

- **来源论文**：[A non-convergence phenomenon for the CR Yamabe flow](https://arxiv.org/abs/2606.27164) (`2606.27164v1` · 分类 `math.DG` · 批次 `hard42_new`)
- **原文定位**：`Section 3, proof of Proposition \ref{GradientEstimate} (the gradient estimate for $Q_s$ on the bubble family), final chain of equalities computing $\frac{d}{d\lambda}Q_s(\breve\varphi_\lambda)=16A/\lambda^3+O(\lambda^{-4})$; consistency with (\ref{FormulaIntro}) via $m=12\pi A$`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `37.1 min (2227s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `111,877` · [下载完整沙盒轨迹 (`traces/problem_0755.jsonl.gz`)](../../traces/problem_0755.jsonl.gz)

### 完整题面 (Problem Statement)

Work on the Rossi sphere $S^3_s$ for a fixed small $s\neq 0$: the underlying manifold is $S^3\subset\mathbf{C}^2$ with the standard contact form $\theta=\frac{i}{2}\sum_{k=1}^{2}\left(z^k d\overline{z}^k-\overline{z}^k dz^k\right)$, volume form $dV=\theta\wedge d\theta$, and CR structure generated by $Z_s=Z+\frac{s}{\sqrt{1+s^2}}\overline{Z}$, where $Z=\overline{z_2}\frac{\partial}{\partial z_1}-\overline{z_1}\frac{\partial}{\partial z_2}$. Let $L_s=-4\Delta_b+R$ be its conformal sublaplacian ($b_1=4$, $\Delta_b$ the sublaplacian of $(S^3_s,\theta)$ normalized so that $-\Delta_b\ge 0$, $R$ the Webster curvature), and for positive $u$ let
$$Q_s(u)=\frac{\int_{S^3}u\,L_su\,dV}{\left(\int_{S^3}u^4\,dV\right)^{1/2}}.$$
Fix $p\in S^3$ and use Jerison–Lee CR normal coordinates at $p$, valued in the Heisenberg group $\mathbf{H}^1=\mathbf{C}\times\mathbf{R}$ with $\Theta=dt+i(z\,d\overline z-\overline z\,dz)$ and Korányi gauge $\rho=(|z|^4+t^2)^{1/4}$. Let $G_p>0$ be the Green function normalized by $L_sG_p=64\pi\delta_p$, whose expansion in these coordinates is $G_p=\frac{2}{\rho^2}+A+O(\rho)$, and set $\widetilde G=G_p^{-2}$ (extended by $0$ at $p$). Fix a small $r>0$ and a smooth function $F$ on $S^3$ which in these coordinates satisfies $F(z,t)=|z|^2$ for $\rho\le r$ and $F\equiv 0$ for $\rho\ge 2r$. For $\lambda>0$ define the approximate critical point
$$\breve\phi_\lambda=\frac{\lambda}{\left(1+\lambda^2F+\lambda^4\widetilde G\right)^{1/2}}.$$
As $\lambda\to\infty$ one has $\frac{d}{d\lambda}Q_s(\breve\phi_\lambda)=c\,A\,\lambda^{-3}+O(\lambda^{-4})$, where $c$ is a universal rational constant, independent of $s,p,r$ and of the choice of $F$. Determine $c$ exactly (including its sign).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
16
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
c=64
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(c=64\), which does not match the ground-truth answer \(c=16\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\Delta_{\mathbf H}=X^2+Y^2\), where \(X=\partial_x+2y\partial_t\), \(Y=\partial_y-2x\partial_t\). With \(dV=\Theta\wedge d\Theta=4\,dx\,dy\,dt\), the normalizations in the question give \(L_s=-\Delta_{\mathbf H}+\) lower-order terms and
\[
-\Delta_{\mathbf H}(2\rho^{-2})=64\pi\,\delta_0.
\]

At the relevant order, only the constant term \(A\) in \(G_p=2\rho^{-2}+A+O(\rho)\) contributes. In CR scaling coordinates \(x=\delta_{\lambda^{-1}}y\),
\[
\breve\phi_\lambda
=\lambda B(y)+A\lambda^{-1}h(y)+O(\lambda^{-2}),
\qquad
B=\frac1{\sqrt{1+|z|^2+\rho^4/4}},\quad
h=\frac18\rho^6B^3.
\]
One has \(h\to1\) at infinity, and
\[
-\Delta_{\mathbf H}B=2B^3,\qquad
\int_{\mathbf H^1}B^4\,dV=4\pi^2,\qquad
\int_{\mathbf H^1}B^3\,dV=32\pi.
\]

Write
\[
N=\int uLu\,dV=N_0+A\lambda^{-2}a+O(\lambda^{-3}),\qquad
J=\int u^4\,dV=J_0+4A\lambda^{-2}b+O(\lambda^{-3}),
\]
with \(N_0=2J_0\), \(J_0=4\pi^2\),
\[
a=\int\bigl(B(-\Delta h)+h(-\Delta B)\bigr)dV,\qquad
b=\int B^3h\,dV.
\]
Thus
\[
Q(u)=Q_0+\frac{A\lambda^{-2}}{\sqrt{J_0}}\,(a-4b)+O(\lambda^{-3}).
\]
Using \(-\Delta B=2B^3\),
\[
a-4b=\int\bigl(B(-\Delta h)-h(-\Delta B)\bigr)dV
=\lim_{R\to\infty}\int_{\rho=R}\left(h\,\partial_\nu B-B\,\partial_\nu h\right).
\]
The second boundary term vanishes, while \(h\to1\), so
\[
a-4b=\lim_{R\to\infty}\int_{\rho=R}\partial_\nu B
=-\int_{\mathbf H^1}(-\Delta B)dV
=-2\int_{\mathbf H^1}B^3dV
=-64\pi.
\]
Since \(\sqrt{J_0}=2\pi\),
\[
Q(\breve\phi_\lambda)=4\pi-32A\lambda^{-2}+O(\lambda^{-3}),
\]
and hence
\[
\frac{d}{d\lambda}Q(\breve\phi_\lambda)
=64A\lambda^{-3}+O(\lambda^{-4}).
\]

\[
\boxed{c=64}
\]

</details>

---

<a id="problem-789"></a>
## Problem `789` (Error #204) — `math.DG` · `formula`

- **来源论文**：[Aleksandrov reflection for Geometric Flows in Hyperbolic Spaces](https://arxiv.org/abs/2602.12186) (`2602.12186v1` · 分类 `math.DG` · 批次 `hard42_new`)
- **原文定位**：`Section 3, Theorem \ref{thm: gradient bound} (pointwise gradient estimate) and its proof: Claim A (characterization of directions with $p_0\in H_+(\nu,\bar s)$), the tangent-direction constraint, and the Gauss-lemma identity leading to \eqref{eq: grad estimate}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `14.3 min (859s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `46,268` · [下载完整沙盒轨迹 (`traces/problem_0789.jsonl.gz`)](../../traces/problem_0789.jsonl.gz)

### 完整题面 (Problem Statement)

Fix $n\ge 2$ and work in $\mathbb{H}^{n+1}$ in the Poincaré ball model $\mathbb{B}^{n+1}=\{x\in\mathbb{R}^{n+1}:|x|<1\}$ with metric $g_{\mathbb{H}^{n+1}}=\frac{4}{(1-|x|^2)^2}g_{\mathbb{R}^{n+1}}$, origin $0$, and let $\mathbb{S}^n\subset T_0\mathbb{H}^{n+1}$ be the unit sphere of directions with its round metric $\sigma$. For $\nu\in\mathbb{S}^n$ let $\gamma_\nu$ be the arclength geodesic with $\gamma_\nu(0)=0,\dot\gamma_\nu(0)=\nu$; for $s\in\mathbb{R}$ let $P_\nu(s)$ be the totally geodesic hyperplane orthogonal to $\gamma_\nu$ at $\gamma_\nu(s)$, let $H_+(\nu,s)$ be the component of $\mathbb{H}^{n+1}\setminus P_\nu(s)$ containing $\gamma_\nu((s,\infty))$ and $H_-(\nu,s)$ the other component, and let $\mathcal{R}_{\nu,s}$ be the isometric reflection across $P_\nu(s)$.

For a disjoint decomposition $\mathbb{H}^{n+1}=\Sigma\cup\Omega\cup E$, call $s\in\mathbb{R}$ admissible in direction $\nu$ if $\mathcal{R}_{\nu,s}((\Omega\cup\Sigma)\cap H_+(\nu,s))\subset(\Omega\cup\Sigma)\cap H_-(\nu,s)$ and $(E\cup\Sigma)\cap H_-(\nu,s)\subset\mathcal{R}_{\nu,s}((E\cup\Sigma)\cap H_+(\nu,s))$; let $s_0(\nu)$ be the infimum of admissible values in direction $\nu$ and $\bar s:=\max_{\nu\in\mathbb{S}^n}s_0(\nu)$.

Let $\Omega_0\subset\mathbb{H}^{n+1}$ be bounded open with compact embedded $C^0$ boundary $\Sigma_0=\partial\Omega_0$, and let $u$ be the continuous viscosity (level-set) solution of $\partial_t u=|Du|_{\mathbb{H}^{n+1}}F(\kappa_1,\dots,\kappa_n;t)$, where $\kappa_i$ are the eigenvalues of $D(|Du|^{-1}Du)$, $D$ is the Levi-Civita connection, and $F$ is $C^1$ and non-decreasing in each $\kappa_i$; the initial datum is the truncated signed distance to $\Sigma_0$ (negative inside $\Omega_0$). Set $\Sigma_t=\{u_t=0\}$, $\Omega_t=\{u_t<0\}$, $E_t=\{u_t>0\}$, and let $\bar s>0$ be the overall optimal admissible value of $(\Sigma_0,\Omega_0,E_0)$.

You may assume as established facts: (a) for every $\nu$ and every $t$, the optimal admissible value of $(\Sigma_t,\Omega_t,E_t)$ in direction $\nu$ is at most $s_0(\nu)$; (b) for every $\nu_0\in\mathbb{S}^n$ and $t>0$, the set $\partial\Omega_t\cap H_+(\nu_0,\bar s)$ is a Lipschitz graph over $P_{\nu_0}(\bar s)$ in Fermi (exponential) coordinates $y\mapsto\exp_y(f(y)N(y))$, with $N$ the unit normal to $P_{\nu_0}(\bar s)$ pointing into $H_+(\nu_0,\bar s)$.

Consequently the part of $\partial\Omega_t$ outside the closed geodesic ball $\overline{B(0,\bar s)}$ is a radial graph $\Phi_t(\nu)=\exp_0(r_t(\nu)\nu)$ with $r_t$ Lipschitz. Fix $t$ and a differentiability point $\nu_0$ of $r_t$ with $r:=r_t(\nu_0)>\bar s$. Applying (a) and (b) in every direction $\nu$ (note $\bar s\ge s_0(\nu)$), determine the sharp closed-form bound $G(r,\bar s)$ for $|\nabla_{\mathbb{S}^n}r_t(\nu_0)|$ (gradient taken with respect to the round metric $\sigma$), i.e. the exact supremum of $|\nabla_{\mathbb{S}^n}r_t(\nu_0)|$ allowed by the graphicality constraints over all hyperplanes $P_\nu(\bar s)$ whose half-space $H_+(\nu,\bar s)$ contains the point $\exp_0(r\nu_0)$. Give $G$ as an explicit expression in the hyperbolic quantities $r$ and $\bar s$, valid for $r>\bar s$, and sharp (attained in the limit of admissible directions).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
G(r,\bar s)=\dfrac{r\,\tanh\bar s}{\sqrt{\tanh^{2}r-\tanh^{2}\bar s}}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
G(r,\bar s)=\frac{\sinh r\,\sinh \bar s}{\sqrt{\sinh^2 r-\sinh^2\bar s}}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer does not match the reference. The reference simplifies to \(\frac{r\cosh r\,\sinh\bar s}{\sqrt{\sinh^2r-\sinh^2\bar s}}\), whereas the model gives \(\frac{\sinh r\,\sinh\bar s}{\sqrt{\sinh^2r-\sinh^2\bar s}}\). These differ for \(r>\bar s>0\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(s=\bar s\), \(a=\nu_0\), \(p=\Phi_t(a)=\gamma_a(r)\), \(r=r_t(a)\). Use the hyperboloid model with Lorentz product \(\langle\cdot,\cdot\rangle\). Write
\[
R=\sinh r,\quad C=\cosh r,\quad S=\sinh s,\quad D=\cosh s,\quad E=\dot\gamma_a(r).
\]

At a differentiability point of \(r\), if \(w=|\nabla_{\mathbb S^n}r(a)|\), then for \(v\in T_a\mathbb S^n\),
\[
d\Phi_a(v)=dr(v)E+R(0,v).
\]
Assume \(w>0\) and put \(U=(0,\nabla_\sigma r/w)\). Then \(T_p\Sigma_t\) has unit normal
\[
\eta=\frac{-R E+wU}{\sqrt{R^2+w^2}},
\]
chosen so that \(\langle \eta,E\rangle<0\). The case \(w=0\) is trivial.

For a direction \(\nu\), the ambient unit spacelike normal to \(P_\nu(s)\) is
\[
m_\nu=(\sinh s,\cosh s\,\nu)=(S,D\nu),
\]
and \(H_+(\nu,s)=\{\langle X,m_\nu\rangle>0\}\). At \(p\),
\[
A:=\langle p,m_\nu\rangle=RD\mu-CS,\qquad \mu:=a\cdot\nu,
\]
so \(p\in H_+(\nu,s)\) iff \(\mu>\mu_*:=CS/(RD)\). The vertical unit vector of the Fermi graph over \(P_\nu(s)\) at \(p\) is
\[
N_\nu(p)=\frac{m_\nu+Ap}{\sqrt{1+A^2}}.
\]
Writing \(\nu=\mu a+\sqrt{1-\mu^2}\,z\), a direct calculation gives
\[
N_\nu(p)=\alpha E+\sqrt{1-\alpha^2}\,Z,
\]
with \(Z=(0,z)\) and
\[
\alpha=\langle N_\nu(p),E\rangle
=\frac{CD\mu-RS}{\sqrt{1+(RD\mu-CS)^2}}.
\]
Moreover \(\alpha\) increases from
\[
\lambda:=\frac{S}{R}=\frac{\sinh\bar s}{\sinh r}
\]
at the limiting planes \(p\in P_\nu(\bar s)\) to \(1\) at \(\nu=a\). Thus the vertical directions coming from hyperplanes with \(p\in H_+(\nu,\bar s)\) form the cap \(\alpha>\lambda\).

Graphicality over each such hyperplane implies \(N_\nu(p)\notin T_p\Sigma_t\), equivalently \(\langle\eta,N_\nu(p)\rangle\neq0\). Since \(\langle\eta,E\rangle<0\), the strongest obstruction is when \(Z=U\):
\[
\langle\eta,N_\nu(p)\rangle\le
\frac{-R\alpha+w\sqrt{1-\alpha^2}}{\sqrt{R^2+w^2}}.
\]
The function \(h(\alpha)=-R\alpha+w\sqrt{1-\alpha^2}\) is strictly decreasing on \((0,1)\). Hence \(h(\alpha)<0\) for every actual \(\alpha>\lambda\) iff
\[
-R\lambda+w\sqrt{1-\lambda^2}\le0,
\]
where equality is the limiting case \(\alpha\downarrow\lambda\), i.e. \(\nu\) tending to a plane through \(p\). Therefore
\[
w\le \frac{R\lambda}{\sqrt{1-\lambda^2}}
=\frac{\sinh r\,\sinh\bar s}{\sqrt{\sinh^2 r-\sinh^2\bar s}}.
\]
If \(w\) were larger, \(h(\lambda)>0\), while \(h(1)<0\), so some \(\alpha\in(\lambda,1)\) and \(Z=U\) would give \(N_\nu(p)\in T_p\Sigma_t\) with \(p\in H_+(\nu,\bar s)\), contradicting graphicality. Thus the estimate is sharp.

\[
\boxed{G(r,\bar s)=\frac{\sinh r\,\sinh \bar s}{\sqrt{\sinh^2 r-\sinh^2\bar s}}}
\]

</details>

---

<a id="problem-800"></a>
## Problem `800` (Error #207) — `math.DG` · `formula`

- **来源论文**：[On the Donaldson-Scaduto conjecture](https://arxiv.org/abs/2401.15432) (`2401.15432v1` · 分类 `math.DG, math.AP, math.SG` · 批次 `qa_v9x`)
- **原文定位**：`Theorem in Section \ref{topology} ("$L$ is homeomorphic to an $n$-holed 3-sphere"), part of Theorem \ref{generalizationDonaldsonScaduto}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_no_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `26.5 min (1589s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `74,894` · [下载完整沙盒轨迹 (`traces/problem_0800.jsonl.gz`)](../../traces/problem_0800.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer $n\geq 3$ and let $p_1,\dots,p_n$ be distinct points of the plane $\mathbb{R}^2\times\{0\}\subset\mathbb{R}^3$, which are the vertices of a convex polygon, listed in counterclockwise order; write $p_{n+1}=p_1$. Let $u_1,u_2,u_3$ be the standard coordinates on $\mathbb{R}^3$ and set
$$V(u)=A+\sum_{i=1}^n\frac{1}{2|u-p_i|},\qquad A\geq 0\ \text{constant}.$$

**Gibbons–Hawking space.** Let $\pi:X^{\circ}\to\mathbb{R}^3\setminus\{p_1,\dots,p_n\}$ be a principal $U(1)$-bundle whose Chern class is $1$ on a small $2$-sphere around each $p_i$, and let $\theta$ be a $U(1)$-connection $1$-form on $X^{\circ}$ with curvature $*dV$ (Hodge star of the Euclidean $\mathbb{R}^3$). Equip $X^{\circ}$ with
$$g=V^{-1}\theta^2+V\sum_{i=1}^3du_i^2,$$
$$\omega_1=\theta\wedge du_1+V\,du_2\wedge du_3,\quad \omega_2=\theta\wedge du_2+V\,du_3\wedge du_1,\quad \omega_3=\theta\wedge du_3+V\,du_1\wedge du_2,$$
and let $X$ be the complete hyperkähler $4$-manifold obtained by adding one point $x_i$ over each $p_i$. The $U(1)$-action is the fibre rotation (generated by the vector field dual to $\theta$ with $\theta(\partial_t)=1$); it fixes exactly $x_1,\dots,x_n$, and $u_1,u_2,u_3$ (pulled back to $X$) are its moment maps for $\omega_1,\omega_2,\omega_3$ respectively, with this normalization (no additive constants).

**Calabi–Yau $3$-fold.** Let $Z=X\times\mathbb{R}^2_{(y_1,y_2)}$ with $g_Z=g+ (dy_1^2+dy_2^2)$,
$$\omega=\omega_3+dy_2\wedge dy_1,\qquad \Omega=(\omega_1+i\omega_2)\wedge(dy_2+i\,dy_1),$$
so that $\omega^3=\tfrac{3i}{4}\Omega\wedge\overline{\Omega}$. A (possibly noncompact) $3$-dimensional submanifold $L\subset Z$ is called special Lagrangian if $\omega|_L\equiv 0$ and $\mathrm{Im}(\Omega)|_L\equiv 0$. Extend the $U(1)$-action to $Z$ by $e^{it}\cdot(x,y)=(e^{it}\cdot x,y)$; its moment map for $\omega$ is the function $u_3$.

**Symplectic quotient and its coordinates.** Let $q:u_3^{-1}(0)\to Z_{\mathrm{red}}:=u_3^{-1}(0)/U(1)$ be the quotient map, the quotient being taken as a topological space. The action is free on $u_3^{-1}(0)\setminus\{x_1,\dots,x_n\}\times\mathbb{R}^2$, and the $U(1)$-invariant functions $u_1,u_2,y_1,y_2$ descend to a homeomorphism $Z_{\mathrm{red}}\cong\mathbb{R}^2_{(u_1,u_2)}\times\mathbb{R}^2_{(y_1,y_2)}=\mathbb{R}^4$ (the point $x_i$ with $y$-coordinate $y$ maps to $(p_i,y)$). All subsets of $Z_{\mathrm{red}}$ below are understood via this identification; in particular $\mathrm{Graph}(\nabla\varphi|_U)=\{(u,\nabla\varphi(u)):u\in U\}\subset\mathbb{R}^2_u\times\mathbb{R}^2_y$.

**Monge–Ampère potential.** Let $U\subset\mathbb{R}^2_{(u_1,u_2)}$ be the open convex polygon with vertices $p_1,\dots,p_n$, and let $\varphi:\overline{U}\to\mathbb{R}$ be the unique continuous convex function with **zero boundary data**, i.e. $\varphi\equiv 0$ on $\partial U$, which is smooth in $U$ and solves $\det D^2\varphi=V$ there (the right-hand side being smooth and positive on $U$, and integrable on $U$). It is strictly convex on $U$.

**The submanifold.** Put $L^{\circ}=q^{-1}\big(\mathrm{Graph}(\nabla\varphi|_U)\big)\subset u_3^{-1}(0)\subset Z$; it is a smooth $U(1)$-invariant special Lagrangian $3$-manifold diffeomorphic to $\mathbb{D}^2\times S^1$ ($\mathbb{D}^2$ the open disc), but it is not closed in $Z$. Let $L$ be the closure of $L^{\circ}$ in $Z$, equivalently the support of the closed integral current of integration defined by $L^{\circ}$; you may use that this current is a closed integral current with $\partial L=0$ and that $L$ is a smooth special Lagrangian $3$-manifold without boundary, closed as a subset of $Z$.

Determine the homeomorphism type of $L$ as a function of $n$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
S^3 \setminus (n \text{ disjoint open 3-balls}),\ \text{i.e. an } n\text{-holed 3-sphere}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\,L\ \cong\ S^3\setminus\{q_1,\dots,q_n\}\quad\text{with }q_i\text{ distinct, for every }n\ge3\,
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer is \(S^3\) with \(n\) points removed, whereas the reference is \(S^3\) with \(n\) disjoint open 3-balls removed. These are not homeomorphic: the reference is compact with \(n\) spherical boundary components, while the model’s answer is noncompact and has no boundary.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(C_i:=L\cap(\{x_i\}\times \mathbb R^2_y)\). The key is the orbit space \(Q:=L/U(1)\).

Near an open side of \(U\), a finite limit of \(\nabla\varphi\) would add a whole free \(U(1)\)-orbit, giving a \(2\)-dimensional stratum in the support; this is impossible since the support \(L\) is a smooth \(3\)-manifold. Thus sides contribute only ends.

Near a vertex, the scaling of
\[
\det D^2\varphi=\frac1{2|u-p_i|}+O(1)
\]
in polar coordinates gives a non-affine convex tangent cone, and \(\nabla\varphi\) has a finite directional limit depending on the angle of approach. The two endpoint directions go to infinity because of the adjacent flat sides. Hence, for each \(i\), \(C_i\) is one properly embedded open arc; it is fixed by \(U(1)\). Locally \(L\) is \(C_i\times D^2\) with the standard rotation on \(D^2\).

So \(Q\) is obtained from \(U\) by replacing each polygon vertex by an open boundary interval and leaving each side as an end. Equivalently, with \(B\) the real blow-up of \(\overline U\) at the \(n\) vertices, \(B\cong \overline{\mathbb D}^2\) and
\[
Q\cong B\setminus(E_1\cup\cdots\cup E_n),
\]
where the \(E_j\)'s are the \(n\) side arcs on \(\partial B\). Collapsing those disjoint boundary arcs identifies \(Q\) with
\[
\overline{\mathbb D}^2\setminus\{e_1,\dots,e_n\},\qquad e_j\in S^1.
\]

Choose a trivialization over the contractible interior \(U\). The closure \(L\) is exactly the collapsed-circle space over \(Q\):
\[
L\cong \big((\operatorname{int}Q)\times S^1\big)\cup \partial Q.
\]
For the closed disk this space is \(S^3\), for example via
\[
(z,e^{it})\longmapsto \left(\sqrt{1-|z|^2}\,e^{it},\,z\right)\in S^3\subset\mathbb C^2.
\]
Deleting the \(n\) boundary points \(e_j\) in the base deletes the corresponding \(n\) fixed points in \(S^3\). Therefore
\[
\boxed{\,L\ \cong\ S^3\setminus\{q_1,\dots,q_n\}\quad\text{with }q_i\text{ distinct, for every }n\ge3\, }.
\]

</details>

---

<a id="problem-820"></a>
## Problem `820` (Error #217) — `math.DG` · `formula`

- **来源论文**：[On the H-type deviation of step two Carnot groups](https://arxiv.org/abs/2312.06076) (`2312.06076v1` · 分类 `math.DG` · 批次 `hard42_new`)
- **原文定位**：`Section 4 ("The H-type deviation of products of Heisenberg groups"): proof of Theorem 1.2 (\ref{th:main2}, equation \eqref{eq:deltaG-for-H-group-products}) together with the Remark immediately following that proof, which treats the extra Euclidean factor $\mathbb R^{\nu}$`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `4.5 min (271s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `13,217` · [下载完整沙盒轨迹 (`traces/problem_0820.jsonl.gz`)](../../traces/problem_0820.jsonl.gz)

### 完整题面 (Problem Statement)

Fix integers $\ell \ge 1$, $1 \le k_1 \le k_2 \le \cdots \le k_\ell$, set $n = k_1 + \cdots + k_\ell$, and fix an integer $\nu \ge 0$. Let $\mathfrak g = \mathfrak v_1 \oplus \mathfrak v_2$ be the step-two stratified Lie algebra with
$\mathfrak v_1 = \operatorname{span}\{X_{i,j}, Y_{i,j} : 1 \le i \le \ell,\ 1 \le j \le k_i\} \oplus \operatorname{span}\{E_1,\ldots,E_\nu\}$, $\mathfrak v_2 = \operatorname{span}\{T_1,\ldots,T_\ell\}$,
whose only nonzero brackets among these basis vectors are $[X_{i,j}, Y_{i,j}] = T_i$ for all relevant $i,j$ (in particular the $E_a$ are central and $[\mathfrak g, \mathfrak v_2] = 0$). Let $\mathbb G = \mathbb H^{k_1} \times \cdots \times \mathbb H^{k_\ell} \times \mathbb R^{\nu}$ be the associated simply connected group, with the Euclidean directions $E_a$ placed in the first layer, so $\dim \mathfrak v_1 = 2n+\nu$ and $\dim \mathfrak v_2 = \ell$. Fix the horizontal inner product $g_h$ for which $\{X_{i,j}, Y_{i,j}, E_a\}$ is orthonormal.

For any inner product $g_v$ on $\mathfrak v_2$, define Kaplan's operator $\mathbf J_T^{[g_v]} \in \operatorname{End}(\mathfrak v_1)$ by $g_h(\mathbf J_T^{[g_v]}(U), V) = g_v([U,V], T)$ for all $U,V \in \mathfrak v_1$, and put
$\delta(\mathbb G, g_v) = (2n+\nu)^{-1/2} \sup\{ \| (\mathbf J_T^{[g_v]})^2 + \mathbf{Id}_{\mathfrak v_1} \|_{HS} : T \in \mathfrak v_2,\ g_v(T,T) = 1 \}$, where $\|\mathbf A\|_{HS} = \operatorname{trace}(\mathbf A^t \mathbf A)^{1/2}$, and
$\delta(\mathbb G) = \inf_{g_v} \delta(\mathbb G, g_v)$, the infimum being over all inner products $g_v$ on $\mathfrak v_2$ (not only those making $T_1,\ldots,T_\ell$ orthogonal).

Compute $\delta(\mathbb G)$ exactly: give a closed-form expression in $k_1,\ldots,k_\ell$ and $\nu$ (equivalently in $n$, $k_1$ and $\nu$), containing no infimum, supremum, eigenvalue or variational characterization.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
$\delta(\mathbb G) = \sqrt{1 - \frac{2k_1+\nu}{2n+\nu}} = \sqrt{\frac{2(n-k_1)}{2n+\nu}}$, where $n=\sum_{i=1}^{\ell}k_i$ and $k_1=\min_i k_i$
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\delta(\mathbb G)=\sqrt{\frac{\nu+2(n-k_1)}{\nu+2n}}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer has numerator \(\nu+2(n-k_1)\), whereas the reference has numerator \(2(n-k_1)\). They coincide when \(\nu=0\), but differ for \(\nu>0\), which is allowed.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(a_i=2k_i\), so \(\sum_i a_i=2n\), and set \(D=2n+\nu\).

For a fixed vertical metric, write \(G_{ij}=g_v(T_i,T_j)\) and \(H=G^{-1}\). If \(T=\sum_i t_iT_i\), define
\[
\alpha_i=g_v(T_i,T)=(Gt)_i .
\]
Then \(g_v(T,T)=1\) is equivalent to
\[
\alpha^T H\alpha=1.
\]
The bracket structure gives
\[
\mathbf J_T=\bigoplus_i \alpha_i\begin{pmatrix}0&-1\\1&0\end{pmatrix}^{\oplus k_i}\oplus 0_{\nu},
\]
hence
\[
\left\|(\mathbf J_T)^2+\mathrm{Id}\right\|_{HS}^2
=
\nu+\sum_i a_i(1-\alpha_i^2)^2.
\tag{1}
\]

For an arbitrary \(G\), take \(\alpha=H_{11}^{-1/2}e_1\), which is admissible. Then (1) gives
\[
\left\|(\mathbf J_T)^2+\mathrm{Id}\right\|_{HS}^2
\ge \nu+\sum_{i>1}a_i
=
\nu+2n-2k_1.
\]
Thus
\[
\delta(\mathbb G)^2\ge \frac{\nu+2n-2k_1}{D}.
\]

Now choose \(G=I\), i.e. \(T_1,\dots,T_\ell\) orthonormal. Then \(\alpha_i=t_i\), so with \(x_i=\alpha_i^2\) we have \(x_i\ge0\) and \(\sum_i x_i=1\). Since \(0\le x_i\le1\),
\[
(1-x_i)^2\le 1-x_i,
\]
and because \(a_i\ge a_1=2k_1\),
\[
\nu+\sum_i a_i(1-x_i)^2
\le
\nu+\sum_i a_i(1-x_i)
=
\nu+2n-\sum_i a_ix_i
\le
\nu+2n-2k_1.
\]
Equality is attained at \(x=e_1\), i.e. \(T=T_1\). So for this vertical metric the supremum is exactly \(\sqrt{\nu+2n-2k_1}\). Therefore the lower bound is sharp.

\[
\boxed{\delta(\mathbb G)=\sqrt{\frac{\nu+2(n-k_1)}{\nu+2n}}}
\]

</details>

---

<a id="problem-847"></a>
## Problem `847` (Error #225) — `math.DG` · `formula`

- **来源论文**：[Examples for Scalar Sphere Stability](https://arxiv.org/abs/2301.01292) (`2301.01292v1` · 分类 `math.DG, math.MG` · 批次 `hard42_new`)
- **原文定位**：`Section 3 (Wells and Tunnels), Subsection 3.1 'A Submanifold defined by a curve': equation (3.1) (\label{scal}), derived from the Gauss equations together with Lemma 3.1 (\label{princurv}); this identity is what Lemma 3.3 (\label{scalposlem}) and Propositions 3.1/3.2 (propW/propT) are built on.`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `10.9 min (653s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `34,006` · [下载完整沙盒轨迹 (`traces/problem_0847.jsonl.gz`)](../../traces/problem_0847.jsonl.gz)

### 完整题面 (Problem Statement)

Fix the following setup and conventions (all from the well/tunnel construction). Let $(M^n,g)$, $n\ge 3$, be a Riemannian manifold, $p\in M$, and let $B=B_g(p,2\delta)$ be a geodesic ball with $\delta>0$ small. On $B\setminus\{p\}$ write $g=dr^2+g_r$ in geodesic polar coordinates, where $r=d_g(p,\cdot)$, $g_r$ is the induced metric on $\partial B_g(p,r)$, and $\partial_r$ is the unit radial field. Let $(X,g_X)=(\mathbb{R}\times B,\,dt^2+dr^2+g_r)$, let $\rho$ be a geodesic radius from $p$ to $\partial B$, and let $S=\mathbb{R}\times\rho$ (coordinates $(t,r)$), a totally geodesic surface of $X$. Let $\gamma(s)=(t(s),r(s))$ be a smooth curve in $S$ with $r(s)>0$, parameterized by arclength, with unit tangent $\frac{d\gamma}{ds}=(\sin\theta(s),-\cos\theta(s))$ and geodesic curvature $k(s)=\frac{d\theta}{ds}$. Define the rotational hypersurface $\Sigma=\{(y,q)\in X:(y,d_g(p,q))\in\gamma\}$ with the metric induced from $g_X$. Fix a point of $\Sigma\cap S$ and write $r,\theta,k$ for the values there; along $\Sigma\cap S$ the unit normal of $\Sigma$ in $X$ is $\nu=\cos\theta\,\partial_t+\sin\theta\,\partial_r$. Let $e_1=\sin\theta\,\partial_t-\cos\theta\,\partial_r$ (tangent to $\gamma$) and let $e_2,\dots,e_n$ be an orthonormal frame of $T\Sigma$ tangent to the geodesic sphere $\partial B_g(p,r)$. Conventions: principal curvatures $\lambda_i=\langle\nabla_{e_i}e_i,\nu\rangle$ (so $\lambda_1=k$); $K_{ij}=R(e_j,e_i,e_i,e_j)$ and $R=\sum_{i\neq j}K_{ij}$, so the unit round $n$-sphere has $R=n(n-1)$; the Gauss equation reads $K^{\Sigma}_{ij}=K^{X}_{ij}+\lambda_i\lambda_j$. You may use the standard small-$r$ expansion of the shape operator of geodesic spheres, denoting bounded remainders by $O(1)$ and $O(r)$.

Compute the scalar curvature $R^{\Sigma}$ of the induced metric at that point, as an exact expression in $R^M$, $\mathrm{Ric}^M(\partial_r,\partial_r)$ (both evaluated at the point of $\rho$ at distance $r$ from $p$), $n$, $r$, $\theta$ and $k$, retaining the $O(1)$ and $O(r)$ remainder terms attached to their leading terms.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
R^{\Sigma}=R^M-2\,\mathrm{Ric}^M(\partial_r,\partial_r)\sin^2\theta+(n-1)(n-2)\left(\frac{1}{r^2}+O(1)\right)\sin^2\theta-(n-1)\left(\frac{1}{r}+O(r)\right)k\sin\theta
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
R^{\Sigma}
=
R^M
-2\,\operatorname{Ric}^M(\partial_r,\partial_r)\sin^2\theta
-\frac{2(n-1)k\sin\theta}{r}
+\frac{(n-1)(n-2)\sin^2\theta}{r^2}
+O(r)\,k\sin\theta
+O(1)\sin^2\theta
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer has leading mixed term \(-2(n-1)k\sin\theta/r\), whereas the reference has \(-(n-1)k\sin\theta/r\). This factor-of-two discrepancy cannot be absorbed into the \(O(r)k\sin\theta\) remainder.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(s=\sin\theta\), \(c=\cos\theta\), and diagonalize the spherical Weingarten map at the chosen point. With the convention in the question,
\[
\lambda_1=k,\qquad 
\lambda_\alpha=s\,\Big\langle \nabla^M_{e_\alpha}e_\alpha,\partial_r\Big\rangle
=-\frac{s}{r}+O(r)s,\quad \alpha=2,\dots,n.
\]
Also,
\[
\sum_{\alpha=2}^n K^M_{\partial_r,\alpha}=\operatorname{Ric}^M(\partial_r,\partial_r),
\qquad
\sum_{\alpha\ne\beta\ge2}K^M_{\alpha\beta}=R^M-2\operatorname{Ric}^M(\partial_r,\partial_r),
\]
so the ambient contribution from \(X\) on \(T\Sigma\) is
\[
\sum_{i\ne j}K^X_{ij}
=2c^2\operatorname{Ric}^M(\partial_r,\partial_r)
+\bigl(R^M-2\operatorname{Ric}^M(\partial_r,\partial_r)\bigr)
=R^M-2s^2\operatorname{Ric}^M(\partial_r,\partial_r).
\]
The extrinsic contribution is
\[
2\lambda_1\sum_{\alpha=2}^n\lambda_\alpha+\sum_{\alpha\ne\beta\ge2}\lambda_\alpha\lambda_\beta
=
-\frac{2(n-1)ks}{r}+O(r)ks
+\frac{(n-1)(n-2)s^2}{r^2}+O(1)s^2 .
\]
Thus, retaining the requested remainders,
\[
\boxed{
R^{\Sigma}
=
R^M
-2\,\operatorname{Ric}^M(\partial_r,\partial_r)\sin^2\theta
-\frac{2(n-1)k\sin\theta}{r}
+\frac{(n-1)(n-2)\sin^2\theta}{r^2}
+O(r)\,k\sin\theta
+O(1)\sin^2\theta
}
\]
with \(R^M\) and \(\operatorname{Ric}^M(\partial_r,\partial_r)\) evaluated at the angular point of \(\rho\) at distance \(r\), and with the \(O(1)\), \(O(r)\) bounds uniform for small \(r\).

</details>

---

<a id="problem-924"></a>
## Problem `924` (Error #249) — `math.DG` · `formula`

- **来源论文**：[The Geometry of Cochains on Sampled Vietoris-Rips Complexes](https://arxiv.org/abs/2608.11137) (`2608.11137v1` · 分类 `math.DG, math.AT, math.ST, stat.TH` · 批次 `qa_v9x`)
- **原文定位**：`Theorem thm:main_codiff (Section 4.2, Codifferential Convergence)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `9.5 min (570s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `27,466` · [下载完整沙盒轨迹 (`traces/problem_0924.jsonl.gz`)](../../traces/problem_0924.jsonl.gz)

### 完整题面 (Problem Statement)

Let $M\subset\mathbb{R}^N$ be a compact smooth embedded $m$-dimensional manifold without boundary with the induced metric, and let $X=(x_1,\dots,x_n)\subset M$ be i.i.d. samples from the uniform measure, i.e. density $\rho\equiv\rho_0=\mathrm{vol}_M(M)^{-1}$. For $\epsilon>0$ let $X_\epsilon$ be the ambient Euclidean Vietoris–Rips complex of $X$ (a subset is a simplex iff its Euclidean diameter is $<\epsilon$), with simplices oriented by sample order, and let $\hat d$ be the simplicial coboundary. Fix $\theta:[0,\infty)\to[0,\infty)$ non-increasing, Lipschitz on $[0,1)$, equal to $0$ on $[1,\infty)$, with $\theta(0)=1$ and $\inf_{[0,1)}\theta>0$, and set $\kappa^r_{\theta,\epsilon}(\mathbf z)=\theta\big(\mathrm{diam}(\mathbf z)^2/\epsilon^2\big)$ for $r\ge1$, $\kappa^0_{\theta,\epsilon}=1$. In each degree $r$ use the unweighted inner product
$$\langle a,b\rangle_{n,\epsilon}=\binom{n}{r+1}^{-1}\frac{(r!)^2}{\epsilon^{r(m+2)}}\sum_{\mathbf y\in S^r_\epsilon(X)}a(\mathbf y)b(\mathbf y)\kappa^r_{\theta,\epsilon}(\mathbf y),$$
and let $\hat\delta$ be the adjoint of $\hat d$ with respect to these inner products. Fix $1\le k\le m$. Let $U_\epsilon$ be the $\epsilon$-tubular neighbourhood of $M$ with nearest-point projection $\pi$, and consider pullback forms $\alpha=\pi^*\tilde\alpha$, $\beta=\pi^*\tilde\beta$ with $\tilde\alpha,\tilde\beta\in\Omega^k(M)$; discretize by integrating over affine Euclidean simplices, $q\alpha(y_0,\dots,y_k)=\int_{\Delta^k}\sigma_{\mathbf y}^*\alpha$. Let $\mathcal{B}_M^k=\{\tilde\alpha\in\Omega^k(M):\|\tilde\alpha\|_{\mathcal{C}^2(M)}\le1\}$ (intrinsic covariant $\mathcal{C}^2$ norm), let $\delta$ be the smooth codifferential on $M$, and let $\sigma^\theta_{\delta,k}>0$ be the constant depending only on $m,k,\theta$ appearing in the limit. Using $\kappa=\kappa^{k-1}_{\theta,\epsilon_n}$ in degree $k-1$, the uniform high-probability estimate has the form: with probability at least $1-p$,
$$\sup_{\tilde\alpha,\tilde\beta\in\mathcal{B}_M^k}\big|\langle\hat\delta q\alpha,\hat\delta q\beta\rangle^{\kappa}_{n,\epsilon_n}-\rho_0^{k+2}\sigma^\theta_{\delta,k}\langle\delta\tilde\alpha,\delta\tilde\beta\rangle_M\big|\le C\Big(n^{-r}+\frac{\sqrt{\log(1/p)}}{n^{1/2-r}}+\frac{\log(1/p)}{n\,\epsilon_n^{m(k+1)+2}}\Big),\qquad \epsilon_n\asymp n^{-r}.$$
Determine the exponent $r$ (as a function of $m$ and $k$) given by the optimal balance of the deterministic bias against the uniform stochastic error, for which the leading term of the bound is $n^{-r}$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\dfrac{2}{2mk+5m+6}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\,r=\frac{1}{m(k+1)+3}\,
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer \(r=\frac{1}{mk+m+3}\) is not equivalent to the reference \(r=\frac{2}{2mk+5m+6}\) for \(m\ge1\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Substitute \(\epsilon_n\asymp n^{-r}\) and set \(D=m(k+1)+2\). The three powers of \(n\) are

\[
n^{-r},\qquad 
n^{-1/2+r}\sqrt{\log(1/p)},\qquad
n^{-1+rD}\log(1/p).
\]

For the deterministic term \(n^{-r}\) to dominate (up to the displayed logarithms), we need

\[
r\le \frac12-r \quad\Longleftrightarrow\quad r\le \frac14,
\]
and
\[
r\le 1-rD
\quad\Longleftrightarrow\quad
r\le \frac{1}{D+1}
=\frac{1}{m(k+1)+3}.
\]

Since \(m\ge k\ge1\), \(m(k+1)+3\ge5\), so the second constraint is smaller than \(1/4\). Thus the optimal polynomial balance is

\[
\boxed{\,r=\frac{1}{m(k+1)+3}\, } .
\]

At equality the Bernstein term carries the extra factor \(\log(1/p)\); for fixed confidence this is absorbed into the constant, and strictly log-free dominance requires taking any \(r<1/(m(k+1)+3)\) arbitrarily close.

</details>

---

<a id="problem-957"></a>
## Problem `957` (Error #260) — `math.DG` · `tuple`

- **来源论文**：[Long-time existence of the pluriclosed flow on some fibrations](https://arxiv.org/abs/2606.23540) (`2606.23540v1` · 分类 `math.DG, math.CV` · 批次 `hard42_new`)
- **原文定位**：`Section 3.1 (Nilmanifolds), Lemma \ref{leftinvcurv}, identities (11), (22), (33) and the resulting equality (flat); used in the proof of Theorem \ref{main3}-1 via Proposition \ref{main1}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_no_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `16.7 min (1001s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `56,431` · [下载完整沙盒轨迹 (`traces/problem_0957.jsonl.gz`)](../../traces/problem_0957.jsonl.gz)

### 完整题面 (Problem Statement)

Let $\mathfrak g$ be a real $2$-step nilpotent Lie algebra ($[\mathfrak g,[\mathfrak g,\mathfrak g]]=0$) with centre $\mathfrak z$, let $J$ be an integrable complex structure on $\mathfrak g$ with $J\mathfrak z=\mathfrak z$, and let $g$ be an arbitrary $J$-invariant inner product on $\mathfrak g$; regard $(\mathfrak g,J,g)$ as left-invariant data on the simply connected Lie group $G$ with Lie algebra $\mathfrak g$ (so all frame coefficients are constant). Extend $g$ complex-bilinearly to $\mathfrak g\otimes\mathbb C$, put $\mathfrak g^{1,0}=\{X-iJX:X\in\mathfrak g\}$ and $\mathfrak g^{0,1}=\overline{\mathfrak g^{1,0}}$, denote by $A^{1,0},A^{0,1}$ the components of $A\in\mathfrak g\otimes\mathbb C$, and set $|A^{0,1}|_g^2:=g(A^{0,1},\overline{A^{0,1}})$. Fix a unitary frame $\{Z_1,\dots,Z_n\}$ of $\mathfrak g^{1,0}$, i.e. $g(Z_a,\bar Z_b)=\delta_{ab}$, write $Z_{\bar b}:=\bar Z_b$, and let $\mathfrak z^{\perp}$ be the real $g$-orthogonal complement of $\mathfrak z$ in $\mathfrak g$. Let $\nabla$ be the Chern connection of $(g,J)$ (the unique connection with $\nabla g=0$, $\nabla^{0,1}=\bar\partial$ and vanishing $(1,1)$-part of torsion), let $R(X,Y)=\nabla_X\nabla_Y-\nabla_Y\nabla_X-\nabla_{[X,Y]}$ and $R(U,\bar V,Z,\bar W):=g(R(U,\bar V)Z,\bar W)$. Compute exactly the following three families, expressed only through the Lie bracket, $g$ and the frame (no connection coefficients or covariant derivatives may appear in the answer): (a) $R(U,\bar V,Z,\bar W)$ for arbitrary $U,V,W\in\mathfrak g^{1,0}$ and $Z\in\mathfrak z^{1,0}$; (b) $R(U,\bar U,W,\bar W)$ for arbitrary $U\in\mathfrak g^{1,0}$ and $W\in(\mathfrak z^{\perp})^{1,0}$; (c) $R(U,\bar U,Z,\bar Z)$ for arbitrary $U\in\mathfrak g^{1,0}$ and $Z\in\mathfrak z^{1,0}$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(a) $0$;  (b) $-\big|[U,\bar W]^{0,1}\big|_g^2$;  (c) $\sum_{l=1}^{n}\big|g([U,Z_{\bar l}],Z)\big|^2$
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{aligned}
\text{(a)}\quad
R(U,\bar V,Z,\bar W)
&=\sum_{a=1}^n
g\!\left(Z,[U,Z_{\bar a}]^{0,1}\right)\,
\overline{
g\!\left(W,[V,Z_{\bar a}]^{0,1}\right)
} \\[1mm]
&\quad\left(
=-\sum_{a=1}^n
g\!\left(Z,[U,Z_{\bar a}]^{0,1}\right)
g\!\left([Z_a,\bar V]^{1,0},\bar W\right)
\right),\\[2mm]
\text{(b)}\quad
R(U,\bar U,W,\bar W)
&=-\left|[U,\bar W]^{0,1}\right|_g^{\,2},
\qquad W\in(\mathfrak z^\perp)^{1,0},\\[2mm]
\text{(c)}\quad
R(U,\bar U,Z,\bar Z)
&=\sum_{a=1}^n
\left|
g\!\left(Z,[U,Z_{\bar a}]^{0,1}\right)
\right|^2,
\qquad Z\in\mathfrak z^{1,0}.
\end{aligned}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> Parts (b) and (c) match the reference, but part (a) gives a bracket sum instead of the required answer 0. Therefore the full final answer does not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(Z_{\bar a}:=\bar Z_a\). Since \(\mathfrak g\) is 2-step, every bracket lies in \(\mathfrak z_{\mathbb C}\); since \(J\mathfrak z=\mathfrak z\), its \((1,0)\)- and \((0,1)\)-parts are also central.

For \(X,Y,C\in\mathfrak g^{1,0}\), the Chern conditions give
\[
\nabla_{\bar X}Y=[\bar X,Y]^{1,0},\qquad
\nabla_X\bar Y=[X,\bar Y]^{0,1},
\]
and metric compatibility in the unitary frame gives
\[
g(\nabla_XY,\bar C)=-g\!\left(Y,[X,\bar C]^{0,1}\right). \tag{1}
\]
In particular, \(\nabla_A X=0\) whenever \(A\in\mathfrak z_{\mathbb C}\) is the first argument.

For (a), with \(Z\in\mathfrak z^{1,0}\), \(\nabla_{\bar V}Z=0\) and \(\nabla_{[U,\bar V]}Z=0\). Put \(Y=\nabla_UZ\). By (1),
\[
Y=-\sum_{a=1}^n g\!\left(Z,[U,Z_{\bar a}]^{0,1}\right)Z_a.
\]
Hence \(R(U,\bar V)Z=-\nabla_{\bar V}Y\), giving the formula below.

For (b), set \(D=[U,\bar W]^{0,1}\). Then
\[
\nabla_{\bar U}W=[\bar U,W]^{1,0}=\bar D.
\]
Also \(\nabla_{\bar U}\nabla_UW\) is central, hence orthogonal to \(\bar W\in(\mathfrak z^\perp)^{0,1}\), and \(\nabla_{[U,\bar U]}W=0\). Therefore
\[
R(U,\bar U,W,\bar W)=g(\nabla_U\bar D,\bar W)
=-g(\bar D,D)=-\left|D\right|_g^2.
\]

Thus, with the scalar modulus denoted by \(|\cdot|\),
\[
\boxed{
\begin{aligned}
\text{(a)}\quad
R(U,\bar V,Z,\bar W)
&=\sum_{a=1}^n
g\!\left(Z,[U,Z_{\bar a}]^{0,1}\right)\,
\overline{
g\!\left(W,[V,Z_{\bar a}]^{0,1}\right)
} \\[1mm]
&\quad\left(
=-\sum_{a=1}^n
g\!\left(Z,[U,Z_{\bar a}]^{0,1}\right)
g\!\left([Z_a,\bar V]^{1,0},\bar W\right)
\right),\\[2mm]
\text{(b)}\quad
R(U,\bar U,W,\bar W)
&=-\left|[U,\bar W]^{0,1}\right|_g^{\,2},
\qquad W\in(\mathfrak z^\perp)^{1,0},\\[2mm]
\text{(c)}\quad
R(U,\bar U,Z,\bar Z)
&=\sum_{a=1}^n
\left|
g\!\left(Z,[U,Z_{\bar a}]^{0,1}\right)
\right|^2,
\qquad Z\in\mathfrak z^{1,0}.
\end{aligned}}
\]

</details>

---
