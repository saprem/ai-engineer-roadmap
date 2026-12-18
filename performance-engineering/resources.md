# ⚡ Performance Engineering — Topic-by-Topic Resource Map

An exhaustive, **link-checked** reading map for performance engineering and performance/load testing, from the
vocabulary (percentiles, queueing, coordinated omission) through test design, load generators, profilers,
capacity planning, and LLM inference performance. Pair it with the concepts in
[performance-engineering/README.md](README.md); it sits next to the
[Backend resource map (§16 observability, §20 performance)](../backend/resources.md), the
[DevOps / SRE](../devops-sre/README.md) and [Troubleshooting](../troubleshooting/README.md) pillars, and the
[System Design](../system-design/README.md) track.

**How to read this**
- Within each **bold sub-label**, the first bullet is the top pick if only one link is wanted.
- **[AI]** marks a resource specific to AI/LLM systems (inference serving, GPU profiling): skip it if out of scope.
- _(verify)_ marks a canonical URL that automated checks could not confirm (bot wall or TLS); the reasons
  are in [the notes at the bottom](#dead-moved-or-unverified-links). Living docs drift: see
  [currency flags](#currency-flags-as-of-2026-12-17).

> **Verified 2026-12-17.** Every link here was fetched (HTTP 200 after redirects, page title checked), and every video confirmed via YouTube oEmbed. The handful of exceptions carry a _(verify)_ flag.

**Jump to:** 1 [Core concepts](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws) · 2 [Test types](#2-performance-test-types) · 3 [Methodology](#3-methodology-slos-workload-models-baselines-and-where-to-test) · 4 [Analysis methods](#4-analysis-methods-use-red-golden-signals-and-flame-graphs) · 5 [Load-testing tools](#5-load-testing-tools) · 6 [System profilers](#6-system-profilers-perf-ebpf-continuous-profiling-viewers-and-gpu-flame-graphs) · 7 [Language profilers](#7-language-level-profilers-and-microbenchmarking) · 8 [Pitfalls and capacity](#8-benchmarking-pitfalls-and-capacity-planning) · 9 [Datastores, network, web](#9-datastore-network-web-and-messaging-performance) · 10 [Production and overload](#10-production-overload-chaos-cloud-and-kubernetes) · 11 [LLM inference and GPU](#11-llm-inference-performance-and-gpu-profiling) · 12 [Books, courses, talks](#12-books-courses-and-talks)

---

### 1. Core concepts: latency, percentiles, queueing, and scalability laws

**Latency, throughput, and percentiles**
- [Monitoring Distributed Systems (Google SRE book, ch. 6)](https://sre.google/sre-book/monitoring-distributed-systems/) — The four golden signals, why latency is tracked as a distribution rather than an average, and bucketed histograms.
- [Why averages suck and percentiles are great (Dynatrace)](https://www.dynatrace.com/news/blog/why-averages-suck-and-percentiles-are-great/) — Plain demonstration of how mean and median diverge on real response-time data.
- [Averages Can Be Misleading: Try a Percentile (Elastic)](https://www.elastic.co/blog/averages-can-dangerous-use-percentile) — Worked examples of a mean hiding slow requests.
- [Is the Mean Really Useless? (Marc Brooker)](https://brooker.co.za/blog/2017/12/28/mean.html) — The counterpoint: where means still earn a place next to percentiles.
- [Some latency measurement pitfalls (Dan Luu)](https://danluu.com/latency-pitfalls/) — How dashboards, sampling, and aggregation quietly distort latency numbers.
- [Goodhearting IQ, cholesterol, and tail latency (Dan Luu)](https://danluu.com/percentile-latency/) — What happens to the rest of the distribution once one percentile becomes the target.
- Quick definitions (Wikipedia): [Latency (engineering)](https://en.wikipedia.org/wiki/Latency_%28engineering%29), [Network throughput](https://en.wikipedia.org/wiki/Throughput), [Percentile](https://en.wikipedia.org/wiki/Percentile), [Apdex](https://en.wikipedia.org/wiki/Apdex) — Terms and formulas to keep exact.

**Tail latency and fan-out**
- [The Tail at Scale (Dean and Barroso)](https://research.google/pubs/the-tail-at-scale/) — Why fan-out turns rare slow responses into the common case, and hedged and tied requests as the fix.
- [Achieving Rapid Response Times in Large Online Services (Jeff Dean)](https://research.google/pubs/achieving-rapid-response-times-in-large-online-services/) — Keynote material on tail-tolerant techniques in large serving systems.
- [Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007, PDF)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) — Classic example of setting latency SLAs at the 99.9th percentile instead of the mean.

**Queueing, utilization, and Little's Law**
- [Telling Stories About Little's Law (Marc Brooker)](https://brooker.co.za/blog/2018/06/20/littles-law.html) — The most readable practical treatment of L = λW and what it implies for load tests.
- [Latency Sneaks Up On You (Marc Brooker)](https://brooker.co.za/blog/2021/08/05/utilization.html) — Why latency climbs sharply as utilization approaches saturation.
- [Metastability and Distributed Systems (Marc Brooker)](https://brooker.co.za/blog/2021/05/24/metastable.html) — Overload feedback loops that keep a system degraded after the trigger is gone.
- [Quantitative System Performance (Lazowska, Zahorjan, Graham, Sevcik)](https://homes.cs.washington.edu/~lazowska/qsp/) — Classic queueing-network text with the full book posted as PDFs.
- [Performance Modeling and Design of Computer Systems (Mor Harchol-Balter, CMU)](https://www.cs.cmu.edu/~harchol/PerformanceModeling/book.html) — Queueing-theory textbook aimed at computer-systems designers; sample chapter and slides online.
- [The Art of Computer Systems Performance Analysis (Raj Jain)](https://www.cse.wustl.edu/~jain/books/perfbook.htm) — Standard text on measurement, simulation, and analytic modeling, with lecture slides and recordings.
- Quick definitions (Wikipedia): [Little's law](https://en.wikipedia.org/wiki/Little%27s_law), [Kingman's formula](https://en.wikipedia.org/wiki/Kingman%27s_formula), [Queueing theory](https://en.wikipedia.org/wiki/Queueing_theory) — Formulas for concurrency, wait time at high utilization, and queue models.

**Scalability laws: Amdahl, Gustafson, and the Universal Scalability Law**
- [How to Quantify Scalability (Neil Gunther)](https://www.perfdynamics.com/Manifesto/USLscalability.html) — The Universal Scalability Law: throughput versus load with contention and coherency penalties.
- [A General Theory of Computational Scalability Based on Rational Functions (arXiv)](https://arxiv.org/abs/0808.1431) — The paper behind the USL, relating it to Amdahl's law.
- [Amdahl's Law in the Multicore Era (Hill and Marty, PDF)](https://research.cs.wisc.edu/multifacet/papers/ieeecomputer08_amdahl_multicore.pdf) — Extends Amdahl's law to symmetric, asymmetric, and dynamic multicore designs.
- [The Pith of Performance (Neil Gunther's blog)](https://perfdynamics.blogspot.com/) — USL fitting and performance-modeling commentary from the law's author.
- Quick definitions (Wikipedia): [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law), [Gustafson's law](https://en.wikipedia.org/wiki/Gustafson%27s_law), [Neil J. Gunther](https://en.wikipedia.org/wiki/Neil_J._Gunther) — Speedup bounds for fixed and scaled workloads, and the USL's author.

**Coordinated omission and HdrHistogram**
- [On Coordinated Omission (ScyllaDB)](https://www.scylladb.com/2021/04/22/on-coordinated-omission/) — Plain-language account of how a stalled load generator hides the stall, with the correction code.
- [Everything You Know About Latency Is Wrong (Tyler Treat)](https://bravenewgeek.com/everything-you-know-about-latency-is-wrong/) — Approachable summary of Gil Tene's talk: why percentile reporting and coordinated omission break most latency benchmarks.
- [Open and Closed, Omission and Collapse (Marc Brooker)](https://brooker.co.za/blog/2023/05/10/open-closed.html) — Ties open versus closed load generators to coordinated omission and overload collapse.
- [Latency Tip Of The Day (Gil Tene)](https://latencytipoftheday.blogspot.com/) — Short posts on reporting maxima, percentiles, and why percentiles cannot be averaged across intervals.
- [wrk2 (Gil Tene)](https://github.com/giltene/wrk2) — Constant-throughput, correct-latency variant of wrk; the reference implementation of the fix.
- [HdrHistogram](https://hdrhistogram.org/) — Home of the high dynamic range histogram that records latency at fixed precision in constant memory.
- [HdrHistogram repository and README (Java)](https://github.com/HdrHistogram/HdrHistogram) — Reference implementation, including recording with an expected interval to correct for omission.
- HdrHistogram ports: [Python](https://github.com/HdrHistogram/HdrHistogram_py), [Go](https://github.com/HdrHistogram/hdrhistogram-go), [Rust](https://github.com/HdrHistogram/HdrHistogram_rust), [.NET](https://github.com/mattwarren/HdrHistogram.NET) — Same encoding and log format across languages.
- [jHiccup (GitHub)](https://github.com/giltene/jHiccup) and [jHiccup (Azul)](https://www.azul.com/products/components/jhiccup/) — Measures platform stalls (GC, OS, hypervisor) independently of the application.
- [Measuring the impact of the .NET Garbage Collector (Matt Warren)](https://mattwarren.org/2014/06/18/measuring-the-impact-of-the-net-garbage-collector/) — jHiccup-style pause measurement recorded into HdrHistogram.

**Percentile tooling: histograms, sketches, and OpenTelemetry**
- [Histograms and summaries (Prometheus)](https://prometheus.io/docs/practices/histograms/) — Why summary quantiles cannot be aggregated across instances while histogram buckets can.
- [Native Histograms (Prometheus spec)](https://prometheus.io/docs/specs/native_histograms/) — The newer high-resolution histogram format and how it differs from classic buckets.
- [Instrumentation (Prometheus)](https://prometheus.io/docs/practices/instrumentation/) — What to measure in online-serving, offline, and batch systems.
- [Metric and label naming (Prometheus)](https://prometheus.io/docs/practices/naming/) — Conventions that keep latency and throughput metrics queryable.
- [Metrics Data Model (OpenTelemetry)](https://opentelemetry.io/docs/specs/otel/metrics/data-model/) — Histogram, exponential histogram, and temporality definitions behind OTLP latency metrics.
- [Metrics (OpenTelemetry concepts)](https://opentelemetry.io/docs/concepts/signals/metrics/) — Instruments, aggregation, and views at a conceptual level.
- [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/) — Standard names for request duration and other performance signals.
- [Computing accurate percentiles with DDSketch (Datadog)](https://www.datadoghq.com/blog/engineering/computing-accurate-percentiles-with-ddsketch/) — Mergeable quantile sketches with relative-error guarantees.
- [t-digest (Ted Dunning)](https://github.com/tdunning/t-digest) — Mergeable sketch for accurate tail quantiles over streaming data.

**Latency numbers and napkin math**
- [Latency Numbers Every Programmer Should Know](https://gist.github.com/jboner/2841832) — Orders of magnitude for cache, memory, disk, and network operations.
- [Numbers Every Programmer Should Know By Year (Colin Scott)](https://colin-scott.github.io/personal_website/research/interactive_latency.html) — Interactive version showing how each latency number moved over time.
- [napkin-math (Simon Eskildsen)](https://github.com/sirupsen/napkin-math) — Techniques and base rates for estimating system performance before building.
- [Napkin Problem series (Simon Eskildsen)](https://sirupsen.com/napkin) — Worked back-of-envelope performance estimates.

**Video**
- [How NOT to Measure Latency](https://www.youtube.com/watch?v=lJ8ydIuPFeU) (Gil Tene, Strange Loop 2015, 43 min) — The canonical coordinated-omission talk: hiccups, percentiles, and why most tools under-report the tail.
- [Understanding Latency: Pitfalls, Lessons & Tools](https://www.youtube.com/watch?v=ZJG-tX7_dRg) (Gil Tene, Philly ETE 2014, 79 min) — Longer treatment with demonstrations of measurement pitfalls and tools.
- [Understanding Latency and Application Responsiveness](https://www.youtube.com/watch?v=YpBwt-rO07o) (Gil Tene, Joker 2016, 138 min) — Full-length deep dive on response-time behavior and measurement.
- [How NOT to Measure Latency (InfoQ, 2016 recording)](https://www.infoq.com/presentations/latency-response-time/) (Gil Tene, 54 min, with slides) and [InfoQ, 2013 recording](https://www.infoq.com/presentations/latency-pitfalls/) (Gil Tene, 55 min, with slides) — Slide-synchronized versions of the same material.
- [Achieving Rapid Response Times in Large Online Services](https://www.youtube.com/watch?v=1-3Ahy7Fxsc) (Jeff Dean, Velocity 2014, 28 min) — Keynote on tail-tolerant techniques in Google's serving stack.
- [Taming Latency Variability and Scaling Deep Learning](https://www.youtube.com/watch?v=S9twUcX1Zp0) (Jeff Dean, SF Bay ACM 2013, 74 min) — Latency-variability techniques, then large-scale deep-learning training.
- [Scalability Is Quantifiable: The Universal Scalability Law](https://www.youtube.com/watch?v=lZU6RK0oazM) (Neil Gunther, LISA17, 30 min) — Compact introduction to fitting measured throughput to the USL.
- [Applying The Universal Scalability Law to Distributed Systems](https://www.youtube.com/watch?v=cuieNj3NrZ8) (Neil Gunther, 2019, 70 min) — Longer talk applying the USL to distributed-system throughput data.

---

### 2. Performance test types

**Overview: choosing the right test type**
- [Load test types (Grafana k6)](https://grafana.com/docs/k6/latest/testing-guides/test-types/) — One-page map from smoke, average-load, stress, spike, breakpoint, and soak tests to goals and load shapes.
- [Types of load testing (Grafana)](https://grafana.com/load-testing/types-of-load-testing/) — Definitions of the common test types and when to use each.
- [Understanding the Types of Performance Testing (BlazeMeter)](https://www.blazemeter.com/blog/performance-testing-vs-load-testing-vs-stress-testing) — Side-by-side comparison of performance, load, and stress testing.
- [Chapter 2: Types of Performance Testing (Microsoft patterns & practices)](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924357%28v=pandp.10%29) — Defines each type with its benefits, risks, and challenges.
- [Software Performance Testing: Start Here (BlazeMeter)](https://www.blazemeter.com/resources/software-performance-testing) — Hub linking the main test types and the process around them.
- [Architecture Strategies for Performance Testing (Azure Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/performance-test) — Planning, running, and acting on performance tests for a cloud workload.
- [Performance testing and antipatterns (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/) — Catalog of recurring performance antipatterns that tests should be designed to expose.
- Quick definitions (Wikipedia): [Software performance testing](https://en.wikipedia.org/wiki/Software_performance_testing), [Performance engineering](https://en.wikipedia.org/wiki/Performance_engineering), [Benchmark (computing)](https://en.wikipedia.org/wiki/Benchmark_%28computing%29) — Terminology and scope.

**Smoke / shakeout**
- [Smoke testing (Grafana k6)](https://grafana.com/docs/k6/latest/testing-guides/test-types/smoke-testing/) — Minimal-load run that proves the script and environment work before a large test.
- [Smoke testing (software) (Wikipedia)](https://en.wikipedia.org/wiki/Smoke_testing_%28software%29) — General definition and origin of the term.

**Load (average-load)**
- [Average-load testing (Grafana k6)](https://grafana.com/docs/k6/latest/testing-guides/test-types/load-testing/) — Ramp, hold at expected load, and ramp down to confirm the system meets its targets.
- [Chapter 17: Load-Testing Web Applications (Microsoft patterns & practices)](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924372%28v=pandp.10%29) — Identify critical scenarios, build the workload profile, and find maximum operating capacity and bottlenecks.
- [Load testing (Wikipedia)](https://en.wikipedia.org/wiki/Load_testing) — Definition and common objectives.

**Stress**
- [Stress testing (Grafana k6)](https://grafana.com/docs/k6/latest/testing-guides/test-types/stress-testing/) — Push beyond normal load to see how the system degrades and whether it recovers.
- [Chapter 18: Stress Testing Web Applications (Microsoft patterns & practices)](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924374%28v=pandp.10%29) — Stress testing for robustness and availability under heavy load, high concurrency, or constrained resources.
- [JMeter Stress Testing with BlazeMeter: A Tutorial](https://www.blazemeter.com/blog/jmeter-stress-testing) — Hands-on stress test built with JMeter.
- [Testing for Reliability (Google SRE book, ch. 17)](https://sre.google/sre-book/testing-reliability/) — Where load and stress tests sit among unit, integration, and production tests.
- [Stress testing (software) (Wikipedia)](https://en.wikipedia.org/wiki/Stress_testing_%28software%29) — Definition and scope.

**Spike**
- [Spike testing (Grafana k6)](https://grafana.com/docs/k6/latest/testing-guides/test-types/spike-testing/) — Sudden surge profile for checking autoscaling lag, queue buildup, and recovery.
- [A Guide to Soak Testing and Spike Testing (BlazeMeter)](https://www.blazemeter.com/blog/soak-testing-and-spike-testing) — Setup guidance for both profiles.
- [Stress Testing, Soak Testing and Spike Testing Best Practices (BlazeMeter)](https://www.blazemeter.com/blog/stress-testing-vs-soak-testing-vs-spike-testing) — Contrasts the three profiles with practical tips.

**Soak / endurance**
- [Soak testing (Grafana k6)](https://grafana.com/docs/k6/latest/testing-guides/test-types/soak-testing/) — Long moderate-load run for leaks, resource creep, and degradation over time.
- [4 Endurance Testing Tips You Need to Know (BlazeMeter)](https://www.blazemeter.com/blog/endurance-testing) — Practical checklist for long-running tests.
- [Soak testing (Wikipedia)](https://en.wikipedia.org/wiki/Soak_testing) — Definition and typical findings.

**Breakpoint / capacity**
- [Breakpoint testing (Grafana k6)](https://grafana.com/docs/k6/latest/testing-guides/test-types/breakpoint-testing/) — Ramp until the system breaks to find maximum capacity and the failure mode.
- [Architecture strategies for capacity planning (Azure Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/capacity-planning) — Turning measured limits into a capacity plan.
- [Capacity planning (Wikipedia)](https://en.wikipedia.org/wiki/Capacity_planning) — Definition and methods.

**Scalability**
- [How I Benefited From Scalability Testing (BlazeMeter)](https://www.blazemeter.com/blog/scalability-testing) — Measuring behavior as load or resources scale.
- [Scalability testing (Wikipedia)](https://en.wikipedia.org/wiki/Scalability_testing) — Definition and goals.
- To model scaling curves quantitatively, see the [scalability laws in section 1](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws) (Amdahl, Gustafson, Universal Scalability Law).

**Volume**
- [Volume testing (Wikipedia)](https://en.wikipedia.org/wiki/Volume_testing) — Testing with large data volumes rather than large user counts.

**Video**
- [Getting started with API Load Testing (Stress, Spike, Load, Soak)](https://www.youtube.com/watch?v=r-Jte8Y8zag) (Nick Chapsas, 2021, 14 min) — Quick demonstration of the four common load shapes against an API.

---

### 3. Methodology: SLOs, workload models, baselines, and where to test

**SLIs, SLOs, and error budgets**
- [Service Level Objectives (Google SRE book, ch. 4)](https://sre.google/sre-book/service-level-objectives/) — SLI, SLO, and SLA definitions, choosing indicators, and why percentiles beat averages.
- [Implementing SLOs (SRE workbook, ch. 2)](https://sre.google/workbook/implementing-slos/) — Step-by-step SLI specification, SLO targets, and error-budget use.
- [Alerting on SLOs (SRE workbook, ch. 5)](https://sre.google/workbook/alerting-on-slos/) — Burn-rate alerting that turns SLOs into pages and tickets.
- [Embracing Risk (SRE book, ch. 3)](https://sre.google/sre-book/embracing-risk/) — Why 100% is the wrong target and how error budgets trade reliability against velocity.
- [Example SLO Document (SRE workbook, appendix A)](https://sre.google/workbook/slo-document/) — Template for recording SLIs, SLOs, and rationale.
- [Example Error Budget Policy (SRE workbook, appendix B)](https://sre.google/workbook/error-budget-policy/) — Template for what happens when the budget runs out.
- [Architecture strategies for defining performance targets (Azure Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/performance-targets) — Turning business goals into measurable performance targets.
- [Service-level objective (Wikipedia)](https://en.wikipedia.org/wiki/Service-level_objective) — Terminology and relationship to SLIs and SLAs.
- SLO tooling: [OpenSLO](https://openslo.com/) ([spec repository](https://github.com/OpenSLO/OpenSLO)), [Sloth](https://sloth.dev/), [Pyrra](https://pyrra.dev/), [Grafana SLO](https://grafana.com/docs/grafana-cloud/observe-and-act/alert-and-measure-reliability/slo/) — Declarative SLO definitions and generated Prometheus rules or dashboards.

**Workload modeling: open versus closed, think time, arrival rate**
- [Open and closed models (Grafana k6)](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/) — Virtual-user-driven (closed) versus arrival-rate-driven (open) load, and when each misleads.
- [Open Versus Closed: A Cautionary Tale (NSDI '06)](https://www.usenix.org/conference/nsdi-06/open-versus-closed-cautionary-tale) ([PDF](https://www.usenix.org/legacy/event/nsdi06/tech/full_papers/schroeder/schroeder.pdf)) — The paper showing that open and closed workload generators give different results and how to choose.
- [Open and closed workload models (Gatling)](https://docs.gatling.io/testing-concepts/workload-models/) — Injection guidance for each model.
- [Load testing concepts (Gatling)](https://docs.gatling.io/testing-concepts/) — Primer on the vocabulary behind workload models.
- [Metrics and analysis: mean and standard deviation (Gatling)](https://docs.gatling.io/testing-concepts/mean-and-sd/) — Why mean and standard deviation mislead for response times.
- [Write realistic advanced Gatling tests](https://docs.gatling.io/guides/optimize-scripts/writing-realistic-tests/) — Making scripted traffic resemble real user behavior.
- [sleep( t ) (Grafana k6)](https://grafana.com/docs/k6/latest/javascript-api/k6/sleep/) — The think-time primitive for closed-model scripts.
- [Chapter 12: Modeling Application Usage](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924367%28v=pandp.10%29) and [Chapter 13: Determining Individual User Data and Variances](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924368%28v=pandp.10%29) (Microsoft patterns & practices) — Concurrent users versus sessions, think-time distributions, and building realistic workload models.

**Test planning and reporting: the Microsoft performance-testing guide**
- [Performance Testing Guidance for Web Applications (guide root)](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924375%28v=pandp.10%29) — Free 2007 guide covering the full cycle from objectives to reporting; the process holds up.
- Introduction and forewords: [Introduction](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924376%28v=pandp.10%29) · [Foreword by Alberto Savoia](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924355%28v=pandp.10%29) · [Foreword by Rico Mariani](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924373%28v=pandp.10%29) — Framing and scope.
- Foundations: [Ch. 1 Fundamentals](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924356%28v=pandp.10%29) · [Ch. 2 Types of Performance Testing](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924357%28v=pandp.10%29) · [Ch. 3 Risks Addressed](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924358%28v=pandp.10%29) · [Ch. 4 Core Activities](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924359%28v=pandp.10%29) — What performance testing is, why it pays, and the seven core activities.
- Process: [Ch. 5 Iteration-Based Process](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924360%28v=pandp.10%29) · [Ch. 6 Agile Test Cycle](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924361%28v=pandp.10%29) · [Ch. 7 Regulated (CMMI) Environment](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924362%28v=pandp.10%29) · [Ch. 8 Evaluating Systems](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924363%28v=pandp.10%29) — Fitting performance work into iterative, agile, and regulated projects.
- Objectives and criteria: [Ch. 9 Objectives](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924364%28v=pandp.10%29) · [Ch. 10 End-User Response Time Goals](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924365%28v=pandp.10%29) · [Ch. 11 Acceptance Criteria](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924366%28v=pandp.10%29) — Turning stakeholder needs into verifiable targets.
- Execution and analysis: [Ch. 14 Test Execution](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924369%28v=pandp.10%29) · [Ch. 15 Key Mathematic Principles](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924370%28v=pandp.10%29) · [Ch. 16 Reporting Fundamentals](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/bb924371%28v=pandp.10%29) — Running tests, the statistics testers misapply, and reports for technical and stakeholder audiences.

**Baselines, performance targets, and regression gating**
- [Automated performance testing (Grafana k6)](https://grafana.com/docs/k6/latest/testing-guides/automated-performance-testing/) — How often to run which tests in CI, with thresholds as pass/fail gates.
- [Performance Efficiency design principles (Azure Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/principles) — Principles behind setting targets, sizing for capacity, and sustaining performance over time.
- [Architecture strategies for continuous performance optimization (Azure Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/continuous-performance-optimize) — Keeping performance work an ongoing practice rather than a launch event.
- [Architecture strategies for monitoring workload performance (Azure Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/monitoring) — What to collect so baselines and regressions are visible.
- [Architecture strategies for prioritizing the performance of critical flows (Azure Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/prioritize-critical-flows) — Spending performance effort where user value concentrates.
- [Architecture strategies for optimizing code and infrastructure (Azure Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/optimize-code-infrastructure) — Where optimization effort belongs in the stack.
- [Design review checklist for Performance Efficiency (Azure Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) — Review checklist for a design against the pillar.
- [Performance efficiency pillar (AWS Well-Architected)](https://docs.aws.amazon.com/wellarchitected/latest/framework/performance-efficiency.html) — AWS's design principles and questions for performance.
- [Performance optimization pillar (Google Cloud Well-Architected Framework)](https://docs.cloud.google.com/architecture/framework/performance-optimization) — Google Cloud's guidance on performance design and operations.

**Bottleneck isolation and reading results**
- [Effective Troubleshooting (Google SRE book, ch. 12)](https://sre.google/sre-book/effective-troubleshooting/) — Hypothesis-driven method for narrowing a problem to its cause.
- [Performance Under Load (Netflix TechBlog)](https://netflixtechblog.com/performance-under-load-3e6fa9a60581) — Adaptive concurrency limits, borrowed from TCP congestion control, to keep latency stable under overload.
- [Coz: Finding Code that Counts with Causal Profiling (arXiv)](https://arxiv.org/abs/1608.03676) — Predicts which optimization will actually speed up the program by virtual speedups ([Coz repository](https://github.com/plasma-umass/coz)).
- [Roofline: An Insightful Visual Performance Model for Multicore Architectures (Berkeley, PDF)](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/Archive/EECS-2008-134.pdf) — Bound-and-bottleneck model separating compute-bound from memory-bound code ([Roofline model on Wikipedia](https://en.wikipedia.org/wiki/Roofline_model)).
- For resource-by-resource checklists (USE, RED, flame graphs), see [section 4](#4-analysis-methods-use-red-golden-signals-and-flame-graphs).

**Staging versus production: canary, shadow traffic, and load testing in production**
- [Canarying Releases (SRE workbook, ch. 16)](https://sre.google/workbook/canarying-releases/) — Statistical comparison of canary and control on SLIs before rollout.
- [Testing in Production, the safe way (Cindy Sridharan)](https://copyconstruct.medium.com/testing-in-production-the-safe-way-18ca102d0ef1) — Taxonomy of deploy, release, and post-release testing techniques and their guardrails.
- [Performance Testing At Scale for BFCM and Beyond (Shopify)](https://shopify.engineering/scale-performance-testing) — Load testing at production scale ahead of Black Friday and Cyber Monday.
- [Kraken: Leveraging Live Traffic Tests to Identify and Resolve Resource Utilization Bottlenecks in Large Scale Web Services (OSDI '16)](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/veeraraghavan) — Facebook's method of shifting live traffic to find capacity limits.
- [Testing in Production (Honeycomb)](https://www.honeycomb.io/blog/testing-in-production) — Pragmatic discussion of which checks belong in production, with canaries and feature flags as the tools.
- [Canary Release (Martin Fowler)](https://martinfowler.com/bliki/CanaryRelease.html) — Short definition of the pattern.
- [Automated Canary Analysis at Netflix with Kayenta](https://netflixtechblog.com/automated-canary-analysis-at-netflix-with-kayenta-3260bc7acc69) — Metric-based automated canary judgment, now documented in [Spinnaker's canary guide](https://spinnaker.io/docs/guides/user/canary/).
- [Mirroring (Istio)](https://istio.io/latest/docs/tasks/traffic-management/mirroring/) — Shadow live traffic to a new version without affecting users.
- [GoReplay](https://goreplay.org/) ([repository](https://github.com/probelabs/goreplay)) — Capture and replay real HTTP traffic against staging.
- [Scientist (GitHub)](https://github.com/github/scientist) — Run old and new code paths side by side in production and compare results.
- [Diffy (Twitter archive)](https://github.com/twitter-archive/diffy) — Compares responses from candidate and primary instances to find behavioral differences.
- [Testing Microservices, the sane way (Cindy Sridharan)](https://copyconstruct.medium.com/testing-microservices-the-sane-way-9bb31d158c16) — Testing strategy for distributed systems, including pre-production and production techniques.
- [Feature Toggles (Martin Fowler)](https://martinfowler.com/articles/feature-toggles.html) and [Blue Green Deployment (Martin Fowler)](https://martinfowler.com/bliki/BlueGreenDeployment.html) — Release mechanics that make production experiments reversible.

**Video**
- [I Test In Production](https://www.youtube.com/watch?v=b2oota_FhGY) (Charity Majors, EuRuKo 2019, 32 min) — Why production is the only environment that matches production, and how to do it safely.
- [Testing in Production: Yes You Can (And You Should)](https://www.youtube.com/watch?v=9rlEatI-6Ks) (Charity Majors, CloudNein 2020, 24 min) — Shorter version with the practical safeguards.

---

### 4. Analysis methods: USE, RED, golden signals, and flame graphs

**USE method: utilization, saturation, and errors per resource**
- [The USE Method (Brendan Gregg)](https://www.brendangregg.com/usemethod.html) — The original page: for every resource, check utilization, saturation, and errors, and walk the list to rule resources out quickly.
- [USE Method: Linux Performance Checklist](https://www.brendangregg.com/USEmethod/use-linux.html) — Per-resource Linux commands and counters for CPU, memory, storage, network, and controllers.
- [USE Method: Rosetta Stone of Performance Checklists](https://www.brendangregg.com/USEmethod/use-rosetta.html) — The same checklist for Linux, Solaris, FreeBSD, and macOS side by side, so commands translate across systems.
- [USE Method: Mac OS X Performance Checklist](https://www.brendangregg.com/USEmethod/use-macosx.html) — The macOS version of the resource checklist.
- [Thinking Methodically about Performance (ACM Queue)](https://queue.acm.org/detail.cfm?id=2413037) _(verify)_ — Gregg's article presenting the USE method against the weaker approaches it replaces.
- [PSI - Pressure Stall Information (Linux kernel docs)](https://docs.kernel.org/accounting/psi.html) — Kernel-reported saturation: the share of time tasks stall waiting for CPU, memory, or I/O.
- [CPU Utilization is Wrong (Brendan Gregg)](https://www.brendangregg.com/blog/2017-05-09/cpu-utilization-is-wrong.html) — Why a busy-looking CPU is often stalled on memory, and why instructions per cycle belongs next to utilization.
- [Linux Load Averages: Solving the Mystery (Brendan Gregg)](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html) — Why Linux counts uninterruptible (disk) waits in the load average, and how to read it as demand.
- [Working Set Size Estimation (Brendan Gregg)](https://www.brendangregg.com/wss.html) — Measuring how much memory an application actually touches, the figure memory utilization should be judged against.

**RED method and the four golden signals: the per-service view**
- [The RED Method: How to Instrument Your Services (Grafana)](https://grafana.com/blog/the-red-method-how-to-instrument-your-services/) — Rate, errors, and duration per service, from the method's author, and how it complements USE.
- [Monitoring Distributed Systems (Google SRE book, ch. 6)](https://sre.google/sre-book/monitoring-distributed-systems/) — The four golden signals (latency, traffic, errors, saturation) and symptom-based alerting.
- [Monitoring (SRE workbook, ch. 4)](https://sre.google/workbook/monitoring/) — Desirable features of a monitoring strategy, sources of monitoring data, and giving metrics a purpose.
- [Semantic conventions for HTTP metrics (OpenTelemetry)](https://opentelemetry.io/docs/specs/semconv/http/http-metrics/) — Standard request-duration and active-request metrics that deliver RED data without custom naming.
- Percentile math behind these dashboards (histograms, sketches, aggregation) is under [percentile tooling in section 1](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws).

**Methodology catalogs and checklists**
- [Performance Analysis Methodology (Brendan Gregg)](https://www.brendangregg.com/methodology.html) — Catalog of methods and anti-methods (Streetlight, Random Change, Blame-Someone-Else) plus workload characterization, drill-down, and latency analysis.
- [Linux Performance Analysis in 60,000 Milliseconds (Netflix TechBlog)](https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55) — Ten commands to run in the first minute of any Linux investigation, with how to read each.
- [Linux Performance Analysis in 60s (Gregg, video and PDF)](https://www.brendangregg.com/blog/2015-12-03/linux-perf-60s-video.html) ([PDF](https://www.brendangregg.com/Articles/Netflix_Linux_Perf_Analysis_60s.pdf)) — One-minute screencast of the checklist, plus the article as a PDF.
- [The TSA Method (Brendan Gregg)](https://www.brendangregg.com/tsamethod.html) — Thread State Analysis: account for where each thread's time goes (on-CPU, runnable, blocked, sleeping) before choosing a tool.
- [Off-CPU Analysis (Brendan Gregg)](https://www.brendangregg.com/offcpuanalysis.html) — Measure time threads spend blocked and attribute it to the stack that blocked them.
- [Active Benchmarking (Brendan Gregg)](https://www.brendangregg.com/activebenchmarking.html) — Observe the system while the benchmark runs so the result explains itself instead of misleading.
- [Evaluating the Evaluation: A Benchmarking Checklist (Brendan Gregg)](https://www.brendangregg.com/blog/2018-06-30/benchmarking-checklist.html) — Questions to ask about any benchmark number before trusting it.
- [Linux Crisis Tools (Brendan Gregg)](https://www.brendangregg.com/blog/2024-03-24/linux-crisis-tools.html) — The packages worth installing on production hosts before an incident, because they cannot be installed once the host is in trouble.
- [Linux Performance (Brendan Gregg)](https://www.brendangregg.com/linuxperf.html) — Hub of the Linux performance tool maps, slides, and talks; the tool diagrams are [observability tools](https://www.brendangregg.com/Perf/linux_observability_tools.png), [benchmarking tools](https://www.brendangregg.com/Perf/linux_benchmarking_tools.png), and [the full tool map](https://www.brendangregg.com/Perf/linux_perf_tools_full.png).
- Slide decks: [Performance Checklists for SREs (SREcon 2016)](https://www.brendangregg.com/Slides/SREcon_2016_perf_checklists.pdf) · [Linux Systems Performance (LISA 2019)](https://www.brendangregg.com/Slides/LISA2019_Linux_Systems_Performance.pdf) · [Linux Performance Tools (Velocity 2015)](https://www.brendangregg.com/Slides/Velocity2015_LinuxPerfTools.pdf) — Checklists and tool tours by layer, written for operators.
- [Fast by Friday: Making Performance Analysis Fast and Easy (SRE NEXT 2025 slides)](https://www.brendangregg.com/Slides/SREnext2025_FastByFriday.pdf) — Poses the vision that any performance issue reported on Monday should be solved by Friday, and asks what it would take.
- Talk pages: [Performance Analysis Methodology (LISA 2012)](https://www.usenix.org/conference/lisa12/performance-analysis-methodology) · [Performance Checklists for SREs (SREcon16)](https://www.usenix.org/conference/srecon16/program/presentation/gregg) — Abstracts and recordings.
- **[AI]** [Performance Prompts (SREcon26 EMEA slides)](https://www.brendangregg.com/Slides/SREcon2026EU_PerformancePrompts.pdf) — Gregg's October 2026 deck on prompting AI agents for CPU analysis, with example prompts and the warning that agents sound smart but need grading.
- **[AI]** [Performance Tools and Prompts (Linux Plumbers 2026 slides)](https://www.brendangregg.com/Slides/LPC2026_PerformanceToolsAndPrompts.pdf) — Prompts, skills, agents, and MCP-connected profilers, and how to make performance tools usable by AI.

**Flame graphs**
- [Flame Graphs (Brendan Gregg)](https://www.brendangregg.com/flamegraphs.html) — The official page: how to read a flame graph, the CPU, off-CPU, memory, and differential variants, and generators for many languages.
- [FlameGraph (GitHub)](https://github.com/brendangregg/FlameGraph) — The original `flamegraph.pl` and stack-collapse scripts that most other tools emit or consume.
- [The Flame Graph (ACM Queue)](https://queue.acm.org/detail.cfm?id=2927301) _(verify)_ — Gregg's article on the visualization, its construction, and its interpretation.
- Variants: [CPU flame graphs](https://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html) · [Off-CPU flame graphs](https://www.brendangregg.com/FlameGraphs/offcpuflamegraphs.html) · [Memory leak (and growth) flame graphs](https://www.brendangregg.com/FlameGraphs/memoryflamegraphs.html) · [Hot/Cold flame graphs](https://www.brendangregg.com/FlameGraphs/hotcoldflamegraphs.html) — Where on-CPU time, blocked time, and allocation growth go; the hot/cold page is candid that its experimental combined view has proved hard to use.
- [Differential Flame Graphs (Brendan Gregg)](https://www.brendangregg.com/blog/2014-11-09/differential-flame-graphs.html) — Compare two profiles (before and after a change) and color the regression or improvement.
- [Flame Graphs vs Tree Maps vs Sunburst (Brendan Gregg)](https://www.brendangregg.com/blog/2017-02-06/flamegraphs-vs-treemaps-vs-sunburst.html) — Why the flame graph layout beats the alternatives for reading hierarchical profiles.
- [The Return of the Frame Pointers (Brendan Gregg)](https://www.brendangregg.com/blog/2024-03-17/the-return-of-the-frame-pointers.html) — Why missing frame pointers produce broken stacks in profiles, and why distributions are turning them back on.
- [Sampling v. tracing (Dan Luu)](https://danluu.com/perf-tracing/) — What sampling profilers cannot debug (for example fan-out RPC latency) and why tracing is needed alongside them.
- [Flame graph (Wikipedia)](https://en.wikipedia.org/wiki/Flame_graph) — Definition and history.
- [Flame graph panel (Grafana documentation)](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/flame-graph/) — Viewing profiles as flame graphs inside Grafana.
- Talk pages: [Visualizing Performance with Flame Graphs (USENIX ATC '17)](https://www.usenix.org/conference/atc17/program/presentation/gregg-flame) · [Blazing Performance with Flame Graphs (LISA13)](https://www.usenix.org/conference/lisa13/technical-sessions/plenary/gregg) — Abstracts and recordings.
- For viewers and continuous profilers that consume these stacks, see [section 6](#6-system-profilers-perf-ebpf-continuous-profiling-viewers-and-gpu-flame-graphs).

**Heat maps, frequency trails, and FlameScope**
- [Heat Maps (Brendan Gregg)](https://www.brendangregg.com/heatmaps.html) — Latency heat maps show the whole distribution over time, exposing modes and outliers that a percentile line hides.
- [Visualizing System Latency (ACM Queue)](https://queue.acm.org/detail.cfm?id=1809426) _(verify)_ — Gregg's article on latency heat maps for analysis.
- [Frequency Trails (Brendan Gregg)](https://www.brendangregg.com/frequencytrails.html) — Overview of the technique for plotting a latency distribution to see modes, outliers, and what the mean really means.
- Frequency trails in depth: [Introduction](https://www.brendangregg.com/FrequencyTrails/intro.html) · [Outliers](https://www.brendangregg.com/FrequencyTrails/outliers.html) · [Modes and Modality](https://www.brendangregg.com/FrequencyTrails/modes.html) · [What the Mean Really Means](https://www.brendangregg.com/FrequencyTrails/mean.html) — Why one number cannot describe a multimodal distribution.
- [FlameScope (Brendan Gregg)](https://www.brendangregg.com/flamescope.html) — Subsecond-offset heat map of a profile for picking a time range, then a flame graph for just that range, to find intermittent stalls.
- [FlameScope (GitHub)](https://github.com/Netflix/flamescope) — The open-source tool from Netflix.
- [Netflix FlameScope (Netflix TechBlog)](https://netflixtechblog.com/netflix-flamescope-a57ca19d47bb) — Announcement post explaining the tool and the subsecond patterns it reveals.

**Video**
- [Performance Analysis: The USE Method](https://www.youtube.com/watch?v=K9w2cipqfvc) (Brendan Gregg, FISL 2012, 56 min) — The method introduced as a complete health check for finding common bottlenecks and errors.
- [LISA '12 - Performance Analysis Methodology](https://www.youtube.com/watch?v=abLan0aXJkw) (Brendan Gregg, LISA 2012, 87 min) — Full tour of the methodology catalog, from anti-methods to USE and drill-down.
- [Stop the Guessing: Performance Methodologies for Production Systems](https://www.youtube.com/watch?v=_EOvKUAwf8E) (Brendan Gregg, Velocity 2013, 46 min) — Shorter methodology talk aimed at production troubleshooting.
- [System Performance Analysis Methodologies](https://www.youtube.com/watch?v=ay41Uq1DrvM) (Brendan Gregg, EuroBSDcon 2017, 61 min) — Keynote revisiting the methods with newer tooling.
- [Performance Checklists for SREs](https://www.youtube.com/watch?v=zxCWXNigDpA) (Brendan Gregg, SREcon16, 61 min) — Checklists for the first minutes of an investigation.
- [Linux Performance Analysis in 60 seconds](https://www.youtube.com/watch?v=ZdVpKx6Wmc8) (Brendan Gregg, 2015, 1 min) — The ten-command checklist in one short screencast.
- [Linux Performance Tools, part 1 of 2](https://www.youtube.com/watch?v=FJW8nGV4jxY) (Brendan Gregg, Velocity 2015, 54 min) and [part 2 of 2](https://www.youtube.com/watch?v=zrr2nUln9Kk) (45 min) — Methodologies, then a tour of observability, benchmarking, tuning, and static-tuning tools.
- [Cloud Performance Root Cause Analysis at Netflix](https://www.youtube.com/watch?v=LLZmTuTSEB8) (Brendan Gregg, YOW! 2018, 60 min) — Methodology applied to a large cloud fleet.
- [Visualizing Performance: The Developers' Guide to Flame Graphs](https://www.youtube.com/watch?v=VMpTU15rIZY) (Brendan Gregg, YOW! 2022, 50 min) — Current best introduction to reading and generating flame graphs.
- [Visualizing Performance with Flame Graphs](https://www.youtube.com/watch?v=D53T1Ejig1Q) (Brendan Gregg, USENIX ATC 2017, 62 min) — Long-form talk covering CPU, off-CPU, and differential variants.
- [Blazing Performance with Flame Graphs](https://www.youtube.com/watch?v=nZfNehCzGdw) (Brendan Gregg, LISA13, 92 min) — The original extended flame-graph talk.
- [Beginners Guide: All About Flame Graphs Visualization](https://www.youtube.com/watch?v=VEvK0JkPlOY) (Grafana, 2024, 6 min) — Short walkthrough of reading a flame graph.
- [The RED Method: How To Instrument Your Services](https://www.youtube.com/watch?v=TJLpYXbnfQ4) (Tom Wilkie, CNCF 2017, 35 min) — The method's author on golden signals, RED, USE, and dye testing.
- [The RED Method: How To Instrument Your Services](https://www.youtube.com/watch?v=9dRSYjBPaZM) (Tom Wilkie, InfluxDays 2018, 27 min) and [Grafana's recording](https://www.youtube.com/watch?v=zk77VS98Em8) (2018, 20 min) — Shorter versions of the same talk.
- **[AI]** [Performance Prompts](https://www.youtube.com/watch?v=LWxB7kdc89k) (Brendan Gregg, SREcon26 EMEA, 46 min) — Talk version of the deck on using prompts and agents for performance analysis.
- **[AI]** [Performance Tools and Prompts](https://www.youtube.com/watch?v=RyO7vdjpfes) (Brendan Gregg, Linux Plumbers Conference 2026, 24 min) — Prompts, skills, and MCP-connected tools for performance work.

---

### 5. Load-testing tools

**Choosing a tool**
- [Choosing Your Open Source Load Testing Tools (BlazeMeter)](https://www.blazemeter.com/blog/open-source-load-testing-tools) — Overview of k6, JMeter, Gatling, Locust, Artillery, and lighter command-line tools, with guidance on matching a tool to team skills and CI needs.
- [awesome-http-benchmark (GitHub)](https://github.com/denji/awesome-http-benchmark) — Curated list of HTTP benchmarking and load-generation tools across languages.
- [Active Benchmarking (Brendan Gregg)](https://www.brendangregg.com/activebenchmarking.html) — Whatever the tool, analyze it while it runs: a load generator that is itself saturated measures itself.
- Open versus closed workload models and coordinated omission decide which tools and modes are trustworthy; see [section 3](#3-methodology-slos-workload-models-baselines-and-where-to-test) and [section 1](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws) before comparing tools on speed alone.

**k6: start here**
- [Grafana k6 documentation](https://grafana.com/docs/k6/latest/) — Official docs root: a Go binary scripted in JavaScript, with scenarios, thresholds, and many output backends.
- [Get started](https://grafana.com/docs/k6/latest/get-started/) — First script, running it, and reading the end-of-test summary.
- [Install k6](https://grafana.com/docs/k6/latest/set-up/install-k6/) — Packages, Docker image, and standalone binaries.
- [API load testing](https://grafana.com/docs/k6/latest/testing-guides/api-load-testing/) — Guide to modeling an API workload with k6.
- [Load testing websites](https://grafana.com/docs/k6/latest/testing-guides/load-testing-websites/) — Guide for browser-facing sites, combining protocol-level and browser tests.
- [k6 repository](https://github.com/grafana/k6) — Source, issues, and releases; [release notes](https://grafana.com/docs/k6/latest/release-notes/) list changes per version (see the currency flags for the v2 removals).
- [k6 posts (Grafana blog tag)](https://grafana.com/tags/k6/) — Announcements and how-to posts.
- **[AI]** [mcp-k6 (GitHub)](https://github.com/grafana/mcp-k6) — Experimental MCP server for k6 that exposes script validation, test execution, documentation browsing, and guided script generation to AI assistants.

**k6: scenarios, executors, thresholds, and metrics**
- [Scenarios](https://grafana.com/docs/k6/latest/using-k6/scenarios/) — Several workloads in one test, each with its own executor, start time, and options.
- [Open and closed models](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/) — Why VU-driven loops hide queueing and arrival-rate executors do not.
- [Executors](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/) — Overview of the available load shapes.
- Arrival-rate (open model) executors: [Constant arrival rate](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/) · [Ramping arrival rate](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/ramping-arrival-rate/) — Fixed or stepped iteration rates regardless of response time; the right choice for SLO tests and for finding the knee.
- VU-driven (closed model) executors: [Ramping VUs](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/ramping-vus/) · [Constant VUs](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-vus/) · [Per VU iterations](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/per-vu-iterations/) — Fixed concurrency or iteration counts.
- [Thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/) — Pass/fail criteria on any metric, including percentiles, that fail the run and serve as CI gates.
- [Metrics](https://grafana.com/docs/k6/latest/using-k6/metrics/) and [Built-in metrics](https://grafana.com/docs/k6/latest/using-k6/metrics/reference/) — Counters, gauges, rates, and trends, including request duration breakdowns, plus custom metrics.
- [Checks](https://grafana.com/docs/k6/latest/using-k6/checks/) — Assertions that are counted and reported without aborting the run.
- [HTTP requests](https://grafana.com/docs/k6/latest/using-k6/http-requests/) · [Test lifecycle](https://grafana.com/docs/k6/latest/using-k6/test-lifecycle/) — Making requests, and what runs in init, setup, VU, and teardown stages.
- [Options](https://grafana.com/docs/k6/latest/using-k6/k6-options/) and [Options reference](https://grafana.com/docs/k6/latest/using-k6/k6-options/reference/) — Every option and where it can be set.
- [Tags and groups](https://grafana.com/docs/k6/latest/using-k6/tags-and-groups/) · [Environment variables](https://grafana.com/docs/k6/latest/using-k6/environment-variables/) · [Modules](https://grafana.com/docs/k6/latest/using-k6/modules/) — Slicing results per request or business step, parameterizing runs, and structuring scripts.
- JavaScript API: [Overview](https://grafana.com/docs/k6/latest/javascript-api/) · [k6/http](https://grafana.com/docs/k6/latest/javascript-api/k6-http/) · [k6/metrics](https://grafana.com/docs/k6/latest/javascript-api/k6-metrics/) · [k6/execution](https://grafana.com/docs/k6/latest/javascript-api/k6-execution/) · [k6/net/grpc](https://grafana.com/docs/k6/latest/javascript-api/k6-net-grpc/) · [sleep(t)](https://grafana.com/docs/k6/latest/javascript-api/k6/sleep/) — The modules most scripts import.

**k6: results output, scale, and ecosystem**
- [Results output](https://grafana.com/docs/k6/latest/results-output/) — Index of summary, file, and streaming outputs.
- [End of test](https://grafana.com/docs/k6/latest/results-output/end-of-test/) and [Custom summary](https://grafana.com/docs/k6/latest/results-output/end-of-test/custom-summary/) — The built-in summary and replacing it with `handleSummary`.
- Real-time outputs: [Overview](https://grafana.com/docs/k6/latest/results-output/real-time/) · [Prometheus remote write](https://grafana.com/docs/k6/latest/results-output/real-time/prometheus-remote-write/) · [OpenTelemetry](https://grafana.com/docs/k6/latest/results-output/real-time/opentelemetry/) · [InfluxDB](https://grafana.com/docs/k6/latest/results-output/real-time/influxdb/) — Stream metrics into the dashboards that already show server-side signals.
- [Web dashboard](https://grafana.com/docs/k6/latest/results-output/web-dashboard/) — Live dashboard and exportable HTML report from the k6 binary alone.
- [Running large tests](https://grafana.com/docs/k6/latest/testing-guides/running-large-tests/) — Sizing load generators, memory-saving options, and when to distribute.
- [Fine-tune OS](https://grafana.com/docs/k6/latest/set-up/fine-tune-os/) — File descriptors, ephemeral ports, and TCP settings on the load generator.
- [Set up distributed k6](https://grafana.com/docs/k6/latest/set-up/set-up-distributed-k6/) — Splitting one test across Kubernetes pods.
- [k6-operator (GitHub)](https://github.com/grafana/k6-operator) — Kubernetes operator that runs a k6 test as a custom resource across runner pods.
- [Using k6 browser](https://grafana.com/docs/k6/latest/using-k6-browser/) — Browser-level scenarios with page and Web Vitals metrics next to protocol load.
- [Extensions](https://grafana.com/docs/k6/latest/extensions/) and [xk6 (GitHub)](https://github.com/grafana/xk6) — Building custom k6 binaries with extra protocols and outputs.
- [k6 Studio](https://grafana.com/docs/k6-studio/) — Open-source desktop app that records a browser session and generates a k6 script.
- [har-to-k6 (GitHub)](https://github.com/grafana/har-to-k6) — Convert HAR captures into k6 scripts.
- [k6-jslib-testing (GitHub)](https://github.com/grafana/k6-jslib-testing) — Playwright-compatible assertion functions for k6 scripts.
- [k6-learn (GitHub, archived)](https://github.com/grafana-cold-storage/k6-learn) — Archived training course material; the concepts still apply.
- [Grafana Cloud k6](https://grafana.com/docs/grafana-cloud/observe-and-act/testing/k6/) — Managed cloud execution and result analysis for k6 scripts.

**Locust**
- [What is Locust?](https://docs.locust.io/en/stable/what-is-locust.html) — Python load tests written as ordinary code, with a web UI and distributed mode.
- [Your first test](https://docs.locust.io/en/stable/quickstart.html) — Minimal locustfile and a first run.
- [Writing a locustfile](https://docs.locust.io/en/stable/writing-a-locustfile.html) — Users, tasks, wait times, and weights.
- [Configuration](https://docs.locust.io/en/stable/configuration.html) — Command-line, environment, and file options.
- [Distributed load generation](https://docs.locust.io/en/stable/running-distributed.html) — Manager and worker processes across cores or machines.
- [Increasing the request rate](https://docs.locust.io/en/stable/increasing-request-rate.html) — What to change when throughput is lower than expected, including generator CPU warnings.
- [Increase performance with a more efficient HTTP client](https://docs.locust.io/en/stable/increase-performance.html) — Switching to the faster HTTP user class when a single worker saturates.
- [API](https://docs.locust.io/en/stable/api.html) — Reference for users, `LoadTestShape` for custom load curves, and constant-throughput and constant-pacing wait helpers.
- [Running without the web UI](https://docs.locust.io/en/stable/running-without-web-ui.html) — Headless runs for CI, with run-time and user-count flags.
- [Testing other systems/protocols](https://docs.locust.io/en/stable/testing-other-systems.html) — Extending Locust beyond HTTP.
- [Event hooks](https://docs.locust.io/en/stable/extending-locust.html) — Custom events, arguments, and reporting hooks.
- [Using Locust as a library](https://docs.locust.io/en/stable/use-as-lib.html) — Embedding a test run in other Python code.
- [Running in Docker](https://docs.locust.io/en/stable/running-in-docker.html) · [Kubernetes Operator](https://docs.locust.io/en/stable/kubernetes-operator.html) — Containerized and cluster-managed distributed runs.
- [OpenTelemetry Integration](https://docs.locust.io/en/stable/telemetry.html) — Export traces, metrics, and logs from a Locust run to an OpenTelemetry backend to correlate load with server telemetry.
- [aiolocust / asyncio](https://docs.locust.io/en/stable/asyncio.html) — A 2026 asyncio-based reimagining of Locust, maintained as a separate project with fewer features.
- [Logging](https://docs.locust.io/en/stable/logging.html) · [Running tests in a debugger](https://docs.locust.io/en/stable/running-in-debugger.html) — Diagnosing locustfiles.
- [Hosted load testing](https://docs.locust.io/en/stable/hosted-load-testing.html) — Running Locust tests in Azure Load Testing.
- [Third party extensions](https://docs.locust.io/en/stable/extensions.html) · [Further reading / knowledgebase](https://docs.locust.io/en/stable/further-reading.html) · [FAQ](https://docs.locust.io/en/stable/faq.html) · [Changelog](https://docs.locust.io/en/stable/changelog.html) — Ecosystem, articles, and version history.
- [Installation](https://docs.locust.io/en/stable/installation.html) · [VS Code extension](https://docs.locust.io/en/stable/vscode-extension.html) — Setup and editor support.
- **[AI]** [AI-optimized documentation](https://docs.locust.io/en/stable/ai-docs.html) — Locust docs published in the `llms.txt` format so AI coding assistants can load them as context.
- [locust.io](https://locust.io/) · [locustio/locust (GitHub)](https://github.com/locustio/locust) · [locust-plugins (GitHub)](https://github.com/SvenskaSpel/locust-plugins) · [Locust Cloud](https://locust.cloud/) — Project site, source, community plugins (extra protocols, shapes, and listeners), and the hosted service.

**Apache JMeter: manual and best practices**
- [Apache JMeter user manual](https://jmeter.apache.org/usermanual/index.html) — Official manual covering the whole tool.
- [Getting Started](https://jmeter.apache.org/usermanual/get-started.html) — Installing, and why real load runs belong in non-GUI (CLI) mode.
- [Best Practices](https://jmeter.apache.org/usermanual/best-practices.html) — Keeping the generator from becoming the bottleneck: CLI runs, light listeners, and cheap assertions.
- [My boss wants me to load test our web site](https://jmeter.apache.org/usermanual/boss.html) — How to plan a first web load test: users, think time, and what to measure.
- [Elements of a Test Plan](https://jmeter.apache.org/usermanual/test_plan.html) — Thread groups, samplers, controllers, timers, assertions, and listeners.
- Building test plans: [Web](https://jmeter.apache.org/usermanual/build-web-test-plan.html) · [Advanced web](https://jmeter.apache.org/usermanual/build-adv-web-test-plan.html) · [Database](https://jmeter.apache.org/usermanual/build-db-test-plan.html) · [SOAP web service](https://jmeter.apache.org/usermanual/build-ws-test-plan.html) — Worked tutorials by protocol.
- Recording: [HTTP(S) Test Script Recorder step by step](https://jmeter.apache.org/usermanual/jmeter_proxy_step_by_step.html) · [Access log sampler step by step](https://jmeter.apache.org/usermanual/jmeter_accesslog_sampler_step_by_step.html) — Capturing a script from a browser or replaying an access log.
- Distributed runs: [Remote (distributed) testing](https://jmeter.apache.org/usermanual/remote-test.html) · [Distributed testing step by step](https://jmeter.apache.org/usermanual/jmeter_distributed_testing_step_by_step.html) — Controller and server machines.
- Reporting: [Generating dashboard reports](https://jmeter.apache.org/usermanual/generating-dashboard.html) · [Live statistics](https://jmeter.apache.org/usermanual/realtime-results.html) · [Listeners](https://jmeter.apache.org/usermanual/listeners.html) — HTML dashboards from result files and real-time streaming through the Backend Listener.
- Reference: [Component reference](https://jmeter.apache.org/usermanual/component_reference.html) · [Functions and variables](https://jmeter.apache.org/usermanual/functions.html) · [Properties reference](https://jmeter.apache.org/usermanual/properties_reference.html) · [Regular expressions](https://jmeter.apache.org/usermanual/regular_expressions.html) · [Hints and tips](https://jmeter.apache.org/usermanual/hints_and_tips.html) · [Glossary](https://jmeter.apache.org/usermanual/glossary.html) — Lookup pages for scripting.
- [Apache JMeter](https://jmeter.apache.org/) · [Download](https://jmeter.apache.org/download_jmeter.cgi) · [Changes](https://jmeter.apache.org/changes.html) · [apache/jmeter (GitHub)](https://github.com/apache/jmeter) — Project site, releases, change log, and source.

**Apache JMeter: plugins, code-first DSLs, and cloud**
- [JMeter-Plugins.org](https://jmeter-plugins.org/) — Plugin manager and catalog of extra samplers, listeners, and thread groups.
- [Throughput Shaping Timer](https://jmeter-plugins.org/wiki/ThroughputShapingTimer/) and [Concurrency Thread Group](https://jmeter-plugins.org/wiki/ConcurrencyThreadGroup/) — Drive a target request rate or concurrency profile, the closest JMeter gets to open-model and stepped load.
- [jmeter-java-dsl](https://abstracta.github.io/jmeter-java-dsl/) ([repository](https://github.com/abstracta/jmeter-java-dsl)) — Write JMeter plans as Java code, run them from a unit-test runner, and keep them in version control.
- [jmeter-maven-plugin (GitHub)](https://github.com/jmeter-maven-plugin/jmeter-maven-plugin) — Run JMeter from Maven builds.
- [awesome-jmeter (GitHub)](https://github.com/aliesbelik/awesome-jmeter) — Curated list of JMeter tools, plugins, and articles.
- [Create a JMeter-based load test (Azure Load Testing)](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-create-and-run-load-test-with-jmeter-script) — Running an existing JMX script at cloud scale.

**Gatling**
- [Gatling documentation](https://docs.gatling.io/) — Docs root for the open-source and Enterprise editions.
- [How to get started with Gatling](https://docs.gatling.io/tutorials/) — Tutorials index; Gatling scripts can be written in [Java and other JVM languages](https://docs.gatling.io/tutorials/test-as-code/java-jvm/) or [JavaScript](https://docs.gatling.io/tutorials/test-as-code/javascript/).
- [Load testing concepts](https://docs.gatling.io/testing-concepts/) — Vocabulary behind scenarios and workload models; see also [open and closed workload models](https://docs.gatling.io/testing-concepts/workload-models/) and [mean and standard deviation](https://docs.gatling.io/testing-concepts/mean-and-sd/).
- Scripting concepts: [Injection](https://docs.gatling.io/concepts/injection/) · [Scenario](https://docs.gatling.io/concepts/scenario/) · [Checks](https://docs.gatling.io/concepts/checks/) · [Session](https://docs.gatling.io/concepts/session/) · [Simulation](https://docs.gatling.io/concepts/simulation/) · [Timings](https://docs.gatling.io/concepts/timings/) · [Service Level Objectives](https://docs.gatling.io/concepts/slos/) — Open and closed injection profiles, user state, and SLO-based pass/fail (the older assertions page is deprecated in favor of SLOs).
- HTTP reference: [Protocol](https://docs.gatling.io/reference/script/http/protocol/) · [Request](https://docs.gatling.io/reference/script/http/request/) — Base URL, headers, connection and request options.
- [Gatling practical guides](https://docs.gatling.io/guides/) · [Optimize scripts](https://docs.gatling.io/guides/optimize-scripts/) · [Write realistic advanced Gatling tests](https://docs.gatling.io/guides/optimize-scripts/writing-realistic-tests/) — Task-oriented guidance, including making scripted traffic behave like real users.
- [Test specific use cases and protocols](https://docs.gatling.io/guides/use-cases/) — Guide index for WebSocket, SSE, MQTT, Kafka, gRPC, and other protocols.
- **[AI]** [Using server sent events to load test an LLM API](https://docs.gatling.io/guides/use-cases/llm-api/) — Streaming (SSE) scenario for load testing an LLM endpoint with Gatling.
- [Static HTML reports](https://docs.gatling.io/reference/stats/reports/oss/) — The report generated by the open-source edition.
- [Gatling installation](https://docs.gatling.io/reference/deploy/install-local/) — Bundle, build-tool plugin, and other local setups.
- Enterprise-only integrations: [Integrate Gatling with OpenTelemetry](https://docs.gatling.io/integrations/observability-tools/otel/) · [Integrate Gatling with GitHub Actions](https://docs.gatling.io/guides/ci-cd-automations/github-action-integration/) — Listed here because they appear in the open docs, but they require a paid Gatling Enterprise Edition.
- [Release notes](https://docs.gatling.io/release-notes/) · [Gatling (site)](https://gatling.io/) · [Gatling blog](https://gatling.io/blog) · [Open Source vs. Enterprise](https://gatling.io/community-vs-enterprise) · [gatling/gatling (GitHub)](https://github.com/gatling/gatling) — Versions, announcements, edition differences, and source.

**Artillery**
- [Artillery documentation](https://www.artillery.io/docs) — Docs root: YAML scripts with HTTP, WebSocket, Socket.IO, and Playwright engines.
- [Run Your First Artillery Test](https://www.artillery.io/docs/get-started/first-test) · [Core Concepts](https://www.artillery.io/docs/get-started/core-concepts) · [Set up Artillery CLI](https://www.artillery.io/docs/get-started/get-artillery) — Install and the arrival-phase, scenario, and flow model.
- [Why Artillery?](https://www.artillery.io/docs/get-started/why-artillery) · [Load Testing](https://www.artillery.io/docs/get-started/load-testing) · [Best Practices](https://www.artillery.io/docs/get-started/best-practices) · [Examples](https://www.artillery.io/docs/get-started/examples) — Orientation, the load-testing guide, and sample scripts.
- [Test Script](https://www.artillery.io/docs/reference/test-script) · [run command](https://www.artillery.io/docs/reference/cli/run) · [Metrics](https://www.artillery.io/docs/reference/reported-metrics) — Script structure, CLI options, and reported metrics.
- [Expectations and Assertions](https://www.artillery.io/docs/reference/extensions/ensure) · [Apdex](https://www.artillery.io/docs/reference/extensions/apdex) — Pass/fail conditions on latency and error rate, and Apdex scoring.
- Engines: [HTTP](https://www.artillery.io/docs/reference/engines/http) · [WebSocket](https://www.artillery.io/docs/reference/engines/websocket) · [Playwright](https://www.artillery.io/docs/reference/engines/playwright) ([Load testing with Playwright](https://www.artillery.io/docs/playwright)) — Protocol and browser-level load.
- [Artillery in CI/CD](https://www.artillery.io/docs/cicd) · [Observability Integrations](https://www.artillery.io/docs/observability) — Pipelines and exporting results to monitoring backends.
- [Distributed load testing at scale](https://www.artillery.io/docs/load-testing-at-scale) · [AWS Lambda](https://www.artillery.io/docs/load-testing-at-scale/aws-lambda) · [AWS Fargate](https://www.artillery.io/docs/load-testing-at-scale/aws-fargate) — Serverless and container runners in your own AWS account.
- [Artillery](https://www.artillery.io/) · [Changelog](https://www.artillery.io/changelog) · [artilleryio/artillery (GitHub)](https://github.com/artilleryio/artillery) — Site, releases, and source.

**wrk and wrk2**
- [wrk (GitHub)](https://github.com/wg/wrk) — Multithreaded HTTP benchmarking tool with event-driven connections and Lua scripting; fast and simple, but its closed-loop timing under-reports stalls.
- [wrk SCRIPTING](https://github.com/wg/wrk/blob/master/SCRIPTING) — The Lua hooks for custom requests, responses, and final reports.
- [wrk2 (GitHub)](https://github.com/giltene/wrk2) and [wrk2 README](https://github.com/giltene/wrk2/blob/master/README.md) — Constant-throughput variant that records latency from intended send time with HdrHistogram, correcting coordinated omission.

**vegeta, hey, and ab**
- [vegeta (GitHub)](https://github.com/tsenart/vegeta) and [README](https://github.com/tsenart/vegeta/blob/master/README.md) — Constant-rate HTTP load as a CLI and Go library, with reports, plots, and latency histograms.
- [hey (GitHub)](https://github.com/rakyll/hey) — Quick HTTP load generator and drop-in replacement for ab.
- [ab: Apache HTTP server benchmarking tool](https://httpd.apache.org/docs/current/programs/ab.html) — The venerable single-threaded benchmark bundled with Apache; adequate for sanity checks, not for tail-latency claims.

**Fortio, gRPC, and service-mesh benchmarking**
- [Fortio](https://fortio.org/) ([repository](https://github.com/fortio/fortio)) — Constant-QPS load generator with histograms for HTTP and gRPC, plus an echo server and web UI; the tool Istio uses for its own benchmarks.
- [ghz](https://ghz.sh/) ([repository](https://github.com/bojand/ghz)) — gRPC benchmarking tool and library.
- [Nighthawk (GitHub)](https://github.com/envoyproxy/nighthawk) — L7 performance characterization tool built on Envoy's networking stack.
- [Benchmarking (gRPC)](https://grpc.io/docs/guides/benchmarking/) and [Performance Best Practices (gRPC)](https://grpc.io/docs/guides/performance/) — How the gRPC project benchmarks itself and how to avoid common performance mistakes.
- [h2load HOW-TO (nghttp2)](https://nghttp2.org/documentation/h2load-howto.html) — HTTP/2 benchmarking with multiplexed streams and many concurrent clients.
- [Performance and Scalability (Istio)](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/) and [istio/tools benchmark](https://github.com/istio/tools/tree/master/perf/benchmark) — Published mesh overhead numbers and the scripts that produce them.

**Tsung**
- [Tsung](http://tsung.erlang-projects.org/) — Distributed multi-protocol load generator written in Erlang, capable of very large connection counts.
- [Tsung user manual](http://tsung.erlang-projects.org/user_manual/) — Entry point to the manual; see the [introduction](http://tsung.erlang-projects.org/user_manual/introduction.html) and [configuration file structure](http://tsung.erlang-projects.org/user_manual/conf-file.html).
- [processone/tsung (GitHub)](https://github.com/processone/tsung) — Source and issues.

**Siege**
- [siege (GitHub)](https://github.com/JoeDog/siege) and [README](https://github.com/JoeDog/siege/blob/master/README.md) — HTTP load tester with concurrent users, delays, and URL lists.
- [siege(1) manual page (Arch Linux)](https://man.archlinux.org/man/siege.1) and [Debian manual page](https://manpages.debian.org/trixie/siege/siege.1.en.html) — Current option reference.
- [JoeDog](https://www.joedog.org/) — Author's site.

**Taurus**
- [Taurus](https://gettaurus.org/) — Automation-friendly wrapper that runs JMeter, Gatling, Locust, k6, and others from one YAML or JSON config.
- [Taurus documentation](https://gettaurus.org/docs/Index/) · [Configuration syntax](https://gettaurus.org/docs/ConfigSyntax/) · [Installing and upgrading](https://gettaurus.org/docs/Installation/) — Index, config format, and setup.
- Executors: [JMeter](https://gettaurus.org/docs/JMeter/) · [Gatling](https://gettaurus.org/docs/Gatling/) · [Locust](https://gettaurus.org/docs/Locust/) · [k6](https://gettaurus.org/docs/K6/) — Run existing scripts or generate them from the config.
- [Generating test reports](https://gettaurus.org/docs/Reporting/) · [Pass/Fail criteria](https://gettaurus.org/docs/PassFail/) — Reporters and thresholds that make runs CI-gateable.
- [Blazemeter/taurus (GitHub)](https://github.com/Blazemeter/taurus) — Source.

**Other generators**
- [oha (GitHub)](https://github.com/hatoo/oha) — Rust HTTP load generator with a live terminal UI.
- [bombardier (GitHub)](https://github.com/codesenberg/bombardier) — Fast cross-platform HTTP benchmarking tool in Go.
- [ali (GitHub)](https://github.com/nakabonne/ali) — Generates HTTP load and plots results in the terminal in real time.
- [plow (GitHub)](https://github.com/six-ddc/plow) — High-performance Go HTTP benchmark with a real-time web UI.
- [autocannon (GitHub)](https://github.com/mcollina/autocannon) — HTTP/1.1 benchmarking tool for Node.js, usable as a CLI or library.
- [Goose (GitHub)](https://github.com/tag1consulting/goose) and [Goose site](https://www.goose.rs/) — Locust-inspired load testing framework for Rust.
- [NBomber](https://nbomber.com/) and [NBomber overview](https://nbomber.com/docs/getting-started/overview/) — Load testing framework for .NET, F#, and C# scenarios; free for personal use only, so check the license for company work.
- [Yandex.Tank (GitHub)](https://github.com/yandex/yandex-tank) and [documentation](https://yandextank.readthedocs.io/en/latest/) — Load tool with pluggable engines and result analysis.
- [hyperfine (GitHub)](https://github.com/sharkdp/hyperfine) — Command-line benchmarking for programs rather than HTTP, with warmup runs and statistics.

**Distributed and managed load generation**
- [Distributed Load Testing on AWS](https://docs.aws.amazon.com/solutions/distributed-load-testing-on-aws/) — AWS Solution that runs containerized JMeter, k6, or Locust tests at scale.
- [What is Azure Load Testing?](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/overview-what-is-azure-load-testing) — Managed service that runs JMeter and Locust scripts or URL-based tests with server-side metrics next to client results.
- [Testkube documentation](https://docs.testkube.io/) ([repository](https://github.com/kubeshop/testkube)) — Run k6, JMeter, and other test tools as Kubernetes-native workflows.
- Operators for in-cluster runs: [k6-operator](https://github.com/grafana/k6-operator) · [Locust Kubernetes Operator](https://docs.locust.io/en/stable/kubernetes-operator.html) · [Artillery on AWS Fargate](https://www.artillery.io/docs/load-testing-at-scale/aws-fargate) — Generators that scale with the cluster instead of a single VM.

**Video**
- [Basics of load testing with k6 and Grafana in 20 minutes](https://www.youtube.com/watch?v=gvounvDSDGg) (Nicole van der Hoeven, k6, 2021, 20 min) — Fundamentals plus a demo of streaming results into Grafana.
- [Grafana k6 for Beginners: Why observability needs testing](https://www.youtube.com/watch?v=1mtYVDA2_iQ) (Marie Cruz, Grafana, 2023, 13 min) — First script and how load tests pair with monitoring.
- [How to do Performance Testing with k6](https://www.youtube.com/watch?v=ghuo8m7AXEM) (Alex Hyett, 2023, 10 min) — Short end-to-end walkthrough.
- [Grafana k6 Studio is Now Generally Available](https://www.youtube.com/watch?v=3sGHDH4-Z3w) (Grafana, 2025, 17 min) — Demo of recording a session and generating a script.
- [JMeter Load Testing Tutorial for Beginners](https://www.youtube.com/watch?v=NTyY8wKSvik) (Simplilearn, 2021, 18 min) — Short introduction to a first JMeter test.
- [JMeter Complete Step by Step from scratch](https://www.youtube.com/watch?v=1tJGRWABpW0) (Raghav Pal, 2024, 137 min) — Longer course with install, recording, and a login scenario.
- [JMeter Full Course Masterclass](https://www.youtube.com/watch?v=SoW2pBak1_Q) (Raghav Pal, 2021, 211 min) — The full older course.
- [Building your first Gatling load test in minutes](https://www.youtube.com/watch?v=HMOUmj94DXE) (Gatling, 2026, 12 min) — From an empty folder to an HTML report with the Java SDK.
- [Gatling Load Testing: Ultimate Crash Course Tutorial For Beginners](https://www.youtube.com/watch?v=NzqO6AOKjeg) (James Willett, 2023, 37 min) — Writing and running first Gatling scripts.
- [Load testing with Python and Locust](https://www.youtube.com/watch?v=G03B4ZM93bs) (Lars Holmberg, PyCon Sweden, 30 min) — Flexible, scalable load tests as plain Python.
- [Load Testing in Python with locust.io](https://www.youtube.com/watch?v=SOu6hgklQRA) (Nicolai Gram Bredesgaard, 2020, 8 min) — Quick start with a first locustfile.

---

### 6. System profilers: perf, eBPF, continuous profiling, viewers, and GPU flame graphs

**perf and everyday Linux profiling**
- [perf Examples (Brendan Gregg)](https://www.brendangregg.com/perf.html) — One-liners for counting events, sampling stacks, tracing, and producing flame graphs, with sample output.
- [perf wiki](https://perfwiki.github.io/main/) — The project's current home (moved from perf.wiki.kernel.org): tutorial, top-down analysis, lock contention, man-page index, and links.
- [perf tutorial (perf wiki)](https://perfwiki.github.io/main/tutorial/) — `perf stat`, `perf record`, `perf report`, and `perf annotate` from first principles.
- [Top-down analysis (perf wiki)](https://perfwiki.github.io/main/top-down-analysis/) — Classify CPU pipeline slots as retiring, bad speculation, front-end bound, or back-end bound before tuning anything.
- [Kernel lock contention analysis (perf wiki)](https://perfwiki.github.io/main/lock-contention/) — Finding contended kernel locks with `perf lock`.
- [Man pages (perf wiki)](https://perfwiki.github.io/main/man-pages/) — Index of the per-subcommand manuals; the most-used ones are [perf(1)](https://man7.org/linux/man-pages/man1/perf.1.html), [perf-stat](https://man7.org/linux/man-pages/man1/perf-stat.1.html), [perf-record](https://man7.org/linux/man-pages/man1/perf-record.1.html), [perf-report](https://man7.org/linux/man-pages/man1/perf-report.1.html), [perf-top](https://man7.org/linux/man-pages/man1/perf-top.1.html), [perf-trace](https://man7.org/linux/man-pages/man1/perf-trace.1.html), and [perf-sched](https://man7.org/linux/man-pages/man1/perf-sched.1.html).
- [Perf events and tool security (kernel docs)](https://docs.kernel.org/admin-guide/perf-security.html) — The `perf_event_paranoid` levels and capabilities needed before perf will run on a production host.
- [tools/perf (Linux source tree)](https://github.com/torvalds/linux/tree/master/tools/perf) — Source and in-tree documentation for the tool.
- [Hotspot (KDAB)](https://github.com/KDAB/hotspot) — GUI for perf data with flame graphs, timelines, and caller/callee views.
- [perf-tools (Brendan Gregg)](https://github.com/brendangregg/perf-tools) — Shell tools over ftrace and perf (iosnoop, execsnoop, opensnoop, funccount) that work without BPF on older kernels; the repository is no longer actively developed.
- [sysstat](https://sysstat.github.io/) ([repository](https://github.com/sysstat/sysstat)) — `sar`, `iostat`, `mpstat`, and `pidstat`: the standard per-resource utilization collectors behind the USE method.
- [Performance Co-Pilot](https://pcp.io/) ([repository](https://github.com/performancecopilot/pcp)) — Metrics framework for collecting, archiving, and replaying host and application performance data.
- [strace(1)](https://man7.org/linux/man-pages/man1/strace.1.html) — System-call tracing; it stops the target on every call, so prefer `perf trace` or a BPF tool on busy production processes.
- Vendor and OS profilers: [Intel VTune Profiler user guide](https://www.intel.com/content/www/us/en/docs/vtune-profiler/user-guide/current/overview.html) · [AMD uProf](https://www.amd.com/en/developer/uprof.html) · [Windows Performance Analyzer](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-analyzer) · [Instruments (Apple)](https://help.apple.com/instruments/mac/current/) _(verify)_ — Hardware-counter and trace analysis on each vendor's platform.

**Kernel tracing: ftrace, tracepoints, kprobes, uprobes**
- [Linux Tracing Technologies (kernel docs)](https://docs.kernel.org/trace/index.html) — Index of the kernel's tracing facilities and how they fit together.
- [ftrace: function tracer (kernel docs)](https://docs.kernel.org/trace/ftrace.html) — The built-in tracer: function and function-graph tracing, tracefs, filtering, and latency tracers.
- [Event Tracing (kernel docs)](https://docs.kernel.org/trace/events.html) — Enabling static tracepoints and filtering or triggering on them.
- [Kernel Probes (kprobes)](https://docs.kernel.org/trace/kprobes.html) — Dynamic instrumentation of nearly any kernel function.
- [Uprobe-tracer (kernel docs)](https://docs.kernel.org/trace/uprobetracer.html) — Dynamic tracing of user-space functions without recompiling.
- [Choosing a Linux Tracer (Brendan Gregg, 2015)](https://www.brendangregg.com/blog/2015-07-08/choosing-a-linux-tracer.html) — How ftrace, perf, SystemTap, LTTng, and eBPF differ and when each is the right tool; the tools have moved since 2015, but the comparison criteria hold.

**eBPF tracing: bcc, bpftrace, and CO-RE tools**
- [Linux eBPF Tracing Tools (Brendan Gregg)](https://www.brendangregg.com/ebpf.html) — Map of the bcc and bpftrace tools by the part of the system they observe, plus one-liners and talks.
- [The bpftrace One-Liner Tutorial](https://github.com/bpftrace/bpftrace/blob/master/docs/tutorial_one_liners.md) — Twelve short lessons, from listing probes to syscall counts, read-size histograms, and scheduler and block I/O tracing.
- [bpftrace](https://bpftrace.org/) ([repository](https://github.com/bpftrace/bpftrace)) — High-level tracing language for Linux; the repository moved from iovisor to its own organization.
- [bpftrace language reference](https://github.com/bpftrace/bpftrace/blob/master/docs/language.md) and [bpftrace man page source](https://github.com/bpftrace/bpftrace/blob/master/man/adoc/bpftrace.adoc) — Probe types, maps, builtins, and functions.
- [bcc tutorial](https://github.com/iovisor/bcc/blob/master/docs/tutorial.md) — Guided use of the ready-made tools: execsnoop, opensnoop, ext4slower, biolatency, cachestat, tcpconnect, tcpretrans, runqlat, profile, and the generic trace, argdist, and funccount.
- [bcc (repository)](https://github.com/iovisor/bcc) — Toolkit and library of over a hundred BPF performance tools; see also the [reference guide](https://github.com/iovisor/bcc/blob/master/docs/reference_guide.md), [Python developer tutorial](https://github.com/iovisor/bcc/blob/master/docs/tutorial_bcc_python_developer.md), and [install guide](https://github.com/iovisor/bcc/blob/master/INSTALL.md).
- [BPF Performance Tools (Brendan Gregg book page)](https://www.brendangregg.com/bpf-performance-tools-book.html) ([book tool source and examples](https://github.com/brendangregg/bpf-perf-tools-book)) — Chapter-by-chapter coverage of CPUs, memory, file systems, disks, networking, languages, and containers.
- [What is eBPF? (ebpf.io)](https://ebpf.io/what-is-ebpf/) — Concept overview; the same site has the [eBPF applications landscape](https://ebpf.io/applications/) and the [project hub](https://ebpf.io/).
- [eBPF Docs (docs.ebpf.io)](https://docs.ebpf.io/) — Reference for program types, helpers, kfuncs, and maps.
- [BPF documentation (kernel docs)](https://docs.kernel.org/bpf/) — Kernel-side documentation: verifier, maps, BTF, and program types.
- [libbpf](https://github.com/libbpf/libbpf) and [libbpf-bootstrap](https://github.com/libbpf/libbpf-bootstrap) — The C library behind CO-RE (compile once, run everywhere) tools and a minimal project skeleton to start from.
- [bpf-developer-tutorial (eunomia-bpf)](https://github.com/eunomia-bpf/bpf-developer-tutorial) — Step-by-step tutorials for writing eBPF tools.
- [BPF binaries: BTF, CO-RE, and the future of BPF perf tools (Brendan Gregg, 2020)](https://www.brendangregg.com/blog/2020-11-04/bpf-co-re-btf-libbpf.html) — Why portable BPF binaries replaced compile-on-target tools and what that changes for deployment.
- [Linux eBPF Off-CPU Flame Graph (Brendan Gregg, 2016)](https://www.brendangregg.com/blog/2016-01-20/ebpf-offcpu-flame-graph.html) — Building off-CPU flame graphs with in-kernel stack aggregation.
- [Linux bcc/BPF Run Queue (Scheduler) Latency (Brendan Gregg, 2016)](https://www.brendangregg.com/blog/2016-10-08/linux-bcc-runqlat.html) — Measuring time threads wait for a CPU, the saturation signal the USE method asks for.
- [What is Observability? (Brendan Gregg, 2021)](https://www.brendangregg.com/blog/2021-05-23/what-is-observability.html) — Argues for observability as the ability to answer new questions on demand, with BPF tracing as the example.
- [ebpf_exporter (Cloudflare)](https://github.com/cloudflare/ebpf_exporter) — Prometheus exporter for custom eBPF metrics such as block I/O latency histograms.
- [Inspektor Gadget](https://inspektor-gadget.io/) ([repository](https://github.com/inspektor-gadget/inspektor-gadget)) — Packaged eBPF gadgets for Kubernetes and Linux hosts.
- [Pixie](https://px.dev/) ([repository](https://github.com/pixie-io/pixie)) — Open-source Kubernetes observability that uses eBPF to collect telemetry automatically.

**Continuous profiling in production**
- [Grafana Pyroscope documentation](https://grafana.com/docs/pyroscope/latest/) — Open-source continuous profiling database with language SDKs, eBPF collection, and a flame graph UI ([repository](https://github.com/grafana/pyroscope)).
- [Set up profiling with eBPF with Grafana Alloy](https://grafana.com/docs/pyroscope/latest/configure-client/grafana-alloy/ebpf/) — Whole-host profiling without touching application code.
- [Parca](https://www.parca.dev/) ([overview](https://www.parca.dev/docs/overview/), [server repository](https://github.com/parca-dev/parca), [agent repository](https://github.com/parca-dev/parca-agent)) — Open-source continuous profiling with an always-on eBPF agent.
- [OpenTelemetry eBPF profiler](https://github.com/open-telemetry/opentelemetry-ebpf-profiler) — Production-scale, whole-system profiler for native and managed runtimes without code changes.
- [OpenTelemetry announces support for profiling](https://opentelemetry.io/blog/2024/profiling/) — Why profiles are becoming a fourth OpenTelemetry signal; the [OpenTelemetry Profiles specification](https://opentelemetry.io/docs/specs/otel/profiles/) tracks the data model.
- [Google-Wide Profiling: A Continuous Profiling Infrastructure for Data Centers](https://research.google/pubs/google-wide-profiling-a-continuous-profiling-infrastructure-for-data-centers/) — The paper that made the case for always-on, fleet-wide sampling at low overhead.
- [Strobelight: A profiling service built on open source technology (Meta)](https://engineering.fb.com/2025/01/21/production-engineering/strobelight-a-profiling-service-built-on-open-source-technology/) — Meta's fleet profiling service, assembled from perf, BPF, and other open-source parts.

**Viewers and trace UIs**
- [speedscope](https://www.speedscope.app/) ([repository](https://github.com/jlfwong/speedscope)) — Fast web viewer for flame graphs from perf, pprof, Chrome, py-spy, and many other profilers.
- [Firefox Profiler](https://profiler.firefox.com/) ([repository](https://github.com/firefox-devtools/profiler)) — Open traces from perf, Chrome, and samply to inspect call trees, flame graphs, and timelines in the browser.
- [Perfetto UI](https://ui.perfetto.dev/) ([docs](https://perfetto.dev/docs/), [repository](https://github.com/google/perfetto)) — Trace viewer with SQL queries over Linux ftrace, Android, and Chrome traces.
- [KCachegrind](https://kcachegrind.github.io/html/Home.html) — Call-graph browser for Callgrind and Cachegrind output; the Valgrind tools are in [section 7](#7-language-level-profilers-and-microbenchmarking).
- [gprof2dot](https://github.com/jrfonseca/gprof2dot) — Converts profiler output from many tools into a call graph.
- Flame graph generators and the Grafana flame graph panel are in [section 4](#4-analysis-methods-use-red-golden-signals-and-flame-graphs).

**GPU and AI flame graphs**
- **[AI]** [AI Flame Graphs (Brendan Gregg, 2024)](https://www.brendangregg.com/blog/2024-10-29/ai-flame-graphs.html) — Prototype Intel profiler that shows the CPU code paths and the GPU instructions they launch in one flame graph, using hardware stall sampling plus eBPF with no restart or interposer.
- **[AI]** [Doom GPU Flame Graphs (Brendan Gregg, 2025)](https://www.brendangregg.com/blog/2025-05-01/doom-gpu-flame-graphs.html) — Puts CPU and GPU FlameScope views side by side so GPU idle gaps line up with CPU work such as shader compilation.
- **[AI]** [AI Flame Graphs With eBPF (LPC 2025 slides)](https://www.brendangregg.com/Slides/LPC2025_AIFlameGraphsWitheBPF.pdf) — Comparison with other GPU profilers and the architecture of the eBPF-based approach.
- **[AI]** [AI Profiler Summary (public slides)](https://www.brendangregg.com/Slides/AI_Profiler_Summary_public.pdf) — How to read a full inverted GPU flame graph, from process and CPU stacks down to GPU function, instruction, and stall reason.
- **[AI]** [Why I joined OpenAI (Brendan Gregg, 2026)](https://www.brendangregg.com/blog/2026-02-07/why-i-joined-openai.html) — Context for the shift of Gregg's current material toward AI datacenter performance.
- GPU profilers from the GPU vendors (Nsight, ROCm) and the PyTorch profiler are in [section 11](#11-llm-inference-performance-and-gpu-profiling).

**Video**
- [Linux Systems Performance](https://www.youtube.com/watch?v=fhBHvsi0Ql0) (Brendan Gregg, LISA19, 41 min) — Compact tour of the Linux performance tools for people who are not full-time performance or kernel engineers.
- [Performance Superpowers with Enhanced BPF](https://www.youtube.com/watch?v=oc9000dM9-k) (Brendan Gregg, USENIX ATC '17, 39 min) — How BPF turned the kernel into a programmable tracing platform for performance analysis.
- [Performance Analysis Superpowers with Linux eBPF](https://www.youtube.com/watch?v=bj3qdEDbCD4) (Brendan Gregg, Velocity 2017, 44 min) — Netflix's early use of BPF-based observability in Linux 4.x.
- [Give me 15 minutes and I'll change your view of Linux tracing](https://www.youtube.com/watch?v=GsMs3n8CB6g) (Brendan Gregg, LISA16 demo, 18 min) — Live demo from the "Linux 4.X Tracing Tools: Using BPF Superpowers" talk.
- [Performance Wins with BPF: Getting Started](https://www.youtube.com/watch?v=wyfhjr_ufag) (Brendan Gregg, eBPF Summit 2020, 19 min) — Keynote on getting first wins from BPF tools.
- [BPF performance analysis at Netflix](https://www.youtube.com/watch?v=16slh29iN1g) (Brendan Gregg, AWS re:Invent 2019, 58 min) — Tour of BPF tracing tools for CPUs, memory, disks, file systems, and networking, with EC2 examples.
- [Perf in Netflix](https://www.youtube.com/watch?v=UVM3WX8Lq2k) (Brendan Gregg, Kernel Recipes 2017, 51 min) — Making perf work inside VM guests running Java, Node.js, and containers.
- [Linux Profiling at Netflix](https://www.youtube.com/watch?v=_Ik8oiQvWgo) (Brendan Gregg, SCaLE 13x, 2015, 60 min) — Profiling the kernel and applications across all software layers with perf_events.
- [Linux Performance Analysis: New Tools and Old Secrets](https://www.youtube.com/watch?v=R4IKeMQhM0Y) (Brendan Gregg, LISA14, 44 min) — Netflix's observability tools and the older tools that still earn their place.
- [Broken Linux Performance Tools](https://www.youtube.com/watch?v=OPio8V-z03c) (Brendan Gregg, SCaLE 14x, 2016, 66 min) — Common ways system tools and metrics mislead, and how to detect it.
- [Linux perf for Qt developers](https://www.youtube.com/watch?v=L4NClVxqdMw) (Milian Wolff, KDAB, 2016, 60 min) — Broad hands-on introduction to perf that applies well beyond Qt.
- **[AI]** [AI flame graphs with eBPF](https://www.youtube.com/watch?v=W4IaI-OEFf8) (Brendan Gregg and Ben Olson, Linux Plumbers Conference 2025, 31 min) — Talk version of the GPU flame graph work for finding AI datacenter cost reductions.

---

### 7. Language-level profilers and microbenchmarking

**Go: pprof, execution traces, benchmarks, and PGO**
- [Profiling Go Programs (Go blog)](https://go.dev/blog/pprof) — The classic walkthrough of finding and fixing hot spots with CPU and heap profiles and `go tool pprof`.
- [Diagnostics (Go)](https://go.dev/doc/diagnostics) — Official map of profiling, tracing, debugging, and runtime statistics, and which to reach for first.
- [runtime/pprof](https://pkg.go.dev/runtime/pprof) and [net/http/pprof](https://pkg.go.dev/net/http/pprof) — Writing profiles to a file or serving them from a live process over HTTP.
- [pprof (GitHub)](https://github.com/google/pprof) ([README and usage guide](https://github.com/google/pprof/blob/main/doc/README.md)) — The visualization tool behind `go tool pprof`: flame graph, call graph, `top`, `list`, and comparing a profile against a base.
- [More powerful Go execution traces](https://go.dev/blog/execution-traces-2024) — The reworked tracer, its lower overhead, and the improved trace viewer; [runtime/trace](https://pkg.go.dev/runtime/trace) is the API.
- [Flight Recorder in Go 1.25](https://go.dev/blog/flight-recorder) — Keeping a rolling in-memory trace and saving it when something goes wrong.
- [Profile-guided optimization (Go)](https://go.dev/doc/pgo) and [Profile-guided optimization in Go 1.21](https://go.dev/blog/pgo) — Feeding production CPU profiles back into the compiler for better inlining and devirtualization.
- [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat) ([golang/perf repository](https://github.com/golang/perf)) — Statistical comparison of benchmark runs, the answer to whether a change is really faster.
- [testing: Benchmarks](https://pkg.go.dev/testing#hdr-Benchmarks) — Writing `Benchmark` functions, `-benchmem`, and sub-benchmarks.
- [How to write benchmarks in Go (Dave Cheney)](https://dave.cheney.net/2013/06/30/how-to-write-benchmarks-in-go) — The long-standing primer, including the compiler-optimization and timer-reset pitfalls.
- [Go profiler notes (Felix Geisendörfer)](https://github.com/DataDog/go-profiler-notes) — How each Go profile works, what it measures, how accurate it is, and what it costs.
- [fgprof](https://github.com/felixge/fgprof) — Sampling profiler that captures on-CPU and off-CPU (I/O wait) goroutine time in one profile.
- [A Guide to the Go Garbage Collector](https://go.dev/doc/gc-guide) — The GC cost model and how GOGC and the memory limit trade CPU for memory.
- [go-perfbook (Damian Gryski)](https://github.com/dgryski/go-perfbook) — Notes on Go performance from methodology through algorithms and runtime details.

**JVM: async-profiler, JFR, and flame graphs**
- [async-profiler](https://github.com/async-profiler/async-profiler) — Low-overhead sampling profiler for CPU, allocations, locks, and wall-clock time that avoids safepoint bias; the repository now lives under the async-profiler organization.
- async-profiler documentation: [Getting started](https://github.com/async-profiler/async-profiler/blob/master/docs/GettingStarted.md) · [Profiling modes](https://github.com/async-profiler/async-profiler/blob/master/docs/ProfilingModes.md) · [Interpreting flame graphs](https://github.com/async-profiler/async-profiler/blob/master/docs/FlamegraphInterpretation.md) · [Heatmaps](https://github.com/async-profiler/async-profiler/blob/master/docs/Heatmap.md) · [Profiling in containers](https://github.com/async-profiler/async-profiler/blob/master/docs/ProfilingInContainer.md) · [Troubleshooting](https://github.com/async-profiler/async-profiler/blob/master/docs/Troubleshooting.md) — The practical pages for first use and for permission and symbol problems.
- [JDK Flight Recorder (Dev.java)](https://dev.java/learn/jvm/monitoring-troubleshooting/jfr/) — Built-in, low-overhead event recorder designed for production use; [JEP 328](https://openjdk.org/jeps/328) is the design and the [Flight Recorder API guide](https://docs.oracle.com/en/java/javase/21/jfapi/) covers custom events.
- [JDK Mission Control](https://github.com/openjdk/jmc) — Production-time profiling and diagnostics suite that analyzes JFR recordings; [VisualVM](https://visualvm.github.io/) covers live sampling, heap, and thread inspection.
- [Eclipse Memory Analyzer (MAT)](https://eclipse.dev/mat/) — Java heap-dump analyzer for finding memory leaks and what retains the most memory, built to handle dumps with hundreds of millions of objects.
- [Java Flame Graphs (Brendan Gregg)](https://www.brendangregg.com/blog/2014-06-12/java-flame-graphs.html) and [Java in Flames (Netflix)](https://netflixtechblog.com/java-in-flames-e763b3d32166) — Getting Java stacks into perf-based flame graphs, with [perf-map-agent](https://github.com/jvm-profiling-tools/perf-map-agent) supplying symbol maps.
- [Java Warmup (Brendan Gregg)](https://www.brendangregg.com/blog/2016-09-28/java-warmup.html) — Flame graphs of JIT warmup, showing why early iterations measure the compiler as much as the code.
- [JITWatch](https://github.com/chriswhocodes/jitwatch) — Log analyser and visualizer for HotSpot JIT compilation, inlining decisions, and generated assembly.
- [HotSpot Garbage Collection Tuning Guide (Java SE 21)](https://docs.oracle.com/en/java/javase/21/gctuning/) — Choosing and tuning collectors for latency or throughput.
- [JVM Anatomy Quarks (Aleksey Shipilev)](https://shipilev.net/jvm/anatomy-quarks/) — Short deep dives into JVM internals that explain surprising performance behavior.

**JMH and microbenchmark pitfalls**
- [JMH (OpenJDK Code Tools)](https://openjdk.org/projects/code-tools/jmh/) ([repository](https://github.com/openjdk/jmh)) — The standard Java microbenchmark harness; it handles forking, warmup, state, dead-code elimination, and blackholes so a hand-rolled timing loop does not have to.
- [JMH samples](https://github.com/openjdk/jmh/tree/master/jmh-samples/src/main/java/org/openjdk/jmh/samples) — Annotated examples; the pitfall ones come first: [States](https://github.com/openjdk/jmh/blob/master/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_03_States.java) · [DeadCode](https://github.com/openjdk/jmh/blob/master/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_08_DeadCode.java) · [Blackholes](https://github.com/openjdk/jmh/blob/master/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_09_Blackholes.java) · [ConstantFold](https://github.com/openjdk/jmh/blob/master/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_10_ConstantFold.java) · [Loops](https://github.com/openjdk/jmh/blob/master/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_11_Loops.java).
- [Avoiding Benchmarking Pitfalls on the JVM (Oracle)](https://www.oracle.com/technical-resources/articles/java/architect-benchmarking.html) — Warmup, dead-code elimination, and loop effects that make naive Java benchmarks misleading.
- [Nanotrusting the Nanotime (Aleksey Shipilev)](https://shipilev.net/blog/2014/nanotrusting-nanotime/) — What `System.nanoTime()` costs and what resolution it gives, which bounds what a timing loop can measure.
- [The Exceptional Performance of Lil' Exception (Aleksey Shipilev)](https://shipilev.net/blog/2014/exceptional-performance/) — A case study in how benchmark design changes the conclusion about what exceptions cost.
- [Aleksey Shipilev's site](https://shipilev.net/) — Index of his benchmarking and JVM performance writing.
- **Caveat:** A microbenchmark measures the harness, the JIT, the GC, and the CPU as much as the code under test. Use a harness that controls those effects, confirm the result with a profiler, and re-measure inside the real application before acting on it (see [section 8](#8-benchmarking-pitfalls-and-capacity-planning)).

**Python**
- [py-spy](https://github.com/benfred/py-spy) ([PyPI](https://pypi.org/project/py-spy/)) — Sampling profiler that attaches to a running Python process without code changes: live `top`, `record` to flame graph or speedscope, and `dump` of current stacks.
- [profiling: Python profilers (3.15)](https://docs.python.org/3/library/profiling.html) — Overview of the standard library's two profilers and when to use each, with the note that profilers are not benchmarking tools; see [profiling.sampling](https://docs.python.org/3.15/library/profiling.sampling.html) (new in 3.15, attaches to running processes) and [profiling.tracing](https://docs.python.org/3/library/profiling.tracing.html) (deterministic, exact call counts).
- [Python support for the perf map compatible profilers (HOWTO)](https://docs.python.org/3/howto/perf_profiling.html) — Making Python frames visible to Linux perf and BPF profilers.
- [Scalene](https://github.com/plasma-umass/scalene) — CPU, GPU, and memory profiler that separates Python time from native time.
- [pyinstrument](https://github.com/joerick/pyinstrument) — Statistical call-stack profiler with readable, low-overhead output.
- [memray](https://github.com/bloomberg/memray) — Memory profiler that tracks native allocations and renders allocation flame graphs.
- [timeit](https://docs.python.org/3/library/timeit.html) · [tracemalloc](https://docs.python.org/3/library/tracemalloc.html) · [profile](https://docs.python.org/3/library/profile.html) — Standard-library timing, allocation tracing, and the pure-Python profiler.
- [pyperf](https://pyperf.readthedocs.io/en/latest/) ([repository](https://github.com/psf/pyperf)) — Toolkit for stable benchmarks: worker processes, warmup, statistics, and result comparison; its [system tuning guide](https://pyperf.readthedocs.io/en/latest/system.html) lists the OS settings that reduce noise.
- [pyperformance](https://pyperformance.readthedocs.io/) ([repository](https://github.com/python/pyperformance)) — The official benchmark suite for Python implementations; results are tracked at the [Python Speed Center](https://speed.python.org/).
- [pytest-benchmark](https://pytest-benchmark.readthedocs.io/en/latest/) ([repository](https://github.com/ionelmc/pytest-benchmark)) — Benchmark fixture for pytest with calibration and result comparison.
- [airspeed velocity (asv)](https://asv.readthedocs.io/en/stable/) ([repository](https://github.com/airspeed-velocity/asv)) — Benchmarks tracked across commits with a web report for spotting regressions.

**Node.js**
- [Profiling Node.js Applications](https://nodejs.org/learn/getting-started/profiling) — The built-in V8 profiler: collecting and processing a tick profile.
- [Flame Graphs (Node.js diagnostics)](https://nodejs.org/learn/diagnostics/flame-graphs) — Producing a flame graph for a Node.js process with perf.
- [Performance measurement APIs (perf_hooks)](https://nodejs.org/api/perf_hooks.html) — `performance` marks and measures, event-loop delay histograms, and event-loop utilization.
- [Clinic.js](https://clinicjs.org/) _(verify)_ ([repository](https://github.com/clinicjs/node-clinic)) — Doctor, Flame, and Bubbleprof diagnostics for Node.js; the site renders with JavaScript only, and the last release dates from 2023.
- [0x](https://github.com/davidmarkclements/0x) — Single-command flame graph profiling for Node.js.
- [Node.js in Flames (Netflix)](https://netflixtechblog.com/node-js-in-flames-ddd073803aa4) — Getting full Node.js stacks, including V8 frames, into flame graphs.

**C, C++, and native code**
- [Valgrind](https://valgrind.org/) ([user manual](https://valgrind.org/docs/manual/manual.html)) — Instrumentation framework behind several deterministic profilers: [Callgrind](https://valgrind.org/docs/manual/cl-manual.html) (call graphs and cache/branch simulation), [Cachegrind](https://valgrind.org/docs/manual/cg-manual.html), [Massif](https://valgrind.org/docs/manual/ms-manual.html) (heap), and [DHAT](https://valgrind.org/docs/manual/dh-manual.html) (allocation behavior), at a large slowdown.
- [KCachegrind](https://kcachegrind.github.io/html/Home.html) ([repository](https://github.com/KDE/kcachegrind)) — GUI for Callgrind and Cachegrind output.
- [gperftools](https://github.com/gperftools/gperftools) — CPU and heap profilers plus the TCMalloc allocator.
- [heaptrack](https://github.com/KDE/heaptrack) — Heap memory profiler for Linux with allocation flame graphs.
- [Google Benchmark](https://github.com/google/benchmark) — C++ microbenchmark library; the [user guide](https://github.com/google/benchmark/blob/main/docs/user_guide.md), [reducing variance](https://github.com/google/benchmark/blob/main/docs/reducing_variance.md), and [compare tools](https://github.com/google/benchmark/blob/main/docs/tools.md) pages cover statistics and noise control.
- [Benchmarking tips (LLVM)](https://llvm.org/docs/Benchmarking.html) — Practical steps for stable measurements: CPU frequency, affinity, address-space randomization, and noise sources.
- [Compiler Explorer](https://godbolt.org/) — Inspect generated assembly and compare compilers; it also hosts the benchmark runner that replaced Quick Bench.
- [Easyperf (Denis Bakhvalov)](https://easyperf.net/) ([posts](https://easyperf.net/notes/)) — Articles on CPU performance analysis and tuning.
- [Performance Analysis and Tuning on Modern CPUs (book repository)](https://github.com/dendibakh/perf-book) and [perf-ninja](https://github.com/dendibakh/perf-ninja) — The free book on microarchitecture-aware tuning and the hands-on labs that go with it.
- [Performance Matters (Travis Downs)](https://travisdowns.github.io/) — Deep posts on how CPU microarchitecture effects show up in measurements.
- [Mechanical Sympathy (Martin Thompson and contributors)](https://mechanical-sympathy.blogspot.com/) — Cache lines, false sharing, and writing code that cooperates with the hardware.

**Rust**
- [The Rust Performance Book](https://nnethercote.github.io/perf-book/) ([repository](https://github.com/nnethercote/perf-book)) — Profiling, benchmarking, build configuration, inlining, and heap-allocation advice for Rust programs.
- [Criterion.rs](https://bheisler.github.io/criterion.rs/book/) ([repository](https://github.com/bheisler/criterion.rs)) — Statistics-driven benchmarking with regression detection between runs.
- [cargo flamegraph](https://github.com/flamegraph-rs/flamegraph) — One-command flame graphs for Rust projects and other binaries.
- [samply](https://github.com/mstange/samply) — Sampling profiler for macOS, Linux, and Windows that opens its results in the Firefox Profiler.
- [hyperfine](https://github.com/sharkdp/hyperfine) — Command-line benchmarking tool with warmup runs and statistical summaries.
- [cargo bench (Cargo Book)](https://doc.rust-lang.org/cargo/commands/cargo-bench.html) and [Profile-guided Optimization (rustc book)](https://doc.rust-lang.org/stable/rustc/profile-guided-optimization.html) — Built-in benchmarking and PGO.
- [rustc performance data](https://perf.rust-lang.org/) — Continuous benchmarking of the Rust compiler itself, a worked example of tracking regressions across commits.

**.NET**
- [Diagnostics tools overview (.NET)](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/) — Which tool to use for traces, counters, dumps, and memory.
- [dotnet-trace](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-trace) and [dotnet-counters](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-counters) — Collect traces and watch runtime counters from a live process.
- [BenchmarkDotNet](https://benchmarkdotnet.org/) ([repository](https://github.com/dotnet/BenchmarkDotNet)) — The standard .NET benchmarking library, with warmup, outlier handling, and memory diagnosers.
- [PerfView](https://github.com/microsoft/perfview) — CPU and memory analysis tool built on ETW events.
- [dotnet/performance](https://github.com/dotnet/performance) — Benchmarks the .NET team uses to track the runtimes, and a model of how to structure them.

**Continuous benchmarking in CI**
- [Bencher](https://bencher.dev/docs/) — Track benchmark results across runs and flag regressions in continuous integration.
- [github-action-benchmark](https://github.com/benchmark-action/github-action-benchmark) — GitHub Action that charts benchmark output and alerts on regressions.
- [CodSpeed](https://codspeed.io/docs) — Performance regression checks on pull requests.
- Worked examples of long-running benchmark tracking: [Python Speed Center](https://speed.python.org/), [rustc performance data](https://perf.rust-lang.org/), and [Kubernetes performance dashboard](https://perf-dash.k8s.io/).
- How many iterations and executions a benchmark needs, confidence intervals, and layout noise (Kalibera and Jones, Georges et al., Stabilizer): [section 8](#8-benchmarking-pitfalls-and-capacity-planning).

**Video**
- [Advanced performance analysis with async-profiler](https://www.youtube.com/watch?v=u7-S-Hn-7Do) (Andrei Pangin, Devoxx UK 2025, 31 min) — Little-known async-profiler capabilities: native memory leak profiling, kernel-level views, and heatmaps.
- [Improving Performance with Async-profiler, part 1](https://www.youtube.com/watch?v=H6glyrKQlg8) (Andrei Pangin, Luxoft, 2020, 42 min) — Why popular profilers mislead and how async-profiler avoids their bias.
- [Java Mixed-Mode Flame Graphs](https://www.youtube.com/watch?v=BHA65BqlqSk) (Brendan Gregg, 2015, 65 min) — Java and system stacks in a single flame graph.
- [Java Microbenchmark Harness: The Lesser of Two Evils](https://www.youtube.com/watch?v=VaWgOCDBxYw) (Aleksey Shipilev, Parleys, 64 min) — The JMH author on why microbenchmarks are hard and what the harness does about it.
- [Benchmarking for Good with Aleksey Shipilev](https://www.youtube.com/watch?v=SKPdqgD1I2U) (Java channel, 2019, 51 min) and [JVM Benchmarking with Aleksey Shipilev](https://www.youtube.com/watch?v=x3Vlze1mUj4) (Java channel, 2019, 43 min) — More from the same author on JVM benchmarking practice.
- [Go Profiling and Observability from Scratch](https://www.youtube.com/watch?v=7hg4T2Qqowk) (Felix Geisendörfer, GopherCon 2021, 44 min) — A mental model of the Go runtime, then the CPU, memory, block, and mutex profilers and the execution tracer.
- [Two Go Programs, Three Different Profiling Techniques](https://www.youtube.com/watch?v=nok0aYiGiYA) (Dave Cheney, GopherCon 2019, 43 min) — Tutorial on profiling CPU, memory, and tracing in Go programs.
- [Performance Matters](https://www.youtube.com/watch?v=r-TLSBdHe1A) (Emery Berger, Strange Loop 2019, 42 min) — Why ordinary performance evaluation misleads, and causal profiling as the alternative.
- [Python Performance Matters](https://www.youtube.com/watch?v=vVUnCXKuNOg) (Emery Berger, Strange Loop 2022, 39 min) — Python's performance challenges and the Scalene profiler.
- [Tuning C++: Benchmarks, and CPUs, and Compilers! Oh My!](https://www.youtube.com/watch?v=nXaxk27zwlk) (Chandler Carruth, CppCon 2015, 90 min) — Benchmark-driven tuning of C++ with real tools on real CPUs.
- [Efficiency with Algorithms, Performance with Data Structures](https://www.youtube.com/watch?v=fHNmRkzxHWs) (Chandler Carruth, CppCon 2014, 74 min) — Where C++ performance actually comes from.
- [Designing for Performance](https://www.youtube.com/watch?v=fDGWWpHlzvw) (Martin Thompson, GOTO Chicago 2015, 50 min) — What sufficient response times, throughput, and scalability mean in design terms. A [Devoxx 2016 recording](https://www.youtube.com/watch?v=03GsLxVdVzU) (57 min) covers the same talk.
- [Mythbusting Modern Hardware to Gain 'Mechanical Sympathy'](https://www.youtube.com/watch?v=MC1EKLQ2Wmg) (Martin Thompson, GOTO Aarhus 2012, 45 min) — How modern CPUs, caches, and memory behave versus what programmers assume.

---

### 8. Benchmarking pitfalls and capacity planning

**Pitfall map: where each trap is covered**
- [Systems Benchmarking Crimes (Gernot Heiser)](https://gernot-heiser.org/benchmarking-crimes.html) — Catalog of benchmarking mistakes (selective benchmarking, microbenchmarks only, throughput only, no significance testing, arithmetic means, improper baselines, missing platform details) with the best practice for each; usable as a checklist when reading anyone's performance claim.
- Averages, tail latency, coordinated omission, and percentile aggregation: [section 1](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws).
- Closed-loop generators, think time, and unrealistic workloads: [section 3](#3-methodology-slos-workload-models-baselines-and-where-to-test).
- Observing the system while the benchmark runs, and benchmark checklists (active benchmarking, Gregg's checklist): [section 4](#4-analysis-methods-use-red-golden-signals-and-flame-graphs).
- A load generator that saturates before the system under test does: see choosing a tool and the large-test guidance in [section 5](#5-load-testing-tools).
- Profiler overhead and bias, and microbenchmark traps (dead-code elimination, constant folding, loop effects): [section 6](#6-system-profilers-perf-ebpf-continuous-profiling-viewers-and-gpu-flame-graphs) and [section 7](#7-language-level-profilers-and-microbenchmarking).

**Benchmark statistics and variance**
- [Producing Wrong Data Without Doing Anything Obviously Wrong! (Mytkowicz, Diwan, Hauswirth, Sweeney; ASPLOS 2009; PDF mirror on a course page)](https://users.cs.northwestern.edu/~robby/courses/322-2013-spring/mytkowicz-wrong-data.pdf) — Shows that innocuous choices such as UNIX environment size and link order shift measured performance enough to reverse conclusions, and proposes setup randomization and causal analysis to detect the bias.
- [Rigorous Benchmarking in Reasonable Time (Kalibera and Jones)](https://kar.kent.ac.uk/33611/) — A statistical design for deciding how many iterations, VM executions, and builds are needed to reach a target confidence interval without over-spending machine time.
- [Statistically Rigorous Java Performance Evaluation (Georges, Buytaert, and Eeckhout; OOPSLA 2007, PDF hosted by a co-author)](https://dri.es/files/oopsla07-georges.pdf) — Shows that common ways of summarizing Java benchmark runs (the average, the best, or the worst of several) can mislead, and presents confidence-interval methods for both startup and steady-state performance, with the JavaStats tool.
- [Scientific Benchmarking of Parallel Computing Systems: Twelve ways to tell the masses when reporting performance results (Hoefler and Belli, SC15, PDF)](https://htor.inf.ethz.ch/publications/img/hoefler-scientific-benchmarking.pdf) — Twelve rules for reporting results: which mean fits which quantity, confidence intervals for nondeterministic data, not assuming normality, and documenting every varying factor.
- [Stabilizer (Charlie Curtsinger and Emery Berger)](https://github.com/ccurtsinger/stabilizer) — Compiler transformation and runtime that randomize code, stack, and heap placement so layout effects become random noise that statistics can absorb.
- Variance-reduction checklists: [Benchmarking tips (LLVM)](https://llvm.org/docs/Benchmarking.html) · [Google Benchmark: reducing variance](https://github.com/google/benchmark/blob/main/docs/reducing_variance.md) · [pyperf: tune the system](https://pyperf.readthedocs.io/en/latest/system.html) — CPU frequency governor, turbo boost, SMT, core pinning, and address-space randomization, for C++ and Python.
- Comparing two runs with a significance test: [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat) for Go and [compare.py in Google Benchmark tools](https://github.com/google/benchmark/blob/main/docs/tools.md) for C++ (which applies a U test across repetitions).

**Regression detection on noisy results**
- [Change Point Detection in Software Performance Testing (Daly et al., MongoDB, ICPE 2020)](https://arxiv.org/abs/2003.00584) — Replacing thresholds and eyeballing time-series graphs with E-Divisive means change-point detection, which cut false positives and found smaller regressions sooner.
- [Creating a Virtuous Cycle in Performance Testing at MongoDB (David Daly)](https://arxiv.org/abs/2101.10231) — How the performance-test environment, noise reduction, and triage process were improved together so regressions stop shipping.
- [Apache Otava](https://otava.apache.org/) ([repository](https://github.com/apache/otava)) — Open-source change-point detection for continuous performance engineering over CSV, PostgreSQL, BigQuery, and Graphite data; the old DataStax Labs Hunter repository redirects here.
- Per-commit tracking tools (Bencher, github-action-benchmark, CodSpeed) are in [section 7](#7-language-level-profilers-and-microbenchmarking).

**JIT, GC, and warmup**
- [Virtual Machine Warmup Blows Hot and Cold (Barrett, Bolz-Tereick, Killick, Mount, Tratt; OOPSLA 2017)](https://arxiv.org/abs/1602.00602) — Changepoint analysis of benchmarks on several VMs found that at most 43.5 percent of VM and benchmark pairs consistently reach a steady state of peak performance, so "discard the first N iterations" is not a safe rule.
- [Java Warmup (Brendan Gregg)](https://www.brendangregg.com/blog/2016-09-28/java-warmup.html) — Flame graphs of a JVM warming up, showing interpreter, JIT compiler, and GC time before steady state.
- [JMH samples](https://github.com/openjdk/jmh/tree/master/jmh-samples/src/main/java/org/openjdk/jmh/samples) and [Nanotrusting the Nanotime](https://shipilev.net/blog/2014/nanotrusting-nanotime/) — Forking, warmup iterations, and timer costs, covered in [section 7](#7-language-level-profilers-and-microbenchmarking).
- [Project Leyden](https://openjdk.org/projects/leyden/) and [Project CRaC](https://openjdk.org/projects/crac/) — OpenJDK efforts to shorten JVM startup and warmup through ahead-of-time caches and checkpoint/restore; they change which warmup behavior a benchmark should expect.
- [Runtime configuration options for compilation (.NET)](https://learn.microsoft.com/en-us/dotnet/core/runtime-config/compilation) — Tiered compilation and tiered PGO settings, the .NET equivalent of JIT warmup that affects early-iteration timings.
- Garbage-collector stalls measured outside the application (jHiccup) and the HdrHistogram recording model are in [section 1](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws); collector tuning guides for the JVM and Go are in [section 7](#7-language-level-profilers-and-microbenchmarking).

**Noisy neighbors and cloud variance**
- [Noisy Neighbor Detection with eBPF (Netflix TechBlog)](https://netflixtechblog.com/noisy-neighbor-detection-with-ebpf-64b1f4b3bbdd) — Separating an application problem from contention on a shared host by measuring scheduler run-queue latency per container with eBPF and attributing each preemption to the neighbor that caused it.
- [Noisy Neighbor antipattern (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor) — How one tenant's resource use degrades another's, how to detect it, and how to mitigate it.
- [Patterns in the Chaos: a Study of Performance Variation and Predictability in Public IaaS Clouds (Leitner and Cito)](https://arxiv.org/abs/1411.2429) — Literature review plus experiments on EC2 and Google Compute Engine finding that multi-tenancy has a dramatic effect on performance and predictability.
- [The container throttling problem (Dan Luu)](https://danluu.com/cgroup-throttling/) — How CPU quota throttling makes containers fall over at moderate reserved-CPU utilization and what that does to tail latency.
- [Burstable performance instances (Amazon EC2)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-performance-instances.html) — CPU credits and baseline utilization: a benchmark on a T-family instance can look fast until the credits run out.
- [AWS EC2 Virtualization 2017: Introducing Nitro (Brendan Gregg)](https://www.brendangregg.com/blog/2017-11-29/aws-ec2-virtualization-2017.html) — How the virtualization generation (Xen versus Nitro) shows up in measured overhead.
- [Control Group v2 (Linux kernel docs)](https://docs.kernel.org/admin-guide/cgroup-v2.html) — CPU, memory, and I/O controllers and the per-cgroup pressure files used to isolate and observe tenants.
- [User Interface for Resource Control feature (resctrl) (Linux kernel docs)](https://docs.kernel.org/filesystems/resctrl.html) — Hardware partitioning of last-level cache and memory bandwidth (Intel RDT and equivalents), the isolation tool for noise that CPU limits cannot stop.
- [Control CPU Management Policies on the Node (Kubernetes)](https://kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/) — The static policy that gives Guaranteed pods exclusive cores to cut CPU interference.

**Capacity planning methods**
- [Introducing Non-Abstract Large System Design (SRE workbook, ch. 12)](https://sre.google/workbook/non-abstract-design/) — Worked method for turning QPS, data size, and latency targets into concrete resource counts, iterating from one machine to a distributed design.
- [Software Engineering in SRE (SRE book, ch. 18)](https://sre.google/sre-book/software-engineering-in-sre/) — Includes the Auxon case study: a tool built within Google SRE to automate capacity planning for production services.
- [Managing Load (SRE workbook, ch. 11)](https://sre.google/workbook/managing-load/) — Autoscaling, load shedding, and capacity decisions across a global service.
- [Guerrilla Capacity Planning (Neil Gunther)](https://www.perfdynamics.com/iBook/gcap.html) — Book page for a tactical capacity-management method that combines measured data with simple queueing and Universal Scalability Law models.
- [Architecture strategies for capacity planning (Azure Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/capacity-planning) — Turning measured limits and forecasts into a capacity plan.
- [About Pool Sizing (HikariCP)](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing) — Why a small connection pool often beats a large one, and how to size pools from measured concurrency rather than user counts.
- Plan to the knee of the latency curve rather than to 100 percent utilization: see [Latency Sneaks Up On You and Little's Law in section 1](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws) and the breakpoint-test guidance in [section 2](#2-performance-test-types).
- **[AI]** Capacity planning for LLM serving (tokens per second per GPU, KV-cache memory, concurrency) is in [section 11](#11-llm-inference-performance-and-gpu-profiling).

**Forecasting and autoscaling**
- [Scryer: Netflix's Predictive Auto Scaling Engine](https://netflixtechblog.com/scryer-netflixs-predictive-auto-scaling-engine-a3f8fc922270) — Forecasting request demand to provision instances ahead of load, complementing reactive autoscaling (2013).
- [Autopilot: Workload Autoscaling at Google Scale (EuroSys 2020)](https://research.google/pubs/autopilot-workload-autoscaling-at-google-scale/) — Automatically setting resource limits and replica counts from usage history to cut slack without causing more out-of-memory kills.
- [Predictive scaling for Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html) — Forecasting recurring demand from history so capacity is added before the traffic arrives.
- [Prometheus query functions: predict_linear()](https://prometheus.io/docs/prometheus/latest/querying/functions/#predict_linear) — Linear extrapolation of a gauge, the basis of "disk fills in four hours" capacity alerts.
- [Prophet](https://meta.github.io/prophet/) ([repository](https://github.com/meta/prophet)) — Time-series forecasting library that handles seasonality and holidays, widely used for traffic and capacity forecasts.
- Kubernetes autoscalers (HPA, KEDA, VPA) are in [section 10](#10-production-overload-chaos-cloud-and-kubernetes).

**Video**
- [Benchmarking: You're Doing It Wrong](https://www.youtube.com/watch?v=XmImGiVuJno) (Aysylu Greenberg, Strange Loop 2014, 35 min) — Examples of bad benchmarks, the biases behind them, and how to set up benchmarks whose results can be trusted ([talk page](https://www.thestrangeloop.com/2014/benchmarking-youre-doing-it-wrong.html)).
- [Virtual Machine Warmup Blows Hot and Cold](https://www.youtube.com/watch?v=LgCHAU8ZB00) (Laurence Tratt, SPLASH 2017, 17 min) — The warmup paper presented: why steady-state peak performance is often never reached.
- [Capacity Planning in Four Parts: Telling the Future without a Crystal Ball](https://www.youtube.com/watch?v=fHWvYILfRxA) (Evan Smith, Hosted Graphite, SREcon18 Europe, 35 min) — Four steps from monitoring what exists to a proactive plan, including how to enforce the plan and when to revisit it ([talk page](https://www.usenix.org/conference/srecon18europe/presentation/smith)).
- ["Capacity Prediction" instead of "Capacity Planning"](https://www.youtube.com/watch?v=9ool1BQybaE) (Rick Boone, Uber, SREcon18 Americas, 21 min) — Modeling each service's resource use as a function of business metrics such as trips and drivers online, then forecasting hardware needs ([talk page](https://www.usenix.org/conference/srecon18americas/presentation/boone)).

---

### 9. Datastore, network, web, and messaging performance

**SQL and PostgreSQL**
- [Performance Tips (PostgreSQL documentation, chapter 14)](https://www.postgresql.org/docs/current/performance-tips.html) — The official starting point: reading EXPLAIN output, the planner statistics that estimates depend on, bulk-loading advice, and non-durable settings for throwaway workloads.
- [Using EXPLAIN (PostgreSQL)](https://www.postgresql.org/docs/current/using-explain.html) — Plan nodes, cost and row estimates, and the timing and buffer counts that EXPLAIN ANALYZE adds.
- [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html) — Per-statement call counts and planning and execution time, the usual first view of which queries cost the most.
- [The Cumulative Statistics System (PostgreSQL)](https://www.postgresql.org/docs/current/monitoring-stats.html) — The `pg_stat_*` views for tables, indexes, I/O, and replication.
- [auto_explain](https://www.postgresql.org/docs/current/auto-explain.html) — Logs the execution plans of slow statements automatically, so the plan that actually ran in production is on record.
- [pgbench](https://www.postgresql.org/docs/current/pgbench.html) — The bundled benchmark client: a TPC-B-like default scenario plus custom scripts for replaying your own queries.
- [Resource Consumption](https://www.postgresql.org/docs/current/runtime-config-resource.html) and [Query Planning](https://www.postgresql.org/docs/current/runtime-config-query.html) — The configuration chapters for memory, background writer, and planner cost settings.
- [Performance Optimization (PostgreSQL wiki)](https://wiki.postgresql.org/wiki/Performance_Optimization) — Community index of tuning guides, slow-query advice, and monitoring tools.
- [Use The Index, Luke](https://use-the-index-luke.com/) — Free SQL indexing and tuning book covering Oracle, MySQL, PostgreSQL, and SQL Server; the fundamentals apply to every relational database.
- [explain.depesz.com](https://explain.depesz.com/) and [explain.dalibo.com](https://explain.dalibo.com/) — Paste an EXPLAIN ANALYZE plan and get a readable, annotated view that points at the slow nodes.
- [PgBouncer](https://www.pgbouncer.org/) — Lightweight connection pooler for PostgreSQL; application-side pool sizing (HikariCP) is covered in [section 8](#8-benchmarking-pitfalls-and-capacity-planning).

**MySQL**
- [Optimization (MySQL 8.4 Reference Manual, chapter 10)](https://dev.mysql.com/doc/refman/8.4/en/optimization.html) — Official chapter on tuning SQL statements, indexes, InnoDB, buffering and caching, locking, and the server, ending with measuring performance.
- [EXPLAIN Statement (MySQL 8.4)](https://dev.mysql.com/doc/refman/8.4/en/explain.html) — Reading execution plans, including the timed EXPLAIN ANALYZE form.
- [MySQL Performance Schema (MySQL 8.4)](https://dev.mysql.com/doc/refman/8.4/en/performance-schema.html) — Built-in instrumentation of statements, waits, locks, and memory, queried with SQL.
- [mysqlslap](https://dev.mysql.com/doc/refman/8.4/en/mysqlslap.html) — The bundled load-emulation client for simulating concurrent clients.
- [sysbench](https://github.com/akopytov/sysbench) — Scriptable database and system benchmark with OLTP workloads plus CPU, memory, and file I/O tests; the last release is 1.0.20 (2020).
- [sysbench-tpcc (Percona Lab)](https://github.com/Percona-Lab/sysbench-tpcc) — Sysbench scripts that generate a TPC-C-like workload for MySQL and PostgreSQL.
- [Percona Toolkit](https://docs.percona.com/percona-toolkit/) — Command-line tools for MySQL diagnosis; [pt-query-digest](https://docs.percona.com/percona-toolkit/pt-query-digest.html) ranks the queries in a log by the time they consume.

**Redis**
- [Redis benchmark](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/) — Using the bundled `redis-benchmark` tool, and the pipelining, client-count, and payload-size effects that decide whether the numbers mean anything.
- [Diagnosing latency issues (Redis)](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/) — Baseline host latency, slow commands, fork and persistence stalls, swapping, and the built-in latency monitor.

**Search, NoSQL, and general database benchmarks**
- [Rally](https://esrally.readthedocs.io/en/stable/) ([repository](https://github.com/elastic/rally)) — Macrobenchmarking framework for Elasticsearch: replayable workloads, telemetry, and comparison between runs (docs are for 2.13.0).
- [YCSB (Yahoo! Cloud Serving Benchmark)](https://github.com/brianfrankcooper/YCSB) — The standard core workloads for key-value and NoSQL stores, with bindings for many databases; the last release is 0.17.0 (2019). [go-ycsb](https://github.com/pingcap/go-ycsb) is a Go port.
- [TPC](https://www.tpc.org/) — The consortium behind the audited transaction-processing and analytics benchmarks; the [TPC-C homepage](https://www.tpc.org/tpcc/) describes the order-entry OLTP workload that most open-source tools imitate.
- [HammerDB](https://www.hammerdb.com/) ([repository](https://github.com/TPC-Council/HammerDB)) — Open-source database benchmark with OLTP and analytic workloads derived from the TPC-C and TPC-H specifications.
- [BenchBase](https://github.com/cmu-db/benchbase) — Multi-DBMS SQL benchmarking framework over JDBC with TPC-C, YCSB, and other workloads.
- Connection-pool sizing and the knee of the throughput curve apply to every database: see [section 8](#8-benchmarking-pitfalls-and-capacity-planning) and [section 1](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws).

**Vector search and retrieval (RAG) performance**
- **[AI]** [ANN-Benchmarks](https://ann-benchmarks.com/) ([repository](https://github.com/erikbern/ann-benchmarks), [paper](https://arxiv.org/abs/1807.05614)) — Benchmarking environment for approximate nearest-neighbor algorithms; the plots show recall against queries per second, with index size and build time on drill-down.
- **[AI]** [Big ANN Benchmarks](https://github.com/harsha-simhadri/big-ann-benchmarks) — Framework for evaluating nearest-neighbor search on billion-scale datasets.
- **[AI]** [VectorDBBench](https://github.com/zilliztech/VectorDBBench) — Open-source benchmark tool for vector databases, from the Zilliz organization.
- **[AI]** [vector-db-benchmark (Qdrant)](https://github.com/qdrant/vector-db-benchmark) — Framework for benchmarking vector search engines. The vendor-published result pages ([Qdrant](https://qdrant.tech/benchmarks/) and [Weaviate](https://docs.weaviate.io/weaviate/benchmarks)) are useful for methodology, but the numbers are vendor-run, so rerun on your own vectors, filters, and recall target.
- **[AI]** [Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs (HNSW paper)](https://arxiv.org/abs/1603.09320) — The algorithm behind most vector indexes, and the source of the `M` and `ef` parameters that trade recall for speed.
- **[AI]** [Guidelines to choose an index (Faiss wiki)](https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index) and [Indexing 1M vectors](https://github.com/facebookresearch/faiss/wiki/Indexing-1M-vectors) — Memory, speed, and accuracy tradeoffs among flat, IVF, HNSW, and compressed indexes.
- **[AI]** [pgvector](https://github.com/pgvector/pgvector) — Vector similarity search inside Postgres; the README covers HNSW and IVFFlat indexes and the query-time settings that trade recall for latency.
- **[AI]** [Nearest Neighbor Indexes for Similarity Search (Pinecone)](https://www.pinecone.io/learn/series/faiss/vector-indexes/) — Vendor tutorial on index families and their latency, memory, and recall tradeoffs.

**Kafka and messaging**
- [Design (Apache Kafka 4.4 documentation)](https://kafka.apache.org/44/design/design/) — Official chapter on why the log-based design is fast: persistence and the filesystem, end-to-end batch compression, producer and consumer behavior, delivery semantics, replication, and quotas. The tuning references that go with it are [Hardware and OS](https://kafka.apache.org/44/operations/hardware-and-os/), [Monitoring](https://kafka.apache.org/44/operations/monitoring/), and the [broker](https://kafka.apache.org/44/configuration/broker-configs/), [producer](https://kafka.apache.org/44/configuration/producer-configs/), and [consumer](https://kafka.apache.org/44/configuration/consumer-configs/) configuration pages; the [introduction](https://kafka.apache.org/intro/) is the unversioned entry point, because `kafka.apache.org/documentation/` is now only a JavaScript redirect stub.
- [Benchmarking Apache Kafka: 2 Million Writes Per Second (On Three Cheap Machines)](https://engineering.linkedin.com/kafka/benchmarking-apache-kafka-2-million-writes-second-three-cheap-machines) — Jay Kreps (LinkedIn Engineering, 2014) on how producer count, replication, and consumers change throughput on commodity machines.
- [How to Choose the Number of Topics/Partitions in a Kafka Cluster? (Confluent)](https://www.confluent.io/blog/how-choose-number-topics-partitions-kafka-cluster/) — A partition is the unit of parallelism: simple throughput formulas for sizing a self-managed cluster, with a banner pointing to newer posts on ZooKeeper-free Kafka and 200K partitions per cluster.
- [ProducerPerformance.java (Apache Kafka source)](https://github.com/apache/kafka/blob/trunk/tools/src/main/java/org/apache/kafka/tools/ProducerPerformance.java) — Source of the bundled producer performance test; reading it shows exactly what the reported numbers measure.
- [RabbitMQ PerfTest](https://rabbitmq.github.io/rabbitmq-perf-test/stable/htmlsingle/) ([repository](https://github.com/rabbitmq/rabbitmq-perf-test)) — Load-testing tool for RabbitMQ with configurable producers, consumers, message sizes, and rates.
- [OpenMessaging Benchmark Framework](https://github.com/openmessaging/benchmark) — Vendor-neutral messaging benchmark with drivers for Kafka, NATS, ActiveMQ Artemis, and others, plus Kubernetes deployment files.
- Overload behavior, backpressure, and metastable failure in queues and consumers are in [section 10](#10-production-overload-chaos-cloud-and-kubernetes).

**Network**
- [iperf3](https://software.es.net/iperf/) ([repository](https://github.com/esnet/iperf)) — The standard TCP, UDP, and SCTP throughput tester; the docs are for 3.22.1.
- [netperf](https://github.com/HewlettPackard/netperf) — Benchmark for bulk transfer and request/response performance over TCP and UDP.
- [Linux network performance parameters](https://github.com/leandromoreira/linux-network-performance-parameters) — Diagram-driven map of where the network sysctl variables sit in the Linux receive and transmit flow.
- [Scaling in the Linux Networking Stack (kernel docs)](https://docs.kernel.org/networking/scaling.html) — RSS, RPS, RFS, accelerated RFS, and XPS: spreading packet processing across queues and CPUs.
- [tc-netem(8)](https://man7.org/linux/man-pages/man8/tc-netem.8.html) — The Linux network emulator: injects delay, jitter, loss, duplication, and reordering so tests can run under realistic network conditions.
- [High Performance Browser Networking (Ilya Grigorik)](https://hpbn.co/) — Free online book on TCP, TLS, HTTP, WebSocket, WebRTC, and mobile radios, built around latency and bandwidth.
- [How to receive a million packets per second (Cloudflare)](https://blog.cloudflare.com/how-to-receive-a-million-packets/) — What it takes to receive one million UDP packets per second on Linux, one bottleneck at a time.
- [The story of one latency spike (Cloudflare)](https://blog.cloudflare.com/the-story-of-one-latency-spike/) — A customer-reported 30-second slow response that application monitoring never saw, chased down to the kernel; a model of system-level debugging.
- [Optimizing web servers for high throughput and low latency (Dropbox)](https://dropbox.tech/infrastructure/optimizing-web-servers-for-high-throughput-and-low-latency) — Alexey Ivanov's NGINX edge tuning, from drivers and interrupts through TCP/IP to the application.
- [Serving 100 Gbps from an Open Connect Appliance (Netflix)](https://netflixtechblog.com/serving-100-gbps-from-an-open-connect-appliance-cdb51dda3b99) — Drew Gallatin on hunting the CPU and memory bottlenecks that stood between a FreeBSD NVMe appliance and 100GbE line rate.
- gRPC and HTTP/2 load generators (ghz, h2load, the gRPC benchmarking guide) are in [section 5](#5-load-testing-tools); network fault injection (Toxiproxy) is in [section 10](#10-production-overload-chaos-cloud-and-kubernetes); BPF TCP tools (tcpretrans, tcpconnect) are in [section 6](#6-system-profilers-perf-ebpf-continuous-profiling-viewers-and-gpu-flame-graphs).

**Web and browser**
- [Web Vitals (web.dev)](https://web.dev/articles/vitals) — Google's user-centric metrics (LCP, INP, CLS) and the thresholds that count as good.
- [Interaction to Next Paint (INP)](https://web.dev/articles/inp) — The responsiveness metric that replaced First Input Delay as a Core Web Vital, and how to measure and improve it.
- [Learn Performance (web.dev)](https://web.dev/learn/performance) — Free course for newcomers to web performance, from why speed matters through the techniques for improving it.
- [Analyze runtime performance (Chrome DevTools)](https://developer.chrome.com/docs/devtools/performance) — Recording and reading the Performance panel: main-thread flame chart, long tasks, and frame timing.
- [Web performance (MDN)](https://developer.mozilla.org/en-US/docs/Web/Performance) — Reference hub for performance concepts and the [Performance APIs](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API) used to measure in the browser.
- [Introduction to Lighthouse](https://developer.chrome.com/docs/lighthouse/overview) ([repository](https://github.com/GoogleChrome/lighthouse)) — Lab audits for performance, accessibility, and best practices; [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) runs it on every commit and fails the build on regressions.
- [sitespeed.io](https://www.sitespeed.io/documentation/sitespeed.io/) ([repository](https://github.com/sitespeedio/sitespeed.io)) — Open-source toolbox for synthetic web performance testing and monitoring; the docs are for version 44.
- [Overview of CrUX (Chrome UX Report)](https://developer.chrome.com/docs/crux) — The public dataset of real-user Chrome field data behind the Web Vitals program; compare it against lab numbers.
- [web-vitals (library)](https://github.com/GoogleChrome/web-vitals) — JavaScript library for collecting the Web Vitals from real users in production.
- [PageSpeed Insights](https://pagespeed.web.dev/) — Runs Lighthouse and shows CrUX field data for the same URL side by side.
- [WebPageTest](https://www.webpagetest.org/) _(verify)_ — Multi-location, multi-device synthetic testing with filmstrips and waterfalls; the site returned a bot-protection page to automated checks.

**Storage and CPU/system benchmarks**
- [fio documentation](https://fio.readthedocs.io/en/latest/) ([repository](https://github.com/axboe/fio)) — The standard flexible I/O tester: job files, I/O engines, queue depths, and latency percentiles for block and file workloads.
- [stress-ng](https://github.com/ColinIanKing/stress-ng) — Stress tester with hundreds of selectable CPU, memory, I/O, and kernel stressors, useful for reproducing contention while another workload is measured.
- [STREAM: Sustainable Memory Bandwidth in High Performance Computers (John McCalpin)](https://www.cs.virginia.edu/stream/) — The reference memory-bandwidth benchmark, with source code and published results.
- [Phoronix Test Suite](https://www.phoronix-test-suite.com/) — Open-source automated benchmarking platform with hundreds of test profiles for repeatable comparisons.
- [SPEC CPU 2026](https://www.spec.org/cpu2026/) — The licensed industry-standard suite for CPU, memory subsystem, and compiler performance; it succeeds [SPEC CPU 2017](https://www.spec.org/cpu2017/), which the page marks as retired from November 2026.
- Disk and block-layer observation tools (iostat, biolatency) are in [section 6](#6-system-profilers-perf-ebpf-continuous-profiling-viewers-and-gpu-flame-graphs); sysbench file I/O and CPU tests are under MySQL above.

**Video**
- [A beginners guide to EXPLAIN ANALYZE](https://www.youtube.com/watch?v=31EmOKBP1PY) (Michael Christofides, Tiger Data, 2021, 30 min) — Reading a PostgreSQL query plan and finding the node that matters.
- [Optimizing Kafka Performance with Automated Benchmarks](https://www.youtube.com/watch?v=q8tnOUsL-e8) (Kalpesh Deo, One2N, 2025, 27 min) — Making Kafka performance measurement repeatable by automating the benchmark runs.
- [Bandwidth, latency, and radio performance: Crash course on web performance](https://www.youtube.com/watch?v=7gtf47D_bu0) (Ilya Grigorik, Fluent 2013, 38 min) — The network half of a web performance crash course: how bandwidth, latency, and mobile radio behavior shape page load.

---

### 10. Production, overload, chaos, cloud, and Kubernetes

**Overload, load shedding, retries, and load balancing**
- [Handling Overload (SRE book, ch. 21)](https://sre.google/sre-book/handling-overload/) — Why queries per second is a poor capacity unit, plus per-client quotas, client-side throttling, request criticality, and what a server should return when it is overloaded.
- [Addressing Cascading Failures (SRE book, ch. 22)](https://sre.google/sre-book/addressing-cascading-failures/) — How overload, resource exhaustion, and retry amplification spread across tiers, and the defenses: load shedding, graceful degradation, retry limits, and testing until failure.
- [Using load shedding to avoid overload (David Yanacek, Amazon Builders' Library)](https://builder.aws.com/content/3Eun1EEyX6p2e3VYNyRLSJzLuMV/using-load-shedding-to-avoid-overload) — Rejecting excess work early so a service keeps serving the requests it can handle.
- [Timeouts, retries, and backoff with jitter (Marc Brooker, Amazon Builders' Library)](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter) — Why retries need budgets, how to pick timeouts, and how jitter keeps retries from synchronizing.
- [Exponential Backoff And Jitter (AWS Architecture Blog)](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) — Simulated comparison of backoff strategies under contention, showing why jittered backoff completes the same work with fewer calls.
- More Amazon Builders' Library articles on the same problem: [Avoiding insurmountable queue backlogs](https://builder.aws.com/content/3EuRcgkTP1MI0c7zM8W6HL3WIqA/avoiding-insurmountable-queue-backlogs) · [Fairness in multi-tenant systems](https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems) · [Workload isolation using shuffle-sharding](https://builder.aws.com/content/3F06NpJ8YeoIGP8VHTw4n81pFn8/workload-isolation-using-shuffle-sharding) · [Using dependency isolation to contain concurrency overload](https://builder.aws.com/content/3EuxuD6bWtQ6gEp9FaKQfd3Z2AM/using-dependency-isolation-to-contain-concurrency-overload) · [Avoiding overload by putting the smaller service in control](https://builder.aws.com/content/3EukISjbJAGNdrxjKaN6RG0wlHG/avoiding-overload-in-distributed-systems-by-putting-the-smaller-service-in-control) · [Avoiding fallback in distributed systems](https://builder.aws.com/content/3EuS9Sakq7L3VLQIF3qzfMfke1Y/avoiding-fallback-in-distributed-systems) · [Reliability, constant work, and a good cup of coffee (Colm MacCárthaigh)](https://builder.aws.com/content/3F05oqNtNUWxHJ5r6L6I2HrH4rI/reliability-constant-work-and-a-good-cup-of-coffee) — Backpressure, tenant isolation, and constant-work designs; the [Builders' Library index](https://builder.aws.com/learn/topics/builders-library) lists the rest.
- [Instrumenting distributed systems for operational visibility](https://builder.aws.com/content/3EuxPBdIiiUhB5IK47p3O3fxhy7/instrumenting-distributed-systems-for-operational-visibility) and [Building dashboards for operational visibility](https://builder.aws.com/content/3Ev2iw3R3ahQOM8BT4OUR0WP51z/building-dashboards-for-operational-visibility) — What to measure per request and how to lay it out so latency and error problems show up before customers report them.
- [concurrency-limits (Netflix)](https://github.com/Netflix/concurrency-limits) — Java library that adapts a service's concurrency limit automatically using ideas from TCP congestion control.
- [Circuit Breaker (Martin Fowler)](https://martinfowler.com/bliki/CircuitBreaker.html) — The pattern that stops calls to a failing dependency so it can recover.
- [Load Balancing at the Frontend (SRE book, ch. 19)](https://sre.google/sre-book/load-balancing-frontend/) and [Load Balancing in the Datacenter (SRE book, ch. 20)](https://sre.google/sre-book/load-balancing-datacenter/) — DNS and virtual-IP balancing, then subsetting and weighted round robin to spread load evenly.
- Capacity decisions and load shedding at global scale are in [Managing Load (SRE workbook, ch. 11)](https://sre.google/workbook/managing-load/), listed with the capacity-planning material in [section 8](#8-benchmarking-pitfalls-and-capacity-planning). Canaries, shadow traffic, and testing in production are in [section 3](#3-methodology-slos-workload-models-baselines-and-where-to-test).

**Metastable failures and retry storms**
- [Metastable Failures in Distributed Systems (Bronson, Aghayev, Charapko, and Zhu; HotOS '21, PDF)](https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf) — Defines the failure mode in which a trigger pushes a system into a bad state that a feedback loop (retries, cache misses, queues) then sustains after the trigger is gone.
- [Metastable Failures in the Wild (Huang et al., OSDI '22)](https://www.usenix.org/conference/osdi22/presentation/huang-lexiang) — Study of 22 metastable failures from 11 organizations; the abstract reports that at least 4 of 15 major AWS outages in a decade involved them.
- [Retry Storm antipattern (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/retry-storm/) — How aggressive retries turn a transient fault into an outage, and how to detect and fix it.
- Brooker's explainer, [Metastability and Distributed Systems](https://brooker.co.za/blog/2021/05/24/metastable.html), is in [section 1](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws); the load-test shapes that expose these loops (spike, soak, and breakpoint) are in [section 2](#2-performance-test-types).

**Cloud application antipatterns and resilience patterns (Azure Architecture Center)**
- [Performance testing and antipatterns for cloud applications](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/) — Catalog of common practices that cause scalability problems under pressure, each page covering how to detect the problem and how to fix it.
- Antipatterns: [Busy Database](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/busy-database/) · [Busy Front End](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/busy-front-end/) · [Chatty I/O](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/chatty-io/) · [Extraneous Fetching](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/extraneous-fetching/) · [Improper Instantiation](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/improper-instantiation/) · [Monolithic Persistence](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/monolithic-persistence/) · [No-Caching](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/no-caching/) · [Synchronous I/O](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/synchronous-io/) · [Noisy Neighbor](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor).
- Patterns that address them: [Queue-Based Load Leveling](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling) · [Throttling](https://learn.microsoft.com/en-us/azure/architecture/patterns/throttling) · [Rate Limiting](https://learn.microsoft.com/en-us/azure/architecture/patterns/rate-limiting-pattern) · [Bulkhead](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead) · [Cache-Aside](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) · [Retry](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Circuit Breaker](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker).

**Cloud instance, network, and storage performance**
- [AWS re:Invent 2017: How Netflix Tunes EC2 (Brendan Gregg)](https://www.brendangregg.com/blog/2017-12-31/reinvent-netflix-ec2-tuning.html) — The author's page for the talk, with the [slides (PDF)](https://www.brendangregg.com/Slides/AWSreInvent2017_performance_tuning_EC2.pdf) and the kernel tunables Netflix used; the page warns they were developed in late 2017 for Ubuntu Xenial on EC2, so read them as examples of what to examine, not settings to copy.
- [Amazon EC2 instance network bandwidth](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-network-bandwidth.html) · [Improve network latency for Linux based EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ena-improve-network-latency-linux.html) · [Enhanced networking with ENA](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/enhanced-networking-ena.html) · [Placement groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html) — Per-flow and aggregate bandwidth limits, and the settings and placement that reduce latency.
- [Amazon EBS I/O characteristics and monitoring](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-io-characteristics.html) and [EBS-optimized instance types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-optimized.html) — IOPS, throughput, and queue-length behavior, and the instance-level ceiling that can cap a fast volume.
- [Benchmark your application on Azure Disk Storage](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-benchmarks) · [Optimize network throughput for Azure virtual machines](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-optimize-network-bandwidth) — Measuring disk limits with realistic I/O patterns and tuning VM network throughput.
- [Persistent Disk performance overview (Compute Engine)](https://docs.cloud.google.com/compute/docs/disks/performance) · [Network bandwidth (Compute Engine)](https://docs.cloud.google.com/compute/docs/network-bandwidth) — How disk and network limits scale with size and machine type on Google Cloud.
- [What is AWS Compute Optimizer?](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html) and [What is AWS X-Ray?](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) — Right-sizing recommendations from measured utilization, and request tracing for finding slow segments in a distributed call path.
- Burstable-credit behavior and virtualization overhead are in the noisy-neighbor material in [section 8](#8-benchmarking-pitfalls-and-capacity-planning); cloud Well-Architected performance guidance is in [section 3](#3-methodology-slos-workload-models-baselines-and-where-to-test).

**Chaos engineering and fault injection**
- [Principles of Chaos Engineering](https://principlesofchaos.org/) — The community definition: form a steady-state hypothesis, vary real-world events, run experiments in production, automate them, and limit the blast radius.
- [The Netflix Simian Army](https://netflixtechblog.com/the-netflix-simian-army-16e57fbab116) — The original Chaos Monkey family and the reasoning behind failing instances on purpose.
- [Chaos Mesh](https://chaos-mesh.org/docs/) — Chaos engineering platform for Kubernetes: pod, network, I/O, and time faults declared as custom resources.
- [LitmusChaos](https://litmuschaos.io/) — Open-source chaos engineering platform for Kubernetes with a library of experiments.
- [Toxiproxy (Shopify)](https://github.com/Shopify/toxiproxy) — TCP proxy that adds latency, bandwidth limits, timeouts, and resets between a service and its dependency, for resilience tests in CI.
- [What is AWS Fault Injection Service?](https://docs.aws.amazon.com/fis/latest/userguide/what-is.html) and [What is Azure Chaos Studio?](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-overview) — Managed fault-injection services on each cloud, run as controlled experiments against your own resources.
- Fault-injection proxies and network emulation for load tests (tc-netem, Toxiproxy) are also in [section 9](#9-datastore-network-web-and-messaging-performance).

**Kubernetes performance, scaling, and resource management**
- [ClusterLoader2 (kubernetes/perf-tests)](https://github.com/kubernetes/perf-tests/tree/master/clusterloader2) ([repository root](https://github.com/kubernetes/perf-tests)) — The "bring your own YAML" load-testing tool that is the official Kubernetes scalability and performance framework: declare the pod, service, and DaemonSet counts and rates, and it reports the measurements.
- [Kubernetes scalability and performance SLIs/SLOs](https://github.com/kubernetes/community/blob/main/sig-scalability/slos/slos.md) — The performance guarantees the project defines and measures, a worked example of SLIs and SLOs for an infrastructure system.
- [SIG Scalability](https://github.com/kubernetes/community/tree/main/sig-scalability) — The special interest group that owns the scale tests and the [performance dashboard](https://perf-dash.k8s.io/) tracking results over time.
- [Considerations for large clusters (Kubernetes)](https://kubernetes.io/docs/setup/best-practices/cluster-large/) — Supported limits on nodes, pods, and containers and the quota, control-plane, and add-on resource advice for scaling past them.
- [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) — Requests and limits, and how they translate into scheduling, CPU throttling, and out-of-memory kills.
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) · [KEDA](https://keda.sh/docs/) · [Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler) — Scaling on CPU and custom metrics, event-driven scaling (KEDA docs are versioned), and recommending or applying resource requests.
- CPU manager policies and cgroup throttling are in [section 8](#8-benchmarking-pitfalls-and-capacity-planning); pressure-stall information is in [section 4](#4-analysis-methods-use-red-golden-signals-and-flame-graphs); k6-operator for distributed in-cluster load tests is in [section 5](#5-load-testing-tools).

**Video**
- [Linux Container Performance Analysis](https://www.youtube.com/watch?v=NYLXZ58EboM) (Brendan Gregg, LISA17, 43 min) — Finding bottlenecks in the host or container configuration, profiling inside containers, and telling noisy neighbors apart from real application problems ([talk page](https://www.usenix.org/conference/lisa17/conference-program/presentation/gregg)).
- [How Netflix Tunes Amazon EC2 Instances for Performance](https://www.youtube.com/watch?v=89fYOo1V2pA) (Brendan Gregg, AWS re:Invent 2017 CMP325, 57 min) — What the Netflix performance and operating-systems team owns (the base image, kernel tuning, profilers, and self-service tools such as Vector) and how it tunes EC2 instances.
- [Principles of Chaos Engineering](https://www.youtube.com/watch?v=yi0Hxy9VRCc) (Casey Rosenthal, Netflix, SREcon17 Americas, 53 min) — Chaos engineering as an empirical practice that surfaces the chaos already inherent in large systems ([talk page](https://www.usenix.org/conference/srecon17americas/program/presentation/rosenthal)).
- [Metastable Failures in the Wild](https://www.youtube.com/watch?v=8iMlUcmyHAc) (OSDI '22, 16 min) — The OSDI presentation of the study of metastable failures in production systems.
- [We're Still Down: A Metastable Failure Tale](https://www.youtube.com/watch?v=5ksTcC3uSUE) (Kyle Lexmond, SREcon23 Americas, 25 min) — A globally distributed CDN metastable failure, and the unorthodox fix that made recovery possible ([talk page](https://www.usenix.org/conference/srecon23americas/presentation/lexmond)).
- [What Happens in Kubernetes SIG Scalability: Intro + DeepDive](https://www.youtube.com/watch?v=QxeklaQkgUY) (Wojciech Tyczyński, Google, CNCF, 2026, 33 min) — How the scalability group tests, measures, and improves Kubernetes at large scale.

---

### 11. LLM inference performance and GPU profiling

Every bullet in this section is **[AI]**-specific, so the whole section can be skipped when LLM serving and GPU work are out of scope. The method from the earlier sections still applies (percentiles, a realistic workload, ramping to the knee, profiling before tuning); what changes is that the unit of work is the token and the usual limits are GPU memory bandwidth and KV-cache capacity.

**Metrics and benchmarking fundamentals**
- **[AI]** [LLM Inference Benchmarking: Fundamental Concepts (NVIDIA Technical Blog)](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts/) — Defines time to first token, end-to-end latency, inter-token latency, and throughput, shows how queuing, prefill, and prompt and output length feed into each, and notes that tools differ on whether the first token counts toward inter-token latency.
- **[AI]** [Metrics (NVIDIA NIM Benchmarking documentation)](https://docs.nvidia.com/nim/benchmarking/llm/metrics) — Current reference definitions for the same metrics as AIPerf measures them (AIPerf excludes the first token from inter-token latency), with the warning that tool implementations vary, so results compare only when the definitions align; it also notes that web benchmarking tools such as k6 can report time to first token from HTTP timing events.
- **[AI]** [Parameters and Best Practices (NVIDIA NIM Benchmarking documentation)](https://docs.nvidia.com/nim/benchmarking/llm/parameters) — Picking input and output lengths per use case, controlling load by concurrency (closed loop) or request rate (open loop), sweeping concurrency from one request to slightly above the engine's maximum batch size, and setting `ignore_eos` so outputs reach the intended length; the page prefers concurrency because request-rate runs can let outstanding requests grow without bound (the open versus closed trade-off is in [section 3](#3-methodology-slos-workload-models-baselines-and-where-to-test)).
- **[AI]** [Overview](https://docs.nvidia.com/nim/benchmarking/llm/overview) and [Using AIPerf to Benchmark](https://docs.nvidia.com/nim/benchmarking/llm/quickstart) (NVIDIA NIM Benchmarking documentation) — Introduction to benchmarking an LLM service, then a walkthrough that sets up an OpenAI-compatible endpoint, warms up, benchmarks one use case, sweeps several, and interprets the output.
- **[AI]** [LLM Inference Benchmarking Guide: NVIDIA GenAI-Perf and NIM (NVIDIA Technical Blog)](https://developer.nvidia.com/blog/llm-performance-benchmarking-measuring-nvidia-nim-performance-with-genai-perf/) — Worked benchmark that sweeps use cases such as translation, classification, summarization, and code generation at varying concurrency; the tool it drives (GenAI-Perf) is being replaced by AIPerf, but the method carries over.
- **[AI]** [LLM Inference Performance Engineering: Best Practices (Databricks)](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices) — Prefill versus decode, the four serving metrics (time to first token, time per output token, latency, throughput), and Model Bandwidth Utilization, which divides achieved memory bandwidth by the hardware peak to show how well a server uses the GPU.
- **[AI]** [Reproducible Performance Metrics for LLM inference (Anyscale)](https://www.anyscale.com/blog/reproducible-performance-metrics-for-llm-inference) — The post behind LLMPerf's metric definitions: why published LLM performance numbers are hard to reproduce and what to report; it counts the first token inside its inter-token latency, unlike AIPerf, so the two sets of numbers differ by definition.

**Capacity planning and cost for LLM serving**
- **[AI]** [LLM Inference Benchmarking: How Much Does Your LLM Inference Cost? (NVIDIA Technical Blog)](https://developer.nvidia.com/blog/llm-inference-benchmarking-how-much-does-your-llm-inference-cost/) — Reading latency-throughput trade-off curves to choose a configuration, then sizing a deployment from a latency constraint and the expected request volume and turning it into cost.
- **[AI]** [Transformer Inference Arithmetic (kipply)](https://kipp.ly/p/transformer-inference-arithmetic) and [LLM Inference Performance Engineering: Best Practices (Databricks)](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices) — The two calculations most capacity estimates start from: KV-cache bytes per token (how many concurrent sequences fit in GPU memory) and Model Bandwidth Utilization (how close a server runs to the memory-bandwidth ceiling).
- **[AI]** Tokens per second per GPU at a fixed latency target comes from a concurrency sweep run to the knee of the curve ([Parameters and Best Practices](https://docs.nvidia.com/nim/benchmarking/llm/parameters) above, [section 1](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws) and [section 2](#2-performance-test-types) for the method); the sizing talks by Mark Moyou are listed under Video below, and the general capacity-planning methods are in [section 8](#8-benchmarking-pitfalls-and-capacity-planning).

**How LLM inference works: prefill, decode, KV cache, and batching**
- **[AI]** [Mastering LLM Techniques: Inference Optimization (NVIDIA Technical Blog)](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/) — Compute-bound prefill versus memory-bound decode, why the KV cache grows with batch size and sequence length, and the main remedies: parallelism, attention variants, in-flight batching, and speculative inference.
- **[AI]** [Transformer Inference Arithmetic (kipply)](https://kipp.ly/p/transformer-inference-arithmetic) — First-principles arithmetic for transformer inference: KV-cache bytes per token, memory and compute limits, latency from memory bandwidth, multi-GPU communication, and batch-size effects.
- **[AI]** [Making Deep Learning Go Brrrr From First Principles (Horace He)](https://horace.io/brrr_intro.html) — The compute, memory-bandwidth, and overhead regimes; knowing which one a workload is in decides which optimization can help, the same reasoning behind calling decode memory-bound.
- **[AI]** [A guide to LLM inference and performance (Baseten)](https://www.baseten.co/blog/llm-transformer-inference-guide/) — Telling compute-bound from memory-bound work by comparing a GPU's operations per byte with the arithmetic intensity of the model's attention layers, then estimating latency and throughput from that.
- **[AI]** [All About Transformer Inference](https://jax-ml.github.io/scaling-book/inference/) and [All About Rooflines](https://jax-ml.github.io/scaling-book/roofline/) (How To Scale Your Model) — Inference as a latency-constrained problem across accelerators, built on roofline analysis, where compute and memory or network bandwidth each put a lower bound on how fast an operation can run; [Roofline model (Wikipedia)](https://en.wikipedia.org/wiki/Roofline_model) covers the concept itself.
- **[AI]** [Large Transformer Model Inference Optimization (Lilian Weng)](https://lilianweng.github.io/posts/2023-01-10-inference-optimization/) — Survey of the levers that cut inference cost: distillation, quantization, pruning, sparsity, mixture-of-experts, and architectural changes.
- **[AI]** [How continuous batching enables 23x throughput in LLM inference while reducing p50 latency (Anyscale)](https://www.anyscale.com/blog/continuous-batching-llm-inference) — Why static batching wastes GPU time and how iteration-level (continuous) batching fixes it, benchmarked against Hugging Face text-generation-inference and vLLM; the headline multiplier is from 2023.
- **[AI]** [Continuous batching from first principles (Hugging Face)](https://huggingface.co/blog/continuous_batching) — Builds continuous batching up from attention and KV caching, optimizing for throughput.
- **[AI]** [Cache strategies (Hugging Face Transformers)](https://huggingface.co/docs/transformers/main/en/kv_cache) and [Optimizing LLMs for Speed and Memory](https://huggingface.co/docs/transformers/llm_tutorial_optimization) — The dynamic, static, and quantized KV-cache implementations and their trade-offs, then the speed and memory techniques: lower precision, Flash Attention, and architectural choices such as multi-query and grouped-query attention.

**Serving-engine internals, scheduling research, and tuning docs**
- **[AI]** [Inside vLLM: Anatomy of a High-Throughput LLM Inference System (Aleksa Gordić, on the vLLM blog)](https://vllm.ai/blog/2025-09-05-anatomy-of-vllm) — Layered tour of the engine core, scheduler, paged attention, continuous batching, prefix caching, and speculative decoding, up to multi-GPU and multi-node serving.
- **[AI]** [vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention (vLLM Blog)](https://vllm.ai/blog/2023-06-20-vllm) — The 2023 launch post: PagedAttention manages attention keys and values, reported at up to 24x the throughput of Hugging Face Transformers in that comparison.
- **[AI]** [Efficient Memory Management for Large Language Model Serving with PagedAttention (Kwon et al., SOSP 2023)](https://arxiv.org/abs/2309.06180) — The vLLM paper: KV-cache memory managed like virtual-memory pages for near-zero waste and sharing across requests, reporting 2-4x the throughput of FasterTransformer and Orca at the same latency.
- **[AI]** [Orca: A Distributed Serving System for Transformer-Based Generative Models (OSDI '22)](https://www.usenix.org/conference/osdi22/presentation/yu) — Iteration-level scheduling and selective batching, the scheduling idea that continuous batching builds on.
- **[AI]** [Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve (OSDI '24)](https://www.usenix.org/conference/osdi24/presentation/agrawal) ([arXiv](https://arxiv.org/abs/2403.02310)) — Chunked prefills and stall-free scheduling that add new requests to a batch without pausing ongoing decodes, easing the throughput-latency trade-off.
- **[AI]** [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving (OSDI '24)](https://www.usenix.org/conference/osdi24/presentation/zhong-yinmin) ([arXiv](https://arxiv.org/abs/2401.09670)) — Runs prefill and decoding on different GPUs to remove their interference and tunes each for its own latency target (time to first token and time per output token).
- **[AI]** More papers behind the techniques above: [Splitwise](https://arxiv.org/abs/2311.18677) (phase splitting across machines) · [Mooncake](https://arxiv.org/abs/2407.00079) (KV-cache-centric disaggregated serving, with early rejection under overload) · [SGLang](https://arxiv.org/abs/2312.07104) (RadixAttention for KV-cache reuse) · [Efficiently Scaling Transformer Inference](https://arxiv.org/abs/2211.05102) (an analytical model for partitioning large models under latency targets) · [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192) · FlashAttention [1](https://arxiv.org/abs/2205.14135), [2](https://arxiv.org/abs/2307.08691), and [3](https://arxiv.org/abs/2407.08608) (IO-aware exact attention kernels) · [Vidur](https://arxiv.org/abs/2405.05465) (a simulator that estimates LLM inference latency and throughput for different deployment configurations) — Primary sources for disaggregated serving, prefix reuse, speculative decoding, fused attention kernels, and offline simulation of serving configurations.
- **[AI]** [Optimization and Tuning (vLLM docs)](https://docs.vllm.ai/en/latest/configuration/optimization/) — The engine's own tuning guide: optimization levels that trade startup time for performance, ways to shorten startup, and GPU memory utilization, where a conservative KV-cache size caps batch concurrency and therefore throughput.
- **[AI]** [Automatic Prefix Caching](https://docs.vllm.ai/en/latest/design/prefix_caching/) and [Speculative Decoding](https://docs.vllm.ai/en/latest/features/speculative_decoding/) (vLLM docs) — Hash-based reuse of KV-cache blocks across requests that share a prefix, and the speculation methods (EAGLE, MTP, draft models, n-gram, suffix decoding) that cut inter-token latency for memory-bound, low-to-medium-QPS workloads.
- **[AI]** [Disaggregated Prefilling (experimental, vLLM docs)](https://docs.vllm.ai/en/latest/features/disagg_prefill/) — Separate prefill and decode instances so time to first token and inter-token latency can be tuned independently and tail inter-token latency controlled; the page states it does not improve throughput.
- **[AI]** [Paged Attention (vLLM design doc)](https://docs.vllm.ai/en/latest/design/paged_attention/) — The block-table design from the original paper; the page itself warns that it is a historical document that no longer describes the code vLLM runs today.

**Serving engines and stacks to benchmark**
- **[AI]** [vLLM](https://github.com/vllm-project/vllm) ([docs](https://docs.vllm.ai/en/latest/)) — High-throughput, memory-efficient inference and serving engine for LLMs; the `latest` docs are a developer-preview build, so note the version when quoting numbers.
- **[AI]** [SGLang](https://github.com/sgl-project/sglang) — High-performance serving framework for large language models and multimodal models.
- **[AI]** [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) — NVIDIA's Python API and runtime for LLM inference on NVIDIA GPUs; its benchmarking and tuning pages are under the load-generator tools below.
- **[AI]** [llama.cpp](https://github.com/ggml-org/llama.cpp) — LLM inference in C/C++, with a bundled benchmark tool, `llama-bench`.
- **[AI]** [Text Generation Inference (Hugging Face)](https://huggingface.co/docs/text-generation-inference/index) — Hugging Face's serving toolkit; the docs now say it is in maintenance mode and recommend vLLM, SGLang, llama.cpp, or MLX for new work.
- **[AI]** [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) — Datacenter-scale orchestration layer above SGLang, TensorRT-LLM, and vLLM, adding disaggregated serving, KV-aware routing, multi-tier KV caching, and autoscaling; AIPerf lives in the same GitHub organization.
- **[AI]** [llm-d](https://github.com/llm-d/llm-d) — Kubernetes-native distributed inference serving stack and CNCF sandbox project, started by Red Hat, Google Cloud, IBM Research, CoreWeave, and NVIDIA, with deployment guides backed by benchmarks.
- **[AI]** [vLLM Production Stack](https://github.com/vllm-project/production-stack) · [AIBrix](https://github.com/vllm-project/aibrix) · [LMCache](https://github.com/LMCache/LMCache) — Cluster-level pieces that change what a benchmark measures: a reference Kubernetes deployment of vLLM, a control plane that routes on live engine state and scales on inference metrics, and a KV-cache management layer.

**Load generators and benchmark tools for LLM serving**
- **[AI]** [GuideLLM](https://github.com/vllm-project/guidellm) — SLO-aware benchmarking platform for OpenAI-compatible and vLLM-native servers: synchronous, concurrent, rate-based, and sweep profiles over real or synthetic datasets, with full distributions for time to first token, inter-token latency, and end-to-end latency; the vLLM docs recommend it for benchmarking production servers.
- **[AI]** [AIPerf](https://github.com/ai-dynamo/aiperf) ([docs folder](https://github.com/ai-dynamo/aiperf/tree/main/docs)) — NVIDIA's benchmarking tool for generative-AI servers and the successor to GenAI-Perf; the docs cover a metrics reference, benchmark modes, sweeping, server-metrics collection, reproducibility, and a GenAI-Perf migration guide.
- **[AI]** [Benchmark Suites (vLLM docs)](https://docs.vllm.ai/en/latest/benchmarking/) — Entry point to `vllm bench`: the [CLI](https://docs.vllm.ai/en/latest/benchmarking/cli/) for feature and regression benchmarks, [parameter sweeps](https://docs.vllm.ai/en/latest/benchmarking/sweeps/) across server configurations, and the [performance dashboard](https://docs.vllm.ai/en/latest/benchmarking/dashboard/) fed by every commit; the pages point to GuideLLM for production servers.
- **[AI]** [Server Traffic Benchmark Guide (SGLang docs)](https://docs.sglang.io/docs/developer_guide/server_traffic) — `python -m sglang.benchmark.server_traffic` measures throughput, time to first token, inter-token latency, and end-to-end latency against SGLang, vLLM, LMDeploy, TensorRT-LLM, and other endpoints, with streaming, rate-control, and concurrency options.
- **[AI]** [TensorRT-LLM Benchmarking](https://nvidia.github.io/TensorRT-LLM/performance/perf-benchmarking.html) and [Performance Tuning Guide](https://nvidia.github.io/TensorRT-LLM/performance/performance-tuning-guide/index.html) — The `trtllm-bench` workflow (the page calls it a work in progress with breaking API changes expected), GPU configuration advice for reproducible comparisons, and a worked tuning case study.
- **[AI]** [llama-bench (llama.cpp)](https://github.com/ggml-org/llama.cpp/tree/master/tools/llama-bench) — Measures prompt-processing and text-generation speed across batch sizes, thread counts, and GPU-offload layers, with repeated runs and markdown, CSV, JSON, or SQL output.
- **[AI]** [Inference Benchmarker (Hugging Face)](https://github.com/huggingface/inference-benchmarker) — Benchmarks any text-generation server that exposes an OpenAI-compatible chat API, with an automatic sweep that finds maximum throughput and open-loop runs at constant arrival rates.
- **[AI]** [GenAI-Perf (Triton perf_analyzer)](https://github.com/triton-inference-server/perf_analyzer/blob/main/genai-perf/README.md) ([docs](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/perf_analyzer/genai-perf/README.html)) and [LLMPerf (Ray project)](https://github.com/ray-project/llmperf) — Earlier load generators that still appear in older write-ups: GenAI-Perf is being phased out in favor of AIPerf, and LLMPerf is archived (read-only), so use them to reproduce old numbers rather than to start new work.
- **[AI]** Open-loop versus closed-loop load matters more for token streams than for ordinary requests: a fixed-concurrency client slows down when the server does and hides queueing delay, while a fixed-arrival-rate client keeps sending and exposes it, so report which one produced the numbers; coordinated omission is in [section 1](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws), workload models are in [section 3](#3-methodology-slos-workload-models-baselines-and-where-to-test), and general-purpose generators such as k6 and Locust, which can drive an OpenAI-compatible HTTP API, are in [section 5](#5-load-testing-tools).

**Observability: engine metrics and OpenTelemetry GenAI conventions**
- **[AI]** [Production Metrics (vLLM docs)](https://docs.vllm.ai/en/latest/usage/metrics/) — The Prometheus `/metrics` endpoint on vLLM's OpenAI-compatible server and the histograms and counters it exposes.
- **[AI]** [Metrics (vLLM design doc)](https://docs.vllm.ai/en/latest/design/metrics/) — How the V1 engine's metrics are organized: server-level gauges and counters versus request-level histograms, which are usually the SLOs an SRE tracks.
- **[AI]** [Per-Request Metrics (vLLM docs)](https://docs.vllm.ai/en/latest/features/per_request_metrics/) — Per-request timing returned in the API response with `--enable-per-request-metrics`, for billing, SLA checks, and latency analysis; the page warns of non-negligible CPU overhead at high concurrency, so measure before enabling it in production.
- **[AI]** [Prometheus and Grafana (vLLM example)](https://docs.vllm.ai/en/latest/examples/observability/prometheus_grafana/) — A docker compose example that connects vLLM's metric logging to a Prometheus and Grafana stack.
- **[AI]** [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai) with the [server inference metrics](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/server-inference.md) (request duration, time to first token, time per output token) and the [client inference spans and metrics](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/client-inference.md) (duration, input and output tokens, time per output chunk) — Vendor-neutral names for instrumenting a model server or client; the client page is at Development status and the conventions moved to this separate repository, so metric names can still change.
- **[AI]** Dashboards and alerts for an inference service follow the RED and USE methods in [section 4](#4-analysis-methods-use-red-golden-signals-and-flame-graphs), with percentiles of time to first token and inter-token latency as the request-level indicators and the SLO method in [section 3](#3-methodology-slos-workload-models-baselines-and-where-to-test).

**MLPerf Inference and public benchmark data**
- **[AI]** [MLPerf Inference: Datacenter (MLCommons)](https://mlcommons.org/benchmarks/inference-datacenter/) — Published results for datacenter inference systems from the MLCommons benchmark suite (the page shows round V6.1).
- **[AI]** [Edge](https://mlcommons.org/benchmarks/inference-edge/) (V6.1) · [Mobile](https://mlcommons.org/benchmarks/inference-mobile/) (V3.1) · [Tiny](https://mlcommons.org/benchmarks/inference-tiny/) (V1.1) — The other MLPerf Inference result suites, for edge systems, phones, and ultra-low-power devices, each with its own round numbering.
- **[AI]** [MLPerf Inference documentation](https://docs.mlcommons.org/inference/) — How to run the reference benchmarks; the benchmark list on the page is labeled as of the v5.0 round, so cross-check it against the results pages for the current round.
- **[AI]** [mlcommons/inference (reference implementations)](https://github.com/mlcommons/inference) · [LoadGen README](https://github.com/mlcommons/inference/blob/master/loadgen/README.md) · [MLPerf Inference v6.1 results](https://github.com/mlcommons/inference_results_v6.1) — The reference implementations, LoadGen (a reusable module that implements the traffic patterns of the MLPerf scenarios and measures inference performance, without enforcing the submission rules), and the published v6.1 results.
- **[AI]** [Llama 2 70B: An MLPerf Inference Benchmark for Large Language Models](https://mlcommons.org/2024/03/mlperf-llama2-70b/) and [MLPerf Inference v5.0 Advances Language Model Capabilities for GenAI](https://mlcommons.org/2025/04/llm-inference-v5/) — How the suite measures a language model (token throughput for the offline scenario, time to first token plus time per output token for the server scenario) and how v5.0 added longer-context and lower-latency benchmarks.
- **[AI]** [MLPerf Inference Benchmark (Reddi et al., arXiv)](https://arxiv.org/abs/1911.02549) — The paper describing the benchmark's design goals, scenarios, and measurement rules.
- **[AI]** [Artificial Analysis Benchmarking Methodology](https://artificialanalysis.ai/methodology) — How an independent benchmarker measures provider endpoints end to end as customers experience them (time to first token, time to first answer token for reasoning models, output speed, end-to-end time, error rate); the model and provider leaderboards are at [artificialanalysis.ai](https://artificialanalysis.ai/).
- **[AI]** [InferenceX (SemiAnalysis)](https://github.com/SemiAnalysisAI/InferenceX) — Open-source AI accelerator research platform (renamed from InferenceMAX) with end-to-end serving benchmarks plus beta collective-communication, operator-level, and hardware microbenchmark suites; cite the repository for method, since the hosted dashboard carries an unofficial-deployment banner.

**Provider API latency and prompt caching**
- **[AI]** [Latency optimization (OpenAI API docs)](https://developers.openai.com/api/docs/guides/latency-optimization) — Seven principles for cutting latency in an LLM application, such as generating fewer tokens, sending fewer input tokens, making fewer requests, parallelizing, and making users wait less.
- **[AI]** [Prompt caching (OpenAI API docs)](https://developers.openai.com/api/docs/guides/prompt-caching) and [Prompt caching (Claude API docs)](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) — How each provider reuses a repeated prompt prefix to cut processing time and cost, and how to structure requests so the reusable part can be cached; limits and pricing differ by provider and change, so read the current page.
- **[AI]** [Reducing latency (Claude API docs)](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-latency) — Defines baseline latency and time to first token, advises getting a working prompt before optimizing, and starts the list of levers with choosing the right model.
- **[AI]** [Azure OpenAI performance and latency (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/latency) — Separates system throughput (tokens per minute, where quota is admission control rather than guaranteed throughput) from per-call latency, with guidance for sizing deployments.
- **[AI]** [Optimize model inference for latency (Amazon Bedrock)](https://docs.aws.amazon.com/bedrock/latest/userguide/latency-optimized-inference.html) — A per-request `performanceConfig` latency setting for selected models; the page still labels the feature a preview.

**GPU monitoring**
- **[AI]** [nvidia-smi (NVIDIA System Management Interface)](https://docs.nvidia.com/deploy/nvidia-smi/index.html) — The manual for the standard GPU monitoring CLI; its output is not guaranteed to stay backward compatible, so long-lived tooling should use NVML or its Python bindings, and the "GPU utilization" figure means only the percent of time one or more kernels was executing, not how much of the GPU was busy.
- **[AI]** [NVIDIA DCGM documentation](https://docs.nvidia.com/datacenter/dcgm/latest/index.html) ([repository](https://github.com/NVIDIA/DCGM)) and [dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter) — Data Center GPU Manager for telemetry and health measurement across a fleet, and the exporter that publishes its metrics to Prometheus (the repository also carries a Helm chart and a Grafana dashboard).
- **[AI]** [nvtop](https://github.com/Syllo/nvtop) · [nvitop](https://github.com/XuehaiPan/nvitop) — Interactive terminal GPU monitors: nvtop has an htop-like interface and covers devices from many vendors, and nvitop is an NVIDIA process viewer with an API and a Grafana exporter.
- **[AI]** [NCCL documentation](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/index.html) · [nccl-tests](https://github.com/NVIDIA/nccl-tests) · [nvbandwidth](https://github.com/NVIDIA/nvbandwidth) — NVIDIA's multi-GPU collective-communication library, a suite that checks both the performance and the correctness of NCCL operations, and a tool that measures memcpy bandwidth across GPU links; run them before blaming the model server for a multi-GPU slowdown.

**GPU profiling**
- **[AI]** [NVIDIA Nsight Systems](https://developer.nvidia.com/nsight-systems) ([user guide](https://docs.nvidia.com/nsight-systems/UserGuide/index.html)) — Low-overhead, system-wide performance analysis that puts CPU and GPU activity on one timeline; the vLLM profiling page recommends it for performance-critical profiling.
- **[AI]** [NVIDIA Nsight Compute](https://developer.nvidia.com/nsight-compute) ([profiling guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html)) — Interactive CUDA kernel profiler with detailed hardware metrics and guided analysis (GPU throughput, warp state statistics, source correlation), for explaining why one kernel is slow.
- **[AI]** [NVTX (NVIDIA Tools Extension)](https://nvidia.github.io/NVTX/) ([repository](https://github.com/NVIDIA/NVTX)) — C-based annotation API for naming ranges and events so application phases show up on profiler timelines.
- **[AI]** [CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html) — NVIDIA's assess, parallelize, optimize, and deploy method for GPU code, with memory and execution tuning advice.
- **[AI]** [torch.profiler (PyTorch 2.15 docs)](https://docs.pytorch.org/docs/2.15/profiler.html) · [PyTorch Profiler recipe](https://docs.pytorch.org/tutorials/recipes/recipes/profiler_recipe.html) · [Performance Tuning Guide](https://docs.pytorch.org/tutorials/recipes/recipes/tuning_guide.html) — The API for recording CPU and CUDA activity, a hands-on recipe, and PyTorch's checklist of performance settings; the original [Introducing PyTorch Profiler](https://pytorch.org/blog/introducing-pytorch-profiler-the-new-and-improved-performance-tool/) post explains the design.
- **[AI]** [Understanding CUDA Memory Usage (PyTorch 2.15 docs)](https://docs.pytorch.org/docs/2.15/torch_cuda_memory.html) and [Understanding GPU Memory 1: Visualizing All Allocations over Time](https://pytorch.org/blog/understanding-gpu-memory-1/) — Recording CUDA allocations and viewing a memory timeline to find what holds GPU memory.
- **[AI]** [Kineto](https://github.com/pytorch/kineto) · [Holistic Trace Analysis](https://github.com/facebookresearch/HolisticTraceAnalysis) — Kineto is the CPU and GPU profiling library under the PyTorch Profiler (development froze in September 2026 as it moved into PyTorch, and the repository is archived), and Holistic Trace Analysis breaks down time across ranks (computation, communication, memory, idle) from those traces.
- **[AI]** [Profiling computation (JAX docs)](https://docs.jax.dev/en/latest/profiling.html) — Capturing traces of a JAX program and viewing them in Perfetto, or in XProf for a more detailed trace viewer with memory-profile and graph-viewer tools.
- **[AI]** [ROCm Compute Profiler](https://rocm.docs.amd.com/projects/rocprofiler-compute/en/latest/) · [ROCm Systems Profiler](https://rocm.docs.amd.com/projects/rocprofiler-systems/en/latest/) — AMD's kernel-level profiler (with PC sampling and memory bandwidth analysis) and its high-level CPU and GPU tracing tool, the successor to Omnitrace.
- **[AI]** [Profiling vLLM (vLLM docs)](https://docs.vllm.ai/en/latest/contributing/profiling/) — Tracing vLLM workers with Nsight Systems or the PyTorch Profiler through `--profiler-config`; the page warns that profiling is meant for vLLM developers, slows inference significantly, and should not be on during benchmarking.
- **[AI]** [GPU MODE lectures (repository)](https://github.com/gpu-mode/lectures) — Slides and code for the GPU MODE lecture series on GPU programming and performance, including the profiling lecture listed under Video.
- GPU flame graphs that join CPU and GPU stacks, and the other system profilers, are in [section 6](#6-system-profilers-perf-ebpf-continuous-profiling-viewers-and-gpu-flame-graphs); the CPU-side method (USE, off-CPU analysis) is in [section 4](#4-analysis-methods-use-red-golden-signals-and-flame-graphs).

**Video**
- **[AI]** [Understanding the LLM Inference Workload](https://www.youtube.com/watch?v=z2M8gKGYws4) (Mark Moyou, NVIDIA; PyTorch Foundation, 2024, 34 min) — Sizing a production LLM deployment: the model, GPUs, attention variants, KV-cache budgets, parallelism, quantization, and token-length predictions.
- **[AI]** [vLLM: Easy, Fast, and Cheap LLM Serving for Everyone](https://www.youtube.com/watch?v=9ih0EmcXRHE) (Woosuk Kwon and Xiaoxuan Liu, UC Berkeley; PyTorch Foundation, 2024, 24 min) — How vLLM adopts new inference optimizations and supports AMD GPUs, Google TPUs, and AWS Inferentia.
- **[AI]** [Deep Dive: Optimizing LLM inference](https://www.youtube.com/watch?v=hMs8VNRy5Ys) (Julien Simon, 2024, 36 min) — Decoder-only inference, the KV cache, continuous batching, and speculative decoding (including Medusa), with chapter markers.
- **[AI]** [Fast LLM Serving with vLLM and PagedAttention](https://www.youtube.com/watch?v=5ZlavKF_98U) (Anyscale, 2023, 32 min) — How vLLM and PagedAttention reach high-throughput serving, from the project's UC Berkeley origins.
- **[AI]** [Mastering LLM Inference Optimization From Theory to Cost Effective Deployment](https://www.youtube.com/watch?v=9tvJ_GYJA-o) (Mark Moyou, AI Engineer, 34 min) — A related talk from the same speaker that emphasizes cost-effective deployment.
- **[AI]** [LLM Inference Performance: Latency and Throughput Metrics](https://www.youtube.com/watch?v=DW-mo65DJ-Q) (Ready Tensor, 2025, 15 min) — Time to first token, inter-token latency, end-to-end latency, tokens per second, and requests per second, with a simple PyTorch benchmark script and the case for reporting P50, P95, and P99 instead of averages.
- **[AI]** [Learn How to Run an LLM Inference Performance Benchmark on NVIDIA GPUs](https://www.youtube.com/watch?v=otCouSz64Z8) (Ashish Kamra, David Gray, and Samuel Monson, DevConf.US 2025, 33 min) — Serving a model with vLLM through an OpenAI-compatible endpoint in a container on Fedora, then running GuideLLM load sweeps while watching `nvidia-smi`.
- **[AI]** [AI Perf benchmarking - Dynamo and other LLM endpoints](https://www.youtube.com/watch?v=OuQCSOIR-Y8) (NVIDIA Developer, 2025, 43 min) — Hands-on demonstration of benchmarking LLM endpoints with AIPerf, including Dynamo.
- **[AI]** [MLPerf Inference Benchmark Suite](https://www.youtube.com/watch?v=qVl-FjD0Re4) (Christine Cheng, ASPLOS 2021 via MLCommons, 17 min) — How the MLPerf Inference suite is designed, from one of the authors of the MLPerf Inference paper.
- **[AI]** [Performance Analysis with NVIDIA Nsight Systems Timeline](https://www.youtube.com/watch?v=TGChXcFm-Yo) (Eyal Soha, NVIDIA, 13 min) — Reading the Nsight Systems timeline, adding NVTX markers, and checking CPU and GPU utilization; assumes basic C++ and CUDA.
- **[AI]** [Intro to NVIDIA Nsight Systems](https://www.youtube.com/watch?v=dUDGO66IadU) (Sven Middelberg, NVIDIA, 9 min) — Tracing an application and reading the timeline view and analysis summary.
- **[AI]** [Lecture 16: On Hands Profiling](https://www.youtube.com/watch?v=SKV6kDk1s94) (GPU MODE, 2024, 56 min) — Hands-on GPU profiling from the GPU MODE lecture series.

---

### 12. Books, courses, and talks

**Books on performance analysis, tracing, and capacity planning**
- [Systems Performance: Enterprise and the Cloud, 2nd Edition (Brendan Gregg)](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) — The author's page for the 2020 Addison-Wesley book: balanced coverage of models, theory, architecture, observability tools, and tuning; the second edition adds BPF, bcc, bpftrace, perf, and Ftrace content and mostly drops Solaris. The [Pearson page](https://www.pearson.com/en-us/subject-catalog/p/systems-performance/P200000000297/9780136820154) lists the chapters and the [announcement post](https://www.brendangregg.com/blog/2020-07-15/systems-performance-2nd-edition.html) explains what changed since the first edition.
- [BPF Performance Tools: Linux System and Application Observability (Brendan Gregg)](https://www.brendangregg.com/bpf-performance-tools-book.html) — The companion volume (Addison-Wesley, 2019, 880 pages) that concentrates on bcc and bpftrace tracing tools; the tools themselves are covered in [section 6](#6-system-profilers-perf-ebpf-continuous-profiling-viewers-and-gpu-flame-graphs).
- [The Art of Capacity Planning: Scaling Web Resources (John Allspaw, O'Reilly)](https://www.oreilly.com/library/view/the-art-of/9780596518578/) _(verify)_ — Capacity planning for growing web applications, written while the author worked at Flickr; the O'Reilly page returned HTTP 403 to automated checks, so the readable companions are the author's [announcement post](https://www.kitchensoap.com/2008/10/06/wrote-a-book/), his [capacity-planning archive](https://www.kitchensoap.com/category/capacity-planning/), and an [archived 2009 interview about the book](https://web.archive.org/web/20201109041801/http://highscalability.com/how-succeed-capacity-planning-without-really-trying-interview-flickrs-john-allspaw-his-new-book).
- [Guerrilla Capacity Planning (Neil Gunther)](https://www.perfdynamics.com/iBook/gcap.html) — Book page for the tactical method that combines measured data with simple queueing and Universal Scalability Law models; the method is covered with the other capacity-planning material in [section 8](#8-benchmarking-pitfalls-and-capacity-planning).
- [Fast by Default (Den Odell, Manning)](https://www.manning.com/books/fast-by-default) — Manning early-access (MEAP) book on practical performance engineering that introduces a "System Paths" framework as a diagnostic language for performance across any stack, with examples such as slow internal dashboards and cascading problems from a degraded API, plus profiling tools, shared dashboards, CI budgets, and design reviews; 8 of 20 chapters were available at the time of checking, with publication estimated for summer 2027.
- Queueing and performance-modeling textbooks (Jain, Harchol-Balter) are in [section 1](#1-core-concepts-latency-percentiles-queueing-and-scalability-laws); language-specific performance books (the Rust Performance Book, go-perfbook) are in [section 7](#7-language-level-profilers-and-microbenchmarking).

**Books on reliable services, overload, and data systems**
- [Site Reliability Engineering books (Google)](https://sre.google/books/) — Index of Google's SRE books: the original Site Reliability Engineering ([table of contents](https://sre.google/sre-book/table-of-contents/)) and The Site Reliability Workbook ([table of contents](https://sre.google/workbook/table-of-contents/)) are free to read online, while the page also lists a completely rewritten edition of the first book that is sold through Google Books; the [book updates page](https://sre.google/resources/book-update/) links each original chapter to newer publications, talks, and workshops by Google SREs. The chapters on overload, cascading failures, load balancing, and capacity are linked in [section 8](#8-benchmarking-pitfalls-and-capacity-planning) and [section 10](#10-production-overload-chaos-cloud-and-kubernetes).
- [Release It! Second Edition (Michael Nygard, Pragmatic Bookshelf)](https://pragprog.com/titles/mnee2/release-it-second-edition/) — Case studies of large production failures and the stability antipatterns and patterns that prevent them, updated for DevOps, microservices, and cloud-native architecture (2018).
- [Designing Data-Intensive Applications (Martin Kleppmann)](https://dataintensive.net/) — Compares the fundamental ideas and trade-offs behind a broad range of data systems, for building applications that are reliable, scalable, and maintainable; the site explains the book's approach and links to where to get it.
- [Database Performance at Scale, Condensed (ScyllaDB)](https://www.scylladb.com/database-performance-at-scale-condensed/) — Vendor-hosted guide to the open-access book Database Performance at Scale: A Practical Guide (Felipe Cardeneti Mendes, Piotr Sarna, Pavel Emelyanov, and Cynthia Dunlop; Apress, 2023), with a link to the complete book; it covers database internals, drivers, topology, infrastructure, benchmarking, and monitoring, and how each affects latency and throughput.
- [High Performance Browser Networking (Ilya Grigorik, O'Reilly)](https://hpbn.co/) — Free online book on latency and bandwidth, TCP, UDP, TLS, HTTP/1.1, HTTP/2, and browser APIs such as XHR, WebSocket, and WebRTC; it is also listed with the other network material in [section 9](#9-datastore-network-web-and-messaging-performance).

**Books on CPU, memory, and parallel performance**
- [Performance Analysis and Tuning on Modern CPUs (Denis Bakhvalov and contributors)](https://github.com/dendibakh/perf-book) — The open-source (CC0) repository of the book on microarchitecture-aware tuning, with the chapter sources and instructions for building the PDF; the matching hands-on labs are in perf-ninja under Courses and hands-on labs below.
- [Algorithms for Modern Hardware (Sergey Slotin)](https://en.algorithmica.org/hpc/) — Open-source book for performance engineers and practical algorithm researchers on speeding programs up beyond asymptotic complexity, with the web version fully online; the site still calls it upcoming and its progress note is dated 2022, so expect unfinished parts.
- [Software optimization resources (Agner Fog)](https://www.agner.org/optimize/) — Five manuals on optimizing C++ and assembly for x86 and x86-64 processors (microarchitecture, instruction timings, compilers, calling conventions) plus test programs for measuring clock cycles; the page states the manuals are not for beginners.
- [What Every Programmer Should Know About Memory (Ulrich Drepper, PDF)](https://akkadia.org/drepper/cpumemory.pdf) — The 2007 Red Hat paper on how memory subsystems and CPU caches are built and what programs should do to use them well; the access-pattern reasoning still applies, but check its hardware numbers against current CPUs.
- [Is Parallel Programming Hard, And, If So, What Can You Do About It? (Paul E. McKenney)](https://mirrors.edge.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.html) — Free "perfbook" on parallel programming, with regularly rebuilt PDFs (the page lists v2026.06.21a as current), a public git tree, and a mailing list for feedback.

**Books and references for GPU and LLM performance**
- **[AI]** [How to Scale Your Model: A Systems View of LLMs on TPUs (Austin et al., Google DeepMind)](https://jax-ml.github.io/scaling-book/) — Free online book (published February 2025) on how TPUs and GPUs work and communicate, how LLMs run on real hardware, and how to parallelize models for training and inference, with rules for estimating cost, memory, and time; the [rooflines](https://jax-ml.github.io/scaling-book/roofline/) and [transformer inference](https://jax-ml.github.io/scaling-book/inference/) chapters pair with the serving material in [section 11](#11-llm-inference-performance-and-gpu-profiling).
- **[AI]** [GPU Performance Background User's Guide (NVIDIA Deep Learning Performance documentation)](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/index.html) — GPU architecture fundamentals, the execution model, estimating limits with arithmetic intensity, and the performance behavior of common deep-learning operations; the [documentation hub](https://docs.nvidia.com/deeplearning/performance/index.html) is dated February 2023, so use it for concepts rather than current hardware numbers.
- **[AI]** LLM-serving benchmarks, inference engines, GPU profilers, and the GPU MODE lecture series are in [section 11](#11-llm-inference-performance-and-gpu-profiling).

**Courses and hands-on labs**
- [Performance Engineering of Software Systems (MIT 6.172, OpenCourseWare, Fall 2018)](https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/) — Undergraduate course by Charles Leiserson and Julian Shun on performance analysis, algorithmic techniques, instruction-level and caching optimizations, parallel programming, and building scalable systems, in C; lecture videos, lecture notes, programming assignments, projects, and exams with solutions are published under a Creative Commons BY-NC-SA license, and the [lecture playlist](https://www.youtube.com/playlist?list=PLUl4u3cNGP63VIBQVWguXxZZi0566y7Wf) is on YouTube.
- [Performance-Aware Programming Series (Casey Muratori, Computer, Enhance!)](https://www.computerenhance.com/p/table-of-contents) — Course for programmers who can write programs but do not know how hardware runs them: how modern CPUs work, how to estimate the expected speed of performance-critical code, and the basic optimization techniques; the index lists every lesson with its running time (prologue on the five multipliers, reading assembly, basic profiling with RDTSC and instrumentation, moving data and page faults), with homework listings on GitHub.
- [perf-ninja (Denis Bakhvalov)](https://github.com/dendibakh/perf-ninja) — Online course of lab assignments for finding and fixing low-level performance issues such as CPU cache misses and branch mispredictions, with automated benchmarking of submitted solutions; the labs are in C++ and the README lists Rust and Zig ports.
- [SRE Classroom (Google)](https://sre.google/classroom/) — Workshops from Google's SRE group on non-abstract large systems design (NALSD): tutorials that design a planet-scale distributed PubSub system and ImageServer, touching correctness, reliability, performance, sharding, replication, latency, and load balancing, plus the [Art of SLOs workshop](https://sre.google/resources/practices-and-processes/art-of-slos/) on writing SLIs and SLOs; materials are CC BY 4.0.
- [SRE Fundamentals online course (Google, with Uplimit)](https://sre.google/resources/practices-and-processes/sre-fundamentals-course/) — Course covering SLOs, alerting, and systems design including single points of failure, performance, and capacity planning; sign-up goes through the partner Uplimit.
- Training material for k6 (k6-learn) is in [section 5](#5-load-testing-tools); the free web performance course on web.dev is in [section 9](#9-datastore-network-web-and-messaging-performance).

**Talk archives, conferences, and communities**
- [Brendan Gregg: Overview](https://www.brendangregg.com/overview.html) — The author's own short selection of the most useful material: documentation (perf examples, eBPF tools, the USE method, off-CPU analysis, flame graphs, heat maps), articles, software (bcc, bpftrace, FlameGraph, perf-tools), and presentations; the [homepage](https://www.brendangregg.com/) lists everything and the [Slides directory](https://www.brendangregg.com/Slides/) holds the decks from his talks.
- [SREcon (USENIX)](https://www.usenix.org/conferences/byname/925) — Index of the SREcon events from 2020 through 2026 (Americas, Europe/Middle East/Africa, and Asia/Pacific), each linking to its program and talk pages.
- [P99 CONF (ScyllaDB)](https://p99conf.io/) — Vendor-run virtual conference on high-performance, low-latency applications, with an on-demand talk library that can be filtered by type, by topic (eBPF, Java, Linux, measurement, testing, and others), and by year (2021 through 2026).
- [International Conference on Performance Engineering (ICPE)](https://icpe.spec.org/) — Conference that brings researchers and industry practitioners together on the performance engineering of software and systems, including performance measurement, modeling, benchmark design, and run-time performance management; the site lists ICPE 2027 (May 24-28, Gothenburg, Sweden).
- [CMG (Computer Measurement Group)](https://www.cmg.org/) — Professional community for performance and capacity management with education on demand, regional events, and a resource repository; recent news leans toward mainframe and enterprise IT.

**Performance engineering as a team practice**
- [When to Hire a Computer Performance Engineering Team (2025), part 1 of 2 (Brendan Gregg)](https://www.brendangregg.com/blog/2025-08-04/when-to-hire-a-computer-performance-engineering-team-2025-part1.html) — Why companies form performance engineering teams, from infrastructure cost to latency and reliability under peak load, and what such a team does beyond commercial performance and observability tools.
- [Third Stage Engineering (Brendan Gregg)](https://www.brendangregg.com/blog/2025-11-17/third-stage-engineering.html) — Why real production performance comes from hardware, software, and tuning together, which is a useful lens for reading vendor benchmark claims.

**Video**
- [1. Introduction and Matrix Multiplication](https://www.youtube.com/watch?v=o7h_sYMk_oc) (Charles Leiserson, MIT 6.172 Fall 2018, 60 min) — Opening lecture of the course: a worked code-optimization example on matrix multiplication and a comparison of Python, Java, and C.
- [Lec 1 | MIT 6.172 Performance Engineering of Software Systems, Fall 2010](https://www.youtube.com/watch?v=JzpkXLH9zLQ) (Charles Leiserson and Saman Amarasinghe, MIT OpenCourseWare, 70 min) — First lecture of the earlier offering of the course, "Matrix Multiply: A Case Study".
- [Computing Performance: On the Horizon](https://www.youtube.com/watch?v=5nN1wjA_S30) (Brendan Gregg, LISA21, 41 min) — The performance improvements coming in processors, memory, disks, networking, runtimes, and hypervisors, with predictions for new technologies.
- [Computing Performance 2022: What's on the Horizon](https://www.youtube.com/watch?v=zGSQdN2X_k0) (Brendan Gregg, SREcon22 Asia/Pacific, 52 min) — The tour reworked for SRE teams that must observe and plan capacity for new components: processors, DDR5 and HBM memory, disks, QUIC and XDP networking, lightweight VMs, and AI-based auto tuning.
- [Fast by Friday: Why Kernel Superpowers are Essential](https://www.youtube.com/watch?v=XudHNF4k_x0) (Brendan Gregg, Kernel Recipes 2023, 43 min) — The argument that a performance issue reported on Monday should be root-caused by Friday, and how eBPF and performance methodologies make that practical.
- [Fast by Friday: Making performance analysis fast and easy](https://www.youtube.com/watch?v=s1t5GxiNS70) (Brendan Gregg, SRE NEXT 2025, 39 min) — The 2025 version of the vision: default tools, compiler and runtime options that support immediate analysis, and new production diagnosis tools.

---

## Currency flags (as of 2026-12-17)

- **k6.** The latest release is v2.4.0 (2026-11-12). The v2.0.0 release (2026-05-11) removed `k6 login`, `k6 pause`, `k6 resume`, `k6 scale`, `k6 status`, the `externally-controlled` executor, `k6/experimental/redis`, the positional `k6 cloud script.js` form, `options.ext.loadimpact`, and the FID metric. The Go module path is now `go.k6.io/k6/v2`, the HTTP API server is off by default (the `--address` flag turns it on), and a cloud run that aborts for a reason other than a threshold now exits with code 97. The docs are at `grafana.com/docs/k6/latest/`, where the page at `load-testing/` is titled "Average-load testing". k6-operator is v1.8.0 and xk6 is v1.5.3; `k6-learn` moved to the `grafana-cold-storage` organization and is archived; `mcp-k6` is experimental.
- **Locust.** The latest release is 2.48.0 (2026-12-02), with docs for 2.48.x that now cover a Kubernetes operator, OpenTelemetry, and `llms.txt`. `aiolocust` is a separate asyncio reimagining of Locust with fewer features.
- **JMeter.** The latest release is 5.6.3 (2024-01-09). The 5.6.x line needs Java 8 or later (Java 17 or later recommended), and the next major release will require Java 17 or later.
- **Gatling.** The latest release is v3.17.0 (2026-12-15). The `concepts/assertions/` docs page is deprecated in favor of SLOs, the docs were reorganized under `testing-concepts/`, the Gatling Academy is gone, and the OpenTelemetry and GitHub Actions integrations are Enterprise-only.
- **Artillery.** The latest release is 2.0.34 (2026-08-14); the CI/CD docs live at `/docs/cicd`.
- **Other load generators.**
  - wrk has no tagged releases (last push 2023-12-30) and wrk2's last push was 2024-03-03; wrk2 remains the reference constant-throughput variant.
  - hey is v0.1.5 (2026-01-10), vegeta is v12.13.0 (2025-10-31), Siege is 4.2.2 (2026-10-27), and Taurus is 1.17.3 (2026-11-17).
  - The Tsung site says 1.8.0 (the repository's last push was 2026-03-02) and is served over plain HTTP only, because HTTPS fails certificate verification.
  - sysbench's last release is 1.0.20 (2020) and YCSB's is 0.17.0 (2019); both remain the commonly cited tools in their niches.
  - NBomber is free for personal use only.
- **Archived, frozen, or gone.**
  - GoReplay is at `probelabs/goreplay` (1.3.3, 2021) and Diffy is at `twitter-archive/diffy`.
  - Kayenta is archived; its guide is now `spinnaker.io/docs/guides/user/canary/`.
  - Kineto was frozen on 2026-09-24 and archived on 2026-09-30.
  - Hugging Face TGI is in maintenance mode and recommends vLLM, SGLang, llama.cpp, or MLX.
  - LLMPerf is archived (read-only since 2025-12-17).
  - tcpkali is gone (both GitHub paths return 404).
  - The Linux perf wiki moved to `perfwiki.github.io/main/`.
- **Profilers and viewers.**
  - bpftrace is at `bpftrace/bpftrace` (v0.27.1) and bcc is v0.37.0 (2026-07-02).
  - async-profiler moved to the `async-profiler` organization (v4.6).
  - Pyroscope is v2.5.1, parca-agent v0.52.1, py-spy 0.4.4, scalene 2.4.0, pyinstrument 5.1.4, and memray 1.21.0.
  - hotspot is v1.6.0, samply 0.13.1, cargo flamegraph v0.6.15, hyperfine v2.0.0 (2026-10-07), Google Benchmark v1.10.0, BenchmarkDotNet v0.15.8, PerfView v4.0.2, and speedscope v1.25.0.
  - Quiet but canonical repositories: FlameGraph (last push 2024-10-20), perf-tools (2023-11), FlameScope (2023-10), node-clinic (v13.0.0, 2023), and 0x (v6.0.0, 2025).
- **Language runtimes.**
  - The Python 3.15.3 docs add the `profiling` package and `profiling.sampling` (new in 3.15, attaches to running processes), and state that profilers are not benchmarking tools; `timeit` and pyperf are the benchmarking side.
  - Go 1.25 added the flight recorder, and Go 1.21 and later support profile-guided optimization.
  - The PyTorch docs are 2.15 at `docs.pytorch.org`; the `/docs/stable/` aliases redirect client-side.
  - Quick Bench moved to Compiler Explorer.
- **Databases and infrastructure.**
  - The PostgreSQL "current" docs are v19, and the MySQL pages cited here are for 8.4.
  - Rally is 2.13, iperf3 is 3.22.1, the sitespeed.io docs are 44.x, and the KEDA docs are versioned (2.21).
  - The Kubernetes v1.38 large-cluster page lists limits of 5,000 nodes, 110 pods per node, 150,000 pods, and 300,000 containers.
  - pyperf is 2.11.0 and pyperformance is 1.14.0.
  - SPEC CPU 2017 was retired in November 2026 and is succeeded by the licensed SPEC CPU 2026.
  - Prophet moved to the Meta organization, Hunter is now Apache Otava, and Faiss and pgvector are current.
- **Kafka.** The docs are 4.4. `kafka.apache.org/documentation/` is now only a JavaScript redirect stub, so this page cites `/intro/` and the versioned `/44/...` pages.
- **LLM serving and benchmarking.**
  - GenAI-Perf is being phased out in favor of AIPerf (`ai-dynamo/aiperf`, v0.15.0), and the NIM benchmarking docs moved to `docs.nvidia.com/nim/benchmarking/llm/*` (v2.0.0) and now use AIPerf.
  - InferenceMAX was renamed InferenceX (`SemiAnalysisAI/InferenceX`).
  - SGLang is v1.0.0 (2026-12-04) with docs at `docs.sglang.io`.
  - vLLM is v0.35.0, and its new `benchmarking/` docs recommend GuideLLM (v0.9.0) for production servers.
  - TensorRT-LLM is v1.3.0; its `trtllm-bench` docs say the tool is a work in progress with breaking API changes expected.
  - The vLLM disaggregated-prefill docs call the feature experimental and say it "does NOT improve throughput".
  - MLPerf Inference results are published as Datacenter and Edge V6.1, Mobile V3.1, and Tiny V1.1.
  - LMCache is v0.5.8.
- **GPU tooling.** Nsight Systems is 2026.6.1. ROCm Compute Profiler is 3.10.0 and ROCm Systems Profiler is 1.10.0; both are developed in the `ROCm/rocm-systems` super repository, and the Systems Profiler is the successor to Omnitrace. The NCCL docs are 2.32.3 and the CUDA C++ Best Practices Guide is 13.5.
- **Observability for LLMs.** The OpenTelemetry GenAI semantic conventions moved to `open-telemetry/semantic-conventions-genai` and are at Development status. The metric names changed (the older `gen_ai.client.operation.duration` became `gen_ai.client.inference.duration`), so check the repository before copying names into dashboards.
- **Books, events, and people.**
  - ICPE 2027 is May 24-28 in Gothenburg, and the perfbook page lists v2026.06.21a as current.
  - Manning's "Fast by Default" is an early-access (MEAP) book with 8 of 20 chapters available and publication estimated for summer 2027.
  - The NVIDIA Deep Learning Performance documentation hub was last updated in February 2023.
  - Brendan Gregg left Intel (post dated 2025-12-05) and joined OpenAI (post dated 2026-02-07). His SREcon26 EMEA and LPC 2026 decks both say "Written in Sep 2026 – Will likely be different by Sep 2027", and his older pages carry their own dated warnings (for example the 2017 EC2 tunables).
- **Moved docs.**
  - The Amazon Builders' Library moved from `aws.amazon.com/builders-library/` to `builder.aws.com`.
  - Google Cloud docs moved from `cloud.google.com` to `docs.cloud.google.com`.
  - Node.js `/en/learn/` pages moved to `/learn/`, and the JAX docs are at `docs.jax.dev`.
  - The Hugging Face Transformers `perf_*` pages redirect to the v5 optimization overview.
  - The Azure Load Testing docs sit under `learn.microsoft.com/en-us/azure/app-testing/load-testing/`, and the Azure OpenAI latency guide is under `azure/foundry/openai/how-to/latency`.
  - The Grafana Cloud k6 docs moved from `grafana-cloud/testing/k6/` to `grafana-cloud/observe-and-act/testing/k6/`, and the k6 `misc/fine-tuning-os/` page moved to `set-up/fine-tune-os/`.
  - `platform.openai.com/docs/guides/...` moved to `developers.openai.com/api/docs/guides/...`, and `docs.anthropic.com/en/docs/...` moved to `platform.claude.com/docs/en/...`.
  - `blog.vllm.ai/...` moved to `vllm.ai/blog/...`, and `kipp.ly/transformer-inference-arithmetic/` moved to `kipp.ly/p/transformer-inference-arithmetic`.
  - The Grafana RED-method post dropped its date from the URL: `grafana.com/blog/2018/08/02/the-red-method-...` now redirects to `grafana.com/blog/the-red-method-how-to-instrument-your-services/`.
  - `mlcommons.org/benchmarks/inference/` now redirects to `mlcommons.org/benchmarks/inference-datacenter/`.
  - Intel VTune docs are versioned; the cited URL uses the `current` alias.

## Dead, moved, or unverified links

**Dead or replaced (do not use)**
- `weave.works/blog/the-red-method-key-metrics-for-microservices-architecture/` (with or without `www.`): now redirects to a spam registration page on an unrelated domain. Never link it; the Grafana post `grafana.com/blog/the-red-method-how-to-instrument-your-services/` is the maintained copy of the RED method write-up.
- k6 docs under `grafana.com/docs/k6/latest/`: `testing-guides/test-types/scalability-testing/`, `testing-guides/load-testing-websockets/`, `testing-guides/load-testing-grpc-services/`, `testing-guides/test-authoring/`, `testing-guides/what-is-k6/`, and `using-k6/scenarios/concepts/arrival-rate/` all return 404.
- `github.com/grafana/k6-hardware-benchmarks`: 404.
- The k6 1.0 release post (`grafana.com/blog/2025/05/07/grafana-k6-1.0-release-new-features-stability-and-whats-next/` and the dateless URL it redirects to): both 404.
- `grafana.com/docs/pyroscope/latest/view-and-analyze-profile-data/flame-graph/`: 404. The Grafana flame graph panel docs are cited instead.
- Taurus: `gettaurus.org/docs/QuickStart/` and `gettaurus.org/docs/Executor/` return 404.
- Locust: `docs.locust.io/en/stable/custom-load-shape.html`, `running-locust-in-step-load-mode.html`, and `running-cloud-integration.html` return 404.
- Gatling: `gatling.io/academy` returns 404, `academy.gatling.io` does not resolve (the Academy is gone), and `docs.gatling.io/concepts/http/` returns 403.
- Artillery: `artillery.io/docs/ci-cd` returns 404 (the page is `/docs/cicd`).
- Siege: `joedog.org/siege-home/` and `joedog.org/siege-manual/` return 404.
- tcpkali: `github.com/machinezone/tcpkali` and `github.com/satori-com/tcpkali` return 404.
- `man7.org/linux/man-pages/man1/ab.1.html` (ApacheBench): 404.
- `quick-bench.com`: a soft 404 that says Quick Bench moved to Compiler Explorer.
- The cassandra-stress doc paths on `cassandra.apache.org` (`doc/latest/cassandra/managing/tools/`, `doc/latest/cassandra/tools/`, and `doc/stable/cassandra/managing/tools/` variants): all 404, and no working replacement was found.
- RabbitMQ PerfTest: `perftest.rabbitmq.org` does not resolve and `rabbitmq.com/docs/perf-test` returns 404 (`rabbitmq.github.io/rabbitmq-perf-test/stable/htmlsingle/` is cited).
- `scylladb.com/2023/10/database-performance-at-scale-book/`: 404 (the "Condensed" page is cited).
- `docs.litellm.ai/docs/proxy/load_test`: 404.
- NVIDIA blog slugs under `developer.nvidia.com/blog/`: `llm-inference-benchmarking-fundamental-concepts`, `llm-benchmarking-performance-tuning-with-tensorrt-llm`, `5-things-you-should-know-about-llm-inference`, `nvidia-nim-for-llms-benchmarking`, and `how-to-implement-performance-metrics-in-cuda-cc` all return 404.
- `docs.nvidia.com/nim/benchmarking/llm/latest/advanced-use-cases.html`: 404, and so is the `.../llm/advanced-use-cases` URL it redirects to.
- `github.com/NVIDIA/TensorRT-LLM/blob/main/docs/source/performance/perf-benchmarking.md` and `github.com/sgl-project/sglang/blob/main/docs/developer_guide/bench_serving.md`: both 404.
- `docs.vllm.ai/projects/guidellm/en/latest/`: 404.
- `pytorch.org/tutorials/intermediate/tensorboard_profiler_tutorial.html` and the `docs.pytorch.org` copy: both 404.
- `github.com/SemiAnalysis/InferenceMAX`: 404 (the repository is now `SemiAnalysisAI/InferenceX`).
- `github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai-metrics.md` and the `docs/gen-ai/gen-ai-metrics.md` variant: 404 (the current pages are `server-inference.md` and `client-inference.md`).
- `bentoml.com/llm/` and its subpages (`inference-optimization/`, `llm-inference-metrics`, `kv-cache-utilization-aware-load-balancing`, `prefill-decode-disaggregation`), and `www.bentoml.com/llm/`: the host does not connect.
- `mlcommons.org/category/inference/`: 404.
- Guessed usenix.org talk URLs: `hotos15/workshop-program/presentation/mccarthy`, `hotos21/presentation/bronson`, `lisa17/conference-program/presentation/linux-container-performance-analysis`, `osdi14/technical-sessions/presentation/curtsinger`, and `srecon17americas/presentation/rosenthal` all return 404. The cited pages use the real slugs.
- Papers that no longer resolve: the Kalibera and Jones PDF at `kar.kent.ac.uk/33611/45/p63-kalibera.pdf`, Ousterhout's `web.stanford.edu/~ouster/cgi-bin/papers/measure.pdf`, the Princeton `Amdahl67.pdf`, the CMU `sigmetrics_tuning.pdf`, and `elis.ugent.be/~leeckhou/papers/oopsla07.pdf` (and the `users.elis.ugent.be` redirect target) all return 404. The Georges et al. PDF is cited from a co-author's site instead.
- `www-plan.cs.colorado.edu/diwan/asplos09.pdf`: DNS failure (a course-hosted mirror of the same paper is cited). `otexts.com/fpp3/`: the TLS connection is closed unexpectedly. `people.eecs.berkeley.edu/~kubitron/cs252/handouts/papers/RooflineVyNoYellow.pdf`: 401.
- Wikipedia articles that do not exist: `Spike_testing`, `Capacity_testing`, `Coordinated_omission`, and `Universal_scalability_law` (and the capitalized `Universal_Scalability_Law`) all return 404.
- `hdrhistogram.github.io/HdrHistogramWeb/`: "Site not found" (the project site is `hdrhistogram.org`).
- Awesome lists that no longer exist: `github.com/aliesbelik/awesome-load-testing`, `github.com/mattbaird/awesome-performance`, and `github.com/rodrigosetti/awesome-performance-testing` return 404.
- `github.com/P403n1k3/austin` and the lowercase `p403n1k3/austin`: both 404.
- Courses and books: `coursera.org/learn/high-performance-computing`, `manning.com/books/systems-performance-with-ebpf`, and `ocw.mit.edu/courses/6-s081-operating-system-engineering-fall-2012/` return 404, and `15418.courses.cs.cmu.edu` does not resolve.
- BlazeMeter blog slugs that return 404: `jmeter-vs-gatling`, `jmeter-coordinated-omission`, `types-of-performance-testing`, `types-of-load-testing`, `performance-testing-best-practices`, `load-testing`, `stress-testing`, `soak-testing`, `spike-testing`, `smoke-testing`, `volume-testing`, `breakpoint-testing`, and `capacity-testing`. The cited BlazeMeter pages use slugs that resolve.
- Engineering blog and article URLs that return 404: `shopify.engineering/building-resilient-systems-at-shopify`, `shopify.engineering/mastering-black-friday-cyber-monday-resiliency-with-load-testing`, `shopify.engineering/scaling-shopify-bfcm`, `honeycomb.io/blog/understanding-distributed-systems-with-the-latency-histogram`, `brooker.co.za/blog/2014/05/19/percentile.html`, `engineering.fb.com/2016/10/10/data-infrastructure/mcrouter-a-memcached-protocol-router-for-scaling-memcached-deployments/`, `danluu.com/tail-latency/`, `blog.cloudflare.com/the-cloudflare-guide-to-extreme-performance/`, `stackoverflow.blog/2023/07/13/performance-engineering/`, `easyperf.net/blog/`, and `brendangregg.com/talks.html`. `lemire.me/blog/` returns HTTP 520.
- Cloud and vendor docs that return 404: `docs.aws.amazon.com/prescriptive-guidance/latest/load-testing/welcome.html`, `docs.aws.amazon.com/wellarchitected/latest/framework/the-pillars-of-the-framework.html`, `cloud.google.com/architecture/framework/system-design/performance` (and its `docs.cloud.google.com` redirect target), `learn.microsoft.com/en-us/azure/app-testing/load-testing/` (bare directory) and `.../how-to-use-a-jmeter-script`, `azure/architecture/best-practices/performance-testing`, `azure/well-architected/performance-efficiency/optimize-scaling`, and `azure/architecture/framework/scalability/performance-test` (which redirects to another 404). The doubled-slug forms of the Azure antipattern pages (for example `antipatterns/busy-database/busy-database`) also return 404; only Noisy Neighbor uses the doubled form.
- Apple: `developer.apple.com/instruments/` and `developer.apple.com/documentation/xcode/instruments` return 404 or an error page; the Instruments user guide at `help.apple.com` is cited instead.
- Moved, with the old URL now broken or redirecting: `facebook.github.io/prophet/` is a soft 404 (use `meta.github.io/prophet/`), `github.com/psf/pyperformance` returns 404 (use `github.com/python/pyperformance`), `docs.kernel.org/arch/x86/resctrl.html` returns 404 (use `docs.kernel.org/filesystems/resctrl.html`), the Node.js guides moved from `nodejs.org/en/learn/` to `nodejs.org/learn/` and some slugs changed in the move (the old event-loop guide path `getting-started/the-nodejs-event-loop-timers-and-nexttick` is 404 at both locations), and `icpe-conf.spec.org` does not resolve (use `icpe.spec.org`).
- `youtube.com/watch?v=_Lf-h5TDTN0`: oEmbed returns 404 (video removed or private), so it was dropped.

**Blocked or unreachable (not machine-verified)**
- Flagged inline with `_(verify)_`, kept because the URLs are clearly canonical:
  - `queue.acm.org/detail.cfm?id=2413037` (Thinking Methodically about Performance), `?id=2927301` (The Flame Graph), and `?id=1809426` (Visualizing System Latency) return 403 to both curl and WebFetch. The IDs match the links on Brendan Gregg's own USE method, flame graph, and heat map pages.
  - The O'Reilly page for The Art of Capacity Planning returns 403 to automated checks; the readable companions linked beside it were verified.
  - `webpagetest.org` returns a "Security Verification" bot-protection page.
  - `clinicjs.org` and the Apple Instruments user guide at `help.apple.com/instruments/mac/current/` return 200 but render with JavaScript only, so their titles could not be read.
- `perfdynamics.com/iBook/gcap.html` and `perfdynamics.com/Manifesto/USLscalability.html` return 403 to curl, but WebFetch loaded both ("Guerrilla Capacity Planning" and "How to Quantify Scalability"), so they are cited without a flag.
- Dropped because the pages are bot-walled or error out:
  - 16 other `oreilly.com/library/view/` book pages (all 403 "Access Denied"); publisher or author pages are cited instead.
  - `cacm.acm.org/practice/the-flame-graph/`, `cacm.acm.org/practice/thinking-methodically-about-performance/`, and `cacm.acm.org/research/the-tail-at-scale/` (403).
  - Two `dl.acm.org/doi/...` links (403 "Just a moment...") and `peerj.com/preprints/3507/` (403).
  - `shipilev.net/talks/` (403), `openbenchmarking.org` (403), and `wiki.linuxfoundation.org/networking/netem` (403; the tc-netem man page is cited instead).
  - `api.github.com/repos/ray-project/llmperf` (403 from the API; the repository page is cited).
  - `docs.webpagetest.org`, `book.easyperf.net/perf_book`, and `products.easyperf.net` fail TLS certificate verification.
- Not usable for automated checking: `university.blazemeter.com` (JavaScript-only), Open Library (bot check), the Google Books API (quota exhausted), and Test Automation University (no machine-visible performance courses).
- The Tsung documentation is served over plain HTTP only (HTTPS fails certificate verification), so its links use `http://`.

**Gaps and caveats**
- Missing coverage:
  - There is no vendor page for volume testing (Wikipedia is the only source in [section 2](#2-performance-test-types)), no BlazeMeter page for breakpoint or smoke testing, and no k6 scalability-testing page.
  - Wikipedia has no articles titled Spike testing, Capacity testing, Coordinated omission, or Universal scalability law.
  - The Gatling Academy no longer exists.
  - The only tool-comparison article that survived verification is BlazeMeter's `open-source-load-testing-tools`.
  - There is no working cassandra-stress doc URL and no NATS benchmarking doc URL.
  - No free link was found for Ousterhout's "Always Measure One Level Deeper"; the Mytkowicz et al. PDF is a course-hosted mirror at `users.cs.northwestern.edu`.
  - No LLM-specific k6 or Locust guide was confirmed beyond the NIM metrics note that k6 can report time to first token.
- Video and speaker attribution:
  - YouTube watch pages were rate-limited during checking, so existence, title, and channel were confirmed through oEmbed and durations came from video metadata.
  - The CNCF RED talk year (2017) is inferred from the upload date.
  - Speaker not stated: Grafana's recording of the RED talk (`zk77VS98Em8`), the GPU MODE profiling lecture (`SKV6kDk1s94`), and the Anyscale vLLM talk (`5ZlavKF_98U`).
  - Year or venue not stated: the Locust talk at PyCon Sweden (`G03B4ZM93bs`, no year), Gregg's Java Mixed-Mode Flame Graphs talk (`BHA65BqlqSk`, no venue), and Mark Moyou's AI Engineer talk (`9tvJ_GYJA-o`, no year).
  - The two Shipilev talks (`SKPdqgD1I2U`, `x3Vlze1mUj4`) have no abstract, so their descriptions are based on the titles.
- Link and source caveats:
  - `big-ann-benchmarks.com` renders without a readable title (the repository is cited too).
  - Wikipedia and Microsoft patterns and practices URLs contain parentheses, written as `%28` and `%29` so Markdown renders them.
  - sre.google page titles are SEO-mangled; the real chapter names are used in the link text.
  - Netflix Tech Blog links use the clean URL without Medium's `?gi=` tracking suffix.
  - The Kafka documentation entry point is the unversioned `/intro/`; the versioned `/44/` pages will need a version bump when a newer documentation set is published.
- LLM and benchmark caveats:
  - AIPerf and GenAI-Perf exclude the first token from inter-token latency, while LLMPerf and the Anyscale post count it, so numbers from the two families are not directly comparable.
  - The OpenTelemetry GenAI conventions are at Development status in a separate repository, and metric names have already changed once.
  - The Hugging Face `optimum/llm-perf-leaderboard` Space renders only a loader, so it was not cited.
  - The InferenceX web dashboard is unofficial; the repository is cited.
  - Vector database result pages (Qdrant, Weaviate) are vendor-run.
  - SPEC CPU 2026 is licensed, not free.
  - Gregg's EC2 tunables date from 2017.
  - The Confluent partitions post is older and carries a banner pointing to newer posts.
  - The Bedrock latency-optimized inference page still labels the feature a preview.
  - The vLLM docs "latest" is a developer-preview build, the vLLM Paged Attention page is historical, and the `benchmarks/` directory on GitHub is a stub that points to the CLI docs.
  - The MLPerf docs page on docs.mlcommons.org lists benchmarks "as of v5.0 round" while the results pages show V6.1, and the LoadGen README says nothing about arrival distributions or latency percentiles.
- Books, courses, and events ([section 12](#12-books-courses-and-talks)):
  - Algorithms for Modern Hardware still says "upcoming", and its progress note dates from 2022.
  - Fast by Default is early access, so chapters can change.
  - The NVIDIA Deep Learning Performance documentation dates from February 2023.
  - The rewritten edition of the SRE book is not free online; the original book and the workbook are.
  - The Computer Enhance site is a Substack, so check which lessons are free.
  - P99 CONF is vendor-run, and CMG leans toward mainframe and enterprise IT.
  - ICPE, SREcon, and P99 CONF dates are volatile; confirm on the event site.
  - The perf-book author's own product page has a certificate error and is not linked.

---

**See also:** [Performance concepts (overview)](README.md) · [Backend resource map: observability](../backend/resources.md#16-observability-opentelemetry-prometheus-grafana-three-pillars) · [Backend resource map: performance and scalability](../backend/resources.md#20-performance-and-scalability-fundamentals-load-balancing-scaling-statelessness) · [System Design](../system-design/README.md) · [System Design practice problems](../system-design/practice-problems.md) · [Distributed Systems](../distributed-systems/README.md) · [DevOps / SRE](../devops-sre/README.md) · [Troubleshooting](../troubleshooting/README.md)

_Links verified 2026-12-17. Found a dead link or a better resource? PRs welcome._
