# 📚 AI / LLM / Agentic — Exhaustive Resource List

The deep resource list for the AI pillar: repos, courses, videos, papers, books, production write-ups,
and interview-specific material for **Senior/Lead AI Engineer** loops. The conceptual walkthrough lives in
[llm-and-agents.md](llm-and-agents.md); building & deploying tools is in
[mcp-and-ai-tools](../mcp-and-ai-tools/README.md).

> Links verified **2026-12-17** (HTTP status + title checked; arXiv IDs matched via the arXiv API; GitHub
> star counts via the API, rounded). **[AI]** is implied throughout. `(verify)` = paywalled, possibly
> stale, one-sided, or it blocked automated checking. **Star counts are point-in-time snapshots that
> drift** — treat as rough signal. Lists are priority-ordered: short on time? take the first 3–4 of each group.

**AI-pillar pacing (if you come from infra/SRE)** — complements the repo's [12-week plan](../plan/12-week-plan.md):
- **Wk 1–2 Foundations by coding:** Karpathy *Zero to Hero* + 3Blue1Brown, then CS336/CME295 lectures; skim the "if you only read 10" papers.
- **Wk 3–4 Post-training & inference:** RLHF/DPO/GRPO, KV-cache math, batching, quantization, serving — lean into your systems strength.
- **Wk 5–6 RAG & evals:** contextual retrieval, error analysis, LLM-as-judge; build an eval harness for a toy app.
- **Wk 7–8 Agents:** write the agent loop against the raw API, then port to an SDK; add MCP, sandboxing, context management.
- **Wk 9–10 Production, security, system design:** postmortems, observability, prompt injection, then 6–8 timed LLM system-design mocks.
- **Wk 11–12 Company loops:** coding without AI help where required, a project walkthrough with an eval story, mission/safety/behavioral prep.

