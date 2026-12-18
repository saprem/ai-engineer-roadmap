# Case Studies — Production Systems Worth Dissecting

Textbook answers sound junior. **"Here's how Netflix / Uber / Discord actually did it"** sounds senior.
This section is a list of landmark, real-world systems to study until you can whiteboard them and cite
the tradeoffs. The full, link-verified reading list lives in
[resources/company-engineering-blogs.md](../resources/company-engineering-blogs.md); use this page as the
**curated shortlist + how to study them.**

## How to dissect a case study (for each one, answer:)
1. **What problem** were they solving, and at what **scale** (numbers)?
2. **Key design decisions** and the **tradeoffs** — what did they optimize for, what did they give up?
3. **What broke / what was hard** — failure modes, migrations, lessons.
4. **What you'd reuse** in an interview answer — the transferable pattern.

Keep a one-paragraph summary of each in your own notes. In a design round, drop one as evidence.

## A starter shortlist (study these first)
- **Netflix** — microservices, resilience (Hystrix/circuit breakers, chaos engineering), the CDN
  (Open Connect), and data pipelines. The canonical "reliability at scale" source.
- **Uber** — geospatial dispatch, moving to microservices, schemaless/datastores, and real-time systems.
- **Discord** — scaling to millions of concurrent users; storing trillions of messages (Cassandra →
  ScyllaDB); Elixir/Rust choices.
- **Stripe** — API design, **idempotency**, correctness and consistency for money, reliability culture.
- **Airbnb** — search/ranking, service-oriented migration, data infra, and their design systems.
- **Google** — the **SRE books** (free), Spanner (global consistency), MapReduce/Bigtable lineage.
- **Amazon/AWS** — the **Builders' Library** (timeouts/retries/jitter, workload isolation), DynamoDB.
- **Cloudflare / Slack / Shopify / Meta / LinkedIn / Pinterest** — rich incident write-ups and
  scaling stories (see the blogs list).

## The canon — landmark studies to know cold

If you study nothing else, study these. They come up *by name* in senior/lead interviews, and being able
to retell one in ~90 seconds — **problem → decision → tradeoff → outcome** — is worth more than a dozen
shallow mentions. Links below are the **primary sources**; several also appear in fuller context in the
resource maps.

