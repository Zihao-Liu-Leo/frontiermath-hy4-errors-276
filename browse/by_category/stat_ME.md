# `stat.ME` — HY4 (`Hy-dev1016-R2`) 错误题目详单（1 / 1 题未得分）

[← 返回 README 总览](../../README.md) · [← 返回 276 题全索引](../INDEX.md)

| 错题序号 | 原题号 (`problem_idx`) | 领域 | 论文 (`arXiv`) | `27B` 带提示解出 | `HY4` 状态 / 耗时 / 命令数 |
|---:|---:|---|---|:---:|---|
| [#12](#problem-48) | `48` | `other` | [`2608.04814`](https://arxiv.org/abs/2608.04814) | 是 (`True`) | `completed` · 13.1m · 0 cmds |

---

<a id="problem-48"></a>
## Problem `48` (Error #12) — `stat.ME` · `formula`

- **来源论文**：[Constructing Large Orthogonal Minimally Aliased Response Surface Designs Through Enumeration and Combination of Weighing Designs](https://arxiv.org/abs/2608.04814) (`2608.04814v1` · 分类 `stat.ME, math.ST, stat.TH` · 批次 `qgen39_v9z`)
- **原文定位**：`Appendix E (label app:7)`
- **`Qwen3.8-27B` 作答记录**：无提示 `1` 次全部失败（`attempt#1:fail_answer(effort=max)`） · 带答案提示解出：`True`（尝试 `1` 次）
- **`HY4 (Hy-dev1016-R2)` 运行统计**：状态 `completed` · 耗时 `13.1 min (788s)` · 轮数 `1` · Shell/Python/Sage 命令 `0` 次 · Output Tokens `37,273` · [下载完整沙盒轨迹 (`traces/problem_0048.jsonl.gz`)](../../traces/problem_0048.jsonl.gz)

### 完整题面 (Problem Statement)

Consider weighing designs W ∈ {0,±1}^{m×z} (each column has exactly k non-zero entries, W'W = kI_z) and the associated three-level foldover designs D = [W; -W]. For a design with z factors, let II be the block of the correlation matrix of the second-order model matrix (intercept excluded) holding the correlations among the two-factor interaction columns; it contains N_z^{II} = binom(z,2)^2 entries, and its average absolute correlation is AAC^{(II)} = (1/N_z^{II}) Σ_{i,j} |r_{ij}| over all these entries. When one extra factor column is appended to W, every II-entry already present for the z-factor design is unchanged in the (z+1)-factor design, so only entries involving the new factor are new; all absolute correlations lie in [0,1]. Let two z-factor designs A and B satisfy AAC^{(II)}(B) - AAC^{(II)}(A) = Δ > 0. Give, as a closed-form function of z, the sharp threshold Δ*(z) with the property that Δ > Δ*(z) makes it impossible for any one-column extensions A', B' to reverse the ordering of AAC^{(II)}, while for Δ < Δ*(z) a reversal is possible in the extreme configuration of new correlations (the bound being attained there).

### 标准答案 vs `HY4` 抽取答案

- **标准答案 (Ground Truth)**：
```latex
\Delta^*(z)=\frac{1-\rho}{\rho}=\frac{4z}{(z-1)^2},\qquad \rho=\left(\frac{z-1}{z+1}\right)^2
```
- **`HY4` 提取的 `\boxed{}` 答案**：
```latex
\Delta^*(z)=\frac{z^3-z}{\binom z2^2}
=\frac{4(z+1)}{z(z-1)}
```

### Judge (`gpt-6.1-sol`, `effort=high`) 判卷评语

> The boxed final answer, \(\frac{4(z+1)}{z(z-1)}\), is not mathematically equivalent to the authoritative reference threshold \(\frac{4z}{(z-1)^2}\).

<details>
<summary><b>点击展开 HY4 (<code>Hy-dev1016-R2</code>) 完整最终作答全文 (<code>last-message.md</code>)</b></summary>

Let \(n_z=\binom z2\), so \(N_z^{II}=n_z^2\). After adding one factor,
\[
n_{z+1}=n_z+z,\qquad
N_{z+1}^{II}-N_z^{II}=(n_z+z)^2-n_z^2=z^3.
\]

Since the average counts diagonal entries too, among these \(z^3\) new entries there are \(z\) new diagonal entries, each fixed with absolute correlation \(1\). Hence the remaining freely bounded new contribution has size \(z^3-z\).

Let \(S_z(D)=N_z^{II}\,\mathrm{AAC}^{(II)}(D)\). For an extension \(D'\),
\[
S_{z+1}(D')=S_z(D)+X_{D'},
\qquad z\le X_{D'}\le z^3.
\]
Thus
\[
S_{z+1}(A')-S_{z+1}(B')
= -\Delta N_z^{II}+X_{A'}-X_{B'}
\le -\Delta N_z^{II}+z^3-z.
\]
So no strict reversal is possible whenever
\[
\Delta\ge \frac{z^3-z}{N_z^{II}}.
\]
Conversely, below this value the extremal choice \(X_A=z^3\), \(X_B=z\) gives \(S_{z+1}(A')-S_{z+1}(B')>0\), reversing the ordering; equality gives only a tie.

Therefore, for \(z\ge2\),
\[
\boxed{\Delta^*(z)=\frac{z^3-z}{\binom z2^2}
=\frac{4(z+1)}{z(z-1)}}.
\]

</details>

---
