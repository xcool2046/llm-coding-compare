# GPT‑5.2 vs Gemini 3 Pro vs Claude Opus 4.5（编程能力对比）研究笔记

## 0. 范围与方法

本笔记聚焦三个模型的**编程/软件工程能力**，优先采信**官方发布与官方引用的公开基准**，并辅以基准本身的权威链接用于解释指标含义。  
检索与采信顺序：官方发布 → 官方 benchmark 表/图 → benchmark 官方站点/论文 → 业内工具方早测引用（若来自官方发布）。  

## 1. 可信来源（官方/权威）

### OpenAI / GPT‑5.2
- GPT‑5.2 官方发布（含 SWE‑bench Pro / Verified 数据、coding 质变描述）：  
  https://openai.com/index/introducing-gpt-5-2/

### Google DeepMind / Gemini 3 Pro
- Gemini 3 官方模型页（含 LiveCodeBench Pro、Terminal‑Bench 2.0、SWE‑bench Verified 等编程相关指标及对比表）：  
  https://deepmind.google/models/gemini/

### Anthropic / Claude Opus 4.5
- Claude Opus 4.5 官方发布（含 SWE‑bench Verified SOTA 图、与 Sonnet 4.5 的提升幅度与 token 效率、Terminal Bench 提升说明）：  
  https://www.anthropic.com/news/claude-opus-4-5
- Claude Opus 4.5 system card（方法学与更完整的评测细节）：  
  https://www.anthropic.com/claude-opus-4-5-system-card

### 评测基准本体（权威第三方）
- SWE‑bench / SWE‑bench Verified Leaderboards：  
  https://www.swebench.com/  
  论文与代码仓库：https://github.com/swe-bench/SWE-bench
- LiveCodeBench（竞争式编程/生成代码质量）：
  https://livecodebench.github.io/

## 2. 关键编程指标速览（来自官方）

| 指标（官方口径） | GPT‑5.2 | Gemini 3 Pro | Claude Opus 4.5 |
|---|---:|---:|---:|
| SWE‑bench Verified（Agentic coding，单次尝试） | **80.0%**（GPT‑5.2 Thinking） | 76.2% | 官方宣称 SOTA；中等 effort **≈追平 Sonnet 4.5 最佳**且**‑76% 输出 token**；高 effort **+4.3pp**超 Sonnet 4.5 且**‑48% 输出 token** |
| SWE‑Bench Pro（多语言、抗污染更强） | **55.6%**（GPT‑5.2 Thinking） | 官方未给该项 | 官方未给该项 |
| LiveCodeBench Pro（竞争式编码 Elo） | 官方未给该项 | **2439** | 官方未给该项 |
| Terminal‑Bench 2.0（终端 Agent 编码） | 官方未给该项 | **54.2%** | 官方宣称较 Sonnet 4.5 **+15% 相对提升** |

> 说明：Gemini 3 官方表中还给出了 Claude Sonnet 4.5（77.2%）与 GPT‑5.1（76.3%）在 SWE‑bench Verified 的对比，用于定位代际差异。来源同上 Gemini 3 官方页。

## 3. 各模型编程能力要点（官方描述提炼）

### 3.1 GPT‑5.2（OpenAI）

**核心改进**
- 明确把“写代码、工具调用、长上下文与复杂多步项目”列为主要升级方向。  
  来源：https://openai.com/index/introducing-gpt-5-2/
- 在真实软件工程基准上提升：  
  - SWE‑Bench Pro 55.6%（比 GPT‑5.1 Thinking 50.8%）  
  - SWE‑bench Verified 80.0%（比 GPT‑5.1 Thinking 76.3%）  
  来源同上。

**典型优势（面向编程）**
- 更可靠的生产级调试、需求实现、跨文件/跨模块重构与端到端交付；官方把这类“复杂真实任务 end‑to‑end”作为重点能力。  
  来源：https://openai.com/index/introducing-gpt-5-2/
- 前端工程能力额外增强（含复杂/非常规 UI 与 3D 相关工作）。  
  来源同上。

**潜在限制（从官方口径侧推）**
- 思考型（Thinking/Pro）虽然更强，但生成耗时更长、成本更高；需要根据任务难度选型。  
  来源同上关于 Instant/Thinking/Pro 的定位说明。

