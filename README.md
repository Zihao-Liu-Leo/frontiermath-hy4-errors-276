# FrontierMath-1K — `HY4 (Hy-dev1016-R2)` 276 道错题全集与模型作答档案

本仓库完整收录了在 **1,000 道研究级 arXiv 数学短答案评测集（FrontierMath / MathArena `ArXivMath` 标准协议）** 上，`HY4`（`Hy-dev1016-R2`）未能得分的全部 **276 道题目**（全集得分 `724 / 1,000 = 72.40%`，错题含 `275` 道答案判错 + `1` 道 4 小时超时），供上游团队逐题复盘模型推理瓶颈、工具验算行为与参考答案边界。

- **快速在线浏览**：[**点击查看全部 276 道错题总索引 (`browse/INDEX.md`)**](browse/INDEX.md)（支持按学科分类在线直接阅读题面、标准答案、`HY4` 完整作答与 Judge 逐题判错评语）
- **单文件全量结构化数据**：[`data/hy4_errors_276.jsonl`](data/hy4_errors_276.jsonl)（`1.9 MB`，含完整题面、论文出处、`HY4` 完整回复、`gpt-6.1-sol` 判卷评语与 `Qwen3.8-27B` 无提示/带提示判卷记录）
- **单题完整沙盒思维链与代码执行轨迹**：[`traces/problem_XXXX.jsonl.gz`](traces/)（共 276 个压缩轨迹包，记录每一轮思维链 `reasoning` 与每一次 Python / SageMath 执行命令及输出）

---

## 1. 评测协议与模型配置说明

| 项目 | 配置详情 |
|---|---|
| **题源基准池** | 从 arXiv 论文提取并经自包含性与原文证据核验的研究级可计算数学题库；全部入选题目均满足 **`Qwen3.8-27B`（`effort=max`, 4h 沙盒）无提示作答得分为 `0%`**，且与 `arxivmath-0926`、`brokenarxiv-0926`、`libra100` 零重叠 |
| **1,000 题分层采样** | 覆盖全部 **58 个主 arXiv 分类**（101 个细分子类标签），严格满足单篇论文最多入选 1 题 |
| **被测模型 (`HY4`)** | `Hy-dev1016-R2`（注：客户端配置 `model_reasoning_effort = xhigh`，混元 Responses API 后端实际回显映射为 `reasoning.effort = high`；尚未启用后端 `max` 档） |
| **执行环境 (FrontierMath / MathArena 标准)** | `Codex 0.164.0` + 断网隔离沙盒（内置 Python 3.12、NumPy、SciPy、SymPy、Z3 及 SageMath 9.5），单题墙钟时限 **4 小时（14,400 秒）**，模型最终提交 `\boxed{}` 短答案 |
| **独立判卷模型 (Judge)** | `gpt-6.1-sol`（`reasoning_effort = high`），采用上游 MathArena `judge.yaml` 数学等价性严格判分协议（`0 / 1` 二值计分） |
| **全集总体表现** | **`724 / 1,000 (72.40%)` 正确** · **`276 / 1,000 (27.60%)` 未得分**（`275` 题判 `0` 分 + `1` 题满 4h 超时） |

---

## 2. 错题多维统计分布

### 2.1 按学科大类 (`field`) 分布

| 学科大类 | `HY4` 错题数 | 1,000 题总样本数 | 错题率 | 对应全集准确率 |
|---|---:|---:|---:|---:|
| `geometry` | **83** | 277 | 30.0% | 70.0% |
| `algebra` | **51** | 198 | 25.8% | 74.2% |
| `discrete` | **28** | 178 | 15.7% | 84.3% |
| `analysis` | **56** | 177 | 31.6% | 68.4% |
| `unknown` | **33** | 89 | 37.1% | 62.9% |
| `other` | **25** | 81 | 30.9% | 69.1% |

### 2.2 按 `Qwen3.8-27B` 带答案提示可解性 (`hint_solved`) 分布

| 切片 | `HY4` 错题数 | 1,000 题总样本数 | 错题率 | 说明 |
|---|---:|---:|---:|---|
| `hint_solved = False` | **205** | 604 | 33.9% | `Qwen3.8-27B` 给答案提示仍失败的硬核题 |
| `hint_solved = True` | **71** | 396 | 17.9% | `Qwen3.8-27B` 无提示失败、但给答案提示曾证出的题 |

