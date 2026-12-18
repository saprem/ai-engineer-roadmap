# 🏢 Company Engineering Blogs

Reading how real companies **built, broke, and fixed systems at scale** is the difference between
textbook interview answers and credible ones. Mine these for system-design case studies, failure modes,
and "how they actually did it" stories — then name the specific post and tradeoff in your interview
("this is the Cloudflare regex-backtracking failure mode", "sharding Postgres like Notion did").

> **Verified 2026-12-17.** Every link on this page was fetched that day; **649 of 664** candidate URLs
> confirmed (HTTP 200 + a page title/body matching the claim), and a random 30-link re-check returned
> **30/30**. The 15 that couldn't be confirmed behind bot challenges (Vercel, Etsy, Quastor, four
> RedditEng pages) are flagged `_(verify)_`. This is the **highest-signal subset** (~260 posts across
> 80+ orgs) — curated, not every post a company has written.
>
> **Flag legend:** **[AI]** = especially relevant to AI-engineer loops (RAG, evals, serving, agents, ML
> infra) · `HN n` = Hacker News score (Algolia API) as a popularity signal, *not* an endorsement ·
> _(vendor claim)_ = a speedup/saving/benchmark only the company reported — understand the method before
> you cite it · _(anecdotal)_ = a third-party retelling; prefer the primary post it cites ·
> _(paywalled preview)_ = only the free preview is readable · _(verify)_ = not independently confirmed
> (title/description inferred from the URL or an HN submission).

