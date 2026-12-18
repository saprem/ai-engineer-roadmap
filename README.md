# AI Engineer Roadmap → Senior / Lead

A curated, opinionated, **interview-ready** roadmap for becoming a Senior/Lead AI Engineer at
top AI labs (OpenAI, Anthropic) and other high-paying companies — built for engineers who want
**production depth at scale**, not just tutorials.

It covers the full stack of the modern AI engineer: **backend, system design, distributed systems,
LLM & agentic systems, DevOps/SRE (Kubernetes, Docker, k9s), troubleshooting at scale**, and the
**Forward Deployed Engineer (FDE)** track — each with the best articles, courses, YouTube teachers,
books, and real company engineering-blog case studies, plus a **12-week plan** and interview practice.

> This is a living document. It curates the best public resources and distills them into a path you
> can actually follow. Links are verified; opinions are flagged as opinions. PRs/issues welcome.

---

## Who this is for

- Engineers targeting **Senior / Staff / Lead AI Engineer** (or AI-adjacent distributed/infra) roles.
- People who already ship software and want to **go deep on AI systems + large-scale production**.
- Anyone prepping for interviews at OpenAI/Anthropic-tier companies and wanting one organized plan.

**If you come from an infra/SRE/distributed background, that's a superpower here** — reliability,
scale, cost, and observability are exactly what separates a Senior/Lead AI Engineer from a
notebook-only ML person. This roadmap leans into that.

---

## The learning path

```mermaid
flowchart LR
    A["Foundations<br/>Backend + Distributed Systems"] --> B["System Design"]
    B --> C["AI / LLM Engineering"]
    C --> D["Agentic Systems<br/>(loops, tools, eval)"]
    A --> E["DevOps / SRE<br/>k8s · Docker · k9s"]
    E --> F["Production & Troubleshooting<br/>at Scale"]
    B --> F
    D --> G["Interview Readiness<br/>coding · design · ML · behavioral"]
    F --> G
    G --> H((("Senior / Lead<br/>AI Engineer")))
```

---

## Repo map

