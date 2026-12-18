# Resources — Master Curated List

The best public resources for each pillar, curated and **link-checked**. This is the hub; see also the
**[🗂️ exhaustive GitHub repos & roadmaps index](github-repos.md)** (600+ verified repos + every roadmap.sh
roadmap), [▶️ YouTube & Teachers](youtube-and-teachers.md), and [🏢 Company Engineering Blogs](company-engineering-blogs.md).

> **Legend / honesty flags:** links were HTTP-checked on **2026-12-17**. _(anecdotal)_ = self-reported /
> candidate-reported / third-party; _(verify)_ = volatile or not fully confirmable (comp, job postings,
> star counts — snapshots that drift); _(unvetted)_ = community content worth skimming before relying on
> it; **[AI]** = especially relevant to AI-engineer loops. Prefer primary sources; treat the rest as leads.

Quick jump: [Core books](#core-books) · [Backend](#backend) · [System design](#system-design) ·
[Distributed systems](#distributed-systems) · [AI/LLM & agents](#ai--llm--agentic) ·
[DevOps/SRE/K8s](#devops--sre--kubernetes--docker--k9s) · [Troubleshooting](#troubleshooting--debugging-at-scale) ·
[FDE](#forward-deployed-engineer-fde) · [Interview prep](#interview-prep) ·
[Behavioral & leadership](#senior--lead-behavioral--leadership)

---

## Core books
- **[Designing Data-Intensive Applications](https://dataintensive.net/)** (Kleppmann) — *the* text behind
  system-design/distributed rounds: replication, partitioning, transactions, consensus, streams. A
  **[2nd edition](https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html)**
  (Kleppmann & Riccomini, 2026) adds cloud-scale coverage — search by ISBN 9781098119065; the
  dataintensive.net buy page still lists the 1st ed as of 2026-12-17. Companion:
  [ept/ddia-references](https://github.com/ept/ddia-references) (papers per chapter).
- **[Google SRE Book](https://sre.google/sre-book/table-of-contents/)** + **[SRE Workbook](https://sre.google/workbook/table-of-contents/)**
  (free online) — start with Embracing Risk, Handling Overload, Addressing Cascading Failures, Postmortem
  Culture. All Google SRE books are at [sre.google/books](https://sre.google/books/).
- **[Release It! 2nd ed. (Nygard)](https://pragprog.com/titles/mnee2/release-it-second-edition/)** —
  stability patterns (circuit breakers, bulkheads, timeouts) from real production failures.
- **[Database Internals (Petrov)](https://www.databass.dev/)** — storage engines → replication & consensus.
- **[Systems Performance 2nd ed. (Gregg)](https://www.brendangregg.com/systems-performance-2nd-edition-book.html)**
  · **[Observability Engineering](https://www.honeycomb.io/observability-engineering-oreilly-book)** (free).
- **[Software Engineering at Google](https://abseil.io/resources/swe-book)** (free) — engineering at scale.
- **[AI]** **[AI Engineering (Chip Huyen)](https://huyenchip.com/books/)** — evals, RAG, agents, finetuning,
  inference optimization; same page lists *Designing Machine Learning Systems*.

## Backend
Concepts in [backend/README.md](../backend/README.md). Best backend-internals teacher:
[Hussein Nasser](https://www.youtube.com/@hnasr) (databases, proxies, protocols). Depth books: **Database
Internals** and **DDIA** (see Core books). LLD/OOD practice:
[ashishps1/awesome-low-level-design](https://github.com/ashishps1/awesome-low-level-design).

## System design

**Repos**
- [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) — the canonical
  primer (scalability, CAP, caching, sharding, worked designs, Anki decks). **Start here.** _(verify: ~381k★)_
- [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) — free "course in a
  repo." · [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources)
  — concept-by-concept + problems.
- [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) — visual cheat
  sheets for fast revision. · [binhnguyennus/awesome-scalability](https://github.com/binhnguyennus/awesome-scalability)
  — real-world architectures by topic/company.
- [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university) — DS&A
  study plan if coding rounds are in your loop.

**Courses / platforms** (most are paid)
- [ByteByteGo — System Design Interview](https://bytebytego.com/courses/system-design-interview) (Alex Xu
  Vol 1+2) · **[AI]** [GenAI System Design](https://bytebytego.com/courses/genai-system-design-interview)
  + [ML System Design](https://bytebytego.com/courses/machine-learning-system-design-interview).
- [Hello Interview — System Design in a Hurry](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction)
  (free framework + deep dives) · **[AI]** [Agentic System Design in a Hurry](https://www.hellointerview.com/learn/agentic-system-design/in-a-hurry/introduction)
  + [ML System Design](https://www.hellointerview.com/learn/ml-system-design/in-a-hurry/introduction).
- [Educative — Grokking the System Design Interview (2027)](https://www.educative.io/courses/grokking-the-system-design-interview)
  (orig on [DesignGurus](https://www.designgurus.io/course/grokking-the-system-design-interview)) ·
  [Aced — System Design Interviews](https://www.aced.io/courses/system-design-interviews) (video + mocks) ·
  [Codemia](https://codemia.io/) (230+ problems w/ AI feedback, incl. ML & agentic sets).
- Free checklist: [Tech Interview Handbook — System Design](https://www.techinterviewhandbook.org/system-design/)
  · framework: [ByteByteGo framework](https://bytebytego.com/courses/system-design-interview/a-framework-for-system-design-interviews)
  + [back-of-envelope estimation](https://bytebytego.com/courses/system-design-interview/back-of-the-envelope-estimation).

**What's expected at Senior/Staff** (read before you rep)
- [Hello Interview — What's expected at each level](https://www.hellointerview.com/blog/the-system-design-interview-what-is-expected-at-each-level)
  · [5 Keys to Staff-Level System Design](https://www.hellointerview.com/blog/staff-level-system-design)
  (find the crux, cut complexity, be decisive, show experience-depth, calibrate).
- [interviewing.io — System Design for Senior Engineers](https://interviewing.io/guides/system-design-interview)
  · [Hello Interview — Job levels at FAANG](https://www.hellointerview.com/blog/understanding-job-levels-at-faang-companies).
- **[AI]** AI-lab loop guides _(anecdotal)_: [Aced — Anthropic](https://www.aced.io/blog/anthropic-system-design-interview)
  / [OpenAI](https://www.aced.io/blog/openai-system-design-interview) ·
  [Hello Interview — Anthropic Senior](https://www.hellointerview.com/guides/anthropic/senior) /
  [Staff](https://www.hellointerview.com/guides/anthropic/staff).

Books: **System Design Interview Vol 1 & 2** (Xu/Lam) · [Acing the System Design Interview (Tan)](https://www.manning.com/books/acing-the-system-design-interview)
(for experienced engineers). Teachers/videos → [youtube-and-teachers.md](youtube-and-teachers.md).

## Distributed systems
- **[Designing Data-Intensive Applications](https://dataintensive.net/)** (Core books) — Ch. 5–9 are the heart.
- **Courses:** [MIT 6.5840 (formerly 6.824)](https://pdos.csail.mit.edu/6.824/) — do at least the
  [Raft lab](https://pdos.csail.mit.edu/6.824/labs/lab-raft1.html); read the
  [Raft paper](https://pdos.csail.mit.edu/6.824/papers/raft-extended.pdf) + [visualization](https://raft.github.io/)
  first. · [Cambridge Concurrent & Distributed Systems (Kleppmann)](https://www.cl.cam.ac.uk/teaching/2627/ConcDisSys/)
  ([notes PDF](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf)) ·
  [CMU 15-445 Databases](https://15445.courses.cs.cmu.edu/fall2026/).
- **Hands-on:** [jepsen-io/maelstrom](https://github.com/jepsen-io/maelstrom) +
  [Fly.io Gossip Glomers](https://fly.io/dist-sys/) _(verify — was unreachable from the research host)_ ·
  [aphyr/distsys-class](https://github.com/aphyr/distsys-class) (Kingsbury's notes).
- **Reference lists:** [theanalyst/awesome-distributed-systems](https://github.com/theanalyst/awesome-distributed-systems)
  · [Jepsen analyses](https://jepsen.io/analyses) · [Marc Brooker's blog](https://brooker.co.za/blog/).
- **Books (free/short):** [Distributed Systems for Fun and Profit](https://book.mixu.net/distsys/) ·
  [Distributed Systems 4e (van Steen & Tanenbaum)](https://www.distributed-systems.net/index.php/books/ds4/)
  (free digital copy) · [Understanding Distributed Systems (Vitillo)](https://understandingdistributedsystems.com/) _(verify)_.

## AI / LLM / agentic
Substance in [ai-engineering/llm-and-agents.md](../ai-engineering/llm-and-agents.md).

- **Repos / books:** **[AI]** [chiphuyen/aie-book](https://github.com/chiphuyen/aie-book) (companion to
  *AI Engineering*) · [alirezadir/AIMLInterviews](https://github.com/alirezadir/AIMLInterviews) (ML/GenAI
  interview + system design) · [eugeneyan/applied-ml](https://github.com/eugeneyan/applied-ml) (how companies
  run ML in prod) · [AI Engineering (Huyen)](https://huyenchip.com/books/) ·
  [ML Interviews Book (Huyen, free)](https://huyenchip.com/ml-interviews-book/).
- **Agentic/ML system design practice:** [Hello Interview — Agentic System Design](https://www.hellointerview.com/learn/agentic-system-design/in-a-hurry/introduction)
  ([delivery](https://www.hellointerview.com/learn/agentic-system-design/in-a-hurry/delivery),
  [context engineering](https://www.hellointerview.com/learn/agentic-system-design/core-concepts/context-engineering),
  [evals](https://www.hellointerview.com/learn/agentic-system-design/evals)) ·
  [ByteByteGo GenAI System Design](https://bytebytego.com/courses/genai-system-design-interview) ·
  [Stanford CS329S — ML Systems Design](https://stanford-cs329s.github.io/) (public slides/notes).
- **Verified in-production reads:** **[AI]** [Netflix — Inference from classical ML to LLMs](https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1)
  · [Anthropic — postmortem of three recent issues](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues)
  · [Salesforce — Agentforce query-driven observability](https://engineering.salesforce.com/reducing-agentforce-ai-debugging-from-two-weeks-to-same-day-with-query-driven-observability/).
- **Provider engineering guides:** [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents)
  · [OpenAI — A practical guide to building agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)
  · [Anthropic — Writing effective tools for agents](https://www.anthropic.com/research/writing-tools-for-agents)
  · [Anthropic — Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval) (RAG).
- **Build/eval tooling:** [openai/openai-cookbook](https://github.com/openai/openai-cookbook) ·
  [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) ·
  [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) (evals/CI) ·
  [langfuse/langfuse](https://github.com/langfuse/langfuse) (tracing) ·
  [BerriAI/litellm](https://github.com/BerriAI/litellm) (LLM gateway).
- **Teachers/videos** → [youtube-and-teachers.md](youtube-and-teachers.md) (Karpathy, 3Blue1Brown, Stanford CS336/CME295).
- **➡️ The full exhaustive AI/LLM list** — repos, courses, 40+ papers, books, production posts, and
  interview-specific material — is its own page: **[ai-engineering/resources.md](../ai-engineering/resources.md)**.

## DevOps / SRE / Kubernetes / Docker / k9s

**Curated indexes & exercises (GitHub)**
- [ramitsurana/awesome-kubernetes](https://github.com/ramitsurana/awesome-kubernetes) — broadest K8s index.
- [bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises) — Linux/K8s/Docker/
  CI-CD/SRE/cloud Q&A for rapid gap checks. _(verify: ~87k★)_
- [mxssl/sre-interview-prep-guide](https://github.com/mxssl/sre-interview-prep-guide) — SRE/infra loop checklist.
- [kelseyhightower/kubernetes-the-hard-way](https://github.com/kelseyhightower/kubernetes-the-hard-way) —
  hand-build a cluster to sharpen K8s-internals answers.
- [upgundecha/howtheysre](https://github.com/upgundecha/howtheysre) — how companies actually run SRE.

**k9s** (your tool) — [docs](https://k9scli.io/) · [commands & keys](https://k9scli.io/topics/commands/)
(`:ctx`, `:ns`, `:pulses`, `:xray`, `/` filter, `--readonly`) · [plugins](https://k9scli.io/topics/plugins/)
· [derailed/k9s](https://github.com/derailed/k9s). _(See your memo: "unable to dial" → `gcloud auth login`.)_

**Kubernetes & kubectl** — [Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
· [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/) ·
[kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) ·
[LearnKube troubleshooting flowchart](https://learnkube.com/troubleshooting-deployments) ·
[stern](https://github.com/stern/stern) (multi-pod log tailing).

**Docker & internals** — [build best practices](https://docs.docker.com/build/building/best-practices/) ·
[Containers From Scratch — Liz Rice](https://www.youtube.com/watch?v=8fi7uSYlOdc).

**Hands-on labs** — [Killercoda](https://killercoda.com/) · [iximiuz Labs](https://labs.iximiuz.com/).

**Courses/certs (optional; low interview ROI at senior/lead)** —
[KodeKloud CKA](https://kodekloud.com/courses/cka-certification-course-certified-kubernetes-administrator/)
(+ [CKS](https://kodekloud.com/courses/certified-kubernetes-security-specialist-cks/)/[CKAD](https://kodekloud.com/courses/certified-kubernetes-application-developer-ckad/))
· [Linux Foundation CKA](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/).
**Books:** [Kubernetes in Action 2e](https://www.manning.com/books/kubernetes-in-action-second-edition)
+ SRE books + Observability Engineering (Core books). **Teachers** → [youtube-and-teachers.md](youtube-and-teachers.md).

## Troubleshooting & debugging at scale
- **Methodology — Brendan Gregg** (now at OpenAI): [Linux Performance hub](https://www.brendangregg.com/linuxperf.html)
  · [USE Method](https://www.brendangregg.com/usemethod.html) · [Flame Graphs](https://www.brendangregg.com/flamegraphs.html)
  (+ [AI Flame Graphs](https://www.brendangregg.com/blog/2024-10-29/ai-flame-graphs.html)) ·
  [Linux Crisis Tools](https://www.brendangregg.com/blog/2024-03-24/linux-crisis-tools.html) ·
  [Linux perf in 60,000 ms (Netflix)](https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55).
- **Incident/on-call/postmortems:** SRE Book — [Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/),
  [Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/) · SRE Workbook —
  [Incident Response](https://sre.google/workbook/incident-response/), [On-Call](https://sre.google/workbook/on-call/),
  [Postmortem Culture](https://sre.google/workbook/postmortem-culture/) ·
  [PagerDuty IR Guide](https://docs.pagerduty.com/ops-guides/incident-response-guide).
- **Latency:** [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) ·
  [How NOT to Measure Latency — Gil Tene](https://www.youtube.com/watch?v=lJ8ydIuPFeU).
- **Failure-story banks:** [danluu/post-mortems](https://github.com/danluu/post-mortems) ·
  [k8s.af](https://k8s.af/). (Specific company incidents → [company-engineering-blogs.md](company-engineering-blogs.md).)

## Forward Deployed Engineer (FDE)
- **Role:** [What are FDEs & why in demand (Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers)
  · [Trading Margin for Moat (a16z)](https://a16z.com/services-led-growth/) · Palantir origin
  [Dev vs Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87)
  + [A Day in the Life](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1)
  · [Ramp — Forward Deployed Engineering](https://builders.ramp.com/post/forward-deployed-engineering) ·
  [I analyzed 1K FDE jobs (Bloomberry)](https://bloomberry.com/blog/i-analyzed-1000-forward-deployed-engineer-jobs-what-i-learned/) _(anecdotal)_.
- **Prep:** [Claude FDE learning path (Anthropic, free)](https://anthropic-partners.skilljar.com/path/claude-fde)
  · [Palantir Decomposition Interview Guide](https://prachub.com/resources/palantir-decomposition-interview-guide-how-to-structure-ambiguous-problems) _(anecdotal)_
  · roadmaps _(unvetted)_: [amitshekhariitbhu](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap),
  [pierpaolo28](https://github.com/pierpaolo28/Awesome-FDE-Roadmap).
- **Live boards:** [OpenAI](https://openai.com/careers/search/) · [Anthropic](https://www.anthropic.com/careers/jobs).

## Interview prep
- **Process (official):** [OpenAI Interview Guide](https://openai.com/interview-guide/) +
  [Charter](https://openai.com/charter/) · [Anthropic Careers](https://www.anthropic.com/careers) +
  [AI-usage guidance](https://www.anthropic.com/candidate-ai-guidance) +
  [Designing AI-resistant evaluations](https://www.anthropic.com/research/AI-resistant-technical-evaluations)
  + the public [original performance take-home](https://github.com/anthropics/original_performance_takehome).
- **Process (press/insider)** _(anecdotal)_: [How Anthropic builds software in 2026](https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in)
  · [Coding interview "dead" (The Register)](https://www.theregister.com/ai-and-ml/2026/10/28/anthropic-engineer-declares-the-coding-interview-dead/5306115)
  · [Reflections on OpenAI (French-Owen)](https://calv.info/openai-reflections).
- **Coding:** [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university);
  platforms & teachers in [coding.md](../interview-prep/coding.md) and [youtube-and-teachers.md](youtube-and-teachers.md).
- **Reported question banks** _(anecdotal)_: [interviewing.io OpenAI](https://interviewing.io/openai-interview-questions)/[Anthropic](https://interviewing.io/anthropic-interview-questions)
  · [IGotAnOffer OpenAI](https://igotanoffer.com/en/advice/openai-interview-process)/[Anthropic](https://igotanoffer.com/en/advice/anthropic-interview-process)
  · [aced.io OpenAI](https://www.aced.io/guides/openai-software-engineer-interview)/[Anthropic](https://www.aced.io/guides/anthropic-software-engineer-interview).
- **Levels & comp** _(verify — self-reported & volatile; check live, don't quote)_:
  [Levels.fyi OpenAI](https://www.levels.fyi/companies/openai/salaries/software-engineer) ·
  [Anthropic](https://www.levels.fyi/companies/anthropic/salaries/software-engineer).

## Senior / Lead behavioral & leadership
- **[StaffEng.com Guides](https://staffeng.com/guides/)** — [archetypes](https://staffeng.com/guides/staff-archetypes/),
  [what staff engineers do](https://staffeng.com/guides/what-do-staff-engineers-actually-do/),
  [interviewing for staff-plus](https://staffeng.com/guides/interviewing-staff-plus-roles/),
  [staff-plus interview process](https://staffeng.com/guides/staff-plus-interview-process/),
  [negotiating](https://staffeng.com/guides/negotiating-the-offer/), [stories](https://staffeng.com/stories/).
- **Books:** [Staff Engineer (Larson)](https://staffeng.com/book/) · [The Staff Engineer's Path (Reilly)](https://www.noidea.dog/staff)
  · [An Elegant Puzzle (Larson)](https://lethain.com/elegant-puzzle/).
- [Tech Interview Handbook — Behavioral](https://www.techinterviewhandbook.org/behavioral-interview/) (STAR + bank)
  · [Amazon Leadership Principles](https://www.amazon.jobs/content/en/our-workplace/leadership-principles)
  · [ashishps1/awesome-behavioral-interviews](https://github.com/ashishps1/awesome-behavioral-interviews)
  · [awesome-engineering-management](https://github.com/engineering-management/awesome-engineering-management).
- **"Why this company?":** [Anthropic — Core Views on AI Safety](https://www.anthropic.com/news/core-views-on-ai-safety)
  · [OpenAI Charter](https://openai.com/charter/).

---

_Per-pillar depth lives in the linked section pages. The exhaustive AI/LLM resource list (repos, courses,
papers, books, production posts, interview prep) is at [ai-engineering/resources.md](../ai-engineering/resources.md)._
