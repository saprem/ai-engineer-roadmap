# System Design

The single highest-leverage interview skill for Senior/Lead. This section gives you a **reusable
framework**, the **numbers** to reason with, the **building blocks**, and **practice prompts**.

> Senior/Lead bar: it's not about naming components. It's about **driving ambiguity to a concrete
> design, defending tradeoffs, naming failure modes, and knowing the cost.**

---

## The 7-step framework (use this every time)

```mermaid
flowchart TD
    R["1. Requirements<br/>functional + non-functional"] --> E["2. Estimates<br/>QPS, storage, bandwidth"]
    E --> A["3. API<br/>contracts & entities"]
    A --> D["4. Data model<br/>stores & schema"]
    D --> H["5. High-level design<br/>boxes & arrows"]
    H --> S["6. Scale & deep-dive<br/>bottlenecks, one component deep"]
    S --> T["7. Tradeoffs & wrap-up<br/>failure modes, cost, what you'd do next"]
```

1. **Requirements (2–4 min).** Ask clarifying questions. Separate **functional** ("users can post,
   follow, see a feed") from **non-functional** (scale, latency SLO, consistency, availability,
   read/write ratio). State assumptions out loud and get buy-in. *This is where seniors shine — scope.*
2. **Estimates.** Back-of-envelope: DAU → QPS (peak = ~2–3× average), storage/day, bandwidth, cache
   size. Numbers justify every later decision (do we need sharding? a cache? a CDN?).
3. **API.** Define the handful of endpoints/contracts. This pins down the data that flows and surfaces
   edge cases (pagination, idempotency keys, auth).
4. **Data model.** Entities, access patterns, and the **store choice** (SQL vs KV vs document vs
   wide-column vs search vs blob). *Pick the store from the access pattern, not from fashion.*
5. **High-level design.** Draw the boxes: clients → LB → services → stores → async. Show the write path
   and the read path explicitly.
6. **Scale & deep-dive.** Find the bottleneck from your estimates and go deep on **one** component
   (e.g., the feed fan-out, the rate limiter, the dedup). This is where senior signal lives.
7. **Tradeoffs & wrap-up.** Consistency vs availability, cost, failure modes + mitigations, what you'd
   monitor, and what you'd build next with more time.

Keep a running clock. A common failure is spending 20 minutes on requirements and never reaching scale.

---

## Back-of-the-envelope numbers to memorize

