# Backend Engineering

The foundation under everything else. You can't be a credible Senior/Lead AI Engineer without solid
backend fundamentals — AI features are backend services with an unusually expensive, flaky, nondeterministic
dependency. This is the base of the [learning path](../README.md#the-learning-path).

## APIs & service design
- **REST** (resources, verbs, status codes, pagination, versioning), **gRPC** (contracts, streaming,
  perf), and **GraphQL** (flexible queries, N+1 pitfalls) — know when each fits.
- **Contracts first** — schemas, validation, backward compatibility, error shapes.
- **Idempotency** (safe retries), **pagination** (cursor vs offset), **rate limiting**, auth
  (OAuth2/OIDC, JWT, API keys), and input validation as a security boundary.
- **Webhooks & async APIs** — delivery guarantees, retries, signatures.

## Data & storage
- **Relational (SQL)** — schema design, normalization vs denormalization, **indexes** (and reading a
  query plan), transactions & isolation levels, connection pooling, migrations.
- **NoSQL families** — KV, document, wide-column, graph — and the **access pattern** each suits.
- **Caching** — layers (client/CDN/app/DB), cache-aside vs write-through/back, TTL + eviction, and the
  stampede/penetration/avalanche trio (see [system-design](../system-design/README.md)).
- **Search & blob** — when to add a search index; object storage for large/media data.
- Pick the store **from the access pattern**, not from fashion.

## Concurrency & performance
- Threads vs async/event loops; processes vs coroutines; the GIL (if Python); thread pools.
- **Synchronization** — locks, races, deadlocks, atomics; prefer immutable/shared-nothing designs.
- **Backpressure & queues** — bound your work; fail fast; shed load.
- Performance basics: avoid N+1, batch IO, stream large payloads, profile before optimizing, cache hot
  paths. Measure **p95/p99**, not averages.

## Reliability & correctness
- Timeouts, **retries with backoff + jitter**, circuit breakers, graceful degradation, bulkheads.
- Idempotent writes; outbox pattern for reliable messaging; dead-letter queues.
- Observability from day one: structured logs, metrics, traces, request IDs
  (see [devops-sre](../devops-sre/README.md)).

## Engineering craft
- **Testing** — unit/integration/e2e, the test pyramid, fixtures, contract tests, and *fast* feedback.
- **Clean code** — clear names, small functions, boundaries, dependency injection; code that reads like
  the code around it.
- **Security basics** — authn/authz, least privilege, secrets management, the OWASP Top 10,
  never trust input (including LLM output — see [ai-engineering](../ai-engineering/llm-and-agents.md)).
- Version control hygiene, code review, CI, and writing design docs.

## How to practice
Build one service end to end: REST/gRPC API + a database + a cache + an async worker (queue) + tests +
metrics. Then containerize and deploy it (see [devops-sre](../devops-sre/README.md)) and add an LLM
feature on top. That single project exercises most of this page.

## Go deeper — the resource map

Every topic on this page expands in **[🗺 Backend — Topic-by-Topic Resource Map](resources.md)**: 20
sections (web/HTTP/DNS → OS/CS → languages → git → SQL & NoSQL → APIs → auth → caching → security →
testing → CI/CD → messaging → search → observability → containers → gateways/mesh → architecture →
performance at scale), each with link-checked docs, canonical papers, and a video — plus a single top
pick per sub-topic so you always know where to start.

Broader cross-pillar lists: [resources/README.md](../resources/README.md) (master list) and the
[🗂️ GitHub repos & roadmaps index](../resources/github-repos.md).
