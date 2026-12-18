# 🧑‍💻 The Real-Project / Deep-Dive Discussion Round

Senior and Lead loops almost always include a round where you **discuss a real system you built** and
the interviewer drills into the hard parts: *why this design, what broke, what you'd do differently.*
Unlike greenfield "design Twitter" HLD, this round tests **judgment earned from production** — and the
richest material comes from the unglamorous work: **CI systems, database migrations, and ETL / data
pipelines.** This page is a bank of real operational problems to be ready to discuss, plus how to tell
the story.

> **Companion:** this page is the primer — how the round works, the problem framings, and how to tell the
> story. For the full, machine-verified reading list (CI/CD, migrations & ETL war-stories, guides, videos —
> 540+ link-checked resources) see the **[Project Deep-Dive Resource Map](project-deep-dive-resources.md)**.

**Jump to:** [How the round works](#how-the-round-works) · [CI/CD systems](#cicd-systems--real-problems) · [Database migrations](#database-migrations--real-problems) · [ETL & data pipelines](#etl--data-pipelines--real-problems) · [Telling the story](#how-to-tell-the-story)

---

## How the round works

The interviewer wants to see a senior engineer *think*: scope ambiguity, weigh options, make a call
under constraints, own the outcome, and reflect. They will **keep drilling** until they hit the edge of
your understanding — so pick a project you can defend three layers deep.

- **Pick projects with real tension:** a migration that risked downtime, a pipeline that kept corrupting
  data, a CI system that blocked 200 engineers. Scope, constraints, and a hard decision beat a
  feature that "just worked."
- **Know the numbers:** scale, latency, cost, error rate, team size, timeline. Vague = junior.
- **Own the tradeoffs and the misses:** what you rejected and why; what went wrong; what you'd change.
  Admitting a mistake and what you learned is a *strong* signal, not a weak one.

---

## CI/CD systems — real problems

- **Flaky tests.** Tests that pass/fail nondeterministically erode trust and block merges.
  *What good looks like:* detection + **quarantine** (don't let flakes block), root-causing (shared
  state, time, ordering, concurrency, network), retries as a smell not a fix, and tracking flake rate.
  - [Flaky Tests at Google and How We Mitigate Them](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html) — the canonical treatment.
- **Slow pipelines & build caching.** 45-minute CI kills throughput.
  *What good looks like:* caching (remote build cache), incremental builds, **test impact analysis**
  (run only affected tests), parallelization/sharding, and measuring p50/p95 pipeline time.
- **Merge queues & keeping main green.** Parallel merges each pass alone but break together.
  *What good looks like:* a **merge/merge-queue** that tests the actual merged result serially-enough to
  stay green — the "Not Rocket Science Rule."
- **Monorepo CI at scale.** One repo, thousands of targets, don't rebuild the world.
  *What good looks like:* dependency-graph-aware builds (Bazel-style), affected-target selection,
  remote cache + execution.
- **Nondeterminism & bisection.** Reproducing and locating a regression.
  *What good looks like:* deterministic builds, pinned deps, `git bisect`/automated bisection, and
  fast-feedback ordering (cheap tests first).
  - Foundations: [Continuous Integration (Martin Fowler)](https://martinfowler.com/articles/continuousIntegration.html) and the [DORA metrics](https://dora.dev/guides/dora-metrics/).

## Database migrations — real problems

- **Zero-downtime schema change.** Alter a hot table without taking the app down.
  *What good looks like:* the **expand/contract (parallel change)** pattern — add new, backfill,
  dual-read/write, switch, remove old — never a destructive change in one step.
  - [ParallelChange (Martin Fowler)](https://martinfowler.com/bliki/ParallelChange.html) — the pattern.
  - [Evolutionary Database Design (Fowler & Sadalage)](https://martinfowler.com/articles/evodb.html).
- **Online schema-change tools.** `ALTER` locks big tables; tools rewrite without long locks.
  *What good looks like:* knowing [gh-ost](https://github.com/github/gh-ost) and
  pt-online-schema-change (Percona) for MySQL, and the trigger-vs-replication tradeoff;
  Postgres: avoiding unsafe operations via [strong_migrations](https://github.com/ankane/strong_migrations).
- **Large backfills.** Populate a new column across billions of rows safely.
  *What good looks like:* batched + throttled backfill, idempotent + resumable, off-peak, watching
  replication lag and lock contention.
- **Dual writes & cutover.** Keep old and new in sync during the transition.
  *What good looks like:* dual-write + reconcile + shadow-read verification before cutover; a rollback plan.
- **Lock contention & long migrations.** A migration stalls the whole DB.
  *What good looks like:* lock-timeout + retry, `NOT VALID` then validate (Postgres), create indexes
  `CONCURRENTLY`, and never wrapping a long migration in one giant transaction.
  - War stories: [Stripe — Online migrations at scale](https://stripe.com/blog/online-migrations),
    [Shopify — composite primary keys in Rails](https://shopify.engineering/how-to-introduce-composite-primary-keys-in-rails),
    and [Notion — sharding Postgres](https://www.notion.com/blog/sharding-postgres-at-notion); many more in the
    [Resource Map](project-deep-dive-resources.md#3-database-migrations-real-problems).

## ETL & data pipelines — real problems

- **Idempotency & safe reprocessing.** Re-running a job must not double-count or corrupt.
  *What good looks like:* **idempotent, partitioned writes** (overwrite a partition, not append),
  deterministic transforms, and replayable inputs — the heart of *Functional Data Engineering*.
- **Backfills.** Recompute history after a logic fix without breaking live data.
  *What good looks like:* parameterized date ranges, isolated backfill runs, idempotent partitions,
  and bounded blast radius.
- **Late-arriving & out-of-order data.** Events show up hours late.
  *What good looks like:* **watermarks**, windowing, and a reprocessing strategy;
  **exactly-once vs at-least-once + dedup** chosen deliberately.
- **Schema evolution & data contracts.** An upstream field changes and breaks everything downstream.
  *What good looks like:* backward/forward-compatible schemas (Avro/Protobuf registry), data contracts,
  and validation at the boundary.
- **Data quality.** Silent corruption is worse than a loud failure.
  *What good looks like:* automated checks/assertions in-pipeline — e.g.
  [Great Expectations](https://greatexpectations.io/) or [dbt tests](https://docs.getdbt.com/docs/build/data-tests)
  — plus freshness/volume/anomaly monitoring and alerting.
- **Orchestration.** Dependencies, retries, SLAs across hundreds of jobs.
  *What good looks like:* a DAG orchestrator ([Airflow](https://airflow.apache.org/),
  [Dagster](https://dagster.io/), Prefect), idempotent tasks, backfill support, and SLA alerts.
- **CDC (change data capture).** Stream DB changes to the warehouse/lake.
  *What good looks like:* [Debezium](https://debezium.io/)-style log-based CDC, ordering, and handling
  schema changes + snapshots.
- **[AI] ML / LLM data pipelines.** Feature, embedding, and RAG-indexing pipelines.
  *What good looks like:* reproducible feature computation (train/serve skew!), incremental re-embedding,
  and index freshness vs cost. See [RAG design](../system-design/practice-problems.md#9-ai-and-ml-systems).

---

## How to tell the story

A repeatable structure that survives deep drilling:

1. **Context & constraints** — what, scale, team, deadline, what you *couldn't* change.
2. **The problem / tension** — the specific hard thing (downtime risk, data corruption, blocked team).
3. **Options considered** — at least two, with real tradeoffs (not strawmen).
4. **The decision** — what you chose and *why*, given the constraints.
5. **Execution & what broke** — how you rolled out safely (migrations: expand/contract + rollback;
   pipelines: backfill + validation; CI: quarantine + measure).
6. **Outcome** — the numbers: before/after latency, flake rate, pipeline time, incident reduction.
7. **Reflection** — what you'd do differently, and what you learned.

Pair this with the [🗣️ behavioral prep](behavioral.md) (leadership, conflict, impact) and the
[🏗️ system design practice problems](../system-design/practice-problems.md) (for the greenfield round).

---

**See also:** [🎯 Interview Prep](README.md) · [🗣️ Behavioral](behavioral.md) · [🏛️ System Design Qs](system-design-questions.md) · [🏗️ Practice problems](../system-design/practice-problems.md) · [⚡ Performance Engineering](../performance-engineering/README.md) · [🚨 Troubleshooting](../troubleshooting/README.md) · [🧱 Backend map: testing §12](../backend/resources.md#12-testing-unit--integration--e2e-test-pyramid-contract-testing) · [CI/CD §13](../backend/resources.md#13-cicd-github-actions-gitopsargo-cd-deployment-strategies)

_Authored 2026-12-17. The exhaustive, machine-verified link library is the companion [Resource Map](project-deep-dive-resources.md) (verified 2026-12-18)._