**Latency (Jeff Dean's "numbers everyone should know", rounded):**

| Operation | ~Time |
|---|---|
| L1 cache reference | ~1 ns |
| Main memory reference | ~100 ns |
| SSD random read | ~16–100 µs |
| Round trip within a datacenter | ~0.5 ms |
| Read 1 MB sequentially from SSD | ~1 ms |
| Disk (HDD) seek | ~10 ms |
| Round trip CA ↔ Netherlands | ~150 ms |

**Rules of thumb:** memory is fast, disk is slow, network is slower, cross-region is *much* slower.
1 day ≈ 86,400 s (≈ 10⁵). 1M writes/day ≈ ~12/s average. A single modern server handles **thousands**
of simple QPS; a SQL DB on good hardware does **low-thousands** of writes/s before you shard.

**Sizing:** estimate per-record bytes × records/day × retention. Convert to GB/TB. Decide: fits in RAM?
one node? needs partitioning? Keep one significant figure — precision isn't the point, the *decision* is.

---

## Core building blocks (know the tradeoffs, not just the name)

- **Load balancing** — L4 vs L7, health checks, sticky sessions, and why you generally avoid stickiness.
- **Caching** — client/CDN/app/DB layers; cache-aside vs write-through vs write-back; **TTL + eviction
  (LRU/LFU)**; the three horsemen: **stampede, penetration, avalanche**, and their fixes (request
  coalescing, negative caching, jittered TTLs).
- **Databases** — SQL (ACID, joins, strong consistency) vs NoSQL families (KV, document, wide-column,
  graph); **indexing** (B-tree vs LSM), **normalization vs denormalization**, read replicas.
- **Partitioning/sharding** — by hash, range, or directory; **consistent hashing**; hot shards and how
  to rebalance.
- **Replication** — single-leader, multi-leader, leaderless; sync vs async; replication lag and
  read-your-writes.
- **Messaging/queues** — Kafka vs SQS/RabbitMQ; at-least-once vs exactly-once (and why exactly-once is a
  lie you engineer around with **idempotency**); backpressure, DLQs, ordering.
- **CDN & object storage** — static/media offload, signed URLs, edge caching.
- **Search** — inverted indexes (Elasticsearch/OpenSearch), when to add a search store vs query the DB.
- **Rate limiting** — token bucket vs leaky bucket vs sliding window; local vs distributed (Redis).
- **Coordination** — leader election, distributed locks, and when you *don't* need them.

See also [distributed-systems/README.md](../distributed-systems/README.md) for the theory
(consistency, consensus, CAP) and [backend/README.md](../backend/README.md) for the service-level view.

---

## Consistency & availability (say this crisply)

- **CAP, honestly:** during a network partition you choose availability **or** linearizable consistency.
  Outside a partition you can have both. Most systems are **tunable** (quorums) rather than purely CP/AP.
- **Consistency spectrum:** strong/linearizable → read-your-writes → monotonic → eventual. Pick per use
  case: payments want strong; a like-count tolerates eventual.
- **Idempotency** is your friend for retries, dedup, and "exactly-once"-feeling pipelines.

---

## A worked example (compressed): "Design a URL shortener"

1. **Requirements:** create short→long mapping, redirect, custom aliases, analytics (optional).
   Non-functional: redirect **read-heavy** (100:1), low latency (<50 ms), high availability.
2. **Estimates:** 100M new URLs/month ≈ ~40 writes/s; 100:1 reads ≈ ~4k reads/s peak ~10k. 7-char
   base62 key space = 62⁷ ≈ 3.5T — plenty.
3. **API:** `POST /urls {long_url, alias?}` → `{short}`; `GET /{short}` → 301/302 redirect.
4. **Data model:** KV store `short → long` (+ owner, created_at, expiry). Reads dominate → cache hot keys.
5. **High-level:** client → LB → service → cache (Redis) → KV store; async analytics via a queue.
6. **Deep-dive — key generation:** pre-generated key pool or base62 of a distributed counter/snowflake
   id vs hash-of-URL + collision handling. Discuss custom aliases → uniqueness check.
7. **Tradeoffs:** 301 (cacheable, kills analytics) vs 302; cache stampede on a viral link → coalescing;
   expiry/GC; cost of the cache tier. Monitor redirect p99, cache hit rate, error rate.

More prompts with model structure: [interview-prep/system-design-questions.md](../interview-prep/system-design-questions.md).

---

## How to practice (this is a skill, not knowledge)

- Do reps **out loud, on a timer (~45 min), drawing as you go.** Record yourself.
- After each rep, grade against the 7 steps: did you estimate? pick stores from access patterns? go deep
  on one thing? name failure modes and cost?
- Read how real companies actually did it — the
  [company engineering blogs](../resources/company-engineering-blogs.md) and
  [case studies](../case-studies/README.md) turn textbook answers into credible ones.

## Best resources (see [resources](../resources/README.md) for the full, link-verified list)
- **Book:** *Designing Data-Intensive Applications* (Kleppmann) — the bible for the data layer.
- **Book/site:** *System Design Interview* Vol 1 & 2 (Alex Xu) + the ByteByteGo newsletter.
- **Repos:** `donnemartin/system-design-primer`; `ByteByteGoHq/system-design-101`.
- **Video teachers:** curated in [resources/youtube-and-teachers.md](../resources/youtube-and-teachers.md).