### 2.3 按主 `arXiv` 分类浏览错题详单（点击分类名直接查看题目与作答）

| 主分类 | 错题数 / 该类总题数 | 该类准确率 | 在线题册链接 |
|---|---:|---:|---|
| `math.DG` | **19** / 63 | 69.8% | [查看 `math.DG` 全部 19 道错题 →](browse/by_category/math_DG.md) |
| `math.GT` | **18** / 47 | 61.7% | [查看 `math.GT` 全部 18 道错题 →](browse/by_category/math_GT.md) |
| `cs.IT` | **17** / 56 | 69.6% | [查看 `cs.IT` 全部 17 道错题 →](browse/by_category/cs_IT.md) |
| `math.AT` | **15** / 41 | 63.4% | [查看 `math.AT` 全部 15 道错题 →](browse/by_category/math_AT.md) |
| `math.NT` | **15** / 57 | 73.7% | [查看 `math.NT` 全部 15 道错题 →](browse/by_category/math_NT.md) |
| `math.OC` | **15** / 33 | 54.5% | [查看 `math.OC` 全部 15 道错题 →](browse/by_category/math_OC.md) |
| `math.AG` | **14** / 81 | 82.7% | [查看 `math.AG` 全部 14 道错题 →](browse/by_category/math_AG.md) |
| `math.CO` | **14** / 103 | 86.4% | [查看 `math.CO` 全部 14 道错题 →](browse/by_category/math_CO.md) |
| `math.NA` | **13** / 23 | 43.5% | [查看 `math.NA` 全部 13 道错题 →](browse/by_category/math_NA.md) |
| `math.CV` | **12** / 33 | 63.6% | [查看 `math.CV` 全部 12 道错题 →](browse/by_category/math_CV.md) |
| `math.SG` | **12** / 27 | 55.6% | [查看 `math.SG` 全部 12 道错题 →](browse/by_category/math_SG.md) |
| `cs.LG` | **9** / 12 | 25.0% | [查看 `cs.LG` 全部 9 道错题 →](browse/by_category/cs_LG.md) |
| `math.RT` | **9** / 37 | 75.7% | [查看 `math.RT` 全部 9 道错题 →](browse/by_category/math_RT.md) |
| `math.GR` | **7** / 32 | 78.1% | [查看 `math.GR` 全部 7 道错题 →](browse/by_category/math_GR.md) |
| `math.DS` | **6** / 14 | 57.1% | [查看 `math.DS` 全部 6 道错题 →](browse/by_category/math_DS.md) |
| `math.FA` | **6** / 16 | 62.5% | [查看 `math.FA` 全部 6 道错题 →](browse/by_category/math_FA.md) |
| `math.KT` | **6** / 12 | 50.0% | [查看 `math.KT` 全部 6 道错题 →](browse/by_category/math_KT.md) |
| `math.PR` | **6** / 23 | 73.9% | [查看 `math.PR` 全部 6 道错题 →](browse/by_category/math_PR.md) |
| `math.QA` | **6** / 22 | 72.7% | [查看 `math.QA` 全部 6 道错题 →](browse/by_category/math_QA.md) |
| `math.ST` | **6** / 24 | 75.0% | [查看 `math.ST` 全部 6 道错题 →](browse/by_category/math_ST.md) |
| `cs.DS` | **4** / 8 | 50.0% | [查看 `cs.DS` 全部 4 道错题 →](browse/by_category/cs_DS.md) |
| `math.AC` | **4** / 24 | 83.3% | [查看 `math.AC` 全部 4 道错题 →](browse/by_category/math_AC.md) |
| `math.CT` | **4** / 12 | 66.7% | [查看 `math.CT` 全部 4 道错题 →](browse/by_category/math_CT.md) |
| `math.LO` | **4** / 10 | 60.0% | [查看 `math.LO` 全部 4 道错题 →](browse/by_category/math_LO.md) |
| `math.RA` | **4** / 24 | 83.3% | [查看 `math.RA` 全部 4 道错题 →](browse/by_category/math_RA.md) |
| `stat.ML` | **4** / 7 | 42.9% | [查看 `stat.ML` 全部 4 道错题 →](browse/by_category/stat_ML.md) |
| `cs.DM` | **3** / 16 | 81.2% | [查看 `cs.DM` 全部 3 道错题 →](browse/by_category/cs_DM.md) |
| `math.AP` | **3** / 26 | 88.5% | [查看 `math.AP` 全部 3 道错题 →](browse/by_category/math_AP.md) |
| `math.CA` | **3** / 13 | 76.9% | [查看 `math.CA` 全部 3 道错题 →](browse/by_category/math_CA.md) |
| `math.MG` | **3** / 27 | 88.9% | [查看 `math.MG` 全部 3 道错题 →](browse/by_category/math_MG.md) |
| `math.SP` | **3** / 10 | 70.0% | [查看 `math.SP` 全部 3 道错题 →](browse/by_category/math_SP.md) |
| `quant-ph` | **3** / 12 | 75.0% | [查看 `quant-ph` 全部 3 道错题 →](browse/by_category/quant_ph.md) |
| `math.OA` | **2** / 9 | 77.8% | [查看 `math.OA` 全部 2 道错题 →](browse/by_category/math_OA.md) |
| `cond-mat.mes-hall` | **1** / 1 | 0.0% | [查看 `cond-mat.mes-hall` 全部 1 道错题 →](browse/by_category/cond_mat_mes_hall.md) |
| `cs.CC` | **1** / 1 | 0.0% | [查看 `cs.CC` 全部 1 道错题 →](browse/by_category/cs_CC.md) |
| `cs.CE` | **1** / 1 | 0.0% | [查看 `cs.CE` 全部 1 道错题 →](browse/by_category/cs_CE.md) |
| `cs.CG` | **1** / 1 | 0.0% | [查看 `cs.CG` 全部 1 道错题 →](browse/by_category/cs_CG.md) |
| `cs.CL` | **1** / 1 | 0.0% | [查看 `cs.CL` 全部 1 道错题 →](browse/by_category/cs_CL.md) |
| `nlin.CG` | **1** / 1 | 0.0% | [查看 `nlin.CG` 全部 1 道错题 →](browse/by_category/nlin_CG.md) |
| `stat.ME` | **1** / 1 | 0.0% | [查看 `stat.ME` 全部 1 道错题 →](browse/by_category/stat_ME.md) |

