# `math.NA` — HY4 (`Hy-dev1016-R2`) 错误题目详单（13 / 23 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#4](#problem-18) | `18` | `analysis` | [`2307.10767`](https://arxiv.org/abs/2307.10767) | 否 (`False`) | `completed` · 7.5m · 0 cmds |
| [#28](#problem-126) | `126` | `analysis` | [`2606.04190`](https://arxiv.org/abs/2606.04190) | 是 (`True`) | `completed` · 73.7m · 7 cmds |
| [#35](#problem-170) | `170` | `analysis` | [`2506.15782`](https://arxiv.org/abs/2506.15782) | 是 (`True`) | `completed` · 35.5m · 0 cmds |
| [#68](#problem-297) | `297` | `analysis` | [`2506.12688`](https://arxiv.org/abs/2506.12688) | 否 (`False`) | `completed` · 48.5m · 2 cmds |
| [#92](#problem-382) | `382` | `analysis` | [`2607.08577`](https://arxiv.org/abs/2607.08577) | 否 (`False`) | `completed` · 43.5m · 24 cmds |
| [#112](#problem-465) | `465` | `analysis` | [`2406.03634`](https://arxiv.org/abs/2406.03634) | 否 (`False`) | `completed` · 21.9m · 0 cmds |
| [#123](#problem-503) | `503` | `analysis` | [`2508.06264`](https://arxiv.org/abs/2508.06264) | 否 (`False`) | `completed` · 18.0m · 0 cmds |
| [#153](#problem-593) | `593` | `analysis` | [`2608.13839`](https://arxiv.org/abs/2608.13839) | 否 (`False`) | `completed` · 7.1m · 0 cmds |
| [#175](#problem-676) | `676` | `analysis` | [`2605.01633`](https://arxiv.org/abs/2605.01633) | 否 (`False`) | `completed` · 28.0m · 0 cmds |
| [#197](#problem-761) | `761` | `analysis` | [`2305.11547`](https://arxiv.org/abs/2305.11547) | 否 (`False`) | `completed` · 11.5m · 1 cmds |
| [#210](#problem-806) | `806` | `analysis` | [`2605.24231`](https://arxiv.org/abs/2605.24231) | 否 (`False`) | `completed` · 10.3m · 0 cmds |
| [#251](#problem-932) | `932` | `unknown` | [`2509.13950`](https://arxiv.org/abs/2509.13950) | 否 (`False`) | `completed` · 9.1m · 0 cmds |
| [#266](#problem-973) | `973` | `analysis` | [`2312.00463`](https://arxiv.org/abs/2312.00463) | 否 (`False`) | `completed` · 11.0m · 3 cmds |

---

<a id="problem-18"></a>
## Problem `18` (Error #4) — `math.NA` · `formula`

- **来源论文**：[A Fully Parallelized and Budgeted Multi-Level Monte Carlo Method and the Application to Acoustic Waves](https://arxiv.org/abs/2307.10767) (`2307.10767v1` · 分类 `math.NA, cs.DC, cs.NA` · 批次 `qa_v9x`)
- **原文定位**：`Proposition 2.4 (proposition:bmlmc-proposition), "Convergence of a parallelized BMLMC method", eq. (eq:bmlmc-theorem)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `7.5 min (452s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `18,973` · [下载完整沙盒轨迹 (`traces/problem_0018.jsonl.gz`)](../../traces/problem_0018.jsonl.gz)

### 完整题面 (Problem Statement)

Consider a multi-level Monte Carlo method for estimating $\mathbb{E}[Q]$ with a hierarchy of finite element discretizations of mesh widths $h_\ell = 2^{-\ell}h_0$, $\ell=0,\dots,L$, satisfying the standard MLMC assumptions $|\mathbb{E}[Q_\ell-Q]|\le c_\alpha h_\ell^{\alpha}$, $\mathbb{V}[Q_\ell-Q_{\ell-1}]\le c_\beta h_\ell^{\beta}$, $\mathrm{C}(Q_\ell(y^{(m)}))\le c_\gamma h_\ell^{-\gamma}$ with $\alpha,\beta,\gamma>0$, $\alpha\ge\tfrac12\min\{\beta,\gamma\}$ and constants independent of $\ell$, and with $\beta\neq\gamma$. A budgeted MLMC implementation is run on a cluster with $|\mathcal{P}|$ processing units and a reserved wall-clock time budget $T_{\mathrm{B}}$, so the total cost budget is $B=|\mathcal{P}|\cdot T_{\mathrm{B}}$ measured in CPU seconds; the run is *feasible*, i.e. it fully utilizes but does not exceed the budget. Let $\lambda_{\mathrm{p}}\in[0,1]$ be the parallelization constant, i.e. the fraction of the implemented algorithm executed in parallel on all $|\mathcal{P}|$ units (the remaining fraction $1-\lambda_{\mathrm{p}}$ being serial). Combining the classical MLMC $\epsilon$-cost theorem with Gustafson's weak-scaling law, state the resulting upper bound (up to a hidden multiplicative constant) for the achievable root mean squared error $\epsilon$ as an explicit expression in $\lambda_{\mathrm{p}}$, $|\mathcal{P}|$, $T_{\mathrm{B}}$, giving in particular the explicit value of the decay exponent in each of the two regimes $\beta>\gamma$ and $\beta<\gamma$ in terms of $\alpha,\beta,\gamma$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
$\epsilon \lesssim (1-\lambda_{\mathrm{p}})\,T_{\mathrm{B}}^{-\delta} + \lambda_{\mathrm{p}}\,(|\mathcal{P}|\,T_{\mathrm{B}})^{-\delta}$ with $\delta = \tfrac{1}{2}$ if $\beta>\gamma$ and $\delta = \dfrac{\alpha}{2\alpha+(\gamma-\beta)}$ if $\beta<\gamma$
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\frac12\quad(\beta>\gamma),\qquad
\frac{\alpha}{2\alpha+\gamma-\beta}\quad(\beta<\gamma).
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The decay exponents match, but the error bound does not. The model gives \(T_{\mathrm B}^{-\delta}(1-\lambda_{\mathrm p}+\lambda_{\mathrm p}|\mathcal P|)^{-\delta}\), whereas the reference gives \(T_{\mathrm B}^{-\delta}[(1-\lambda_{\mathrm p})+\lambda_{\mathrm p}|\mathcal P|^{-\delta}]\). These expressions are not equivalent up to a parameter-independent multiplicative constant.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Gustafson’s fixed-time speedup for a parallel fraction \(\lambda_{\mathrm p}\) is
\[
S_{\mathrm G}(|\mathcal P|)
=(1-\lambda_{\mathrm p})+\lambda_{\mathrm p}|\mathcal P|
=1+\lambda_{\mathrm p}(|\mathcal P|-1).
\]
Thus the serial-equivalent work available within wall time \(T_{\mathrm B}\) is
\[
B_{\mathrm{G}}
=T_{\mathrm B}S_{\mathrm G}
=|\mathcal P|T_{\mathrm B}
 \left(\lambda_{\mathrm p}+\frac{1-\lambda_{\mathrm p}}{|\mathcal P|}\right).
\]

The classical MLMC complexity theorem gives
\[
\operatorname{Cost}_{\mathrm{MLMC}}(\varepsilon)\lesssim
\begin{cases}
\varepsilon^{-2},&\beta>\gamma,\\[1mm]
\varepsilon^{-\left(2+\frac{\gamma-\beta}{\alpha}\right)}
=\varepsilon^{-\frac{2\alpha+\gamma-\beta}{\alpha}},&\beta<\gamma.
\end{cases}
\]
Inverting these bounds at the feasible budget therefore yields

\[
\boxed{
\varepsilon\ \lesssim\
\begin{cases}
\displaystyle
\Big[T_{\mathrm B}\big(1+\lambda_{\mathrm p}(|\mathcal P|-1)\big)\Big]^{-1/2},
&\beta>\gamma,\\[3mm]
\displaystyle
\Big[T_{\mathrm B}\big(1+\lambda_{\mathrm p}(|\mathcal P|-1)\big)\Big]^{-\frac{\alpha}{\,2\alpha+\gamma-\beta\,}},
&\beta<\gamma.
\end{cases}}
\]

Hence the decay exponents are
\[
\boxed{\frac12\quad(\beta>\gamma),\qquad
\frac{\alpha}{2\alpha+\gamma-\beta}\quad(\beta<\gamma).}
\]
Equivalently, each power may be written with
\(\,|\mathcal P|T_{\mathrm B}\big(\lambda_{\mathrm p}+(1-\lambda_{\mathrm p})/|\mathcal P|\big)\,\)
inside the brackets.

</details>

---

<a id="problem-126"></a>
## Problem `126` (Error #28) — `math.NA` · `asymptotic_order`

- **来源论文**：[Sampling and reconstruction of convex functions](https://arxiv.org/abs/2606.04190) (`2606.04190v1` · 分类 `math.NA, cs.NA, math.FA` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 2.2 (\ref{T:tensorL}), part (iv), equation (\ref{orL2})`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_no_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `73.7 min (4424s)` · 轮数 `1` · Shell/Python/Sage 命令 `7` 次 · Output Tokens `205,655` · [下载完整沙盒轨迹 (`traces/problem_0126.jsonl.gz`)](../../traces/problem_0126.jsonl.gz)

### 完整题面 (Problem Statement)

Let $\Omega=[0,1]^d$, $d\ge 1$, and let $\mathcal{L}$ be the class of convex functions $f:\Omega\to\mathbb{R}$ with $|f(x)|\le 1$ on $\Omega$ and $|f(x)-f(y)|\le |x-y|$ for all $x,y\in\Omega$. Define the LINEAR sampling numbers $\rho_n^{\ell}(\mathcal{L})_{L_2}:=\inf_{\Lambda\subset\Omega,\,\#\Lambda=n}\ \inf_{A:\mathbb{R}^n\to L_2(\Omega)\ \text{linear}}\ \sup_{f\in\mathcal{L}}\|f-A((f(x))_{x\in\Lambda})\|_{L_2(\Omega)}$, where the sample sites are arbitrary (not restricted to tensor product grids). Determine the exact asymptotic order of $\rho_n^{\ell}(\mathcal{L})_{L_2}$ as $n\to\infty$, with equivalence constants depending only on $d$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
n^{-3/(2d)}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\rho_n^{\ell}(\mathcal L)_{L_2}\asymp n^{-\gamma_d},\qquad 
\gamma_d=\min\!\left\{\frac32,\frac2d\right\}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer agrees with the reference only for d=1. For d≥2, it gives n^{-2/d}, whereas the authoritative reference is n^{-3/(2d)}. These are different asymptotic orders.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

\[
\boxed{\displaystyle 
\rho_n^{\ell}(\mathcal L)_{L_2}\asymp 
\begin{cases}
n^{-3/2},& d=1,\\[2mm]
n^{-2/d},& d\ge 2.
\end{cases}}
\]

Equivalently,
\[
\boxed{\rho_n^{\ell}(\mathcal L)_{L_2}\asymp n^{-\gamma_d},\qquad 
\gamma_d=\min\!\left\{\frac32,\frac2d\right\}.}
\]

Sketch of the reasons:

- For \(d=1\), the sharp rate is \(n^{-3/2}\).  
  Upper bound: piecewise-linear interpolation on a uniform grid. If \(\Delta_i\) is the variation of the derivative on the \(i\)-th grid interval, then the squared interpolation error is \(O(h^3\sum_i\Delta_i^2)\), and \(\sum_i\Delta_i\le 2\), giving \(O(h^{3/2})=O(n^{-3/2})\).  
  Lower bound: for arbitrary \(n\) sites there is a gap of length \(\Delta\gtrsim n^{-1}\) in \([0,1]\). The two convex \(1\)-Lipschitz functions
  \[
  f(x)=\max\{a-x,\ x-b\},\qquad g(x)=\max\{0,\ a-x,\ x-b\}
  \]
  agree at all sample points outside \((a,b)\), while
  \[
  \|f-g\|_{L_2(a,b)}\asymp \Delta^{3/2}.
  \]

- For \(d\ge2\), the dominating lower bound is already from smooth convex functions. Take a small strongly convex center \(F_0(x)=\varepsilon|x|^2\) and, on \(m\asymp n disjoint cubes of side \(h=m^{-1/d}\), compactly supported bumps \(\psi_Q\) with \(\|D^2\psi_Q\|_\infty\lesssim\varepsilon\). Then \(F_0+\sum_{Q}\pm\psi_Q\in\mathcal L\). For any rank-\(n\) linear operator, the usual sign-cube argument gives error at least
  \[
  c_\varepsilon h^2\asymp n^{-2/d}.
  \]
  The matching upper bound for \(d\ge2\) requires non-tensor optimized point sets; tensor grids only give the weaker \(n^{-3/(2d)}\) rate and are not optimal.

Thus the exact order changes at \(d=2\): the one-dimensional kink obstruction dominates only for \(d=1\), while for \(d\ge2\) the \(C^2\)-type obstruction \(n^{-2/d}\) is sharp.

</details>

---

<a id="problem-170"></a>
## Problem `170` (Error #35) — `math.NA` · `tuple`

- **来源论文**：[Convergent Methods for Koopman Operators on Reproducing Kernel Hilbert Spaces](https://arxiv.org/abs/2506.15782) (`2506.15782v1` · 分类 `math.NA, cs.LG, cs.NA, math.DS, math.SP, stat.ML` · 批次 `qa_v9x`)
- **原文定位**：`Lemma \ref{iemspecinterval_lemma} (Section 4.4.1), used in Theorems \ref{notdelta2specapinterval_thm} and \ref{notdelta1specapeps_thm}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `35.5 min (2130s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `100,257` · [下载完整沙盒轨迹 (`traces/problem_0170.jsonl.gz`)](../../traces/problem_0170.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer $r\ge 1$ and $\alpha\in(0,1)$. Let $\{c_n\}_{n\ge0}\subset[1/2,1)$ be strictly increasing with $c_0=1/2$ and $c_n\to1$, put $c_{-n}=1-c_n$ and $I_n=[c_n,c_{n+1})$ for $n\in\mathbb Z$. Let $F:(0,1)\to(0,1)$ be a $C^\infty$, continuous, strictly increasing (hence bijective) interval exchange map, i.e. $F(c_n)=c_{n+1}$ and $F(I_n)=I_{n+1}$ for all $n\in\mathbb Z$, with $C^1$ inverse, and suppose there exist $1/2<x_0,x_1<1$ such that $F'(x)=\alpha$ for all $x>x_0$ and $F'(x)=1/\alpha$ for all $x<1-x_1$. Let $\mathcal K_F g=g\circ F$ be the Koopman operator on the Sobolev space $H^r((0,1))$ (with $\|f\|_{H^r}^2=\sum_{|\beta|\le r}\|D^\beta f\|_{L^2}^2$), which is bounded, and let $\mathcal K_F^*$ be its adjoint. Writing $\mathrm{Sp}_{\mathrm{ap}}$ for the approximate point spectrum and $\mathrm{Sp}$ for the spectrum, determine the exponents $a$ and $b$ (as functions of $r$ where relevant) for which the annuli $\{z\in\mathbb C:\alpha^{a}\le|z|\le\alpha^{-a}\}\subset\mathrm{Sp}_{\mathrm{ap}}(\mathcal K_F^*)$ and $\mathrm{Sp}(\mathcal K_F^*)\subset\{z\in\mathbb C:\alpha^{b}\le|z|\le\alpha^{-b}\}$ are guaranteed. Report the pair $(a,b)$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(1/2,\ r-1/2)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
(a,b)=\left(r-\frac12,\;r-\frac12\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed pair is \((r-\tfrac12,r-\tfrac12)\), whereas the reference is \((\tfrac12,r-\tfrac12)\). The first exponent differs for \(r>1\), so the answer does not match for general \(r\ge1\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(s=r-\tfrac12\). The endpoint assumptions integrate to
\[
F(x)=\frac{x}{\alpha}\quad\text{near }0,\qquad
F(x)=1-\alpha(1-x)\quad\text{near }1.
\]

For the \(n\)-th iterate, an orbit either stays in one affine tail or crosses the fixed finite central part once. Writing a crossing as
\[
F^n=A_{\mathrm R}^{\,b}\circ G\circ A_{\mathrm L}^{\,a},
\]
where \(A_{\mathrm L}(x)=x/\alpha\), \(A_{\mathrm R}(x)=1-\alpha(1-x)\), and \(G\) is fixed, gives
\[
\|K_F^n\|\le C\alpha^{-ns},\qquad
\|K_F^{-n}\|\le C\alpha^{-ns}.
\]
High-frequency test functions supported in the left tail for \(K_F^n\), and in the right tail for \(K_F^{-n}\), give the reverse spectral-radius bounds. Hence
\[
\rho(K_F)=\rho(K_F^{-1})=\alpha^{-s}.
\]
Since \(\operatorname{Sp}(K_F^*)=\overline{\operatorname{Sp}(K_F)}\),
\[
\operatorname{Sp}(K_F^*)\subset
\{z:\alpha^{s}\le |z|\le\alpha^{-s}\}.
\]

For the reverse inclusion, choose a normalized compactly supported semiclassical packet \(u_{0,N}\) in a central interval and set
\[
u_{n,N}=\frac{K_F^{-n}u_{0,N}}{\|K_F^{-n}u_{0,N}\|}.
\]
These have disjoint supports and satisfy
\[
K_Fu_{n+1,N}=w_{n,N}u_{n,N}.
\]
Taking packets whose frequency tends to infinity while their support shrinks and using that the tails are affine yields
\[
\sup_n\|K_F^*u_{n,N}-w_{n,N}u_{n+1,N}\|_{H^r}\longrightarrow0,
\]
while, for each fixed \(N\),
\[
w_{n,N}\longrightarrow\alpha^{-s}\ (n\to-\infty),\qquad
w_{n,N}\longrightarrow\alpha^{s}\ (n\to+\infty).
\]
Thus for every \(\alpha^s<|\lambda|<\alpha^{-s}\), the recurrence
\[
f_{n+1}=\frac{w_{n,N}}{\lambda}f_n\quad(n\ge0),\qquad
f_{n-1}=\frac{\lambda}{w_{n-1,N}}f_n\quad(n\le0)
\]
produces \(\ell^2\)-sequences and hence Weyl sequences for \(K_F^*\). Approximate point spectrum is closed, so the boundary circles are included as well. Therefore
\[
\{z:\alpha^s\le|z|\le\alpha^{-s}\}
\subseteq\operatorname{Sp}_{\mathrm{ap}}(K_F^*).
\]
Together with the spectral-radius containment, the spectrum is exactly this annulus, so the optimal exponents coincide.

\[
\boxed{(a,b)=\left(r-\frac12,\;r-\frac12\right)}
\]

</details>

---

<a id="problem-297"></a>
## Problem `297` (Error #68) — `math.NA` · `formula`

- **来源论文**：[Computing the Bogoliubov-de Gennes excitations of two-component Bose-Einstein condensates](https://arxiv.org/abs/2506.12688) (`2506.12688v1` · 分类 `math.NA, cs.NA` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 3.2 (\textbf{Error Estimates}, label thm:error-estimate)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `48.5 min (2910s)` · 轮数 `1` · Shell/Python/Sage 命令 `2` 次 · Output Tokens `128,942` · [下载完整沙盒轨迹 (`traces/problem_0297.jsonl.gz`)](../../traces/problem_0297.jsonl.gz)

### 完整题面 (Problem Statement)

**Setting and notation.** Let $d\in\{1,2,3\}$, $L>0$ and $\Omega=[-L,L]^d$, and regard every function on $\Omega$ as $2L$-periodic in each coordinate. Let $H_p^m(\Omega)\subset H^m(\Omega)$ be the $2L$-periodic Sobolev space, with
$|q|_m=\big(\sum_{|\bm\alpha|=m}\|\partial^{\bm\alpha}q\|^2\big)^{1/2}$, $\|q\|_m=\big(\sum_{|\bm\alpha|\le m}\|\partial^{\bm\alpha}q\|^2\big)^{1/2}$, where $\|\cdot\|$ is the $L^2(\Omega)$ norm with respect to Lebesgue measure (no normalization by $|\Omega|$). For $\bm q=(q_1,q_2)^\top$ put $\|\bm q\|=\big(\sum_{j=1,2}\|q_j\|^2\big)^{1/2}$ and likewise for $|\cdot|_m,\|\cdot\|_m$. Write $A\lesssim B$ for $A\le CB$ with a constant $C>0$ **independent of $N$** (it may depend on $d,m,L$, the fixed parameters below, and on the fixed eigenvalue and its spectral gap, but not on $N$).

**Parameters and stationary state.** Fix real constants $\beta_{11},\beta_{22}$, $\beta_{12}=\beta_{21}$, $\delta$, and a Rabi coupling $\kappa\neq0$, and a real-valued potential $V$ which is $C^\infty$ on $\overline\Omega$ and $2L$-periodic (e.g. a harmonic trap). Let $\Phi_g=(\phi_1,\phi_2)^\top$ be a *ground state*, i.e. a minimizer of
$$\mathcal E(\Phi)=\int_\Omega\Big[\sum_{j}\big(\tfrac12|\nabla\phi_j|^2+V|\phi_j|^2\big)+\sum_{j,l}\tfrac{\beta_{jl}}{2}|\phi_j|^2|\phi_l|^2+\tfrac{\delta}{2}\big(|\phi_1|^2-|\phi_2|^2\big)+\kappa\,\mathfrak{Re}(\phi_1\overline{\phi_2})\Big]\,\mathrm d\bm x$$
under $\|\Phi\|^2=1$, with chemical potential $\mu$, so that
$$\mu\phi_1=\big[-\tfrac12\Delta+V+\tfrac\delta2+\beta_{11}\phi_1^2+\beta_{12}\phi_2^2\big]\phi_1+\tfrac\kappa2\phi_2,\qquad
\mu\phi_2=\big[-\tfrac12\Delta+V-\tfrac\delta2+\beta_{21}\phi_1^2+\beta_{22}\phi_2^2\big]\phi_2+\tfrac\kappa2\phi_1 .$$
Assume the ground state is **real-valued**, that $\phi_1,\phi_2\in C^\infty(\overline\Omega)$ and that their supports are compactly contained in $\Omega$.

**Continuous BdG problem.** With
$$L_1=-\tfrac12\Delta+V+\tfrac\delta2+2\beta_{11}\phi_1^2+\beta_{12}\phi_2^2-\mu,\qquad
L_2=-\tfrac12\Delta+V-\tfrac\delta2+\beta_{21}\phi_1^2+2\beta_{22}\phi_2^2-\mu,$$
$$\mathcal A=\begin{bmatrix}L_1&\beta_{12}\phi_1\phi_2+\tfrac\kappa2\\[0.2em]\beta_{21}\phi_1\phi_2+\tfrac\kappa2&L_2\end{bmatrix},\qquad
\mathcal B=\begin{bmatrix}\beta_{11}\phi_1^2&\beta_{12}\phi_1\phi_2\\[0.2em]\beta_{21}\phi_1\phi_2&\beta_{22}\phi_2^2\end{bmatrix}$$
(both real, symmetric, with smooth coefficients; because $\Phi_g$ is real the remaining two blocks of the full BdG operator are $-\mathcal B$ and $-\mathcal A$), consider
$$\begin{bmatrix}\mathcal A&\mathcal B\\-\mathcal B&-\mathcal A\end{bmatrix}\begin{bmatrix}\bm u\\\bm v\end{bmatrix}=\omega\begin{bmatrix}\bm u\\\bm v\end{bmatrix},\qquad \bm u,\bm v\in (H_p^1(\Omega))^2,\qquad \int_\Omega\big(|\bm u|^2-|\bm v|^2\big)\,\mathrm d\bm x=1,$$
the normalization forcing $\omega\in\mathbb R$; only $\omega\neq0$ is considered.

**Equivalent symmetric variational form.** Set $\bm f=\tfrac12(\bm u+\bm v)$, $\bm g=\tfrac12(\bm u-\bm v)$, $\mathcal H_\pm=\mathcal A\pm\mathcal B$, $\mathbb V=(H_p^1(\Omega))^2\times(H_p^1(\Omega))^2$ with $\|\bm\Phi\|_1^2=\|\bm f\|_1^2+\|\bm g\|_1^2$ and $\|\bm\Phi\|^2=\|\bm f\|^2+\|\bm g\|^2$ for $\bm\Phi=(\bm f;\bm g)$. The problem above is equivalent to: find $\omega\neq0$ and $\bm\Phi\in\mathbb V$ with
$$a(\bm\Phi,\bm\Psi)=\omega\,b(\bm\Phi,\bm\Psi)\quad\forall\,\bm\Psi=(\bm\xi;\bm\eta)\in\mathbb V,\qquad b(\bm\Phi,\bm\Phi)=\tfrac12,$$
$$a(\bm\Phi,\bm\Psi)=\langle\mathcal H_+\bm f,\bm\xi\rangle+\langle\mathcal H_-\bm g,\bm\eta\rangle,\qquad b(\bm\Phi,\bm\Psi)=\langle\bm g,\bm\xi\rangle+\langle\bm f,\bm\eta\rangle,$$
where $\langle\cdot,\cdot\rangle$ is the (componentwise summed) $L^2(\Omega)$ inner product; both $a$ and $b$ are symmetric. Assume $\ker\mathcal H_+=\{0\}$, $\ker\mathcal H_-=\mathrm{span}\{\Phi_g\}$, and that there is $c_0>0$ with $a(\bm\Phi,\bm\Phi)\ge c_0\|\bm\Phi\|_1^2$ for all $\bm\Phi$ in $\mathbb U:=(\ker\mathcal H_+)^\perp\times(\ker\mathcal H_-)^\perp\subset\mathbb V$ ($L^2$-orthogonal complements); solving in $\mathbb U$ is equivalent to computing the nonzero eigenvalues and their eigenfunctions. Fix a nonzero eigenvalue $\omega$ of this problem in $\mathbb U$ that is **isolated and simple** (positive distance to the rest of the spectrum), with eigenfunction $\bm\Phi=(\bm f;\bm g)$, i.e. $(\bm u,\bm v)$.

**Fourier pseudo-spectral discretization.** Let $N$ be even, $h=2L/N$, grid $\mathcal T_N=\{\bm x_{\bm n}=-L\bm 1+h\bm n:\ \bm n\in\{0,\dots,N-1\}^d\}$, plane waves $W_{\bm k}(\bm x)=e^{\mathrm i\bm\mu_{\bm k}\cdot(\bm x+L\bm 1)}$ with $\bm\mu_{\bm k}=\tfrac{\pi}{L}\bm k$, $\bm k\in\{-N/2,\dots,N/2-1\}^d$, and $X_N=\mathrm{span}\{W_{\bm k}\}$. For grid data $\mathbf F$ the trigonometric interpolant is $\mathcal I_NF=\sum_{\bm k}\widehat{\mathbf F}_{\bm k}W_{\bm k}$ with $\widehat{\mathbf F}_{\bm k}=N^{-d}\sum_{\bm n}F(\bm x_{\bm n})\overline{W_{\bm k}(\bm x_{\bm n})}$; the Laplacian is replaced by the Fourier symbol, $(\Delta\mathcal I_NF)=\sum_{\bm k}-|\bm\mu_{\bm k}|^2\widehat{\mathbf F}_{\bm k}W_{\bm k}$, i.e. the matrix $[\![\Delta]\!]$ acts on **all** modes of the index range, the Nyquist modes ($k_j=-N/2$) being kept with symbol $-|\bm\mu_{\bm k}|^2$ (no truncation or symmetrization), and pointwise multiplication by $F$ is replaced by $[\![F]\!]=\mathrm{diag}(\mathbf F)$. Put
$$[\![L_1]\!]=-\tfrac12[\![\Delta]\!]+[\![V]\!]+\tfrac\delta2+2\beta_{11}[\![\phi_1^2]\!]+\beta_{12}[\![\phi_2^2]\!]-\mu,\quad
[\![L_2]\!]=-\tfrac12[\![\Delta]\!]+[\![V]\!]-\tfrac\delta2+\beta_{21}[\![\phi_1^2]\!]+2\beta_{22}[\![\phi_2^2]\!]-\mu,$$
$$\mathbf A=\begin{bmatrix}[\![L_1]\!]&\beta_{12}[\![\phi_1\phi_2]\!]+\tfrac\kappa2\\[0.2em]\beta_{21}[\![\phi_1\phi_2]\!]+\tfrac\kappa2&[\![L_2]\!]\end{bmatrix},\qquad
\mathbf B=\begin{bmatrix}\beta_{11}[\![\phi_1^2]\!]&\beta_{12}[\![\phi_1\phi_2]\!]\\[0.2em]\beta_{21}[\![\phi_1\phi_2]\!]&\beta_{22}[\![\phi_2^2]\!]\end{bmatrix},$$
which are real symmetric. The discrete problem is
$$\begin{bmatrix}\mathbf A&\mathbf B\\-\mathbf B&-\mathbf A\end{bmatrix}\begin{bmatrix}\bm u_N\\\bm v_N\end{bmatrix}=\omega_N\begin{bmatrix}\bm u_N\\\bm v_N\end{bmatrix},\qquad h^d\big(\|\bm u_N\|_{l^2}^2-\|\bm v_N\|_{l^2}^2\big)=1,$$
where grid vectors are **identified with their trigonometric interpolants** in $X_N$ (so $\bm u_N,\bm v_N$ are functions on $\Omega$ and the $L^2(\Omega)$ norms below are meaningful). Equivalently, with $\mathbb V_N=X_N^2\times X_N^2$, the discrete inner product $\langle \bm f,\bm\xi\rangle_N=h^d\sum_{j}\sum_{\bm n}f_j(\bm x_{\bm n})\overline{\xi_j(\bm x_{\bm n})}$ and $a_N,b_N$ defined exactly as $a,b$ but with $\langle\cdot,\cdot\rangle$ replaced by $\langle\cdot,\cdot\rangle_N$, the discrete problem reads $a_N(\bm\Phi_N,\bm\Psi_N)=\omega_N b_N(\bm\Phi_N,\bm\Psi_N)$ for all $\bm\Psi_N\in\mathbb V_N$, with $b_N(\bm\Phi_N,\bm\Phi_N)=\tfrac12$; this conforming discrete variational problem and the matrix problem are equivalent. For $N$ large enough there is exactly one discrete eigenvalue $\omega_N$ in the fixed isolating neighbourhood of $\omega$; take $\{\omega_N;\bm u_N,\bm v_N\}$ to be that discrete eigenpair, normalized as above and with its sign fixed by $b(\bm\Phi,\bm\Phi_N)>0$.

**Regularity hypothesis.** Suppose the exact eigenfunctions satisfy $\bm u,\bm v\in(H_p^m(\Omega))^2$ with $m\ge1$ and $m>d/2+2$ (so that the periodic Sobolev embeddings and the pointwise-product/interpolation estimates used are valid), and that $\mathrm{supp}\{\bm u\},\mathrm{supp}\{\bm v\}$ are compactly contained in $\Omega$.

**Question.** Under these hypotheses the errors obey
$$\|\bm u-\bm u_N\|+\|\bm v-\bm v_N\|\lesssim N^{-a},\qquad |\omega-\omega_N|\lesssim N^{-b}.$$
Determine the sharp exponents $a$ and $b$ furnished by this Fourier pseudo-spectral approximation, expressed in terms of $m$ and the space dimension $d$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
a=m-\sigma,\quad b=2(m-\sigma),\quad \sigma=\max\{1,d/2\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\,a=m,\qquad b=2m\,
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(a=m,\ b=2m\), while the reference requires \(a=m-\sigma,\ b=2(m-\sigma)\), where \(\sigma=\max\{1,d/2\}\). Since \(\sigma>0\) for every allowed dimension, the exponents do not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(P_N\) be the \(L^2\)-orthogonal Fourier projection onto \(X_N\), rather than the nodal interpolant \(\mathcal I_N\). Since \(b_N=b\) on \(\mathbb V_N\), using \(P_N\) makes the kinetic and constant-coefficient terms exactly consistent.

For every smooth coefficient \(C\) in \(\mathcal H_\pm\) and \(0\le s\le m\), splitting the collocation error into non-aliased and aliased frequency interactions gives
\[
\bigl|a_N(P_N\Phi,\Psi)-a(\Phi,\Psi)\bigr|
 \lesssim N^{-m-s}\|\Phi\|_m\|\Psi\|_s,
 \qquad \Psi\in\mathbb V_N\cap H^s.
\]
The omitted Nyquist frequencies and the aliasing pairs both involve frequencies of size \(N\); no power of \(N^d\) appears because the estimate is bilinear in \(\ell^2\) sequences. The harmless projection onto the complement of the kernels changes \(P_N\Phi\) by \(O(N^{-2m})\).

Consequently, the isolated-eigenvalue stability estimate gives
\[
\|P_N\Phi-\Phi_N\|_1\lesssim N^{-(m+1)},\qquad
\|P_N\Phi-\Phi_N\|\lesssim N^{-(m+2)}.
\]
Together with \(\|\Phi-P_N\Phi\|\lesssim N^{-m}\), this yields the sharp \(L^2\) rate \(N^{-m}\).

For the eigenvalue, symmetry of the two forms and \(b(P_N\Phi,\Phi_N)=b(\Phi,\Phi_N)\) imply
\[
(\omega_N-\omega)b(\Phi,\Phi_N)
 =
a_N(P_N\Phi,\Phi_N)-a(\Phi,\Phi_N).
\]
The right-hand side is \(O(N^{-2m})\): evaluating it at \(P_N\Phi\) costs two powers \(N^{-m}\), while its action on \(P_N\Phi-\Phi_N\) is \(O(N^{-2m-2})\). Hence
\[
|\omega_N-\omega|\lesssim N^{-2m}.
\]
Thus the Fourier projection gives a two-order eigenvalue superconvergence compared with the generic \(H^1\)-squared estimate \(N^{-2m+2}\).

\[
\boxed{\,a=m,\qquad b=2m\,}
\]

</details>

---

<a id="problem-382"></a>
## Problem `382` (Error #92) — `math.NA` · `formula`

- **来源论文**：[Unconstrained Scheme for Geometrically Constrained Gradient Flows](https://arxiv.org/abs/2607.08577) (`2607.08577v1` · 分类 `math.NA, cs.NA` · 批次 `qa_v9x`)
- **原文定位**：`Corollary 3.3 (cor:conditional-stability-h1-flow), condition (eq:h1-cfl)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `43.5 min (2610s)` · 轮数 `1` · Shell/Python/Sage 命令 `24` 次 · Output Tokens `118,805` · [下载完整沙盒轨迹 (`traces/problem_0382.jsonl.gz`)](../../traces/problem_0382.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer spatial dimension $\ell\ge 2$ and a target dimension $d\ge 1$. Let $\Omega\subset\mathbb{R}^\ell$ be a bounded polyhedral Lipschitz domain and let $\Gamma_{\mathrm D}\subset\partial\Omega$ be a relatively closed, nonempty subset of positive $(\ell-1)$-dimensional surface measure which is a union of faces of $\partial\Omega$. Let $g:\Gamma_{\mathrm D}\to\mathbb{R}^d$ be time-independent, be the trace of a function in $W^{1,p}(\Omega;\mathbb{R}^d)$ with $p>\ell$ (so that $g$ has a continuous representative on $\overline\Omega$), and satisfy $|g|=1$ on $\Gamma_{\mathrm D}$.

Let $\{\mathcal{T}_h\}_{h>0}$ be a family of conforming simplicial meshes that fit $\Omega$ exactly (i.e. $\bigcup_{T\in\mathcal{T}_h}T=\overline\Omega$ and elements meet face-to-face), with $h=\max_{T\in\mathcal{T}_h}\operatorname{diam}(T)$, $h_{\min}=\min_{T\in\mathcal{T}_h}\operatorname{diam}(T)$, and assume the family is shape-regular and quasiuniform: there are constants $\sigma_1,\sigma_2>0$ independent of $h$ with $\operatorname{diam}(T)/\operatorname{inradius}(T)\le\sigma_1$ for all $T$ and $h\le\sigma_2 h_{\min}$. Only meshes with $0<h\le 1/2$ are considered (so $|\log h|\ge\log 2>0$). Let $\mathcal{N}_h$ be the set of vertices of $\mathcal{T}_h$,
$$\mathcal{S}^1(\mathcal{T}_h;\mathbb{R}^d)=\{w_h\in C(\overline\Omega;\mathbb{R}^d):w_h|_T\text{ affine for all }T\in\mathcal{T}_h\},$$
let $\mathcal{S}^1_{\mathrm D}=\mathcal{S}^1_{\mathrm D}(\mathcal{T}_h;\mathbb{R}^d)$ be the subspace of functions vanishing at all nodes of $\mathcal{N}_h\cap\Gamma_{\mathrm D}$, and let $\mathcal{I}_h$ be the Lagrange nodal interpolant onto $\mathcal{S}^1(\mathcal{T}_h;\cdot)$ (interpolation of nodal values). Write $(\cdot,\cdot)$ and $\|\cdot\|$ for the $L^2(\Omega)$ inner product and norm (of vector- or matrix-valued functions), and $\|\cdot\|_{L^p}$ for $L^p(\Omega)$ norms.

Set
$$\mathcal{A}_{h,0}=\{w_h\in\mathcal{S}^1(\mathcal{T}_h;\mathbb{R}^d): w_h(z)=g(z)\ \text{for all }z\in\mathcal{N}_h\cap\Gamma_{\mathrm D},\ \|\mathcal{I}_h[|w_h|^2-1]\|_{L^1(\Omega)}=0\};$$
for simplicial $P_1$ elements the last condition is equivalent to $|w_h(z)|=1$ for all $z\in\mathcal{N}_h$.

For $u_h\in\mathcal{S}^1(\mathcal{T}_h;\mathbb{R}^d)$ with $|u_h(z)|\ge 1$ for all $z\in\mathcal{N}_h$, define the nodal normalization $\tilde u_h=\mathcal{I}_h[u_h/|u_h|]$ and the discrete tangent projection
$$P_{h,u_h}w_h=w_h-\mathcal{I}_h\big(\tilde u_h(\tilde u_h\cdot w_h)\big),\qquad w_h\in\mathcal{S}^1_{\mathrm D}.$$

Fix a penalty parameter $\gamma\ge 0$, a tolerance $0<\alpha<1$, an initial value $u_h^0\in\mathcal{A}_{h,0}$, and a constant step size $\tau_k=\tau\in(0,\infty)$. The gradient-flow metric is the full $H^1$ inner product
$$(v_h,w_h)_*=(v_h,w_h)+(\nabla v_h,\nabla w_h),\qquad \|v_h\|_*=\big(\|v_h\|^2+\|\nabla v_h\|^2\big)^{1/2}.$$
Each step $k\ge 0$ computes $v_h^{k+1}\in\mathcal{S}^1_{\mathrm D}$ from
$$(v_h^{k+1},w_h)_*+\gamma\big(\mathcal{I}_h(\tilde u_h^k\cdot v_h^{k+1}),\mathcal{I}_h(\tilde u_h^k\cdot w_h)\big)+\tau(\nabla v_h^{k+1},\nabla w_h)=-(\nabla u_h^k,\nabla P_{h,u_h^k}w_h)$$
for all $w_h\in\mathcal{S}^1_{\mathrm D}$, and then sets $u_h^{k+1}=u_h^k+\tau P_{h,u_h^k}v_h^{k+1}$. Since $(P_{h,u_h^k}v_h^{k+1})(z)\cdot u_h^k(z)=0$ at every node, one has $|u_h^{k+1}(z)|^2=|u_h^k(z)|^2+\tau^2|(P_{h,u_h^k}v_h^{k+1})(z)|^2\ge 1$, so $\tilde u_h^{k}$ and $P_{h,u_h^k}$ are defined for every $k\ge 0$, and $u_h^{k}=g$ at all nodes of $\Gamma_{\mathrm D}$ for every $k$.

By *energy stability* and *unit-length constraint control* we mean, respectively, that for all $k\ge 0$
$$\tfrac12\|\nabla u_h^{k+1}\|^2+\tau\alpha\big(\|v_h^{k+1}\|_*^2+\gamma\|\mathcal{I}_h(\tilde u_h^k\cdot v_h^{k+1})\|^2\big)\le\tfrac12\|\nabla u_h^k\|^2,$$
and that there is a constant $C'>0$ independent of $h,\tau,\alpha,\gamma,k$ with
$$\|\mathcal{I}_h[|u_h^{k+1}|^2-1]\|_{L^1(\Omega)}\le C'\alpha^{-1}\tau\|\nabla u_h^0\|^2\qquad\text{for all }k\ge0.$$
Both properties are known to hold as soon as the computable a posteriori criterion
$$\frac{\tau}{2}\|\nabla P_{h,u_h^k}v_h^{k+1}\|^2\le(1-\alpha)\Big(\|v_h^{k+1}\|_*^2+\gamma\|\mathcal{I}_h(\tilde u_h^k\cdot v_h^{k+1})\|^2\Big)$$
holds at every step $k\ge 0$.

Determine an a priori step-size threshold, i.e. a quantity depending only on $\alpha$, the initial Dirichlet energy $\|\nabla u_h^0\|^2$, $h$ and $\ell$ (and not on the computed iterates), such that every $\tau>0$ below it guarantees the above criterion at every step $k\ge0$, uniformly for all $\gamma\ge0$ and all admissible data $\Omega,\Gamma_{\mathrm D},g$, meshes and $u_h^0\in\mathcal{A}_{h,0}$. The threshold must be written as
$$\tau\le C\cdot(\text{factor in }\alpha)\cdot(\text{factor in }\|\nabla u_h^0\|^2)\cdot(\text{mesh factor}),$$
where $C>0$ may depend only on $\Omega,\Gamma_{\mathrm D},d,\ell,\sigma_1,\sigma_2$ and in particular is independent of $h,\tau,\alpha,\gamma,k$ and of $u_h^0$; the mesh factor must be given as an explicit expression in $h$ and $\ell$, stated separately for $\ell=2$ and for $\ell\ge3$.

To make the answer unique, the threshold must be the least restrictive one, i.e. optimal up to the multiplicative constant $C$ in each of its dependencies: it must remain sufficient (and finite) also when $\|\nabla u_h^0\|^2$ is arbitrarily small, and its dependence on $\alpha$ (as $\alpha\to1$), on $\|\nabla u_h^0\|^2$ (as $\|\nabla u_h^0\|^2\to\infty$) and on $h$ (as $h\to0$) must not be replaceable by a strictly weaker one, up to a constant of the above admissible type, while remaining sufficient in general. Give this optimal threshold.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\tau \le C(1-\alpha)\big(1+\|\nabla u^0_h\|^2\big)^{-1}\rho_{\mathrm{inv}}^{-2},\qquad \rho_{\mathrm{inv}}^{-2}=\begin{cases} h^{\ell-2}, & \ell\ge 3\\ |\log h|^{-1}, & \ell=2\end{cases}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\tau\le C(1-\alpha)\,
\begin{cases}
\dfrac{1}{(1+E_0)\,|\log h|}, & \ell=2,\\[1.2ex]
\dfrac{h^{2(\ell-2)/\ell}}{(1+E_0)^{2/\ell}}, & \ell\ge3,
\end{cases}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed threshold matches the reference for \(\ell=2\), but differs for every \(\ell\ge3\). The reference requires \((1+E_0)^{-1}h^{\ell-2}\), while the model gives \((1+E_0)^{-2/\ell}h^{2(\ell-2)/\ell}\). These dependencies are not equivalent up to an admissible constant.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let  
\[
E_0:=\|\nabla u_h^0\|^2 .
\]
The optimal separated-factor threshold is
\[
\boxed{
\tau\le C(1-\alpha)\,
\begin{cases}
\dfrac{1}{(1+E_0)\,|\log h|}, & \ell=2,\\[1.2ex]
\dfrac{h^{2(\ell-2)/\ell}}{(1+E_0)^{2/\ell}}, & \ell\ge3,
\end{cases}}
\]
where \(C>0\) depends only on \(\Omega,\Gamma_{\mathrm D},d,\ell,\sigma_1,\sigma_2\), but not on \(h,\tau,\alpha,\gamma,k,u_h^0\).

**Why this is sufficient.** Put \(q=\tilde u_h^k\) and \(Q_z=I-q(z)q(z)^T\). Since \(|u_h^k(z)|\ge1\),
\[
|q_i-q_j|\le 2|u_i-u_j|,\qquad |q_i-q_j|\le 2.
\]
Hence
\[
\|\nabla q\|^2\le C\|\nabla u_h^k\|^2 .
\]
Assuming the criterion has held at the previous steps, energy stability gives \(\|\nabla u_h^k\|^2\le E_0\).

For \(w\in\mathcal S^1_{\mathrm D}\), set \(b_i=Q_iw_i\). Shape regularity gives
\[
\|\nabla P_{h,u_h^k}w\|^2
\le C\|\nabla w\|^2
 +C\sum_{z\in\mathcal N_h}A_z|w(z)|^2,
\]
where, for quasiuniform simplices,
\[
0\le A_z\le C h^{\ell-2},\qquad 
\sum_zA_z\le C\|\nabla q\|^2\le C E_0 .
\]

For \(\ell=2\), the discrete Moser inequality gives
\[
\|w\|_{L^\infty}^2\le C|\log h|\,\|w\|_*^2,
\]
so
\[
\sum_zA_z|w(z)|^2\le C E_0|\log h|\,\|w\|_*^2.
\]

For \(\ell\ge3\), if \(S\subset\mathcal N_h\) has \(N\) vertices, then Hölder, the nodal \(L^{2^*}\)-bound, and Sobolev embedding yield
\[
\sum_{z\in S}|w(z)|^2\le C N^{2/\ell}h^{2-\ell}\|w\|_*^2,
\qquad 2^*=\frac{2\ell}{\ell-2}.
\]
Layer-cake and \(A_z\le Ch^{\ell-2}\) therefore give
\[
\sum_zA_z|w(z)|^2
\le C E_0^{2/\ell}h^{-2(\ell-2)/\ell}\|w\|_*^2 .
\]

Thus, uniformly in \(\gamma\ge0\),
\[
\|\nabla P_{h,u_h^k}v_h^{k+1}\|^2
\le C\,\Lambda_\ell(E_0,h)\,
\Big(\|v_h^{k+1}\|_*^2
+\gamma\|\mathcal I_h(\tilde u_h^k\!\cdot v_h^{k+1})\|^2\Big),
\]
with
\[
\Lambda_2=(1+E_0)|\log h|,\qquad
\Lambda_\ell=(1+E_0)^{2/\ell}h^{-2(\ell-2)/\ell}\quad(\ell\ge3),
\]
after replacing \(1+E_0^{2/\ell}h^{-2(\ell-2)/\ell}\) by its comparable separated-factor majorant. Choosing \(\tau\le 2(1-\alpha)/(C\Lambda_\ell)\) gives the a posteriori criterion at step \(k\). Induction using the energy stability inequality proves it for every \(k\ge0\).

**Sharpness.** The powers are forced already by unit-valued checkerboard data on a small interior patch, with \(g\equiv e_1\). For \(\ell\ge3\), a patch of diameter \(R\simeq(E_0h^2)^{1/\ell}\) gives the sharp weighted capacity factor
\[
E_0/R^{\ell-2}\simeq E_0^{2/\ell}h^{-2(\ell-2)/\ell}.
\]
For \(\ell=2\), the same construction combined with the discrete logarithmic capacitary function gives \(E_0|\log h|\). The \(1+E_0\) form is the largest bounded-at-small-energy factor with the required large-energy behaviour. Finally, fixing any noncritical \(u_h^0\) shows necessity of the factor \(1-\alpha\) as \(\alpha\uparrow1\).

</details>

---

<a id="problem-465"></a>
## Problem `465` (Error #112) — `math.NA` · `formula`

- **来源论文**：[Approximating partial differential equations without boundary conditions](https://arxiv.org/abs/2406.03634) (`2406.03634v1` · 分类 `math.NA, cs.NA` · 批次 `qa_v9x`)
- **原文定位**：`Theorem \ref{t:main} (t:main), with $\widetilde\gamma$ defined in (eqn:def_gamma_tilde)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `21.9 min (1316s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `76,574` · [下载完整沙盒轨迹 (`traces/problem_0465.jsonl.gz`)](../../traces/problem_0465.jsonl.gz)

### 完整题面 (Problem Statement)

**Setting.** Let $\Omega\subset\mathbb{R}^d$ ($d=2,3$) be a bounded polygonal ($d=2$) / polyhedral ($d=3$) Lipschitz domain, $\Gamma=\partial\Omega$. On $\Gamma$, $\nabla_\Gamma$ is the tangential gradient, $L^2(\Gamma)$ is taken with respect to surface measure, $H^1(\Gamma)=\{v\in L^2(\Gamma):\nabla_\Gamma v\in L^2(\Gamma)^d\}$ with inner product $\int_\Gamma vw+\int_\Gamma\nabla_\Gamma v\cdot\nabla_\Gamma w$, $H^{-1}(\Gamma)$ is its dual with pairing $\langle\cdot,\cdot\rangle$, and $H^t(\Gamma)$ denotes the usual (intrinsic, face-wise) Sobolev spaces. Let $\mathcal{L}=I-\Delta_\Gamma:H^1(\Gamma)\to H^{-1}(\Gamma)$ be defined by $\langle\mathcal{L}v,w\rangle=\int_\Gamma vw+\int_\Gamma\nabla_\Gamma v\cdot\nabla_\Gamma w$, with solution operator $\mathcal{T}=\mathcal{L}^{-1}$, i.e. $w=\mathcal{T}g\in H^1(\Gamma)$ satisfies $\int_\Gamma wv+\int_\Gamma\nabla_\Gamma w\cdot\nabla_\Gamma v=\langle g,v\rangle$ for all $v\in H^1(\Gamma)$. Let $\{(\tau_j,e_j)\}_{j\ge1}$ be the eigenpairs of $\mathcal{L}$ with $1=\tau_1<\tau_2\le\tau_3\le\cdots$ and $\{e_j\}$ orthonormal in $L^2(\Gamma)$; set $\|g\|_{\dot H^p(\Gamma)}^2=\sum_j\tau_j^p g_j^2$ ($g_j=\langle g,e_j\rangle_{L^2(\Gamma)}$), define $\dot H^{-p}(\Gamma)$ by duality (the pairing being the extension of the $L^2(\Gamma)$ product), and $\mathcal{L}^\beta v=\sum_j\tau_j^\beta v_j e_j$.

*Assumption A1:* there is $\alpha_\Gamma>0$ such that $\mathcal{T}$ is an isomorphism from $H^{-1+q}(\Gamma)$ to $H^{1+q}(\Gamma)$ for every $q\in[0,\alpha_\Gamma]$. Consequently (usable below) $\dot H^q(\Gamma)\cong H^q(\Gamma)$ with equivalent norms for $q\in[-1-\alpha_\Gamma,1+\alpha_\Gamma]$, and $\mathcal{L}^\beta:H^q(\Gamma)\to H^{q-2\beta}(\Gamma)$ is an isomorphism for $\beta\in(0,1)$ and $q\in[-1-\alpha_\Gamma+2\beta,\,1+\alpha_\Gamma]$.

Let $E:H^{1/2}(\Gamma)\to H^1(\Omega)$ be the harmonic extension: $w=Eg$ satisfies $w|_\Gamma=g$ and $\int_\Omega\nabla w\cdot\nabla v=0$ for all $v\in H^1_0(\Omega)$; $\|Eg\|_{H^1(\Omega)}\le C_E\|g\|_{H^{1/2}(\Gamma)}$. *Assumption A2:* there are $\alpha_\Omega>0$ and $C$ with $\|Ev\|_{H^{1+q}(\Omega)}\le C\|v\|_{H^{1/2+q}(\Gamma)}$ for all $q\in[0,\alpha_\Omega]$.

Fix $1/2<s<1$ and $\lambda\in H^1(\Omega)^*$; put $\mu=\lambda\circ E\in H^{-1/2}(\Gamma)$ (so $\|\mu\|_{H^{-1/2}(\Gamma)}\le C_E\|\lambda\|_{H^1(\Omega)^*}$), $\dot\psi=\mathcal{L}^{-s}\mu$ (equivalently $\langle\mathcal{L}^s\dot\psi,\eta\rangle=\mu(\eta)$ for all $\eta\in H^s(\Gamma)$) and $\dot\phi=E\dot\psi$.

**Discretization.** Let $\{\mathcal{T}_h\}_{0<h\le1}$ be quasi-uniform, shape-regular partitions of $\overline\Omega$ into simplices (resp. quadrilaterals/hexahedra), $\mathbb{V}_h\subset H^1(\Omega)$ the continuous piecewise-linear (resp. multilinear) Lagrange space, $\mathbb{W}_h=\mathbb{V}_h\cap H^1_0(\Omega)$, $\mathbb{V}_{b,h}$ the span of the boundary nodal basis functions, and $\mathbb{T}_h:=\mathbb{V}_h|_\Gamma$ the trace space (the piecewise-linear space on the boundary mesh induced by $\mathcal{T}_h$, so the two meshes are compatible); $\mathbb{T}_h\subset H^t(\Gamma)$ for every $t<3/2$. Define $E_h:\mathbb{T}_h\to\mathbb{V}_h$ by $w_h=E_hg_h$ with $w_h|_\Gamma=g_h$ and $\int_\Omega\nabla w_h\cdot\nabla v_h=0$ for all $v_h\in\mathbb{W}_h$; assume $\|E_hg_h\|_{H^1(\Omega)}\le D_E\|g_h\|_{H^{1/2}(\Gamma)}$ with $D_E$ independent of $h$. Set $\mu_h(v_h):=\lambda(E_hv_h)$ for $v_h\in\mathbb{T}_h$, and let $\mathcal{L}_h:\mathbb{T}_h\to\mathbb{T}_h$ satisfy $\int_\Gamma(\mathcal{L}_hw_h)v_h=\int_\Gamma w_hv_h+\int_\Gamma\nabla_\Gamma w_h\cdot\nabla_\Gamma v_h$ for all $v_h\in\mathbb{T}_h$.

For $k>0$ let $y_l=lk$, $\texttt{M}=\lceil\pi^2/((1-s)k^2)\rceil$, $\texttt{N}=\lceil\pi^2/((s-\tfrac12)k^2)\rceil$, and
$$\dot\psi_k=\mathcal{Q}_k^{-s}(\mathcal{L})\mu:=\frac{k\sin(\pi s)}{\pi}\sum_{l=-\texttt{M}}^{\texttt{N}}e^{(1-s)y_l}(e^{y_l}I+\mathcal{L})^{-1}\mu .$$
For $y\in\mathbb{R}$ let $w_h(y)\in\mathbb{T}_h$ solve $(e^y+1)\int_\Gamma w_h(y)v_h+\int_\Gamma\nabla_\Gamma w_h(y)\cdot\nabla_\Gamma v_h=\mu_h(v_h)$ for all $v_h\in\mathbb{T}_h$, and set
$$\dot\psi_{k,h}=\mathcal{Q}_k^{-s}(\mathcal{L}_h)\mu_h:=\frac{k\sin(\pi s)}{\pi}\sum_{l=-\texttt{M}}^{\texttt{N}}e^{(1-s)y_l}w_h(y_l),\qquad \dot\phi_{k,h}=E_h\dot\psi_{k,h}.$$

**Ingredients that may be used without proof.**
(T1) Scott–Zhang operator $\Pi_h:L^2(\Gamma)\to\mathbb{T}_h$: $\|\Pi_hv\|_{H^t(\Gamma)}\le C\|v\|_{H^t(\Gamma)}$ for $t\in[0,1]$; $\|\Pi_hv\|_{H^{t-\epsilon}(\Gamma)}\le C(\epsilon)\|v\|_{H^t(\Gamma)}$ for $t\in(1,3/2)$, $\epsilon>0$, with $C(\epsilon)\to\infty$ as $\epsilon\to0^+$; $\|(I-\Pi_h)v\|_{H^{t_1}(\Gamma)}\le Ch^{t_2}\|v\|_{H^{t_1+t_2}(\Gamma)}$ for $t_1\in[0,1]$, $t_2\in[0,2]$, $t_1+t_2\in[0,2]$.
(T2) $\|(E-E_h)g_h\|_{H^1(\Omega)}\le Ch^{\min\{\beta-1/2,\alpha_\Omega\}}\|g_h\|_{H^\beta(\Gamma)}$ for $g_h\in\mathbb{T}_h$, $\beta\in(1/2,3/2)$.
(T3) Scalar sinc estimate: with $g_\tau(y):=e^{(1-s)y}(e^y+\tau)^{-1}\tau^{1/2}$ and the strip half-width fixed to $d=\pi/2$, there is $C=C(s)$ such that for all $\tau\ge1$, all $k>0$ and all $\texttt{M},\texttt{N}\in\mathbb{N}$,
$$\Big|\int_{\mathbb{R}}g_\tau(y)\,dy-k\sum_{l=-\texttt{M}}^{\texttt{N}}g_\tau(lk)\Big|\le C\big(e^{-2\pi d/k}+e^{-(1-s)\texttt{M}k}+e^{-(s-1/2)\texttt{N}k}\big).$$
(T4) For $g\in H^{-r}(\Gamma)$ and $\beta<2s-r$ with $\beta,r\in[-1-\alpha_\Gamma,1+\alpha_\Gamma]$: $\|\mathcal{Q}_k^{-s}(\mathcal{L})g\|_{H^\beta(\Gamma)}\le C\max\{(1-s)^{-1},(2s-r-\beta)^{-1}\}\|g\|_{H^{-r}(\Gamma)}$; the same bound holds for $\mathcal{L}^{-s}$, and for $\mathcal{Q}_k^{-s}(\mathcal{L}_h)$, $\mathcal{L}_h^{-s}$ acting on discrete data.
(T5) Shifted-solve finite element estimate: let $g\in H^{-r}(\Gamma)$ with $r<1$, $\eta>0$, $w(\eta)=(\eta I+\mathcal{L})^{-1}g$, and $w_h(\eta)\in\mathbb{T}_h$ solve $(\eta+1)\int_\Gamma w_hv_h+\int_\Gamma\nabla_\Gamma w_h\cdot\nabla_\Gamma v_h=g(v_h)$ for all $v_h\in\mathbb{T}_h$; let $\pi_h$ be the $L^2(\Gamma)$-orthogonal projection onto $\mathbb{T}_h$. Then for all $\delta\in[r,r+1]$ with $\delta<1$ and $\tau,\beta\in[0,1]$ with $\tau+\beta\in[0,1]$,
$$\|\pi_hw(\eta)-w_h(\eta)\|_{H^\beta(\Gamma)}\le C\,\eta^{\frac{r-\delta-\tau}{2}}h^{\min\{\sigma_1,\sigma_2\}}\|g\|_{H^{-r}(\Gamma)},$$
$$\sigma_1=\min\{1-\delta,\alpha_\Gamma\}+1-\tau-\beta,\qquad \sigma_2=\min\{1-\delta,\alpha_\Gamma\}+\min\{1-\tau-\beta,\alpha_\Gamma\}.$$
(T6) Resolvent stability: $\|(\eta I+\mathcal{L})^{-1}g\|_{H^\beta(\Gamma)}\le C\eta^{\frac{\beta+r}{2}-1}\|g\|_{H^{-r}(\Gamma)}$ for $\eta>0$, $g\in H^{-r}(\Gamma)$, $\beta+r\in[0,2)$, together with its discrete counterpart for $(\eta I+\mathcal{L}_h)^{-1}$ acting on data in $\mathbb{T}_h$.

**Task.** From A1, A2 and (T1)–(T6) alone, determine the strongest bound for $\|\dot\phi-\dot\phi_{k,h}\|_{H^1(\Omega)}$ that these ingredients yield, i.e. the one with the largest possible power of $h$ (an arbitrarily small loss $\epsilon>0$ is permitted only where it is unavoidable, and it must be placed so as to keep the exponent as large as possible). Report:
1. the limiting exponent, as an explicit function of $s$ and $\alpha_\Gamma$, that governs the admissible range of $\epsilon$, and that range;
2. the algebraic term $C(\epsilon)h^{p}$ with $p$ given explicitly in terms of $s,\alpha_\Gamma,\alpha_\Omega,\epsilon$;
3. the quadrature term, with its explicit dependence on $k$ and the exact $\lambda$-dependent factor multiplying it.

Convention on constants: $C(\epsilon)$ is independent of $h$ and $k$ but may depend on $\epsilon,s,\Omega,\Gamma$, the mesh regularity constants and $\lambda$, and $C(\epsilon)\to\infty$ as $\epsilon\to0^+$; the constant multiplying the quadrature term is independent of $h,k,\epsilon$ and $\lambda$. Throughout $0<h\le1$ and $k>0$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
C(\epsilon)\,h^{\min\{\min(2s-1,\;\alpha_\Gamma+1/2,\;2\alpha_\Gamma)-\epsilon,\;\alpha_\Omega\}}\;+\;C\,e^{-\pi^2/k}\,\|\lambda\|_{H^1(\Omega)^*}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\|\dot\phi-\dot\phi_{k,h}\|_{H^1(\Omega)}
\le
C(\epsilon)\,h^{p(\epsilon)}
+
C_{\rm q}\,e^{-\pi^2/k}\,
\|\lambda\circ E\|_{\dot H^{-1/2}(\Gamma)},
\qquad
p(\epsilon)=\min\{\alpha_\Omega,\;2\alpha_\Gamma,\;2s-1-\epsilon\},
\quad
0<\epsilon<2s-1 .
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed bound does not match the reference. The reference subtracts ε from the entire boundary exponent min{2s−1, αΓ+1/2, 2αΓ}, whereas the model subtracts it only from 2s−1, yielding a different power when 2αΓ is the active cap. The quadrature factor also uses ‖λ∘E‖ in place of the specified ‖λ‖_{H¹(Ω)*}.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let  
\[
R:=2s-1\in(0,1),\qquad a:=\alpha_\Gamma,\qquad \omega:=\alpha_\Omega,\qquad \mu=\lambda\circ E .
\]

The key optimized spatial estimate comes from (T5) with target \(H^{1/2}\)-norm and \(r=1/2\). Writing
\[
u=1-\delta,\qquad v=\tfrac12-\tau ,
\]
one has
\[
\sigma=\min(u,a)+\min(v,a),\qquad 
e^{(1-s)y}\eta^{(r-\delta-\tau)/2}=e^{(u+v-R)y/2}.
\]
For \(y<0\), take \(u=v=1/2\), giving rate \(2\min(a,1/2)\). For \(y>0\), summability forces \(u+v<R\); take \(u+v=R-\epsilon\). Optimizing over \(u,v\) gives
\[
\sigma_+=\min\{R-\epsilon,\,2a\}.
\]
The negative side is never smaller. Thus the boundary-FEM limiting exponent is
\[
\gamma_\Gamma:=\min\{R,2\alpha_\Gamma\},
\]
and the sharp placement of the loss is \(R-\epsilon\), not \(\gamma_\Gamma-\epsilon\).

With \(\mathtt M,\mathtt N\) chosen as in the statement, (T3) gives the exact quadrature factor
\[
C\Big(e^{-\pi^2/k}+e^{-(1-s)\mathtt Mk}+e^{-(s-1/2)\mathtt Nk}\Big)
\|\lambda\circ E\|_{\dot H^{-1/2}(\Gamma)}
\le C e^{-\pi^2/k}\|\lambda\circ E\|_{\dot H^{-1/2}(\Gamma)} ,
\]
where the last \(C\) is independent of \(h,k,\epsilon,\lambda\).

Hence, in the usual arbitrarily-small-\(\epsilon\) form,
\[
\boxed{
\|\dot\phi-\dot\phi_{k,h}\|_{H^1(\Omega)}
\le
C(\epsilon)\,h^{p(\epsilon)}
+
C_{\rm q}\,e^{-\pi^2/k}\,
\|\lambda\circ E\|_{\dot H^{-1/2}(\Gamma)},
\qquad
p(\epsilon)=\min\{\alpha_\Omega,\;2\alpha_\Gamma,\;2s-1-\epsilon\},
\quad
0<\epsilon<2s-1 .
}
\]

More precisely, the loss is avoidable unless the spectral term is the active cap: if  
\[
\min\{\alpha_\Omega,2\alpha_\Gamma\}<2s-1,
\]
then the displayed exponent equals \(\min\{\alpha_\Omega,2\alpha_\Gamma,2s-1\}\) for all sufficiently small positive \(\epsilon\), so the endpoint is attained without sending \(\epsilon\to0\). An \(\epsilon\to0^+\) loss is forced exactly when
\[
2s-1\le \min\{\alpha_\Omega,2\alpha_\Gamma\},
\]
in which case the sharp algebraic power is \(p=2s-1-\epsilon\), \(0<\epsilon<2s-1\).

</details>

---

<a id="problem-503"></a>
## Problem `503` (Error #123) — `math.NA` · `tuple`

- **来源论文**：[Numerical Considerations in Weighted Model Counting](https://arxiv.org/abs/2508.06264) (`2508.06264v1` · 分类 `math.NA, cs.AI, cs.LO, cs.NA` · 批次 `qa_v9x`)
- **原文定位**：`Lemma 1 (label lemma:approx:pos) and Lemma 2 (label lemma:approx:product)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `18.0 min (1083s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `55,339` · [下载完整沙盒轨迹 (`traces/problem_0503.jsonl.gz`)](../../traces/problem_0503.jsonl.gz)

### 完整题面 (Problem Statement)

**Numerical setting.** All exact and all computed values are nonnegative. Floating-point numbers have a $p$-bit binary fraction ($p\ge 1$ an integer) and unit rounding error $\varepsilon=2^{-p}$. For an approximation $\hat v$ of an exact value $v$ put
$\delta[\hat v,v]=|\hat v-v|/|v|$ if $v\ne0$, $\delta[\hat v,v]=0$ if $v=\hat v=0$, and $\delta[\hat v,v]=1$ if $v=0\ne\hat v$.
Every rounding $\mathrm{Rnd}$ of an exact value satisfies $\delta[\mathrm{Rnd}(v),v]\le\varepsilon$; zero is represented exactly; rounding never makes a nonnegative value negative; no underflow or overflow occurs. Each exact input value $v$ is stored once as $\hat v$ with $\delta[\hat v,v]\le\varepsilon$ (one unit of rounding error); since $\varepsilon<1$, this forces $\hat v=0$ iff $v=0$.

**Error-propagation rules to be used.** Let $v,w\ge0$ with $\delta[\hat v,v]\le s\varepsilon$, $\delta[\hat w,w]\le t\varepsilon$ for integers $s,t\ge0$, and $\hat v=0$ iff $v=0$, $\hat w=0$ iff $w=0$. Then:
(R1) (rounded product) if $st\le 1/\varepsilon$, then $\delta[\mathrm{Rnd}(\hat v\cdot\hat w),\,v\cdot w]\le (s+t+2)\varepsilon$;
(R2) (rounded sum) if $s\varepsilon<1$ and $t\varepsilon<1$, then $\delta[\mathrm{Rnd}(\hat v+\hat w),\,v+w]\le (\max(s,t)+1)\varepsilon$;
(R3) (stored input) a stored input carries $1$ unit of rounding error.

**Formulas.** Boolean formulas over a variable set are in negation normal form: they are literals $x$ or $\overline{x}$, binary conjunctions $\phi_1\wedge\phi_2$, or binary disjunctions $\phi_1\vee\phi_2$. $\mathcal V(\psi)$ denotes the set of variables occurring in $\psi$; every subformula contains at least one variable. A formula may be represented as a directed acyclic graph with shared subformulas: each node's arithmetic operation is performed and rounded exactly once and its rounded result is reused; the error accounting is by structural induction on the formula, so sharing does not alter it. A conjunction $\phi_1\wedge\phi_2$ is *decomposable* if $\mathcal V(\phi_1)\cap\mathcal V(\phi_2)=\emptyset$. A formula is *decision-DNNF* if it is in negation normal form, every conjunction is decomposable, and every disjunction has the form $(x\wedge\phi_1)\vee(\overline{x}\wedge\phi_2)$ for a variable $x$ (the decision variable); decomposability of $x\wedge\phi_1$ and $\overline{x}\wedge\phi_2$ forces $x\notin\mathcal V(\phi_1)\cup\mathcal V(\phi_2)$.

**Exact and floating-point evaluation.** Each literal $\ell$ has an exact value $W(\ell)\ge0$; the exact arithmetic evaluation is $W(\phi_1\wedge\phi_2)=W(\phi_1)\cdot W(\phi_2)$ and $W(\phi_1\vee\phi_2)=W(\phi_1)+W(\phi_2)$, so a decision node has exact value $W(x)W(\phi_1)+W(\overline{x})W(\phi_2)$. The floating-point evaluation $\hat W$ replaces each $W(\ell)$ by its stored value $\hat W(\ell)$ with $\delta[\hat W(\ell),W(\ell)]\le\varepsilon$, and computes every internal product and sum from the already-rounded child values and then rounds it (one rounding per node, in addition to the input storage errors).

**(a)** Let $\phi$ be a decision-DNNF formula with $n=|\mathcal V(\phi)|\ge1$ and $n\le 1/(2\sqrt{\varepsilon})$, all literal values nonnegative. Call a pair of integers $(a,b)$ with $a>0$ *admissible for (a)* if the statement
"for every decision-DNNF subformula $\psi$ with $m=|\mathcal V(\psi)|\ge1$ and $m\le1/(2\sqrt\varepsilon)$, the floating-point evaluation satisfies $\delta[\hat W(\psi),W(\psi)]\le (am+b)\varepsilon$"
can be verified by structural induction using exactly (R1)–(R3), the same linear function of the subformula's own variable count being used at every node, namely:
• base case: $\psi$ a single literal ($m=1$), carrying $1$ unit by (R3);
• conjunction: the children have $m_1,m_2\ge1$ variables with $m_1+m_2=m$ (decomposability), and (R1) is applied to their bounds;
• decision node: each of $x\wedge\phi_1$, $\overline{x}\wedge\phi_2$ combines a literal ($1$ unit) with a subformula having at most $m-1$ variables, via (R1); the two results are combined via (R2);
and all side conditions of (R1),(R2) must be checked to hold for every permitted child size and every $m\le1/(2\sqrt\varepsilon)$.

**(b)** Let $P=\prod_{x\in X}s(x)$ with $|X|=n\ge1$, $n\le1/(2\sqrt\varepsilon)$, all $s(x)\ge0$ stored with $\delta\le\varepsilon$, computed by rounded floating-point multiplications under an arbitrary binary association. Call $(a,b)$, $a>0$ integers, *admissible for (b)* if "every such product of $m$ stored factors, $1\le m\le1/(2\sqrt\varepsilon)$, has $\delta[\hat P,P]\le(am+b)\varepsilon$" is verifiable by induction on $m$ using (R3) for a single factor and (R1) for a split into subproducts of $k$ and $m-k$ factors ($1\le k<m$), with the side condition of (R1) checked for all permitted splits.

Among the admissible pairs in each part, take the one giving the pointwise smallest bound for every $m\ge1$ (equivalently: the smallest coefficient $a$ of $m\varepsilon$, and then the smallest resulting bound). Report the two resulting error bounds $\delta[\hat W(\phi),W(\phi)]$ and $\delta[\hat P,P]$ as explicit linear functions $(an+b)\varepsilon$ of $n$ and $\varepsilon$, with the integer constants $a,b$ determined.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
((4n-2)\varepsilon,\ (3n-2)\varepsilon)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\delta[\hat W(\phi),W(\phi)]\le(4n-3)\varepsilon,\qquad \delta[\hat P,P]\le(3n-2)\varepsilon.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final bound for (a) is \((4n-3)\varepsilon\), which differs from the authoritative reference \((4n-2)\varepsilon\). Its bound for (b), \((3n-2)\varepsilon\), matches, but both requested bounds must match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(L(m)=am+b\).

For (a), the base case requires \(L(1)=a+b\ge1\). At a decision node, if a branch child has \(q\) variables, the prescribed two-step estimate is
\[
\text{branch}=L(q)+3,\qquad \text{disjunction}=\max_i(L(q_i)+3)+1=\max_i L(q_i)+4.
\]
Since a branch child with \(q=m-1\) is permitted, admissibility forces
\[
L(m-1)+4\le L(m),
\]
so \(a\ge4\). For \(a=4\), the base condition gives \(b\ge-3\), hence the pointwise-smallest possible choice is \(b=-3\).

This choice is admissible: with \(L(m)=4m-3\),
\[
L(r)L(s)=(4r-3)(4s-3)\le16rs\le4(r+s)^2\le4N^2=\frac1\varepsilon
\]
for conjunctions, where \(N=1/(2\sqrt\varepsilon)\). For a decision branch child of size \(q\), the branch bound is \(4q\); since \(q+1\le m\le N\),
\[
4q\varepsilon\le4(N-1)\varepsilon=\frac{N-1}{N^2}<1,
\]
so both R1 and R2 side conditions hold, and the final decision bound is at most \(L(m)\).

For (b), a split gives
\[
L(k)+L(m-k)+2=L(m)+b+2,
\]
so admissibility forces \(b\le-2\). Together with \(L(1)\ge1\), this gives \(a\ge3\). Thus the smallest possible \(a\) is \(3\), and then \(b=-2\). The side condition holds because
\[
L(k)L(m-k)=(3k-2)(3(m-k)-2)\le9k(m-k)\le\frac94m^2\le\frac{9}{16\varepsilon}<\frac1\varepsilon.
\]

Therefore the optimal admissible bounds are
\[
\boxed{\delta[\hat W(\phi),W(\phi)]\le(4n-3)\varepsilon,\qquad \delta[\hat P,P]\le(3n-2)\varepsilon.}
\]

</details>

---

<a id="problem-593"></a>
## Problem `593` (Error #153) — `math.NA` · `formula`

- **来源论文**：[Vanishing Clutter: Fast and Accurate Shape Imaging via Active Cloaking](https://arxiv.org/abs/2608.13839) (`2608.13839v1` · 分类 `math.NA, cs.NA` · 批次 `qa_v9x`)
- **原文定位**：`Theorem 4.7 (label thm6), Section 4.2 (with the setting fixed at the start of Section 4.2 and Lemma 4.5/lem2)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `7.1 min (426s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `19,919` · [下载完整沙盒轨迹 (`traces/problem_0593.jsonl.gz`)](../../traces/problem_0593.jsonl.gz)

### 完整题面 (Problem Statement)

Consider the two-dimensional quasi-static transmission problem for a sample and a coated probe. With permittivity distribution ε(x) = ε_1χ(D_1) + ε_2χ(D_2) + ε_3χ(D_3∖overline{D_2}) + ε_mχ(R^2∖overline{(D_1∪D_3)}), the total potential u satisfies ∇·(ε∇u)=0 in R^2∖(∂D_1∪∂D_2∪∂D_3), u|_+ = u|_- on each interface, ε_m ∂_ν u|_+ = ε_1 ∂_ν u|_- on ∂D_1, ε_3 ∂_ν u|_+ = ε_2 ∂_ν u|_- on ∂D_2, ε_m ∂_ν u|_+ = ε_3 ∂_ν u|_- on ∂D_3, and (u-u^i)(x)=O(|x|^{-1}) as |x|→∞, where u^i(x)=x·d with |d|=1. Here D_1,D_2,D_3 are bounded C^{1,η} domains (0<η<1) with D_2⊂D_3 and D_1∩D_3=∅. Assume the probe is a concentric core–shell: D_2=B_{r_2}={|x|<r_2}, D_3=B_{r_3}={|x|<r_3} centered at the origin with 0<r_2<r_3, and the permittivities are ε_2=ε_m=1, ε_3=-1+iδ with δ>0, and ε_1>0 real. Let D_1 be centered at z_0, and let u_{D_1} be the total field for the same incident field when only D_1 is present (probe removed), i.e. u_{D_1}=u^i+S_{D_1}(λ_1 I-K^*_{D_1})^{-1}[∂u^i/∂ν_1] with λ_1=(ε_1+ε_m)/(2(ε_1-ε_m)). The paper's cloaking theorem states that there is a critical radius r*, determined by r_2 and r_3 alone, such that if z_0 is sufficiently large with z_0>r* and D_1∩B_{r*}=∅, then the whole probe-induced part of the field satisfies sup_{|x|≥r*}|u(x)-u_{D_1}(x)|→0 as δ→0. Give r* explicitly in terms of r_2 and r_3.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
r^{*}=\frac{r_{3}^{3}}{r_{2}^{2}}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\,r_*=\sqrt{\frac{r_3^{\,3}}{r_2}}=r_3\sqrt{\frac{r_3}{r_2}}\,
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer \(\sqrt{r_3^3/r_2}\) is not mathematically equivalent to the reference answer \(r_3^3/r_2^2\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\rho=r_2/r_3\). For the \(n\)-th angular mode, the coated probe’s scattering coefficient satisfies
\[
|R_n(\delta)|\asymp \frac{\delta}{\delta^2+\rho^{2n}}.
\]
If \(u_{D_1}\) is analytic in \(B_R\) with \(R>r_*\), its coefficients decay like \(R^{-n}\). At \(|x|=r\), the critical terms therefore behave as
\[
\frac{\delta}{\delta^2+\rho^{2n}}
\left(\frac{r_3^2}{Rr}\right)^n .
\]
The resonant transition occurs when \(\rho^{2n}\sim\delta^2\); convergence requires
\[
\frac{r_3^2}{Rr}<\rho=\frac{r_2}{r_3}
\quad\Longleftrightarrow\quad
Rr>\frac{r_3^3}{r_2}.
\]
Taking the same sharp cutoff \(R=r=r_*\) gives
\[
\boxed{\,r_*=\sqrt{\frac{r_3^{\,3}}{r_2}}=r_3\sqrt{\frac{r_3}{r_2}}\, }.
\]

</details>

---

<a id="problem-676"></a>
## Problem `676` (Error #175) — `math.NA` · `asymptotic_order`

- **来源论文**：[Error estimates for an unregularized optimal control problem for the stationary Navier-Stokes equations](https://arxiv.org/abs/2605.01633) (`2605.01633v1` · 分类 `math.NA, cs.NA, math.OC` · 批次 `qa_v9x`)
- **原文定位**：`Theorem labeled thm:estimate_control ("convergence rate: control variable"), Section 4.4 (A priori error estimates)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `28.0 min (1681s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `80,910` · [下载完整沙盒轨迹 (`traces/problem_0676.jsonl.gz`)](../../traces/problem_0676.jsonl.gz)

### 完整题面 (Problem Statement)

Let $\Omega\subset\mathbb{R}^n$, $n\in\{2,3\}$, be an open bounded convex polygonal/polyhedral domain, $\nu>0$, and consider the unregularized control problem $\min_{\mathbf u\in\mathbf U_{ad}}J(\mathbf u)$, $J(\mathbf u)=\tfrac12\|\mathbf y_{\mathbf u}-\mathbf y_\Omega\|_{\mathbf L^2(\Omega)}^2$, subject to the stationary Navier–Stokes equations $-\nu\Delta\mathbf y+(\mathbf y\cdot\nabla)\mathbf y+\nabla p=\mathbf u$, $\operatorname{div}\mathbf y=0$, $\mathbf y|_{\partial\Omega}=0$, where $\mathbf U_{ad}=\{\mathbf v\in\mathbf L^2(\Omega):\mathbf a\le\mathbf v\le\mathbf b\text{ a.e.}\}$ with $\mathbf a_i<\mathbf b_i$. Let $\bar{\mathbf u}$ be a local nonsingular solution (the linearized Navier–Stokes operator at the associated state is an isomorphism, so the control-to-state map is $C^2$ near $\bar{\mathbf u}$), and assume the growth condition: there are $c,\delta>0$ and $\gamma\in(n/(n+2),1]$ with $J'(\bar{\mathbf u})(\mathbf u-\bar{\mathbf u})+J''(\bar{\mathbf u})(\mathbf u-\bar{\mathbf u})^2\ge c\|\mathbf u-\bar{\mathbf u}\|_{\mathbf L^1(\Omega)}^{1+1/\gamma}$ for all $\mathbf u\in\mathbf U_{ad}$ with $\|\mathbf u-\bar{\mathbf u}\|_{\mathbf L^1(\Omega)}\le\delta$. Assume $\mathbf y_\Omega\in\mathbf L^{\mathsf p}(\Omega)$ with $\mathsf p>n$ sufficiently close to $n$. Let $\bar{\boldsymbol u}_h$ be the semidiscrete (variational discretization: lowest-order Taylor–Hood $\mathbb P_2/\mathbb P_1$ state and adjoint, control not discretized) local optimal controls on quasi-uniform simplicial meshes of size $h$, converging to $\bar{\mathbf u}$. Give the a priori error bound for $\|\bar{\mathbf u}-\bar{\boldsymbol u}_h\|_{\mathbf L^1(\Omega)}$ as an explicit expression in $h$ and $\gamma$ (valid for all sufficiently small $h$, up to a multiplicative constant independent of $h$).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(h|\log h|)^{\gamma}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
\|\bar{\mathbf u}-\bar{\mathbf u}_h\|_{\mathbf L^1(\Omega)}
 \le C\,h^{\frac{2n\gamma}{n+\gamma}},\qquad 0<h\le h_0 .
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed final answer gives \(h^{2n\gamma/(n+\gamma)}\), which is not mathematically equivalent to the reference bound \((h|\log h|)^\gamma\). Both the power of \(h\) and the logarithmic factor differ.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(d=\bar{\mathbf u}_h-\bar{\mathbf u}\) and \(x=\|d\|_{\mathbf L^1(\Omega)}\). For fixed \(\mathsf p\), the Taylor–Hood adjoint error and the box constraints give
\[
\big|(J_h-J)(\bar{\mathbf u}_h)-(J_h-J)(\bar{\mathbf u})\big|
 \le Ch^2\|d\|_{\mathbf L^{\mathsf p'}(\Omega)}
 \le Ch^2x^{1/\mathsf p'}.
\]

Choose \(s>n/2\) so close to \(n/2\) that \(2+1/s>1+1/\gamma\); this is possible precisely because \(\gamma>n/(n+2)\). The quadratic structure of Navier–Stokes yields
\[
\left|J(\bar{\mathbf u}_h)-J(\bar{\mathbf u})
-J'(\bar{\mathbf u})d-\tfrac12J''(\bar{\mathbf u})d^2\right|
 \le Cx^{2+1/s}.
\]
Using \(J'(\bar{\mathbf u})d\ge0\), the growth condition, the continuous and discrete optimality inequalities, and absorbing the last term give
\[
x^{\,1+1/\gamma}\le C h^2x^{1/\mathsf p'}
   \quad\Longrightarrow\quad
x\le C_{\mathsf p}h^{\frac{2\mathsf p\gamma}{\mathsf p+\gamma}}.
\]
Since \(\mathsf p>n\) and \(h\le1\), this implies the requested \(\mathsf p\)-free bound
\[
\boxed{\displaystyle
\|\bar{\mathbf u}-\bar{\mathbf u}_h\|_{\mathbf L^1(\Omega)}
 \le C\,h^{\frac{2n\gamma}{n+\gamma}},\qquad 0<h\le h_0 .}
\]
Thus the exponent is \(4\gamma/(\gamma+2)\) for \(n=2\) and \(6\gamma/(\gamma+3)\) for \(n=3\).

</details>

---

<a id="problem-761"></a>
## Problem `761` (Error #197) — `math.NA` · `tuple`

- **来源论文**：[Which constraints of a numerical problem cause ill-conditioning?](https://arxiv.org/abs/2305.11547) (`2305.11547v1` · 分类 `math.NA, cs.NA` · 批次 `qa_v9x`)
- **原文定位**：`Proposition 5.2 (label: prop: condition Tucker)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `11.5 min (689s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `35,909` · [下载完整沙盒轨迹 (`traces/problem_0761.jsonl.gz`)](../../traces/problem_0761.jsonl.gz)

### 完整题面 (Problem Statement)

Let D ≥ 2 and let X ∈ R^{n_1×…×n_D} be given by an orthogonal Tucker decomposition X = (U_1 ⊗ … ⊗ U_D) S, where U_i ∈ St(n_i,k_i) = {U ∈ R^{n_i×k_i} : U^T U = I_{k_i}}, the core S ∈ R^{k_1×…×k_D} has full multilinear rank (i.e. rank S_{(i)} = k_i for every i, where S_{(i)} is the k_i × ∏_{j≠i} k_j mode-i flattening of S), and k_i < n_i for at least one i. Consider the map G_T(U_1,…,U_D,S) = (U_1 ⊗ … ⊗ U_D) S on the domain St(n_1,k_1) × … × St(n_D,k_D) × R^{k_1×…×k_D}_star (tensors of full multilinear rank), whose least-squares condition number is κ_LS^inv[G_T](U_1,…,U_D,S) := ||DG_T(U_1,…,U_D,S)^†||, the reciprocal of the smallest nonzero singular value of the differential. Set σ := min_{i : k_i < n_i} σ_{k_i}(S_{(i)}), where σ_j denotes the j-th largest singular value. Two Riemannian metrics are used: (a) the absolute metric, i.e. the Euclidean/Frobenius inner product on the tensor spaces and the product of the Frobenius inner products on each St(n_i,k_i) and on the core space; (b) the relative metric, identical to (a) except that the inner product on the core tangent space is divided by ⟨S,S⟩ = ||S||_F^2. Determine κ_LS^inv[G_T](U_1,…,U_D,S) for both (a) and (b), in terms of σ and norms of X.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left(\max\left\{\frac{1}{\sigma},1\right\},\; \frac{\norm{X}_F}{\sigma}\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\kappa_{\rm abs}^{\rm inv}
=\max\{1,\sigma^{-1}\},\qquad
\kappa_{\rm rel}^{\rm inv}
=\max\{\|X\|_F^{-1},\sigma^{-1}\}
=\sigma^{-1}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The absolute-metric answer matches the reference, but the relative-metric final answer is \(1/\sigma\), whereas the reference is \(\|X\|_F/\sigma\). These are not equivalent in general.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Taking metric (b) literally as stated—only the core tangent norm in the domain is rescaled, while the target tensor keeps the Frobenius norm—let  
\[
s:=\|S\|_F=\|X\|_F .
\]

Choose an orthonormal complement \(U_i^\perp\). Write every tangent vector as
\[
\dot U_i=U_i\Omega_i+U_i^\perp B_i,\qquad \Omega_i^T=-\Omega_i,\qquad C:=\dot S .
\]
Let
\[
A\Omega:=\sum_{i=1}^D S\times_i \Omega_i ,
\]
the core-coordinate contribution from the Stiefel rotations. Then
\[
DG(\dot U,\dot S)
=
(U_1\otimes\cdots\otimes U_D)(C+A\Omega)
+
\sum_{i:k_i<n_i}
(U_1\otimes\cdots\otimes U_i^\perp\otimes\cdots\otimes U_D)(S\times_i B_i),
\]
and these image summands are mutually orthogonal. The \(i\)-th complement block has singular values \(\sigma_j(S_{(i)})\), each repeated \(n_i-k_i\) times.

Since \(S_{(i)}\) has full row rank, the kernel is
\[
\ker DG=\{(\Omega,0,-A\Omega)\}.
\]
Also \(A^*S=0\), because for each \(i\),
\[
\langle S\times_i\Omega_i,S\rangle
=\operatorname{tr}\!\big(\Omega_i^T S_{(i)}S_{(i)}^T\big)=0
\]
with \(\Omega_i\) skew and \(S_{(i)}S_{(i)}^T\) symmetric.

For the absolute metric,
\[
(\ker DG)^\perp=\{(A^*C,B,C)\},
\]
so the core block has squared singular values equal to the eigenvalues of \(I+AA^*\), whose minimum is \(1\) since \(A^*S=0\). Hence
\[
\sigma_{\min}^{\rm nz}(DG_{\rm abs})=\min\{1,\sigma\}.
\]

For the relative metric,
\[
(\ker DG)^\perp=\{(s^{-2}A^*C,B,C)\},
\]
so the core squared singular values are those of
\[
s^2\Big(I+s^{-2}AA^*\Big),
\]
with minimum \(s^2=\|X\|_F^2\). Thus
\[
\sigma_{\min}^{\rm nz}(DG_{\rm rel})=\min\{s,\sigma\}.
\]
Since \(k_i<n_i\) for at least one \(i\), \(\sigma\le s=\|X\|_F\). Therefore
\[
\boxed{
\kappa_{\rm abs}^{\rm inv}
=\max\{1,\sigma^{-1}\},\qquad
\kappa_{\rm rel}^{\rm inv}
=\max\{\|X\|_F^{-1},\sigma^{-1}\}
=\sigma^{-1}.
}
\]
Here \(\sigma\) may equivalently be read from \(X\), since \(\sigma_{k_i}(S_{(i)})=\sigma_{k_i}(X_{(i)})\).

</details>

---

<a id="problem-806"></a>
## Problem `806` (Error #210) — `math.NA` · `formula`

- **来源论文**：[Accuracy Analysis of the Proxy Point Method with Applications to Some Toeplitz Matrices](https://arxiv.org/abs/2605.24231) (`2605.24231v1` · 分类 `math.NA, cs.NA` · 批次 `qa_v9x`)
- **原文定位**：`Proposition 2.2 (label prop:fnbound), second (relative-error) part`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#1:fail_answer(effort=high)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `10.3 min (618s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `31,776` · [下载完整沙盒轨迹 (`traces/problem_0806.jsonl.gz`)](../../traces/problem_0806.jsonl.gz)

### 完整题面 (Problem Statement)

Let $c\in\mathbb{C}$ and $0<r<R$, and let $D=\mathcal{B}(c,r)$ and $E=\mathcal{B}(c,R)$ denote the open disks with center $c$ and radii $r$ and $R$. Let $X=\{x_1,\dots,x_l\}\subseteq D$ with $l\ge 2$ and $c\in X$, and let $Y=\{y_1,\dots,y_m\}\subseteq\mathbb{C}$ be nonempty ($m\ge 1$) and separated from $E$ in the sense that $|y-c|>R$ for every $y\in Y$. Let $k:\mathbb{C}\times\mathbb{C}\to\mathbb{C}$ be a function (no symmetry in the two arguments is assumed) such that for each $y\in Y$ the map $f_y:z\mapsto k(z,y)$ is holomorphic, bounded and univalent (injective) on $E$; univalence forces $f_y'(c)\neq 0$.

Conventions: for finite subsets $A=\{a_1,\dots,a_s\}$ and $B=\{b_1,\dots,b_t\}$ of $\mathbb{C}$, taken in their listed order, $k(A,B)$ denotes the $s\times t$ matrix whose $(i,j)$ entry is $k(a_i,b_j)$; $\|\cdot\|_2$ denotes the spectral (operator $2$-) norm; $\mathbb{D}=\mathcal{B}(0,1)$.

Let $p\ge 1$ be an integer, $\omega=e^{2\pi i/p}$, $z_j=c+\sqrt{Rr}\,\omega^j$ for $j=1,\dots,p$, and $Z=\{z_1,\dots,z_p\}$ in this order (note $Z\subseteq E$ and $z_j\neq x_i$ for all $i,j$). Define
$$U=\sqrt{Rr}\left(\frac{1}{z_j-x_i}\right)_{x_i\in X,\,z_j\in Z}\operatorname{diag}(\omega,\omega^2,\dots,\omega^p)\in\mathbb{C}^{l\times p},\qquad V=k(Y,Z)\in\mathbb{C}^{m\times p},$$
so that $UV^T$ is $l\times m$, and assume $k(X,Y)\neq 0$, i.e. $\|k(X,Y)\|_2>0$. Write
$$\alpha=\frac{2(R/r)^{1/4}}{(R/r)^{1/4}-1},\qquad F=\mathcal{B}\!\left(c,\,r(R/r)^{3/4}\right)\quad(\text{so }\overline{F}\subseteq E).$$

Recall the classical growth theorem for schlicht maps: if $g$ is holomorphic and injective on $\mathbb{D}$ with $g(0)=0$ and $g'(0)=1$, then
$$\frac{|w|}{(1+|w|)^2}\le |g(w)|\le\frac{|w|}{(1-|w|)^2}\qquad(w\in\mathbb{D}),$$
and both bounds are sharp. Apply it to the normalized maps $g_y(w)=\dfrac{f_y(c+Rw)-f_y(c)}{R\,f_y'(c)}$, which are schlicht on $\mathbb{D}$, and define the following two sharp constants, each depending only on $r$ and $R$:

* $A=A(r,R)$ is the smallest constant for which
$$\max_{z\in\partial F}|k(z,y)|\;\le\;A\,|f_y'(c)|+|k(c,y)|$$
holds for every $y\in Y$ and every admissible choice of $c,r,R,X,Y,k$ as above (equivalently, $A$ is the supremum of $\big(\max_{z\in\partial F}|k(z,y)|-|k(c,y)|\big)/|f_y'(c)|$ over all such data);
* $B=B(r,R)$ is the largest constant for which
$$\max\big(|k(c,y)|,\,|k(x,y)|\big)\;\ge\;B\,|f_y'(c)|$$
holds for every $y\in Y$, every $x\in\mathbb{C}$ with $|x-c|=r$, and every admissible choice of the data (equivalently, $B$ is the infimum of $\max(|k(c,y)|,|k(x,y)|)/|f_y'(c)|$ over all such data and all such $x$).

The constant $\beta:=A/B$ is the one appearing in the relative spectral-norm proxy-point error bound of the form
$$\frac{\|k(X,Y)-UV^T\|_2}{\|k(X,Y)\|_2}\le\frac{lm\,\alpha\,(1+\beta)}{(R/r)^{p/4}-1}.$$
Determine $\beta$ in closed form as a function of $R/r$ (equivalently, of $r/R$).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\beta=\frac{2(R/r)^{3/4}\left(1+(r/R)^2\right)}{\left(1-(r/R)^{1/4}\right)^2}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
\beta=\frac{A}{B}
=\frac{2(1+\lambda)^2}{\lambda^{3/4}(1-\lambda^{1/4})^2}
=\frac{2(1+R/r)^2}{(R/r)^{3/4}\bigl((R/r)^{1/4}-1\bigr)^2}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s boxed answer has the factor \((1+r/R)^2\), whereas the reference has \(1+(r/R)^2\). These differ by \(2r/R>0\), so the final answers are not mathematically equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\lambda=r/R\) and \(\rho=\lambda^{1/4}\). For fixed \(y\), write
\[
f_y(c+Rw)=a+R\gamma g(w),\qquad a=f_y(c),\quad \gamma=f_y'(c),
\]
where \(g\) is normalized schlicht on \(\mathbb D\).

By the growth theorem,
\[
A\le R\frac{\rho}{(1-\rho)^2}.
\]
This is sharp in the bounded class by using \(g_\varepsilon(w)=w/(1-\varepsilon w)^2\) with \(\varepsilon\uparrow1\), so
\[
A=R\frac{\rho}{(1-\rho)^2}.
\]

For \(B\), with \(|x-c|=r\), set \(w=(x-c)/R\), so \(|w|=\lambda\). If \(v=R\gamma g(w)\), then
\[
\max(|a|,|a+v|)\ge \frac{|v|}{2}
\ge \frac{R|\gamma|}{2}\frac{\lambda}{(1+\lambda)^2}.
\]
Sharpness follows by \(g_\varepsilon(w)=w/(1+\varepsilon w)^2\), \(w=\lambda\), and \(a=-R\gamma g_\varepsilon(\lambda)/2\). Hence
\[
B=\frac{R\lambda}{2(1+\lambda)^2}.
\]

Therefore, with \(\lambda=r/R\),
\[
\boxed{\displaystyle
\beta=\frac{A}{B}
=\frac{2(1+\lambda)^2}{\lambda^{3/4}(1-\lambda^{1/4})^2}
=\frac{2(1+R/r)^2}{(R/r)^{3/4}\bigl((R/r)^{1/4}-1\bigr)^2}
}.
\]

</details>

---

<a id="problem-932"></a>
## Problem `932` (Error #251) — `math.NA` · `asymptotic_order`

- **来源论文**：[Hierarchical Importance Sampling for Estimating Occupation Time for SDE Solutions](https://arxiv.org/abs/2509.13950) (`2509.13950v1` · 分类 `math.NA, cs.NA, stat.CO` · 批次 `hard42_new`)
- **原文定位**：`Section 5.3, Proposition \ref{prop:MLISrate} ("Work rate of MLIS in decaying single-level variance") and its three-case proof, specialized to $\gamma=1$; work expression \eqref{MLISwork} and $L_{\mathrm{opt}}$ from \eqref{lopt}–\eqref{eq:Nopt}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `9.1 min (544s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `27,539` · [下载完整沙盒轨迹 (`traces/problem_0932.jsonl.gz`)](../../traces/problem_0932.jsonl.gz)

### 完整题面 (Problem Statement)

Consider the multilevel importance-sampling (MLIS) estimator of a fixed rare-event probability $q_w\in(0,1)$ for the occupation-time functional, with level hierarchy $N_\ell=N_0 2^\ell$ and the common-likelihood coupling (one and the same likelihood ratio $L_{N_\ell}$ multiplies both the fine and the coarse observable, so that the level difference is $(g_w(\tilde Z^{\ell}_{N_\ell})-g_w(\tilde Z^{\ell-1}_{N_{\ell-1}}))L_{N_\ell}$). With the optimal per-level sample allocation, the sampling work at target relative tolerance $\mathrm{TOL}$ is
$$W(\mathrm{TOL})=\Big(\frac{2C}{q_w\,\mathrm{TOL}}\Big)^{2}\Big(\sqrt{V_{\ell_0}C_{\ell_0}}+\sum_{\ell=\ell_0+1}^{L}\sqrt{V_{\ell,\ell-1}C_{\ell,\ell-1}}\Big)^{2},$$
where $C>0$ and $q_w$ are fixed constants, $V_{\ell_0}$ and $C_{\ell_0}$ are the variance and per-sample cost of the single-level IS estimator at the coarsest retained level $\ell_0$, and $V_{\ell,\ell-1}$, $C_{\ell,\ell-1}$ are the variance and per-sample cost of one coupled difference sample. Assume the following hold with positive constants independent of $\ell$ and $\mathrm{TOL}$ (write $A\asymp B$ for matching upper and lower bounds up to such constants):
(i) weak error $|\mathbb{E}[g_w^{\ell}]-q_w|\asymp 2^{-\alpha\ell}$ with $\alpha>0$, and $L=L(\mathrm{TOL})$ is the smallest integer whose bias is at most $q_w\mathrm{TOL}/2$, so $2^{-\alpha L}\asymp\mathrm{TOL}$;
(ii) $V_{\ell,\ell-1}\asymp 2^{-\beta\ell}$ with $\beta>0$;
(iii) per-sample costs are proportional to the number of time steps: $C_{\ell}\asymp 2^{\ell}$ and $C_{\ell,\ell-1}\asymp 2^{\ell}$;
(iv) the coarsest retained level $\ell_0=\ell_0(\mathrm{TOL})$ satisfies $2^{\ell_0}\asymp\mathrm{TOL}^{-c_0}$ with $0\le c_0\le 1/\alpha$, and the single-level IS variance there decays as $V_{\ell_0}\asymp\mathrm{TOL}^{v_0}$ with $v_0\ge 0$ (so $\ell_0\le L$).
Determine the asymptotic order of $W(\mathrm{TOL})$ as $\mathrm{TOL}\downarrow 0$ as an explicit closed-form piecewise expression in the parameters $\alpha,\beta,v_0,c_0$, covering all three regimes $\beta>1$, $\beta=1$, $\beta<1$. Give every exponent explicitly (including any logarithmic factor and the sub-case split inside the borderline regime), in big-$\mathcal{O}$ form.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
W(\mathrm{TOL})=\begin{cases}\mathcal{O}\big(\mathrm{TOL}^{-2+H}\big),\quad H=\min\big(v_0-c_0,\,(\beta-1)c_0\big), & \beta>1,\\[4pt] \mathcal{O}\big(\mathrm{TOL}^{-2}\log^{2}(\mathrm{TOL})\big), & \beta=1,\ v_0-c_0\ge 0,\\[4pt] \mathcal{O}\big(\mathrm{TOL}^{-2+v_0-c_0}\big), & \beta=1,\ v_0-c_0<0,\\[4pt] \mathcal{O}\big(\mathrm{TOL}^{-2-H}\big),\quad H=\max\big(c_0-v_0,\,\tfrac{1-\beta}{\alpha}\big), & \beta<1.\end{cases}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
W(T)=
\begin{cases}
\mathcal O\!\left(T^{\,v_0-c_0-2}\right),
  &\beta>1,\quad v_0<\beta c_0,\\[2mm]
\mathcal O\!\left(T^{\,c_0(\beta-1)-2}\right),
  &\beta>1,\quad v_0\ge \beta c_0,\\[2mm]
\mathcal O\!\left(T^{\,v_0-c_0-2}\right),
  &\beta=1,\quad v_0<c_0,\\[2mm]
\mathcal O\!\left(T^{-2}\log^2(T^{-1})\right),
  &\beta=1,\quad v_0\ge c_0,\quad c_0<1/\alpha,\\[2mm]
\mathcal O\!\left(T^{-2}\right),
  &\beta=1,\quad v_0\ge c_0,\quad c_0=1/\alpha,\\[2mm]
\mathcal O\!\left(T^{\,v_0-c_0-2}\right),
  &\beta<1,\quad
  v_0<c_0-\dfrac{1-\beta}{\alpha},\\[2mm]
\mathcal O\!\left(T^{-2-\frac{1-\beta}{\alpha}}\right),
  &\beta<1,\quad
  v_0\ge c_0-\dfrac{1-\beta}{\alpha}.
\end{cases}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer differs from the reference when \(\beta=1\), \(v_0\ge c_0\), and \(c_0=1/\alpha\): it gives \(\mathcal O(\mathrm{TOL}^{-2})\), whereas the reference gives \(\mathcal O(\mathrm{TOL}^{-2}\log^2(\mathrm{TOL}))\). The other cases are equivalent, but this changed logarithmic factor prevents a match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(T=\mathrm{TOL}\) and \(K=L-\ell_0\). The level assumptions imply
\[
L=\frac1\alpha\log_2(T^{-1})+O(1),\qquad
\ell_0=c_0\log_2(T^{-1})+O(1),
\]
and hence
\[
K\asymp \log(T^{-1})\quad(c_0<1/\alpha),\qquad K=O(1)\quad(c_0=1/\alpha).
\]

The two contributions inside the square are
\[
\sqrt{V_{\ell_0}C_{\ell_0}}\asymp T^{(v_0-c_0)/2}
\]
and
\[
\sum_{\ell=\ell_0+1}^{L}2^{(1-\beta)\ell/2}
=
\begin{cases}
O\!\left(T^{c_0(\beta-1)/2}\right),&\beta>1,\\
K,&\beta=1,\\
O\!\left(T^{-(1-\beta)/(2\alpha)}\right),&\beta<1.
\end{cases}
\]
For \(c_0<1/\alpha\), these estimates are two-sided. Thus, using the larger of the two tolerance powers and squaring, one obtains
\[
\boxed{
W(T)=
\begin{cases}
\mathcal O\!\left(T^{\,v_0-c_0-2}\right),
  &\beta>1,\quad v_0<\beta c_0,\\[2mm]
\mathcal O\!\left(T^{\,c_0(\beta-1)-2}\right),
  &\beta>1,\quad v_0\ge \beta c_0,\\[2mm]
\mathcal O\!\left(T^{\,v_0-c_0-2}\right),
  &\beta=1,\quad v_0<c_0,\\[2mm]
\mathcal O\!\left(T^{-2}\log^2(T^{-1})\right),
  &\beta=1,\quad v_0\ge c_0,\quad c_0<1/\alpha,\\[2mm]
\mathcal O\!\left(T^{-2}\right),
  &\beta=1,\quad v_0\ge c_0,\quad c_0=1/\alpha,\\[2mm]
\mathcal O\!\left(T^{\,v_0-c_0-2}\right),
  &\beta<1,\quad
  v_0<c_0-\dfrac{1-\beta}{\alpha},\\[2mm]
\mathcal O\!\left(T^{-2-\frac{1-\beta}{\alpha}}\right),
  &\beta<1,\quad
  v_0\ge c_0-\dfrac{1-\beta}{\alpha}.
\end{cases}}
\]

All displayed bounds are \(\asymp\) whenever \(\ell_0<L\) eventually, which is automatic for \(c_0<1/\alpha\). At the extreme \(c_0=1/\alpha\), only \(K=O(1)\) is guaranteed: if \(K=L-\ell_0=0\) eventually and \(v_0>\beta/\alpha\), the actual order is instead \(\asymp T^{v_0-1/\alpha-2}\); if \(K\) alternates between \(0\) and positive values, the stated hypotheses do not determine a single two-sided \(\Theta\)-order. The boxed expression remains the parameter-only big-\(\mathcal O\) bound, and is two-sided at that endpoint when \(v_0\le\beta/\alpha\) or when \(K\ge1\) eventually.

</details>

---

<a id="problem-973"></a>
## Problem `973` (Error #266) — `math.NA` · `formula`

- **来源论文**：[Low-rank-modified Galerkin methods for the Lyapunov equation](https://arxiv.org/abs/2312.00463) (`2312.00463v1` · 分类 `math.NA, cs.NA` · 批次 `hard42_new`)
- **原文定位**：`Section 2 (Low-rank modification framework), Proposition \ref{prop:res_lrm_galerkin}, equation \eqref{eq:res_norm_mod} and its proof`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `11.0 min (657s)` · 轮数 `1` · Shell/Python/Sage 命令 `3` 次 · Output Tokens `32,210` · [下载完整沙盒轨迹 (`traces/problem_0973.jsonl.gz`)](../../traces/problem_0973.jsonl.gz)

### 完整题面 (Problem Statement)

Work over the reals, so that $*$ below means transpose. Fix integers $n,m,r\ge 1$ with $(m+1)r\le n$. Let $A\in\mathbb{R}^{n\times n}$ and $C\in\mathbb{R}^{n\times r}$ have full column rank with economic QR factorization $C=V_1\Gamma$, $V_1\in\mathbb{R}^{n\times r}$ with orthonormal columns, $\Gamma\in\mathbb{R}^{r\times r}$. Assume the block Arnoldi process started with $V_1$ runs without breakdown and produces block vectors $V_1,\dots,V_{m+1}$ (each $n\times r$) with $\bm{\mathcal{V}}_{m+1}=[V_1,\dots,V_{m+1}]\in\mathbb{R}^{n\times(m+1)r}$ having orthonormal columns, $\bm{\mathcal{V}}_m=[V_1,\dots,V_m]$, $\mathcal{H}_m=\bm{\mathcal{V}}_m^{T}A\bm{\mathcal{V}}_m\in\mathbb{R}^{mr\times mr}$, $H_{m+1,m}\in\mathbb{R}^{r\times r}$, and the block Arnoldi relation $A\bm{\mathcal{V}}_m=\bm{\mathcal{V}}_m\mathcal{H}_m+V_{m+1}H_{m+1,m}E_m^{T}$.

Conventions: for a block count $p$, $E_j:=e_j\otimes I_r$ where $e_j$ is the $j$-th canonical unit vector of $\mathbb{R}^{p}$; the ambient $p$ is $m$ when the factor acts on objects with $mr$ rows/columns and $m+1$ when it acts on objects with $(m+1)r$ rows/columns. Also $\underline{\mathcal{I}}:=\begin{bmatrix}I_{mr}\\ 0\end{bmatrix}\in\mathbb{R}^{(m+1)r\times mr}$, so $\bm{\mathcal{V}}_m=\bm{\mathcal{V}}_{m+1}\underline{\mathcal{I}}$.

Pick any $\mathcal{M}\in\mathbb{R}^{mr\times r}$ such that $\mathcal{H}_m+\mathcal{M}E_m^{T}$ is stable (all eigenvalues have negative real part), and let $Y\in\mathbb{R}^{mr\times mr}$ be the unique (symmetric positive semidefinite) solution of the modified projected Lyapunov equation
$$(\mathcal{H}_m+\mathcal{M}E_m^{T})\,Y+Y\,(\mathcal{H}_m+\mathcal{M}E_m^{T})^{T}+E_1\Gamma\Gamma^{T}E_1^{T}=0 .$$
Set $X_m=\bm{\mathcal{V}}_m Y\bm{\mathcal{V}}_m^{T}$ and $R_m=AX_m+X_mA^{T}+CC^{T}$.

Derive an exact, fully simplified closed-form expression for $\|R_m\|_F^2$ that involves ONLY the matrix $W:=YE_m\in\mathbb{R}^{mr\times r}$, the blocks $H_{m+1,m}$ and $\mathcal{M}$, and $E_m$ (no $n$-dimensional quantities: no $A$, no basis blocks, no $\mathcal{H}_m$, and no occurrence of $Y$ other than through $W$), written as a combination of Frobenius norms of $mr\times r$ matrices and traces of $r\times r$ matrices, with all numerical coefficients explicit.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
$\|R_m\|_F^2 = 2\Big(\|W H_{m+1,m}^{T}\|_F^2+\|W\mathcal{M}^{T}\|_F^2+2\,\mathrm{trace}\big((W^{T}\mathcal{M})^{2}\big)\Big)$, where $W=YE_m$ and $W^{T}\mathcal{M}=E_m^{T}Y\mathcal{M}$; equivalently $2\big(\|YE_mH_{m+1,m}^{*}\|_F^2+\|YE_m\mathcal{M}^{*}\|_F^2+2\,\mathrm{trace}((E_m^{*}Y\mathcal{M})^2)\big)$
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{aligned}
\|R_m\|_F^2={}&
2\left\|WH_{m+1,m}^{T}\right\|_F^{2}
+2\operatorname{tr}\!\left((\mathcal M^{T}\mathcal M)(W^{T}W)\right)\\
&\quad+2\operatorname{tr}\!\left((\mathcal M^{T}W)^2\right).
\end{aligned}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer has coefficient 2 on \(\operatorname{tr}((\mathcal M^TW)^2)\), whereas the reference has coefficient 4 on the equivalent trace \(\operatorname{tr}((W^T\mathcal M)^2)\). The other terms agree, but this coefficient mismatch makes the final answer incorrect.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(V=\bm{\mathcal V}_m\), \(V_+=V_{m+1}\), and \(B=H_{m+1,m}\). Since \(Y=Y^T\),
\[
E_m^TY=(YE_m)^T=W^T.
\]
The Lyapunov equation therefore gives
\[
\mathcal H_mY+Y\mathcal H_m^T+E_1\Gamma\Gamma^TE_1^T
=-\mathcal MW^T-W\mathcal M^T.
\]
Using \(C=VE_1\Gamma\) and the Arnoldi relation,
\[
\begin{aligned}
R_m={}&V\!\left(\mathcal H_mY+Y\mathcal H_m^T
 +E_1\Gamma\Gamma^TE_1^T\right)V^T\\
&+V_+BW^TV^T+VWB^TV_+^T\\
={}&V\left(-\mathcal MW^T-W\mathcal M^T\right)V^T
 +V_+BW^TV^T+VWB^TV_+^T.
\end{aligned}
\]
Thus, in the orthonormal basis \([V,\ V_+]\),
\[
R_m=[V,\ V_+]
\begin{bmatrix}
-\mathcal MW^T-W\mathcal M^T & WB^T\\
BW^T&0
\end{bmatrix}
[V,\ V_+]^T.
\]
Frobenius invariance and block orthogonality yield
\[
\|R_m\|_F^2
=\|\mathcal MW^T+W\mathcal M^T\|_F^2
+2\|WB^T\|_F^2.
\]
For \(Z=\mathcal MW^T\),
\[
\|Z+Z^T\|_F^2
=2\|Z\|_F^2+2\operatorname{tr}(Z^2),
\]
with
\[
\|Z\|_F^2=\operatorname{tr}\!\left(
(\mathcal M^T\mathcal M)(W^TW)\right),\qquad
\operatorname{tr}(Z^2)=\operatorname{tr}\!\left(
(\mathcal M^TW)^2\right).
\]
Here \(E_m\) enters only through \(W=YE_m\); no separate \(E_m\)-term remains after simplification. Therefore
\[
\boxed{
\begin{aligned}
\|R_m\|_F^2={}&
2\left\|WH_{m+1,m}^{T}\right\|_F^{2}
+2\operatorname{tr}\!\left((\mathcal M^{T}\mathcal M)(W^{T}W)\right)\\
&\quad+2\operatorname{tr}\!\left((\mathcal M^{T}W)^2\right).
\end{aligned}}
\]

</details>

---
