# AI / ML / LLM — Question Bank

What AI-engineer rounds actually probe. Substance for all of this is in
[ai-engineering/llm-and-agents.md](../ai-engineering/llm-and-agents.md); this is the drill list. Answer
with **tradeoffs and failure modes**, not definitions.

## LLM fundamentals
- Explain **attention / transformers** at a working level. Why does cost scale with context length?
- What is a **token**? How does tokenization affect cost, context limits, and model quirks?
- **Temperature / top-p / top-k** — what do they do and when do you change them?
- Why do LLMs **hallucinate**, and what are concrete mitigations?
- **Context window** limits — what breaks in long context ("lost in the middle") and how do you cope?

## Prompting & structured output
- How do you get **reliable JSON** out of an LLM? (schema/function-calling, validation, retry on failure)
- When does **chain-of-thought** help vs hurt? Few-shot vs zero-shot tradeoffs.
- What is **prompt injection** and how do you defend against it?

## RAG
- Walk through a **RAG pipeline** end to end. Where does quality most often break? (usually retrieval)
- **Chunking** strategy and why it matters; dense vs **hybrid** (BM25 + vector) retrieval; reranking.
- How do you **ground** answers and provide citations? How do you reduce hallucination in RAG?
- RAG **vs** fine-tuning **vs** long-context prompting — when each, and why?

## Evaluation (expect this — it's the senior differentiator)
- How do you **evaluate** an LLM feature? Build a golden set + metrics; offline vs online.
- **LLM-as-judge** — how, and what are its pitfalls (bias, calibration vs humans)?
- How do you catch **regressions** when you change a prompt or model? (evals in CI, gates)
- How do you measure RAG quality (retrieval recall, faithfulness/groundedness)?

## Agents & loops
- What makes something an **agent**? Describe the **loop** (plan→act→observe→reflect).
- **ReAct** vs plan-then-execute vs reflection — tradeoffs.
- How do you stop an agent from **looping forever or burning budget**? (step/time/$ caps, no-progress
  detection, idempotent least-privilege tools, human checkpoint on irreversible actions)
- How do you **evaluate an agent** (trajectory, task success, cost, recovery — not just final answer)?
- When is **multi-agent** worth the cost over a single well-designed loop?

## Production & ops (where infra background shines)
- How do you cut **latency** (streaming/TTFT, smaller models, parallelism, caching)?
- How do you cut **cost** (prompt trimming, model routing, semantic caching, budgets, batching)?
- How do you make LLM calls **reliable** (timeouts, retries+backoff, fallbacks, circuit breakers)?
- What do you **monitor** for an LLM feature? (tokens, p95/p99 latency, cost, cache hit, eval scores)
- **Security/safety**: PII, prompt injection, output validation, least-privilege tools, audit logs.

## Classic ML (lighter, but know the basics)
- Bias/variance, over/underfitting, regularization, train/val/test & leakage, cross-validation.
- Precision/recall/F1, ROC-AUC, when accuracy misleads (class imbalance).
- Embeddings & vector similarity; what a nearest-neighbor index does.
- Online vs batch inference; training/serving skew; data & model drift.

> Tactic: for each question, answer in three beats — **what it is → the tradeoff → how you'd decide in a
> real system.** That third beat is the senior signal.

Resources (provider guides, RAG/eval/agent tutorials, teachers): [resources/README.md](../resources/README.md).
