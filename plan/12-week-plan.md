# 12-Week Plan → Interview-Ready Senior/Lead AI Engineer

A concrete, week-by-week schedule. Assumes **~10–15 hrs/week** (≈2 hrs/weekday + a longer weekend
block). Adjust the pace: **move fast through pillars you're already strong in, slow through gaps.**

> If you come from infra/SRE/distributed (Kubernetes, scale, oncall), you can compress Weeks 1–2 and
> the DevOps week — spend the reclaimed time on **AI/LLM + agentic systems** and **ML system design**,
> which are usually the newer muscles.

## Weekly rhythm (repeat every week)

| Day | ~Time | What |
|---|---|---|
| Mon–Fri | ~2 hrs/day | Read the week's material + **build** the small artifact |
| 1 weekday | +0 | **Coding reps**: 2–3 problems on a timer (see [coding.md](../interview-prep/coding.md)) |
| Weekend | ~3–4 hrs | **1 system-design rep** out loud + review + update your "stories" doc |
| From Wk 4 | weekly | **1 mock interview** (peer or platform), recorded, then self-review |

Keep three living docs of your own: `notes.md` (what you learned), `stories.md` (behavioral STAR
stories), and `mistakes.md` (every miss in a rep → drill it).

---

## Phase 1 — Foundations (Weeks 1–4)

Goal: rock-solid fundamentals + a reusable system-design framework + coding warm-up.

### Week 1 — Software & backend fundamentals
- **Read:** [backend/README.md](../backend/README.md); APIs, data modeling, caching, queues, concurrency.
- **Build:** a small REST/gRPC service with a DB, cache, and one async worker (queue). Add tests.
- **Practice:** 3 easy/medium coding problems (arrays, hashmaps, strings).
- **Checkpoint:** can you explain idempotency, pagination, connection pooling, and when to cache?

### Week 2 — System design fundamentals + framework
- **Read:** [system-design/README.md](../system-design/README.md); learn the **7-step framework**.
- **Build:** design docs for 2 classics (URL shortener, rate limiter) using the framework.
- **Practice:** 3 medium coding problems (two pointers, sliding window, stacks).
- **Checkpoint:** you can drive a design from requirements → estimates → API → data → scale → tradeoffs.

### Week 3 — Distributed systems core
- **Read:** [distributed-systems/README.md](../distributed-systems/README.md); replication, consistency,
  partitioning, consensus, failure modes. Start **Designing Data-Intensive Applications** (Ch. 1–6).
- **Build:** a design doc for a replicated key-value store; diagram failure/recovery.
- **Practice:** 3 medium problems (graphs/BFS-DFS, heaps).
- **Checkpoint:** explain CAP honestly, quorums, leader election, and 3 real failure modes.

### Week 4 — DevOps / SRE + first mock
- **Read:** [devops-sre/README.md](../devops-sre/README.md) (Docker, Kubernetes, k9s, CI/CD, observability)
  and [troubleshooting/README.md](../troubleshooting/README.md).
- **Build:** containerize Week 1's service, deploy to a local k8s (kind/minikube), add metrics + a dashboard.
- **Practice:** **Mock #1** (system design, recorded). 3 medium coding problems.
- **Checkpoint:** you can reason about pods/deployments/services, rollouts, and debug a crashlooping pod.

---

## Phase 2 — AI/LLM + Agentic + Production depth (Weeks 5–8)

Goal: become genuinely strong at LLM/agentic engineering and ML system design.

### Week 5 — LLM foundations
- **Read:** [ai-engineering/llm-and-agents.md](../ai-engineering/llm-and-agents.md) §1–3; transformers at a
  working level, tokenization, context windows, sampling, prompting, structured output.
- **Build:** a small app that calls an LLM with structured (JSON-schema) output + retries + guardrails.
- **Practice:** 3 problems (DP intro). Explain attention to a rubber duck.
- **Checkpoint:** prompting vs fine-tuning vs RAG — when and why each?