---

## 3. 仓库目录与字段结构说明

```text
├── README.md                        # 评测说明与分类导航总览
├── SHA256SUMS                       # 核心数据文件 SHA-256 校验和
├── data/
│   ├── hy4_errors_276.jsonl         # 276 道错题全量结构化记录（题面+标答+各模型作答+Judge评语）
│   └── summary_stats.json           # 机器可读的统计汇总
├── browse/
│   ├── INDEX.md                     # 276 道错题总索引表
│   └── by_category/*.md             # 按主 arXiv 分类组织的在线阅读题册
└── traces/
    └── problem_XXXX.jsonl.gz        # 每道错题完整的 Codex 沙盒事件流（含 reasoning 思维链与代码执行输出）
```

### `data/hy4_errors_276.jsonl` 单行 JSON Schema
- `error_rank` (`1..276`), `problem_idx` (`1..1000`), `uid`, `field`, `primary_category`, `categories`, `answer_type`
- `problem`：完整自包含 LaTeX 题面
- `ground_truth_answer`：标准参考答案
- `paper`：`arxiv_id`, `version`, `title`, `first_submitted`, `license`, `source_location`（定理/公式定位）, `source_batch`, `verification`（原文支撑理由与自包含核验记录）
- `hy4`：`model` (`Hy-dev1016-R2`), `configured_reasoning_effort` (`xhigh`), `effective_backend_effort` (`high`), `status`, `solve_duration_sec`, `n_turns`, `n_shell_commands`, `usage`, `extracted_boxed_answer`, `final_response_markdown`（完整最终回复全文）, `trace_file`
- `judge`：`model` (`gpt-6.1-sol`), `reasoning_effort` (`high`), `score` (`0`), `assessment`（完整判错分析评语）
- `qwen3_8_27b`：`unhinted_n_attempts`, `unhinted_attempts`（每次无提示失败状态与 effort）, `hinted_n_attempts`, `hint_solved`