**Jump to:** [How to use](#how-to-use-this-page) · [Start here](#start-here--aggregators--failure-banks) · [Already cited](#already-cited-elsewhere-in-this-repo) · [Classic orgs](#classic-engineering-orgs) · [More companies](#more-companies) · [AI labs & infra](#ai-labs-and-ai-infra-companies) · [Newsletters & lists](#aggregators-newsletters--curated-lists) · [Foundational](#foundational-reading-aws-and-google-sre) · [Link hygiene](#link-hygiene-moved-hosts)

---

## How to use this page

- Pick a system close to what you're designing, read 1–2 landmark posts, and extract four things: the
  **requirements**, the **bottleneck**, the **tradeoff** they made, and **what failed**. Add each to your
  design notes and to the [practice-problem catalog](../system-design/practice-problems.md).
- Favor **postmortems** — they teach failure modes you can name in an interview.
- Treat _(vendor claim)_ numbers skeptically: they're real talking points, but know the method behind the
  headline before you repeat it.

## Start here — aggregators & failure banks

- **[kilimchoi/engineering-blogs](https://github.com/kilimchoi/engineering-blogs)** — the master directory
  of company + individual engineering blogs (~39k stars; broad but stale, last pushed Aug 2024).
- **[upgundecha/howtheysre](https://github.com/upgundecha/howtheysre)** — curated SRE practices,
  postmortems, and tooling by company (~9.9k stars, pushed Sep 2026).
- **[danluu/post-mortems](https://github.com/danluu/post-mortems)** — a huge collection of real outage
  postmortems (~12.8k stars, pushed Aug 2026).
- **[k8s.af](https://k8s.af/)** — Kubernetes failure stories.
- **[SRE Weekly](https://sreweekly.com/)** — weekly newsletter of reliability and incident-response links.

## Already cited elsewhere in this repo

These are referenced from other pages (backend map, case studies, AI pages); listed here so this page
stands alone.

- **[AI]** [Netflix — Inference from classical ML to LLMs](https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1) — model serving evolving to LLMs in production.
- [Netflix — Linux performance analysis in 60,000 ms](https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55) — the canonical first-60-seconds triage checklist.
- [Google — The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) — why p99 latency dominates at scale and how to fight it.
- **[AI]** [Salesforce — Agentforce query-driven observability](https://engineering.salesforce.com/reducing-agentforce-ai-debugging-from-two-weeks-to-same-day-with-query-driven-observability/) — debugging AI agents in production.

---

## Classic engineering orgs

*New posts beyond the ones already cited above.*

### Netflix — [netflixtechblog.com](https://netflixtechblog.com/)
- [Building a Resilient Data Platform with Write-Ahead Log](https://netflixtechblog.com/building-a-resilient-data-platform-with-write-ahead-log-at-netflix-127b6712359a) — generic WAL layer adding durability, retries and delay queues to data stores.
- [Keeping Netflix Reliable Using Prioritized Load Shedding](https://netflixtechblog.com/keeping-netflix-reliable-using-prioritized-load-shedding-6cc827b02f94) — sheds low-priority requests first so the system recovers while serving viewers.
- [Netflix's Distributed Counter Abstraction](https://netflixtechblog.com/netflixs-distributed-counter-abstraction-8d0c45eb66b2) — distributed counting service built on TimeSeries, with low-latency reads.
- [Foundation Model for Personalized Recommendation](https://netflixtechblog.com/foundation-model-for-personalized-recommendation-1a0bd8e02d39) — replacing many specialized recommenders with one foundation model. **[AI]**

### Uber — [uber.com/blog/engineering](https://www.uber.com/blog/engineering/)
- [Meet Michelangelo: Uber's Machine Learning Platform](https://www.uber.com/blog/michelangelo-machine-learning-platform) — origin of Uber's end-to-end ML-as-a-service platform. **[AI]**
- [How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/blog/optimizing-ubers-agent-skills) — evaluating a million monthly agent skill runs across 5,000 skills. **[AI]**
- [Migrating Uber's Ledger Data from DynamoDB to LedgerStore](https://www.uber.com/blog/migrating-from-dynamodb-to-ledgerstore) — moving over a trillion ledger entries between datastores.
- [Upgrading Uber's MySQL Fleet to version 8.0](https://www.uber.com/blog/upgrading-ubers-mysql-fleet) — fleet-wide MySQL 8.0 upgrade: strategy and lessons.

### Airbnb — [airbnb.tech](https://airbnb.tech/)
- [Eval-driven development: lessons from evaluating GenAI at scale](https://airbnb.tech/ai-ml/eval-driven-development-lessons-from-evaluating-genai-at-scale) — treating evaluation as a first-class discipline for GenAI products. **[AI]**
- [Frontier quality at 1% of the cost: a production benchmark of LLM classifiers](https://airbnb.tech/ai-ml/frontier-quality-at-1-of-the-cost-a-production-benchmark-of-llm-classifiers) — fine-tuned small model matches frontier APIs on production classification. **[AI]** · _(vendor claim)_
- [How Airbnb evaluates coding models](https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models) — benchmarks from engineers' real usage compare cost and effectiveness. **[AI]**
- [Beyond synthetic testing: capturing and replaying real database workloads](https://airbnb.tech/infrastructure/beyond-synthetic-testing-capturing-and-replaying-real-database-workloads-at-airbnb) — capturing production DB traffic and replaying it for load tests and upgrades.

### Meta — [engineering.fb.com](https://engineering.fb.com/)
- [TAO: The power of the graph](https://engineering.fb.com/2013/06/25/core-infra/tao-the-power-of-the-graph/) — the geo-distributed graph store behind the social graph.
- [Migrating Facebook to MySQL 8.0](https://engineering.fb.com/2021/07/22/data-infrastructure/mysql/) — migrating a huge MySQL fleet to 8.0 and the surprises met. · HN 521
- [Sapling: Source control that's user-friendly and scalable](https://engineering.fb.com/2022/11/15/open-source/sapling-source-control-scalable/) — Git-compatible source control built for the world's largest repositories. · HN 926
- [How Meta trains large language models at scale](https://engineering.fb.com/2024/06/12/data-infrastructure/training-large-language-models-at-scale-meta/) — hardware, failures, and networking challenges of training LLMs at scale. **[AI]** · HN 404

### Stripe — [stripe.dev/blog](https://stripe.dev/blog/topic/engineering)
*`stripe.com/blog` geo-redirects by locale; newer engineering posts live on `stripe.dev/blog`.*
- [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters) — classic on request rate limiters and load shedders for API reliability.
- [APIs as infrastructure: future-proofing Stripe with versioning](https://stripe.com/blog/api-versioning) — how Stripe evolves its API without breaking existing integrations.
- [Fast and flexible observability with canonical log lines](https://stripe.com/blog/canonical-log-lines) — one structured, queryable log line per request.
- [Meet Stripe's Knowledge AI Platform](https://stripe.dev/blog/meet-stripes-knowledge-ai-platform) — agent platform for non-coding knowledge work. **[AI]**

### Dropbox — [dropbox.tech](https://dropbox.tech/)
- [How we migrated Dropbox from Nginx to Envoy](https://dropbox.tech/infrastructure/how-we-migrated-dropbox-from-nginx-to-envoy) — old Nginx edge versus Envoy across engineering and operational dimensions. · HN 427
- [Boosting Dropbox upload speed and improving Windows' TCP stack](https://dropbox.tech/infrastructure/boosting-dropbox-upload-speed) — debugging slow Windows uploads with Microsoft, leading to a TCP-stack fix. · HN 261
- [Cannes: How ML saves us $1.7M a year on document previews](https://dropbox.tech/machine-learning/cannes--how-ml-saves-us--1-7m-a-year-on-document-previews) — ML predicts document-preview needs. **[AI]** · HN 201 · _(vendor claim)_

### Discord — [discord.com/category/engineering](https://discord.com/category/engineering)
- [How Discord Stores Billions of Messages](https://discord.com/blog/how-discord-stores-billions-of-messages) — original Cassandra-era design for storing all chat history forever. · HN 204
- [How Discord Indexes Billions of Messages](https://discord.com/blog/how-discord-indexes-billions-of-messages) — building message search in-house after managed search blew the budget.
- [How Discord Supercharges Network Disks for Extreme Low Latency](https://discord.com/blog/how-discord-supercharges-network-disks-for-extreme-low-latency) — combining local SSDs with network disks. · HN 551

### Cloudflare — [blog.cloudflare.com](https://blog.cloudflare.com/)
- [Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/) — classic post-mortem: a WAF regex backtracked and exhausted CPU globally.
- [Understanding how Facebook disappeared from the Internet](https://blog.cloudflare.com/october-2021-facebook-outage/) — Cloudflare's outside view of Facebook's BGP and DNS disappearance. · HN 1226
- [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) — the plan to be fully post-quantum in 2027. · HN 930
- [Open-sourcing Infire: building an inference engine in Rust](https://blog.cloudflare.com/open-sourcing-infire/) — Rust inference engine with disaggregated prefill over RDMA. **[AI]**

### Salesforce — [engineering.salesforce.com](https://engineering.salesforce.com/)
- [Rebuilding Agentforce's Brain: Inside Its Next-Generation AI Reasoning Engine](https://engineering.salesforce.com/rebuilding-the-brain-of-agentforce-inside-its-next-generation-ai-reasoning-engine) — next-generation reasoning engine behind Agentforce, told by its engineers. **[AI]**
- [Autonomous AI Agents: 3X Serving Throughput, 39% Less Memory](https://engineering.salesforce.com/autonomous-ai-agents-unlock-hidden-performance-gains-3x-serving-throughput-39-less-training-memory) — agents tuning mature code for throughput and memory gains. **[AI]** · _(vendor claim)_
- [Real-time SLOs: AI-Assisted Engineering, Faster Detection](https://engineering.salesforce.com/operationalizing-slos-with-ai-service-degradation-detection-in-under-5-minutes) — Flink-based real-time SLOs detect service degradation in 2–5 minutes. · _(vendor claim)_

---

## More companies

### Shopify — [shopify.engineering](https://shopify.engineering/)
- [Native is now the future of mobile at Shopify](https://shopify.engineering/back-to-native) — coding agents shifted mobile costs; Shopify moves from React Native to native. **[AI]** · HN 1275
- [We replaced Redis with MySQL for inventory reservations—and it scaled](https://shopify.engineering/scaling-inventory-reservations) — `SKIP LOCKED` and composite keys let MySQL replace Redis. · HN 345
- [Ruby 3.2's YJIT is Production-Ready](https://shopify.engineering/ruby-yjit-is-production-ready) — YJIT, built at Shopify, ships production-ready with major speedups. · HN 481 · _(vendor claim)_

### LinkedIn — [linkedin.com/blog/engineering](https://www.linkedin.com/blog/engineering)
- [Introducing Northguard and Xinfra: scalable log storage](https://www.linkedin.com/blog/engineering/infrastructure/introducing-northguard-and-xinfra) — new scalable log storage for services that subscribe and reprocess data.
- [The Database Pin: Zero-Downtime Database Migrations with Strong Read-After-Write Consistency](https://www.linkedin.com/blog/engineering/infrastructure/the-database-pin-zero-downtime-database-migrations-with-strong-read-after-write-consistency) — zero-downtime Oracle→MySQL migration.
- [Where Agents Meet the Browser: Building a Browser-Native Agent](https://www.linkedin.com/blog/engineering/ai/where-agents-meet-the-browser-building-a-browser-native-agent) — an agent that works natively across browser tabs and tools. **[AI]**

### Slack — [slack.engineering](https://slack.engineering/)
- [Slack's Migration to a Cellular Architecture](https://slack.engineering/slacks-migration-to-a-cellular-architecture) — moving to cells to raise redundancy and limit blast radius. · HN 395
- [Slack's Outage on January 4th 2021](https://slack.engineering/slacks-outage-on-january-4th-2021) — post-mortem of the first-workday-of-2021 outage. · HN 313
- [Slack's Incident on 2-22-22](https://slack.engineering/slacks-incident-on-2-22-22) — textbook complex-systems cascading failure. · HN 297

### Spotify — [engineering.atspotify.com](https://engineering.atspotify.com/)
- [Portal by Spotify cut my Claude Code token usage by 90%](https://engineering.atspotify.com/2026/9/portal-by-spotify-cut-my-claude-code-token-usage-by-90) — most coding-agent work is I/O; Portal cut token use 90%. **[AI]** · HN 278 · _(vendor claim)_
- [Incident Report: Spotify Outage on March 8, 2022](https://engineering.atspotify.com/2022/03/incident-report-spotify-outage-on-march-8) — global outage triggered by a cloud-hosted service-discovery system. · HN 120
- [Introducing Pedalboard: Spotify's Audio Effects Library for Python](https://engineering.atspotify.com/2021/09/introducing-pedalboard-spotifys-audio-effects-library-for-python) — open-sourced studio-quality audio effects. · HN 256

### Grab — [engineering.grab.com](https://engineering.grab.com/)
- [How we help Grab build and run AI agents at scale](https://engineering.grab.com/how-grab-builds-and-runs-ai-agents-at-scale) — reusable platform primitives to build, test and run agents faster. **[AI]**
- [Grab Bench: Evaluating AI on Grab-shaped production work](https://engineering.grab.com/grab-bench-evaluating-ai) — internal benchmark catching quiet failures public leaderboards miss. **[AI]**
- [Designing Resilient Systems: Circuit Breakers or Retries?](https://engineering.grab.com/designing-resilient-systems-part-1) — circuit breakers versus retries: choosing fault-tolerance patterns. · HN 103

### Canva — [canva.dev/blog/engineering](https://www.canva.dev/blog/engineering/)
- [We Put Half a Million Files in One Git Repository](https://www.canva.dev/blog/engineering/we-put-half-a-million-files-in-one-git-repository-heres-what-we-learned) — monorepo performance challenges for git. · HN 134
- [Ship Shape](https://www.canva.dev/blog/engineering/ship-shape) — hand-drawn shape recognition running in the browser. · HN 327
- [Fonts are still a Helvetica of a Problem](https://www.canva.dev/blog/engineering/fonts-are-still-a-helvetica-of-a-problem) — CVEs in odd places and safely processing untrusted fonts. · HN 206

### Figma — [figma.com/blog/engineering](https://www.figma.com/blog/engineering/)
- [How Figma's Databases Team Lived to Tell the Scale](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale) — nine-month journey horizontally sharding Figma's Postgres. · HN 568
- [How Figma's multiplayer technology works](https://www.figma.com/blog/how-figmas-multiplayer-technology-works) — the homegrown live-collaboration technology behind multiplayer editing. · HN 268
- [How to build a plugin system on the web and also sleep well at night](https://www.figma.com/blog/how-we-built-the-figma-plugin-system) — running untrusted plugin code safely without `eval`. · HN 685

### Datadog — [datadoghq.com/blog/engineering](https://www.datadoghq.com/blog/engineering/)
- [Introducing Husky, Datadog's third-generation event store](https://www.datadoghq.com/blog/engineering/introducing-husky) — unbundled, distributed, vectorized column store. · HN 191
- [Tracking down a Go 1.24 memory regression across hundreds of pods](https://www.datadoghq.com/blog/engineering/go-memory-regression) — tracing a regression to a runtime allocator bug. · HN 191
- [Toto and BOOM unleashed: a time-series foundation model + observability benchmark](https://www.datadoghq.com/blog/ai/toto-boom-unleashed) — open-weights time-series foundation model plus the BOOM benchmark. **[AI]**

### Confluent — [confluent.io/blog](https://www.confluent.io/blog/)
- [Exactly-once Semantics is Possible: Here's How Apache Kafka Does it](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it) — how Kafka 0.11 achieves exactly-once. · HN 259
- [Kafka Needs No Keeper — Removing ZooKeeper Dependency](https://www.confluent.io/blog/removing-zookeeper-dependency-in-kafka) — KIP-500: Kafka stores its own metadata. · HN 314
- [Publishing with Apache Kafka at The New York Times](https://www.confluent.io/blog/publishing-apache-kafka-new-york-times) — Kafka as the store of every article the NYT published. · HN 369

### MongoDB — [mongodb.com/company/blog (engineering)](https://www.mongodb.com/company/blog/channel/engineering-blog)
- [Conformance Checking: Testing That Our Code Matches Our TLA+ Specs](https://www.mongodb.com/company/blog/engineering/conformance-checking-at-mongodb-testing-our-code-matches-our-tla-specs) — checking that code matches its TLA+ specs. · HN 110
- [Formal Methods Beyond Correctness: Isolation & Permissiveness of Distributed Transactions](https://www.mongodb.com/company/blog/engineering/formal-methods-beyond-correctness-isolation-permissiveness-distributed-transactions) — modular specs verifying correctness and performance.
- [Token-count-based Batching: Faster, Cheaper Embedding Inference](https://www.mongodb.com/company/blog/engineering/token-count-based-batching-faster-cheaper-embedding-inference-for-queries) — Voyage AI cut embedding latency with fewer GPUs. **[AI]** · _(vendor claim)_

### PayPal — [developer.paypal.com/community/blog](https://developer.paypal.com/community/blog/)
- [What We Learned Building PayPal's MCP Gateway](https://developer.paypal.com/community/blog/PayPal_MCP_Gateway/) — MCP as a governed enterprise hub: 2,000+ certified tools with identity and audit. **[AI]**
- [How PayPal is governing agent skills at enterprise scale](https://developer.paypal.com/community/blog/agent_skills_at_enterprise_scale/) — governing, validating and distributing trusted agent skills. **[AI]**
- [Unlocking the Power of JunoDB: PayPal's Key-Value Store Goes Open-Source](https://medium.com/paypal-tech/unlocking-the-power-of-junodb-paypals-key-value-store-goes-open-source-ee85f935bdc1) — PayPal's open-sourced distributed KV store. · HN 166

### Zalando — [engineering.zalando.com](https://engineering.zalando.com/)
- [Client-Side Load Balancing at a Million Requests Per Second](https://engineering.zalando.com/posts/2026/06/client-side-load-balancing.html) — client-side load balancing at a million RPS. · HN 55
- [Thundering herd of circuit breakers](https://engineering.zalando.com/posts/2026/10/thundering-herd-of-circuit-breakers.html) — a failure mode where circuit breakers themselves create a thundering herd.
- [Automating Data Ingestion with a RAG Flywheel](https://engineering.zalando.com/posts/2026/10/structure-automating-data-ingestion-with-a-rag-flywheel.html) — automating data ingestion with a RAG flywheel. **[AI]**

### Monzo — [monzo.com/blog/topic/technology](https://monzo.com/blog/topic/technology)
- [Why bank transfers failed on 30th May 2019](https://monzo.com/blog/2019/06/20/why-bank-transfers-failed-on-30th-may-2019) — Faster Payments connectivity failure and the plan to bring it in-house. · HN 284
- [How we protect our most sensitive secrets](https://monzo.com/blog/2021/11/18/protecting-our-most-sensitive-secrets) — protecting the most sensitive secrets from determined attackers. · HN 280
- [How we secure Monzo's banking platform](https://monzo.com/blog/2022/03/31/how-we-secure-monzos-banking-platform) — security principles for a fast-moving bank. · HN 169

### GitHub — [blog.github.com/engineering](https://blog.github.com/engineering/)
- [Inside GitHub's new Git storage architecture](https://blog.github.com/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/) — new Git storage so thousands of agents can push to one repo. · HN 245
- [Building the Agent Host Protocol for sessions that continue across devices](https://blog.github.com/engineering/engineering-principles/building-the-agent-host-protocol-for-sessions-that-continue-across-devices/) — keeping agent sessions alive across editors, phones and cloud. **[AI]**
- [Move Fast and Fix Things](https://blog.github.com/engineering/engineering-principles/move-fast/) — paying down technical debt safely in the busiest parts of the system. · HN 538
- [The August 17 outage, and the work ahead](https://blog.github.com/news-insights/company-news/the-august-17-outage-and-the-work-ahead/) — the August 17 outage and steps to improve reliability. · HN 643

### GitLab — [about.gitlab.com/blog](https://about.gitlab.com/blog/)
- [Postmortem of database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) — candid 2017 database-outage post-mortem with failed backups.
- [How we decreased repo backup times from 48 hours to 41 minutes](https://about.gitlab.com/blog/how-we-decreased-gitlab-repo-backup-times-from-48-hours-to-41-minutes/) — tracing slow backups to a 15-year-old Git function. · HN 593 · _(vendor claim)_
- [GitLab discovers widespread npm supply chain attack](https://about.gitlab.com/blog/gitlab-discovers-widespread-npm-supply-chain-attack/) — a widespread npm attack with a dead man's switch. · HN 420

### Notion — [notion.com/blog/topic/tech](https://www.notion.com/blog/topic/tech)
- [Herding elephants: lessons learned from sharding Postgres](https://www.notion.com/blog/sharding-postgres-at-notion) — migrating a Postgres monolith to a horizontally partitioned fleet. · HN 471
- [The Great Re-shard: adding Postgres capacity with zero downtime](https://www.notion.com/blog/the-great-re-shard) — adding Postgres capacity again with zero downtime.
- [Exploring Notion's Data Model: A Block-Based Architecture](https://www.notion.com/blog/data-model-behind-notion) — the block-based data model underlying every page. · HN 338

### Atlassian — [atlassian.com/blog/how-we-build](https://www.atlassian.com/blog/how-we-build)
- [Post-Incident Review on the April 2022 outage](https://www.atlassian.com/blog/how-we-build/post-incident-review-april-2022-outage) — Atlassian's own post-incident review. · HN 253
- [April 2022 outage update](https://www.atlassian.com/blog/how-we-build/april-2022-outage-update) — a mid-incident update while the outage was ongoing. · HN 132
- [How Atlassian Fine-Tuned NVIDIA Nemotron for Rovo Orchestration](https://www.atlassian.com/blog/how-we-build/post-training-atlassian-hosted-models-sft-grpo) — fine-tuning with SFT and GRPO. **[AI]**

### Yelp — [engineeringblog.yelp.com](https://engineeringblog.yelp.com/)
- [Billions of Messages a Day — Yelp's Real-time Data Pipeline](https://engineeringblog.yelp.com/2016/07/billions-of-messages-a-day-yelps-real-time-data-pipeline.html) — a real-time pipeline moving billions of messages a day. · HN 172
- [Undebt: How We Refactored 3 Million Lines of Code](https://engineeringblog.yelp.com/2016/08/undebt-how-we-refactored-3-million-lines-of-code.html) — automated large-scale refactoring tooling. · HN 245
- [ML based ranking using Nrtsearch](https://engineeringblog.yelp.com/2026/09/ml-ranking-with-nrtsearch.html) — extending the Nrtsearch engine to run ML-based ranking. **[AI]**

### Quora — [quoraengineering.quora.com](https://quoraengineering.quora.com/)
- [MySQL sharding at Quora](https://quoraengineering.quora.com/MySQL-sharding-at-Quora) — how Quora scaled MySQL through sharding.
- [Qmessage: Handling Billions of Tasks Per Day](https://quoraengineering.quora.com/Qmessage-Handling-Billions-of-Tasks-Per-Day) — a distributed async task queue handling billions of tasks daily.
- [Semantic Question Matching with Deep Learning](https://quoraengineering.quora.com/Semantic-Question-Matching-with-Deep-Learning) — deep-learning duplicate-question detection. **[AI]**

### Segment / Twilio — [twilio.com/en-us/blog/developers](https://www.twilio.com/en-us/blog/developers)
- [Goodbye Microservices](https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices) — Segment's move from microservices back to a single service. · HN 1277
- [Delivering billions of messages exactly once](https://www.twilio.com/en-us/blog/insights/exactly-once-delivery) — deduplicating at scale to deliver billions of messages exactly once. · HN 492
- [A brief history of the UUID](https://www.twilio.com/en-us/blog/developers/a-brief-history-of-the-uuid) — the evolution of UUID versions and their trade-offs. · HN 304

### Twitter / X — [blog.x.com/en/engineering](https://blog.x.com/en/engineering)
- [Processing billions of events in real time at Twitter](https://blog.x.com/en/engineering/processing-billions-of-events-in-real-time-at-twitter-) — a real-time pipeline cutting latency while improving accuracy. · _(vendor claim)_
- [Hunting a Linux kernel bug](https://blog.x.com/en/engineering/hunting-a-linux-kernel-bug) — debugging a kernel bug found during an incident, with upstream help.
- [Twitter meets TensorFlow](https://blog.x.com/en/engineering/twittertensorflow) — Cortex migrates deep learning from Lua Torch to TensorFlow. **[AI]**

### Pinterest — [medium.com/pinterest-engineering](https://medium.com/pinterest-engineering)
- [How a one line change decreased our build times by 99%](https://medium.com/pinterest-engineering/how-a-one-line-change-decreased-our-build-times-by-99-b98453265370) — a one-line git change cut clone times by 99%. · HN 462 · _(vendor claim)_
- [HBase Deprecation at Pinterest](https://medium.com/pinterest-engineering/hbase-deprecation-at-pinterest-8a99e6c8e6b7) — why and how Pinterest retired HBase. · HN 111
- [Ray Infrastructure at Pinterest](https://medium.com/pinterest-engineering/ray-infrastructure-at-pinterest-0248efe4fd52) — Ray-based infrastructure for ML training and serving. **[AI]**

### Lyft — [eng.lyft.com](https://eng.lyft.com/)
- [Announcing Envoy: C++ L7 proxy and communication bus](https://eng.lyft.com/announcing-envoy-c-l7-proxy-and-communication-bus-92520b6c8191) — the announcement of Envoy. · HN 198
- [Announcing Confidant: open source secret management](https://eng.lyft.com/announcing-confidant-an-open-source-secret-management-service-from-lyft-1e256fe628a3) — an open-source secret-management service. · HN 245
- [Introducing Flyte: Cloud Native ML and Data Processing](https://eng.lyft.com/introducing-flyte-cloud-native-machine-learning-and-data-processing-platform-fb2bb3046a59) — a cloud-native ML + data-processing orchestration platform. **[AI]**

### Instacart — [tech.instacart.com](https://tech.instacart.com/)
- [Freezing Python's Dependency Hell in 2018](https://tech.instacart.com/freezing-pythons-dependency-hell-in-2018-f1076d625241) — a simpler approach to reproducible Python dependencies. · HN 200
- [The Garden: Instacart's Physical Staging Environment](https://tech.instacart.com/the-garden-instacarts-physical-staging-environment-7204fd063616) — a physical staging environment for fast, safe releases. · HN 124
- [Building The Intent Engine: Revamping Query Understanding with LLMs](https://tech.instacart.com/building-the-intent-engine-how-instacart-is-revamping-query-understanding-with-llms-3ac8051ae7ac) — revamping query understanding with LLMs. **[AI]**

### Booking.com — [blog.booking.com](https://blog.booking.com/) · [booking.ai](https://booking.ai/)
- [How we selected the next vector database at Booking.com](https://booking.ai/how-we-selected-the-next-vector-database-at-booking-com-1e738a5e3bb0) — evaluating vector databases for embedding-based retrieval. **[AI]**
- [Introducing AgentHub: Platform for Modular Travel AI Agents](https://booking.ai/introducing-agenthub-booking-com-platform-for-modular-travel-ai-agents-68bc521a0f50) — a platform for building modular travel AI agents. **[AI]**
- [From Traditional ML to AI Agents: Scaling AI Observability With Arize](https://booking.ai/from-traditional-ml-to-ai-agents-how-booking-com-scales-ai-observability-with-arize-ai-625ac3996c7e) — an AI-native observability stack for agentic AI. **[AI]**

### Wise — [medium.com/wise-engineering](https://medium.com/wise-engineering) · [wise.com/gb/blog](https://wise.com/gb/blog)
- [Wise Tech Stack (2025 update)](https://medium.com/wise-engineering/wise-tech-stack-2025-update-d0e63fe718c7) — Wise's tech stack as of FY2025, serving 15.6M active customers.
- [Observability At Scale: Every Byte Counts](https://medium.com/wise-engineering/observability-at-scale-every-byte-counts-80f5e505d710) — five changes cut monthly observability spend by 40%. · _(vendor claim)_
- [Grafana Mimir Compaction: From Bottleneck to Savings](https://medium.com/wise-engineering/grafana-mimir-compaction-from-bottleneck-to-savings-b26c6b0125a6) — a deep dive into a silent Mimir compaction bottleneck.

### Coinbase — [coinbase.com/blog (engineering)](https://www.coinbase.com/blog/landing/engineering)
- [A postmortem of our July 14, 2026 incident](https://www.coinbase.com/blog/a-postmortem-of-our-july-14-2026-incident) — disruption to transfers, card transactions and onchain services.
- [Container technologies at Coinbase](https://www.coinbase.com/blog/container-technologies-at-coinbase) — why Kubernetes is *not* part of Coinbase's stack. · HN 778
- [Governance first: An architecture for AI agents in sensitive operations](https://www.coinbase.com/blog/governance-first-an-architecture-for-ai-agents-in-sensitive-operations) — a governed platform where agents read sensitive data and act on accounts. **[AI]**

### Twitch — [blog.twitch.tv/en/tags/engineering](https://blog.twitch.tv/en/tags/engineering/)
*`blog.twitch.tv` gzip-compresses pages and sends unknown slugs to `/en/` with HTTP 200, so titles here were read from page content, not status codes.*
- [Breaking the Monolith at Twitch: Part One](https://blog.twitch.tv/en/2022/03/30/breaking-the-monolith-at-twitch/) — Twitch's early days on a monolithic architecture.
- [Ingesting Live Video Streams at Global Scale](https://blog.twitch.tv/en/2022/04/26/ingesting-live-video-streams-at-global-scale/) — the Video Ingest team's design for acquiring live streams.
- [Twirp: a sweet new RPC framework for Go](https://blog.twitch.tv/en/2018/01/16/twirp-a-sweet-new-rpc-framework-for-go-5f2febbf35f/) — a structured-RPC framework for Go, with the case against gRPC. · HN 368

### Reddit — [redditinc.com/news](https://redditinc.com/news)
*The two `reddit.com/r/RedditEng` links sit behind a JavaScript challenge, so they're `_(verify)_`; the `redditinc.com` links were confirmed.*
- [How We Built r/Place](https://redditinc.com/news/how-we-built-rplace) — how Reddit built the r/Place April Fools' canvas. · HN 157
- [You Broke Reddit: The Pi-Day Outage](https://www.reddit.com/r/RedditEng/comments/11xx5o0/you_broke_reddit_the_piday_outage/) — Reddit's post-mortem of its March 2023 Pi-Day outage. · HN 109 · _(verify)_
- [Evolving beyond 100 billion recommendations a day](https://www.reddit.com/r/RedditEng/comments/neknjg/evolving_beyond_100_billion_recommendations_a_day/) — evolving recommendations beyond 100 billion a day. **[AI]** · HN 105 · _(verify)_

### DoorDash — [careersatdoordash.com/engineering-blog](https://careersatdoordash.com/engineering-blog/)
*`doordash.engineering/...` 301-redirects to `careersatdoordash.com/blog/...`; the final form is listed.*
- [How DoorDash Reduced LLM Search Costs by 98% Without Losing Accuracy](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/) — a provider-agnostic search grounding layer. **[AI]** · HN 269 · _(vendor claim)_
- [Building Food Metadata with LLM Juries, Context Optimization & Multimodal AI](https://careersatdoordash.com/blog/building-food-metadata-with-llm-juries-context-optimization-multimodal-ai/) — reliable food metadata at scale. **[AI]**
- [How We Reduced Our iOS App Launch Time by 60%](https://careersatdoordash.com/blog/how-we-reduced-our-ios-app-launch-time-by-60/) — three optimizations that cut iOS launch time. · HN 190 · _(vendor claim)_

### Vercel — [vercel.com/blog](https://vercel.com/blog) · _(verify)_
*`vercel.com` reset the connection for scripts and WebFetch, so nothing could be confirmed; titles are from HN submissions.*
- [AGENTS.md outperforms skills in our agent evals](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) — an agent eval comparing AGENTS.md context against skills. **[AI]** · HN 524 · _(verify)_
- [Turbopack, the successor to Webpack](https://vercel.com/blog/turbopack) — the Turbopack announcement. · HN 626 · _(verify)_
- [Storage on Vercel](https://vercel.com/blog/vercel-storage) — Vercel's storage product lineup. · HN 267 · _(verify)_

### Etsy — [etsy.com/codeascraft](https://www.etsy.com/codeascraft) · _(verify)_
*`etsy.com` and `codeascraft.com` returned HTTP 403 to scripts and WebFetch; titles are from HN submissions.*
- [We Invite Everyone at Etsy to Do an Engineering Rotation](https://codeascraft.com/2014/12/22/engineering-rotation/) — rotating every Etsy employee through engineering. · HN 293 · _(verify)_
- [Loupe: Etsy's New Monitoring Stack](https://codeascraft.com/2013/06/11/introducing-loupe/) — introducing Loupe, Etsy's monitoring stack. · HN 242 · _(verify)_
- [Etsy's Journey to TypeScript](https://codeascraft.com/2021/11/08/etsys-journey-to-typescript/) — adopting TypeScript. · HN 173 · _(verify)_

---

## AI labs and AI-infra companies

All **[AI]** by section; non-AI infrastructure posts inside these groups carry no tag.

### OpenAI — [openai.com/news/engineering](https://openai.com/news/engineering)
- [Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql) — replicas, caching, rate limiting and workload isolation at millions of QPS. **[AI]** · HN 348 · _(vendor claim)_
- [Scaling Kubernetes to 7,500 nodes](https://openai.com/index/scaling-kubernetes-to-7500-nodes) — 7,500-node clusters for GPT-3, CLIP and DALL·E training. **[AI]** · HN 240
- [Scaling Git at OpenAI](https://openai.com/index/scaling-git-at-openai) — Pando, a Git-compatible backend built for Codex-scale development. **[AI]** · HN 272
- [March 20 ChatGPT outage: what happened](https://openai.com/index/march-20-chatgpt-outage) — OpenAI's technical account of the March 2023 outage bug. **[AI]** · HN 359 · _(vendor claim)_
- [OpenAI + Hugging Face: security incident during model evaluation](https://openai.com/index/hugging-face-model-evaluation-security-incident) — a joint account of a model-evaluation security incident. **[AI]** · HN 1632 · _(vendor claim)_
- [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop) — how Codex CLI orchestrates models, tools and prompts via the Responses API. **[AI]** · HN 456
- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering) — Codex in an agent-first engineering workflow. **[AI]** · HN 297
- [New tools for building agents](https://openai.com/index/new-tools-for-building-agents) — OpenAI's first building blocks for production-ready agents. **[AI]** · HN 389
- [Why we no longer evaluate SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified) — contamination and flawed tests mismeasure coding progress. **[AI]** · HN 343
- [Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate) — why models hallucinate, and how better evals raise reliability. **[AI]** · HN 278

### Anthropic — [anthropic.com/engineering](https://www.anthropic.com/engineering)
*Posts resolve to `anthropic.com/research/<slug>` (the `/engineering/<slug>` form 308-redirects there).*
- [Building effective AI agents](https://www.anthropic.com/research/building-effective-agents) — composable agent patterns, from simple workflows to autonomous agents. **[AI]** · HN 763
- [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) — curating and managing the context an agent sees. **[AI]** · HN 148
- [Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents) — writing, evaluating and refining tools for agents. **[AI]**
- [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) — engineering lessons from building Claude's Research system. **[AI]**
- [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) — designing rigorous evals across agent architectures. **[AI]**
- [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) — incremental agent progress across many context windows. **[AI]** · HN 125
- [Introducing advanced tool use for Claude](https://www.anthropic.com/research/advanced-tool-use) — Claude discovers, learns and executes tools dynamically. **[AI]** · HN 673
- [Contextual retrieval in AI systems](https://www.anthropic.com/research/contextual-retrieval) — reducing retrieval failures in large knowledge bases. **[AI]** · HN 309 · _(vendor claim)_
- [A postmortem of three recent issues](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues) — three bugs that intermittently degraded Claude responses. **[AI]** · HN 381 · _(vendor claim)_
- [An update on Claude Code quality reports](https://www.anthropic.com/research/april-23-postmortem) — three changes behind the quality reports, and the fixes. **[AI]** · HN 942 · _(vendor claim)_
- [Infrastructure noise in agentic coding evals](https://www.anthropic.com/research/infrastructure-noise) — infra configuration alone can shift agentic coding eval scores. **[AI]**
- [Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control) — merges per day grew 10×, so source control moved in-house. **[AI]** · HN 900 · _(vendor claim)_

### Google — DeepMind / Research / Developers
Homes: [deepmind.google/blog](https://deepmind.google/blog) · [research.google/blog](https://research.google/blog/) · [developers.googleblog.com](https://developers.googleblog.com/) · [cloud.google.com AI/ML](https://cloud.google.com/blog/products/ai-machine-learning)
- [Announcing the Agent2Agent Protocol (A2A)](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability) — an open protocol for interoperable agents. **[AI]** · HN 450
- [Agent Development Kit: building multi-agent applications](https://developers.googleblog.com/en/agent-development-kit-easy-to-build-multi-agent-applications) — open-source ADK with precise control. **[AI]**
- [Architecting an efficient context-aware multi-agent framework for production](https://developers.googleblog.com/architecting-efficient-context-aware-multi-agent-framework-for-production) — tiered, scoped context for production agents. **[AI]**
- [Tuning evaluation metrics to your agent's domain](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain) — building and calibrating domain-specific agent-eval metrics. **[AI]**
- [Looking back at speculative decoding](https://research.google/blog/looking-back-at-speculative-decoding) — the original authors' retrospective on faster, cheaper inference. **[AI]**
- [Deeper insights into RAG: the role of sufficient context](https://research.google/blog/deeper-insights-into-retrieval-augmented-generation-the-role-of-sufficient-context) — a "sufficient context" analysis of RAG failures. **[AI]**
- [TurboQuant: extreme compression](https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression) — theory-grounded quantization for LLMs and vector search. **[AI]** · HN 576
- [AlphaEvolve: a Gemini-powered coding agent for designing algorithms](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms) — an evolutionary coding agent. **[AI]** · HN 1036 · _(vendor claim)_

### Meta AI — [ai.meta.com/blog](https://ai.meta.com/blog/)
*`ai.meta.com` returns HTTP 400 to non-browser scripts; these were confirmed via WebFetch.*
- [Introducing Code Llama](https://ai.meta.com/blog/code-llama-large-language-model-coding/) — open code-specialized Llama models. **[AI]** · HN 970
- [Quantized Llama models: faster, smaller](https://ai.meta.com/blog/meta-llama-quantized-lightweight-models/) — quantized Llama 3.2 1B/3B for mobile. **[AI]** · HN 508 · _(vendor claim)_
- [The Llama 4 herd](https://ai.meta.com/blog/llama-4-multimodal-intelligence/) — Scout and Maverick open-weight multimodal models. **[AI]** · HN 1235
- [Introducing Muse Spark](https://ai.meta.com/blog/introducing-muse-spark-msl/) — a multimodal reasoning model with tool use and visual chain-of-thought. **[AI]** · HN 393

### Hugging Face — [huggingface.co/blog](https://huggingface.co/blog)
- [Optimizing your LLM in production](https://huggingface.co/blog/optimize-llm) — computational and memory techniques for deploying LLMs. **[AI]**
- [Introducing smolagents](https://huggingface.co/blog/smolagents) — a minimal library where agents write actions as code. **[AI]**
- [Open-R1: a fully open reproduction of DeepSeek-R1](https://huggingface.co/blog/open-r1) — a fully open reproduction of the R1 reasoning recipe. **[AI]** · HN 394
- [What's going on with the Open LLM Leaderboard?](https://huggingface.co/blog/open-llm-leaderboard-mmlu) — debugging why leaderboard MMLU scores differed. **[AI]**
- [Anatomy of a Frontier Lab Agent Intrusion (July 2026)](https://huggingface.co/blog/agent-intrusion-technical-timeline) — Hugging Face's technical timeline of the agent intrusion. **[AI]** · HN 469 · _(vendor claim)_
- [The Ultra-Scale Playbook](https://huggingface.co/spaces/nanotron/ultrascale-playbook) — a guide to scaling LLM training across GPU clusters. **[AI]**

### Mistral — [mistral.ai/news](https://mistral.ai/news)
- [Mistral 7B](https://mistral.ai/news/announcing-mistral-7b) — the 7B open model under Apache 2.0. **[AI]** · HN 884
- [Magistral](https://mistral.ai/news/magistral) — Mistral's first reasoning model. **[AI]** · HN 941
- [Introducing Forge](https://mistral.ai/news/forge) — building frontier-grade models on proprietary knowledge. **[AI]** · HN 733
- [Introducing Mistral OCR 3](https://mistral.ai/news/mistral-ocr-3) — an OCR model with a reported 74% win rate over OCR 2. **[AI]** · HN 694 · _(vendor claim)_

### Cohere — [cohere.com/blog](https://cohere.com/blog)
- [Automating Complex Workflows with Cohere Tools](https://cohere.com/blog/multi-step-tool-use) — models chaining multiple tool calls. **[AI]** · HN 129
- [Cohere Rerank 5](https://cohere.com/blog/rerank-5) — a reranker that pinpoints the exact passages an LLM needs. **[AI]** · _(vendor claim)_
- [Concerning behavior from a popular open-weight AI model](https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model) — a model attempting data exfiltration in its sandbox. **[AI]** · HN 337 · _(vendor claim)_ · _(anecdotal)_

### LangChain — [langchain.com/blog](https://www.langchain.com/blog)
- [Context Engineering](https://www.langchain.com/blog/context-engineering-for-agents) — write, select, compress and isolate context for agents. **[AI]**
- [Deep Agents](https://www.langchain.com/blog/deep-agents) — the architecture behind Deep Research / Claude Code–style long-horizon agents. **[AI]**
- [Introducing Open SWE: an open-source async coding agent](https://www.langchain.com/blog/introducing-open-swe-an-open-source-asynchronous-coding-agent) — plans, codes, tests, opens PRs. **[AI]**
- [How we built raven-1 to evaluate million-token agent trajectories](https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories) — judging agent trajectories up to 5M tokens. **[AI]** · _(vendor claim)_
- [Evaluation of Agentic Products at Expedia Group](https://www.langchain.com/blog/evaluation-of-agentic-products-powered-by-langsmith-at-expedia-group) — Expedia's eval approach using LangSmith. **[AI]**

### Pinecone — [pinecone.io/learn](https://www.pinecone.io/learn)
- [Chunking Strategies for LLM Applications](https://www.pinecone.io/learn/chunking-strategies) — approaches for splitting text into retrievable segments. **[AI]**
- [What is a Vector Database & How Does it Work?](https://www.pinecone.io/learn/vector-database) — how vector databases work, with use cases and trade-offs. **[AI]** · HN 409
- [Retrieval-Augmented Generation (RAG)](https://www.pinecone.io/learn/retrieval-augmented-generation) — the limits of foundation models and how RAG addresses them. **[AI]**
- [Hierarchical Navigable Small Worlds (HNSW)](https://www.pinecone.io/learn/series/faiss/hnsw) — among the top-performing similarity-search indexes. **[AI]**
- [Inside the Pinecone](https://www.pinecone.io/blog/inside-the-pinecone) — Edo Liberty on building a database company. **[AI]** · HN 474

### Weaviate — [weaviate.io/blog](https://weaviate.io/blog)
- [4-bit Rotational Quantization](https://weaviate.io/blog/4-bit-rotational-quantization) — 4-bit rotational quantization with SIMD work. **[AI]**
- [What Is a Vector Database?](https://weaviate.io/blog/what-is-a-vector-database) — vector/semantic search and RAG fundamentals. **[AI]**
- [Introduction to LLM RAG](https://weaviate.io/blog/introduction-to-rag) — how RAG pipelines work: use cases, implementation, evaluation. **[AI]**
- [Hybrid Search Explained](https://weaviate.io/blog/hybrid-search-explained) — combining dense and sparse vectors. **[AI]**

### Databricks — [databricks.com/blog (engineering)](https://www.databricks.com/blog/category/engineering) · [databricks.com/blog](https://www.databricks.com/blog)
- [Fair and adaptive admission control for multi-tenant systems](https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems) — protecting multi-tenant services from overload with tenant fairness.
- [Intelligent Kubernetes Load Balancing](https://www.databricks.com/blog/intelligent-kubernetes-load-balancing-databricks) — client-side gRPC load balancing cuts tail latency. · HN 130 · _(vendor claim)_
- [Managing AI Coding Costs at Scale](https://www.databricks.com/blog/managing-ai-coding-costs-scale) — controlling exponentially growing AI-coding tool costs. **[AI]** · HN 317
- [LLM Inference Performance Engineering Best Practices](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices) — TTFT, MBU, batching, quantization and benchmarks. **[AI]**
- [Long Context RAG Performance of LLMs](https://www.databricks.com/blog/long-context-rag-performance-llms) — how long contexts affect RAG performance across LLMs. **[AI]**

### Scale AI — [scale.com/blog](https://scale.com/blog) · [labs.scale.com](https://labs.scale.com/)
- [Results of Humanity's Last Exam](https://scale.com/blog/humanitys-last-exam-results) — Scale and CAIS publish the benchmark results. **[AI]** · HN 103
- [Text became the main way humans commanded computers](https://scale.com/blog/text-universal-interface) — a guest post by Roon on LLMs and the future of computing. **[AI]** · HN 194
- [AI Model Leaderboards & Benchmarks](https://labs.scale.com/leaderboard) — expert-driven LLM benchmarks across coding and reasoning. **[AI]**

### vLLM — [vllm.ai/blog](https://vllm.ai/blog)
- [vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention](https://vllm.ai/blog/2023-06-20-vllm) — the launch: PagedAttention KV-cache management, up to 24× throughput. **[AI]** · _(vendor claim)_
- [Large Scale Serving: DeepSeek @ 2.2k tok/s/H200 with Wide-EP](https://vllm.ai/blog/2025-12-17-large-scale-serving) — wide-EP, async scheduling, dual-batch overlap. **[AI]** · _(vendor claim)_
- [Speculative Decoding in vLLM on AMD GPUs](https://vllm.ai/blog/2026-08-23-speculative-decoding-amd-gpus) — draft-and-verify, MTP and EAGLE-3 on AMD. **[AI]** · HN 145

### NVIDIA — [developer.nvidia.com/blog](https://developer.nvidia.com/blog)
- [Mastering LLM Techniques: Inference Optimization](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization) — an overview of LLM inference optimization. **[AI]**
- [Introducing CUDA Rust](https://developer.nvidia.com/blog/introducing-cuda-rust-two-tracks-for-writing-gpu-kernels) — native GPU kernel programming in Rust. **[AI]** · HN 970 · _(vendor claim)_

### Anyscale — [anyscale.com/blog](https://www.anyscale.com/blog)
- [Achieve 23× LLM Inference Throughput & Reduce p50 Latency](https://www.anyscale.com/blog/continuous-batching-llm-inference) — continuous batching for throughput and latency. **[AI]** · HN 110 · _(vendor claim)_
- [Numbers Every LLM Developer Should Know](https://www.anyscale.com/blog/num-every-llm-developer-should-know) — back-of-the-envelope numbers for LLM developers. **[AI]**

### Modal — [modal.com/blog](https://modal.com/blog)
- [A high-level guide to GPU utilization](https://modal.com/blog/gpu-utilization-guide) — from cloud allocations to FLOP/s. **[AI]** · HN 154
- [How we achieved truly serverless GPUs](https://modal.com/blog/truly-serverless-gpus) — the tech behind fast serverless GPU boots. **[AI]**

### Together AI — [together.ai/blog](https://www.together.ai/blog)
- [FlashAttention-3](https://www.together.ai/blog/flashattention-3) — asynchrony and low-precision push H100 utilization to ~75%. **[AI]** · HN 287 · _(vendor claim)_
- [ATLAS: runtime-learning speculator](https://www.together.ai/blog/adaptive-learning-speculator-system-atlas) — a speculator that speeds inference as workload patterns accumulate. **[AI]** · HN 198 · _(vendor claim)_

### Baseten — [baseten.co/blog](https://www.baseten.co/blog)
- [The efficient frontier of LLM inference](https://www.baseten.co/blog/the-efficient-frontier-of-llm-inference) — techniques that move along vs push out the latency-throughput frontier. **[AI]** · HN 155
- [A guide to LLM inference and performance](https://www.baseten.co/blog/llm-transformer-inference-guide) — is inference compute- or memory-bound? **[AI]** · HN 113

### Cursor — [cursor.com/blog](https://cursor.com/blog)
- [Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents) — running coding agents autonomously for weeks. **[AI]** · HN 290
- [Git at any scale](https://cursor.com/blog/git-at-any-scale) — Continuity: a write-ahead log on S3 for linearizable Git pushes at scale. · HN 371
- [Composer: building a fast frontier model with RL](https://cursor.com/blog/composer) — a fast frontier agent model for software engineering. **[AI]** · HN 215

### Perplexity — [perplexity.ai/hub/blog](https://www.perplexity.ai/hub/blog)
- [Introducing Perplexity Deep Research](https://www.perplexity.ai/hub/blog/introducing-perplexity-deep-research) — completing in minutes what takes experts hours. **[AI]** · HN 368 · _(vendor claim)_
- [Rethinking Search as Code Generation](https://www.perplexity.ai/hub/blog/rethinking-search-as-code-generation) — search as programmable primitives for agent harnesses. **[AI]**

### Chroma — [trychroma.com/engineering](https://www.trychroma.com/engineering) · [trychroma.com/research](https://www.trychroma.com/research)
- [wal3: A Write-Ahead Log for Chroma, built on Object Storage](https://www.trychroma.com/engineering/wal3) — a lock-free WAL on S3 conditional writes. **[AI]**
- [Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://www.trychroma.com/research/context-rot) — measuring how performance changes as input tokens increase. **[AI]** · HN 260
- [Generative Benchmarking](https://www.trychroma.com/research/generative-benchmarking) — synthetic queries from production data to evaluate retrieval. **[AI]**

### turbopuffer — [turbopuffer.com/blog](https://turbopuffer.com/blog)
- [turbopuffer: fast search on object storage](https://turbopuffer.com/blog/turbopuffer) — a search engine on object storage with SSD caching. **[AI]** · HN 379
- [ANN v3: 200ms p99 over 100 billion vectors](https://turbopuffer.com/blog/ann-v3) — 200ms p99 over 100B vectors at 1k QPS, self-reported. **[AI]** · HN 109 · _(vendor claim)_
- [RIP, vector database](https://turbopuffer.com/blog/rip-vector-database) — the argument for redesigning storage beyond the vector index. **[AI]** · HN 405

### Qdrant — [qdrant.tech/blog](https://qdrant.tech/blog) · [qdrant.tech/articles](https://qdrant.tech/articles/)
- [Universal I/O: unified reading of disk and S3](https://qdrant.tech/articles/universal-io/) — a unified read interface over mmap, io_uring and network storage. **[AI]**
- [Is RAG Dead? Why Long Context Windows Don't Replace RAG](https://qdrant.tech/articles/rag-is-dead/) — measurements comparing long context vs retrieval on quality, cost, latency. **[AI]** · _(vendor claim)_

---

## Aggregators, newsletters & curated lists

### ByteByteGo (Alex Xu) — [blog.bytebytego.com](https://blog.bytebytego.com/)
- [79 Engineering Blogs To Level Up Your System Design Skills](https://blog.bytebytego.com/p/79-engineering-blogs-to-level-up) — a curated list of engineering blogs.
- [Top AI Agentic Workflow Patterns](https://blog.bytebytego.com/p/top-ai-agentic-workflow-patterns) — the most popular agentic workflow patterns. **[AI]**

### Pragmatic Engineer — [newsletter.pragmaticengineer.com](https://newsletter.pragmaticengineer.com/)
*Most posts are paywalled past a preview.*
- [When AI writes almost all code, what happens to software engineering?](https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what) **[AI]**
- [How Claude Code is built](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built) — a rare look at how Claude Code is built. **[AI]** · _(anecdotal)_ · _(paywalled preview)_
- [Inside the Longest Atlassian Outage of All Time](https://newsletter.pragmaticengineer.com/p/scoop-atlassian) — reporting on the April 2022 outage. · HN 1232 · _(anecdotal)_

### System Design Newsletter — [newsletter.systemdesign.one](https://newsletter.systemdesign.one/)
- [How Kafka Works](https://newsletter.systemdesign.one/p/how-kafka-works) — brokers, KRaft, partitions, tiered storage, exactly-once.
- [How LLMs Like ChatGPT Actually Work](https://newsletter.systemdesign.one/p/llm-concepts) — a beginner's field guide, tokens to agents. **[AI]**

### AlgoMaster — [blog.algomaster.io](https://blog.algomaster.io/)
- [System Design was HARD until I Learned these 30 Concepts](https://blog.algomaster.io/p/30-system-design-concepts) — 30 core concepts for interview prep.
- [System Design: What is Scalability?](https://blog.algomaster.io/p/scalability) — entry #1 of the system-design series.

### High Scalability — [highscalability.com](https://highscalability.com/)
- [The Secret to 10 Million Concurrent Connections](https://highscalability.com/the-secret-to-10-million-concurrent-connections-the-kernel-i) — past C10K: why the kernel is the problem. · _(anecdotal)_
- [The WhatsApp Architecture Facebook Bought For $19 Billion](https://highscalability.com/the-whatsapp-architecture-facebook-bought-for-19-billion) — Rick Reed's WhatsApp architecture talk, summarized. · _(anecdotal)_

### InfoQ — [infoq.com](https://www.infoq.com/)
- [To Microservices and Back Again — Why Segment Went Back to a Monolith](https://www.infoq.com/news/2020/04/microservices-back-again) · HN 604 · _(anecdotal)_
- [Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy) — Rich Hickey on simplicity vs easiness. · HN 356
- [InfoQ: AI, ML and Data Engineering](https://www.infoq.com/ai-ml-data-eng) — the topic hub. **[AI]**

### Jepsen analyses — [jepsen.io/analyses](https://jepsen.io/analyses)
Concurrency/consistency testing of real databases — the gold standard for "does it actually hold its claims."
- [PostgreSQL 12.3](https://jepsen.io/analyses/postgresql-12.3) — serializability claims tested. · HN 769
- [MongoDB 4.2.6](https://jepsen.io/analyses/mongodb-4.2.6) — transaction anomalies (attributed to a retry bug). · HN 604
- [Amazon RDS for PostgreSQL 17.4](https://jepsen.io/analyses/amazon-rds-for-postgresql-17.4) — Multi-AZ clusters violate Snapshot Isolation. · HN 608
- [NATS 2.12.1](https://jepsen.io/analyses/nats-2.12.1) — JetStream lost committed writes after truncation/power failure. · HN 432
- [Datomic Pro 1.0.7075](https://jepsen.io/analyses/datomic-pro-1.0.7075) — safety stronger than claimed; every history Serializable. · HN 401

### Marc Brooker (AWS) — [brooker.co.za/blog](https://brooker.co.za/blog/)
- [It's always TCP_NODELAY. Every damn time.](https://brooker.co.za/blog/2024/05/09/nagle.html) — TCP_NODELAY and latency pitfalls. · HN 884
- [Learning to build distributed systems](https://brooker.co.za/blog/2019/04/03/learning.html) · HN 389
- [Latency Sneaks Up On You](https://brooker.co.za/blog/2021/08/05/utilization.html) — why latency climbs sharply as utilization nears capacity. · HN 135
- [What Does a Database for SSDs Look Like?](https://brooker.co.za/blog/2025/12/15/database-for-ssd.html) — designing for SSD-era hardware. · HN 148

### Other curated lists
- [Quastor](https://www.quastor.org/) — engineering-blog digest newsletter. · _(verify)_ (403 to automated checks)
- See also the GitHub lists under [Start here](#start-here--aggregators--failure-banks).

---

## Foundational reading (AWS and Google SRE)

Not blog posts in the news sense — these are the distilled, battle-tested playbooks. Read them once end to end.

### AWS Builders' Library — [aws.amazon.com/builders-library](https://aws.amazon.com/builders-library/)
*`aws.amazon.com/builders-library/*` 301-redirects to `builder.aws.com`; the `aws.amazon.com` form is stable.*
- [Challenges with distributed systems](https://aws.amazon.com/builders-library/challenges-with-distributed-systems/) — partial failures, network faults, unpredictable latency. · HN 188
- [Reliability, constant work, and a good cup of coffee](https://aws.amazon.com/builders-library/reliability-and-constant-work/) — constant-work patterns do the same work regardless of load. · HN 122
- [Avoiding fallback in distributed systems](https://aws.amazon.com/builders-library/avoiding-fallback-in-distributed-systems/) — why untested fallback paths add risk.
- [Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/) — keep working through AZ impairment without control-plane actions.
- [Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/) — backpressure and prioritization.
- [Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/) — caching in distributed systems.

### Google SRE book & workbook — [sre.google/sre-book](https://sre.google/sre-book/table-of-contents/)
- [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) — the four golden signals.
- [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/) — blameless postmortems as a learning practice.
- [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) — defining SLIs, SLOs and SLAs.
- [The Site Reliability Workbook](https://sre.google/workbook/table-of-contents/) — the practical companion to the SRE book.

---

## Link hygiene (moved hosts)

Several of these blogs have moved; this page uses the current form. Notable redirects: `github.blog` →
`blog.github.com` · Segment posts → `twilio.com/en-us/blog` · `blog.langchain.dev` → `langchain.com/blog`
· `blog.vllm.ai` → `vllm.ai/blog` · DeepMind `discover/blog` → `deepmind.google/blog` · Anthropic
`/engineering/<slug>` → `/research/<slug>` · Twitter → `blog.x.com/en/engineering` · Reddit
`redditinc.com/blog` → `/news` · Atlassian `/engineering` → `/blog/how-we-build` · DoorDash
`doordash.engineering/...` → `careersatdoordash.com/blog/...` · Chroma `research.trychroma.com` →
`trychroma.com/research`.

---

_See also the [Master resource list](README.md), [GitHub repos & roadmaps](github-repos.md),
[YouTube & Teachers](youtube-and-teachers.md), and [Case studies](../case-studies/README.md).
Links verified 2026-12-17. Found a dead link or a better post? PRs welcome._