### Week 6 — RAG + evaluation
- **Read:** llm-and-agents.md §4–5; retrieval, chunking, embeddings, vector stores, **evals**.
- **Build:** a RAG pipeline over your own docs with an **eval harness** (golden set + metrics).
- **Practice:** 3 problems (DP/greedy). 1 ML-system-design rep (e.g., "design a RAG assistant").
- **Checkpoint:** you can measure quality (not vibes) and explain retrieval failure modes.

### Week 7 — Agentic systems & loops
- **Read:** llm-and-agents.md §6–7; agent **loops**, tool use, planning, memory, multi-agent, failure/guardrails.
- **Build:** an agent with a tool-use **loop** (plan→act→observe→reflect), bounded retries, and tracing.
- **Practice:** 3 problems (intervals, backtracking). 1 design rep: "design an agent platform".
- **Checkpoint:** you can design a reliable loop with termination, cost caps, and evaluation.

### Week 8 — Production AI at scale + Mock #4
- **Read:** cost/latency optimization, caching, batching, streaming, serving; relevant
  [company eng blogs](../resources/company-engineering-blogs.md).
- **Build:** add caching + streaming + token/cost budgeting + observability to Week 7's agent.
- **Practice:** **Mock #4** (ML/LLM system design). 3 mixed problems.
- **Checkpoint:** you can design an LLM service meeting latency/cost/reliability SLOs.

---

## Phase 3 — Interview Intensive (Weeks 9–12)

Goal: convert knowledge into **reps** and sharp stories; target-company specifics.

### Week 9 — System design interview intensive
- **Practice:** 4 full system-design reps from [system-design-questions.md](../interview-prep/system-design-questions.md),
  out loud, timed, recorded. Review against a rubric.
- **Read:** senior/staff expectations (scope, tradeoffs, leadership signals).
- **Checkpoint:** every rep hits requirements → estimates → design → scale → tradeoffs → wrap-up in time.

### Week 10 — Coding + ML/LLM question intensive
- **Practice:** daily timed coding (patterns you're weakest at) + the
  [AI/ML question bank](../interview-prep/ai-ml-questions.md). 2 mocks (1 coding, 1 ML design).
- **Checkpoint:** medium problems in ~25 min; you can answer "how would you eval/ship this model?"

### Week 11 — Behavioral, leadership & target company
- **Read:** [behavioral.md](../interview-prep/behavioral.md); [fde/README.md](../fde/README.md) if FDE-track.
- **Practice:** write 10–12 **STAR stories** (impact, conflict, failure, leadership, ambiguity); rehearse.
  Research your target companies' loops and values ([interview-prep/README.md](../interview-prep/README.md)).
- **Checkpoint:** 12 crisp stories, each reusable across 3+ questions; you know each company's loop.

### Week 12 — Full-loop simulation & polish
- **Practice:** 2 **full-loop** mock days (coding + design + ML + behavioral). Fix every gap in `mistakes.md`.
- **Polish:** resume bullets quantified; 90-sec intro; questions to ask interviewers.
- **Checkpoint:** you can run a complete loop at target level, calmly, with stories ready. **Apply.**

---

## Milestones

| End of week | You can… |
|---|---|
| 4 | Drive any system-design prompt with a framework; deploy & debug a containerized service |
| 8 | Design & build a production-grade RAG + **agent loop** with evals, cost caps, observability |
| 12 | Run a full senior/lead interview loop with sharp stories and defensible tradeoffs |

## If you have less time
- **6 weeks (intensive):** do Weeks 2, 4, 5, 7, 9, 12 and fold coding reps in daily.
- **6 months (deep):** double each phase, add 2 portfolio projects and open-source contributions.

See [resources](../resources/README.md), [YouTube & teachers](../resources/youtube-and-teachers.md),
and [company eng blogs](../resources/company-engineering-blogs.md) for what to read/watch each week.
