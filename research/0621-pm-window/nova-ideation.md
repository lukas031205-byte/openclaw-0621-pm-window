# Nova Ideation — 0621-PM Standouts (Scalpel-corrected)

**Agent**: Nova | **Input**: standouts.json + scalpel-review.md | **Model**: MiniMax-M2.7
**Run**: 0621-PM (rwr_mqn585vi_3394daa6)

---

## 1. Per-Standout Resonance Notes

| Paper | Resonance / Gap / Leverage |
|-------|--------------------------|
| **OpenClaw-Skill** (2606.16774, CSTS) | KAS 的 OpenClaw 是 flat skill invocation，没有 tree search 结构——这是差距也是差异化空间 |
| **Skill-to-LoRA** (2606.16769) | SKILL.md → LoRA 直接对齐 KAS 的 skill 分发工作；但没代码，thin method——可作为 idea 补全的 target |
| **MaxCode** (2606.15994, 24⭐) | ICL-driven code migration pattern 可以借鉴到 harness 自己的代码生成/演化；CPU-feasible，demo 价值高 |
| **Visual-Seeker** (2606.15231) | multimodal search agent，但视觉 reasoning state 没有被 harness 捕获——可嫁接 memory 层 |
| **IRTS-ToolBench** (2606.15107) | 1700-Q TSQA benchmark，tool-grounded reasoning 评估扎实；time-series domain 太窄，但 benchmark 设计方法值得参考 |
| **ToolMenuBench** (2606.15508) | Tool filtering 策略评估，CPU-feasible；和 KAS 的 tool-use 方向直接相关，mini-project 好下手 |
| **LLM-as-Code** (2606.15874) | Token explosion + control-flow hallucination 是 harness 级真实痛点——Scalpel 确认是 position paper，但问题本身值得在 KAS 的 work 里正面回应 |
| **Looking≠Picking** (2606.16364) | Tool selection failure 的 mechanistic 解释——这方向做 PhD 可发表性好，interpretability + tool use 交叉 |

---

## 2. 3 个跨 Standout 合成 Idea

### Idea A: Skill-Weighted LoRA Adaptation for Agent Harnesses

**组成**: OpenClaw-Skill 的 skill tree search 框架 + Skill-to-LoRA 的行为蒸馏思路 + KAS 自己的 SKILL.md 格式

**核心命题**: 当 agent 在 skill tree 上做 search 时，不是把所有可用 skill 都塞进 context，而是动态选择 top-k skill subtree，用 LoRA adapter 承接这些 skill 的行为模式，从而**解决 context window pressure**。

**可发表性**: 高——skill + efficiency + adaptation 三者交叉是空白，Shunyu Liu 组做了 tree search 但没做 compression，Skill-to-LoRA 做了 compression 但没做 tree search。

**KAS 差异点**: 他有 OpenClaw harness + SKILL.md 格式可以直接当实验载体，不需要从零构建。

### Idea B: Harness-Level Tool Selection Interpretability

**组成**: Looking≠Picking 的 attention-segment 分析 + ToolMenuBench 的 filtering 策略评估 + KAS 的 harness observability

**核心命题**: 现有 tool selection 工作都是 end-to-end 评估（选对了没有），但**没有 harness 级的中间可解释层**——为什么这个 tool 被 filter 掉了？attention 在看哪个 function signature token？把这个机制做出来，既是 PhD 申请的差异化，也是实际调试 agent 的工具。

**可发表性**: 高——interpretability + tool use 交叉口目前很空，LLM-as-Code 也佐证了社区对 agent 内部机制的饥饿感。

**KAS 差异点**: 他有 OpenClaw 的 tool 调用路径，可以直接埋探针。

### Idea C: In-Context Framework Migration via Agentic Harness Evolution

**组成**: MaxCode 的 PyTorch→JAX ICL migration pattern + LLM-as-Code 的 token explosion 分析

**核心命题**: 不是迁移 model weights，而是**让 harness 自己用 ICL example 的方式学习怎么把自己的 tool/skill 集合从旧格式迁移到新格式**——例如把 OpenClaw 的 SKILL.md v1 格式通过 few-shot example 自动升级到 v2 格式。

**可发表性**: 中——更偏 systems，但解决了实际痛点；可以作为 workshop paper 试水。

**KAS 差异点**: 他有真实 harness 代码和真实 migration 需求，不是 synthetic 例子。

---

## 3. 推荐 Mini-Project（CPU-Feasible，1 周可跑通 Demo）

### Mini-Project 1 ⭐⭐⭐: SKILL.md 驱动的动态 Tool Filter + 解释界面

**目标**: 基于 ToolMenuBench 的 filtering 策略，用 OpenClaw 的 SKILL.md 作为 skill metadata，在本地 LLM（Qwen2.5-7B / DeepSeek-7B）上跑通一个 demo：

- 给定一个 task description，从 SKILL.md 检索 relevant skills
- 用 retrieval score 过滤 tool menu（模拟 ToolMenuBench 场景）
- **输出可视化**: 展示每个 tool 被选/拒的原因（text + attention heatmap proxy）

**为什么可做**: CPU-feasible（7B model），数据格式已有（SKILL.md），ToolMenuBench 有 benchmark 设计可以抄作业。

**交付物**: GitHub repo + demo 视频，足够放进 PhD application 的 "side projects"。

**风险**: 低——主要工作是 glue code，核心逻辑不超过 300 行。

### Mini-Project 2 ⭐⭐: Harness 内置 Tool Selection Failure Logger

**目标**: 借鉴 Looking≠Picking 的问题意识，在 OpenClaw 里加一个 lightweight tracing layer：

- 每次 tool call，记录：task context, selected tool, rejected tools, attention proxy（如 token overlap score）
- 跑 IRTS-ToolBench 或 ToolMenuBench 的 subset，积累 failure case
- 分析 failure pattern，产出 structured report

**为什么可做**: 不需要训练，不需要大模型，纯 logging + analysis。

**交付物**: OpenClaw 内置的 `tool-call-trace` 模块 + 100 条 failure case 的分析笔记。

**风险**: 极低，但需要跑 benchmark 数据；IRTS-ToolBench 有 GitHub repo，可以直接用。

---

## Summary

| Priority | Idea | Why Now |
|----------|------|---------|
| 1 | Skill-Weighted LoRA Adaptation (Idea A) | Openness + efficiency + adaptation gap, Shunyu Liu 还没做 compression |
| 2 | Harness-Level Tool Selection Interpretability (Idea B) | Interpretability + tool use 是 PhD 申请的差异化点 |
| 3 | In-Context Harness Evolution (Idea C) | 实用 systems 工作，可作 workshop 起点 |

**Recommended first action for KAS**: Mini-Project 1 (Tool Filter demo) — CPU-feasible, 1 周可出 demo, 直接对接 PhD application 的 side projects section。
