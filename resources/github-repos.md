# 🗂️ GitHub Repos, Awesome-Lists & Roadmaps

The exhaustive, **verified** index of GitHub repositories worth your time on the path to Senior/Lead
AI Engineer — from CS fundamentals to frontier inference. Think of it as the roadmap.sh of repos.

> **Verified 2026-12-17.** Every repo below was checked with `gh api` for existence, star count, last
> push, and archived status (614 checked, 613 listed). Star counts are **rounded, drifting snapshots** —
> treat them as rough signal, not truth. **Don't read stars as maturity** on fast-growing 2025–26 agent/
> skills repos (hype ≠ production-ready).

**Flag legend**
- `[AI]` — especially relevant to AI-engineer loops.
- `[in repo]` — already cited elsewhere in this roadmap.
- `(stale: pushed YYYY)` — not archived, but last pushed before 2025-12-17.
- `(archived; pushed YYYY)` — archived on GitHub (read-only; may still be canonical).
- `(ex-X)` — renamed/transferred from `X`; the old name redirects.

**How to use this page:** skim [Highlights](#highlights) and [Top picks](#top-picks) first, then drill into
your weak pillars. Pair every repo with building — see the [12-week plan](../plan/12-week-plan.md).

Jump:
[roadmap.sh](#roadmapsh--interactive-roadmaps) ·
[Highlights](#highlights) · [Top picks](#top-picks) ·
[Roadmaps](#roadmaps-curricula--meta-lists) · [System design](#system-design-architecture--apis) ·
[Distributed](#distributed-systems-consensus--databases) · [Backend](#backend-cs-fundamentals--languages) ·
[Coding interview](#coding-interview--algorithms) · [Behavioral](#behavioral-leadership--engineering-management) ·
[DevOps/SRE](#devops-sre-cloud-native--observability) · [MLOps](#mlops-data-engineering--ml-systems) ·
[AI foundations](#ai-foundations-courses--from-scratch) · [AI interview](#ai-interview-prep--ml-system-design) ·
[AI vendor](#ai-vendor--official-repos) · [AI agents](#ai-agents-structured-output-memory--coding-agents) ·
[AI evals/safety](#ai-evals-observability-gateways-safety--interpretability) ·
[AI inference](#ai-inference-serving--training-infrastructure) · [AI RAG](#ai-retrieval-rag--vector-search) ·
[AI awesome-lists](#ai-awesome-lists--paper-trackers) ·
[Long tail](#long-tail-193-more-verified-repos) · [Caveats](#caveats-renames--archived)

---

## roadmap.sh — interactive roadmaps

[roadmap.sh](https://roadmap.sh) (source: [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap),
ex-`kamranahmedse`, ~374k★) is the visual-roadmap companion to this repo; per-topic content lives in
`roadmaps/<slug>/content/`. Node counts below are **content-file counts** checked 2026-12-17, not UI counts.

**Core engineering:**
[backend](https://roadmap.sh/backend) (158) ·
[frontend](https://roadmap.sh/frontend) (121) ·
[full-stack](https://roadmap.sh/full-stack) (37) ·
[devops](https://roadmap.sh/devops) (140) ·
[system-design](https://roadmap.sh/system-design) (147) ·
[software-architect](https://roadmap.sh/software-architect) (112) ·
[software-design-architecture](https://roadmap.sh/software-design-architecture) (94) ·
[computer-science](https://roadmap.sh/computer-science) (188) ·
[api-design](https://roadmap.sh/api-design) (99) ·
[datastructures-and-algorithms](https://roadmap.sh/datastructures-and-algorithms) (107)

> ⚠️ The intuitive slug `/data-structures-and-algorithms` **404s** — the real one is
> [`/datastructures-and-algorithms`](https://roadmap.sh/datastructures-and-algorithms) (no hyphens in
> "datastructures"). `/dsa`, `/algorithms`, `/data-structures` also 404.

**Languages & infra:**
[python](https://roadmap.sh/python) (87) ·
[golang](https://roadmap.sh/golang) (172) ·
[javascript](https://roadmap.sh/javascript) (126) ·
[typescript](https://roadmap.sh/typescript) (93) ·
[rust](https://roadmap.sh/rust) (122) ·
[nodejs](https://roadmap.sh/nodejs) (113) ·
[kubernetes](https://roadmap.sh/kubernetes) (67) ·
[docker](https://roadmap.sh/docker) (56) ·
[linux](https://roadmap.sh/linux) (102) ·
[sql](https://roadmap.sh/sql) (112) ·
[postgresql-dba](https://roadmap.sh/postgresql-dba) (170) ·
[redis](https://roadmap.sh/redis) (162) ·
[terraform](https://roadmap.sh/terraform) (110) ·
[aws](https://roadmap.sh/aws) (101) ·
[git-github](https://roadmap.sh/git-github) (155)

**AI track (deeper than backend):**
[ai-engineer](https://roadmap.sh/ai-engineer) (198) ·
[ai-agents](https://roadmap.sh/ai-agents) (151) ·
[ai-red-teaming](https://roadmap.sh/ai-red-teaming) (64) ·
[ai-product-builder](https://roadmap.sh/ai-product-builder) (53) ·
[inference-engineering](https://roadmap.sh/inference-engineering) (143) ·
[forward-deployed-engineer](https://roadmap.sh/forward-deployed-engineer) (97) ·
[machine-learning](https://roadmap.sh/machine-learning) (150) ·
[mlops](https://roadmap.sh/mlops) (67) ·
[prompt-engineering](https://roadmap.sh/prompt-engineering) (95) ·
[claude-code](https://roadmap.sh/claude-code) (142) ·
[codex](https://roadmap.sh/codex) (119) ·
[ai-data-scientist](https://roadmap.sh/ai-data-scientist) (9, sparse)

**Also useful:**
[data-engineer](https://roadmap.sh/data-engineer) ·
[engineering-manager](https://roadmap.sh/engineering-manager) ·
[devsecops](https://roadmap.sh/devsecops) ·
[cloud-computing](https://roadmap.sh/cloud-computing) ·
[cyber-security](https://roadmap.sh/cyber-security) ·
[leetcode](https://roadmap.sh/leetcode) ·
[network-engineer](https://roadmap.sh/network-engineer) ·
plus [/questions](https://roadmap.sh/questions), [/projects](https://roadmap.sh/projects),
[/guides](https://roadmap.sh/guides), [/videos](https://roadmap.sh/videos).

---

## Highlights

New and high-value for the interview goal — start here:

- **[anthropics/original_performance_takehome](https://github.com/anthropics/original_performance_takehome)**
  (~4.2k★, pushed 2026-01-22): Anthropic's real performance take-home — minimize cycle count on a
  simulated machine. README notes the original was 4h, later 2h, and that Claude Opus 4.5 beats most
  humans at the 2h version.
- **[openai/parameter-golf](https://github.com/openai/parameter-golf)** (~5.2k★, pushed 2026-10-22):
  OpenAI Model Craft Challenge — build the best LM that fits a 16MB artifact, trained in under 10 minutes
  on 8×H100, scored by FineWeb bits-per-byte, with $1M in compute credits.
- **[alexeygrigorev/ai-engineering-field-guide](https://github.com/alexeygrigorev/ai-engineering-field-guide)**
  (~6.3k★): interview processes for 51 companies, take-homes, a question bank, and analysis of 9,760 job
  descriptions.
- **[Engineer1999/A-Curated-List-of-ML-System-Design-Case-Studies](https://github.com/Engineer1999/A-Curated-List-of-ML-System-Design-Case-Studies)**
  (~11.2k★): 300+ ML system-design case studies from 80+ companies.
- **[karpathy/nanochat](https://github.com/karpathy/nanochat)** (~61.4k★): train a full ChatGPT-style
  stack for about $100 — the best end-to-end "build it to understand it" project.

---

## Top picks

Quick reference (all are linked in the sections below):

- **Roadmaps:** nilbuild/developer-roadmap, ossu/computer-science, Developer-Y/cs-video-courses, sindresorhus/awesome, milanm/DevOps-Roadmap
- **System design & API:** donnemartin/system-design-primer, ashishps1/awesome-system-design-resources, karanpratapsingh/system-design, binhnguyennus/awesome-scalability, ashishps1/awesome-low-level-design, ByteByteGoHq/system-design-101, microsoft/api-guidelines, aip-dev/google.aip.dev, OWASP/CheatSheetSeries
- **Distributed systems & DBs:** aphyr/distsys-class, jepsen-io/maelstrom, jepsen-io/jepsen, ept/ddia-references, pingcap/talent-plan, cmu-db/bustub, tlaplus/Examples, eliben/raft, hashicorp/raft, etcd-io/etcd
- **Coding interview:** jwasham/coding-interview-university, yangshun/tech-interview-handbook, neetcode-gh/leetcode, seanprashad/leetcode-patterns
- **Behavioral & leadership:** ashishps1/awesome-behavioral-interviews, engineering-management/awesome-engineering-management, charlax/engineering-management
- **DevOps & SRE:** bregman-arie/devops-exercises, mxssl/sre-interview-prep-guide, upgundecha/howtheysre, danluu/post-mortems, kelseyhightower/kubernetes-the-hard-way, dastergon/awesome-sre, MichaelCade/90DaysOfDevOps, open-telemetry/semantic-conventions
- **MLOps:** GokuMohandas/Made-With-ML, DataTalksClub/mlops-zoomcamp, mlflow/mlflow, ray-project/ray
- **AI interview prep:** alexeygrigorev/ai-engineering-field-guide, alirezadir/AIMLInterviews, anthropics/original_performance_takehome, openai/parameter-golf, chiphuyen/aie-book, chiphuyen/dmls-book, Engineer1999/A-Curated-List-of-ML-System-Design-Case-Studies, stas00/ml-engineering, harvard-edge/cs249r_book
- **AI foundations:** rasbt/LLMs-from-scratch, karpathy/nanochat, karpathy/nn-zero-to-hero, mlabonne/llm-course, stanford-cs336/lectures, gpu-mode/lectures, jax-ml/scaling-book, huggingface/smol-course, huggingface/agents-course
- **Vendor:** anthropics/claude-cookbooks, anthropics/prompt-eng-interactive-tutorial, anthropics/claude-code, anthropics/claude-agent-sdk-python, openai/openai-cookbook, openai/openai-agents-python, openai/codex, modelcontextprotocol/modelcontextprotocol, agentskills/agentskills
- **Agents:** langchain-ai/langgraph, stanfordnlp/dspy, pydantic/pydantic-ai, 567-labs/instructor, humanlayer/12-factor-agents, mem0ai/mem0, letta-ai/letta, SWE-bench/SWE-bench, nibzard/awesome-agentic-patterns
- **Evals & safety:** promptfoo/promptfoo, EleutherAI/lm-evaluation-harness, UKGovernmentBEIS/inspect_ai, vibrantlabsai/ragas, langfuse/langfuse, NVIDIA/garak, microsoft/PyRIT, OWASP/www-project-top-10-for-large-language-model-applications
- **Inference & training:** vllm-project/vllm, sgl-project/sglang, ggml-org/llama.cpp, Dao-AILab/flash-attention, triton-lang/triton, huggingface/trl, deepspeedai/DeepSpeed, NVIDIA/Megatron-LM, pytorch/torchtitan, verl-project/verl, LMCache/LMCache, llm-d/llm-d
- **RAG & vector:** facebookresearch/faiss, pgvector/pgvector, qdrant/qdrant, NirDiamant/RAG_Techniques, microsoft/graphrag, erikbern/ann-benchmarks, huggingface/sentence-transformers
- **Awesome lists:** Shubhamsaboo/awesome-llm-apps, e2b-dev/awesome-ai-agents, punkpeye/awesome-mcp-servers, dair-ai/Prompt-Engineering-Guide, hesreallyhim/awesome-claude-code

---

## Roadmaps, curricula & meta-lists

- [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) — ~374k★, roadmap.sh source; per-topic content in `roadmaps/<slug>/content` (ex-kamranahmedse)
- [nilbuild/design-patterns-for-humans](https://github.com/nilbuild/design-patterns-for-humans) — ~49k★, Plain-English design patterns guide by roadmap.sh author (ex-kamranahmedse) (stale: pushed 2024)
- [ossu/computer-science](https://github.com/ossu/computer-science) — ~214k★, Free self-taught CS degree curriculum
- [Developer-Y/cs-video-courses](https://github.com/Developer-Y/cs-video-courses) — ~85.2k★, Index of university CS courses with video lectures
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) — ~554k★, Index of awesome lists; discovery starting point
- [zhashkevych/awesome-backend](https://github.com/zhashkevych/awesome-backend) — ~3.5k★, Opinionated backend resources (English and Russian)
- [milanm/DevOps-Roadmap](https://github.com/milanm/DevOps-Roadmap) — ~21.1k★, DevOps roadmap with learning resources, 2026 edition
- [datastacktv/data-engineer-roadmap](https://github.com/datastacktv/data-engineer-roadmap) — ~12.8k★, Data engineer roadmap, 2021 edition (stale: pushed 2022)
- [AI] [AgenticAiLabs/Ai-Engineering-Roadmap](https://github.com/AgenticAiLabs/Ai-Engineering-Roadmap) — ~1.5k★, Self-taught AI engineer path; open curriculum
- [AI] [AMAI-GmbH/AI-Expert-Roadmap](https://github.com/AMAI-GmbH/AI-Expert-Roadmap) — ~31.4k★, Popular AI-expert roadmap graphic; content is the 2022 edition (stale: pushed 2025)
- [AI] [mrdbourke/machine-learning-roadmap](https://github.com/mrdbourke/machine-learning-roadmap) — ~7.9k★, ML concepts roadmap; pre-LLM (stale: pushed 2022)
- [AI] [ZuzooVn/machine-learning-for-software-engineers](https://github.com/ZuzooVn/machine-learning-for-software-engineers) — ~28.9k★, Study plan for engineers moving into ML; pre-LLM (stale: pushed 2024)

---

## System design, architecture & APIs

### System design interview & primers
- [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) — ~381k★, Canonical system-design study guide with Anki decks [in repo]
- [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) — ~91.8k★, Visual system-design explainers (stale: pushed 2025) [in repo]
- [binhnguyennus/awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) — ~76.6k★, Scalability patterns indexed from company engineering blogs [in repo]
- [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) — ~44k★, Free system-design concepts and interview resources [in repo]
- [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) — ~47.5k★, Free system-design course notes on scale and interviews [in repo]
- [madd86/awesome-system-design](https://github.com/madd86/awesome-system-design) — ~12.7k★, System design (distributed systems) resource list [in repo]
- [AI] [systemdesign42/system-design-academy](https://github.com/systemdesign42/system-design-academy) — ~30.1k★, System-design link hub with an AI-engineering section
- [liquidslr/system-design-notes](https://github.com/liquidslr/system-design-notes) — ~29.9k★, Notes on Alex Xu's System Design Interview book
- [InterviewReady/system-design-resources](https://github.com/InterviewReady/system-design-resources) — ~18.6k★, Curated system-design resource list (stale: pushed 2025)
- [ashishps1/awesome-low-level-design](https://github.com/ashishps1/awesome-low-level-design) — ~28.5k★, LLD/OOD concepts and interview problems with solutions [in repo]

### Engineering blogs & reading lists
- [kilimchoi/engineering-blogs](https://github.com/kilimchoi/engineering-blogs) — ~39.1k★, Large index of company engineering blogs (stale: pushed 2024)

### Architecture, DDD & design patterns
- [mehdihadeli/awesome-software-architecture](https://github.com/mehdihadeli/awesome-software-architecture) — ~11.9k★, Software architecture articles, videos and resources
- [heynickc/awesome-ddd](https://github.com/heynickc/awesome-ddd) — ~12.4k★, DDD, CQRS and event-sourcing resources
- [architecture-decision-record/architecture-decision-record](https://github.com/architecture-decision-record/architecture-decision-record) — ~17.7k★, ADR templates and examples (ex-joelparkerhenderson)
- [DovAmir/awesome-design-patterns](https://github.com/DovAmir/awesome-design-patterns) — ~50.1k★, Software and architecture design-pattern link list (stale: pushed 2024)
- [faif/python-patterns](https://github.com/faif/python-patterns) — ~43.1k★, Design patterns and idioms in Python
- [Sairyss/domain-driven-hexagon](https://github.com/Sairyss/domain-driven-hexagon) — ~15.1k★, DDD and hexagonal architecture guide with examples (stale: pushed 2024)

### API design & security
- [microsoft/api-guidelines](https://github.com/microsoft/api-guidelines) — ~23.4k★, Microsoft REST API guidelines
- [zalando/restful-api-guidelines](https://github.com/zalando/restful-api-guidelines) — ~3.3k★, Zalando REST and event API guidelines
- [aip-dev/google.aip.dev](https://github.com/aip-dev/google.aip.dev) — ~1.7k★, Google API Improvement Proposals (resource-oriented API design)
- [OAI/OpenAPI-Specification](https://github.com/OAI/OpenAPI-Specification) — ~31.4k★, OpenAPI specification repository
- [shieldfy/API-Security-Checklist](https://github.com/shieldfy/API-Security-Checklist) — ~23.4k★, API security countermeasures checklist
- [OWASP/API-Security](https://github.com/OWASP/API-Security) — ~2.4k★, OWASP API Security project
- [OWASP/CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries) — ~34.5k★, Concise OWASP security cheat sheets

### Engineering practice, design docs & RFC culture
- [microsoft/code-with-engineering-playbook](https://github.com/microsoft/code-with-engineering-playbook) — ~2.8k★, Engineering fundamentals playbook (reviews, testing, CI/CD, observability)
- [google/eng-practices](https://github.com/google/eng-practices) — ~23.3k★, Google code-review guidelines (archived; pushed 2024)
- [python/peps](https://github.com/python/peps) — ~5k★, Python Enhancement Proposals; model RFC process
- [rust-lang/rfcs](https://github.com/rust-lang/rfcs) — ~6.7k★, Rust RFCs; study design-doc culture
- [kubernetes/enhancements](https://github.com/kubernetes/enhancements) — ~4k★, Kubernetes enhancement proposals (KEPs) at large scale

---

## Distributed systems, consensus & databases

### Learning material & verification tools
- [theanalyst/awesome-distributed-systems](https://github.com/theanalyst/awesome-distributed-systems) — ~12.5k★, Distributed systems learning resource list (stale: pushed 2025) [in repo]
- [aphyr/distsys-class](https://github.com/aphyr/distsys-class) — ~10.4k★, Kyle Kingsbury's distributed systems class materials (stale: pushed 2025) [in repo]
- [jepsen-io/maelstrom](https://github.com/jepsen-io/maelstrom) — ~3.8k★, Toy distributed-system workbench; basis of Gossip Glomers [in repo]
- [jepsen-io/jepsen](https://github.com/jepsen-io/jepsen) — ~7.6k★, Distributed systems verification with fault injection
- [ept/ddia-references](https://github.com/ept/ddia-references) — ~7.3k★, Literature references for Designing Data-Intensive Applications [in repo]
- [pingcap/awesome-database-learning](https://github.com/pingcap/awesome-database-learning) — ~11.3k★, Database internals learning materials (stale: pushed 2024)
- [pingcap/talent-plan](https://github.com/pingcap/talent-plan) — ~11.1k★, Hands-on distributed database and systems training courses
- [dgryski/awesome-consensus](https://github.com/dgryski/awesome-consensus) — ~2.2k★, Paxos, Raft and consensus resource list (stale: pushed 2024)
- [raft/raft.github.io](https://github.com/raft/raft.github.io) — ~1.5k★, Raft website: paper, visualizations, implementations
- [rxin/db-readings](https://github.com/rxin/db-readings) — ~8.2k★, Readings in databases (stale: pushed 2024)
- [cmu-db/bustub](https://github.com/cmu-db/bustub) — ~5.2k★, CMU 15-445 educational relational DBMS
- [dhamaniasad/awesome-postgres](https://github.com/dhamaniasad/awesome-postgres) — ~12.2k★, PostgreSQL tools and resources list
- [tlaplus/Examples](https://github.com/tlaplus/Examples) — ~1.7k★, Library of TLA+ specifications
- [tlaplus/tlaplus](https://github.com/tlaplus/tlaplus) — ~3.4k★, TLA+ tools and TLC model checker

### Consensus implementations worth reading
- [etcd-io/etcd](https://github.com/etcd-io/etcd) — ~52.7k★, Raft-based KV store; production consensus reference
- [hashicorp/raft](https://github.com/hashicorp/raft) — ~9.2k★, Go Raft implementation
- [eliben/raft](https://github.com/eliben/raft) — ~1.4k★, Raft in Go with accompanying blog series

### Reference systems worth reading
- [apache/kafka](https://github.com/apache/kafka) — ~34.5k★, Distributed event streaming platform
- [redis/redis](https://github.com/redis/redis) — ~78k★, In-memory data store
- [duckdb/duckdb](https://github.com/duckdb/duckdb) — ~44.1k★, Embedded analytical database
- [postgres/postgres](https://github.com/postgres/postgres) — ~23.2k★, PostgreSQL source mirror
- [apple/foundationdb](https://github.com/apple/foundationdb) — ~16.9k★, Distributed transactional key-value store
- [ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse) — ~51.6k★, Real-time analytics database
- [temporalio/temporal](https://github.com/temporalio/temporal) — ~25.1k★, Durable workflow execution service
- [AI] [conductor-oss/conductor](https://github.com/conductor-oss/conductor) — ~32.6k★, Durable workflow and agent orchestration

---

## Backend, CS fundamentals & languages

### Build-to-learn & fundamentals
- [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) — ~570k★, Recreate databases, Git, Docker and more from scratch (ex-danistefanovic)
- [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) — ~292k★, Project-based tutorials organised by language
- [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) — ~404k★, Free programming books index (ex-vhf)
- [realworld-apps/realworld](https://github.com/realworld-apps/realworld) — ~84.4k★, Medium-clone spec implemented across stacks (ex-gothinkster)
- [papers-we-love/papers-we-love](https://github.com/papers-we-love/papers-we-love) — ~112k★, CS papers to read and discuss
- [trimstray/the-book-of-secret-knowledge](https://github.com/trimstray/the-book-of-secret-knowledge) — ~267k★, Sysadmin and devops lists, manuals and cheatsheets (stale: pushed 2024)
- [jlevy/the-art-of-command-line](https://github.com/jlevy/the-art-of-command-line) — ~163k★, One-page command-line mastery (stale: pushed 2024)
- [goldbergyoni/nodebestpractices](https://github.com/goldbergyoni/nodebestpractices) — ~106k★, Node.js best-practices list

### Python
- [vinta/awesome-python](https://github.com/vinta/awesome-python) — ~341k★, The Python awesome list
- [satwikkansal/wtfpython](https://github.com/satwikkansal/wtfpython) — ~37.2k★, Python gotchas and surprising behaviours
- [dabeaz-course/practical-python](https://github.com/dabeaz-course/practical-python) — ~11k★, David Beazley's Practical Python course
- [fastapi/fastapi](https://github.com/fastapi/fastapi) — ~105k★, Dominant Python API framework for model-serving backends
- [fastapi/full-stack-fastapi-template](https://github.com/fastapi/full-stack-fastapi-template) — ~46.5k★, FastAPI, React and Postgres template (ex-tiangolo)
- [zhanymkanov/fastapi-best-practices](https://github.com/zhanymkanov/fastapi-best-practices) — ~18.4k★, FastAPI conventions from production use
- [AI] [pydantic/pydantic](https://github.com/pydantic/pydantic) — ~30k★, Type-hint validation; backbone of LLM structured outputs
- [sqlalchemy/sqlalchemy](https://github.com/sqlalchemy/sqlalchemy) — ~12.4k★, Python database toolkit and ORM
- [celery/celery](https://github.com/celery/celery) — ~29.4k★, Distributed task queue
- [Kludex/starlette](https://github.com/Kludex/starlette) — ~12.8k★, ASGI framework under FastAPI (ex-encode)
- [python/mypy](https://github.com/python/mypy) — ~20.8k★, Static typing for Python
- [pytest-dev/pytest](https://github.com/pytest-dev/pytest) — ~14.9k★, Python test framework
- [HypothesisWorks/hypothesis](https://github.com/HypothesisWorks/hypothesis) — ~9.4k★, Property-based testing for Python
- [astral-sh/uv](https://github.com/astral-sh/uv) — ~93.4k★, Fast Python package and project manager
- [astral-sh/ruff](https://github.com/astral-sh/ruff) — ~52k★, Fast Python linter and formatter

### Go
- [avelino/awesome-go](https://github.com/avelino/awesome-go) — ~200k★, The Go awesome list
- [golang-standards/project-layout](https://github.com/golang-standards/project-layout) — ~56.8k★, Community Go project layout convention
- [quii/learn-go-with-tests](https://github.com/quii/learn-go-with-tests) — ~24k★, Learn Go with test-driven development
- [teivah/100-go-mistakes](https://github.com/teivah/100-go-mistakes) — ~8k★, 100 Go mistakes and how to avoid them
- [uber-go/guide](https://github.com/uber-go/guide) — ~17.8k★, Uber Go style guide

### Rust
- [rust-unofficial/awesome-rust](https://github.com/rust-unofficial/awesome-rust) — ~61.6k★, The Rust awesome list
- [rust-lang/book](https://github.com/rust-lang/book) — ~18.8k★, The Rust Programming Language book
- [rust-lang/rustlings](https://github.com/rust-lang/rustlings) — ~65.1k★, Small exercises for learning Rust

### TypeScript & Node
- [sindresorhus/awesome-nodejs](https://github.com/sindresorhus/awesome-nodejs) — ~67.8k★, Node.js packages and resources list
- [microsoft/TypeScript](https://github.com/microsoft/TypeScript) — ~112k★, TypeScript language and compiler
- [AI] [vercel/ai](https://github.com/vercel/ai) — ~28.6k★, TypeScript AI SDK for building LLM apps
- [AI] [mastra-ai/mastra](https://github.com/mastra-ai/mastra) — ~30.2k★, TypeScript framework for AI agents and workflows

---

## Coding interview & algorithms

- [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university) — ~366k★, Full CS study plan for software-engineer interviews [in repo]
- [yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) — ~144k★, Coding interview prep, resume and negotiation guides
- [neetcode-gh/leetcode](https://github.com/neetcode-gh/leetcode) — ~6.5k★, NeetCode solutions; companion to the NeetCode roadmap
- [seanprashad/leetcode-patterns](https://github.com/seanprashad/leetcode-patterns) — ~14.5k★, Pattern-based LeetCode question list
- [labuladong/fucking-algorithm](https://github.com/labuladong/fucking-algorithm) — ~136k★, LeetCode patterns explained step by step (Chinese-origin)
- [ByteByteGoHq/coding-interview-patterns](https://github.com/ByteByteGoHq/coding-interview-patterns) — ~1.3k★, All solutions for the Coding Interview Patterns book
- [kdn251/interviews](https://github.com/kdn251/interviews) — ~65.6k★, Interview study notes and problem lists (stale: pushed 2025)
- [donnemartin/interactive-coding-challenges](https://github.com/donnemartin/interactive-coding-challenges) — ~32k★, 120+ interactive Python interview challenges (stale: pushed 2024)
- [DopplerHQ/awesome-interview-questions](https://github.com/DopplerHQ/awesome-interview-questions) — ~86.1k★, List of interview-question lists by language (archived; pushed 2024)
- [TheAlgorithms/Python](https://github.com/TheAlgorithms/Python) — ~227k★, Algorithm implementations in Python
- [trekhleb/javascript-algorithms](https://github.com/trekhleb/javascript-algorithms) — ~197k★, Algorithms and data structures in JavaScript
- [krahets/hello-algo](https://github.com/krahets/hello-algo) — ~133k★, Animated illustrated data structures and algorithms tutorial
- [poteto/hiring-without-whiteboards](https://github.com/poteto/hiring-without-whiteboards) — ~54.4k★, Companies with non-whiteboard interview processes

---

## Behavioral, leadership & engineering management

- [ashishps1/awesome-behavioral-interviews](https://github.com/ashishps1/awesome-behavioral-interviews) — ~9k★, Behavioral interview tips and resources (stale: pushed 2025) [in repo]
- [engineering-management/awesome-engineering-management](https://github.com/engineering-management/awesome-engineering-management) — ~2.8k★, Engineering management learning and practice pointers [in repo]
- [charlax/engineering-management](https://github.com/charlax/engineering-management) — ~8.4k★, Inspiring engineering-management resources
- [ryanburgess/engineer-manager](https://github.com/ryanburgess/engineer-manager) — ~10.7k★, Engineering manager resource links
- [kuchin/awesome-cto](https://github.com/kuchin/awesome-cto) — ~35.9k★, Resources for CTOs and technical leaders
- [ZachGoldberg/Startup-CTO-Handbook](https://github.com/ZachGoldberg/Startup-CTO-Handbook) — ~14.3k★, Startup CTO leadership and management handbook (stale: pushed 2025)

---

## DevOps, SRE, cloud-native & observability

### Interview prep, exercises & SRE practice
- [bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises) — ~87.2k★, DevOps, SRE and cloud interview questions and exercises [in repo]
- [mxssl/sre-interview-prep-guide](https://github.com/mxssl/sre-interview-prep-guide) — ~9.3k★, SRE interview preparation guide [in repo]
- [upgundecha/howtheysre](https://github.com/upgundecha/howtheysre) — ~9.9k★, How companies run SRE; curated public resources [in repo]
- [danluu/post-mortems](https://github.com/danluu/post-mortems) — ~12.8k★, Collection of public postmortems [in repo]
- [dastergon/awesome-sre](https://github.com/dastergon/awesome-sre) — ~13.8k★, SRE and production engineering resource list (stale: pushed 2025)
- [MichaelCade/90DaysOfDevOps](https://github.com/MichaelCade/90DaysOfDevOps) — ~31k★, 90-day DevOps learning-in-public curriculum
- [DevOpsHiveHQ/dynamic-devops-roadmap](https://github.com/DevOpsHiveHQ/dynamic-devops-roadmap) — ~2.5k★, Free pragmatic DevOps learning path
- [rohitg00/devops-interview-questions](https://github.com/rohitg00/devops-interview-questions) — ~2.1k★, DevOps interview question hub

### Kubernetes & containers
- [ramitsurana/awesome-kubernetes](https://github.com/ramitsurana/awesome-kubernetes) — ~16.2k★, Kubernetes resource list [in repo]
- [kelseyhightower/kubernetes-the-hard-way](https://github.com/kelseyhightower/kubernetes-the-hard-way) — ~51k★, Bootstrap Kubernetes manually; still the reference walkthrough (stale: pushed 2025) [in repo]
- [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) — ~128k★, Kubernetes source
- [derailed/k9s](https://github.com/derailed/k9s) — ~35.3k★, Terminal UI for Kubernetes clusters
- [kubernetes-sigs/kind](https://github.com/kubernetes-sigs/kind) — ~15.7k★, Kubernetes in Docker for local clusters
- [helm/helm](https://github.com/helm/helm) — ~30.8k★, Kubernetes package manager
- [argoproj/argo-cd](https://github.com/argoproj/argo-cd) — ~24.8k★, Declarative GitOps continuous delivery
- [veggiemonk/awesome-docker](https://github.com/veggiemonk/awesome-docker) — ~37.4k★, Docker resource list
- [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo) — ~21.3k★, 10-service cloud-native demo application

### Service mesh & networking
- [istio/istio](https://github.com/istio/istio) — ~38.6k★, Service mesh: connect, secure, observe
- [envoyproxy/envoy](https://github.com/envoyproxy/envoy) — ~29.4k★, Edge and service proxy
- [cilium/cilium](https://github.com/cilium/cilium) — ~26k★, eBPF networking, security and observability

### IaC, CI/CD, GitOps & cloud
- [shuaibiyy/awesome-tf](https://github.com/shuaibiyy/awesome-tf) — ~6.7k★, Terraform and OpenTofu resource list (ex-awesome-terraform)
- [hashicorp/terraform](https://github.com/hashicorp/terraform) — ~50.5k★, Infrastructure as code tool
- [open-guides/og-aws](https://github.com/open-guides/og-aws) — ~36.5k★, Practical AWS guide (stale: pushed 2024)
- [cncf/landscape](https://github.com/cncf/landscape) — ~10k★, CNCF cloud-native landscape

### Observability
- [prometheus/prometheus](https://github.com/prometheus/prometheus) — ~68.4k★, Monitoring system and time-series database
- [grafana/grafana](https://github.com/grafana/grafana) — ~78.6k★, Observability and visualization platform
- [jaegertracing/jaeger](https://github.com/jaegertracing/jaeger) — ~23.5k★, Distributed tracing platform
- [open-telemetry/opentelemetry-specification](https://github.com/open-telemetry/opentelemetry-specification) — ~4.4k★, OpenTelemetry specification
- [AI] [open-telemetry/semantic-conventions](https://github.com/open-telemetry/semantic-conventions) — ~705★, Telemetry standards; includes GenAI semantic conventions
- [AI] [Arize-ai/openinference](https://github.com/Arize-ai/openinference) — ~1.4k★, OpenTelemetry instrumentation for AI observability

### Resilience & chaos engineering
- [Shopify/toxiproxy](https://github.com/Shopify/toxiproxy) — ~12.6k★, TCP proxy to simulate network faults

---

## MLOps, data engineering & ML systems

### Lists
- [AI] [EthicalML/awesome-production-machine-learning](https://github.com/EthicalML/awesome-production-machine-learning) — ~21.2k★, Open-source libraries to deploy, monitor and version ML
- [AI] [tensorchord/Awesome-LLMOps](https://github.com/tensorchord/Awesome-LLMOps) — ~6k★, LLMOps tools list
- [igorbarinov/awesome-data-engineering](https://github.com/igorbarinov/awesome-data-engineering) — ~9.4k★, Data engineering tools list

### Courses
- [AI] [GokuMohandas/Made-With-ML](https://github.com/GokuMohandas/Made-With-ML) — ~50.4k★, Design, develop, deploy and iterate production-grade ML
- [AI] [DataTalksClub/mlops-zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) — ~15.7k★, Free MLOps course
- [AI] [DataTalksClub/llm-zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp) — ~7.9k★, Free course on real-life LLM applications
- [DataTalksClub/data-engineering-zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) — ~47.5k★, Free 12-week data engineering course

### Platforms & tooling
- [AI] [mlflow/mlflow](https://github.com/mlflow/mlflow) — ~29.3k★, Open-source platform for agents, LLMs and ML models
- [AI] [kubeflow/kubeflow](https://github.com/kubeflow/kubeflow) — ~16k★, Cloud-native AI platform on Kubernetes
- [AI] [kserve/kserve](https://github.com/kserve/kserve) — ~6.3k★, Distributed generative and predictive inference platform
- [AI] [bentoml/BentoML](https://github.com/bentoml/BentoML) — ~9k★, Build and serve model inference APIs
- [AI] [ray-project/ray](https://github.com/ray-project/ray) — ~44.6k★, AI compute engine; distributed training and serving
- [AI] [feast-dev/feast](https://github.com/feast-dev/feast) — ~7.4k★, Open-source feature store
- [AI] [Netflix/metaflow](https://github.com/Netflix/metaflow) — ~10.4k★, Build, manage and deploy AI/ML systems
- [AI] [evidentlyai/evidently](https://github.com/evidentlyai/evidently) — ~8.2k★, ML and LLM observability framework
- [AI] [treeverse/dvc](https://github.com/treeverse/dvc) — ~16.1k★, Data versioning and ML experiments (ex-iterative)
- [AI] [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) — ~68.6k★, Classic ML library for Python
- [fivetran/great_expectations](https://github.com/fivetran/great_expectations) — ~12k★, Data quality testing (ex-great-expectations org)
- [dbt-labs/dbt](https://github.com/dbt-labs/dbt) — ~14.3k★, SQL data transformation (ex-dbt-core)
- [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) — ~24.3k★, Workflow orchestration framework
- [dagster-io/dagster](https://github.com/dagster-io/dagster) — ~16.6k★, Data and AI orchestration platform
- [apache/airflow](https://github.com/apache/airflow) — ~48k★, Workflow scheduling and orchestration platform
- [apache/spark](https://github.com/apache/spark) — ~44.8k★, Large-scale analytics engine

---

## AI foundations, courses & from-scratch

### Build LLMs from scratch
- [AI] [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) — ~110k★, Build a ChatGPT-like LLM in PyTorch step by step
- [AI] [rasbt/reasoning-from-scratch](https://github.com/rasbt/reasoning-from-scratch) — ~6.2k★, Implement a reasoning LLM in PyTorch
- [AI] [karpathy/nanochat](https://github.com/karpathy/nanochat) — ~61.4k★, Train a full ChatGPT-style stack for about $100
- [AI] [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT) — ~65.7k★, Simplest GPT training and finetuning repo (stale: pushed 2025)
- [AI] [karpathy/nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero) — ~26.6k★, Neural networks zero-to-hero course code (stale: pushed 2024)
- [AI] [karpathy/micrograd](https://github.com/karpathy/micrograd) — ~19.4k★, Tiny scalar autograd engine
- [AI] [karpathy/llm.c](https://github.com/karpathy/llm.c) — ~31.7k★, LLM training in raw C/CUDA (stale: pushed 2025)
- [AI] [karpathy/LLM101n](https://github.com/karpathy/LLM101n) — ~37.5k★, Planned storyteller-LLM course; never completed (archived; pushed 2024)
- [AI] [labmlai/annotated_deep_learning_paper_implementations](https://github.com/labmlai/annotated_deep_learning_paper_implementations) — ~67.9k★, 60+ annotated deep-learning paper implementations
- [AI] [harvardnlp/annotated-transformer](https://github.com/harvardnlp/annotated-transformer) — ~7.6k★, Annotated Attention Is All You Need (stale: pushed 2024)
- [AI] [jingyaogong/minimind](https://github.com/jingyaogong/minimind) — ~77.3k★, Train a 64M-parameter LLM from scratch in hours
- [AI] [Lightning-AI/litgpt](https://github.com/Lightning-AI/litgpt) — ~13.8k★, 20+ LLMs with pretrain, finetune and deploy recipes

### Courses & curricula
- [AI] [mlabonne/llm-course](https://github.com/mlabonne/llm-course) — ~85.8k★, LLM course with roadmaps and Colab notebooks
- [AI] [mlabonne/llm-datasets](https://github.com/mlabonne/llm-datasets) — ~4.9k★, Datasets and tools for post-training
- [AI] [chiphuyen/aie-book](https://github.com/chiphuyen/aie-book) — ~18.7k★, AI Engineering book resources [in repo]
- [AI] [huggingface/agents-course](https://github.com/huggingface/agents-course) — ~36.6k★, Hugging Face Agents course
- [AI] [huggingface/smol-course](https://github.com/huggingface/smol-course) — ~6.8k★, Course on aligning small models
- [AI] [huggingface/alignment-handbook](https://github.com/huggingface/alignment-handbook) — ~5.7k★, Recipes to align LMs with human and AI preferences
- [AI] [huggingface/open-r1](https://github.com/huggingface/open-r1) — ~26.5k★, Open reproduction of DeepSeek-R1
- [AI] [huggingface/nanotron](https://github.com/huggingface/nanotron) — ~2.9k★, Minimal 3D-parallelism LLM training
- [AI] [stanford-cs336/lectures](https://github.com/stanford-cs336/lectures) — ~4.2k★, Stanford CS336 Spring 2026 executable lectures
- [AI] [stanford-cs336/assignment1-basics](https://github.com/stanford-cs336/assignment1-basics) — ~3.3k★, CS336 Assignment 1: language modeling basics
- [AI] [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) — ~126k★, 21-lesson generative AI curriculum
- [AI] [microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) — ~83.4k★, 18-lesson AI agents curriculum
- [AI] [microsoft/mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners) — ~17.9k★, Model Context Protocol fundamentals curriculum
- [AI] [HandsOnLLM/Hands-On-Large-Language-Models](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models) — ~30.7k★, Official code for O'Reilly Hands-On Large Language Models
- [AI] [PacktPublishing/LLM-Engineers-Handbook](https://github.com/PacktPublishing/LLM-Engineers-Handbook) — ~5.5k★, Code for LLM Engineer's Handbook, fundamentals to deployment
- [AI] [itsdecodingai/llm-twin-course](https://github.com/itsdecodingai/llm-twin-course) — ~4.4k★, Free end-to-end LLM Twin production course (ex-decodingml)
- [AI] [swyxio/ai-notes](https://github.com/swyxio/ai-notes) — ~6.3k★, swyx's AI notes for software engineers

### GPU, performance & scaling
- [AI] [gpu-mode/lectures](https://github.com/gpu-mode/lectures) — ~7.3k★, GPU MODE lecture materials
- [AI] [jax-ml/scaling-book](https://github.com/jax-ml/scaling-book) — ~1.6k★, How To Scale Your Model textbook
- [AI] [gpu-mode/Triton-Puzzles](https://github.com/gpu-mode/Triton-Puzzles) — ~2.7k★, Puzzles for learning Triton (ex-srush)
- [AI] [srush/GPU-Puzzles](https://github.com/srush/GPU-Puzzles) — ~12.7k★, CUDA puzzles (stale: pushed 2024)
- [AI] [srush/Tensor-Puzzles](https://github.com/srush/Tensor-Puzzles) — ~4.5k★, PyTorch tensor puzzles (stale: pushed 2024)
- [AI] [KellerJordan/modded-nanogpt](https://github.com/KellerJordan/modded-nanogpt) — ~6.1k★, NanoGPT speedrun: 124M model in about 90 seconds

### Math & deep-learning books
- [AI] [d2l-ai/d2l-en](https://github.com/d2l-ai/d2l-en) — ~30.2k★, Interactive Dive into Deep Learning book (stale: pushed 2024)
- [AI] [fastai/fastbook](https://github.com/fastai/fastbook) — ~25.6k★, fast.ai book as notebooks
- [AI] [udlbook/udlbook](https://github.com/udlbook/udlbook) — ~10.2k★, Understanding Deep Learning book
- [AI] [mml-book/mml-book.github.io](https://github.com/mml-book/mml-book.github.io) — ~16.4k★, Mathematics for Machine Learning companion (stale: pushed 2025)
- [AI] [ageron/handson-ml3](https://github.com/ageron/handson-ml3) — ~14.7k★, Hands-On Machine Learning notebooks
- [AI] [openai/spinningup](https://github.com/openai/spinningup) — ~12.1k★, Educational deep reinforcement learning resource (stale: pushed 2024)

### Open-model codebases
- [AI] [allenai/OLMo](https://github.com/allenai/OLMo) — ~6.8k★, Fully open LM: training, evaluation and inference code (stale: pushed 2025)
- [AI] [allenai/open-instruct](https://github.com/allenai/open-instruct) — ~4k★, AllenAI post-training codebase
- [AI] [eugeneyan/open-llms](https://github.com/eugeneyan/open-llms) — ~12.9k★, List of open LLMs available for commercial use (stale: pushed 2025)
- [AI] [deepseek-ai/DeepSeek-V3](https://github.com/deepseek-ai/DeepSeek-V3) — ~105k★, DeepSeek-V3 model repository (stale: pushed 2025)
- [AI] [deepseek-ai/DeepSeek-R1](https://github.com/deepseek-ai/DeepSeek-R1) — ~92.1k★, DeepSeek-R1 reasoning model repository (stale: pushed 2025)
- [AI] [QwenLM/Qwen3](https://github.com/QwenLM/Qwen3) — ~27.8k★, Qwen3 model series
- [AI] [google-deepmind/gemma](https://github.com/google-deepmind/gemma) — ~5.9k★, Gemma open-weight LLM library

---

## AI interview prep & ML system design

- [AI] [alexeygrigorev/ai-engineering-field-guide](https://github.com/alexeygrigorev/ai-engineering-field-guide) — ~6.3k★, Data-driven AI-engineering interview guide: 51 companies, take-homes, questions
- [AI] [alirezadir/AIMLInterviews](https://github.com/alirezadir/AIMLInterviews) — ~10.8k★, GenAI, agentic AI and ML interview guide [in repo]
- [AI] [anthropics/original_performance_takehome](https://github.com/anthropics/original_performance_takehome) — ~4.2k★, Anthropic's real performance take-home: minimise simulated-machine cycle count
- [AI] [openai/parameter-golf](https://github.com/openai/parameter-golf) — ~5.2k★, OpenAI challenge: best LM within 16MB, trained under 10 minutes
- [AI] [amitshekhariitbhu/ai-engineering-interview-questions](https://github.com/amitshekhariitbhu/ai-engineering-interview-questions) — ~3.9k★, AI engineering interview questions and answers cheat sheet
- [AI] [pallavi-shekhar/ai-engineering-interview-questions-company-wise](https://github.com/pallavi-shekhar/ai-engineering-interview-questions-company-wise) — ~2.3k★, AI engineering interview Q&A organised by top AI company
- [AI] [KalyanKS-NLP/LLM-Interview-Questions-and-Answers-Hub](https://github.com/KalyanKS-NLP/LLM-Interview-Questions-and-Answers-Hub) — ~1.1k★, 100+ LLM interview questions with answers
- [AI] [Devinterview-io/llms-interview-questions](https://github.com/Devinterview-io/llms-interview-questions) — ~1.1k★, LLM interview questions and answers
- [AI] [andrewekhalel/MLQuestions](https://github.com/andrewekhalel/MLQuestions) — ~5k★, ML and computer-vision engineer interview questions
- [AI] [aishwaryanr/awesome-generative-ai-guide](https://github.com/aishwaryanr/awesome-generative-ai-guide) — ~30.7k★, GenAI research updates, interview resources and courses
- [AI] [khangich/machine-learning-interview](https://github.com/khangich/machine-learning-interview) — ~12.9k★, ML interview experiences from FAANG and others (stale: pushed 2023)
- [AI] [rbhatia46/Data-Science-Interview-Resources](https://github.com/rbhatia46/Data-Science-Interview-Resources) — ~3.5k★, Data science interview source list (stale: pushed 2024)
- [AI] [chiphuyen/ml-interviews-book](https://github.com/chiphuyen/ml-interviews-book) — ~4.8k★, ML interviews book content (stale: pushed 2025)
- [AI] [chiphuyen/machine-learning-systems-design](https://github.com/chiphuyen/machine-learning-systems-design) — ~10.8k★, Booklet on ML systems design with exercises (stale: pushed 2023)
- [AI] [chiphuyen/dmls-book](https://github.com/chiphuyen/dmls-book) — ~5.5k★, Designing Machine Learning Systems summaries and resources
- [AI] [ByteByteGoHq/ml-bytebytego](https://github.com/ByteByteGoHq/ml-bytebytego) — ~1.1k★, Reference materials for the ML System Design Interview book (stale: pushed 2025)
- [AI] [Engineer1999/A-Curated-List-of-ML-System-Design-Case-Studies](https://github.com/Engineer1999/A-Curated-List-of-ML-System-Design-Case-Studies) — ~11.2k★, 300+ ML system design case studies from 80+ companies (stale: pushed 2025)
- [AI] [eugeneyan/applied-ml](https://github.com/eugeneyan/applied-ml) — ~31.1k★, Papers and company blogs on applied ML (stale: pushed 2024)
- [AI] [eugeneyan/ml-design-docs](https://github.com/eugeneyan/ml-design-docs) — ~722★, ML design-doc template and examples (stale: pushed 2023)
- [AI] [harvard-edge/cs249r_book](https://github.com/harvard-edge/cs249r_book) — ~30.5k★, Machine Learning Systems textbook, foundations to agentic AI
- [AI] [stas00/ml-engineering](https://github.com/stas00/ml-engineering) — ~19.9k★, ML engineering open book: training at scale, GPUs, debugging

---

## AI vendor & official repos

### Anthropic
- [AI] [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) — ~56.4k★, Official notebooks and recipes for building with Claude (ex-anthropic-cookbook)
- [AI] [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) — ~40.8k★, Interactive prompt-engineering tutorial
- [AI] [anthropics/courses](https://github.com/anthropics/courses) — ~23.8k★, Anthropic courses: API, prompting, evals, tool use; dated (archived; pushed 2026)
- [AI] [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) — ~22.7k★, Quickstart projects for building with Claude (ex-anthropic-quickstarts)
- [AI] [anthropics/claude-code](https://github.com/anthropics/claude-code) — ~160k★, Agentic coding tool for the terminal
- [AI] [anthropics/skills](https://github.com/anthropics/skills) — ~209k★, Public Agent Skills repository
- [AI] [agentskills/agentskills](https://github.com/agentskills/agentskills) — ~28.2k★, Agent Skills specification and documentation
- [AI] [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) — ~50.1k★, Official directory of Claude Code plugins
- [AI] [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) — ~8.8k★, Claude Agent SDK for Python
- [AI] [anthropics/claude-agent-sdk-typescript](https://github.com/anthropics/claude-agent-sdk-typescript) — ~1.9k★, Claude Agent SDK for TypeScript
- [AI] [anthropics/anthropic-sdk-python](https://github.com/anthropics/anthropic-sdk-python) — ~4.2k★, Anthropic Python SDK
- [AI] [anthropics/anthropic-sdk-typescript](https://github.com/anthropics/anthropic-sdk-typescript) — ~2.2k★, Anthropic TypeScript SDK
- [AI] [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) — ~10.4k★, Claude Code GitHub Action
- [AI] [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) — ~7.4k★, AI security-review GitHub Action using Claude
- [AI] [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) — ~7.6k★, Lightweight filesystem and network sandbox for agents
- [AI] [anthropics/jacobian-lens](https://github.com/anthropics/jacobian-lens) — ~2.3k★, Companion code for a global-workspace interpretability paper
- [AI] [anthropics/evals](https://github.com/anthropics/evals) — ~457★, Datasets for model-written evaluations research (stale: pushed 2024)

### OpenAI
- [AI] [openai/openai-cookbook](https://github.com/openai/openai-cookbook) — ~78.4k★, Examples and guides for the OpenAI API
- [AI] [openai/openai-python](https://github.com/openai/openai-python) — ~32.4k★, Official Python SDK
- [AI] [openai/openai-node](https://github.com/openai/openai-node) — ~11.3k★, Official JavaScript/TypeScript SDK
- [AI] [openai/openai-agents-python](https://github.com/openai/openai-agents-python) — ~31.3k★, Lightweight multi-agent workflow framework
- [AI] [openai/openai-agents-js](https://github.com/openai/openai-agents-js) — ~4.1k★, Agents SDK for JavaScript with voice support
- [AI] [openai/swarm](https://github.com/openai/swarm) — ~22.3k★, Educational multi-agent orchestration framework
- [AI] [openai/codex](https://github.com/openai/codex) — ~139k★, Terminal coding agent
- [AI] [openai/skills](https://github.com/openai/skills) — ~30.4k★, Skills catalog for Codex
- [AI] [openai/gpt-oss](https://github.com/openai/gpt-oss) — ~20.6k★, Open-weight gpt-oss-120b and gpt-oss-20b models
- [AI] [openai/harmony](https://github.com/openai/harmony) — ~4.6k★, Response-format renderer for gpt-oss
- [AI] [openai/tiktoken](https://github.com/openai/tiktoken) — ~19.9k★, Fast BPE tokenizer for OpenAI models
- [AI] [openai/whisper](https://github.com/openai/whisper) — ~115k★, Speech recognition via large-scale weak supervision
- [AI] [openai/evals](https://github.com/openai/evals) — ~19.9k★, LLM evaluation framework and benchmark registry
- [AI] [openai/simple-evals](https://github.com/openai/simple-evals) — ~4.7k★, Lightweight evaluation reference implementations
- [AI] [openai/frontier-evals](https://github.com/openai/frontier-evals) — ~1.4k★, Frontier evaluations (ex-preparedness)
- [AI] [openai/mle-bench](https://github.com/openai/mle-bench) — ~1.8k★, Benchmark for AI agents on ML engineering tasks
- [AI] [openai/human-eval](https://github.com/openai/human-eval) — ~3.4k★, HumanEval code-generation benchmark
- [AI] [openai/openai-realtime-agents](https://github.com/openai/openai-realtime-agents) — ~7k★, Advanced agentic patterns on the Realtime API

### Model Context Protocol, A2A & other vendors
- [AI] [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) — ~9.9k★, MCP specification and documentation
- [AI] [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — ~93k★, MCP reference servers
- [AI] [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) — ~25.2k★, Official MCP Python SDK
- [AI] [modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) — ~13.9k★, Official MCP TypeScript SDK
- [AI] [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector) — ~11.5k★, Testing tools for MCP servers
- [AI] [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry) — ~7.6k★, Community registry for MCP servers
- [AI] [a2aproject/A2A](https://github.com/a2aproject/A2A) — ~27k★, Agent2Agent open interoperability protocol (ex-google-a2a)
- [AI] [google/adk-python](https://github.com/google/adk-python) — ~22.7k★, Code-first Python toolkit for building agents
- [AI] [google-gemini/cookbook](https://github.com/google-gemini/cookbook) — ~18.2k★, Examples and guides for the Gemini API
- [AI] [meta-llama/llama-cookbook](https://github.com/meta-llama/llama-cookbook) — ~18.6k★, Guide to building with Llama
- [AI] [ogx-ai/ogx](https://github.com/ogx-ai/ogx) — ~8.5k★, Open GenAI Stack (ex-meta-llama/llama-stack)

---

## AI agents, structured output, memory & coding agents

### Frameworks
- [AI] [langchain-ai/langchain](https://github.com/langchain-ai/langchain) — ~151k★, Agent engineering platform
- [AI] [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) — ~46.4k★, Stateful, resilient agent graphs
- [AI] [langchain-ai/langchainjs](https://github.com/langchain-ai/langchainjs) — ~18.4k★, LangChain for JavaScript
- [AI] [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) — ~32.1k★, Batteries-included agent harness
- [AI] [run-llama/llama_index](https://github.com/run-llama/llama_index) — ~53.3k★, Data and document framework for LLM apps
- [AI] [deepset-ai/haystack](https://github.com/deepset-ai/haystack) — ~27.3k★, Open-source AI orchestration framework
- [AI] [microsoft/semantic-kernel](https://github.com/microsoft/semantic-kernel) — ~28.9k★, Integrate LLMs into apps (C#, Python, Java)
- [AI] [microsoft/agent-framework](https://github.com/microsoft/agent-framework) — ~395★ vs 2.7k forks, Microsoft agent framework; star count looks anomalous
- [AI] [microsoft/autogen](https://github.com/microsoft/autogen) — ~62k★, Multi-agent framework; README points to agent-framework (archived; pushed 2026)
- [AI] [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) — ~62k★, Role-playing multi-agent orchestration
- [AI] [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai) — ~21.8k★, Type-safe Python agent framework
- [AI] [agno-agi/agno](https://github.com/agno-agi/agno) — ~43.5k★, Agent platform and runtime
- [AI] [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy) — ~39.6k★, Programming, not prompting, language models
- [AI] [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) — ~189k★, Early autonomous-agent project, now an agent platform
- [AI] [FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT) — ~71.8k★, Multi-agent software-company framework (ex-geekan)
- [AI] [humanlayer/12-factor-agents](https://github.com/humanlayer/12-factor-agents) — ~27.7k★, Principles for building reliable LLM-powered software (stale: pushed 2025)

### Structured output & memory
- [AI] [567-labs/instructor](https://github.com/567-labs/instructor) — ~14.2k★, Structured outputs for LLMs (ex-jxnl)
- [AI] [dottxt-ai/outlines](https://github.com/dottxt-ai/outlines) — ~16.1k★, Structured generation (ex-outlines-dev)
- [AI] [guidance-ai/guidance](https://github.com/guidance-ai/guidance) — ~21.8k★, Language for controlling LLM output
- [AI] [BoundaryML/baml](https://github.com/BoundaryML/baml) — ~9.7k★, Language for typed LLM functions and agents
- [AI] [mem0ai/mem0](https://github.com/mem0ai/mem0) — ~70.6k★, Memory layer for AI agents
- [AI] [letta-ai/letta](https://github.com/letta-ai/letta) — ~25.8k★, Stateful agents with advanced memory

### Coding & browser agents
- [AI] [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) — ~95.8k★, AI-driven development agent (ex-All-Hands-AI)
- [AI] [Aider-AI/aider](https://github.com/Aider-AI/aider) — ~50.5k★, AI pair programming in the terminal
- [AI] [cline/cline](https://github.com/cline/cline) — ~72.2k★, Autonomous coding agent for IDE or CLI
- [AI] [continuedev/continue](https://github.com/continuedev/continue) — ~36.7k★, Open-source coding agent
- [AI] [SWE-agent/SWE-agent](https://github.com/SWE-agent/SWE-agent) — ~21k★, Agent that resolves GitHub issues automatically
- [AI] [SWE-bench/SWE-bench](https://github.com/SWE-bench/SWE-bench) — ~6.3k★, Benchmark: can LMs resolve real GitHub issues (ex-princeton-nlp)
- [AI] [browser-use/browser-use](https://github.com/browser-use/browser-use) — ~124k★, Browser automation infrastructure for AI agents
- [AI] [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) — ~41.2k★, Playwright MCP server
- [AI] [github/spec-kit](https://github.com/github/spec-kit) — ~156k★, Toolkit for spec-driven development
- [AI] [github/awesome-copilot](https://github.com/github/awesome-copilot) — ~42.2k★, Community instructions, agents and skills for Copilot

### Low-code platforms & apps
- [AI] [langgenius/dify](https://github.com/langgenius/dify) — ~163k★, Agentic workflows and RAG pipelines platform
- [AI] [infiniflow/ragflow](https://github.com/infiniflow/ragflow) — ~95.6k★, RAG engine and agent-native database
- [AI] [n8n-io/n8n](https://github.com/n8n-io/n8n) — ~214k★, Workflow automation with native AI capabilities
- [AI] [open-webui/open-webui](https://github.com/open-webui/open-webui) — ~161k★, Self-hosted AI interface for Ollama and OpenAI APIs

---

## AI evals, observability, gateways, safety & interpretability

### Evals & benchmarks
- [AI] [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) — ~28.5k★, Test prompts, agents and RAG; red teaming
- [AI] [vibrantlabsai/ragas](https://github.com/vibrantlabsai/ragas) — ~16.6k★, LLM application and RAG evaluation (ex-explodinggradients)
- [AI] [confident-ai/deepeval](https://github.com/confident-ai/deepeval) — ~20.3k★, LLM evaluation framework
- [AI] [UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai) — ~3.6k★, Inspect: LLM evaluation framework from UK AI Security Institute
- [AI] [UKGovernmentBEIS/inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals) — ~785★, Collection of evals for Inspect
- [AI] [EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) — ~14.7k★, Few-shot LM evaluation framework; standard benchmark runner
- [AI] [stanford-crfm/helm](https://github.com/stanford-crfm/helm) — ~3k★, Holistic Evaluation of Language Models
- [AI] [huggingface/lighteval](https://github.com/huggingface/lighteval) — ~2.6k★, All-in-one LLM evaluation toolkit
- [AI] [ShishirPatil/gorilla](https://github.com/ShishirPatil/gorilla) — ~13.1k★, Training and evaluating LLMs for function calling
- [AI] [sierra-research/tau-bench](https://github.com/sierra-research/tau-bench) — ~1.5k★, Agent benchmark code and data
- [AI] [web-arena-x/webarena](https://github.com/web-arena-x/webarena) — ~1.7k★, Realistic web environment for autonomous agents (stale: pushed 2025)
- [AI] [lm-sys/FastChat](https://github.com/lm-sys/FastChat) — ~39.6k★, Platform for training, serving and evaluating LLMs

### Observability & gateways
- [AI] [langfuse/langfuse](https://github.com/langfuse/langfuse) — ~38.7k★, LLM engineering platform: tracing, evals, prompts
- [AI] [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) — ~12.7k★, AI observability and evaluation
- [AI] [comet-ml/opik](https://github.com/comet-ml/opik) — ~23.6k★, Debug, evaluate and monitor LLM apps and agents
- [AI] [traceloop/openllmetry](https://github.com/traceloop/openllmetry) — ~7.6k★, OpenTelemetry-based observability for GenAI apps
- [AI] [Helicone/helicone](https://github.com/Helicone/helicone) — ~6.3k★, Open-source LLM observability platform
- [AI] [BerriAI/litellm](https://github.com/BerriAI/litellm) — ~65.2k★, AI gateway: call 100+ LLMs in OpenAI format
- [AI] [Portkey-AI/gateway](https://github.com/Portkey-AI/gateway) — ~13.5k★, AI gateway with integrated guardrails

### Safety, red teaming & guardrails
- [AI] [OWASP/www-project-top-10-for-large-language-model-applications](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications) — ~1.5k★, OWASP Top 10 for LLM applications
- [AI] [NVIDIA/garak](https://github.com/NVIDIA/garak) — ~10.5k★, LLM vulnerability scanner (ex-leondz)
- [AI] [microsoft/PyRIT](https://github.com/microsoft/PyRIT) — ~5.4k★, AI red-teaming toolkit from Microsoft
- [AI] [confident-ai/deepteam](https://github.com/confident-ai/deepteam) — ~3.2k★, Red-team framework for LLMs and agents
- [AI] [guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails) — ~7.7k★, Add guardrails to LLM applications
- [AI] [NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) — ~7.7k★, Programmable guardrails for LLM apps (ex-NVIDIA/NeMo-Guardrails)

### Interpretability & alignment research tooling
- [AI] [TransformerLensOrg/TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) — ~4.2k★, Mechanistic interpretability library (ex-neelnanda-io)
- [AI] [ARENA-education/ARENA_materials](https://github.com/ARENA-education/ARENA_materials) — ~1.5k★, Exercises for the ARENA alignment-engineering program

---

## AI inference, serving & training infrastructure

### Inference & serving
- [AI] [vllm-project/vllm](https://github.com/vllm-project/vllm) — ~99k★, High-throughput LLM inference and serving engine
- [AI] [sgl-project/sglang](https://github.com/sgl-project/sglang) — ~39.9k★, High-performance LLM serving framework
- [AI] [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) — ~140k★, LLM inference in C/C++ (ex-ggerganov)
- [AI] [ollama/ollama](https://github.com/ollama/ollama) — ~190k★, Run open models locally
- [AI] [NVIDIA/TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) — ~15.3k★, Optimised LLM inference on NVIDIA GPUs
- [AI] [ai-dynamo/dynamo](https://github.com/ai-dynamo/dynamo) — ~8.7k★, Datacenter-scale distributed inference serving
- [AI] [llm-d/llm-d](https://github.com/llm-d/llm-d) — ~5.5k★, Distributed LLM inference on Kubernetes
- [AI] [LMCache/LMCache](https://github.com/LMCache/LMCache) — ~12.7k★, KV cache layer for LLM serving
- [AI] [mlc-ai/mlc-llm](https://github.com/mlc-ai/mlc-llm) — ~23.5k★, Universal LLM deployment via ML compilation
- [AI] [triton-inference-server/server](https://github.com/triton-inference-server/server) — ~11.2k★, NVIDIA Triton Inference Server
- [AI] [xlite-dev/Awesome-LLM-Inference](https://github.com/xlite-dev/Awesome-LLM-Inference) — ~5.6k★, LLM inference papers with code
- [AI] [ray-project/llm-numbers](https://github.com/ray-project/llm-numbers) — ~4.3k★, Numbers every LLM developer should know (stale: pushed 2024)

### Fine-tuning, RL & post-training
- [AI] [huggingface/transformers](https://github.com/huggingface/transformers) — ~170k★, Model-definition framework for state-of-the-art models
- [AI] [huggingface/trl](https://github.com/huggingface/trl) — ~20k★, Train language models with reinforcement learning
- [AI] [huggingface/peft](https://github.com/huggingface/peft) — ~22k★, Parameter-efficient fine-tuning
- [AI] [unslothai/unsloth](https://github.com/unslothai/unsloth) — ~84.4k★, Fast local LLM training and fine-tuning
- [AI] [axolotl-ai-cloud/axolotl](https://github.com/axolotl-ai-cloud/axolotl) — ~12.8k★, LLM fine-tuning framework (ex-OpenAccess-AI-Collective)
- [AI] [hiyouga/LlamaFactory](https://github.com/hiyouga/LlamaFactory) — ~76.6k★, Unified fine-tuning of 100+ LLMs and VLMs
- [AI] [OpenRLHF/OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) — ~10.2k★, Scalable agentic RL and RLHF framework
- [AI] [verl-project/verl](https://github.com/verl-project/verl) — ~24.6k★, HybridFlow RL post-training framework (ex-volcengine)
- [AI] [meta-pytorch/torchtune](https://github.com/meta-pytorch/torchtune) — ~5.8k★, PyTorch-native post-training library
- [AI] [bitsandbytes-foundation/bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes) — ~8.6k★, k-bit quantization for PyTorch

### Kernels, distributed training & frameworks
- [AI] [Dao-AILab/flash-attention](https://github.com/Dao-AILab/flash-attention) — ~25.4k★, Fast, memory-efficient exact attention
- [AI] [triton-lang/triton](https://github.com/triton-lang/triton) — ~20.8k★, Triton GPU language and compiler
- [AI] [NVIDIA/Megatron-LM](https://github.com/NVIDIA/Megatron-LM) — ~18.8k★, Distributed pre- and post-training framework
- [AI] [deepspeedai/DeepSpeed](https://github.com/deepspeedai/DeepSpeed) — ~43.4k★, Distributed training optimisation library (ex-microsoft)
- [AI] [pytorch/pytorch](https://github.com/pytorch/pytorch) — ~106k★, Tensors and dynamic neural networks with GPU acceleration
- [AI] [pytorch/torchtitan](https://github.com/pytorch/torchtitan) — ~6.1k★, PyTorch-native platform for training generative models
- [AI] [jax-ml/jax](https://github.com/jax-ml/jax) — ~36.8k★, Composable transformations of NumPy programs
- [AI] [tinygrad/tinygrad](https://github.com/tinygrad/tinygrad) — ~34.3k★, Minimal deep-learning framework
- [AI] [ml-explore/mlx](https://github.com/ml-explore/mlx) — ~29.5k★, Array framework for Apple silicon
- [AI] [huggingface/tokenizers](https://github.com/huggingface/tokenizers) — ~11.4k★, Fast state-of-the-art tokenizers

---

## AI retrieval, RAG & vector search

### Vector databases & ANN
- [AI] [facebookresearch/faiss](https://github.com/facebookresearch/faiss) — ~42.1k★, Efficient similarity search and clustering of dense vectors
- [AI] [pgvector/pgvector](https://github.com/pgvector/pgvector) — ~24.1k★, Vector similarity search for Postgres
- [AI] [qdrant/qdrant](https://github.com/qdrant/qdrant) — ~36.1k★, High-performance vector database
- [AI] [milvus-io/milvus](https://github.com/milvus-io/milvus) — ~46.9k★, Cloud-native vector database
- [AI] [weaviate/weaviate](https://github.com/weaviate/weaviate) — ~17k★, Open-source vector database
- [AI] [chroma-core/chroma](https://github.com/chroma-core/chroma) — ~29.9k★, Search infrastructure for AI
- [AI] [lancedb/lancedb](https://github.com/lancedb/lancedb) — ~12.1k★, Embedded retrieval library for multimodal AI
- [AI] [erikbern/ann-benchmarks](https://github.com/erikbern/ann-benchmarks) — ~5.8k★, Benchmarks of approximate nearest-neighbor libraries

### Embeddings & retrieval models
- [AI] [huggingface/sentence-transformers](https://github.com/huggingface/sentence-transformers) — ~19.4k★, State-of-the-art embeddings, retrieval and reranking
- [AI] [FlagOpen/FlagEmbedding](https://github.com/FlagOpen/FlagEmbedding) — ~12.4k★, Retrieval and retrieval-augmented LLMs
- [AI] [stanford-futuredata/ColBERT](https://github.com/stanford-futuredata/ColBERT) — ~4k★, Late-interaction neural search (stale: pushed 2025)

### RAG techniques, document parsing & recipes
- [AI] [NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques) — ~30.8k★, Advanced RAG techniques with notebooks
- [AI] [NirDiamant/GenAI_Agents](https://github.com/NirDiamant/GenAI_Agents) — ~25.3k★, 50+ GenAI agent tutorials and implementations
- [AI] [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) — ~22.1k★, Code-first tutorials for production-grade GenAI agents
- [AI] [patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub) — ~42.4k★, Tutorials on LLMs, RAG and real-world agent apps
- [AI] [microsoft/graphrag](https://github.com/microsoft/graphrag) — ~37.1k★, Modular graph-based RAG system
- [AI] [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) — ~41.2k★, Simple and fast RAG
- [AI] [docling-project/docling](https://github.com/docling-project/docling) — ~72.1k★, Document conversion for gen AI (ex-DS4SD)
- [AI] [Unstructured-IO/unstructured](https://github.com/Unstructured-IO/unstructured) — ~16k★, Convert documents to structured data

---

## AI awesome-lists & paper trackers

### LLM, agents, RAG & prompts
- [AI] [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) — ~27.6k★, Curated LLM papers, frameworks and tools (stale: pushed 2025)
- [AI] [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) — ~148k★, 100+ AI agent, skill and RAG apps
- [AI] [e2b-dev/awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) — ~31.4k★, List of AI autonomous agents
- [AI] [nibzard/awesome-agentic-patterns](https://github.com/nibzard/awesome-agentic-patterns) — ~5.1k★, Catalogue of agentic AI patterns
- [AI] [Andrew-Jang/RAGHub](https://github.com/Andrew-Jang/RAGHub) — ~2k★, Community collection of RAG frameworks and projects
- [AI] [promptslab/Awesome-Prompt-Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering) — ~6.5k★, Hand-curated prompt-engineering resources
- [AI] [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) — ~80.9k★, Prompt-engineering guides, papers and notebooks

### Context engineering
- [AI] [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) — ~18.5k★, Agent skills for context engineering
- [AI] [coleam00/context-engineering-intro](https://github.com/coleam00/context-engineering-intro) — ~13.9k★, Context engineering template and intro
- [AI] [Meirtz/Awesome-Context-Engineering](https://github.com/Meirtz/Awesome-Context-Engineering) — ~3.4k★, Survey and list on context engineering

### MCP & Claude ecosystem
- [AI] [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — ~99.3k★, Largest list of MCP servers
- [AI] [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — ~60.2k★, Resources for Claude Code
- [AI] [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) — ~81.8k★, Claude Skills list (vendor-curated)
- [AI] [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) — ~16.1k★, Claude Skills list
- [AI] [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) — ~27.4k★, 100+ specialised Claude Code subagents

### Paper trackers & practical guides
- [AI] [Mooler0410/LLMsPracticalGuide](https://github.com/Mooler0410/LLMsPracticalGuide) — ~10.2k★, Practical guide resources for LLMs
- [AI] [dair-ai/AI-Papers-of-the-Week](https://github.com/dair-ai/AI-Papers-of-the-Week) — ~13.4k★, Top ML papers each week

---

## Long tail (193 more verified repos)

Names, stars and flags only — all verified 2026-12-17; grouped by the pillar above. These are solid but
second-tier; reach for them after the sections above.

- **Roadmaps & curricula:** [ossu/data-science](https://github.com/ossu/data-science) ~22.5k★ (stale 2025) · [prakhar1989/awesome-courses](https://github.com/prakhar1989/awesome-courses) ~73.7k★ (stale 2023)
- **System design & architecture:** [checkcheckzz/system-design-interview](https://github.com/checkcheckzz/system-design-interview) ~23.9k★ (stale 2023) · [prasadgujar/low-level-design-primer](https://github.com/prasadgujar/low-level-design-primer) ~8k★ (stale 2024) · [weeeBox/mobile-system-design](https://github.com/weeeBox/mobile-system-design) ~5.9k★ · [teivah/algodeck](https://github.com/teivah/algodeck) ~5.8k★ (stale 2025) · [mmcgrana/services-engineering](https://github.com/mmcgrana/services-engineering) ~3.7k★ (stale 2022) · [simonaronsson/awesome-software-architecture](https://github.com/simonaronsson/awesome-software-architecture) ~2.9k★ · [ThreeDotsLabs/wild-workouts-go-ddd-example](https://github.com/ThreeDotsLabs/wild-workouts-go-ddd-example) ~6.5k★ · [ardalis/CleanArchitecture](https://github.com/ardalis/CleanArchitecture) ~18.6k★ · [iluwatar/java-design-patterns](https://github.com/iluwatar/java-design-patterns) ~95k★ · [OWASP/ASVS](https://github.com/OWASP/ASVS) ~3.9k★ · [OWASP/www-project-top-ten](https://github.com/OWASP/www-project-top-ten) ~1.5k★ · [thoughtworks/build-your-own-radar](https://github.com/thoughtworks/build-your-own-radar) ~2.6k★
- **Distributed systems & databases:** [jepsen-io/elle](https://github.com/jepsen-io/elle) ~720★ · [jepsen-io/knossos](https://github.com/jepsen-io/knossos) ~429★ · [Vonng/ddia](https://github.com/Vonng/ddia) ~24.1k★ · [mit-pdos/xv6-riscv](https://github.com/mit-pdos/xv6-riscv) ~11k★ · [etcd-io/raft](https://github.com/etcd-io/raft) ~1.2k★ · [apache/flink](https://github.com/apache/flink) ~26.5k★ · [valkey-io/valkey](https://github.com/valkey-io/valkey) ~28.1k★ · [nats-io/nats-server](https://github.com/nats-io/nats-server) ~21.4k★ · [rabbitmq/rabbitmq-server](https://github.com/rabbitmq/rabbitmq-server) ~14k★ · [supabase/supabase](https://github.com/supabase/supabase) ~116k★
- **Backend & languages:** [mtdvio/every-programmer-should-know](https://github.com/mtdvio/every-programmer-should-know) ~101k★ · [tldr-pages/tldr](https://github.com/tldr-pages/tldr) ~64.4k★ · [ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev) ~146k★ · [public-apis/public-apis](https://github.com/public-apis/public-apis) ~505k★ · [realpython/python-guide](https://github.com/realpython/python-guide) ~30k★ · [gto76/python-cheatsheet](https://github.com/gto76/python-cheatsheet) ~39.1k★ · [trekhleb/learn-python](https://github.com/trekhleb/learn-python) ~18.7k★ · [jackfrued/Python-100-Days](https://github.com/jackfrued/Python-100-Days) ~188k★ · [mjhea0/awesome-fastapi](https://github.com/mjhea0/awesome-fastapi) ~11.8k★ · [ardanlabs/gotraining](https://github.com/ardanlabs/gotraining) ~12.2k★ · [tokio-rs/tokio](https://github.com/tokio-rs/tokio) ~34k★ · [basarat/typescript-book](https://github.com/basarat/typescript-book) ~21.6k★ (stale 2024)
- **Coding interview:** [ByteByteGoHq/ood-interview](https://github.com/ByteByteGoHq/ood-interview) ~308★ · [Chanda-Abdul/Several-Coding-Patterns-for-Solving-Data-Structures-and-Algorithms-Problems-during-Interviews](https://github.com/Chanda-Abdul/Several-Coding-Patterns-for-Solving-Data-Structures-and-Algorithms-Problems-during-Interviews) ~5.8k★ (stale 2024) · [youngyangyang04/leetcode-master](https://github.com/youngyangyang04/leetcode-master) ~62.9k★ · [doocs/leetcode](https://github.com/doocs/leetcode) ~36.8k★ · [azl397985856/leetcode](https://github.com/azl397985856/leetcode) ~55.7k★ · [kamyu104/LeetCode-Solutions](https://github.com/kamyu104/LeetCode-Solutions) ~6.1k★ · [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) ~187k★ · [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide) ~160k★ · [doocs/advanced-java](https://github.com/doocs/advanced-java) ~79.2k★ · [h5bp/Front-end-Developer-Interview-Questions](https://github.com/h5bp/Front-end-Developer-Interview-Questions) ~60.8k★
- **DevOps & SRE:** [dastergon/awesome-chaos-engineering](https://github.com/dastergon/awesome-chaos-engineering) ~6.7k★ (stale 2023) · [bregman-arie/devops-resources](https://github.com/bregman-arie/devops-resources) ~9.8k★ (stale 2024) · [chassing/linux-sysadmin-interview-questions](https://github.com/chassing/linux-sysadmin-interview-questions) ~5.4k★ (stale 2024) · [kubernetes/website](https://github.com/kubernetes/website) ~5.5k★ · [ahmetb/kubectx](https://github.com/ahmetb/kubectx) ~20.2k★ · [ahmetb/kubectl-aliases](https://github.com/ahmetb/kubectl-aliases) ~3.7k★ (stale 2025) · [kubernetes-sigs/kustomize](https://github.com/kubernetes-sigs/kustomize) ~12.2k★ · [argoproj/argo-workflows](https://github.com/argoproj/argo-workflows) ~17.2k★ · [docker/awesome-compose](https://github.com/docker/awesome-compose) ~46.9k★ · [trimstray/nginx-admins-handbook](https://github.com/trimstray/nginx-admins-handbook) ~14.3k★ (stale 2024) · [sdras/awesome-actions](https://github.com/sdras/awesome-actions) ~28.5k★ (stale 2024) · [nektos/act](https://github.com/nektos/act) ~73k★ · [cicdops/awesome-ciandcd](https://github.com/cicdops/awesome-ciandcd) ~2k★ · [weaveworks/awesome-gitops](https://github.com/weaveworks/awesome-gitops) ~1.7k★ (stale 2025) · [rootsongjc/awesome-cloud-native](https://github.com/rootsongjc/awesome-cloud-native) ~2.6k★ · [wmariuss/awesome-devops](https://github.com/wmariuss/awesome-devops) ~4.5k★ · [AcalephStorage/awesome-devops](https://github.com/AcalephStorage/awesome-devops) ~1.1k★ (archived 2023) · [donnemartin/awesome-aws](https://github.com/donnemartin/awesome-aws) ~14.2k★ (stale 2024) · [cncf/tag-app-delivery](https://github.com/cncf/tag-app-delivery) ~826★ (archived 2025) · [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) ~7.9k★ · [open-telemetry/opentelemetry-demo](https://github.com/open-telemetry/opentelemetry-demo) ~3.5k★ · [adriannovegil/awesome-observability](https://github.com/adriannovegil/awesome-observability) ~756★ · [samber/awesome-prometheus-alerts](https://github.com/samber/awesome-prometheus-alerts) ~8.3k★ · [resilience4j/resilience4j](https://github.com/resilience4j/resilience4j) ~10.8k★ · [chaos-mesh/chaos-mesh](https://github.com/chaos-mesh/chaos-mesh) ~8k★ · [litmuschaos/litmus](https://github.com/litmuschaos/litmus) ~5.8k★
- **MLOps & data:** [kelvins/awesome-mlops](https://github.com/kelvins/awesome-mlops) ~5.3k★ · [visenger/awesome-mlops](https://github.com/visenger/awesome-mlops) ~14.3k★ (stale 2024) · [lukasmasuch/best-of-ml-python](https://github.com/lukasmasuch/best-of-ml-python) ~23.9k★ · [josephmisiti/awesome-machine-learning](https://github.com/josephmisiti/awesome-machine-learning) ~75k★ · [ChristosChristofidis/awesome-deep-learning](https://github.com/ChristosChristofidis/awesome-deep-learning) ~29.3k★ (stale 2025) · [terryum/awesome-deep-learning-papers](https://github.com/terryum/awesome-deep-learning-papers) ~26.2k★ (stale 2024) · [GokuMohandas/mlops-course](https://github.com/GokuMohandas/mlops-course) ~3.4k★ (stale 2024) · [DataTalksClub/machine-learning-zoomcamp](https://github.com/DataTalksClub/machine-learning-zoomcamp) ~15.1k★ · [kubeflow/pipelines](https://github.com/kubeflow/pipelines) ~4.3k★ · [flyteorg/flyte](https://github.com/flyteorg/flyte) ~7.8k★ · [zenml-io/zenml](https://github.com/zenml-io/zenml) ~5.7k★ · [kedro-org/kedro](https://github.com/kedro-org/kedro) ~11.1k★
- **AI foundations:** [rasbt/machine-learning-book](https://github.com/rasbt/machine-learning-book) ~5.5k★ · [rasbt/MachineLearning-QandAI-book](https://github.com/rasbt/MachineLearning-QandAI-book) ~979★ · [karpathy/minGPT](https://github.com/karpathy/minGPT) ~25.1k★ (stale 2024) · [karpathy/makemore](https://github.com/karpathy/makemore) ~4.7k★ (stale 2024) · [karpathy/build-nanogpt](https://github.com/karpathy/build-nanogpt) ~5.7k★ (stale 2024) · [karpathy/minbpe](https://github.com/karpathy/minbpe) ~11.1k★ (stale 2024) · [karpathy/llama2.c](https://github.com/karpathy/llama2.c) ~20.6k★ (stale 2024) · [jaymody/picoGPT](https://github.com/jaymody/picoGPT) ~3.5k★ (stale 2023) · [eriklindernoren/ML-From-Scratch](https://github.com/eriklindernoren/ML-From-Scratch) ~33.5k★ (stale 2023) · [huggingface/course](https://github.com/huggingface/course) ~4.5k★ · [huggingface/cookbook](https://github.com/huggingface/cookbook) ~2.8k★ · [huggingface/deep-rl-class](https://github.com/huggingface/deep-rl-class) ~5.1k★ · [huggingface/smollm](https://github.com/huggingface/smollm) ~4k★ · [huggingface/picotron](https://github.com/huggingface/picotron) ~2.4k★ (stale 2025) · [stanford-cs336/spring2025-lectures](https://github.com/stanford-cs336/spring2025-lectures) ~258★ · [microsoft/AI-For-Beginners](https://github.com/microsoft/AI-For-Beginners) ~72k★ · [microsoft/ML-For-Beginners](https://github.com/microsoft/ML-For-Beginners) ~92.9k★ · [microsoft/Data-Science-For-Beginners](https://github.com/microsoft/Data-Science-For-Beginners) ~38.4k★ · [microsoft/edgeai-for-beginners](https://github.com/microsoft/edgeai-for-beginners) ~2k★ · [NielsRogge/Transformers-Tutorials](https://github.com/NielsRogge/Transformers-Tutorials) ~11.8k★ · [ArturoNereu/AI-Study-Group](https://github.com/ArturoNereu/AI-Study-Group) ~1.4k★ · [louisfb01/start-llms](https://github.com/louisfb01/start-llms) ~991★ · [qlabs-eng/slowrun](https://github.com/qlabs-eng/slowrun) ~601★ · [fastai/numerical-linear-algebra](https://github.com/fastai/numerical-linear-algebra) ~11k★ (stale 2024) · [probml/pml-book](https://github.com/probml/pml-book) ~5.7k★ (stale 2025) · [probml/pyprobml](https://github.com/probml/pyprobml) ~7.2k★ · [jakevdp/PythonDataScienceHandbook](https://github.com/jakevdp/PythonDataScienceHandbook) ~50.6k★ (stale 2024) · [jacobhilton/deep_learning_curriculum](https://github.com/jacobhilton/deep_learning_curriculum) ~1.7k★ (stale 2024) · [afshinea/stanford-cs-229-machine-learning](https://github.com/afshinea/stanford-cs-229-machine-learning) ~20.4k★ (stale 2020) · [afshinea/stanford-cs-230-deep-learning](https://github.com/afshinea/stanford-cs-230-deep-learning) ~7.2k★ (stale 2020) · [meta-llama/llama](https://github.com/meta-llama/llama) ~59.7k★ (stale 2025) · [meta-llama/llama3](https://github.com/meta-llama/llama3) ~29.1k★ (archived 2025) · [mistralai/mistral-inference](https://github.com/mistralai/mistral-inference) ~10.8k★ (archived 2026) · [datawhalechina/happy-llm](https://github.com/datawhalechina/happy-llm) ~35.4k★ · [datawhalechina/self-llm](https://github.com/datawhalechina/self-llm) ~33k★ · [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) ~90.1k★ · [liguodongiot/llm-action](https://github.com/liguodongiot/llm-action) ~25.3k★ · [WangRongsheng/awesome-LLM-resources](https://github.com/WangRongsheng/awesome-LLM-resources) ~9.2k★
- **AI vendor:** [anthropics/claude-agent-sdk-demos](https://github.com/anthropics/claude-agent-sdk-demos) ~2.8k★ · [anthropics/hh-rlhf](https://github.com/anthropics/hh-rlhf) ~1.9k★ (archived 2025) · [openai/CLIP](https://github.com/openai/CLIP) ~34.7k★ · [openai/transformer-debugger](https://github.com/openai/transformer-debugger) ~4.1k★ · [openai/openai-realtime-console](https://github.com/openai/openai-realtime-console) ~3.6k★ (stale 2025) · [openai/openai-cs-agents-demo](https://github.com/openai/openai-cs-agents-demo) ~6.6k★ · [openai/openai-apps-sdk-examples](https://github.com/openai/openai-apps-sdk-examples) ~2.4k★ · [openai/openai-guardrails-python](https://github.com/openai/openai-guardrails-python) ~280★ · [openai/gpt-2](https://github.com/openai/gpt-2) ~25k★ (archived 2024) · [openai/chatgpt-retrieval-plugin](https://github.com/openai/chatgpt-retrieval-plugin) ~21.3k★ (archived 2024) · [openai/prm800k](https://github.com/openai/prm800k) ~2.2k★ (archived 2023) · [openai/automated-interpretability](https://github.com/openai/automated-interpretability) ~1.1k★ (archived 2024) · [openai/grade-school-math](https://github.com/openai/grade-school-math) ~1.5k★ (archived 2024) · [openai/SWELancer-Benchmark](https://github.com/openai/SWELancer-Benchmark) ~1.4k★ (archived 2025) · [google/adk-docs](https://github.com/google/adk-docs) ~1.6k★ · [meta-llama/llama-models](https://github.com/meta-llama/llama-models) ~7.7k★ · [mistralai/cookbook](https://github.com/mistralai/cookbook) ~2.4k★
- **AI agents:** [langchain-ai/langchain-academy](https://github.com/langchain-ai/langchain-academy) ~3.1k★ · [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) ~55.6k★ (archived 2026) · [langchain-ai/rag-from-scratch](https://github.com/langchain-ai/rag-from-scratch) ~10.3k★ (archived 2025) · [langchain-ai/open_deep_research](https://github.com/langchain-ai/open_deep_research) ~12.7k★ (archived 2026) · [langchain-ai/langsmith-sdk](https://github.com/langchain-ai/langsmith-sdk) ~1.1k★ (archived 2026)
- **AI evals & safety:** [langchain-ai/openevals](https://github.com/langchain-ai/openevals) ~1.3k★ · [braintrustdata/autoevals](https://github.com/braintrustdata/autoevals) ~1.1k★ · [Arena-OSS/arena-hard-auto](https://github.com/Arena-OSS/arena-hard-auto) ~1.1k★ · [bigcode-project/bigcodebench](https://github.com/bigcode-project/bigcodebench) ~519★ (archived 2026) · [truera/trulens](https://github.com/truera/trulens) ~3.7k★ · [wandb/weave](https://github.com/wandb/weave) ~1.2k★ · [protectai/llm-guard](https://github.com/protectai/llm-guard) ~3.2k★ (archived 2026) · [protectai/rebuff](https://github.com/protectai/rebuff) ~1.5k★ (archived 2024) · [tldrsec/prompt-injection-defenses](https://github.com/tldrsec/prompt-injection-defenses) ~743★ (stale 2025) · [llm-attacks/llm-attacks](https://github.com/llm-attacks/llm-attacks) ~4.9k★ (stale 2024) · [centerforaisafety/HarmBench](https://github.com/centerforaisafety/HarmBench) ~1.2k★ (stale 2024) · [mitre-atlas/atlas-data](https://github.com/mitre-atlas/atlas-data) ~220★ · [meridianlabs-ai/inspect_petri](https://github.com/meridianlabs-ai/inspect_petri) ~1.5k★ · [safety-research/safety-tooling](https://github.com/safety-research/safety-tooling) ~146★
- **AI inference:** [NVIDIA/Model-Optimizer](https://github.com/NVIDIA/Model-Optimizer) ~5.8k★ · [huggingface/text-generation-inference](https://github.com/huggingface/text-generation-inference) ~10.9k★ (archived 2026) · [ray-project/llm-applications](https://github.com/ray-project/llm-applications) ~1.9k★ · [mit-han-lab/llm-awq](https://github.com/mit-han-lab/llm-awq) ~3.7k★ (stale 2025) · [google/sentencepiece](https://github.com/google/sentencepiece) ~12.2k★
- **AI RAG & vector:** [nmslib/hnswlib](https://github.com/nmslib/hnswlib) ~5.4k★ · [castorini/pyserini](https://github.com/castorini/pyserini) ~2.3k★ · [NirDiamant/Prompt_Engineering](https://github.com/NirDiamant/Prompt_Engineering) ~8k★ · [pinecone-io/examples](https://github.com/pinecone-io/examples) ~3k★ · [weaviate/recipes](https://github.com/weaviate/recipes) ~955★ · [cohere-ai/notebooks](https://github.com/cohere-ai/notebooks) ~501★ (archived 2025) · [frutik/Awesome-RAG](https://github.com/frutik/Awesome-RAG) ~382★ (archived 2026)
- **AI awesome-lists:** [slavakurilyak/awesome-ai-agents](https://github.com/slavakurilyak/awesome-ai-agents) ~3.1k★ · [kyrolabs/awesome-agents](https://github.com/kyrolabs/awesome-agents) ~3.1k★ · [Jenqyang/Awesome-AI-Agents](https://github.com/Jenqyang/Awesome-AI-Agents) ~1.3k★ · [jim-schwoebel/awesome_ai_agents](https://github.com/jim-schwoebel/awesome_ai_agents) ~2k★ · [caramaschiHG/awesome-ai-agents-2026](https://github.com/caramaschiHG/awesome-ai-agents-2026) ~2.1k★ · [Danielskry/Awesome-RAG](https://github.com/Danielskry/Awesome-RAG) ~1.4k★ · [currentslab/awesome-vector-search](https://github.com/currentslab/awesome-vector-search) ~1.6k★ · [brexhq/prompt-engineering](https://github.com/brexhq/prompt-engineering) ~9.6k★ (stale 2023) · [ai-boost/awesome-prompts](https://github.com/ai-boost/awesome-prompts) ~9.5k★ · [f/prompts.chat](https://github.com/f/prompts.chat) ~180k★ · [steven2358/awesome-generative-ai](https://github.com/steven2358/awesome-generative-ai) ~12.9k★ · [ai-collection/ai-collection](https://github.com/ai-collection/ai-collection) ~9.3k★ · [jasontang-ai/Context-Engineering](https://github.com/jasontang-ai/Context-Engineering) ~9.3k★ · [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers) ~4.4k★ · [appcypher/awesome-mcp-servers](https://github.com/appcypher/awesome-mcp-servers) ~5.9k★ (archived 2026) · [corca-ai/awesome-llm-security](https://github.com/corca-ai/awesome-llm-security) ~1.7k★ (stale 2025) · [CryptoAILab/Awesome-LM-SSP](https://github.com/CryptoAILab/Awesome-LM-SSP) ~2.1k★ · [hijkzzz/Awesome-LLM-Strawberry](https://github.com/hijkzzz/Awesome-LLM-Strawberry) ~6.9k★ · [atfortes/Awesome-LLM-Reasoning](https://github.com/atfortes/Awesome-LLM-Reasoning) ~3.7k★ · [WooooDyy/LLM-Agent-Paper-List](https://github.com/WooooDyy/LLM-Agent-Paper-List) ~8.3k★ (stale 2025) · [AGI-Edgerunners/LLM-Agents-Papers](https://github.com/AGI-Edgerunners/LLM-Agents-Papers) ~2.4k★ (stale 2025) · [tmgthb/Autonomous-Agents](https://github.com/tmgthb/Autonomous-Agents) ~1.4k★ · [floodsung/Deep-Learning-Papers-Reading-Roadmap](https://github.com/floodsung/Deep-Learning-Papers-Reading-Roadmap) ~39.6k★ (stale 2022)

---

## Caveats, renames & archived

- **Stars ≠ maturity.** Treat star counts on fast-growing 2025–26 agent/skills repos as hype, not a
  quality signal — e.g. anthropics/skills (~209k★), github/spec-kit (~156k★), browser-use (~124k★),
  ComposioHQ/awesome-claude-skills (~82k★).
- **Stale but still canonical** (keep despite the flag): aphyr/distsys-class,
  kelseyhightower/kubernetes-the-hard-way, ByteByteGoHq/system-design-101, karpathy/nanoGPT · nn-zero-to-hero · llm.c,
  humanlayer/12-factor-agents, Hannibal046/Awesome-LLM, deepseek-ai/DeepSeek-V3 · DeepSeek-R1,
  d2l-ai/d2l-en, eugeneyan/applied-ml.
- **Archived (27 total)** — still readable, but not evolving. Notables: google/eng-practices,
  DopplerHQ/awesome-interview-questions, microsoft/autogen (points to microsoft/agent-framework),
  FlowiseAI/Flowise, huggingface/text-generation-inference, anthropics/courses, karpathy/LLM101n
  (never completed — a placeholder, not a course), meta-llama/llama3, mistralai/mistral-inference,
  and several `openai/*` research repos (gpt-2, chatgpt-retrieval-plugin, prm800k, …).
- **Renamed / redirected** (old → canonical; old names still redirect): kamranahmedse → **nilbuild**
  (developer-roadmap), ggerganov → **ggml-org**/llama.cpp, princeton-nlp → **SWE-bench**/SWE-bench,
  All-Hands-AI → **OpenHands**, explodinggradients → **vibrantlabsai**/ragas, jxnl → **567-labs**/instructor,
  leondz → **NVIDIA**/garak, outlines-dev → **dottxt-ai**/outlines, volcengine → **verl-project**/verl,
  anthropic-cookbook → **claude-cookbooks**, hiyouga/LLaMA-Factory → **LlamaFactory**,
  meta-llama/llama-stack → **ogx-ai**/ogx, NVIDIA/NeMo-Guardrails → **NVIDIA-NeMo**/Guardrails.
- **Excluded:** `dipakkr/awesome-ai-engineering` (~22.7k★) — the description was rewritten as "AI
  engineering," but the content is still the 2018 "A-to-Z Resources for Students" list (mostly web3/
  frontend/mobile/placement). The stars are inherited. Skip it.
- **Method limits:** blurbs come from GitHub descriptions + general knowledge (not a content audit);
  licences were not reviewed; roadmap.sh counts are content-file counts, not UI counts.

---

_See also: [📚 Master resource list](README.md) · [📚 AI/LLM resource list](../ai-engineering/resources.md)
· [▶️ YouTube & Teachers](youtube-and-teachers.md) · [🏢 Company eng blogs](company-engineering-blogs.md)
· [🔌 MCP & AI Tooling](../mcp-and-ai-tools/README.md)._
