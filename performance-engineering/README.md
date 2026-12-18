# ⚡ Performance Engineering

How to make systems **fast, predictable, and scalable under load** — and how to *prove* it with load,
stress, soak, and spike testing. This is a Senior/Lead differentiator: anyone can make a demo work;
senior engineers know where it breaks, at what load, and why — and can show the numbers.

It sits next to [⚙️ DevOps / SRE](../devops-sre/README.md) and [🚨 Troubleshooting](../troubleshooting/README.md),
and builds on the scalability fundamentals in the
[🧱 Backend resource map §20](../backend/resources.md#20-performance-and-scalability-fundamentals-load-balancing-scaling-statelessness).

> **Looking for the exhaustive list?** This page is the concepts + how-to overview. Its companion
> **[Performance Engineering — Resource Map](resources.md)** is the full machine-verified link library —
> 12 sections, 800+ link-checked resources (load generators, profilers, capacity planning, LLM inference).

**Jump to:** [Vocabulary](#vocabulary-be-precise) · [Test types](#the-types-of-performance-tests) · [How to run a test](#how-to-actually-run-a-performance-test) · [Find the bottleneck](#finding-the-bottleneck) · [Tools](#tools) · [Capacity & pitfalls](#capacity-planning--benchmarking-pitfalls) · [LLM perf](#ai-llm--inference-performance) · [Books & talks](#books-talks--courses)

---

## Why it matters (and how it's tested)

- **In interviews:** "How would you load test this?", "What's your p99 and why?", "Walk me through
  diagnosing a latency regression", "How many requests/sec can one instance handle — how do you know?"
- **On the job:** capacity planning, cost control (perf = money at scale), launch readiness, SLA defense,
  and incident debugging. For AI systems it's existential — GPUs are expensive and inference is slow.
- **The mindset:** *measure, don't guess; optimize the bottleneck, not the code you find interesting;
  percentiles over averages; reproduce before you fix.*

---

## Vocabulary (be precise)

Senior interviews punish sloppy terms. Know these cold:

- **Latency vs throughput.** Latency = time per request (a duration). Throughput = requests per unit
  time (a rate). They are *not* inverses once there's queueing — pushing throughput up usually pushes
  tail latency up.
- **Percentiles (p50/p90/p95/p99/p99.9).** Report the distribution, not the mean. "Average latency"
  hides the users having a bad time. At scale the **tail dominates**: a request that fans out to 100
  services waits on the slowest of 100 — see *The Tail at Scale*.
- **Saturation & utilization.** Utilization = how busy a resource is; saturation = how much work is
  queued waiting for it. Latency explodes as utilization approaches 100% (queueing theory).
- **Concurrency vs parallelism.** Concurrency = dealing with many things at once (structure);
  parallelism = doing many things at once (execution).
- **Little's Law:** `L = λ × W` (concurrency = arrival rate × latency). The one equation to memorize —
  it ties in-flight requests, throughput, and latency, and it's how you sanity-check a load test.
  [Little's Law (Wikipedia)](https://en.wikipedia.org/wiki/Little%27s_law)
- **Amdahl's Law & the Universal Scalability Law (USL).** Why adding machines stops helping — serial
  fractions (Amdahl) and *coherency/crosstalk* costs (Gunther's USL) make throughput curve over and
  even go *down* past a point.
- **Coordinated omission.** The most common load-test lie: when the load generator waits for a slow
  response it *stops sending* during the stall, so the stall never shows up in the latency histogram.
  Results look great and are wrong by orders of magnitude at the tail. Use a tool/mode that corrects
  for it (constant arrival rate, e.g. `wrk2`, k6 arrival-rate executors) and [HdrHistogram](https://github.com/HdrHistogram/HdrHistogram).

---

## The types of performance tests

| Test | The question it answers | How you run it | Watch for |
|---|---|---|---|
| **Smoke / shakeout** | Does the test rig + system work at all? | Tiny load, short | Script/env bugs before you waste a big run |
| **Load** | Does it meet SLOs at *expected* peak? | Ramp to target RPS/users, hold (steady state) | p95/p99 vs SLO, error rate, resource headroom |
| **Stress** | Where does it *break*, and how? | Ramp past expected peak until it degrades | The failure mode — graceful vs cliff; what saturates first |
| **Spike** | Can it survive a sudden surge? | Jump load near-instantly, then drop | Autoscaling lag, cold caches, queue buildup, recovery time |
| **Soak / endurance** | Does it degrade over *hours/days*? | Moderate load held for a long time | Memory leaks, FD/connection leaks, disk fill, GC creep, cache bloat |
| **Breakpoint / capacity** | What's the max sustainable throughput? | Slowly increase load to find the "knee" | The point where latency rises super-linearly (saturation) |
| **Scalability** | Does it scale horizontally/vertically? | Measure throughput at 1, 2, 4, 8… nodes | Sub-linear scaling, shared bottleneck (DB, lock, cache) |
| **Volume (flood)** | How does it behave with *large data*? | Big datasets/tables/payloads | Index/plan changes, pagination, memory, slow queries |

A single engagement often chains several: smoke → baseline load → breakpoint → stress → soak.

---

## How to actually run a performance test

1. **Define objectives & SLOs first.** "p99 < 200 ms at 5k RPS with <0.1% errors." Without a target,
   a load test is just noise. Tie to [SLIs/SLOs](../backend/resources.md#16-observability-opentelemetry-prometheus-grafana-three-pillars).
2. **Model a realistic workload.** Real endpoint mix, realistic payloads and data cardinality, and
   **think time** between user actions. Decide **open vs closed model**: *closed* = fixed virtual users
   looping (concurrency capped — hides queueing); *open* = requests arrive at a fixed *rate* regardless
   of responses (reveals the tail, avoids coordinated omission). Prefer arrival-rate (open) for API SLOs.
3. **Baseline.** Measure the current system before any change, so you can attribute deltas.
4. **Instrument *before* you test.** Server metrics (CPU, mem, run queue, GC, connections), app metrics
   (RED: rate/errors/duration), DB (slow queries, locks, pool saturation), and traces. A load test with
   no observability tells you *that* it's slow, never *why*.
5. **Ramp to find the knee.** Increase load in steps, hold each step to steady state, and plot
   throughput and p99 vs offered load. The **knee** (where latency turns up sharply) is your capacity.
6. **Read percentiles, not averages** — and make sure the tool isn't lying via coordinated omission.
7. **Isolate the bottleneck, fix one thing, re-test.** Use the [USE method](#finding-the-bottleneck).
   Change one variable at a time or you can't attribute the result.
8. **Test somewhere prod-like**, then consider **production load testing** (shadow/replay traffic,
   canary, dark launches) because staging never perfectly mirrors prod data and topology.
9. **Write it up:** target, setup, graphs, the bottleneck, the fix, the new numbers, and the next limit.

---

## Finding the bottleneck

- **USE method (resources):** for every resource (CPU, memory, disk, network, locks) check
  **U**tilization, **S**aturation, **E**rrors. Fast, systematic, catches the thing you'd overlook.
  [The USE Method (Brendan Gregg)](https://www.brendangregg.com/usemethod.html)
- **RED method (services):** per request-driven service track **R**ate, **E**rrors, **D**uration.
  [The RED Method (Grafana)](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/)
- **Flame graphs:** visualize where CPU time (or off-CPU/alloc time) actually goes — the fastest way to
  find a hot path. [Flame Graphs (Brendan Gregg)](https://www.brendangregg.com/flamegraphs.html)
- **Work down the stack:** app profiler → syscalls/`strace` → OS tools (`top`, `vmstat`, `iostat`,
  `pidstat`) → eBPF for deep kernel/latency tracing. Don't optimize app code if you're disk- or
  lock-bound. [Linux Performance (Brendan Gregg)](https://www.brendangregg.com/linuxperf.html)

---

## Tools

**Load generators**
- [k6 (Grafana)](https://github.com/grafana/k6) — modern, scriptable in JS, first-class arrival-rate
  executors (good vs coordinated omission), great CI integration. The default pick today.
- [Locust](https://github.com/locustio/locust) — load tests in Python; easy to express complex user flows.
- [Apache JMeter](https://jmeter.apache.org/) — the veteran; GUI + huge protocol/plugin ecosystem.
- [Gatling](https://gatling.io/) — Scala/Java DSL, excellent HTML reports; strong for CI.
- [Artillery](https://github.com/artilleryio/artillery) — YAML/JS, cloud-scale, good for WebSocket/SSE.
- [wrk](https://github.com/wg/wrk) and [wrk2](https://github.com/giltene/wrk2) — tiny, brutal HTTP
  benchmarks; **wrk2** adds constant-throughput + correct latency (fixes coordinated omission).
- [vegeta](https://github.com/tsenart/vegeta) — constant-rate HTTP load, scriptable, great plots.
- [hey](https://github.com/rakyll/hey) and [Fortio](https://github.com/fortio/fortio) — quick CLI load;
  Fortio is the Istio/gRPC-friendly one.

**Profilers**
- [perf / Linux profiling (Brendan Gregg)](https://www.brendangregg.com/linuxperf.html) — CPU/syscall/
  perf-events profiling; pairs with flame graphs.
- [Go pprof](https://go.dev/blog/pprof) — CPU, heap, block, mutex profiles for Go services.
- [async-profiler](https://github.com/async-profiler/async-profiler) — low-overhead JVM profiler
  (CPU + allocation + lock), flame-graph output.
- [py-spy](https://github.com/benfred/py-spy) — sampling profiler for Python, attaches to a running
  process (no code changes) — ideal in prod.
- [bcc / eBPF tools](https://github.com/iovisor/bcc) — deep latency/off-CPU/IO tracing with low overhead.

---

## Capacity planning & benchmarking pitfalls

- **Coordinated omission** (again — it's that common). Verify your tool reports true tail latency.
- **Warmup matters:** JIT (JVM), cache fills, connection-pool ramp, and CPU frequency scaling make the
  first seconds unrepresentative. Discard warmup; measure steady state.
- **Microbenchmark fallacies:** dead-code elimination, constant folding, and GC skew lie to you. On the
  JVM use [JMH](https://github.com/openjdk/jmh); in general, benchmark realistic units of work.
- **Noisy neighbors & shared infra:** cloud CPU steal, throttling, and shared DBs make runs irreproducible
  — pin the environment and repeat runs.
- **One bottleneck at a time:** fixing a non-bottleneck changes nothing (Amdahl). Prove the bottleneck
  with data first.
- **Capacity planning:** derive instance count from measured per-instance capacity + headroom + the
  spike/failover margin; revisit as the workload mix shifts. Pairs with
  [overload/backpressure](../backend/resources.md#20-performance-and-scalability-fundamentals-load-balancing-scaling-statelessness).

---

## AI: LLM / inference performance

Inference perf is its own discipline — latency, throughput, and **cost per token** trade off hard.

- **Metrics to know:** **TTFT** (time to first token), **ITL/TPOT** (inter-token latency / time per
  output token), **tokens/sec**, throughput (req/s or tokens/s) vs per-request latency, and how
  **continuous batching** + **KV-cache** reuse change all of them as concurrency rises.
- **Levers:** batching, KV-cache (and prefix/prompt caching), quantization, speculative decoding,
  tensor/pipeline parallelism, paged attention, and right-sizing GPUs.
- **Tooling:** [vLLM](https://github.com/vllm-project/vllm) (serving + benchmarking scripts),
  [LLMPerf](https://github.com/ray-project/llmperf) (ray-project load tester for LLM endpoints),
  NVIDIA GenAI-Perf _(verify)_, and [MLPerf Inference](https://mlcommons.org/benchmarks/inference/)
  for standardized comparisons. GPU profiling: `nvidia-smi`, Nsight, and the PyTorch profiler.
- **Load-testing LLM endpoints:** model realistic prompt/output token distributions (cost and latency
  scale with tokens, not just requests), test streaming (SSE) under concurrency, and watch queue depth +
  GPU memory as you ramp. See also the serving-system design problem in
  [system design practice problems](../system-design/practice-problems.md).

---

## Books, talks & courses

- [Systems Performance, 2nd ed. (Brendan Gregg)](https://www.brendangregg.com/systems-performance-2nd-edition-book.html)
  — the definitive book; methodology (USE), tools, and every layer of the stack.
- [BPF Performance Tools (Brendan Gregg)](https://www.brendangregg.com/bpf-performance-tools-book.html)
  — deep eBPF-based observability.
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/) and
  [SRE Workbook](https://sre.google/workbook/table-of-contents/) — SLOs, overload, addressing cascading
  failures, load testing for reliability.
- [High Performance Browser Networking (Ilya Grigorik)](https://hpbn.co/) — free book; latency, TCP/TLS,
  HTTP/2-3 performance.
- **Talk:** Gil Tene, *"How NOT to Measure Latency"* — the canonical coordinated-omission talk _(verify)_.

---

**See also:** [🧱 Backend resource map](../backend/resources.md) · [🏛️ System Design](../system-design/README.md) · [🏗️ System Design practice problems](../system-design/practice-problems.md) · [🌐 Distributed Systems](../distributed-systems/README.md) · [⚙️ DevOps / SRE](../devops-sre/README.md) · [🚨 Troubleshooting](../troubleshooting/README.md)

_Concepts curated 2026-12-17. For the full, link-checked library see the [Resource Map](resources.md)._
