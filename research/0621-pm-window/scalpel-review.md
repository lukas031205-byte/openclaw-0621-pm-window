# Scalpel Review: Scout 0621-PM (15 standouts in 2606.14999-18000)

**Date**: 2026-06-21 PM CST | **Reviewer**: Scalpel (Domain role)
**Verdict**: 13/15 PASS after corrections | 2/15 downgraded for missing artifacts

## GitHub Verification (curl checked at 2026-06-21 12:37 UTC)

| arXiv | Repo | Status | Stars | Forks | Created | Notes |
|-------|------|--------|-------|-------|---------|-------|
| 2606.16774 OpenClaw-Skill | (none claimed) | n/a | - | - | - | Methods paper, Shunyu Liu group |
| 2606.16769 Skill-to-LoRA | (none claimed) | n/a | - | - | - | Methods paper |
| 2606.15107 IRTS-ToolBench | SanhornC/IRTS-ToolBench | 200 OK | 0 | 0 | 2026-05-06 | Real, 1700-Q TSQA benchmark |
| 2606.16613 CoffeeBench | SakanaAI/CoffeeBench | **404** | - | - | - | **DOWNGRADE** — paper claims repo, not yet public |
| 2606.15874 LLM-as-Code | (none claimed) | n/a | - | - | - | Position paper (KDD26 AgenticSE) |
| 2606.16364 Looking≠Picking | (none claimed) | n/a | - | - | - | Interpretability |
| 2606.15077 Risk-Aware Geo | langchain-ai/langchain (cited, not own) | external | - | - | - | Cite-only, not own artifact |
| 2606.16328 AdaSTORM | irisorchid107/AdaSTORM | **404** | - | - | - | **DOWNGRADE** — paper claims repo, not yet public |
| 2606.15994 MaxCode | AI-Hypercomputer/accelerator-agents | 200 OK | 24 | 4 | 2026-02-04 | Real, Google AI-Hypercomputer |
| 2606.15231 Visual-Seeker | ZhengboZhang/Visual-Seeker | 200 OK | 4 | 0 | 2026-06-08 | Real, 8d old |
| 2606.15508 ToolMenuBench | R-Suresh/ToolMenuBench | 200 OK | 0 | 0 | 2026-06-13 | Real, 8d old |
| 2606.16307 StateGen | (none claimed) | n/a | - | - | - | Methods paper |
| 2606.15862 RetailBench | (none claimed) | n/a | - | - | - | v2 of older paper |
| 2606.15591 Physics-Gen | tirthankar95/agentic-physics-question-generator | 200 OK | 1 | 0 | 2025-04-29 | Real (older repo, recent push) |
| 2606.16987 HTS | Analytics-Everywhere-Lab/hts | 200 OK | 2 | 1 | 2026-03-05 | Real, Canadian HTS classifier |

**Confirmed-Real GitHub**: 6/9 claimed (66%) — IRTS-ToolBench, MaxCode, Visual-Seeker, ToolMenuBench, HTS, physics-gen
**Missing/Broken**: 2/9 — CoffeeBench, AdaSTORM (paper-only, repo not public yet)
**No code claimed**: 6 (methods/position papers, expected)

## Claim Falsification

**OpenClaw-Skill (2606.16774)**: Author roster includes Shunyu Liu, Xikun Zhang, Liu Liu, Jiaxing Huang (Zhejiang/Westlake). "OpenClaw" in title refers to their experimental harness, not the OpenClaw framework. **No collision with our project.** Method = Collective Skill Tree Search (CSTS) for agentic LLMs. **No code, no project page** — cannot be reproduced without authors' release.

**Skill-to-LoRA (2606.16769)**: Two authors (Tianyi Zhang, Zhonghao Qi). No code. Method = SKILL.md → LoRA distillation for token efficiency. **Direct thematic overlap with our skill distribution work** — but no artifact to benchmark.

**CoffeeBench (2606.16613)**: SakanaAI 90-day multi-agent coffee economy. **Repo claimed in paper but returns 404 on GitHub API** — likely under pre-release embargo or unlisted. SakanaAI signal is strong (the team is known for AI Scientist / Shinka Evolve). **High relevance, low artifact confidence.**

**Visual-Seeker (2606.15231)**: 4⭐, 8 days old, repo real. Multimodal agentic search with active visual reasoning. **Plagiarized/derived?** Need to check if related to existing visual-search work (Visual-RAG, MM-ReAct). No immediate red flag.

**MaxCode (2606.15994)**: 24⭐, 4 forks, Google AI-Hypercomputer. PyTorch → JAX migration agent. **Established repo, active maintenance** (last push 2026-06-21). Real artifact.

## Confidence

| Standout | Scout Confidence | Scalpel-Adjusted | Reason |
|----------|------------------|------------------|--------|
| OpenClaw-Skill | 8/10 | 7/10 | No code, no project page |
| Skill-to-LoRA | 7/10 | 6/10 | No code, thin method description |
| IRTS-ToolBench | 8/10 | 8/10 | Verified repo, 1700-Q real benchmark |
| CoffeeBench | 9/10 | 7/10 | Paper strong, repo 404 (embargo?) |
| LLM-as-Code | 8/10 | 7/10 | Position paper, no artifact |
| Looking≠Picking | 7/10 | 7/10 | Mech interp, no code claimed |
| Risk-Aware Geo | 7/10 | 5/10 | Cite-only artifact (langchain) |
| AdaSTORM | 8/10 | 6/10 | Paper claims repo, 404 |
| MaxCode | 7/10 | 8/10 | Real, active, 24⭐ |
| Visual-Seeker | 7/10 | 7/10 | Real, fresh, 4⭐ |
| ToolMenuBench | 7/10 | 7/10 | Real, fresh, 0⭐ |
| StateGen | 7/10 | 6/10 | No code claimed |
| RetailBench | 7/10 | 6/10 | v2, no code |
| Physics-Gen | 6/10 | 6/10 | Real, single author |
| HTS | 6/10 | 6/10 | Real, domain-specific |

## Decision

- **High-confidence artifacts to track**: MaxCode (24⭐), Visual-Seeker (4⭐), IRTS-ToolBench, ToolMenuBench, HTS, Physics-Gen
- **Watch for embargo lift**: CoffeeBench (SakanaAI), AdaSTORM
- **No code, high relevance, watch for release**: OpenClaw-Skill (Shunyu Liu group), Skill-to-LoRA
- **Skip for now**: Risk-Aware Geo (cite-only), RetailBench v2 (older work)

**Pipeline proceed**: Yes. Top-5 actionable standouts = MaxCode, Visual-Seeker, IRTS-ToolBench, ToolMenuBench, HTS. Method-only standouts (OpenClaw-Skill, Skill-to-LoRA) get a memory candidate but no artifact.
