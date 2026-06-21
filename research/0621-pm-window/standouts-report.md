# Scout 0621-PM: arXiv cs.AI 2606.14999-18000 Scan

**Window**: 2026-06-21 PM | **Source**: arxiv.org/list/cs.AI/2026-06 (HTML) + arxiv.org/abs (abstracts) | **Status**: COMPLETE

## Scope
- **Range**: 2606.14999-2606.18000 (3002 ID slots)
- **Actual papers found**: 159 in cs.AI listing (out of 2000 in June so far)
- **Method**: HTML listing page (`?show=2000`) → keyword scoring → top-20 abstract fetch → GH verification
- **Note**: arXiv API is currently rate-limiting (HTTP 429); switched to HTML listing path which still works

## Filtering Pipeline
1. Parse cs.AI listing for June 2026 (2000 papers visible)
2. Filter to 2606.14999-18000 range: 159 papers
3. Score by title/subject keywords (agent, tool, skill, memory, planning, reasoning, RL, llm, agentic, multi-agent, benchmark, framework, optim, code)
4. Threshold > 0: 135 papers
5. Top 20 by score → fetch abstract + GitHub URL → verify stars

## Top 15 Standouts (JSON)

```json
[
  {
    "arXiv_id": "2606.16774",
    "title": "OpenClaw-Skill: Collective Skill Tree Search for Agentic Large Language Models",
    "authors": ["Tianyi Lin", "Chuanyu Sun", "Jingyi Zhang", "Changxu Wei", "Huanjin Yao", "Shunyu Liu", "Xikun Zhang", "Liu Liu", "Jiaxing Huang"],
    "has_github": false,
    "github_url": null,
    "github_stars": 0,
    "has_project_page": false,
    "paper_quality": "8/10 - Tree search skill construction with collective intelligence; long-horizon planning, tool use, generalization",
    "relevance": "10/10 - DIRECT match: skills + agents + planning + tool use",
    "code_feasibility": "Not released - methods paper, RL training",
    "matched_kw": ["agent", "skill", "agentic"]
  },
  {
    "arXiv_id": "2606.16769",
    "title": "Skill-to-LoRA: From Using Skills to Learning Behaviors for Token-Efficient LLM Agents",
    "authors": ["Tianyi Zhang", "Zhonghao Qi"],
    "has_github": false,
    "github_url": null,
    "github_stars": 0,
    "has_project_page": false,
    "paper_quality": "7/10 - SKILL.md → LoRA behavior distillation for token efficiency",
    "relevance": "10/10 - DIRECT: Skills + LoRA + agent efficiency",
    "code_feasibility": "GPU-feasible - LoRA training + skill parsing",
    "matched_kw": ["agent", "skill", "llm"]
  },
  {
    "arXiv_id": "2606.15107",
    "title": "Towards Verifiable Agentic Data Science: Solving Irregular TSQA Via Tool-Grounded Reasoning",
    "authors": ["Sanhorn Chen", "Xiaoyang Chen", "Boyu Liu"],
    "has_github": true,
    "github_url": "https://github.com/SanhornC/IRTS-ToolBench",
    "github_stars": 0,
    "has_project_page": false,
    "paper_quality": "8/10 - Irregular time series QA benchmark with tool-grounded agentic reasoning",
    "relevance": "9/10 - Tool-augmented LLM agent for time series",
    "code_feasibility": "GPU-feasible - benchmark + tool calls",
    "matched_kw": ["agent", "tool", "reasoning", "agentic"]
  },
  {
    "arXiv_id": "2606.16613",
    "title": "CoffeeBench: Benchmarking Long-Horizon LLM Agents in Heterogeneous Multi-Agent Economies",
    "authors": ["Issa Sugiura", "Daichi Hattori", "Kazuo Araragi", "Keita Ogawa", "Shota Onose", "Taro Makino", "Teppei Usuki", "Takashi Ishida"],
    "has_github": true,
    "github_url": "https://github.com/SakanaAI/CoffeeBench",
    "github_stars": 0,
    "has_project_page": false,
    "paper_quality": "9/10 - 90-day multi-agent coffee economy benchmark (SakanaAI quality)",
    "relevance": "9/10 - Multi-agent + long-horizon + benchmark + heterogeneous agents",
    "code_feasibility": "GPU-feasible - LLM agent simulation (SakanaAI)",
    "matched_kw": ["agent", "llm", "multi-agent", "benchmark"]
  },
  {
    "arXiv_id": "2606.15874",
    "title": "LLM-as-Code Agentic Programming for Agent Harness",
    "authors": ["Junjia Qi", "Zichuan Fu", "Jingtong Gao"],
    "has_github": false,
    "github_url": null,
    "github_stars": 0,
    "has_project_page": false,
    "paper_quality": "8/10 - Position paper: critiques LLM orchestrator (token explosion, control-flow hallucination) → LLM-as-Code (KDD 2026 AgenticSE)",
    "relevance": "9/10 - Agentic programming + framework critique",
    "code_feasibility": "Not released - position paper",
    "matched_kw": ["agent", "llm", "agentic", "code"]
  },
  {
    "arXiv_id": "2606.16364",
    "title": "Looking Is Not Picking: An Attention-Segment Account of Tool-Selection Failures in LLM Agents",
    "authors": ["Shiyang Chen"],
    "has_github": false,
    "github_url": null,
    "github_stars": 0,
    "has_project_page": false,
    "paper_quality": "7/10 - Mechanistic interpretability: attention to tool-definition segments, not visual presence",
    "relevance": "9/10 - Tool selection + LLM agents + interpretability",
    "code_feasibility": "GPU-feasible - attention analysis",
    "matched_kw": ["agent", "tool", "llm"]
  },
  {
    "arXiv_id": "2606.15077",
    "title": "Risk-Aware LLM Agents for Geospatial Data Retrieval: Design and Preliminary Adversarial Evaluation",
    "authors": ["Kyle Gao", "Joel Cumming", "Jonathan Li"],
    "has_github": false,
    "github_url": "https://github.com/langchain-ai/langchain",
    "github_stars": 0,
    "has_project_page": false,
    "paper_quality": "7/10 - Geospatial LLM agent with adversarial eval (ISPRS Archives)",
    "relevance": "8/10 - LLM agent + retrieval + adversarial",
    "code_feasibility": "Uses LangChain (external) - GPU-feasible",
    "matched_kw": ["agent", "llm", "retrieval"]
  },
  {
    "arXiv_id": "2606.16328",
    "title": "AdaSTORM: Scaling LLM Reasoning on Dynamic Graphs via Adaptive Spatio-Temporal Multi-Agent Collaboration",
    "authors": ["Bing Hao", "Ruijie Wang", "Haodong Qian", "Yunlong Chu", "Yuhang Liu", "Yumeng Lin", "Minglai Shao", "Jianxin Li"],
    "has_github": true,
    "github_url": "https://github.com/irisorchid107/AdaSTORM",
    "github_stars": 0,
    "has_project_page": false,
    "paper_quality": "8/10 - First multi-agent framework for dynamic graph reasoning, scales to 1000-node graphs @ 90% acc",
    "relevance": "8/10 - Multi-agent + dynamic graph reasoning + LLM",
    "code_feasibility": "GPU-feasible - PyTorch implementation",
    "matched_kw": ["agent", "llm", "reasoning", "multi-agent"]
  },
  {
    "arXiv_id": "2606.15994",
    "title": "Agentic Framework for Deep Learning workload migration via In-Context Learning (MaxCode)",
    "authors": ["Qiyue Liang", "Steven Ingram", "George Vanica"],
    "has_github": true,
    "github_url": "https://github.com/AI-Hypercomputer/accelerator-agents",
    "github_stars": 24,
    "has_project_page": false,
    "paper_quality": "7/10 - PyTorch → JAX migration agent (Google AI-Hypercomputer / MaxCode)",
    "relevance": "8/10 - Agentic framework + code migration via in-context learning",
    "code_feasibility": "CPU-feasible - LLM agent + examples",
    "matched_kw": ["agent", "agentic", "framework"]
  },
  {
    "arXiv_id": "2606.15231",
    "title": "Visual-Seeker: Towards Visual-Native Multimodal Agentic Search via Active Visual Reasoning",
    "authors": ["Zhengbo Zhang", "Changtao Miao", "Jinbo Su"],
    "has_github": true,
    "github_url": "https://github.com/ZhengboZhang/Visual-Seeker",
    "github_stars": 4,
    "has_project_page": false,
    "paper_quality": "7/10 - Multimodal search agent with active visual reasoning",
    "relevance": "8/10 - Agentic search + visual reasoning + RAG-like",
    "code_feasibility": "GPU-feasible - VLM inference",
    "matched_kw": ["agent", "reasoning", "agentic"]
  },
  {
    "arXiv_id": "2606.15508",
    "title": "ToolMenuBench: Benchmarking Tool-Menu Filtering Strategies for Reliable and Efficient LLM Agents",
    "authors": ["Rahul Suresh Babu", "Laxmipriya Ganesh Iyer"],
    "has_github": true,
    "github_url": "https://github.com/R-Suresh/ToolMenuBench",
    "github_stars": 0,
    "has_project_page": false,
    "paper_quality": "7/10 - Tool menu filtering for reliable LLM agents (13 pages, 15 tables)",
    "relevance": "8/10 - Tool + LLM agent + benchmark",
    "code_feasibility": "CPU-feasible - benchmark + filtering",
    "matched_kw": ["agent", "tool", "llm", "benchmark"]
  },
  {
    "arXiv_id": "2606.16307",
    "title": "StateGen: State-Grounded Multi-Agent Synthetic Data Generation for Tool-Augmented LLMs",
    "authors": ["Rahul Khedar", "Eshita", "Sneha Teja Sree Reddy Thondapu"],
    "has_github": false,
    "github_url": null,
    "github_stars": 0,
    "has_project_page": false,
    "paper_quality": "7/10 - Synthetic data gen for tool-augmented multi-agent training",
    "relevance": "8/10 - Multi-agent + tool + LLM + synthetic data",
    "code_feasibility": "Not released - methods paper",
    "matched_kw": ["agent", "tool", "llm", "multi-agent"]
  },
  {
    "arXiv_id": "2606.15862",
    "title": "RetailBench: Benchmarking long horizon reasoning and coherent decision making of LLM agents in realistic retail environments",
    "authors": ["Linghua Zhang", "Jun Wang", "Jingtong Wu"],
    "has_github": false,
    "github_url": null,
    "github_stars": 0,
    "has_project_page": false,
    "paper_quality": "7/10 - Long-horizon retail LLM agent benchmark (v2 of 2603.16453)",
    "relevance": "8/10 - LLM agent + benchmark + long-horizon",
    "code_feasibility": "Not released - v2 of older paper",
    "matched_kw": ["agent", "llm", "reasoning", "benchmark"]
  },
  {
    "arXiv_id": "2606.15591",
    "title": "Agentic Retrieval and Reinforcement Learned Equation Chains: A Controlled Generation Framework for Complex and Novel Physics Word Problems",
    "authors": ["Tirthankar Mittra"],
    "has_github": true,
    "github_url": "https://github.com/tirthankar95/agentic-physics-question-generator",
    "github_stars": 1,
    "has_project_page": false,
    "paper_quality": "6/10 - Single author, physics word problem generation",
    "relevance": "8/10 - Agentic + RL + retrieval + framework",
    "code_feasibility": "CPU-feasible - LLM API + RL",
    "matched_kw": ["agent", "reinforcement", "agentic", "retrieval", "framework"]
  },
  {
    "arXiv_id": "2606.16987",
    "title": "Consensus-based Agentic Large Language Model Framework for Harmonized Tariff Schedule Code Classification",
    "authors": ["Truong Thanh Hung Nguyen", "Khanh Van Quynh Nguyen", "Hoang-Loc Cao"],
    "has_github": true,
    "github_url": "https://github.com/Analytics-Everywhere-Lab/hts",
    "github_stars": 2,
    "has_project_page": false,
    "paper_quality": "6/10 - Domain-specific agentic LLM for HTS classification (RTD 2026)",
    "relevance": "7/10 - Agentic framework + consensus + LLM",
    "code_feasibility": "CPU-feasible - LLM API calls",
    "matched_kw": ["agent", "agentic", "code", "framework"]
  }
]
```