| Area | What's inside |
|---|---|
| [📅 12-Week Plan](plan/12-week-plan.md) | Week-by-week reading + build + practice schedule with checkpoints |
| [🏛️ System Design](system-design/README.md) | Fundamentals, a reusable interview framework, and practice prompts |
| [🏗 System Design — Practice Problems](system-design/practice-problems.md) | **Exhaustive, verified HLD problem bank** — 12 sections, **1,000+ link-checked** resources: classic problems by archetype (read-heavy, feeds, real-time, geo, streaming, storage, transactions, **AI/ML**) with per-problem probes + architecture patterns & production war-stories |
| [🤖 AI / LLM Engineering](ai-engineering/llm-and-agents.md) | LLMs, RAG, **agentic systems & agent loops**, evals, cost/latency, production patterns |
| [📚 AI / LLM Resource List](ai-engineering/resources.md) | Exhaustive: repos, courses, videos, 40+ papers, books, production posts, interview prep |
| [🔌 MCP & AI Tooling](mcp-and-ai-tools/README.md) | Build & deploy **MCP servers + AI wrapper tools at scale**; public Salesforce AI/MCP ecosystem |
| [🌐 Distributed Systems](distributed-systems/README.md) | Consensus, replication, consistency, partitioning, messaging |
| [⚙️ DevOps / SRE](devops-sre/README.md) | Docker, **Kubernetes, k9s**, CI/CD, observability, reliability |
| [🚨 Troubleshooting at Scale](troubleshooting/README.md) | Incident response, perf debugging, oncall & postmortem playbooks |
| [⚡ Performance Engineering](performance-engineering/README.md) | **Load / stress / soak / spike testing**: how to run it, tools, profiling, capacity planning, LLM-inference perf |
| [⚡ Performance Engineering — Resource Map](performance-engineering/resources.md) | **Exhaustive, verified** link map: 12 sections, 800+ link-checked resources — load generators, profilers, queueing/USL laws, capacity planning, LLM-inference perf |
| [🧱 Backend](backend/README.md) | APIs, data stores, caching, queues, concurrency |
| [🧱 Backend — Resource Map](backend/resources.md) | **Topic-by-topic** (roadmap.sh/backend-style): 20 sections, 200+ link-checked docs, papers & videos |
| [🛰️ Forward Deployed Engineer](fde/README.md) | What the FDE role is and how to prep for it |
| [🎯 Interview Prep](interview-prep/README.md) | Strategy, loops, coding, system design, ML/LLM, behavioral/leadership |
| [🧑 Project Deep-Dive Round](interview-prep/project-deep-dive.md) | Real-project interview: **CI systems, DB migrations, ETL** real problems + how to tell the story |
| [🧑 Project Deep-Dive — Resource Map](interview-prep/project-deep-dive-resources.md) | **Exhaustive, verified** map — CI/CD, DB-migration & ETL war-stories, guides & videos: 540+ link-checked resources across 5 sections |
| [📚 Resources](resources/README.md) | Master curated list: courses, repos, articles |
| [🗂️ GitHub Repos & Roadmaps](resources/github-repos.md) | **Exhaustive, verified** index: 600+ repos by pillar + all the roadmap.sh roadmaps |
| [▶️ YouTube & Teachers](resources/youtube-and-teachers.md) | **820 link-checked items** across 8 pillars — standout videos, playlists, channels & free courses (backend → distributed → DevOps/SRE → AI/LLM → interview), with verified `@handles` + a dead/wrong-handle appendix |
| [🏢 Company Eng Blogs](resources/company-engineering-blogs.md) | **~260 link-checked landmark posts** across 80+ orgs & AI labs — scaling war-stories, postmortems, RAG/agent/serving writeups |
| [🔬 Case Studies](case-studies/README.md) | Production systems to dissect **+ a failure-mode catalog** (hot partitions, throttling, cascading failures, retry storms, thundering herd, 13 landmark outages) with verified postmortems |
| [🔬 Failure Casebook](case-studies/failure-casebook.md) | **Exhaustive, verified** failure-mode casebook — **448 entries / 13 sections / 486 link-checked** postmortems & explainers: hot keys, throttling, load-shedding, cascading & retry-storms, thundering herd, timeouts/backoff, noisy-neighbor/cells, landmark outages (AWS, Cloudflare, Meta, GitHub, CrowdStrike…), data-layer & **AI/LLM-in-prod** failures |

---

## The 7 pillars (what Senior/Lead AI Engineers are evaluated on)

1. **Software engineering fundamentals** — clean code, testing, APIs, concurrency, data modeling.
2. **System design** — design large systems from requirements to tradeoffs, defend decisions.
3. **Distributed systems** — consistency, replication, partitioning, failure modes, at scale.
4. **AI/LLM engineering** — use LLMs well: RAG, fine-tuning vs prompting, structured output, tools.
5. **Agentic systems** — design reliable agent **loops**, tool use, memory, planning, and **evaluation**.
6. **Production & reliability** — deploy, observe, scale, control cost/latency, debug incidents.
7. **Communication & leadership** — drive ambiguous problems, mentor, align, and write clearly.

Each pillar maps to a section above and to weeks in the [12-week plan](plan/12-week-plan.md).

---

## How to use this repo

1. **Assess** against the 7 pillars — mark your strong vs weak pillars.
2. **Follow the [12-week plan](plan/12-week-plan.md)** (~10–15 hrs/week). Move fast through strengths,
   slow through gaps.
3. Each week: **read → build something small → practice interview reps → checkpoint**.
4. Keep a `/notes` journal (your own) and a running list of **"stories"** for behavioral rounds.
5. Do **weekly mock interviews** from week 4 onward.

---

## Guiding principles

- **Build > watch.** Every topic ends in something you shipped or can whiteboard from memory.
- **Depth on tradeoffs.** Senior/Lead interviews reward "why", failure modes, and cost — not buzzwords.
- **Read how real companies did it.** The [company eng blogs](resources/company-engineering-blogs.md)
  are the difference between textbook answers and credible ones.
- **Interview reps are a skill.** Practice out loud, on a timer, with a framework.

---

## License

[MIT](LICENSE) — use freely, contributions welcome.