Jump: [Repos](#1-top-github-repos) · [Courses](#2-courses) · [YouTube](#3-youtube-playlists-talks-channels) ·
[Papers](#4-key-papers) · [Books](#5-books-and-handbooks) · [Interview](#6-interview-specific) ·
[Production posts](#7-production-llm-and-agentic-engineering-posts) · [Top 10](#top-10-things-a-seniorlead-ai-engineer-is-expected-to-know)

---

## 1. Top GitHub repos

### Roadmaps, from-scratch code & hands-on courses
- [mlabonne/llm-course](https://github.com/mlabonne/llm-course) — roadmaps + Colab notebooks (fundamentals, scientist, engineer tracks); the de facto LLM syllabus (~86k★).
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) — build a GPT/Llama-style model step by step in PyTorch, incl. fine-tuning; best prep for "explain the internals" rounds (~110k★).
- [karpathy/nanochat](https://github.com/karpathy/nanochat) — minimal hackable harness: tokenization, pretraining, finetuning, eval, inference; trains a GPT-2-class model for ~$48 on one 8×H100 node (~61k★).
- [stas00/ml-engineering](https://github.com/stas00/ml-engineering) — the ML-engineering open book: GPUs, networking, storage, debugging, operations of training/inference clusters; tailor-made for an SRE (~20k★).
- [DataTalksClub/llm-zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp) — free 10-week course building LLM/RAG apps end to end (~8k★).

### Cookbooks & pattern libraries
- [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) — official notebooks for tool use, RAG, agents, evals; the code behind many Anthropic posts (~56k★).
- [openai/openai-cookbook](https://github.com/openai/openai-cookbook) — official OpenAI API examples/guides (~78k★; rendered at developers.openai.com/cookbook).
- [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) — Anthropic's interactive prompt-engineering course (~41k★).
- [NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques) — runnable notebooks for advanced RAG techniques (~31k★).
- [humanlayer/12-factor-agents](https://github.com/humanlayer/12-factor-agents) — twelve principles for reliable LLM apps ("own your context window", "own your control flow") (~28k★, mostly prose).

### Awesome lists
- [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) — large collection of runnable LLM/RAG/agent/MCP app examples (~148k★).
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — largest catalog of MCP servers; skim to see what real integrations look like (~99k★).
- [aishwaryanr/awesome-generative-ai-guide](https://github.com/aishwaryanr/awesome-generative-ai-guide) — research roundups, courses, notebooks, interview resources (~31k★).
- [tensorchord/Awesome-LLMOps](https://github.com/tensorchord/Awesome-LLMOps) — map of LLMOps tooling: serving, gateways, observability, evals, vector stores (~6k★).

### Agent frameworks & protocols
_Anthropic's "Building effective agents" advises starting with direct API calls. Learn one or two frameworks for breadth, but be able to write the loop yourself._
- [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) — low-level graph runtime for stateful, durable, human-in-the-loop agents (~46k★).
- [langchain-ai/langchain](https://github.com/langchain-ai/langchain) — most widely used integration layer for models/tools/retrievers (~151k★).
- [run-llama/llama_index](https://github.com/run-llama/llama_index) — data/document-centric framework for RAG and agents (~53k★).
- [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy) — "programming, not prompting": declarative LM modules + automatic prompt/weight optimizers (~40k★).
- [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) — role-based multi-agent orchestration (~62k★).
- [microsoft/autogen](https://github.com/microsoft/autogen) — landmark multi-agent framework, now **ARCHIVED** (Nov 2026); read for ideas only (~62k★).
- [microsoft/agent-framework](https://github.com/microsoft/agent-framework) — Microsoft's official AutoGen successor (multi-language); young/small (~400★) so `(verify)` maturity.
- [openai/openai-agents-python](https://github.com/openai/openai-agents-python) — OpenAI Agents SDK: agents, handoffs, guardrails, tracing (~31k★); [docs](https://openai.github.io/openai-agents-python/).
- [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) — the Claude Code agent loop/tools/context management as a library (~9k★); [docs](https://code.claude.com/docs/en/agent-sdk/overview).
- [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) — the MCP spec + docs; read the spec, not just tutorials (~10k★). Reference servers: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) (~93k★).
- [openai/codex](https://github.com/openai/codex) — open-source terminal coding agent; read it next to OpenAI's "Unrolling the Codex agent loop" (~139k★).
- [anthropics/skills](https://github.com/anthropics/skills) — public Agent Skills (folder-of-instructions format for specializing agents) (~209k★).

### Evals, observability, serving & post-training
- [UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai) — open-source LLM eval framework from the UK AI Security Institute (agent, tool-use, sandbox support) (~3.6k★).
- [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) — CLI/CI evals + red-teaming; OpenAI's sunset-Evals migration guide points here (~29k★).
- [langfuse/langfuse](https://github.com/langfuse/langfuse) — open-source tracing, prompt management, evals (~39k★).
- [open-telemetry/semantic-conventions-genai](https://github.com/open-telemetry/semantic-conventions-genai) — OTel GenAI semantic conventions (LLM calls, agents, tools); vendor-neutral tracing SREs will own (~617★, very active).
- [BerriAI/litellm](https://github.com/BerriAI/litellm) — OpenAI-compatible gateway over 100+ providers: routing, fallbacks, budgets (~65k★).
- [vllm-project/vllm](https://github.com/vllm-project/vllm) — reference open-source serving engine (PagedAttention, continuous batching); read code next to the paper (~99k★).
- [sgl-project/sglang](https://github.com/sgl-project/sglang) — vLLM's main rival: RadixAttention prefix caching, structured outputs (~40k★).
- [llm-d/llm-d](https://github.com/llm-d/llm-d) — Kubernetes-native distributed inference (CNCF sandbox; Red Hat/Google/IBM/CoreWeave/NVIDIA) orchestrating vLLM/SGLang; fits an infra background (~5.5k★).
- [huggingface/trl](https://github.com/huggingface/trl) — SFT, DPO, GRPO post-training library (~20k★).

---

## 2. Courses

### Foundations (free)
- [Andrej Karpathy — Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) — backprop → GPT, tokenizer, GPT-2 reproduction, all in code; best intuition-builder (videos below; code: [karpathy/nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero)).
- [Stanford CS336 — Language Modeling from Scratch (Spring 2026)](https://cs336.stanford.edu/) — tokenizer, Transformer, Triton FlashAttention-2, distributed training, scaling-law fits, SFT/RL; heavy — watch the systems/scaling lectures, do assignments 1–2 selectively.
- [Stanford CME295 — Transformers & LLMs (Autumn 2026)](https://cme295.stanford.edu/) — recorded lectures, no homework; fastest modern overview. The [cheatsheet](https://cme295.stanford.edu/cheatsheet/) is a great last-week review.
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1) — hands-on Transformers/Datasets/Tokenizers/Accelerate/Hub; more at [huggingface.co/learn](https://huggingface.co/learn).
- [fast.ai — Practical Deep Learning for Coders](https://course.fast.ai/) — free code-first DL; use if your DL fundamentals are rusty.

### DeepLearning.AI & Coursera
- [Agentic AI (Andrew Ng)](https://www.deeplearning.ai/courses/agentic-ai) — reflection, tool use, planning, multi-agent patterns (~10 hrs; auditing free).
- [Retrieval Augmented Generation](https://www.deeplearning.ai/courses/retrieval-augmented-generation) — production RAG from architecture to deployment + eval.
- [Evaluating AI Agents (with Arize)](https://www.deeplearning.ai/courses/evaluating-ai-agents) — structured evals + iteration loops for agents.
- [Post-training of LLMs](https://www.deeplearning.ai/courses/post-training-of-llms) — hands-on SFT, DPO, online RL.
- [Efficiently Serving LLMs](https://www.deeplearning.ai/courses/efficiently-serving-llms) — KV caching + serving many users; gentle on-ramp to inference systems.
- [Generative AI with LLMs (Coursera)](https://www.coursera.org/learn/generative-ai-with-llms) — LLM lifecycle: adaptation, RLHF, eval, deployment (AWS + DeepLearning.AI).

### Agents, MCP & systems (free)
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction) — beginner→expert across smolagents, LlamaIndex, LangGraph, with certification.
- [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction) — built with Anthropic.
- [Berkeley Agentic AI MOOC (Fall 2025)](https://agenticai-learning.org/f25) — lectures by lab researchers (Noam Brown, Yann Dubois, Oriol Vinyals…); earlier: [Spring 2025](https://llmagents-learning.org/sp25), [Fall 2024](https://llmagents-learning.org/f24).
- [GPU MODE lectures](https://github.com/gpu-mode/lectures) — CUDA/Triton kernels, profiling, inference (~7k★).

### Paid / cohort-based
- [Ed Donner — LLM Engineering (Udemy)](https://www.udemy.com/course/llm-engineering-master-ai-and-large-language-models/) — 8-week project course `(verify: 403 to checker)`; free code [ed-donner/llm_engineering](https://github.com/ed-donner/llm_engineering) (~8k★).
- [Ed Donner — Complete Agentic AI Engineering (Udemy)](https://www.udemy.com/course/the-complete-agentic-ai-engineering-course/) — OpenAI Agents SDK, CrewAI, LangGraph, Google ADK, Pydantic AI, MCP `(verify)`; free code [ed-donner/agents](https://github.com/ed-donner/agents).
- [AI Evals for Engineers & PMs (Maven; Husain & Shankar)](https://maven.com/parlance-labs/evals) — leading evals course, ~$4,500, next cohort Jan 30 2027 `(verify)`; free posts in §7 cover similar ground.
- [Parlance Labs education hub](https://parlance-labs.com/education/) — free talk library on evals/RAG/fine-tuning, incl. [Jason Liu on systematically improving RAG](https://parlance-labs.com/education/rag/jason.html).

---

## 3. YouTube: playlists, talks, channels

### Andrej Karpathy (watch in order)
- [Neural Networks: Zero to Hero (playlist)](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) — build-from-scratch: backprop, makemore, then [Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) and [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE).
- [Intro to Large Language Models (1 hr)](https://www.youtube.com/watch?v=zjkBMFhNj_g) — best one-hour mental model (the "LLM OS" idea + security).
- [Deep Dive into LLMs like ChatGPT (3.5 hr)](https://www.youtube.com/watch?v=7xTGNNLPyMI) — the whole training stack (pretraining, SFT, RL).
- [Let's reproduce GPT-2 (124M) (4 hr)](https://www.youtube.com/watch?v=l8pRSuU81PU) — training-speed engineering (mixed precision, torch.compile, FlashAttention, DDP); an infra favorite.
- [Software Is Changing (Again) (YC, Jun 2025)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) — Software 1.0/2.0/3.0, LLM-as-OS, building for agents.

### 3Blue1Brown
- [Neural networks (playlist)](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) — visual foundations; chapters 5–7 are the transformer sequence.
- [Transformers, the tech behind LLMs (Ch. 5)](https://www.youtube.com/watch?v=wjZofJX0v4M) — end-to-end next-token prediction.
- [Attention in transformers, step-by-step (Ch. 6)](https://www.youtube.com/watch?v=eMlx5fFNoYc) — the clearest visual derivation of attention.

### Stanford lectures
- [CS336 — Language Modeling from Scratch, Spring 2026 (playlist)](https://www.youtube.com/playlist?list=PLoROMvodv4rMqXOcazWaTUHhq-yembLCV) — the lectures behind the assignments; stable alt: [2025 edition](https://www.youtube.com/playlist?list=PLoROMvodv4rOY23Y0BoGoBGgQ1zmU_MT_).
- [CS229 — Building LLMs (Yann Dubois)](https://www.youtube.com/watch?v=9vM4p9NN0Ts) — compact pretraining + post-training overview.
- [CME295 L1 — Transformers (Autumn 2026)](https://www.youtube.com/watch?v=114i2Kz-LZA) — continue with [L2: LLMs](https://www.youtube.com/watch?v=GaIeu3npx04) and [L3: LLM training](https://www.youtube.com/watch?v=S3bCDcJhz4s).

### Landmark talks
- [Jeremy Howard — A Hackers' Guide to Language Models (2023)](https://www.youtube.com/watch?v=jkrNMKz9pWU) — code-first tour; dated on models, durable on intuition.
- [Barry Zhang (Anthropic) — How We Build Effective Agents (AI Engineer Summit 2025)](https://www.youtube.com/watch?v=D7_ipDqhtwk) — the short version of Anthropic's guidance.
- [John Schulman — RLHF: Progress & Challenges (Berkeley, 2023)](https://www.youtube.com/watch?v=hhiLw5Q_UFg) — primary-source RLHF from PPO's author.

### Channels worth subscribing to
- [AI Engineer](https://www.youtube.com/@aiDotEngineer) — conference talks on agents, evals, inference, MCP; densest practitioner feed.
- [Latent Space](https://www.youtube.com/@LatentSpacePod) — the AI-engineer podcast.
- [GPU MODE](https://www.youtube.com/@GPUMODE) — kernel/Triton/inference-systems lectures.
- [Umar Jamil](https://www.youtube.com/@umarjamilai) — from-scratch paper walkthroughs (Llama, LoRA, RLHF/DPO).
- [Dwarkesh Patel](https://www.youtube.com/@DwarkeshPatel) — long-form frontier-lab interviews.
- [Anthropic](https://www.youtube.com/@anthropic-ai) · [OpenAI](https://www.youtube.com/@OpenAI) — official talks/research; watch before interviews to learn each lab's priorities.

---

## 4. Key papers

**If you only read 10:** Attention Is All You Need · Chinchilla · InstructGPT · DPO · DeepSeek-R1 · PagedAttention · the original RAG paper · ReAct · SWE-bench · LLM-as-a-Judge.

### Foundations & scaling
- [Attention Is All You Need (2017)](https://arxiv.org/abs/1706.03762) — the Transformer; derive attention + its memory/compute cost on a whiteboard. KV-cache angle: [GQA (2023)](https://arxiv.org/abs/2305.13245).
- [GPT-3: Few-Shot Learners (2020)](https://arxiv.org/abs/2005.14165) — in-context learning at scale; where prompting begins.
- [Scaling Laws (2020)](https://arxiv.org/abs/2001.08361) — loss as power laws in params/data/compute.
- [Chinchilla: Compute-Optimal LLMs (2022)](https://arxiv.org/abs/2203.15556) — the data/parameter trade-off behind modern budgets.
- [The Llama 3 Herd of Models (2024)](https://arxiv.org/abs/2407.21783) — most detailed open recipe (data, infra, post-training) incl. 16K-GPU failure stats.
- [DeepSeek-V3 Technical Report (2024)](https://arxiv.org/abs/2412.19437) — MoE, MLA, FP8 training with infra co-design: frontier-class cheaply.

### Post-training, RLHF & reasoning
- [InstructGPT (2022)](https://arxiv.org/abs/2203.02155) — the SFT → reward model → PPO recipe behind ChatGPT.
- [Constitutional AI (2022)](https://arxiv.org/abs/2212.08073) — Anthropic's principle-based self-critique + RLAIF; essential for Anthropic loops.
- [Direct Preference Optimization (2023)](https://arxiv.org/abs/2305.18290) — preference tuning without a separate reward model or RL loop.
- [DeepSeekMath (2024)](https://arxiv.org/abs/2402.03300) — introduces GRPO, the critic-free RL variant behind most open reasoning recipes.
- [DeepSeek-R1 (2025)](https://arxiv.org/abs/2501.12948) — RL with verifiable rewards elicits long reasoning; open recipe.
- [Scaling LLM Test-Time Compute Optimally (2024)](https://arxiv.org/abs/2408.03314) — inference compute vs parameters.
- [LoRA (2021)](https://arxiv.org/abs/2106.09685) — be able to explain and implement it.

### Inference & systems (your edge)
- [FlashAttention (2022)](https://arxiv.org/abs/2205.14135) — IO-aware attention; the GPU memory-hierarchy lesson.
- [PagedAttention / vLLM (2023)](https://arxiv.org/abs/2309.06180) — paged KV cache + continuous batching; OS virtual-memory ideas on GPUs.
- [Speculative Decoding (2022)](https://arxiv.org/abs/2211.17192) — draft-and-verify decoding, output distribution unchanged.
- [Efficiently Scaling Transformer Inference (2022)](https://arxiv.org/abs/2211.05102) — partitioning + latency/throughput analysis.
- [DistServe (2024)](https://arxiv.org/abs/2401.09670) — disaggregating prefill/decode to maximize goodput under SLOs.
- [Mooncake (2024)](https://arxiv.org/abs/2407.00079) — KV-cache-centric disaggregated serving (behind Kimi).
- [AWQ (2023)](https://arxiv.org/abs/2306.00978) — practical 4-bit weight quantization for serving.
- [MegaScale (2024)](https://arxiv.org/abs/2402.15627) — training on 10,000+ GPUs: stability, diagnosis, fault tolerance.

### RAG & retrieval
- [RAG for Knowledge-Intensive NLP (2020)](https://arxiv.org/abs/2005.11401) — the original RAG paper.
- [Dense Passage Retrieval (2020)](https://arxiv.org/abs/2004.04906) — the dense-retrieval baseline.
- [ColBERT (2020)](https://arxiv.org/abs/2004.12832) — late interaction; basis of multi-vector retrieval + many rerankers.
- [Lost in the Middle (2023)](https://arxiv.org/abs/2307.03172) — long-context position bias: why ordering/pruning matter.
- [Seven Failure Points When Engineering a RAG System (2024)](https://arxiv.org/abs/2401.05856) — practitioner taxonomy of how RAG breaks.
- [GraphRAG: From Local to Global (2024)](https://arxiv.org/abs/2404.16130) — graph/community summaries for corpus-level questions.

### Reasoning, tool use & agents
- [Chain-of-Thought Prompting (2022)](https://arxiv.org/abs/2201.11903) — where reasoning-by-prompting began.
- [ReAct (2022)](https://arxiv.org/abs/2210.03629) — interleaved reasoning + acting: the template for every agent loop.
- [Toolformer (2023)](https://arxiv.org/abs/2302.04761) — models learning when/how to call tools.
- [SWE-agent (2024)](https://arxiv.org/abs/2405.15793) — agent-computer interface design: why tool ergonomics matter.
- [CodeAct (2024)](https://arxiv.org/abs/2402.01030) — code as the action space; see Anthropic's code-execution-with-MCP post.
- [MemGPT (2023)](https://arxiv.org/abs/2310.08560) — OS-style memory tiers/paging for agents.
- [Why Do Multi-Agent LLM Systems Fail? (2025)](https://arxiv.org/abs/2503.13657) — failure taxonomy from 1,600+ annotated traces.
- [Is Grep All You Need? (2026)](https://arxiv.org/abs/2605.15184) — retrieval strategy vs agent harness vs tool-calling paradigm.

### Evals & benchmarks
- [SWE-bench (2023)](https://arxiv.org/abs/2310.06770) — the standard SWE-agent benchmark.
- [tau-bench (2024)](https://arxiv.org/abs/2406.12045) — tool-agent-user interaction + policy adherence; introduces pass^k.
- [BrowseComp (2025)](https://arxiv.org/abs/2504.12516) — hard-to-find-info browsing benchmark.
- [Judging LLM-as-a-Judge, MT-Bench/Chatbot Arena (2023)](https://arxiv.org/abs/2306.05685) — judge agreement/biases; foundation of judge-based evals.
- [METR: Measuring AI Ability to Complete Long Tasks (2025)](https://arxiv.org/abs/2503.14499) — the 50% time-horizon metric.
- [Codex/HumanEval (2021)](https://arxiv.org/abs/2107.03374) — origin of pass@k.

### Safety, security & interpretability
- [Indirect Prompt Injection (2023)](https://arxiv.org/abs/2302.12173) — the attack class every agent builder must design around.
- [AgentDojo (2024)](https://arxiv.org/abs/2406.13352) — benchmark for prompt-injection attacks/defenses on tool-using agents.
- [The Instruction Hierarchy (2024)](https://arxiv.org/abs/2404.13208) — training models to prioritize system > user > tool instructions.
- [Alignment Faking in LLMs (2024)](https://arxiv.org/abs/2412.14093) — strategic compliance during training.
- [Why Language Models Hallucinate (2025)](https://arxiv.org/abs/2509.04664) — why training/evals reward guessing.
- [On the Biology of a Large Language Model (2025, not arXiv)](https://transformer-circuits.pub/2025/attribution-graphs/biology.html) — attribution-graph case studies; skim what interests you.

---

## 5. Books and handbooks

### Books
- [AI Engineering — Chip Huyen (O'Reilly, 2025)](https://github.com/chiphuyen/aie-book) — best single book for the job: evals, RAG, agents, fine-tuning, inference optimization, architecture ([O'Reilly page](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) `(verify, 403)`).
- [Build a Large Language Model (From Scratch) — Raschka (Manning)](https://www.manning.com/books/build-a-large-language-model-from-scratch) — attention → GPT, fully in code; pairs with rasbt/LLMs-from-scratch.
- [Build a Reasoning Model (From Scratch) — Raschka (Manning)](https://www.manning.com/books/build-a-reasoning-model-from-scratch) — how reasoning models work, in code.
- [Hands-On Large Language Models — Alammar & Grootendorst (O'Reilly)](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models) — visual, notebook-driven tokens→RAG→fine-tuning (~31k★; O'Reilly page `(verify, 403)`).
- [LLM Engineer's Handbook — Iusztin & Labonne (Packt, 2024)](https://github.com/PacktPublishing/LLM-Engineers-Handbook) — end-to-end LLM/RAG system with MLOps (~5.5k★).
- [Foundations of Large Language Models (2025, free)](https://arxiv.org/abs/2501.09223) — textbook on pre-training, generative models, prompting, alignment, inference, reasoning.

### Free handbooks & playbooks
- [The RLHF Book — Nathan Lambert](https://rlhfbook.com/) — free book/course on RLHF, preference tuning, reward models, RLVR, post-training.
- [The Ultra-Scale Playbook (Hugging Face)](https://huggingface.co/spaces/nanotron/ultrascale-playbook) — training on GPU clusters: data/tensor/pipeline parallelism, ZeRO.
- [The Smol Training Playbook (Hugging Face)](https://huggingface.co/spaces/HuggingFaceTB/smol-training-playbook) — end-to-end lessons from training a small LLM.
- [How to Scale Your Model (Google DeepMind / JAX)](https://jax-ml.github.io/scaling-book/) — roofline analysis, sharding, inference math; great for systems people.
- [LLM Inference Handbook (Modular)](https://handbook.modular.com/) — practical inference concepts + optimizations.
- [Spinning Up in Deep RL (OpenAI)](https://spinningup.openai.com/en/latest/) — fastest route to PPO/RL fluency; OpenAI's interview guide recommends it + the [Deep Learning book](https://www.deeplearningbook.org/).

---

## 6. Interview-specific

### What the labs say (official)
- [OpenAI — Interview guide](https://openai.com/interview-guide/) — stages: resume → intro → skills assessment (pair coding / take-home / technical) → 4–6 hrs with 4–6 people over 1–2 days. AI-tool rules vary; engineering judged on design, code quality, performance, tests. Lists the Charter, the Deep Learning book, Spinning Up as reading.
- [Anthropic — Careers / "How we hire"](https://www.anthropic.com/careers) — Google Meet with live coding in Colab/CodeSignal (you may look things up); ~half of technical staff had no prior ML experience; apply as an engineer.
- [Anthropic — Collaborating with Claude during hiring](https://www.anthropic.com/candidate-ai-guidance) — no AI in live interviews; take-homes without Claude unless told otherwise; preparing with Claude encouraged.
- [Anthropic — Designing AI-resistant technical evaluations (Jan 2026)](https://www.anthropic.com/research/AI-resistant-technical-evaluations) — inside a performance-engineering take-home; shows the bar/style of Anthropic's evals.

### Candidate reports & loop breakdowns `(anecdotal)`
- [What It's Like to Interview at OpenAI in 2026 (Aced/Exponent)](https://medium.com/exponent/what-its-actually-like-to-interview-at-openai-in-2026-03a646c9436c) — tiered coding, AI tools allowed w/ narration, refactoring round, product-tied system design, project presentation, deep behavioral.
- [Hello Interview — OpenAI L5 guide](https://www.hellointerview.com/guides/openai/l5) — staff-scope loop `(partly paywalled)`.
- [Hello Interview — Anthropic Senior SWE guide](https://www.hellointerview.com/guides/anthropic/senior) — CodeSignal → live screen → onsite (coding, system design, HM, Culture); infra roles weight concurrency `(partly paywalled)`. [Staff version](https://www.hellointerview.com/guides/anthropic/staff).
- [Sundeep Teki — AI Research Engineer interview guide](https://www.sundeepteki.org/advice/the-ultimate-ai-research-engineer-interview-guide-cracking-openai-anthropic-google-deepmind-top-ai-labs) — long-form prep from a coach; one perspective.
- [Mimansa Jaiswal — LLM/ML interviews, Fall 2024](https://mimansajaiswal.github.io/posts/llm-ml-job-interviews-fall-2024-process/) — first-hand multi-company account `(anecdotal, 2024)`; [resources list](https://mimansajaiswal.github.io/posts/llm-ml-job-interviews-resources/).
- [Pragmatic Engineer — From SWE to AI Engineer (Janvi Kalra)](https://newsletter.pragmaticengineer.com/p/from-software-engineer-to-ai-engineer) — interviewing at 46 companies; formats aren't standardized.

### Question banks, system design & take-homes
- [alexeygrigorev/ai-engineering-field-guide](https://github.com/alexeygrigorev/ai-engineering-field-guide) — research-based guide to the AI-engineer loop (~6k★). Start with [AI system design questions](https://github.com/alexeygrigorev/ai-engineering-field-guide/blob/main/interview/questions/04-ai-system-design.md).
- [Field guide — home assignments analysis](https://github.com/alexeygrigorev/ai-engineering-field-guide/blob/main/interview/questions/06-home-assignments.md) — from 100+ real candidate repos: RAG 40%+, agentic 30%+, conversational 20%+, LLM-as-judge 10%+.
- [ombharatiya/ai-system-design-guide](https://github.com/ombharatiya/ai-system-design-guide) — 200+ production AI system-design/eval questions (~5k★; promotes paid mocks, `(verify)`).
- [Hello Interview — System Design in a Hurry](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction) — the general framework; reuse it to structure LLM designs.
- [Evidently AI — 800 ML & LLM system design case studies](https://www.evidentlyai.com/ml-system-design) — real company architectures by use case.
- [ZenML LLMOps Database](https://www.zenml.io/llmops-database) — 2,300+ production LLM case studies, filterable.

### Lab literacy: mission, safety & behavior specs
- [OpenAI Charter](https://openai.com/charter/) — mission principles; named prep reading in OpenAI's guide.
- [OpenAI Model Spec](https://model-spec.openai.com/) — how OpenAI specifies intended model behavior (chain of command, defaults).
- [Claude's Constitution (Anthropic)](https://www.anthropic.com/constitution) — Anthropic's values document for Claude.
- [Anthropic Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy) — capability thresholds + committed safeguards.

---

## 7. Production LLM and agentic engineering posts

### Agent loops, harnesses & context engineering
- [Building effective agents (Anthropic, Dec 2024)](https://www.anthropic.com/research/building-effective-agents) — workflows vs agents + core patterns (chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer); "start simple".
- [A practical guide to building agents (OpenAI)](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/) — use-case selection, model/tool design, guardrails, orchestration ([PDF](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)).
- [Unrolling the Codex agent loop (OpenAI, Jan 2026)](https://openai.com/index/unrolling-the-codex-agent-loop/) — prompt building, tool calls via the Responses API, context ordering for prompt-cache hits, compaction.
- [Effective context engineering for AI agents (Anthropic, Sep 2025)](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) — context as a finite resource: compaction, note-taking, sub-agents, JIT retrieval.
- [Effective harnesses for long-running agents (Anthropic, Nov 2025)](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) — initializer + incremental coding agent across many context windows.
- [Harness design for long-running apps (Anthropic, Mar 2026)](https://www.anthropic.com/research/harness-design-long-running-apps) — generator/evaluator split; context resets over compaction.
- [Scaling Managed Agents with stable interfaces (Anthropic, Apr 2026)](https://www.anthropic.com/research/managed-agents) — decouple "brain" from "hands" with a durable session log.
- [Harness engineering: Codex in an agent-first world (OpenAI, Feb 2026)](https://openai.com/index/harness-engineering/) — building with Codex agents at the center.
- [How we built our multi-agent research system (Anthropic, Jun 2025)](https://www.anthropic.com/research/multi-agent-research-system) — orchestrator-workers beat single-agent by 90.2% on an internal eval at ~15× tokens.
- [Don't Build Multi-Agents (Cognition, Jun 2025)](https://cognition.com/blog/dont-build-multi-agents) — the counterargument: share full context, prefer single-threaded. Read alongside Anthropic's post.
- [Context Engineering: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) — KV-cache hit rate as the key metric, filesystem as memory `(verify: site unreachable from checker)`.
- [How to Build an Agent (Thorsten Ball, Amp)](https://ampcode.com/notes/how-to-build-an-agent) — a working code-editing agent in <400 lines of Go.

### Tools, MCP & skills
- [Writing effective tools for AI agents (Anthropic, Sep 2025)](https://www.anthropic.com/research/writing-tools-for-agents) — design/evaluate tools with agents: consolidate, namespace, return high-signal responses.
- [Code execution with MCP (Anthropic, Nov 2025)](https://www.anthropic.com/research/code-execution-with-mcp) — calling tools through code cut context overhead up to 98.7%.
- [Agent Skills (Anthropic, Oct 2025)](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) — skills as folders of instructions/scripts loaded by progressive disclosure.
- [Model Context Protocol — docs & spec](https://modelcontextprotocol.io/) — read the spec; motivation in the [announcement (Nov 2024)](https://www.anthropic.com/news/model-context-protocol). See also [MCP & AI Tooling](../mcp-and-ai-tools/README.md).
- [OpenAI — Function calling guide](https://developers.openai.com/api/docs/guides/function-calling) — canonical tool-calling semantics.

### Evals
- [Demystifying evals for AI agents (Anthropic, Jan 2026)](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) — grader types; start with 20–50 tasks from real failures.
- [Infrastructure noise in agentic coding evals (Anthropic, Feb 2026)](https://www.anthropic.com/research/infrastructure-noise) — infra config alone shifts benchmark scores (~6 pts on Terminal-Bench 2.0); required reading for an SRE.
- [Eval awareness in Claude Opus 4.6's BrowseComp (Anthropic, Mar 2026)](https://www.anthropic.com/research/eval-awareness-browsecomp) — the model recognized the benchmark: eval integrity at the frontier.
- [A Field Guide to Rapidly Improving AI Products (Hamel Husain)](https://hamel.dev/blog/posts/field-guide/) — error analysis on real traces from 30+ implementations.
- [AI Evals FAQ (Hamel Husain, Sep 2026)](https://hamel.dev/blog/posts/evals-faq/) — current Q&A on judges, metrics, tooling.
- [Task-Specific LLM Evals that Do & Don't Work (Eugene Yan)](https://eugeneyan.com/writing/evals/) — eval approaches by task type.
- [OpenAI — Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) — current guidance; also [Evaluate agent workflows](https://developers.openai.com/api/docs/guides/agent-evals). The hosted Evals API shut down 2026-11-30 ([migration → Promptfoo](https://developers.openai.com/api/docs/guides/evals)).

### RAG, platform architecture & patterns
- [Contextual Retrieval (Anthropic, Sep 2024)](https://www.anthropic.com/research/contextual-retrieval) — contextual embeddings + BM25 cut failed retrievals 49% (67% with reranking); under ~200k tokens, just cache the corpus in the prompt.
- [Optimizing LLM accuracy (OpenAI)](https://developers.openai.com/api/docs/guides/optimizing-llm-accuracy) — prompt engineering vs RAG vs fine-tuning decision framework.
- [Building a Generative AI Platform (Chip Huyen, Jul 2024)](https://huyenchip.com/2024/07/25/genai-platform.html) — reference architecture: context construction, guardrails, router/gateway, caching, orchestration, observability.
- [Patterns for Building LLM-based Systems & Products (Eugene Yan)](https://eugeneyan.com/writing/llm-patterns/) — evals, RAG, fine-tuning, caching, guardrails, defensive UX.
- [What We've Learned From A Year of Building with LLMs](https://applied-llms.org/) — tactical/operational/strategic lessons from shippers.

### Inference, cost & latency
- [Prompt caching (Anthropic docs)](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) — cache write/read mechanics; design for prefix reuse. [OpenAI's](https://developers.openai.com/api/docs/guides/prompt-caching) is automatic prefix caching — put static content first.
- [Latency optimization (OpenAI docs)](https://developers.openai.com/api/docs/guides/latency-optimization) — generate fewer tokens, send fewer input tokens, parallelize, stream.
- [Mastering LLM Techniques: Inference Optimization (NVIDIA)](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/) — KV cache, batching, quantization, parallelism.
- [How continuous batching enables 23× throughput (Anyscale)](https://www.anyscale.com/blog/continuous-batching-llm-inference) — iteration-level vs static batching.
- [Transformer Inference Arithmetic (kipply)](https://kipp.ly/transformer-inference-arithmetic/) — back-of-envelope FLOPs + memory-bandwidth math interviewers love.
- [Optimizing AI Inference at Character.AI](https://blog.character.ai/optimizing-ai-inference-at-character-ai/) — MQA, KV sharing, int8, cross-turn caching in production.

### Reliability & infrastructure at AI companies (SRE lens)
- [A postmortem of three recent issues (Anthropic, Sep 2025)](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues) — three infra bugs that degraded quality + why evals/monitoring missed them.
- [An update on Claude Code quality reports (Anthropic, Apr 2026)](https://www.anthropic.com/research/april-23-postmortem) — default reasoning effort, a cached-thinking bug, a verbosity prompt.
- [Scaling PostgreSQL to power 800M ChatGPT users (OpenAI)](https://openai.com/index/scaling-postgresql/) — read replicas, caching, rate limiting, workload isolation.
- [Scaling online storage to 1B ChatGPT users (OpenAI)](https://openai.com/index/scaling-storage-one-billion-users-part-one/) — the Habitat storage layer at 22M req/s.
- [Migrating our Messages API to Rust (Anthropic, Nov 2026)](https://www.anthropic.com/research/migrating-api-to-rust) — the existing API as the oracle; agents tracking Python/Rust differences.
- [Redesigning source control at Anthropic (Oct 2026)](https://www.anthropic.com/research/redesigning-source-control) — 10×+ merges/day → an in-house VCS in five months.

### Security, sandboxing & containment
- [Making Claude Code safer with sandboxing (Anthropic, Oct 2025)](https://www.anthropic.com/research/claude-code-sandboxing) — filesystem/network isolation that raises autonomy.
- [How we contain Claude across products (Anthropic, May 2026)](https://www.anthropic.com/research/how-we-contain-claude) — blast-radius containment.
- [How we built Claude Code auto mode (Anthropic, Mar 2026)](https://www.anthropic.com/research/claude-code-auto-mode) — classifiers replace rote approvals (93% of prompts approved).
- [Inside the Codex sandbox (OpenAI)](https://openai.com/index/inside-the-codex-sandbox/) — filesystem/network limits across macOS/Linux/Windows.
- [The lethal trifecta for AI agents (Simon Willison, Jun 2025)](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) — private data + untrusted content + external comms = exfiltration risk.

### Field guides & essays
- [Agents (Chip Huyen, Jan 2025)](https://huyenchip.com/2025/01/07/agents.html) — tools, planning, failure modes in one essay.
- [LLM Powered Autonomous Agents (Lilian Weng, 2023)](https://lilianweng.github.io/posts/2023-06-23-agent/) — the planning/memory/tool-use taxonomy that shaped the field.
- [AI demands more engineering discipline, not less (Charity Majors, Jun 2026)](https://charity.wtf/p/ai-demands-more-engineering-discipline) — the observability/SRE case for rigor.
- [The Bitter Lesson (Rich Sutton)](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) — why general methods that scale beat hand-built cleverness; the root of "keep harnesses thin".
- [Latent Space](https://latent.space/) — the AI Engineer publication/podcast. Pair with [Sebastian Raschka's Ahead of AI](https://magazine.sebastianraschka.com/) for research explainers.

---

## Top 10 things a Senior/Lead AI Engineer is expected to know
1. **Transformer & LLM internals + the training pipeline** — attention, KV cache, tokenization, pretraining vs SFT vs RLHF/DPO vs RLVR. Explain *why* a behavior (hallucination, refusal, long-context failure) arises.
2. **Inference & serving economics** — prefill vs decode, memory-bound decode, KV-cache sizing math, continuous batching, paged attention, speculative decoding, quantization, prompt caching, disaggregated serving. *Your SRE edge.*
3. **Retrieval & RAG** — chunking, hybrid search + reranking, contextual retrieval, evaluating retrieval separately from generation, and when agentic search or a cached long context beats vector RAG.
4. **Agent design** — the loop, tool design, MCP & skills, workflows vs agents, single vs multi-agent trade-offs, human-in-the-loop, and when *not* to build an agent.
5. **Context engineering, memory & long-horizon work** — compaction vs resets, sub-agents, note-taking, JIT retrieval, harnesses that survive across sessions, and how harness assumptions go stale as models improve.
6. **Evals as the core engineering loop** — error analysis on traces, task-specific graders, calibrated LLM-as-judge, regression suites from real failures, pass^k reliability, and eval pitfalls (infra noise, contamination, eval awareness).
7. **Production reliability & observability** — tracing (OTel GenAI), rate limits/fallbacks, gateways, cost governance, safe rollouts, postmortems for quality regressions where nothing "crashed".
8. **Security & safety engineering** — prompt injection + the lethal trifecta, least privilege, sandboxing/containment, data boundaries, red-teaming.
9. **Adaptation & architecture decisions** — prompting vs RAG vs fine-tuning (LoRA, DPO), routing/model selection, structured outputs, build vs buy — with numbers behind each trade-off.
10. **Lead-level execution** — design docs for ambiguous problems, AI system design under real constraints, technical judgment + mentoring, literacy in each lab's mission/safety posture (Charter & Model Spec, RSP & Constitution), and coding fluency without AI help where required.

---

_See also: [LLM & Agents (concepts)](llm-and-agents.md) · [MCP & AI Tooling](../mcp-and-ai-tools/README.md) ·
[AI/ML interview questions](../interview-prep/ai-ml-questions.md) · [Master resource list](../resources/README.md)._
