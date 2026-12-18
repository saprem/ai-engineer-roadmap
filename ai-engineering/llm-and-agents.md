# AI / LLM Engineering (incl. Agentic Systems & Loops)

This is the pillar that separates an **AI Engineer** from a backend engineer who calls an API. The bar
for Senior/Lead at OpenAI/Anthropic-tier companies: you can **design, ship, and evaluate** LLM systems
that are reliable, cheap enough, and fast enough — and you can reason about *why* they behave as they do.

> Mental model: an LLM is a **stochastic function** `text → distribution over next tokens`. Everything
> else — prompting, RAG, tools, agents — is **engineering around that one primitive** to make it useful
> and reliable. Treat outputs as untrusted and variable; design for it.

Contents: [§1 How LLMs work](#1-how-llms-work-enough-to-reason-about-them) ·
[§2 Prompting & structured output](#2-prompting--structured-output) ·
[§3 Prompting vs RAG vs fine-tuning](#3-prompting-vs-rag-vs-fine-tuning) ·
[§4 RAG](#4-rag-retrieval-augmented-generation) · [§5 Evaluation](#5-evaluation-the-real-skill) ·
[§6 Agentic systems & loops](#6-agentic-systems--loops) ·
[§7 Production: cost, latency, reliability](#7-production-cost-latency-reliability)

---

## 1. How LLMs work (enough to reason about them)

- **Transformers & attention** — self-attention lets every token attend to every other; this is why
  context is powerful and why cost scales with sequence length. You don't need to derive the math, but
  you should be able to explain attention, why context is quadratic-ish, and what a context window is.
- **Tokenization** — models see **tokens**, not characters. ~4 chars/token in English. This explains
  cost (priced per token), context limits, and quirks (counting letters, rare languages, JSON overhead).
- **Context window** — the model's working memory. Everything (system prompt, history, retrieved docs,
  tools, output) competes for it. "Lost in the middle": models attend less to the middle of long context.
- **Decoding/sampling** — `temperature` (randomness), `top_p`/`top_k` (nucleus), `max_tokens`, stop
  sequences. Low temp for deterministic/structured tasks; higher for creative. `seed` where supported.
- **What they can't do natively** — reliable arithmetic, fresh facts, actions in the world, or
  guaranteed formats. Hence tools, RAG, and structured-output constraints.

**Interview-ready:** "Why might the model ignore an instruction buried in a 100k-token prompt?" →
context competition + lost-in-the-middle; fix by moving instructions to the system prompt / end, and
trimming irrelevant context.

---

## 2. Prompting & structured output

- **Anatomy:** system (role, rules, output contract) + user (task + data) + few-shot examples + output
  format. Be explicit; show, don't just tell (examples beat adjectives).
- **Techniques:** zero/few-shot, **chain-of-thought** (let it reason before answering), decomposition,
  self-consistency, and giving the model an "out" ("if unsure, say you don't know") to curb hallucination.
- **Structured output** — demand JSON via schema / function-calling / constrained decoding. Always
  **validate** against a schema and **retry on parse failure** with the error fed back. Never `eval`
  model output; treat it as untrusted input (see prompt injection in §6/§7).
- **Prompt injection** — untrusted text (web pages, docs, tool results) can carry instructions. Never
  blindly execute model output; separate the trusted system prompt from untrusted data; least-privilege
  tools.

**Build:** an endpoint that returns strict JSON (schema-validated) with one bounded retry on invalid
output and a guardrail that refuses out-of-scope requests. Log the raw completion for debugging.

---

## 3. Prompting vs RAG vs fine-tuning

| Need | Reach for | Why |
|---|---|---|
| Change behavior/format/tone | **Prompting** | Cheapest, fastest iteration; try this first |
| Inject fresh/proprietary **knowledge** | **RAG** | Facts change; retrieval keeps them current & attributable |
| Teach a **skill/format/style** at scale, lower latency/cost | **Fine-tuning** | Bakes behavior in; needs data + eval + ops |

Rule of thumb: **prompt → RAG → fine-tune**, in that order of cost/complexity. Most "we need to
fine-tune" problems are actually retrieval or prompting problems. Fine-tuning teaches **form**, RAG
supplies **facts**. You can combine them.

---

## 4. RAG (Retrieval-Augmented Generation)

The default way to ground an LLM in your data. Pipeline:

```mermaid
flowchart LR
    Q["Query"] --> EM["Embed query"]
    D["Docs"] --> CH["Chunk"] --> E2["Embed chunks"] --> V[("Vector store")]
    EM --> V
    V --> RT["Retrieve top-k"] --> RR["(Re)rank"] --> P["Build prompt<br/>+ context"] --> L["LLM"] --> O["Answer + citations"]
```

- **Chunking** — size/overlap matter a lot; respect document structure (headings, code blocks). Too big
  wastes context and dilutes relevance; too small loses meaning.
- **Embeddings & vector stores** — semantic similarity via nearest-neighbor (HNSW/IVF). Options: pgvector,
  FAISS, and hosted vector DBs. **Hybrid search** (dense + keyword/BM25) usually beats pure vector.
- **Retrieval quality** — the #1 driver of RAG quality. Add a **reranker**, filter by metadata, and
  measure recall of the right chunks. Garbage retrieval → confident wrong answers.
- **Grounding & citations** — instruct the model to answer **only** from context and cite sources; this
  is how you get attributable, auditable answers and reduce hallucination.
- **Failure modes** — missing/again-stale docs, wrong chunk retrieved, context overflow, conflicting
  sources, and the model ignoring context. Each needs a different fix — which is why you **measure**.

**Build:** RAG over your own notes with hybrid retrieval, citations, and an eval harness (§5).

---

## 5. Evaluation (the real skill)

**If you take one thing from this section: ship evals, not vibes.** Senior AI engineers are defined by
the ability to measure quality and catch regressions before users do.

- **Golden set** — a curated set of inputs with known-good expectations. Grow it from real failures.
- **Metrics** — task-dependent: exact match / F1 for extraction; retrieval recall@k for RAG; **LLM-as-
  judge** (with a rubric) for open-ended quality; faithfulness/groundedness for RAG; latency & cost as
  first-class metrics. Know the limits of LLM-as-judge (bias, needs calibration against humans).
- **Offline vs online** — offline on the golden set in CI (catch regressions per change); online via
  A/B, user feedback, and production tracing.
- **Regression gates** — wire evals into CI so a prompt/model change that drops quality fails the build.
- **Observability** — trace every prompt, retrieval, tool call, token count, latency, and cost. You
  can't debug or optimize what you can't see (LangSmith, Langfuse, OpenTelemetry-based stacks).

**Build:** an eval harness (golden set + metrics + a judge) that runs in CI and prints a scorecard.

---

## 6. Agentic systems & loops

An **agent** is an LLM in a **loop** with tools and memory, pursuing a goal across multiple steps. The
loop is the core abstraction — get it right and everything else composes.

```mermaid
flowchart TD
    G["Goal / task"] --> PL["Plan / decide next step"]
    PL --> AC["Act: call a tool"]
    AC --> OB["Observe: tool result"]
    OB --> RF{"Done?"}
    RF -- no --> PL
    RF -- yes --> FIN["Final answer"]
    RF -. "budget / step cap hit" .-> STOP["Stop + report"]
```

- **The loop (plan → act → observe → reflect → repeat).** Patterns: **ReAct** (reason+act interleaved),
  plan-then-execute, reflection/critique. Keep the loop **bounded**.
- **Tool use / function calling** — give the model typed tools; it emits a call, you execute it (with
  validation + least privilege), feed the result back. Tools are how an agent reads/writes the world.
- **Termination & safety rails (non-negotiable for production):** max steps, wall-clock timeout, **token
  & dollar budget caps**, loop/no-progress detection, and a human-in-the-loop checkpoint for irreversible
  or outward-facing actions. An agent with no stop condition is an incident waiting to happen.
- **Memory** — short-term (the running context/scratchpad) vs long-term (vector/db recall, summaries).
  Manage the context window: summarize or evict as it fills.
- **Planning & decomposition** — break goals into subtasks; let the agent re-plan when a step fails.
- **Multi-agent** — orchestrator + specialized sub-agents (e.g., researcher/coder/reviewer). Powerful
  but costly and harder to debug; **reach for it only when a single well-designed loop isn't enough.**
- **Evaluation of agents** — trajectory/step correctness, task success rate, cost per task, and
  **recovery** from tool failures — not just final-answer quality.

**Interview-ready:** "How do you keep an agent from looping forever / burning money?" → step cap +
timeout + budget cap + no-progress detection + idempotent, least-privilege tools + tracing, with a
human checkpoint on irreversible actions.

**Build:** an agent with a real tool-use loop (2–3 tools), bounded retries, budget caps, full tracing,
and an eval on a small task set. This single project demonstrates most of the senior AI-engineer bar.

---

## 7. Production: cost, latency, reliability

This is where your infra/SRE background is a **superpower**. Treat an LLM feature like any other
high-throughput, failure-prone, costly dependency.

- **Latency** — stream tokens (TTFT matters more than total for UX); measure **p50/p95/p99**; parallelize
  independent calls; use smaller/faster models where quality allows; cache.
- **Cost** — price is per token. Large context is expensive — trim prompts, cache retrieval, **route**
  easy requests to cheap models and hard ones to strong models, batch where possible. Set per-request and
  per-tenant **budget caps** and alert on spend.
- **Caching** — exact-match and **semantic** caching of responses; cache embeddings and retrieval
  results; reuse system-prompt prefixes where the provider supports prompt caching.
- **Reliability** — providers rate-limit and fail. Add **timeouts, retries with backoff + jitter,
  fallbacks** (secondary model/provider), circuit breakers, and graceful degradation. Make tool calls
  **idempotent**.
- **Serving** (if self-hosting) — batching/continuous batching, KV-cache, quantization, GPU utilization,
  autoscaling; know the vocabulary (vLLM-style serving) even if you use a hosted API.
- **Security & safety** — prompt-injection defenses, output validation, PII handling, least-privilege
  tools, and audit logging. Never let model output directly trigger irreversible actions without checks.
- **Observability** — per-request tokens, latency, cost, tool calls, cache hit rate, eval scores — the
  same discipline as [troubleshooting/README.md](../troubleshooting/README.md) and
  [devops-sre/README.md](../devops-sre/README.md).

**SLO framing to say out loud:** "This feature targets p95 < X s at $Y per request with a quality score
≥ Z on the golden set; here's how I'd monitor and defend each." That sentence is senior signal.

---

## What to read/watch
See [resources/README.md](../resources/README.md) and
[resources/youtube-and-teachers.md](../resources/youtube-and-teachers.md) for a link-verified list
(provider engineering guides, agent-building guides, RAG/eval tutorials, and recommended teachers).
Pair this with [case studies](../case-studies/README.md) of real LLM systems in production.
