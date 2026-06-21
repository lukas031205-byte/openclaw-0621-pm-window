# Kernel Artifact: Scout 0621-PM Verified Standouts

**Run**: 0621-PM (rwr_mqn585vi_3394daa6)
**Date**: 2026-06-21 PM CST
**Source**: arXiv cs.AI 2606.14999-18000 (159 papers scanned)
**Verified by**: Scalpel (GitHub API check 2026-06-21 12:37 UTC)

## Tier Summary

| Tier | Count | Description |
|------|-------|-------------|
| T1 actionable | 2 | Conf ≥8 + verified GH repo (immediate follow) |
| T2 strong watch | 2 | Conf 7 + verified GH (promising, fresh) |
| T3 method paper | 4 | Conf 7, no code yet (watch for release) |
| T4 skip | 7 | Conf ≤6 (low priority / out of focus) |

## T1 Actionable (clone + benchmark now)

### 1. MaxCode (2606.15994) — 24⭐
- **Title**: Agentic Framework for Deep Learning workload migration via In-Context Learning (MaxCode)
- **Authors**: Qiyue Liang, Steven Ingram, George Vanica
- **Repo**: https://github.com/AI-Hypercomputer/accelerator-agents (200 OK, 24⭐, 4 forks, last push 2026-06-21)
- **Method**: PyTorch → JAX migration agent via in-context learning examples
- **KAS relevance**: Agent harness design, in-context learning vs fine-tuning tradeoffs
- **Action**: Clone + reproduce migration on a small PyTorch model, compare to SkillOpt-style skill invocation

### 2. IRTS-ToolBench (2606.15107) — 0⭐
- **Title**: Towards Verifiable Agentic Data Science: Solving Irregular TSQA Via Tool-Grounded Reasoning
- **Authors**: Sanhorn Chen, Xiaoyang Chen, Boyu Liu
- **Repo**: https://github.com/SanhornC/IRTS-ToolBench (200 OK, 0⭐, 1700-Q TSQA benchmark, 10 task types × 13 domains)
- **Method**: Irregular time-series QA with tool-grounded agentic reasoning
- **KAS relevance**: Tool-use evaluation, agentic benchmark design
- **Action**: Run benchmark with a baseline LLM agent, report on tool-grounded reasoning quality

## T2 Strong Watch (fresh, 0-4⭐, but real)

### 3. Visual-Seeker (2606.15231) — 4⭐
- **Title**: Visual-Seeker: Towards Visual-Native Multimodal Agentic Search via Active Visual Reasoning
- **Repo**: https://github.com/ZhengboZhang/Visual-Seeker (200 OK, 4⭐, created 2026-06-08)
- **Method**: Multimodal agentic search with active visual reasoning (vs Visual-RAG/MM-ReAct lineage)

### 4. ToolMenuBench (2606.15508) — 0⭐
- **Title**: Benchmarking Tool-Menu Filtering Strategies for Reliable and Efficient LLM Agents
- **Repo**: https://github.com/R-Suresh/ToolMenuBench (200 OK, 0⭐, created 2026-06-13)
- **Method**: Tool menu filtering benchmark (13 pages, 15 tables)
- **KAS relevance**: Directly applicable to OpenClaw skill/tool invocation — **could be a CPU-feasible replication study**

## T3 Method Paper (no code, watch for release)

| arXiv | Title | Why watch |
|-------|-------|-----------|
| 2606.16774 | OpenClaw-Skill (Shunyu Liu group) | Collective Skill Tree Search — direct thematic overlap with skill research |
| 2606.16613 | CoffeeBench (SakanaAI) | 90-day multi-agent economy benchmark; repo under embargo |
| 2606.15874 | LLM-as-Code Agentic Programming | KDD 2026 AgenticSE workshop, critiques LLM orchestrator token waste |
| 2606.16364 | Looking≠Picking | Mechanistic interp: attention to tool-definition segments, not visual presence |

## T4 Skip

2606.16328 AdaSTORM (404), 2606.16987 HTS (domain-specific), 2606.16558 ROSA-RL (RL on roundabouts, out of focus), 2606.15591 Physics-Gen, 2606.15862 RetailBench v2, 2606.16307 StateGen, 2606.16769 Skill-to-LoRA (thin method, no code).

## File Manifest

- `standouts.json` — Scout's raw 15 standouts
- `standouts-verified.json` — Scalpel-corrected, tiered, GitHub-verified
- `abstracts.json` — Top-20 abstracts
- `listing.json` — All 159 papers in range
- `scored.json` — 135 keyword-scored candidates
- `standouts-report.md` — Scout's markdown summary
- `scalpel-review.md` — Scalpel falsification report

## Recommended Next Steps for KAS

1. **Tonight**: Clone IRTS-ToolBench, run baseline eval on a small LLM (CPU-feasible)
2. **This week**: Read OpenClaw-Skill paper + Skill-to-LoRA paper; draft a 1-page synthesis of skill-distribution approaches
3. **Watch**: CoffeeBench (SakanaAI) for embargo lift; MaxCode for upcoming PRs
4. **Mini-project idea**: Use ToolMenuBench's filtering strategies as a baseline for OpenClaw's skill invocation filtering — direct extension, CPU-feasible