**Scaling & data**
- **Discord — storing *trillions* of messages.** Cassandra → ScyllaDB, read-coalescing, hot-partition defense; the reference database-migration story. → [post](https://discord.com/blog/how-discord-stores-trillions-of-messages) (plus the 2017 "billions" original).
- **Figma — sharding Postgres.** Horizontal sharding of a single Postgres *without* a rewrite — shard-key choice, cross-shard avoidance, skew. → [post](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)
- **Shopify — the modular monolith.** Keeping a huge Rails monolith maintainable with enforced internal boundaries instead of defaulting to microservices. → [Deconstructing the Monolith](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity)
- **WhatsApp — a tiny team at huge scale.** ~50 engineers, hundreds of millions of users, Erlang/FreeBSD — the "do more with less" legend. → [High Scalability retrospective](https://highscalability.com/the-whatsapp-architecture-facebook-bought-for-19-billion/) _(secondary/retrospective — the famous team-size figures are widely cited, not from a first-party postmortem)_

**Reliability & operations**
- **Netflix — chaos engineering.** Deliberately inject failure in production to prove resilience (Chaos Monkey → the whole discipline). → [Principles of Chaos](https://principlesofchaos.org/) · [Chaos Monkey](https://github.com/Netflix/chaosmonkey)
- **Google — the SRE books.** SLOs, error budgets, toil, overload, cascading failure — the vocabulary the whole industry borrowed. Free online. → [sre.google/books](https://sre.google/books/) · [SRE Book TOC](https://sre.google/sre-book/table-of-contents/)
- **Stripe — API design for money.** Idempotency keys and zero-downtime online migrations: correctness under retries and under change. → [Idempotency](https://stripe.com/blog/idempotency) · [Online migrations](https://stripe.com/blog/online-migrations)
- **Cloudflare — postmortems.** The gold standard of public incident write-ups; the July 2 2019 regex catastrophic-backtracking outage is the canonical one. → [July 2 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/) · many more in the [Failure Casebook](failure-casebook.md).

**Philosophy & numbers**
- **Zerodha — boring tech, deliberately.** India's largest broker on a small, boring, mostly-open-source stack; scale through simplicity, not fashion. → [Scaling with common sense](https://zerodha.tech/blog/scaling-with-common-sense/) (and their Aug-2019 OMS-overload postmortem in the [Casebook](failure-casebook.md)).
- **37signals — leaving the cloud.** The highest-profile cloud *repatriation* and the sharpest counter-argument to "cloud by default." → full entry under **[Reliability tradeoffs](#reliability-tradeoffs-worth-arguing-in-an-interview)** below.
- **Jeff Dean — "latency numbers every programmer should know."** Memorize the orders of magnitude (L1 vs RAM vs SSD vs network vs cross-datacenter); they anchor every back-of-envelope estimate. → [jboner gist](https://gist.github.com/jboner/2841832) · [interactive, by year](https://colin-scott.github.io/personal_website/research/interactive_latency.html)

---

## Incident vocabulary — the terms interviewers listen for

Senior engineers name failure modes precisely. Learn these cold; each has a real example in the
catalog below.

- **Hot partition / hot key / hotspot.** One shard, key, or partition gets a disproportionate share of
  traffic (the "celebrity problem"): a single Discord channel, a viral tweet, a tenant 100× bigger than
  the rest. The cluster looks under-utilized on average while one node melts. Fixes: better shard keys,
  key-salting, adaptive capacity, splitting hot items.
- **Throttling & rate limiting.** Deliberately rejecting or delaying requests above a quota to protect a
  system (token bucket, leaky bucket, sliding window; per-tenant/per-key limits; `429 Too Many Requests`
  + `Retry-After`). *Rate limiting* is the policy; *throttling* is the act of slowing/shedding.
- **Load shedding / admission control / brownout.** Under overload, drop or degrade *low-value* work so
  *high-value* work still meets SLO. A server that accepts everything at overload serves *nothing* well.
- **Backpressure.** Propagating "slow down" upstream (bounded queues, blocking, credits) instead of
  letting work pile up unbounded. The opposite of backpressure is an unbounded queue — i.e. a latent
  outage.
- **Cascading failure.** One component's failure overloads its neighbors, which fail and overload theirs
  — the blast radius grows until the whole system is down.
- **Retry storm / retry amplification.** Clients retrying a struggling service multiply its load exactly
  when it can least handle it. Mitigate with capped retries, **exponential backoff + jitter**, retry
  budgets, and circuit breakers.
- **Metastable failure.** A system stuck in a bad-but-stable state that *persists after the original
  trigger is gone*, held up by a sustaining feedback loop (usually retries). You can't fix it by removing
  the trigger — you must break the loop (shed load, drain queues).
- **Thundering herd / cache stampede / dogpile.** A popular cache entry expires (or a service restarts
  cold) and thousands of clients simultaneously hit the origin/DB. Mitigate with request coalescing,
  leases/locks, staggered TTLs, and serve-stale-while-revalidate.
- **Coordinated omission.** (See [Performance Engineering](../performance-engineering/README.md).) A
  measurement bug that *hides* the worst latency — the sibling of these runtime failures.
- **Noisy neighbor / blast radius / shuffle sharding / cell-based architecture.** Multi-tenant isolation:
  stop one tenant or one bad request from taking everyone down. **Shuffle sharding** and **cells** shrink
  how many customers any single failure can touch.
- **Gray failure / partial failure.** The system is "up" by its own health check but failing for users
  (slow disk, packet loss, a degraded AZ). The hardest kind to detect and the cause of many long outages.
- **Split-brain.** A partition leaves two nodes both believing they're primary; writes diverge and must
  be reconciled (or are lost). Classic in mis-tuned failover/consensus.

---

## Production failures, indexed by pathology (real war-stories to cite)

Each link is a public write-up. Read it against the four dissection questions, and keep the **root
cause + the fix** in your notes — that one-liner is what wins a design round.

> **Going deeper?** This is the curated shortlist. For the exhaustive, pattern-indexed version — **448
> link-checked entries across 13 sections** (every pathology below, plus timeouts/backoff, data-layer
> incidents, AI/LLM-in-production failures, and a large landmark-outage index) — see the
> **[Failure Casebook](failure-casebook.md)**.

### Hot partitions, hot keys & sharding pain
- **[How Discord Stores Trillions of Messages](https://discord.com/blog/how-discord-stores-trillions-of-messages)** — *Discord, 2023.* Cassandra → ScyllaDB migration; a data-services layer in Rust **coalesces** concurrent reads for the same key so a **hot partition** (one busy channel) can't stampede the DB. The canonical hot-partition story.
- **[How Discord Stores Billions of Messages](https://discord.com/blog/how-discord-stores-billions-of-messages)** — *Discord, 2017.* The original Cassandra design: **supernodes/hot partitions**, tombstone pain, and why bucketing the partition key matters.
- **[How Figma's Databases Team Lived to Tell the Scale](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)** — *Figma, 2024.* Horizontally sharding Postgres: choosing shard keys, avoiding cross-shard transactions, and handling skew. A modern, interview-perfect sharding narrative.
- **[Sharding Postgres at Notion](https://www.notion.com/blog/sharding-postgres-at-notion)** — *Notion, 2021.* Splitting one Postgres into many logical shards; picking the partition key (by workspace) to spread load — and the later re-shard.
- **[DynamoDB: Choosing the Right Partition Key](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html)** — *AWS docs.* The practical rules for avoiding hot keys; pairs with **adaptive capacity**.
- **[Amazon DynamoDB: A Scalable, Predictably Performant… Database (USENIX ATC '22)](https://www.usenix.org/conference/atc22/presentation/elhemali)** — *AWS, 2022.* How DynamoDB detects and splits **hot partitions** automatically (adaptive capacity, burst, split-for-consumption). Deep and quotable.

### Throttling & rate limiting
- **[Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)** — *Stripe.* Four limiter types (request-rate, concurrency, fleet-usage load shedder, worker-utilization) and *when to use which*. The reference answer to "how would you rate-limit this API?"
- **[Counting things, a lot of different things (sliding-window rate limiting)](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)** — *Cloudflare.* How Cloudflare built accurate rate limiting with a memory-cheap **sliding window** at edge scale.
- **[Rate limits for the GitHub REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)** — *GitHub docs.* Real-world quota semantics: primary vs **secondary/abuse** limits, headers, and backoff — exactly the contract you design against.
- **[Fairness in multi-tenant systems](https://aws.amazon.com/builders-library/fairness-in-multi-tenant-systems/)** — *AWS Builders' Library.* Keeping one heavy tenant from starving the rest — admission control and fair-share quotas.

### Overload, load shedding & backpressure
- **[Using load shedding to avoid overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)** — *AWS Builders' Library.* Reject early and cheaply so the server keeps serving at its capacity ceiling instead of collapsing past it.
- **[Handling Overload (Google SRE book, ch. 21)](https://sre.google/sre-book/handling-overload/)** — *Google.* Request cost, criticality, client-side throttling, and graceful degradation.
- **[Performance Under Load (adaptive concurrency limits)](https://netflixtechblog.medium.com/performance-under-load-cb0cd42f3f93)** — *Netflix.* TCP-congestion-style **adaptive concurrency limits** that find the safe in-flight count automatically — self-tuning load shedding. _(Medium; free to read)_
- **[Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/)** — *AWS Builders' Library.* Why unbounded queues are latent outages, and how to bound/drain them (the backpressure story).

### Cascading failures, retry storms & metastable failures
- **[Addressing Cascading Failures (Google SRE book, ch. 22)](https://sre.google/sre-book/addressing-cascading-failures/)** — *Google.* The definitive chapter: overload → resource exhaustion → spread; how to stop it and recover.
- **[Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)** — *AWS Builders' Library.* The playbook for *not* turning a blip into a retry storm.
- **[Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)** — *AWS.* The short, experiment-backed case for adding **jitter** so clients don't resynchronize into a thundering herd.
- **[Avoiding fallback in distributed systems](https://aws.amazon.com/builders-library/avoiding-fallback-in-distributed-systems/)** — *AWS Builders' Library.* Why "fallback" paths often make outages worse, not better.
- **[Metastable Failures in Distributed Systems (HotOS '21)](https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf)** — *Bronson et al.* The paper that named it: a system stuck down by a self-sustaining loop even after the trigger clears.
- **[Metastable Failures in the Wild (OSDI '22)](https://www.usenix.org/conference/osdi22/presentation/huang-lexiang)** — *Huang et al.* Real production metastable outages, categorized — the empirical follow-up.

> The classic **ACM Queue — *Fail at Scale* (Ben Maurer, Facebook)** is a superb companion here, but
> ACM blocks automated link-checks, so it's named-not-linked — search the title.

### Thundering herd & cache stampede
- **[Scaling Memcache at Facebook (NSDI '13)](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf)** — *Facebook.* **Leases** to stop a cache miss turning into a stampede, plus stale-set prevention — the landmark caching paper.
- **[Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/)** — *AWS Builders' Library.* Stampede, cold caches, modal behavior, and why a cache can become a liability.

### Multi-tenant isolation & blast-radius reduction
- **[Workload isolation using shuffle-sharding](https://aws.amazon.com/builders-library/workload-isolation-using-shuffle-sharding/)** — *AWS Builders' Library.* The combinatorics trick that shrinks how many customers any one bad actor or failure can touch.
- **[Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)** — *AWS Builders' Library.* Surviving an AZ loss *without* needing to make changes during the failure.
- **[Reliability, constant work, and a good cup of coffee](https://aws.amazon.com/builders-library/reliability-and-constant-work/)** — *AWS Builders' Library.* Why **constant-work** designs (no retries, no failover spikes) are so robust — one of the best mental models here.
- **[Implementing health checks](https://aws.amazon.com/builders-library/implementing-health-checks/)** — *AWS Builders' Library.* Deep vs shallow checks and how bad health checks *cause* **gray-failure** outages.

### Landmark outages & postmortems (root cause tagged)
Read these for the *shape* of real incidents — detection, mitigation, and the fix. Each tag is the core cause.
- **[Amazon S3 Service Disruption, us-east-1 (Feb 2017)](https://aws.amazon.com/message/41926/)** — *AWS.* **Operator typo** in a runbook removed more capacity than intended; index + placement subsystems needed a full restart. Birth of a thousand "it's always DNS… or a fat-finger" jokes.
- **[Amazon Kinesis Event, us-east-1 (Nov 2020)](https://aws.amazon.com/message/11201/)** — *AWS.* Adding front-end capacity hit an **OS thread limit**; the failure cascaded into Cognito, CloudWatch, and more.
- **[AWS us-east-1 Outage (Dec 7 2021)](https://aws.amazon.com/message/12721/)** — *AWS.* **Automated scaling** of an internal network triggered a surge of connection attempts that congested the internal network and impaired the control plane/APIs.
- **[Cloudflare outage (July 2 2019)](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/)** — *Cloudflare.* A WAF rule's **regex catastrophic backtracking** spiked CPU to 100% globally. The canonical "a regex took down the internet" story.
- **[Cloudflare outage (June 21 2022)](https://blog.cloudflare.com/cloudflare-outage-on-june-21-2022/)** — *Cloudflare.* A **network/BGP config change** during a data-center standardization took 19 core data centers offline.
- **[Cloudflare control-plane & analytics outage (Nov 2023)](https://blog.cloudflare.com/post-mortem-on-cloudflare-control-plane-and-analytics-outage/)** — *Cloudflare.* A **data-center power failure** plus insufficient control-plane resilience; great on dependency mapping and DR assumptions.
- **[GitHub post-incident analysis (Oct 21 2018)](https://github.blog/news-insights/company-news/oct21-post-incident-analysis/)** — *GitHub.* A 43-second **network partition** triggered a MySQL (Orchestrator) failover that **split** write state across coasts; 24h+ reconciling data. Textbook **split-brain**.
- **[Slack's Outage on January 4th 2021](https://slack.engineering/slacks-outage-on-january-4th-2021/)** — *Slack.* First Monday back from holidays: a **traffic spike** outran AWS Transit Gateway scaling and overloaded the provisioning service — with the dashboards themselves degraded. A masterclass in degraded-visibility debugging.
- **[Meta/Facebook global outage (Oct 4 2021)](https://engineering.fb.com/2021/10/04/networking-traffic/outage/)** and the **[technical details](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/)** — *Meta.* A maintenance command **withdrew BGP routes** to FB's DNS, pulling FB/IG/WhatsApp off the internet for ~6h — and locking staff out of tools and buildings.
- **[GitLab.com Database Incident (Jan 31 2017)](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/)** — *GitLab.* An engineer **deleted the primary DB directory** during a replication-lag incident, then found **five backup methods all broken**. The gold standard of radically transparent postmortems — read it for the backups lesson alone.
- **[Roblox return to service (Oct 28–31 2021), 73-hour outage](https://about.roblox.com/newsroom/2022/01/roblox-return-to-service-10-28-10-31-2021)** — *Roblox.* **Consul** (service discovery) under new load hit a **contention bug** in its storage engine; a textbook **metastable** meltdown that couldn't be fixed by simply removing load.
- **[Datadog multi-region outage (Mar 8 2023)](https://www.datadoghq.com/blog/2023-03-08-multiregion-infrastructure-connectivity-issue/)** — *Datadog.* A **systemd update** caused `systemd-networkd` to delete routes, disconnecting tens of thousands of nodes across regions *simultaneously* — a correlated-failure lesson.
- **[Summary of the June 8 2021 outage](https://www.fastly.com/blog/summary-of-june-8-outage)** — *Fastly.* A customer **config change** tripped a **latent bug** from an earlier deploy, erroring ~85% of the CDN globally within a minute. Why latent bugs + a trigger = sudden global outage.

### Data-layer & migration incidents
- **[Online migrations at scale](https://stripe.com/blog/online-migrations)** — *Stripe.* The 4-phase dual-write/backfill/read-switch pattern for changing a live datastore with zero downtime — the answer to "how do you migrate a hot table?"
- **[Idempotency: scaling with reliability](https://stripe.com/blog/idempotency)** — *Stripe.* Idempotency keys so **retries** (which you *will* have) don't double-charge — correctness under failure.
- *See also the GitLab DB incident above* — the definitive data-loss / backups postmortem.

### Reliability tradeoffs worth arguing in an interview
- **[Why Discord is switching from Go to Rust](https://discord.com/blog/why-discord-is-switching-from-go-to-rust)** — *Discord.* GC pauses caused **latency tail spikes** every 2 minutes; rewriting in Rust removed them. A concrete "tail latency vs language runtime" story.
- **[Rethinking Netflix's Edge Load Balancing](https://netflixtechblog.com/rethinking-netflix-edge-load-balancing-e3c3a7e97b34)** — *Netflix.* Choice-of-2 + server-reported load + probation to route around slow/overloaded instances (**gray failure** mitigation at the LB).
- **[Goodbye Microservices: from 100s of problem children to 1 superstar](https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices)** — *Segment (now Twilio).* The honest reverse: microservices' operational cost drove them *back* to a monolith. Great for "when is a monolith the right call?"
- **[Building resilient payment systems](https://shopify.engineering/building-resilient-payment-systems)** — *Shopify.* Idempotency, reconciliation, and capturing payments reliably through partial failures.
- **[Why we're leaving the cloud](https://world.hey.com/dhh/why-we-re-leaving-the-cloud-654b47e0)** · **[We have left the cloud](https://world.hey.com/dhh/we-have-left-the-cloud-251760fb)** · **[the FAQ](https://world.hey.com/dhh/the-big-cloud-exit-faq-20274010)** — *37signals (DHH), 2022–2023.* The highest-profile **cloud repatriation**: Basecamp/HEY left the big clouds for owned hardware, citing a ~$3.2M/yr cloud bill and a projected multi-million-dollar saving. The interview-grade counter to "cloud by default" — but argue it *honestly*: it rewards **steady, predictable** load and existing ops muscle, and says little about spiky or early-stage workloads. _(opinionated first-party; read it as a tradeoff, not gospel)_

---

## AI/LLM-in-production case studies (your differentiator)
- Provider engineering guides on **building agents**, RAG, and evals (OpenAI, Anthropic).
- Companies writing about **RAG, LLM serving, evals, and cost/latency** in production — these are the
  freshest, most interview-relevant material for AI roles. Curated in
  [resources/company-engineering-blogs.md](../resources/company-engineering-blogs.md).
- The same pathologies hit AI systems *harder*: provider **rate limits** (429s), **GPU saturation** as a
  hot resource, **retry storms** against slow model endpoints, and **queue backlogs** when inference is
  the bottleneck. See the distributed-queue-for-LLM-rate-limits and MCP-tooling write-ups in
  [MCP & AI Tooling](../mcp-and-ai-tools/README.md), and the inference-perf levers in
  [Performance Engineering](../performance-engineering/README.md#ai-llm--inference-performance).
- Dissect each with the same four questions **plus**: how did they **evaluate** quality, control **cost/
  latency**, and handle **failure/safety**? (ties to
  [ai-engineering §5–7](../ai-engineering/llm-and-agents.md#5-evaluation-the-real-skill)).

## Where to find great ones continuously
- **InfoQ**, **The Morning Paper** archive, **High Scalability**, company engineering blogs, and the
  "{company} engineering blog" sites directly. Aggregators and exact links are in
  [resources/company-engineering-blogs.md](../resources/company-engineering-blogs.md).

Study 1–2 per week during the [12-week plan](../plan/12-week-plan.md) — especially in Weeks 3, 8, and 9.

---

_Links verified 2026-12-18 (browser-UA HTTP check; benign same-company redirects — Notion `.so→.com`,
Segment→Twilio, AWS Builders' Library→Builder Center — resolved to the canonical URL). The broader
machine-verified sweep is now shipped as the **[Failure Casebook](failure-casebook.md)** — 448 entries,
13 sections._
