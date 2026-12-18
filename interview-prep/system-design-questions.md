# System Design — Question Bank

Practice each **out loud, on a timer (~45 min)**, using the
[7-step framework](../system-design/README.md#the-7-step-framework-use-this-every-time). Don't memorize
answers — memorize the **method**, then let the numbers drive the design.

## Classic distributed-systems prompts
- Design a **URL shortener** (worked through in [system-design/README.md](../system-design/README.md)).
- Design a **rate limiter** (token bucket; local vs distributed/Redis).
- Design a **news feed / timeline** (fan-out on write vs read; celebrity problem).
- Design a **chat / messaging system** (delivery, presence, ordering, read receipts).
- Design a **web crawler** (frontier, politeness, dedup, scale).
- Design a **typeahead / autocomplete** (tries, ranking, caching).
- Design a **notification system** (multi-channel, fan-out, dedup, retries).
- Design **pastebin / a file store (Dropbox/S3)** (metadata vs blobs, chunking, dedup).
- Design a **ride-sharing / food-delivery** dispatch (geo, matching, real-time).
- Design a **video platform (YouTube/Netflix)** (upload, transcode, CDN, recommendations).
- Design a **distributed job scheduler / cron** (exactly-once-ish, retries, DLQ).
- Design a **metrics/monitoring system** (ingest, time-series store, alerting).
- Design a **payment system** (idempotency, consistency, audit, reconciliation).

## ML / LLM system design (expect at least one — your edge)
- Design a **RAG assistant** over a company's docs (ingestion, chunking, retrieval, grounding, eval, cost).
- Design an **LLM API gateway** (routing, caching, rate limiting, budgets, fallbacks, observability).
- Design an **agent platform** (tool execution, sandboxing, loops with budget/step caps, tracing, eval).
- Design a **recommendation system** (candidate generation → ranking, features, online/offline, feedback).
- Design a **content moderation / classification** pipeline (latency, human-in-the-loop, drift).
- Design an **ML feature store / training-serving** pipeline (freshness, skew, lineage).
- Design a **semantic search** system (embeddings, ANN index, hybrid retrieval, reranking).
- Design a **real-time personalization** service (low latency, feature freshness, A/B).

> For ML/LLM designs, cover the usual axes **plus**: data/ingestion, **evaluation & quality metrics**,
> feedback loops, cost/latency SLOs, drift & monitoring, and safety/guardrails. See
> [ai-engineering/llm-and-agents.md](../ai-engineering/llm-and-agents.md).

## Grade every rep against this rubric
- [ ] Clarified functional **and** non-functional requirements; stated assumptions.
- [ ] Did **back-of-envelope estimates** and used them to justify decisions.
- [ ] Defined API/contracts and a data model from **access patterns**.
- [ ] Clear high-level design; explicit **read path** and **write path**.
- [ ] Identified the real **bottleneck** and went **deep on one component**.
- [ ] Named **failure modes + mitigations**, consistency choice, and **cost**.
- [ ] Managed the clock; wrapped up with "what I'd do next."

Log every miss in `mistakes.md` and re-rep the weak step.

Resources (books, repos, video walk-throughs): [resources/README.md](../resources/README.md).