## Highlights for Domain/Nova Review

**Top 3 "must watch" standouts (highest relevance to skill/agent focus):**

1. **OpenClaw-Skill (2606.16774)** — Collective Skill Tree Search (CSTS) for agentic LLMs. Authors include Shunyu Liu, Xikun Zhang, Liu Liu, Jiaxing Huang (Zhejiang University / Westlake group, known for agent work). Method: tree-search skill construction via CSN-Gen + CSN-Assess, then Collective Skill RL. **No code yet, but the method name and skill-tree framing directly intersects with our skill/agent research.**

2. **Skill-to-LoRA (2606.16769)** — Converts SKILL.md documents to LoRA adapters for token efficiency. **Direct match to our skill/agent focus** — anyone working on skill distribution should benchmark against this.

3. **CoffeeBench (2606.16613)** — SakanaAI's 90-day multi-agent coffee economy benchmark. **Long-horizon heterogeneous multi-agent evaluation** is exactly what's missing in current agent benchmarks. Repo is 404 right now (likely pre-release or private). SakanaAI signal is strong.

**Plus 6 more with confirmed GitHub** (most <5 stars, all fresh): Visual-Seeker (4⭐), MaxCode accelerator-agents (24⭐), IRTS-ToolBench (0⭐), AdaSTORM (0⭐), ToolMenuBench (0⭐), HTS (2⭐), physics-question-generator (1⭐).

## Caveats / Notes
- **arXiv API rate-limited** (HTTP 429) → used HTML listing path
- Most papers are 0-4 stars (very fresh, all from 2606 range, June 2026 submissions)
- Two papers have no GH but cite famous frameworks (langchain, langgraph, deer-flow, hermes-agent, terminal-bench) — the references may indicate inspiration rather than reuse
- **OpenClaw-Skill note**: "OpenClaw" in title refers to a real-world system the authors are working with (likely unrelated to our OpenClaw framework, but worth checking via Shunyu Liu / Liu Liu / Xikun Zhang's other publications)
- arXiv range was 2606.14999-18000 inclusive (3002 ID slots) — only 159 actual papers in cs.AI, the rest are unused/pending numbers

## Files
- `/tmp/arxiv_papers_listing.json` - All 159 papers in range with full metadata
- `/tmp/arxiv_scored.json` - All 135 keyword-scored candidates with scores
- `/tmp/arxiv_top20_abstracts.json` - Top 20 with abstracts + GH URLs
- `/tmp/standouts_2606_14999_18000.json` - Final 15 standouts
- `/tmp/github_repos.json` - GitHub verification data
