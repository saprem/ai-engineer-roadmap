# Troubleshooting at Scale

Debugging production is a **senior/lead skill interviewers probe directly** ("walk me through an incident
you led"). This is method + muscle memory, not trivia. Your infra/SRE background is a direct advantage —
make it legible.

> The method in one line: **observe → hypothesize → test one variable → narrow → fix → verify → prevent.**
> Change one thing at a time. Follow the evidence, not your first guess.

---

## A repeatable debugging method

```mermaid
flowchart LR
    S["Symptom<br/>(alert / report)"] --> M["Measure<br/>metrics·logs·traces"]
    M --> H["Hypothesize<br/>most-likely cause"]
    H --> T["Test one variable"]
    T --> N{"Confirmed?"}
    N -- no --> H
    N -- yes --> F["Fix + verify<br/>with evidence"]
    F --> P["Prevent<br/>postmortem + action items"]
```

1. **Reproduce / localize** — when did it start? what changed (deploy, config, traffic, dependency)?
   who/what is affected (blast radius)? Narrow by **layer** (client → LB → service → DB → dependency)
   and by **recent change** (most incidents follow a deploy or config change).
2. **Measure before guessing** — use the four golden signals (latency, traffic, errors, saturation).
   Let metrics/logs/traces point you; don't fix in the dark.
3. **Bisect** — halve the search space each step (which service? which endpoint? which dependency? which
   host?). Binary search beats random poking.
4. **Test one variable at a time** — otherwise you won't know what fixed it.
5. **Mitigate first, root-cause second** — in a live incident, **stop the bleeding** (rollback, failover,
   scale out, shed load, feature-flag off) before the deep investigation. Restoring users > being right.
6. **Verify with evidence** — confirm the fix with the same metric that showed the problem. "Looks fine"
   is not verification.
7. **Prevent** — blameless postmortem, action items, and a test/alert so it can't silently recur.

---

## Incident response (what "leading an incident" means)

- **Roles:** Incident Commander (coordinates, decides), comms lead (stakeholders), ops/subject experts.
  The IC manages the response; they don't have to be the one typing fixes.
- **Severity & escalation:** classify sev, page the right people, open a channel/bridge, keep a timeline.
- **Communicate:** regular, honest status updates; set expectations; separate mitigation from root cause.
- **Blameless postmortems:** timeline, impact, root cause(s), what went well/poorly, and concrete,
  owned action items. Culture of learning, not blame (see Google SRE book).

---

## Performance debugging

- **Latency:** find the slow layer with traces; look at **p95/p99**, not averages (tail latency is where
  users hurt). Common causes: N+1 queries, missing index, lock contention, GC pauses, cold caches,
  chatty network calls, serialization, head-of-line blocking.
- **Throughput/saturation:** CPU vs memory vs IO vs network bound? Use **USE** (Utilization, Saturation,
  Errors) for resources and **RED** (Rate, Errors, Duration) for services.
- **Databases:** read the **query plan**, add/verify indexes, watch connection-pool exhaustion, slow-query
  logs, lock waits, replication lag, hot partitions.
- **Memory:** leaks vs legitimate growth; OOMKills (k8s limits); heap profiles; GC tuning.
- **Tools:** profilers/flame graphs, `EXPLAIN ANALYZE`, `top/htop/iostat/vmstat`, distributed tracing,
  and load tests to reproduce.

## Distributed-systems failure modes (name these in interviews)

Cascading failures & retry storms (fix: backoff + jitter, circuit breakers, load shedding); thundering
herd / cache stampede (request coalescing, jittered TTLs); hot shards/partitions; **gray failures**
(partially degraded, not down); clock skew; network partitions; slow dependency dragging down callers
(timeouts + bulkheads); poison messages (DLQs). Each has a standard mitigation — know the pair.

## Debugging LLM/agent systems (the new surface)

- **Bad output?** inspect the **actual prompt sent** (post-templating) and the raw completion; check
  retrieval (did the right chunks come back?), context overflow, and temperature.
- **Agent looping / runaway cost?** check step/budget caps, no-progress detection, and the tool-call
  trace (see [ai-engineering §6](../ai-engineering/llm-and-agents.md#6-agentic-systems--loops)).
- **Latency/cost spikes?** token counts, large context, provider throttling, missing cache hits.
- Instrument everything: per-request tokens, latency, cost, tool calls, retrieval hits, eval scores.

## How to practice
- Keep a `mistakes.md`: every bug you hit → symptom, root cause, fix, prevention. This becomes your
  interview story bank.
- Break your own systems on purpose (chaos): kill a pod, add latency to a dependency, fill a disk,
  revoke a credential — then debug and fix using the method above.
- Prepare **2–3 incident stories** in STAR form (see
  [interview-prep/behavioral.md](../interview-prep/behavioral.md)): what broke, how you localized it,
  what you decided under pressure, the outcome, and what you changed to prevent recurrence.

## Resources (start here)
- **Method:** SRE Book — [Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
  · [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/) ·
  SRE Workbook — [Incident Response](https://sre.google/workbook/incident-response/),
  [Postmortem Culture](https://sre.google/workbook/postmortem-culture/).
- **Performance (Brendan Gregg):** [USE Method](https://www.brendangregg.com/usemethod.html) ·
  [Flame Graphs](https://www.brendangregg.com/flamegraphs.html) ·
  [Linux perf analysis in 60,000 ms (Netflix)](https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55).
- **Latency:** [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) ·
  [How NOT to Measure Latency — Gil Tene](https://www.youtube.com/watch?v=lJ8ydIuPFeU).
- **Failure stories (for your story bank):** [danluu/post-mortems](https://github.com/danluu/post-mortems)
  · [k8s.af](https://k8s.af/) · [Anthropic postmortem](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues).

Full link-checked list in [resources/README.md](../resources/README.md) and
[company engineering blogs](../resources/company-engineering-blogs.md).