### 3.2 Gemini 3 Pro（Google DeepMind）

**核心改进**
- Gemini 3 系列主打更强的推理、工具使用与“agentic coding”，官方描述为“vibe coding and agentic coding 的最佳模型”。  
  来源：https://deepmind.google/models/gemini/

**编程相关官方数据**
- LiveCodeBench Pro Elo 2439（显著高于 Gemini 2.5 Pro 的 1775）。  
  来源同上表格。
- Terminal‑Bench 2.0 54.2%（高于 Gemini 2.5 Pro 32.6%）。  
  来源同上表格。
- SWE‑bench Verified 76.2%（高于 Gemini 2.5 Pro 59.6%）。  
  来源同上表格。

**典型优势**
- 长上下文用于跨仓库/跨子系统任务更好；官方客户早测引用（Cline、Cursor、JetBrains、GitHub 等）强调了复杂长周期编码、前端质量与在开发工具中更高的解题准确率。  
  来源：https://deepmind.google/models/gemini/

**潜在限制**
- 官方未提供 SWE‑Bench Pro（多语言强抗污染）等指标，真实多语言工程落地仍需结合场景验证。

### 3.3 Claude Opus 4.5（Anthropic）

**核心改进**
- 官方定位：当前“世界上最好的 coding/agents/computer use 模型”。  
  来源：https://www.anthropic.com/news/claude-opus-4-5
- 在真实软件工程（SWE‑bench Verified）上官方宣称 SOTA，并强调更少的幻觉与更强的长期 agent 执行稳定性。  
  来源同上。

**编程相关官方证据**
- SWE‑bench Verified：  
  - 中等 effort：追平 Sonnet 4.5 的最佳成绩，但输出 token ‑76%。  
  - 最高 effort：比 Sonnet 4.5 高 4.3 个百分点，同时输出 token ‑48%。  
  来源：https://www.anthropic.com/news/claude-opus-4-5
- Terminal Bench：官方引用指出 Opus 4.5 相对 Sonnet 4.5 有约 15% 的提升（长期终端 agent 编码任务）。  
  来源同上。

**典型优势**
- “长视野、自治式编码”能力突出；官方多处强调 30 分钟级自治 coding session 的一致性与更低的工具/构建/lint 错误。  
  来源同上。
- token 效率显著更好，尤其适合需要多轮工具调用与中长时程 agent 工作的工程流。  
  来源同上。

**潜在限制**
- 官方发布在表格中较少给出绝对分数（偏重相对提升与效率）；对外横向对比时，需要结合同基准的其他官方公布结果。

## 4. 综合对比结论（面向“编程能力选型”）

1. **硬基准领先面**  
   - GPT‑5.2 Thinking 在 SWE‑bench Verified（80.0%）与 SWE‑Bench Pro（55.6%）上给出清晰领先数据，代表“真实工程修复 + 多语言工程能力”均处顶尖。  
   - Gemini 3 Pro 在竞争式编码（LiveCodeBench Elo 2439）与终端 agent 编码（Terminal‑Bench 54.2%）方面优势明显，并在 SWE‑bench Verified 追到第一梯队（76.2%）。  
   - Claude Opus 4.5 官方宣称 SWE‑bench Verified SOTA，且以更少 token 达到/超过 Sonnet 4.5 的最佳表现，强调“同等或更高正确率 + 明显更省 token 的 agentic coding”。

2. **偏好与场景**  
   - **全栈/生产级修复、跨语言工程重构**：优先 GPT‑5.2 Thinking/Pro。  
   - **前端/交互生成、长上下文跨仓库任务、竞赛式编码**：Gemini 3 Pro 具备显著官方优势。  
   - **长周期自治 agent（终端/多工具/多轮计划执行）与 token 效率敏感场景**：Claude Opus 4.5 更合适。

3. **现实建议**  
   - 三者已在编程维度进入“同一梯队”，差异更多体现在**长时程 agent 稳定性、对多语言/前端的偏科、以及单位 token 产出的性价比**。  
   - 实际落地时，应对自己的代码库跑一套**小规模 hold‑out 任务集**，按“正确率 × 工时节省 × 成本”做最终选型。

