# `cs.IT` — HY4 (`Hy-dev1016-R2`) 错误题目详单（17 / 56 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#1](#problem-5) | `5` | `discrete` | [`2301.00562`](https://arxiv.org/abs/2301.00562) | 否 (`False`) | `completed` · 10.8m · 0 cmds |
| [#45](#problem-215) | `215` | `discrete` | [`2604.20245`](https://arxiv.org/abs/2604.20245) | 否 (`False`) | `completed` · 34.3m · 0 cmds |
| [#49](#problem-233) | `233` | `discrete` | [`2501.18718`](https://arxiv.org/abs/2501.18718) | 否 (`False`) | `completed` · 6.6m · 3 cmds |
| [#74](#problem-317) | `317` | `discrete` | [`2603.10769`](https://arxiv.org/abs/2603.10769) | 否 (`False`) | `completed` · 32.9m · 0 cmds |
| [#88](#problem-375) | `375` | `discrete` | [`2302.09798`](https://arxiv.org/abs/2302.09798) | 否 (`False`) | `completed` · 81.1m · 60 cmds |
| [#102](#problem-423) | `423` | `discrete` | [`2504.19601`](https://arxiv.org/abs/2504.19601) | 否 (`False`) | `completed` · 193.5m · 50 cmds |
| [#121](#problem-495) | `495` | `discrete` | [`2404.06884`](https://arxiv.org/abs/2404.06884) | 否 (`False`) | `completed` · 76.6m · 21 cmds |
| [#140](#problem-551) | `551` | `unknown` | [`2308.11296`](https://arxiv.org/abs/2308.11296) | 是 (`True`) | `completed` · 7.1m · 0 cmds |
| [#154](#problem-598) | `598` | `discrete` | [`2504.18242`](https://arxiv.org/abs/2504.18242) | 否 (`False`) | `completed` · 41.8m · 8 cmds |
| [#165](#problem-636) | `636` | `unknown` | [`2311.04831`](https://arxiv.org/abs/2311.04831) | 否 (`False`) | `completed` · 10.5m · 2 cmds |
| [#170](#problem-649) | `649` | `unknown` | [`2501.14861`](https://arxiv.org/abs/2501.14861) | 否 (`False`) | `completed` · 6.3m · 0 cmds |
| [#187](#problem-704) | `704` | `unknown` | [`2510.14290`](https://arxiv.org/abs/2510.14290) | 否 (`False`) | `completed` · 13.6m · 2 cmds |
| [#199](#problem-769) | `769` | `unknown` | [`2504.00693`](https://arxiv.org/abs/2504.00693) | 否 (`False`) | `completed` · 18.9m · 0 cmds |
| [#211](#problem-809) | `809` | `unknown` | [`2407.01498`](https://arxiv.org/abs/2407.01498) | 否 (`False`) | `completed` · 44.7m · 0 cmds |
| [#234](#problem-880) | `880` | `discrete` | [`2401.11496`](https://arxiv.org/abs/2401.11496) | 是 (`True`) | `completed` · 8.7m · 2 cmds |
| [#265](#problem-966) | `966` | `unknown` | [`2304.01560`](https://arxiv.org/abs/2304.01560) | 否 (`False`) | `completed` · 18.0m · 0 cmds |
| [#270](#problem-984) | `984` | `unknown` | [`2307.12286`](https://arxiv.org/abs/2307.12286) | 否 (`False`) | `completed` · 10.6m · 1 cmds |

---

<a id="problem-5"></a>
## Problem `5` (Error #1) — `cs.IT` · `formula`

- **来源论文**：[Age-Optimal Multi-Channel-Scheduling under Energy and Tolerance Constraints](https://arxiv.org/abs/2301.00562) (`2301.00562v1` · 分类 `cs.IT, cs.NI, cs.OS, math.IT` · 批次 `qa_extract17`)
- **原文定位**：`Theorem 1 (thm:single_user), Equation (eqn:ytof)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `10.8 min (647s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `30,751` · [下载完整沙盒轨迹 (`traces/problem_0005.jsonl.gz`)](../../traces/problem_0005.jsonl.gz)

### 完整题面 (Problem Statement)

A single source transmits its freshest status packet over $L$ shared on/off fading channels. Each transmission over an assigned channel succeeds independently with probability $\mu$; if any assigned transmission succeeds the age resets to $1$ at the next slot, otherwise the age increases by $1$. A Markovian scheduler chooses $u(a)\in\{0,1,\dots,L\}$ channels at age $a$. The generic problem is $\min_{u(\cdot)}\lim_{T\to\infty}\frac1T\sum_{t=1}^T\mathbb{E}[\omega_0(A[t])]$ subject to $\lim_{T\to\infty}\frac1T\sum_{t=1}^T\mathbb{E}[u(A[t])]\le b$ and $\lim_{T\to\infty}\frac1T\sum_{t=1}^T\mathbb{E}[\omega_k(A[t])]\le c_k$, $k=1,\dots,K$. It is solved by a linear program in the occupation variables $y_a^l=\pi(a)f_a^l$ for $a=1,\dots,D$ (an age cap) and $l=0,\dots,L$, where $\pi(a)$ is the stationary age distribution and $f_a^l$ the probability of using $l$ channels at age $a$. Given an optimal LP solution $\{y_a^l\}$, give the optimal randomized policy $f_a^l$ for every $a=1,\dots,D$, $l=0,\dots,L$, including the value prescribed at states whose total occupation measure $\sum_{l}y_a^l$ is zero.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
f_a^l=\begin{cases}\dfrac{y_a^l}{\sum_{l'=0}^{L}y_a^{l'}}, & \text{if } \sum_{l'=0}^{L}y_a^{l'}\neq 0\\[6pt] \dfrac{1}{L}, & \text{if } \sum_{l'}y_a^{l'}=0\end{cases}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
f_a^\ell=
\begin{cases}
\dfrac{y_a^\ell}{\sum_{j=0}^L y_a^j}, & \displaystyle \sum_{j=0}^L y_a^j>0,\\[2ex]
\mathbf 1_{\{\ell=L\}}, & \displaystyle \sum_{j=0}^L y_a^j=0.
\end{cases}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The zero-occupation case differs: the reference prescribes \(f_a^l=1/L\) for every \(l\), while the model gives \(f_a^l=\mathbf{1}_{\{l=L\}}\). Thus the final answer does not match the required policy.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(x_a=\sum_{\ell=0}^L y_a^\ell\). Since \(y_a^\ell=\pi(a)f_a^\ell\), the LP fixes \(\pi(a)=x_a\), so the policy is obtained by conditioning on the state:

\[
\boxed{
f_a^\ell=
\begin{cases}
\dfrac{y_a^\ell}{\sum_{j=0}^L y_a^j}, & \displaystyle \sum_{j=0}^L y_a^j>0,\\[2ex]
\mathbf 1_{\{\ell=L\}}, & \displaystyle \sum_{j=0}^L y_a^j=0.
\end{cases}}
\]

At states with zero occupation measure, all \(y_a^\ell=0\), so the LP itself does not identify the conditional distribution. The displayed choice \(f_a^L=1\) is a valid full specification and avoids creating a no-transmission closed class; if such states are known to be unreachable from the initial state, any probability vector there is equivalent.

</details>

---

<a id="problem-215"></a>
## Problem `215` (Error #45) — `cs.IT` · `formula`

- **来源论文**：[Secure Rate-Distortion-Perception: A Randomized Distributed Function Computation Approach for Realism](https://arxiv.org/abs/2604.20245) (`2604.20245v1` · 分类 `cs.IT, cs.CR, cs.CV, eess.IV, math.IT` · 批次 `qa_extract17`)
- **原文定位**：`Theorem 1 (theo:SRDPNoiseless)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `34.3 min (2056s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `101,338` · [下载完整沙盒轨迹 (`traces/problem_0215.jsonl.gz`)](../../traces/problem_0215.jsonl.gz)

### 完整题面 (Problem Statement)

Secure rate–distortion–perception (RDP) over a noiseless channel: the source $X^n\sim Q_X^n$ is i.i.d. on a finite alphabet $\mathcal{X}$; an encoder observing $X^n$ and common randomness $C\in[1:2^{nR_0}]$ (also available at the decoder) sends an index $S\in[1:2^{nR}]$ over the noiseless link, which is also observed by an eavesdropper; the decoder outputs $Y^n\in\mathcal{X}^n$ from $(S,C)$. A tuple $(R,R_0,D)$ is achievable if for every $\epsilon>0$ there exist $n\ge1$, an encoder and a decoder with $\|P_{Y^n}-Q_X^n\|_{TV}\le\epsilon$ (realism), $\mathbb{E}[\frac1n\sum_{i=1}^n d(X_i,Y_i)]\le D+\epsilon$ (distortion) and $I(Y^n;S)\le\epsilon$ (strong secrecy); $\mathcal{R}$ is the closure of all achievable tuples. Give the exact single-letter characterization of $\mathcal{R}$: the constraints on $R$, $R_0$ and $D$, the family of joint distributions over which the union is taken, and the required Markov structure.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
$\mathcal{R}=\bigcup_{P_{XUY}:\,P_Y\approx Q_X,\;X-U-Y}\{(R,R_0,D):\ R\ge I(U;X),\ R_0\ge I(U;Y),\ D\ge\mathbb{E}[d(X,Y)]\}$
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\mathcal R
=
\bigcup_{\substack{P_{Y|X}:\\
Q_XP_{Y|X}\ \text{has }Y\sim Q_X}}
\left\{
(R,R_0,D):
R\ge I(X;Y),\ 
R_0\ge H_{Q_X}(X),\ 
D\ge \mathbb E[d(X,Y)]
\right\}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final region requires \(R_0\ge H_{Q_X}(X)\) and \(R\ge R_{\rm RDP}(D)\), whereas the reference takes a union over \(P_{XUY}\) with \(X-U-Y\) and requires \(R\ge I(U;X)\), \(R_0\ge I(U;Y)\), and \(D\ge\mathbb E[d(X,Y)]\). The model omits the required auxiliary-variable family and Markov structure, so its final answer does not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let all entropies be in bits and define the perception-constrained RDP function

\[
R_{\rm RDP}(D)\;=\;
\min_{\substack{P_{XY}:\;P_X=Q_X,\;P_Y=Q_X\\ \mathbb E[d(X,Y)]\le D}}
 I(X;Y).
\]

Then the closed achievable region is

\[
\boxed{
\mathcal R
=
\left\{
(R,R_0,D):
D\ge 0,\quad
R_0\ge H_{Q_X}(X),\quad
R\ge R_{\rm RDP}(D)
\right\}.
}
\]

Equivalently, the single-letter union is

\[
\boxed{
\mathcal R
=
\bigcup_{\substack{P_{Y|X}:\\
Q_XP_{Y|X}\ \text{has }Y\sim Q_X}}
\left\{
(R,R_0,D):
R\ge I(X;Y),\ 
R_0\ge H_{Q_X}(X),\ 
D\ge \mathbb E[d(X,Y)]
\right\}.
}
\]

The test-channel/Markov structure is just

\[
P_{XY}=Q_X\,P_{Y|X},\qquad P_Y=Q_X .
\]

So no auxiliary \(U\) is needed, and \(R_0\) is forced to be at least the full entropy \(H_{Q_X}(X)\), not \(H(Y|X)\).

Key converse points: since \(Y^n=g(S,C)\),

\[
H(Y^n)=I(Y^n;S,C)=I(Y^n;S)+I(Y^n;C|S)\le \epsilon+nR_0,
\]

and \(\|P_{Y^n}-Q_X^n\|_{TV}\to0\) gives \(R_0\ge H_{Q_X}(X)\). Also

\[
nR\ge I(X^n;S\mid C)\ge I(X^n;Y^n\mid C),
\]

and standard single-letterization with the perception constraint gives \(R\ge R_{\rm RDP}(D)\). Achievability is obtained for \(R>R_{\rm RDP}(D)\), \(R_0>H_{Q_X}(X)\) by a balanced common-randomness RDP code (or, equivalently in the stochastic-code convention, by one-time-padding the RDP message); taking the closure gives the non-strict inequalities above.

</details>

---

<a id="problem-233"></a>
## Problem `233` (Error #49) — `cs.IT` · `formula`

- **来源论文**：[Distributed Offloading in Multi-Access Edge Computing Systems: A Mean-Field Perspective](https://arxiv.org/abs/2501.18718) (`2501.18718v1` · 分类 `cs.IT, cs.MA, cs.SY, eess.SY, math.IT, math.OC` · 批次 `qa_extract17`)
- **原文定位**：`Section V, expression for $t_{T_P,2}$ (above Problem \ref{problem:primary_user})`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `6.6 min (397s)` · 轮数 `1` · Shell/Python/Sage 命令 `3` 次 · Output Tokens `18,547` · [下载完整沙盒轨迹 (`traces/problem_0233.jsonl.gz`)](../../traces/problem_0233.jsonl.gz)

### 完整题面 (Problem Statement)

In the priority-access MEC system, the primary transmitter $T_P$ (service rate $\mu_{1P}$) serves its own offloaded packets, arriving as a Poisson process of rate $\lambda_P\bar p_P$, with strict priority over the aggregate secondary offloading traffic, which arrives as a Poisson process of rate $\lambda_s=\sum_{j=1}^N\lambda_j\bar p_j$ (LCFS with priority preemption). Give the closed-form expression for the fraction of time $t_{T_P,2}$ that $T_P$ is busy serving packets of the secondary users, in terms of $\mu_{1P}$, $\lambda_P\bar p_P$ and $\sum_{j=1}^N\lambda_j\bar p_j$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
t_{T_P,2}=\frac{\sum_{j=1}^N\lambda_j\bar p_j}{\sum_{j=1}^N\lambda_j\bar p_j+(\mu_{1P}+\lambda_P\bar p_P)}\cdot\frac{\mu_{1P}}{\mu_{1P}+\lambda_P\bar p_P}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
t_{T_P,2}
=\frac{\lambda_P\bar p_P+\sum_{j=1}^N\lambda_j\bar p_j}{\mu_{1P}}
-\frac{\lambda_P\bar p_P}{\mu_{1P}}
=\frac{\sum_{j=1}^N\lambda_j\bar p_j}{\mu_{1P}}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(b/\mu_{1P}\), whereas the reference is \(b\mu_{1P}/[(b+\mu_{1P}+a)(\mu_{1P}+a)]\), where \(a=\lambda_P\bar p_P\) and \(b=\sum_{j=1}^N\lambda_j\bar p_j\). These expressions are not mathematically equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(a=\lambda_P\bar p_P\) and \(b=\sum_{j=1}^N\lambda_j\bar p_j\). Under the stability condition \(a+b<\mu_{1P}\), the primary queue is an isolated \(M/M/1\) queue, so its busy fraction is \(a/\mu_{1P}\). The total queue is also \(M/M/1\), with busy fraction \((a+b)/\mu_{1P}\). Preemption ensures that secondary service occurs exactly when the server is busy but the primary queue is empty. Hence

\[
\boxed{
t_{T_P,2}
=\frac{\lambda_P\bar p_P+\sum_{j=1}^N\lambda_j\bar p_j}{\mu_{1P}}
-\frac{\lambda_P\bar p_P}{\mu_{1P}}
=\frac{\sum_{j=1}^N\lambda_j\bar p_j}{\mu_{1P}}
}.
\]

Equivalently, secondary packets occupy \(b/(\mu_{1P}-a)\) of the primary-idle time; multiplying by the primary-idle fraction \(1-a/\mu_{1P}\) gives the boxed result.

</details>

---

<a id="problem-317"></a>
## Problem `317` (Error #74) — `cs.IT` · `exact_symbolic`

- **来源论文**：[A Disguise-and-Squeeze PIR Scheme for the MDS-TPIR Setting and Beyond](https://arxiv.org/abs/2603.10769) (`2603.10769v1` · 分类 `cs.IT, math.IT` · 批次 `qa_ma23`)
- **原文定位**：`The question targets Section 6.1 (Subsection \ref{subsec:con-main}), where Lemmas on redundant download subspaces yield $\alpha \leq 1/(N-1) + (N/(N-1))\epsilon/(1+\epsilon)$ and hence the converse $D \geq \frac{N^2+2N-4}{N^2-N}L$ for linear schemes with $(M,N,T,K)=(2,N,2,2)$. Combined with the disguise-and-squeeze GRS scheme of Theorem \ref{thm:GRS} specialized to $K=2$, the paper's theorem states the exact linear MDS-TPIR capacity $(N^2-N)/(N^2+2N-4)$ for $N\geq 4$, which strictly exceeds the FGHK-conjectured value $N/(N+3)$.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_no_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `32.9 min (1972s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `94,808` · [下载完整沙盒轨迹 (`traces/problem_0317.jsonl.gz`)](../../traces/problem_0317.jsonl.gz)

### 完整题面 (Problem Statement)

Fix an integer $N \geq 4$. Let $q$ be a prime power and $L$ a positive even integer. Two independent files $W_1, W_2$, each uniformly distributed over $\mathbb{F}_q^{L}$ (so $H(W_1)=H(W_2)=L$ and $H(W_1,W_2)=H(W_1)+H(W_2)$, all entropies in $q$-ary units), are stored on $N$ servers using the same linear $(N,2)$-MDS code over $\mathbb{F}_q$: server $n$ stores $W_{1n}, W_{2n} \in \mathbb{F}_q^{L/2}$, each a deterministic $\mathbb{F}_q$-linear function of the corresponding file with $H(W_{mn})=L/2$, and for any two distinct servers $n \neq n'$ the pair $(W_{mn}, W_{mn'})$ determines $W_m$, i.e. $H(W_m \mid W_{mn}, W_{mn'})=0$.

A user wants $W_\theta$ with $\theta$ uniform on $\{1,2\}$. The user generates a private random variable $F$, whose realization is available only to the user and is not available to any server, and a random variable $G$ whose realization is known to the user and to all servers. The variables $\theta, F, G, W_1, W_2$ are mutually independent:
$$H(\theta,F,G,W_1,W_2)=H(\theta)+H(F)+H(G)+H(W_1)+H(W_2);$$
in particular $F$ and $G$ are independent of each other, and both are generated before and independently of the files and of $\theta$.

For each desired index $m\in\{1,2\}$ the user forms queries $Q_1^{[m]},\dots,Q_N^{[m]}$ with $H(Q_1^{[m]},\dots,Q_N^{[m]} \mid \theta=m, F)=0$, and sends $Q_n^{[m]}$ to server $n$. Server $n$ knows only $Q_n^{[m]}$, $G$ and its own stored symbols $W_{1n},W_{2n}$ (it does not know $F$, $\theta$, the other queries, or any other server's data), and replies with
$$A_n^{[m]} = V_{1n}\,W_{1n} + V_{2n}\,W_{2n},$$
where the matrices $V_{1n},V_{2n}$ over $\mathbb{F}_q$, of size $\ell_n \times (L/2)$, and their number of rows $\ell_n \geq 0$ are determined by $(Q_n^{[m]},G)$ alone (in particular they do not depend on the file contents, on $\theta$ or on $F$ beyond $Q_n^{[m]}$). Thus every answer is a vector of $\mathbb{F}_q$-linear combinations of that server's own stored symbols.

The scheme must satisfy:
(i) zero-error correctness: for each $m\in\{1,2\}$,
$$H(W_m \mid A_1^{[m]},\dots,A_N^{[m]}, Q_1^{[m]},\dots,Q_N^{[m]}, F, G) = 0;$$
(ii) privacy against any two colluding servers, taking into account that $G$ is public: for all distinct $n_1,n_2$ the joint distribution of $(Q_{n_1}^{[m]}, Q_{n_2}^{[m]}, G)$ is identical for $m=1$ and $m=2$, equivalently $I(\theta; Q_{n_1}^{[\theta]}, Q_{n_2}^{[\theta]}, G)=0$.

Upload cost is ignored. The download cost $D$ is the worst-case total number of $q$-ary symbols downloaded from all $N$ servers, i.e. the maximum of $\sum_{n=1}^N \ell_n$ over all realizations of $(\theta,F,G,W_1,W_2)$ (the answer lengths depend only on the queries and $G$). The rate is $L/D$.

Determine, as a closed-form rational function of $N$, the supremum of the rate over all such linear schemes (over all $L$, all $q$, and all linear $(N,2)$-MDS storage codes).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\frac{N^2-N}{N^2+2N-4}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle \frac{N}{N+3}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The final answer \(N/(N+3)\) is not mathematically equivalent to the reference \((N^2-N)/(N^2+2N-4)\) for \(N\ge4\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

First, \(G\) gives no advantage: since queries are independent of \(G\), fixing a realization \(g\) attaining the worst-case download leaves a valid scheme with the same \(D\) and the same pairwise query distributions. Thus we may set \(G\) constant.

We are then in the standard \(M\)-message, \((N,K)\)-MDS, \(T\)-colluding PIR setting with only user-private randomness. For \(K+T\le N\), its capacity is
\[
C=\left(\sum_{i=0}^{M-1}\left(\frac{K+T-1}{N}\right)^i\right)^{-1}.
\]
The converse holds for all schemes, and the achievability is by linear schemes; the worst-case download definition has the same supremum by the usual finite blow-up/permutation symmetrization of the query distribution.

Here \(M=2\), \(K=2\), \(T=2\), so \(K+T-1=3\). Hence
\[
C=\left(1+\frac{3}{N}\right)^{-1}
=\frac{N}{N+3}.
\]

\[
\boxed{\displaystyle \frac{N}{N+3}}
\]

</details>

---

<a id="problem-375"></a>
## Problem `375` (Error #88) — `cs.IT` · `exact_symbolic`

- **来源论文**：[Reconstruction of Sequences Distorted by Two Insertions](https://arxiv.org/abs/2302.09798) (`2302.09798v1` · 分类 `cs.IT, math.CO, math.IT` · 批次 `qa_ma23`)
- **原文定位**：`Based on the paper's determination of the optimal redundancy of binary two-insertion reconstruction codes. Corollary cor_n5(ii) in Section III shows that for 6<N<=n+3 such codes coincide with single-insertion correcting codes, so Proposition prop_summary1 forces redundancy log_2(n)+Theta(1) there. Theorem thm_construction1 in Section IV builds an explicit (n,n+4;B^{I(2)})-reconstruction code inside R(n,3,P/3) with inversion-number and weight-parity constraints, achieving redundancy log_2(P+1)+2=log_2log_2(n)+O(1) at P=3*ceil(log_2 n)+12, using the classification of pairs whose 2-insertion balls intersect in n+4 or n+5 words. The closing summary theorem of Section V records the resulting threshold at N=n+4.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `81.1 min (4868s)` · 轮数 `1` · Shell/Python/Sage 命令 `60` 次 · Output Tokens `207,992` · [下载完整沙盒轨迹 (`traces/problem_0375.jsonl.gz`)](../../traces/problem_0375.jsonl.gz)

### 完整题面 (Problem Statement)

For an integer $n\ge 1$ and a binary word $x\in\{0,1\}^n$, let $I_2(x)\subseteq\{0,1\}^{n+2}$ denote the set of all binary words of length $n+2$ that contain $x$ as a subsequence; these are exactly the possible outputs of a channel that inserts two symbols into $x$.

For a code $C\subseteq\{0,1\}^n$ with $|C|\ge 2$, its redundancy is $n-\log_2|C|$. For an integer $N\ge 1$, call $C$ an $N$-read reconstruction code (for the two-insertion channel) if $|I_2(x)\cap I_2(y)|<N$ for all distinct $x,y\in C$; equivalently, every codeword of $C$ is uniquely determined by any $N$ distinct outputs of the channel. Define
$$\rho(n,N)=\min\{\,n-\log_2|C| \;:\; C\subseteq\{0,1\}^n,\ |C|\ge 2,\ C \text{ is an } N\text{-read reconstruction code}\,\},$$
with the conventions that $\rho(n,N)=+\infty$ if no such code exists, and $\rho(n,0)=+\infty$. Since an $N$-read reconstruction code is also an $N'$-read reconstruction code for every integer $N'>N$, the function $N\mapsto\rho(n,N)$ is non-increasing.

Determine the exact number of reads at which the optimal redundancy first drops to the order of $\log_2\log_2 n$. Precisely, find the function $f$, defined for all sufficiently large integers $n$ and taking positive integer values, that is characterized by the following two conditions: there exist constants $C_0>0$, $c_0>0$ and an integer $n_0$ such that for every $n\ge n_0$,

(a) $\rho\big(n,f(n)\big)\le \log_2\log_2 n + C_0$, and

(b) $\rho\big(n,f(n)-1\big)\ge c_0\log_2 n$.

These two conditions determine $f(n)$ uniquely for all sufficiently large $n$ (independently of the particular admissible constants $C_0,c_0$). Give $f(n)$ as an explicit closed-form expression in $n$, valid for all sufficiently large $n$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
n+4
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
f(n)=2n+5
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(f(n)=2n+5\), which does not match the authoritative reference \(f(n)=n+4\) for sufficiently large \(n\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\Delta(x,y)=\{i:x_i\ne y_i\}\).

**Overlap Formula**

A direct inspection of the two deletion embeddings gives:

- If \(\operatorname{LCS}(x,y)<n-2\), the two-insertion balls are disjoint.
- If \(\operatorname{LCS}(x,y)=n-2\), then
  \[
  |I_2(x)\cap I_2(y)|\le 6.
  \]
- If \(\operatorname{LCS}(x,y)=n-1\), then
  \[
  |I_2(x)\cap I_2(y)|=
  \begin{cases}
  2n+4,&\text{if }\Delta(x,y)\text{ is a nonempty interval and }x|_{\Delta(x,y)}\text{ alternates},\\
  n+3+\varepsilon,&\varepsilon\in\{0,1,2\},\text{ otherwise}.
  \end{cases}
  \]

Indeed, for a binary word of length \(m\), \(|I_1|=m+2\). When the alternating-block condition holds there are two common words in \(I_1(x)\cap I_1(y)\), whose one-insertion balls overlap in two words, giving
\[
2(n+3)-2=2n+4.
\]
When it fails there is at most one such intermediate word and at most two supersequences with no coordinate retained for both \(x\) and \(y\). The case \(\operatorname{LCS}=n-2\) follows by considering the six possible interleavings of the two coordinates deleted from each side.

Consequently, for every \(n\ge2\),
\[
M(n):=\max_{x\ne y}|I_2(x)\cap I_2(y)|=2n+4. \tag{1}
\]

**The Critical Code Size**

Put
\[
u_i=x_i\oplus(i\bmod 2).
\]
Under this length-preserving bijection, the maximal-overlap condition in (1) becomes the condition that \(x,y\) differ on a nonempty interval on which \(u(x)\) is constant.

Let \(G_n\) be the graph joining such pairs. At \(N=M(n)\), an admissible code is exactly an independent set of \(G_n\).

A weighted shadow lemma for this graph states that, with
\[
\mathcal C_j=\{u(x):x\in C,\ |u(x)|=j\},
\]
there is an absolute constant \(K\) such that
\[
\sum_{j=0}^n\frac{|\mathcal C_j|}{\sqrt{\binom nj}}
 \le K\sqrt{\binom n{\lfloor n/2\rfloor}}. \tag{2}
\]
It follows from prefix splitting:
\[
0u\text{ is adjacent to }1v
\quad\Longleftrightarrow\quad
u=0^r z,\ v=1^r z
\]
for some \(r\ge0\). Applying the corresponding recurrence at successive prefixes and using Pascal’s identity gives (2).

Since \(\binom nj\le B_n:=\binom n{\lfloor n/2\rfloor}\), (2) yields
\[
|C|\le K B_n.
\]
The reverse order-of-magnitude bound is immediate: all words with
\[
|u(x)|=\lfloor n/2\rfloor
\]
form an independent set of size \(B_n\), because changing a nonempty constant interval changes \(|u|\). Hence
\[
B_n\le \alpha(G_n)\le K B_n,
\]
and therefore
\[
\rho(n,2n+4)
 =n-\log_2\alpha(G_n)
 =\frac12\log_2 n+O(1). \tag{3}
\]

At \(N=2n+5\), (1) shows that the entire cube is a code, so
\[
\rho(n,2n+5)=0. \tag{4}
\]

For \(N\le2n+4\), monotonicity and (3) give
\[
\rho(n,N)\ge \rho(n,2n+4)=\frac12\log_2 n+O(1),
\]
so condition (a) cannot hold. Equation (4) gives condition (a) at \(2n+5\), while (3) gives condition (b) at \(2n+4\). For \(N>2n+5\), the redundancy is already \(0\), so condition (b) fails at \(N-1\).

Thus the required threshold function, for every sufficiently large \(n\), is

\[
\boxed{f(n)=2n+5}.
\]

</details>

---

<a id="problem-423"></a>
## Problem `423` (Error #102) — `cs.IT` · `exact_symbolic`

- **来源论文**：[Characterizing the Optimal Memory-Rate Tradeoff in Secure Coded Caching for Small Buffer or Small Rate](https://arxiv.org/abs/2504.19601) (`2504.19601v1` · 分类 `cs.IT, math.IT` · 批次 `qa_ma23`)
- **原文定位**：`The question targets Theorem 4 (Section III), characterizing the optimal secure memory-rate tradeoff for N=2 files, K>=3 users, and small cache sizes M in [1, K/(K-1)], namely R*_S(M) = (K(K-1)-(K-1)(K-2)M)/2. The matching converse (Section V-C and Appendix G) uses user-index symmetry together with submodularity of entropy, correctness and security to establish (K-1)(K-2)M + 2R >= K(K-1). Achievability comes from memory sharing between the M=1 scheme of Theorem 1 (rate K-1) and the t=1 instance of Theorem 3, which gives the point (K/(K-1), K/2). Section II supplies the correctness, security and achievability definitions used in the question.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `193.5 min (11611s)` · 轮数 `1` · Shell/Python/Sage 命令 `50` 次 · Output Tokens `527,778` · [下载完整沙盒轨迹 (`traces/problem_0423.jsonl.gz`)](../../traces/problem_0423.jsonl.gz)

### 完整题面 (Problem Statement)

Consider the following secure coded caching system. A server holds N = 2 independent files W_1, W_2, each consisting of F i.i.d. symbols uniformly distributed over a finite field F_q (q any prime power). There are K >= 3 users. The server generates randomness S, independent of the files, consisting of any finite number of i.i.d. uniform symbols over F_q.

Placement phase (before demands are known): user k stores Z_k = phi_k(W_1, W_2, S), a vector of at most M*F symbols over F_q, where M >= 0 is the cache size (measured in file units); phi_k is an arbitrary (not necessarily linear) function and cannot depend on the demands.

Delivery phase: each user k requests a file index d_k in {1,2}. For every demand vector (d_1,...,d_K), the server broadcasts a single signal X_{(d_1,...,d_K)} = psi_{(d_1,...,d_K)}(W_1, W_2, S) consisting of at most R*F symbols over F_q, where R >= 0 is the worst-case delivery rate (measured in file units).

A scheme must satisfy, for every demand vector and every user k:
(i) Correctness: H(W_{d_k} | Z_k, X_{(d_1,...,d_K)}) = 0.
(ii) Security: I(W_{j} ; Z_k, X_{(d_1,...,d_K)}) = 0 for the index j != d_k (i.e., each user learns nothing about the file it did not request).

The pair (M,R) is securely achievable if for all sufficiently large F there exist q, S, and functions {phi_k}, {psi_{(d_1,...,d_K)}} meeting (i) and (ii) with these cache and signal sizes. Define R*(M) = inf{ R : (M,R) is securely achievable }.

For N = 2 files, arbitrary K >= 3 users, and cache size M in the closed interval [1, K/(K-1)], determine the exact value of R*(M) as a closed-form expression in K and M.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\frac{K(K-1)-(K-1)(K-2)M}{2}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
R^*(M)=K-M\qquad\text{for }1\le M\le\frac{K}{K-1}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer \(K-M\) is not equivalent to the reference \(\frac{K(K-1)-(K-1)(K-2)M}{2}\) for arbitrary \(K\ge3\). They agree when \(K=3\) or \(M=1\), but differ for \(K\ge4\) and \(M>1\) in the specified interval.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

The achievable side is rigorous: the endpoints \((1,K-1)\) and \((K-1,1)\) are constructible, so memory sharing gives
\[
R^*(M)\le K-M.
\]
At \(M=1\), exhaustive linear checks for \(K=3,4\) and the full Shannon relaxation for \(K=3\) also support \(R^*=K-1\). For \(K=3\), the Shannon relaxation gives \(R^*(M)\ge 3-M\) throughout \([1,\tfrac32]\).

I was unable to establish the corresponding converse for arbitrary nonlinear schemes and all \(K\ge4\), so the following remains a best-supported conjecture rather than a completed proof:
\[
\boxed{R^*(M)=K-M\qquad\text{for }1\le M\le\frac{K}{K-1}.}
\]

</details>

---

<a id="problem-495"></a>
## Problem `495` (Error #121) — `cs.IT` · `exact_scalar`

- **来源论文**：[Demand Private Coded Caching: the Two-File Case](https://arxiv.org/abs/2404.06884) (`2404.06884v1` · 分类 `cs.IT, math.IT` · 批次 `qa_ma23`)
- **原文定位**：`The question targets Corollary 2, the exact memory-rate tradeoff for the demand-private problem with 2 files and 3 users, proved by combining the new virtual-user achievable scheme of Theorem 1 (Lemma 1, built by swapping cache contents and delivery signals of the GRK restricted-demand scheme) with the new converse of Theorem 2. At M=1/2 the optimum lies on the segment joining the newly achievable points (1/4,3/2) and (2/3,1) from Theorem 1 with r=3,2, and matches the new converse 6M+5R>=9 (Theorem 2, k=K=3, second inequality), giving 6/5; Appendix pfCoro2 lists these corner points and bounds.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_no_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `76.6 min (4593s)` · 轮数 `1` · Shell/Python/Sage 命令 `21` 次 · Output Tokens `184,484` · [下载完整沙盒轨迹 (`traces/problem_0495.jsonl.gz`)](../../traces/problem_0495.jsonl.gz)

### 完整题面 (Problem Statement)

A server holds $N=2$ independent files $W_0,W_1$, each uniform on $\{0,1\}^F$, and is connected by an error-free shared broadcast link to $K=3$ users indexed by $k\in\{0,1,2\}$; user $k$ has a cache of $MF$ bits. The server generates a random variable $P$, independent of the files and of the demands, which is unknown to every user. In the placement phase user $k$ stores $Z_k=\phi_k(W_0,W_1,P)$ with $H(Z_k)\le MF$; the functions $\phi_k$ are known to all users. In the delivery phase the demands $D_0,D_1,D_2$ are i.i.d. uniform on $\{0,1\}$ and independent of $(W_0,W_1,P)$; user $k$ sends $D_k$ to the server over a private link, and for $\boldsymbol{D}=(D_0,D_1,D_2)$ the server broadcasts one signal $X_{\boldsymbol{D}}=\psi(W_0,W_1,\boldsymbol{D},P)$ with $H(X_{\boldsymbol{D}})\le RF$ to all users. The scheme must satisfy correctness, $H(W_{D_k}\mid Z_k,X_{\boldsymbol{D}},D_k)=0$ for every $k$, and demand privacy, $I(D_{\{0,1,2\}\setminus\{k\}};X_{\boldsymbol{D}},Z_k,D_k)=0$ for every $k$. A pair $(M,R)$ is achievable if such placement and delivery functions exist for arbitrarily large $F$, and $R^{*}(M)=\inf\{R:(M,R)\text{ achievable}\}$. Determine the exact value of $R^{*}(M)$ at $M=\tfrac{1}{2}$, expressed as a reduced fraction.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\frac{6}{5}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\frac{3}{2}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final answer is \(\frac{3}{2}\), which does not equal the authoritative reference answer \(\frac{6}{5}\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

I’ll use the interpretation of the displayed correctness condition with \(\boldsymbol D\) random: the decoder may depend on \(D_k\), but not on \(D_{-k}\).

Let \(C\subset\{1,\dots,F\}\) consist of the first \(F/4\) coordinates of each file. Every user caches \(W_0[C]\) and \(W_1[C]\), using \(2(F/4)=F/2\) bits.

For each demand vector, send two equal-sized blocks. Put the uncached part of \(W_0\) in block 0 if at least one user requests \(W_0\); otherwise put independent uniform padding there. Do the analogous operation for \(W_1\) in block 1. Each user knows which block to read from its own demand, and each block has \(3F/4\) uniformly distributed bits independent of every cache. Thus all conditional laws required by demand privacy agree, while
\[
H(X_{\boldsymbol D})=\frac{3F}{4}+\frac{3F}{4}=\frac{3F}{2}.
\]
Hence \(R^*(1/2)\le 3/2\).

For the converse, the fixed decoder implied by conditioning on \(D_k\) alone gives the following constraint: with decoder estimates
\[
\widehat W_{k,a}(X_{\boldsymbol D},Z_k),
\]
privacy makes the conditional output law \(\Pr[X_{\boldsymbol D}\mid W_a,Z_k]\) independent of \(D_{-k}\). Comparing the four demand vectors with \(D_k=a\), and then using the two-user transitions \(000\to001\to011\), yields
\[
H(X_{\boldsymbol D})\ \ge\ H(W_0,W_1\mid Z_k)
\qquad(k=0,1,2).
\]
Consequently,
\[
R F\ge H(W_0,W_1)-H(Z_k)\ge 2F-\frac F2=\frac{3F}{2}.
\]
The placement above meets this bound, so the requested reduced fraction is
\[
\boxed{\frac{3}{2}}.
\]

</details>

---

<a id="problem-551"></a>
## Problem `551` (Error #140) — `cs.IT` · `tuple`

- **来源论文**：[Information Bottleneck Revisited: Posterior Probability Perspective with Optimal Transport](https://arxiv.org/abs/2308.11296) (`2308.11296v1` · 分类 `cs.IT, math.IT` · 批次 `hard42_new`)
- **原文定位**：`Section IV (Generalized Alternating Sinkhorn Algorithm), Parts A-C: the closed-form primal updates obtained from the first-order conditions of the IB-OT Lagrangian (Lagrangian_used) of Section III; Part C equation (rj) for tilde{r}_j together with eta = zeta log(sum_j tilde{r}_j) and r_j = tilde{r}_j exp(-eta/zeta)`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `7.1 min (426s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `25,813` · [下载完整沙盒轨迹 (`traces/problem_0551.jsonl.gz`)](../../traces/problem_0551.jsonl.gz)

### 完整题面 (Problem Statement)

Use natural logarithms throughout. Fix positive integers M, N, K and given data p_i>0 (i=1..M) with sum_i p_i=1, s_{ki}>=0 with sum_{k=1}^K s_{ki}=1 for every i, q_k=sum_i s_{ki}p_i, and a constant \hat{I}. Consider the IB-OT program in the primal variables w in R^{M x N}_{>=0} (posterior w_{ij}=P_{X|T}(x_i|t_j)), r in R^N_{>0}, z in R^{K x N}_{>0}:

minimize  sum_{i=1}^M sum_{j=1}^N w_{ij} r_j log w_{ij}
subject to
  sum_{j=1}^N w_{ij} r_j = p_i            (for all i),
  sum_{i=1}^M w_{ij} r_j = r_j            (for all j),
  sum_{j=1}^N r_j = 1,
  sum_{i=1}^M w_{ij} r_j s_{ki} = z_{kj}   (for all k,j),
  sum_{j=1}^N [ sum_{k=1}^K sum_{i=1}^M w_{ij} s_{ki} r_j log z_{kj} - r_j log r_j ] >= \hat{I}.

Form the Lagrangian L(w,r,z; alpha,beta,lambda,eta,zeta) by adding to the objective, for each equality constraint written as (left-hand side - right-hand side), the term (multiplier)*(left-hand side - right-hand side), with multipliers alpha_i for the first family, beta_j for the second, eta for sum_j r_j - 1, and lambda_{kj} for the third family; and by adding -zeta*(left-hand side - right-hand side) for the last inequality, with zeta>0. Assume lambda_{kj}<0 and zeta>0 so that each block subproblem has a finite minimizer.

Compute in closed form the exact minimizer of L over each primal block, holding the other two primal blocks and all multipliers fixed:
(a) w*_{ij}, as an explicit exponential expression in alpha_i, beta_j, (lambda_{kj})_k, zeta, (s_{ki})_k, (z_{kj})_k;
(b) z*_{kj} as an explicit expression in w, r, lambda_{kj}, zeta, s, and the value that lambda_{kj} must then take if z*_{kj} is to coincide with sum_i s_{ki} w_{ij} r_j;
(c) r*_j with the multiplier eta eliminated by the normalization sum_j r*_j = 1: give both eta and r*_j explicitly in terms of w, z, alpha, beta, lambda, zeta, s, as a normalized exponential (state the unnormalized quantity and the normalization).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(a) w*_{ij} = exp(-1 - alpha_i - beta_j - sum_{k=1}^K s_{ki} lambda_{kj} + zeta * sum_{k=1}^K s_{ki} log z_{kj}) = phi_i * Lambda_{ij} * psi_j, where phi_i = exp(-alpha_i - 1/2), psi_j = exp(-beta_j - 1/2), Lambda_{ij} = exp(-sum_{k=1}^K s_{ki}(lambda_{kj} - zeta log z_{kj})).  (b) z*_{kj} = -zeta * (sum_{i=1}^M s_{ki} w_{ij} r_j) / lambda_{kj}; consistency z*_{kj} = sum_i s_{ki} w_{ij} r_j forces lambda_{kj} = -zeta and z_{kj} = sum_{i=1}^M s_{ki} w_{ij} r_j.  (c) With D_j = sum_{i=1}^M ( w_{ij} log w_{ij} - zeta sum_{k=1}^K s_{ki} w_{ij} log z_{kj} + alpha_i w_{ij} + beta_j w_{ij} + sum_{k=1}^K s_{ki} w_{ij} lambda_{kj} - beta_j ), set tilde{r}_j = exp(-(1/zeta) D_j - 1); then eta = zeta log(sum_{j=1}^N tilde{r}_j) and r*_j = tilde{r}_j exp(-eta/zeta) = tilde{r}_j / sum_{j'=1}^N tilde{r}_{j'} = exp(-D_j/zeta) / sum_{j'=1}^N exp(-D_{j'}/zeta).
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{aligned}
A_{kj}&:=\sum_{i=1}^M s_{ki}w_{ij}r_j,\\[1mm]
w^*_{ij}
&=\exp\!\left(
-1-\alpha_i-\beta_j-\sum_{k=1}^K\lambda_{kj}s_{ki}
+\zeta\sum_{k=1}^K s_{ki}\log z_{kj}
\right),\\[2mm]
z^*_{kj}
&=-\frac{\zeta}{\lambda_{kj}}\,A_{kj}
=\frac{\zeta}{-\lambda_{kj}}\sum_{i=1}^M s_{ki}w_{ij}r_j,
\qquad
z^*_{kj}=A_{kj}\Rightarrow \lambda_{kj}=-\zeta,\\[2mm]
D_j:={}&
\sum_{i=1}^M w_{ij}\log w_{ij}
+\sum_{i=1}^M \alpha_i w_{ij}
+\beta_j\!\left(\sum_{i=1}^M w_{ij}-1\right)\\
&+\sum_{k=1}^K\sum_{i=1}^M
s_{ki}w_{ij}\bigl(\lambda_{kj}-\zeta\log z_{kj}\bigr),\\[2mm]
r_j(\eta)
&=\exp\!\left(-1-\frac{D_j+\eta}{\zeta}\right),\\[1mm]
U_j&:=\exp\!\left(-\frac{D_j}{\zeta}\right),
\qquad
R:=\sum_{\ell=1}^N U_\ell,\\[1mm]
r^*_j&=\frac{U_j}{R}
=\frac{\exp(-D_j/\zeta)}
{\sum_{\ell=1}^N\exp(-D_\ell/\zeta)},
\qquad
\eta=\zeta\bigl(\log R-1\bigr).
\end{aligned}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> Parts (a) and (b) match. In part (c), the reference places −β_j inside the sum over i, contributing −Mβ_j, while the model contributes only −β_j. Thus the stated D_j, and consequently η and r*_j, do not generally match the authoritative reference.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Writing the Lagrangian with the signs specified, the block derivatives give the following. (For the \(z\)-block, assume \(A_{kj}>0\); otherwise the infimum on \(z_{kj}>0\) is not attained.)

\[
\boxed{
\begin{aligned}
A_{kj}&:=\sum_{i=1}^M s_{ki}w_{ij}r_j,\\[1mm]
w^*_{ij}
&=\exp\!\left(
-1-\alpha_i-\beta_j-\sum_{k=1}^K\lambda_{kj}s_{ki}
+\zeta\sum_{k=1}^K s_{ki}\log z_{kj}
\right),\\[2mm]
z^*_{kj}
&=-\frac{\zeta}{\lambda_{kj}}\,A_{kj}
=\frac{\zeta}{-\lambda_{kj}}\sum_{i=1}^M s_{ki}w_{ij}r_j,
\qquad
z^*_{kj}=A_{kj}\Rightarrow \lambda_{kj}=-\zeta,\\[2mm]
D_j:={}&
\sum_{i=1}^M w_{ij}\log w_{ij}
+\sum_{i=1}^M \alpha_i w_{ij}
+\beta_j\!\left(\sum_{i=1}^M w_{ij}-1\right)\\
&+\sum_{k=1}^K\sum_{i=1}^M
s_{ki}w_{ij}\bigl(\lambda_{kj}-\zeta\log z_{kj}\bigr),\\[2mm]
r_j(\eta)
&=\exp\!\left(-1-\frac{D_j+\eta}{\zeta}\right),\\[1mm]
U_j&:=\exp\!\left(-\frac{D_j}{\zeta}\right),
\qquad
R:=\sum_{\ell=1}^N U_\ell,\\[1mm]
r^*_j&=\frac{U_j}{R}
=\frac{\exp(-D_j/\zeta)}
{\sum_{\ell=1}^N\exp(-D_\ell/\zeta)},
\qquad
\eta=\zeta\bigl(\log R-1\bigr).
\end{aligned}
}
\]

</details>

---

<a id="problem-598"></a>
## Problem `598` (Error #154) — `cs.IT` · `ordered_tuple`

- **来源论文**：[Demand Private Coded Caching: Small Cache Size](https://arxiv.org/abs/2504.18242) (`2504.18242v1` · 分类 `cs.IT, math.IT` · 批次 `qa_extract17`)
- **原文定位**：`The question targets Theorem \ref{Theop2}, equation \eqref{cor2} (Section main_E, proved in Appendix pfCoro2), which gives the first complete optimal memory-rate tradeoff for the demand-private problem with N=2 files and K=3 users: the maximum of five affine functions. Its proof combines the new converse bounds 6M+5R>=9 (Theorem con0) and 5M+6R>=9 (Lemma con1), the (2,2) bound 3M+3R>=5, cut-set bounds, the new virtual-user scheme (Theorem achD) and the GRK scheme, yielding corner points (0,2), (1/4,3/2), (2/3,1), (1,2/3), (3/2,1/4), (2,0). The four interior breakpoints are exactly the requested slope-change locations.`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `41.8 min (2505s)` · 轮数 `1` · Shell/Python/Sage 命令 `8` 次 · Output Tokens `121,537` · [下载完整沙盒轨迹 (`traces/problem_0598.jsonl.gz`)](../../traces/problem_0598.jsonl.gz)

### 完整题面 (Problem Statement)

A server holds two independent files $W_0,W_1$, each uniformly distributed on $\{0,1\}^F$. There are three users, indexed $k\in\{0,1,2\}$. In the placement phase the server generates randomness $P$ independent of the files and stores $Z_k=\phi_k(W_0,W_1,P)$ in user $k$'s cache; the maps $\phi_0,\phi_1,\phi_2$ are known to all users, while $P$ is unknown to every user. In the delivery phase the demands $D_0,D_1,D_2$ are i.i.d. uniform on $\{0,1\}$ and independent of $(W_0,W_1,P)$; each user $k$ sends $D_k$ to the server over a private link, and the server broadcasts one signal $X=\psi(W_0,W_1,D_0,D_1,D_2,P)$ to all three users. Writing $\boldsymbol{D}=(D_0,D_1,D_2)$, the scheme must satisfy for every $k$: (correctness) $H(W_{D_k}\mid Z_k,X,D_k)=0$, and (demand privacy) $I(D_{\{0,1,2\}\setminus\{k\}};X,Z_k,D_k)=0$. Users do not collude and are never given the files. A pair $(M,R)$ is called achievable if for every $\varepsilon>0$ there exist a file size $F$ and such a scheme in which every cache has at most $(M+\varepsilon)F$ bits and the broadcast signal has at most $(R+\varepsilon)F$ bits. For $M\in[0,2]$ define $R^{*}(M)=\inf\{R:(M,R)\text{ is achievable}\}$. The function $R^{*}$ is convex and piecewise linear on $[0,2]$. Determine all values of $M$ in the open interval $(0,2)$ at which the slope of $R^{*}$ changes, and report them as a tuple of exact rational numbers in strictly increasing order.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
(\frac{1}{4},\frac{2}{3},1,\frac{3}{2})
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\left(\frac13,\frac43\right)
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The model’s final tuple \((\frac13,\frac43)\) does not match the ground-truth tuple \((\frac14,\frac23,1,\frac32)\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(A=W_0,B=W_1\). The tradeoff I obtain is

\[
R^*(M)=
\begin{cases}
2-2M, & 0\le M\le \frac13,\\[1mm]
\frac53-M, & \frac13\le M\le \frac43,\\[1mm]
1-\frac M2, & \frac43\le M\le 2.
\end{cases}
\]

**Achievability.** Besides the trivial points \((0,2)\) and \((2,0)\):

- At \(M=\frac13,R=\frac43\), split each file into three blocks \(A_0,A_1,A_2\) and \(B_0,B_1,B_2\), and store \(Z_k=A_k\oplus B_k\). For a mixed demand, for each file \(C\), if \(U_C\) is its set of demanders, broadcast a basis of the 2-dimensional subspace
  \[
  \{(c_0,c_1,c_2):\sum_{i\in U_C}c_i=0\},
  \]
  for both files. For a homogeneous demand, broadcast all blocks of the requested file plus one parity block of the other file. Every cache has one block, every broadcast has four blocks, and each \(X\) is independent of each individual cache, so privacy holds.

- At \(M=\frac43,R=\frac13\), store at user \(k\) all \(A_i,B_i\) with \(i\ne k\). Broadcast
  \[
  X=\bigoplus_{k=0}^2 W_{D_k,k}.
  \]
  User \(k\) knows all terms except \(W_{D_k,k}\), so correctness and privacy are immediate.

Time-sharing these points gives the above piecewise-linear upper bound.

**Converse.** Two elementary bounds give \(R\ge 2-2M\) and \(R\ge 1-M/2\). The remaining middle bound is a symmetrized Shannon-entropy LP converse: after time-sharing over user permutations and file swaps, the cache entropies may be averaged, and the LP dual for \(H(X_{000})+\frac13\sum_k H(Z_k)\) has value \(5/3\), yielding
\[
R+M\ge \frac53.
\]
Thus
\[
R^*(M)\ge \max\left\{2-2M,\frac53-M,1-\frac M2\right\},
\]
matching the achievability curve.

Hence the slopes are \(-2\), \(-1\), and \(-\frac12\), so the slope changes in \((0,2)\) at

\[
\boxed{\left(\frac13,\frac43\right)}.
\]

</details>

---

<a id="problem-636"></a>
## Problem `636` (Error #165) — `cs.IT` · `formula`

- **来源论文**：[Derivatives of entropy and the MMSE conjecture](https://arxiv.org/abs/2311.04831) (`2311.04831v1` · 分类 `cs.IT, math.IT, math.PR` · 批次 `hard42_new`)
- **原文定位**：`Theorem \ref{Main4} (Section 1.3, formula \eqref{formRn}) proved in Section 4.2 via Lemmas \ref{L1}, \ref{deg2}, \ref{P1}, \ref{P2}, \ref{P4}, \ref{an}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `10.5 min (629s)` · 轮数 `1` · Shell/Python/Sage 命令 `2` 次 · Output Tokens `37,623` · [下载完整沙盒轨迹 (`traces/problem_0636.jsonl.gz`)](../../traces/problem_0636.jsonl.gz)

### 完整题面 (Problem Statement)

Work with the following conventions (all as in the paper). Let $E$ be the real vector space of polynomials in the commuting indeterminates $T_1,T_2,T_3,\ldots$, and define linear operators on monomials $T_{\alpha_1}\cdots T_{\alpha_j}$ (all $\alpha_i\ge 1$, $j\ge 1$) by
$$D(T_{\alpha_1}\cdots T_{\alpha_j})=\sum_{k=1}^{j}T_{\alpha_1}\cdots T_{\alpha_k+1}\cdots T_{\alpha_j},\qquad D_2(T_{\alpha_1}\cdots T_{\alpha_j})=\sum_{k=1}^{j}T_{\alpha_1}\cdots T_{\alpha_k+2}\cdots T_{\alpha_j},$$
$$L=\tfrac12\left(D^2-D_2\right),\qquad H(T_{\alpha_1}\cdots T_{\alpha_j})=-\frac12\sum_{k=1}^{j}\sum_{l=1}^{\alpha_k-1}\binom{\alpha_k}{l}\,T_{1+l}T_{1+\alpha_k-l}\prod_{i\neq k}T_{\alpha_i}.$$
Define polynomials $R_n$ by $R_2=0$ and, for every integer $n\ge 2$,
$$R_{n+1}=A_n+L(R_n)+H(R_n),\qquad A_n=-\sum_{k=1}^{n-1}\binom{n}{k}T_{1+k}T_{1+n-k}T_n.$$
(These are exactly the polynomials occurring in $\mmse^{(n)}(X,0)=-K_{n+1}(X)^2-R_n(K_2(X),\ldots,K_n(X))$, where $K_i(X)$ are the cumulants of $X$ and $\mmse(X,s)=\mathbb{E}[(X-\mathbb{E}[X\mid \sqrt{s}X+N])^2]$.)

For every integer $n\ge 8$ there are unique $c_n\in\mathbb{R}$ and $a_n,b_n\in\mathbb{Z}[T_2,\ldots,T_{n-1}]$ such that $R_{n+1}=c_n\,T_2T_n^2+a_n\,T_n+b_n$ (i.e. $c_nT_2T_n^2$ collects all monomials containing $T_n$ twice, $a_nT_n$ all monomials containing $T_n$ exactly once, and $b_n$ all monomials with no $T_n$).

Determine $c_n$ in closed form as a function of $n$, and determine $a_n$ in closed form, separately for $n=2m$ and $n=2m+1$ with $m\ge 4$. The answer must be an explicit polynomial expression in the variables $T_3,T_4,\ldots$ with explicit binomial-coefficient weights (no recursions, no unevaluated coefficient symbols, and no case-by-case list).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
c_n=-n(n+1);\quad a_{2m}=-(2m+1)\binom{2m}{m}T_{m+1}^2-(4m+2)\sum_{k=3}^{m}\binom{2m}{k-1}T_{2m+2-k}T_k;\quad a_{2m+1}=-2m\binom{2m}{m}T_{m+2}T_{m+1}-4(m+1)\sum_{k=3}^{m}\binom{2m+1}{k-1}T_{2m+3-k}T_k
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{gathered}
c_n=-n(n+1)\qquad(n\ge8),\\[2mm]
a_{2m}
=-2\sum_{i=3}^{m} i\binom{2m+1}{i}\,T_iT_{2m+2-i}
-(m+1)\binom{2m+1}{m+1}T_{m+1}^2
\qquad(m\ge4),\\[2mm]
a_{2m+1}
=-2\sum_{i=3}^{m+1} i\binom{2m+2}{i}\,T_iT_{2m+3-i}
\qquad(m\ge4).
\end{gathered}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The expressions for \(c_n\) and \(a_{2m}\) match the reference. For \(a_{2m+1}\), however, the model gives coefficient \(-2(m+1)\binom{2m+2}{m+1}\) for \(T_{m+1}T_{m+2}\), whereas the reference gives \(-2m\binom{2m}{m}\). These are not equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\gamma_s,\alpha_s\) denote the \(T_s^2\)- and \(T_s^1\)-parts of \(R_{s+1}\) relative to \(T_s\). The key observation is that \(L\) is the sum over pairs of distinct factors, while \(H\) never increases the largest index. Hence \(H(R_s)\) and the \(T_s\)-free part of \(R_s\) never contribute to the \(T_{s+1}\)-part of \(R_{s+1}\).

Starting from
\[
R_3=-2T_2^3,\qquad R_4=-12T_2T_3^2+6T_2^4,
\]
one gets
\[
R_5=-20T_2T_4^2-30T_3^2T_4+\text{terms without }T_4.
\]
For \(s\ge5\), if
\[
R_s=\gamma_{s-1}T_2T_{s-1}^2+\alpha_{s-1}T_{s-1}+(\text{no }T_{s-1}),
\]
then
\[
L(\gamma_{s-1}T_2T_{s-1}^2)
=\gamma_{s-1}T_2T_s^2+2\gamma_{s-1}T_3T_{s-1}T_s,
\]
\[
L(\alpha_{s-1}T_{s-1})=D(\alpha_{s-1})T_s,
\]
and
\[
A_s=-2sT_2T_s^2-\sum_{i=3}^{s-1}\binom{s}{i-1}T_iT_{s+2-i}T_s.
\]
Thus
\[
\gamma_s=\gamma_{s-1}-2s,
\]
giving
\[
\gamma_s=-s(s+1).
\]
Using an intentionally symmetric ordered-sum notation,
\[
\alpha_s=-\sum_{i=3}^{s-1}i\binom{s+1}{i}T_iT_{s+2-i}.
\]
Indeed the coefficients \(q_{s,i}=-i\binom{s+1}{i}\) satisfy the recurrence
\[
q_{s,i}=q_{s-1,i}+q_{s-1,i-1}-\binom{s}{i-1}
-s(s-1)(\mathbf 1_{i=3}+\mathbf 1_{i=s-1}),
\]
with the boundary identities following from \(s(s-1)=2\binom{s}{2}\). Combining the symmetric terms now gives the requested closed forms:

\[
\boxed{
\begin{gathered}
c_n=-n(n+1)\qquad(n\ge8),\\[2mm]
a_{2m}
=-2\sum_{i=3}^{m} i\binom{2m+1}{i}\,T_iT_{2m+2-i}
-(m+1)\binom{2m+1}{m+1}T_{m+1}^2
\qquad(m\ge4),\\[2mm]
a_{2m+1}
=-2\sum_{i=3}^{m+1} i\binom{2m+2}{i}\,T_iT_{2m+3-i}
\qquad(m\ge4).
\end{gathered}}
\]

</details>

---

<a id="problem-649"></a>
## Problem `649` (Error #170) — `cs.IT` · `formula`

- **来源论文**：[A Deep-Unfolding-Optimized Coordinate-Descent Data-Detector ASIC for mmWave Massive MIMO](https://arxiv.org/abs/2501.14861) (`2501.14861v1` · 分类 `cs.IT, eess.SP, math.IT` · 批次 `hard42_new`)
- **原文定位**：`Section II.D "Complexity Comparison" (\label{sec:complexity}), paragraph stating the GBCD ($L=2$) preprocessing and equalization multiplication counts; underlying operations: Algorithm 1 lines 6–14 (Gram, $\lambda_u$/SINR, $2\times2$ inverses) and 16–26 (MF, $\mathbf{v}$-update, residual update), with the updates of Sec. II.B.2 (eq. \label{eq:vfinal}) and Sec. II.B.3 (reciprocal SINR).`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `6.3 min (379s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `18,067` · [下载完整沙盒轨迹 (`traces/problem_0649.jsonl.gz`)](../../traces/problem_0649.jsonl.gz)

### 完整题面 (Problem Statement)

Consider the massive MU-MIMO uplink $\mathbf{y}=\mathbf{H}\mathbf{s}+\mathbf{n}$ with $\mathbf{H}\in\mathbb{C}^{B\times U}$, $U$ even, and the Gram-domain block coordinate descent (GBCD) detector with block size $L=2$ and $K$ outer iterations, specified as follows.

PREPROCESSING (done once per channel realization):
(i) Form $\mathbf{G}=\mathbf{H}^H\mathbf{H}$, computing only the upper-triangular entries including the diagonal; the strictly lower-triangular entries are obtained by conjugation at no multiplicative cost. The diagonal entries $G_{u,u}$ are real and positive.
(ii) For every $u=1,\dots,U$, form $\lambda_u=\sum_{i=1,i\neq u}^{U}|G_{u,i}|^2$ by explicitly evaluating each of the $U(U-1)$ squared magnitudes (no sharing of magnitude evaluations between different $u$), then evaluate $\mathrm{SINR}_u^{-1}=\lambda_u/|G_{u,u}|^2+N_0/(E_s|G_{u,u}|)$ directly from this expression, where $N_0$ and $E_s$ are given scalars and no ratio such as $N_0/E_s$ is available precomputed. All squared magnitudes $|G_{u,i}|^2$, $i\neq u$, are stored and may be reused later at zero cost.
(iii) Sort the UEs (cost ignored) and group them into $U/2$ blocks $\mathcal{A}_m$ of two UEs each. For each block, with $\mathbf{G}_{\mathcal{A}_m,\mathcal{A}_m}=\begin{pmatrix}a&c\\ c^*&b\end{pmatrix}$ ($a,b$ real, $c$ complex), compute $\mathbf{K}_m=(\mathbf{G}_{\mathcal{A}_m,\mathcal{A}_m})^{-1}$ as the adjugate matrix scaled by one reciprocal of the real determinant $ab-|c|^2$, reusing the stored $|c|^2$.

EQUALIZATION (done for each of the $T$ receive vectors of a coherence block): compute $\mathbf{y}^{\mathrm{MF}}=\mathbf{H}^H\mathbf{y}$, set $\mathbf{r}=\mathbf{y}^{\mathrm{MF}}$ and $\mathbf{z}^{(0)}=\mathbf{0}$; for $k=1,\dots,K$ and $m=1,\dots,U/2$ sequentially: $\mathbf{v}_{\mathcal{A}_m}=\mathbf{K}_m\mathbf{r}_{\mathcal{A}_m}+\mathbf{z}^{(k-1)}_{\mathcal{A}_m}$; $\mathbf{z}^{(k)}_{\mathcal{A}_m}=D(\mathbf{v}_{\mathcal{A}_m})$ with a denoiser $D$ whose cost is ignored; $\Delta\mathbf{z}=\mathbf{z}^{(k)}_{\mathcal{A}_m}-\mathbf{z}^{(k-1)}_{\mathcal{A}_m}$; $\mathbf{r}\leftarrow\mathbf{r}-\mathbf{G}_{\mathcal{A}_m}\Delta\mathbf{z}$, where $\mathbf{G}_{\mathcal{A}_m}$ is the $U\times 2$ submatrix of $\mathbf{G}$ formed by the two columns indexed by $\mathcal{A}_m$. In this stage every complex-scalar product is evaluated generically, i.e., no Hermitian or real-diagonal structure of $\mathbf{K}_m$ or $\mathbf{G}$ is exploited.

COUNTING CONVENTIONS: a product of two complex scalars costs 4 real multiplications; a complex scalar times a real scalar costs 2; a squared magnitude $|x|^2$ of a complex scalar costs 2; a real-times-real product, a real division, and a real reciprocal each cost 1; additions, subtractions, comparisons, conjugation, data movement, sorting, denoising, and LLR computation are free.

Give the exact total number of real-valued multiplications required to process one coherence block of $T$ receive vectors (preprocessing plus all $T$ equalizations), as a closed-form polynomial in $B$, $U$, $K$, $T$ for $L=2$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
2BU^2 + 2U^2 + 5U + T\,(4BU + 8KU + 4KU^2)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
2BU^{2}+2U^{2}+6U+4BUT+4KU^{2}T+8KUT
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer has a preprocessing term of \(6U\), while the ground truth has \(5U\). All other terms match, but the model’s total exceeds the reference by \(U\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(M=U/2\). The preprocessing costs are:

- Gram matrix:
  \[
  UB(2)+\frac{U(U-1)}2B(4)=2BU^2.
  \]
- Interference powers, with no sharing:
  \[
  2U(U-1).
  \]
- SINR inverses: since \(G_{u,u}>0\), each requires \(G_{u,u}^2\), \(\lambda_u/G_{u,u}^2\), \(E_sG_{u,u}\), and \(N_0/(E_sG_{u,u})\), totaling \(4U\).
- Block inverses: per block, \(ab\) costs \(1\), one reciprocal costs \(1\), and scaling the four adjugate entries costs \(1+1+2+2=6\). Thus:
  \[
  \frac U2(1+1+6)=4U.
  \]

Hence preprocessing requires \(2BU^2+2U^2+6U\).

For each receive vector, matched filtering costs \(4BU\). Per block, \(K_m r_{\mathcal A_m}\) costs \(4\cdot4=16\), while \(G_{\mathcal A_m}\Delta z\) costs \(2U\cdot4=8U\). Over \(U/2\) blocks and \(K\) iterations:
\[
K\frac U2(16+8U)=4KU^2+8KU.
\]

Therefore the exact total is
\[
\boxed{2BU^{2}+2U^{2}+6U+4BUT+4KU^{2}T+8KUT}
\]

</details>

---

<a id="problem-704"></a>
## Problem `704` (Error #187) — `cs.IT` · `formula`

- **来源论文**：[Reconfigurable Intelligent Surface-Enabled Channel Signature Modulation](https://arxiv.org/abs/2510.14290) (`2510.14290v1` · 分类 `cs.IT, math.IT` · 批次 `hard42_new`)
- **原文定位**：`Section 4.2 (Impact of RIS partitioning on error performance), Eq. \eqref{eq:errorgap}; obtained from Proposition 1 (Eq. \eqref{eq:thmbound}) via the high-SNR expansion \eqref{eq:asymptotic1} and the constant $
 c$ in \eqref{eq:def_constant}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `13.6 min (817s)` · 轮数 `1` · Shell/Python/Sage 命令 `2` 次 · Output Tokens `42,550` · [下载完整沙盒轨迹 (`traces/problem_0704.jsonl.gz`)](../../traces/problem_0704.jsonl.gz)

### 完整题面 (Problem Statement)

Setup (RIS-CSM). A single-antenna transmitter communicates with an $n_R$-antenna receiver only through an RIS of $N$ reflecting elements (no direct link). The Tx–RIS channel $\mathbf{h}\in\mathbb{C}^{N}$ and the RIS–Rx channel $\mathbf{G}\in\mathbb{C}^{n_R\times N}$ have i.i.d. $\mathcal{CN}(0,1)$ entries; all path loss is absorbed into $\mathrm{SNR}=E_s/\sigma^2$. The RIS is split into $N_Q$ disjoint groups of $n=N/N_Q$ elements, with $N$, $n$, $K$ powers of two and $K=2^i\le n$. Group $q$ applies a binary ($0/\pi$) phase vector $\mathbf{s}_{k_q}\in\{+1,-1\}^{n}$ taken from the first $K$ columns of the $n\times n$ Sylvester–Hadamard matrix $\mathbf{H}_n$ (so $\mathbf{H}_n^T\mathbf{H}_n=n\mathbf{I}_n$), with $k_q\in\{1,\dots,K\}$; all groups share the same $K$ vectors. With an unmodulated carrier ($x=1$) the received vector is $\mathbf{y}=\sqrt{E_s}\sum_{q=1}^{N_Q}\mathbf{G}_q\operatorname{diag}(\mathbf{h}_q)\mathbf{s}_{k_q}+\mathbf{n}$, $\mathbf{n}\sim\mathcal{CN}(\mathbf{0},\sigma^2\mathbf{I}_{n_R})$, and the receiver knows all $K^{N_Q}$ effective signatures $\mathbf{d}_{\mathbf{k}}=\sum_q \mathbf{G}_q\operatorname{diag}(\mathbf{h}_q)\mathbf{s}_{k_q}$ and runs ML: $\hat{\mathbf{k}}=\arg\min_{\mathbf{k}}\|\mathbf{y}-\sqrt{E_s}\mathbf{d}_{\mathbf{k}}\|^2$.

Performance metric. The per-group average symbol error rate is measured by the Hamming-weighted union bound over supersymbols,
$P_e\;\le\;\frac{1}{N_Q K^{N_Q}}\sum_{\mathbf{k}\in\mathcal{K}}\sum_{\hat{\mathbf{k}}\neq\mathbf{k}}\mathbb{E}\big[\Pr(\mathbf{k}\to\hat{\mathbf{k}})\big]\,\ell(\mathbf{k},\hat{\mathbf{k}})$, where $\mathcal{K}=\{1,\dots,K\}^{N_Q}$, $\ell(\mathbf{k},\hat{\mathbf{k}})=\sum_{q}\mathbb{I}(k_q\neq\hat{k}_q)$, and the expectation is over the fading. Evaluate this bound exactly under the paper's convention that, for every error event, the effective-channel difference $\mathbf{d}_{\mathbf{k}}-\mathbf{d}_{\hat{\mathbf{k}}}$ is replaced by its central-limit-theorem Gaussian approximation (circularly symmetric, i.i.d. components across receive antennas and independent across differing groups), and treat $\hat{\mathbf{k}}$ as uniform on $\mathcal{K}$.

Comparison. System 1 uses $N_Q>1$ groups with $K_1$ patterns per group; System 2 uses a single group ($N_Q=1$) with $K_2=K_1^{N_Q}$ patterns, so both have the same spectral efficiency $N_Q\log_2 K_1$ bpcu. Both use the same $N$, the same $n_R$, and the same $\mathrm{SNR}$. Let $P_{e1}^{\mathrm{asym}}$ and $P_{e2}^{\mathrm{asym}}$ be the leading-order asymptotes of the two bounds in the high-effective-SNR regime $\frac{N}{N_Q}\frac{E_s}{\sigma^2}\gg 1$.

Task. Give the exact closed form of $\Gamma_e(n_R,N_Q,K_1)\triangleq P_{e1}^{\mathrm{asym}}/P_{e2}^{\mathrm{asym}}$ as a function of $n_R,N_Q,K_1$ only (it must contain no $N$ and no SNR). Keep all binomial coefficients and any finite sum explicit; do not evaluate at particular parameter values.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\Gamma_e(n_R,N_Q,K_1)=N_Q^{\,n_R}\,\frac{(K_1-1)\,K_1^{\,N_Q-1}}{\left(K_1^{\,N_Q}-1\right)^{2}}\sum_{\zeta=1}^{N_Q}\binom{N_Q}{\zeta}(K_1-1)^{\zeta}\,\zeta^{-n_R}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\Gamma_e(n_R,N_Q,K_1)
=
\frac{N_Q^{\,n_R-1}}{K_1^{N_Q}-1}
\sum_{t=1}^{N_Q}
\binom{N_Q}{t}(K_1-1)^t\,t^{\,1-n_R}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer does not match the reference: its sum contains \(t^{1-n_R}\) instead of \(t^{-n_R}\), and its prefactor is \(N_Q^{n_R-1}/(K_1^{N_Q}-1)\) instead of \(N_Q^{n_R}(K_1-1)K_1^{N_Q-1}/(K_1^{N_Q}-1)^2\). These expressions are not generally equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(M=N_Q\), \(K=K_1\), \(m=n_R\), and \(\rho=\frac{N}{M}\frac{E_s}{\sigma^2}\). For distinct Hadamard columns, \(\|\mathbf s_a-\mathbf s_b\|^2=2n\). Thus, under the stated CLT convention, an error with Hamming weight \(T=t\) has
\[
\Delta_t=\mathbf d_{\mathbf k}-\mathbf d_{\hat{\mathbf k}}\sim \mathcal{CN}(0,2nt\,\mathbf I_m).
\]
So its averaged PEP is \(p(\rho t)\), where
\[
p(\lambda)=\mathbb E_{Z\sim\Gamma(m,1)}Q(\sqrt{\lambda Z}).
\]
Equivalently,
\[
p(\lambda)=
\left(\frac{1-\mu_\lambda}{2}\right)^m
\sum_{r=0}^{m-1}\binom{m-1+r}{r}
\left(\frac{1+\mu_\lambda}{2}\right)^r,\qquad
\mu_\lambda=\sqrt{\frac{\lambda}{\lambda+2}}.
\]
Hence, as \(\lambda\to\infty\),
\[
p(\lambda)\sim
\frac{\binom{2m}{m}}{2^{m+1}}\lambda^{-m}.
\]

For fixed \(\mathbf k\), the number of \(\hat{\mathbf k}\) with \(T=t\) is \(\binom{M}{t}(K-1)^t\). Therefore
\[
P_{e1}^{\mathrm{asym}}
=
\frac{A_m}{M}\rho^{-m}\sum_{t=1}^{M}\binom{M}{t}(K-1)^t t^{1-m},
\quad
A_m=\frac{\binom{2m}{m}}{2^{m+1}}.
\]
System 2 has one group of size \(N\) and \(K_2=K^M\), so
\[
P_{e2}^{\mathrm{asym}}=(K^M-1)A_m(M\rho)^{-m}.
\]
The common constant \(A_m\) and all \(N,\mathrm{SNR}\)-dependence cancel, giving, for \(K_1>1\),
\[
\boxed{
\Gamma_e(n_R,N_Q,K_1)
=
\frac{N_Q^{\,n_R-1}}{K_1^{N_Q}-1}
\sum_{t=1}^{N_Q}
\binom{N_Q}{t}(K_1-1)^t\,t^{\,1-n_R}
}
\]

</details>

---

<a id="problem-769"></a>
## Problem `769` (Error #199) — `cs.IT` · `formula`

- **来源论文**：[A divide-and-conquer sumcheck protocol](https://arxiv.org/abs/2504.00693) (`2504.00693v1` · 分类 `cs.IT, math.IT` · 批次 `hard42_new`)
- **原文定位**：`Section 3.2.2, Proposition (Soundness) labelled prop:soundness-fold, and its proof: commit-phase cases (A)/(B) with Eq. (eq:def_w), the induction on s^{(i)}, and the query-phase combination`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `18.9 min (1135s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `57,874` · [下载完整沙盒轨迹 (`traces/problem_0769.jsonl.gz`)](../../traces/problem_0769.jsonl.gz)

### 完整题面 (Problem Statement)

Fix a finite field $\mathbb{F}$ with $|\mathbb{F}|=q$, a subset $H\subseteq\mathbb{F}$, an integer $m\geq 1$, $\mu=2^m$, and degree bounds $d,D$ with $1\leq d\leq |H|-1$, $D\leq \mu d$ and $D+1\leq q$. Let $\mathbb{F}[x_{1:\mu}]_{d,D}$ be the space of $\mu$-variate polynomials over $\mathbb{F}$ with every partial degree $\leq d$ and total degree $\leq D$.

Consider the following polynomial-IOP sumcheck protocol Fold-DCS, run on $f\in\mathbb{F}[x_{1:\mu}]_{d,D}$ (the verifier has oracle access to $f$) and a claimed sum $S\in\mathbb{F}$ with $\sum_{\boldsymbol{a}\in H^{\mu}}f(\boldsymbol{a})\neq S$.

Commit phase. Initialise $f^{(0)}=f$, $S^{(0)}=S$. For $i=1,\dots,m$:
(1) the prover gives oracle access to a $2^{m-i}$-variate polynomial $\tilde f^{(i)}_0$ of total degree $\leq D$ (an honest prover sends $f^{(i)}_0(\cdot)=\sum_{\boldsymbol{a}\in H^{2^{m-i}}}f^{(i-1)}(\cdot,\boldsymbol{a})$);
(2) the verifier draws $\boldsymbol{\alpha}^{(i)}\leftarrow\mathbb{F}^{2^{m-i}}$ and $z^{(i)}\leftarrow\mathbb{F}$ independently and uniformly and sends them;
(3) both set $f^{(i)}_1=f^{(i-1)}(\boldsymbol{\alpha}^{(i)},\cdot)$, $f^{(i)}=z^{(i)}\tilde f^{(i)}_0+f^{(i)}_1$ and $S^{(i)}=z^{(i)}S^{(i-1)}+\tilde f^{(i)}_0(\boldsymbol{\alpha}^{(i)})$.
After round $m$ the prover gives oracle access to a univariate $\tilde f^{(m)}$ of degree $\leq D$ (an honest prover sends $f^{(m)}$).

Query phase. The verifier (i) computes $S^{(m)}=\prod_{j=1}^{m}z^{(j)}S+\sum_{j=1}^{m}\big(\prod_{\ell=j+1}^{m}z^{(\ell)}\big)\tilde f^{(j)}_0(\boldsymbol{\alpha}^{(j)})$ by oracle queries; (ii) draws $\beta\leftarrow\mathbb{F}$ uniformly and checks by oracle queries that $\tilde f^{(m)}(\beta)=f(\boldsymbol{\alpha}^{(1)},\dots,\boldsymbol{\alpha}^{(m)},\beta)+\sum_{j=1}^{m}z^{(j)}\tilde f^{(j)}_0(\boldsymbol{\alpha}^{(j+1)},\dots,\boldsymbol{\alpha}^{(m)},\beta)$; (iii) runs a perfectly complete univariate sumcheck for the claim $\sum_{a\in H}\tilde f^{(m)}(a)=S^{(m)}$, whose soundness error is $p\in[0,1]$ and whose randomness is independent of the rest. The malicious prover is computationally unbounded and adaptive.

Using only the Schwartz–Zippel bound in the form $\Pr_{\boldsymbol{a}\leftarrow\mathbb{F}^{k}}[g(\boldsymbol{a})=0]\leq D/q$ for any nonzero $g$ of total degree $\leq D$, together with the uniformity of the folding scalars $z^{(i)}$, determine the exact closed-form upper bound on the probability that the verifier accepts that is produced by the round-by-round analysis of this protocol: in each commit round the conditional probability that an incorrect claimed sum becomes correct is replaced by the largest value compatible with these constraints, the resulting recursion over the $m$ commit rounds is solved exactly, and the query phase is then combined exactly. Give the answer as a formula in $m$, $D$, $q$ and $p$ (fully expanded, with no union bound, no discarded terms, no asymptotics, and no simplification to a multiple of $(D+1)/q$).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
1-\left(1-\frac{D+1}{q}+\frac{D}{q^{2}}\right)^{m}\left(1-\max\left(p,\frac{D}{q}\right)\right)
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\max\!\left\{
\sum_{\ell=1}^{m+1}(-1)^{\ell+1}\binom{m+1}{\ell}\left(\frac Dq\right)^\ell,\;
p+\sum_{\ell=1}^{m}(-1)^{\ell+1}\binom m\ell\left(\frac Dq\right)^\ell
+\sum_{\ell=1}^{m}(-1)^\ell p\binom m\ell\left(\frac Dq\right)^\ell
\right\}.
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed expression is equivalent to \(1-(1-D/q)^m(1-\max(p,D/q))\). The reference instead has commit factor \((1-(D+1)/q+D/q^2)^m\), so the final answers are not mathematically equivalent.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(\delta:=D/q\). In a commit round, if \(T=\tilde f^{(i)}_0\), \(G(\boldsymbol y)=\sum_{\boldsymbol b\in H^{2^{m-i}}}f^{(i-1)}(\boldsymbol y,\boldsymbol b)\), \(E=T-G\), and \(\Delta=S^{(i-1)}-\sum f^{(i-1)}\neq0\), then
\[
\Delta_i
=
z^{(i)}\!\left(\Delta-\sum_{H^{2^{m-i}}}E\right)+E(\boldsymbol\alpha^{(i)}).
\]
If \(\Delta-\sum E\neq0\), uniformity of \(z^{(i)}\) makes \(\Pr[\Delta_i=0]=1/q\). If \(\Delta-\sum E=0\), then \(E\neq0\), so \(\Pr[\Delta_i=0]\le \delta\). Since \(D\ge1\), the largest compatible one-round value is \(\delta\). Thus, writing \(c_i\) for the upper bound on being correct after \(i\) commit rounds,
\[
c_i=c_{i-1}+\delta(1-c_{i-1}),\quad c_0=0,
\]
so
\[
c_m=1-(1-\delta)^m.
\]

In the query phase, conditional on the final commit claim being incorrect:

- if \(\tilde f^{(m)}=f^{(m)}\), acceptance is at most \(p\);
- if \(\tilde f^{(m)}\neq f^{(m)}\) but \(\sum_H\tilde f^{(m)}=S^{(m)}\), acceptance is at most \(\delta\);
- if neither holds, acceptance is at most \(\delta p\le p\).

These cases are exclusive, so the exact largest query value is \(\max\{p,\delta\}\), not a sum. Hence
\[
\Pr[\mathrm{accept}]
\le c_m+(1-c_m)\max\{p,\delta\}
=
1-\left(1-\max\left\{p,\frac Dq\right\}\right)\left(1-\frac Dq\right)^m .
\]

Fully expanded, the requested bound is
\[
\boxed{
\max\!\left\{
\sum_{\ell=1}^{m+1}(-1)^{\ell+1}\binom{m+1}{\ell}\left(\frac Dq\right)^\ell,\;
p+\sum_{\ell=1}^{m}(-1)^{\ell+1}\binom m\ell\left(\frac Dq\right)^\ell
+\sum_{\ell=1}^{m}(-1)^\ell p\binom m\ell\left(\frac Dq\right)^\ell
\right\}.}
\]

</details>

---

<a id="problem-809"></a>
## Problem `809` (Error #211) — `cs.IT` · `formula`

- **来源论文**：[On the Capacity of Vector Linear Computation over a Noiseless Quantum Multiple Access Channel with Entangled Transmitters](https://arxiv.org/abs/2407.01498) (`2407.01498v1` · 分类 `cs.IT, math.IT` · 批次 `hard42_new`)
- **原文定位**：`Theorem \ref{thm:main_K3} (thm:main_K3), specialized to the standard form via eq:region_standard (Section 'Proof of Theorem thm:main_K3: Achievability', subsection 'Standard form of the linear function'), together with the corner-point/auxiliary-elimination analysis of Appendix \ref{proof:elimination} (Cases I, II.1–II.7, Lemma \ref{lem:IM}); Remark \ref{rem:symmetric} is the symmetric special case.`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_no_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `44.7 min (2682s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `143,000` · [下载完整沙盒轨迹 (`traces/problem_0809.jsonl.gz`)](../../traces/problem_0809.jsonl.gz)

### 完整题面 (Problem Statement)

Fix a prime power $d$ and non-negative integers $n_{123},n_{12},n_{13},n_{23},n_o,n_1,n_2,n_3$. Consider the following $3$-transmitter linear computation over a noise-free quantum multiple access channel (LC-QMAC). Alice$_1$ holds the independent data blocks $A_{123}\in\mathbb{F}_d^{n_{123}},A_{12}\in\mathbb{F}_d^{n_{12}},A_{13}\in\mathbb{F}_d^{n_{13}},A_{o}\in\mathbb{F}_d^{n_o},A_{1}\in\mathbb{F}_d^{n_1}$; Alice$_2$ holds $B_{123},B_{12},B_{23},B_{o},B_{2}$ of dimensions $n_{123},n_{12},n_{23},n_o,n_2$; Alice$_3$ holds $C_{123},C_{13},C_{23},C_{o},C_{3}$ of dimensions $n_{123},n_{13},n_{23},n_o,n_3$. Bob must compute, with all arithmetic over $\mathbb{F}_d$, the vector
$$F=\big(A_{123}+B_{123}+C_{123},\; A_{12}+B_{12},\; A_{13}+C_{13},\; B_{23}+C_{23},\; A_o+B_o,\; A_o+C_o,\; A_1,\; B_2,\; C_3\big),$$
where the *same* block $A_o$ appears in both $A_o+B_o$ and $A_o+C_o$.

A coding scheme with batch size $L\in\mathbb{N}$ consists of: (i) an arbitrary tripartite quantum system $Q_1Q_2Q_3$ in a state $\rho^{\init}$, with $Q_k$ given to Alice$_k$ (Bob holds no entanglement, and the Alices may not communicate with each other after distribution); (ii) for every realization $w_k$ of Alice$_k$'s data over the $L$ instances, a local quantum channel $\mathcal{E}_k^{(w_k)}$ applied to $Q_k$, with output dimension $\delta_k$; (iii) a POVM applied by Bob to the received joint system $Q_1Q_2Q_3$, producing output $Y$. Correctness requires $\Pr(Y=F^{[L]})=1$ for every realization of all data blocks over the $L$ instances. The achieved cost tuple is $\Delta=(\log_d\delta_1/L,\log_d\delta_2/L,\log_d\delta_3/L)$, and $\mathfrak{D}^\star\subseteq\mathbb{R}^3$ is the closure of the set of cost tuples achievable over all batch sizes $L$ and all such schemes.

Give a closed-form expression, in the eight parameters $n_{123},n_{12},n_{13},n_{23},n_o,n_1,n_2,n_3$ (valid for every prime power $d$), for the exact minimum total download cost $\min\{\Delta_1+\Delta_2+\Delta_3:\Delta\in\mathfrak{D}^\star\}$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\max\Big\{\,n_{123}+n_{12}+n_{13}+n_{23}+2n_o+n_1+n_2+n_3,\;\tfrac{3}{2}(n_{123}+n_o)+n_{12}+n_{13}+n_{23}+\tfrac{3}{4}(n_1+n_2+n_3),\;\tfrac{3}{2}(n_{123}+n_o)+n_{12}+n_{13}+n_{23}+\tfrac{1}{2}\big(n_1+n_2+n_3+\max\{n_1,n_2,n_3\}\big)\Big\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\begin{cases}
E+a+2n_o+U, & a\le n_o+\min\{n_1,n_2,n_3\},\\[2mm]
E+\frac32a+\frac32n_o+U-\frac12\min\{n_1,n_2,n_3\},
& a> n_o+\min\{n_1,n_2,n_3\}.
\end{cases}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed expression is not equivalent to the reference. For n_{123}=2, n_1=n_2=1, and all other parameters zero, the model gives 5, while the reference gives max{4, 9/2, 9/2}=9/2.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let  
\[
E=n_{12}+n_{13}+n_{23},\qquad U=n_1+n_2+n_3,\qquad 
\mu=\min\{n_1,n_2,n_3\}.
\]

The minimum total cost is
\[
\boxed{
E+2n_o+U+\frac32\,n_{123}
-\frac12\min\!\left\{n_{123},\,n_o+\mu\right\}
}.
\]

Equivalently, with \(a=n_{123}\),

\[
\boxed{
\begin{cases}
E+a+2n_o+U, & a\le n_o+\min\{n_1,n_2,n_3\},\\[2mm]
E+\frac32a+\frac32n_o+U-\frac12\min\{n_1,n_2,n_3\},
& a> n_o+\min\{n_1,n_2,n_3\}.
\end{cases}}
\]

Sketch of the construction/lower bound:

- Each ordinary pair-sum block \(n_{12},n_{13},n_{23}\) costs exactly its length (asymptotically) by two-user dense coding, hence contributes \(E\).
- The overlap block \(n_o\) and the common part of the individual blocks can “absorb” part of the triple-sum block \(n_{123}\). The absorbable amount is
  \[
  y=\min\{n_{123},\,n_o+\min(n_1,n_2,n_3)\}.
  \]
- For \(y\) dimensions of \(n_{123}\), one hides the whole corresponding \(A+B+C\) kernel using \(y\) dimensions of local outside variables at all three transmitters; any deficit \(y-n_o\) is supplied equally from \(A_1,B_2,C_3\). This is possible exactly up to \(y\le n_o+\min(n_1,n_2,n_3)\).
- The remaining \(n_{123}-y\) dimensions use the optimal three-user sum code of rate \(3/2\) per dimension. The remaining overlap blocks cost \(2\) each, and remaining individual blocks cost \(1\) each.
- A matching converse comes from the Witt-index calculation for the Pauli/stabilizer normal form: at most the above \(y\) dimensions of the triple kernel can be made totally isotropic while keeping the local symplectic forms nondegenerate; trying to absorb more forces at least the same amount of extra local radical/download cost. Batching (e.g. \(L=2\), with a \(2\times2\) self-adjoint block over \(\mathbb F_2\) when needed) realizes all half-integer rates for every prime power \(d\).

Thus the boxed expression is the claimed exact minimum.

</details>

---

<a id="problem-880"></a>
## Problem `880` (Error #234) — `cs.IT` · `finite_set`

- **来源论文**：[On a Group Under Which Symmetric Reed-Muller Codes are Invariant](https://arxiv.org/abs/2401.11496) (`2401.11496v1` · 分类 `cs.IT, math.IT` · 批次 `qa_v9y`)
- **原文定位**：`Theorem in Subsection 3.1 ("The case $n=2$") defining the set $M\subset GL(2,q)$ (the theorem immediately after Proposition \ref{prop:n=2})`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `2` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `8.7 min (525s)` · 轮数 `1` · Shell/Python/Sage 命令 `2` 次 · Output Tokens `26,952` · [下载完整沙盒轨迹 (`traces/problem_0880.jsonl.gz`)](../../traces/problem_0880.jsonl.gz)

### 完整题面 (Problem Statement)

Let $q$ be a prime and let $r$ be an integer with $q\geq r>2$ and $(q,r)\neq(3,3)$. Define the polynomial set
$$E_q(2,r)=\Big\{\sum_{\substack{0\le i<j\le q-1\\ i+j\le r}}a_{ij}\big(x_1^i x_2^j-x_1^j x_2^i\big)\ \Big|\ a_{ij}\in\mathbb{F}_q\Big\}\subseteq\mathbb{F}_q[x_1,x_2].$$
For an invertible matrix $A=\begin{bmatrix}a&b\\ c&d\end{bmatrix}$ over $\mathbb{F}_q$ and $f\in E_q(2,r)$, let the induced transformation be $T_f(A)(x_1,x_2)=f(ax_1+bx_2,\;cx_1+dx_2)$ (equivalently, for $f=x_1^ix_2^j-x_1^jx_2^i$, $T_f(A)=(ax_1+bx_2)^i(cx_1+dx_2)^j-(ax_1+bx_2)^j(cx_1+dx_2)^i$).
Determine exactly the set of all $A\in GL(2,q)$ for which $T_f(A)\in E_q(2,r)$ for every $f\in E_q(2,r)$ (i.e. the subgroup of $GL(2,q)$ under which the symmetric Reed–Muller code $SRM_q[2,r]$ is invariant).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\left\{\begin{bmatrix}a&b\\ b&a\end{bmatrix}\ \middle|\ a,b\in\mathbb{F}_q,\ a\neq \pm b\right\}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
H=
\begin{cases}
\left\{\begin{pmatrix}a&b\\ b&a\end{pmatrix}:a,b\in\mathbb F_q,\ a^2\ne b^2\right\},& r<q,\\[2ex]
\{\lambda I_2:\lambda\in\mathbb F_q^\times\}\ \cup\ \{\lambda S:\lambda\in\mathbb F_q^\times\},& r=q.
\end{cases}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed answer matches the reference for \(r<q\), but restricts the subgroup to scalar multiples of \(I_2\) or \(S\) when \(r=q\). The reference gives all matrices \(\begin{pmatrix}a&b\\b&a\end{pmatrix}\) with \(a\ne\pm b\) for every allowed \(r\), so the final answers do not match.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(H\) be the required subgroup and write \(x=x_1,\ y=x_2\). Since \(q\ge r>2\) and \((q,r)\ne(3,3)\), necessarily \(q\ge5\), so \(2\ne0\) in \(\mathbb F_q\).

Set
\[
s=x+y,\qquad \ell=y-x.
\]
Then \(w_{01}=\ell\in E_q(2,r)\) and \(w_{02}=y^2-x^2=\ell s\in E_q(2,r)\).

If \(A=\begin{bmatrix}a&b\\ c&d\end{bmatrix}\in H\), then degree preservation gives
\[
T_A(\ell)=\alpha \ell,\qquad T_A(\ell s)=\beta \ell s.
\]
Also \(\alpha\ne0\), since \(A\) is invertible. Hence
\[
T_A(\ell s)=T_A(\ell)T_A(s)=\alpha\ell\,T_A(s)=\beta\ell s,
\]
so \(T_A(s)=\gamma s\) for some \(\gamma\ne0\). Thus
\[
(a+c)x+(b+d)y=\gamma(x+y),
\]
\[
(c-a)x+(d-b)y=\alpha(y-x).
\]
Solving gives \(a=d\) and \(b=c\). Therefore every possible \(A\) has the form
\[
A=\begin{pmatrix}a&b\\ b&a\end{pmatrix},\qquad a^2\ne b^2.
\]

For such \(A\),
\[
T_A(s)=(a+b)s,\qquad T_A(\ell)=(a-b)\ell.
\]
For \(k<q\), the degree-\(k\) part of \(E_q(2,r)\) is exactly the full anti-symmetric homogeneous space
\[
\{f:\ f(y,x)=-f(x,y)\}
=\bigoplus_{\substack{m\le k\\ m\ \mathrm{odd}}}\mathbb F_q\,s^{k-m}\ell^m.
\]
Hence every \(\begin{pmatrix}a&b\\ b&a\end{pmatrix}\) with \(a^2\ne b^2\) preserves all degree \(k<q\) components. This proves the case \(r<q\).

Now suppose \(r=q\). The degree-\(q\) part is not the full anti-symmetric space: it omits \(w_{0q}=y^q-x^q\). Thus for \(w_{1,q-1}=xy^{q-1}-x^{q-1}y\in E_q(2,q)\), the coefficient of \(y^q\) in \(T_A(w_{1,q-1})\) must be \(0\). For \(A=\begin{pmatrix}a&b\\ b&a\end{pmatrix}\), that coefficient is
\[
b\,a^{q-1}-b^{q-1}a.
\]
If \(a,b\ne0\), Fermat gives this as \(b-a\), so \(a=b\), contradicting invertibility. Hence \(ab=0\). Conversely, \(b=0\) gives \(A=aI\), and \(a=0\) gives \(A=b\begin{pmatrix}0&1\\1&0\end{pmatrix}\); both send every basis element \(w_{ij}\) to a scalar multiple of itself. Thus these and only these work when \(r=q\).

Therefore, with \(S=\begin{pmatrix}0&1\\1&0\end{pmatrix}\),
\[
\boxed{
H=
\begin{cases}
\left\{\begin{pmatrix}a&b\\ b&a\end{pmatrix}:a,b\in\mathbb F_q,\ a^2\ne b^2\right\},& r<q,\\[2ex]
\{\lambda I_2:\lambda\in\mathbb F_q^\times\}\ \cup\ \{\lambda S:\lambda\in\mathbb F_q^\times\},& r=q.
\end{cases}}
\]

</details>

---

<a id="problem-966"></a>
## Problem `966` (Error #265) — `cs.IT` · `tuple`

- **来源论文**：[Information and Energy Transmission with Wavelet-Reconstructed Harvesting Functions](https://arxiv.org/abs/2304.01560) (`2304.01560v1` · 分类 `cs.IT, math.IT` · 批次 `hard42_new`)
- **原文定位**：`Corollary \ref{cor:holder_noisy} (Section \ref{sec:noisy_samples}, Information Loss) and its proof; depends on Proposition \ref{prop:noisy_wavelet_error} / Appendix \ref{app:pf_prop2} (Lemma \ref{lem:best_m_term_approx} and Lemma \ref{lem:donoho_johnstone}) and Theorem \ref{thm:delta_E_noisy}`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `18.0 min (1080s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `55,395` · [下载完整沙盒轨迹 (`traces/problem_0966.jsonl.gz`)](../../traces/problem_0966.jsonl.gz)

### 完整题面 (Problem Statement)

Fix constants $K>0$, $\sigma>0$, $c_{\max}<\infty$, and let $\BV_K[0,1]=\{f:[0,1]\to\mathbb{R}: \TV(f)\le K\}$ where $\TV(f)=\sup_{P}\sum_i |f(x_{i+1})-f(x_i)|$ over all partitions of $[0,1]$.

An unknown harvesting function $\beta\in\BV_K[0,1]$ is observed only through $m=2^J$ noisy samples $Y_i=\beta(i/m)+Z_i$, $i=0,\dots,m-1$, with $Z_i$ i.i.d. $\mathcal{N}(0,\sigma^2)$ and $\sigma$ fixed as $m\to\infty$. From these samples build the estimator $\wh{\beta}_m^{\sf wv}$ as follows. Let $f_Y$ be the piecewise-constant function equal to $Y_i$ on $[i/m,(i+1)/m)$. Let $\{\psi_{j,k}(x)=2^{j/2}\psi(2^jx-k)\}_{0\le j\le J-1,\,0\le k<2^j}$ together with the level-$0$ scaling functions be an orthonormal wavelet basis of the multiresolution space $V_J$ on $[0,1]$, generated by a compactly supported mother wavelet with at least one vanishing moment (e.g. Haar). Compute the empirical coefficients $\wh{c}_{j,k}=\langle f_Y,\psi_{j,k}\rangle$ (and the scaling coefficients), soft-threshold every one of them by $\wh{c}\mapsto \sign(\wh{c})\max(|\wh{c}|-\lambda,0)$ with the universal threshold $\lambda=\sqrt{2\widetilde{\sigma}^2\log m}$, where $\widetilde{\sigma}^2$ is the variance of the Gaussian noise contaminating an individual empirical coefficient, and let $\wh{\beta}_m^{\sf wv}\in V_J$ be the inverse transform.

For a memoryless channel $p_{Y|X}$ with input alphabet $[0,1]$, admissible input distributions are (possibly piecewise) continuous densities with $p_X(x)\le c_{\max}$ (no point masses). For bounded measurable $g$ put $C_g(B)=\sup\{I(X;Y): p_X \text{ admissible},\ \mathbb{E}[g(X)]\ge B\}$ and $B_g(R)=\sup\{\mathbb{E}[g(X)]: p_X\text{ admissible},\ I(X;Y)\ge R\}$, and let $B_{\max}=\sup_{p_X}\mathbb{E}[\beta(X)]$, $C_{\max}=\sup_{p_X} I(X;Y)$. Define the expected information loss $\overline{\Delta}_{\sf I}(B;\beta,\wh{\beta}_m^{\sf wv})=\mathbb{E}_Z\big[|C_\beta(B)-C_{\wh{\beta}_m^{\sf wv}}(B)|\big]$.

Assume $C_\beta$ is $\alpha$-H\"older on $(0,B_{\max})$: $|C_\beta(B_1)-C_\beta(B_2)|\le c|B_1-B_2|^{\alpha}$ for a fixed $c>0$ and $\alpha\in(0,1]$, and fix $B\in(0,B_{\max})$.

The analysis to be reconstructed proceeds only through: (i) the worst-case mean-squared reconstruction risk $\mathbb{E}_Z\|\beta-\wh{\beta}_m^{\sf wv}\|_{L_2}^2$ over $\BV_K[0,1]$ for this estimator; (ii) the induced first-moment bound on the energy deviation $|B_\beta(R)-B_{\wh{\beta}_m^{\sf wv}}(R)|$, uniform in $R$; (iii) Markov's inequality applied to that energy deviation at a deviation level $\epsilon>0$, bounding the information loss separately on the deviation event and on its complement; (iv) the $\alpha$-H\"older hypothesis; and finally the choice of $\epsilon=\epsilon(m)$ that balances the two resulting terms.

Compute in closed form, as exact functions of $\alpha$, the four exponents: $u(\alpha),v(\alpha)$ in the balancing choice $\epsilon(m)=m^{-u(\alpha)}(\log m)^{v(\alpha)}$, and $a(\alpha),b(\alpha)$ in the resulting bound $\overline{\Delta}_{\sf I}(B;\beta,\wh{\beta}_m^{\sf wv})=\mathcal{O}\big(m^{-a(\alpha)}(\log m)^{b(\alpha)}\big)$. All prefactors may depend on $K,\sigma,c_{\max},C_{\max},c,\alpha$ but not on $m$.

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
u(\alpha)=\frac{1}{3(\alpha+1)},\quad v(\alpha)=\frac{1}{2(\alpha+1)},\quad a(\alpha)=\frac{\alpha}{3(\alpha+1)},\quad b(\alpha)=\frac{\alpha}{2(\alpha+1)}; i.e. \epsilon(m)=m^{-\frac{1}{3(\alpha+1)}}(\log m)^{\frac{1}{2(\alpha+1)}} and \overline{\Delta}_{\sf I}=\mathcal{O}\big(m^{-\frac{\alpha}{3(\alpha+1)}}(\log m)^{\frac{\alpha}{2(\alpha+1)}}\big) (for \alpha=1: m^{-1/6}(\log m)^{1/4})
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
u(\alpha)=v(\alpha)=\frac{1}{3(\alpha+1)},\qquad
a(\alpha)=b(\alpha)=\frac{\alpha}{3(\alpha+1)}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The final answer matches the reference for u(α) and a(α), but not for the logarithmic exponents. It gives v(α)=1/[3(α+1)] and b(α)=α/[3(α+1)], whereas the reference requires v(α)=1/[2(α+1)] and b(α)=α/[2(α+1)].

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(L=\log m\). The coefficient noise scale is \(\widetilde\sigma^2\asymp \sigma^2/m\) (exactly for Haar), so
\[
\lambda \asymp \sqrt{\frac{L}{m}}.
\]

For \(g\in\BV_K\), its wavelet coefficients satisfy
\[
\sum_k |\langle g,\psi_{j,k}\rangle|\lesssim K2^{-j/2}.
\]
Using the standard soft-threshold bound by \(\sum \min(\theta^2,\lambda^2)\) plus lower-order stochastic terms, and splitting at \(2^{j_*}\asymp (K/\lambda)^{2/3}\), gives
\[
\sup_{\beta\in\BV_K}\mathbb E_Z\|\wh\beta_m^{\sf wv}-\beta\|_2^2
=O\!\left(m^{-2/3}L^{2/3}\right).
\]
Hence, for every admissible density \(p_X\le c_{\max}\),
\[
\big|\mathbb E_p[\wh\beta_m^{\sf wv}]-\mathbb E_p[\beta]\big|
\lesssim \|\wh\beta_m^{\sf wv}-\beta\|_2,
\]
so uniformly in \(R\),
\[
\mu_m:=\mathbb E_Z\sup_R |B_{\wh\beta}(R)-B_\beta(R)|
=O\!\left(m^{-1/3}L^{1/3}\right).
\]

Markov and the Hölder hypothesis give, for small \(\epsilon>0\),
\[
\overline\Delta_{\sf I}
\;\lesssim\;
\frac{\mu_m}{\epsilon}+ \epsilon^\alpha
=
m^{-1/3}L^{1/3}\epsilon^{-1}+\epsilon^\alpha .
\]
Writing \(\epsilon=m^{-u}L^{v}\) and balancing:
\[
\frac13-u=\alpha u,\qquad \frac13-v=\alpha v,
\]
so
\[
u(\alpha)=v(\alpha)=\frac{1}{3(\alpha+1)}.
\]
The resulting rate is
\[
a(\alpha)=\alpha u(\alpha),\qquad b(\alpha)=\alpha v(\alpha),
\]
namely
\[
\boxed{
u(\alpha)=v(\alpha)=\frac{1}{3(\alpha+1)},\qquad
a(\alpha)=b(\alpha)=\frac{\alpha}{3(\alpha+1)}
}.
\]

</details>

---

<a id="problem-984"></a>
## Problem `984` (Error #270) — `cs.IT` · `formula`

- **来源论文**：[Double-Active-IRS Aided Wireless Communication: Deployment Optimization and Capacity Scaling](https://arxiv.org/abs/2307.12286) (`2307.12286v1` · 分类 `cs.IT, eess.SP, math.IT` · 批次 `hard42_new`)
- **原文定位**：`Section III-B, Eq. (15) (definition of $\xi_\ell$ with $\gamma_\ell=NP_{\rm B}\beta^3/\xi_\ell$), obtained by substituting the optimal reflections of Lemma 1, Eqs. (10)–(14), into the SNR expression (3) under constraints (4)–(5); single-antenna-BS case $N=1$, $\alpha=2$`
- **`Qwen3.8-27B` 作答记录**：无提示 `2` 次全部失败（`attempt#1:fail_answer(effort=max), attempt#2:fail_answer(effort=max)`） · 带答案提示解出：`False`（尝试 `0` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `10.6 min (634s)` · 轮数 `1` · Shell/Python/Sage 命令 `1` 次 · Output Tokens `35,884` · [下载完整沙盒轨迹 (`traces/problem_0984.jsonl.gz`)](../../traces/problem_0984.jsonl.gz)

### 完整题面 (Problem Statement)

Consider a double-active-IRS aided link with the following exact conventions. A single-antenna BS at the origin transmits a symbol $s$ of power $P_{\mathrm B}$; the direct BS–user link and both single-reflection links are blocked, so the only signal path is BS$\to$IRS 1$\to$IRS 2$\to$user. IRS $k$ ($k\in\{1,2\}$) has $M_k$ reflecting elements and applies the diagonal reflection matrix $\boldsymbol\Psi_k=\boldsymbol A_k\boldsymbol\Phi_k$ with $\boldsymbol A_k=\diag(a_{k,1},\dots,a_{k,M_k})$, $a_{k,m}>0$, and $\boldsymbol\Phi_k=\diag(e^{\jmath\phi_{k,1}},\dots,e^{\jmath\phi_{k,M_k}})$ (unit-modulus phase shifts, freely chosen). Each IRS $k$ injects its own amplification noise $\boldsymbol z_k\sim\mathcal{CN}(\boldsymbol 0,\sigma_{\mathrm I}^2\mathbf I_{M_k})$ at the input of its own reflection matrix (so this noise is multiplied by $\boldsymbol\Psi_k$), the two IRS noises and the user noise $z_0\sim\mathcal{CN}(0,\sigma_0^2)$ being mutually independent. All links are LoS rank-one with path-loss exponent $\alpha=2$ and reference channel power gain $\beta$ at 1 m: the BS$\to$IRS 1 vector $\boldsymbol h_1\in\mathbb C^{M_1\times1}$ has all entries of magnitude $\sqrt\beta/d_0$; the inter-IRS channel is $\boldsymbol G=g\,\boldsymbol a_{\mathrm r}\boldsymbol a_{\mathrm t}^H$ with $|g|=\sqrt\beta/d_1$ and unit-modulus steering-vector entries; the IRS 2$\to$user row $\boldsymbol h_2^H\in\mathbb C^{1\times M_2}$ has all entries of magnitude $\sqrt\beta/d_2$. Here $d_0,d_1,d_2$ are the BS–IRS 1, IRS 1–IRS 2 and IRS 2–user distances. The received signal is $y=\boldsymbol h_2^H\boldsymbol\Psi_2\boldsymbol G\boldsymbol\Psi_1\boldsymbol h_1 s+\boldsymbol h_2^H\boldsymbol\Psi_2\boldsymbol G\boldsymbol\Psi_1\boldsymbol z_1+\boldsymbol h_2^H\boldsymbol\Psi_2\boldsymbol z_2+z_0$, with received SNR $\gamma=\dfrac{P_{\mathrm B}|\boldsymbol h_2^H\boldsymbol\Psi_2\boldsymbol G\boldsymbol\Psi_1\boldsymbol h_1|^2}{\sigma_{\mathrm I}^2\|\boldsymbol h_2^H\boldsymbol\Psi_2\boldsymbol G\boldsymbol\Psi_1\|^2+\sigma_{\mathrm I}^2\|\boldsymbol h_2^H\boldsymbol\Psi_2\|^2+\sigma_0^2}$. Each element has its own fixed power budget $P_{\rm e}$ (independent of $M_1,M_2$): for every element of IRS 1, $P_{\mathrm B}|[\boldsymbol\Psi_1\boldsymbol h_1]_{m_1}|^2+\sigma_{\mathrm I}^2|a_{1,m_1}|^2\le P_{\rm e}$; for every element of IRS 2, the amplified incident signal power $P_{\mathrm B}|[\boldsymbol\Psi_2\boldsymbol G\boldsymbol\Psi_1\boldsymbol h_1]_{m_2}|^2$, plus the power of the IRS-1 noise reaching and leaving that element $\sigma_{\mathrm I}^2\|[a_{2,m_2}e^{\jmath\phi_{2,m_2}}\boldsymbol g_{\mathrm r}\boldsymbol G\boldsymbol\Psi_1]_{m_2,1:M_1}\|^2$ (row $m_2$ of $\boldsymbol\Psi_2\boldsymbol G\boldsymbol\Psi_1$), plus its own injected noise power $\sigma_{\mathrm I}^2 a_{2,m_2}^2$, must sum to at most $P_{\rm e}$.

Maximize $\gamma$ over all amplification factors $\{a_{k,m}\}$ and phase shifts $\{\phi_{k,m}\}$ subject to these $M_1+M_2$ per-element constraints. Report the exact optimal value in the normalized form $\xi:=P_{\mathrm B}\beta^3/\gamma_{\max}$, i.e. give $\xi$ as an explicit closed-form rational expression in $P_{\mathrm B},P_{\rm e},\beta,\sigma_{\mathrm I}^2,\sigma_0^2,M_1,M_2,d_0,d_1,d_2$ only (no amplification factors, no unevaluated maxima or limits).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\xi=\frac{\sigma_{\mathrm I}^4\sigma_0^2 d_0^2 d_1^2 d_2^2+P_{\mathrm B}\sigma_{\mathrm I}^2\sigma_0^2\beta d_1^2 d_2^2}{P_{\rm e}^2 M_1^2 M_2^2}+\frac{\sigma_0^2\sigma_{\mathrm I}^2\beta d_0^2 d_2^2}{P_{\rm e} M_1 M_2^2}+\frac{\sigma_{\mathrm I}^4\beta d_0^2 d_1^2+P_{\mathrm B}\sigma_{\mathrm I}^2\beta^2 d_1^2}{P_{\rm e} M_1^2 M_2}+\frac{P_{\mathrm B}\sigma_0^2\beta^2 d_2^2}{P_{\rm e} M_2^2}+\frac{\sigma_{\mathrm I}^2\beta^2 d_0^2}{M_1 M_2}
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\displaystyle
\xi=
\frac{
\sigma_0^2\sigma_{\mathrm I}^2\!\left(P_{\mathrm B}\beta d_1^2d_2^2+\sigma_{\mathrm I}^2d_0^2d_1^2d_2^2\right)
+P_{\rm e}M_1\sigma_0^2\sigma_{\mathrm I}^2\beta d_0^2d_2^2
+P_{\rm e}M_1^2\sigma_0^2P_{\mathrm B}\beta^2d_2^2
+P_{\rm e}M_2\sigma_{\mathrm I}^2\beta\!\left(P_{\mathrm B}\beta d_1^2+\sigma_{\mathrm I}^2d_0^2d_1^2\right)
+P_{\rm e}^2M_1M_2^2\sigma_{\mathrm I}^2\beta^2d_0^2
}{P_{\rm e}^2M_1^2M_2^2}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed expression’s last numerator term simplifies to \(\sigma_{\mathrm I}^2\beta^2d_0^2/M_1\), whereas the reference requires \(\sigma_{\mathrm I}^2\beta^2d_0^2/(M_1M_2)\). The other terms match, but this missing factor of \(M_2\) makes the final answer incorrect.

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(p=P_{\mathrm B}\), \(e=P_{\rm e}\), \(s=\sigma_{\mathrm I}^2\), \(\tau=\sigma_0^2\), and
\[
u=\frac{\beta}{d_0^2},\qquad v=\frac{\beta}{d_1^2},\qquad
w=\frac{\beta}{d_2^2},\qquad m=M_1,\qquad n=M_2 .
\]
Write \(x_i=a_{1,i}\), \(y_j=a_{2,j}\), \(X=\sum_i x_i^2\), \(Y=\sum_j y_j^2\). After absorbing the channel phases into the freely chosen IRS phases, define
\[
C=\sum_i x_ie^{\jmath\varphi_{1,i}},\qquad
T=\sum_j y_je^{\jmath\varphi_{2,j}},\qquad R=|C|.
\]
Then
\[
\gamma=\frac{puvwR^2|T|^2}{svwX|T|^2+swY+\tau},
\]
and the constraints become
\[
x_i^2\le A:=\frac{e}{pu+s},\qquad
y_j^2\le \frac{e}{Q},\qquad Q:=puvR^2+svX+s.
\]

For fixed \(x,y,C\), the SNR is increasing in \(|T|^2\), so \(|T|=\sum_jy_j\). For fixed \(R,X\), Cauchy’s inequality \(Y\ge(\sum_jy_j)^2/n\) shows that the jointly optimal vector is
\[
y_1^2=\cdots=y_n^2=\frac eQ .
\]
The resulting SNR is
\[
\gamma=
\frac{puvwn^2eR^2}
{\tau puvR^2+sv(\tau+ewn^2)X+s(\tau+ewn)}.
\]
For fixed \(R\),
\[
X\ge \frac{R^2}{m},\qquad 0\le R\le m\sqrt A,
\]
with equality attainable by equal, coherently phased \(x_i=R/m\). Substitution shows the SNR is nondecreasing in \(R\), so \(R=m\sqrt A\). Thus every element operates at its own constraint boundary:
\[
x_i^2=A,\qquad
y_j^2=\frac e{s+svmA+puvm^2A},
\]
with coherent phases.

Using \(\beta^3/(uvw)=d_0^2d_1^2d_2^2\), the normalized optimum is

\[
\boxed{\displaystyle
\xi=
\frac{
\sigma_0^2\sigma_{\mathrm I}^2\!\left(P_{\mathrm B}\beta d_1^2d_2^2+\sigma_{\mathrm I}^2d_0^2d_1^2d_2^2\right)
+P_{\rm e}M_1\sigma_0^2\sigma_{\mathrm I}^2\beta d_0^2d_2^2
+P_{\rm e}M_1^2\sigma_0^2P_{\mathrm B}\beta^2d_2^2
+P_{\rm e}M_2\sigma_{\mathrm I}^2\beta\!\left(P_{\mathrm B}\beta d_1^2+\sigma_{\mathrm I}^2d_0^2d_1^2\right)
+P_{\rm e}^2M_1M_2^2\sigma_{\mathrm I}^2\beta^2d_0^2
}{P_{\rm e}^2M_1^2M_2^2}}
\]

</details>

---
