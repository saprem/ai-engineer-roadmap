# 🧱 Backend — Topic-by-Topic Resource Map

An exhaustive, **link-checked** reading map for the backend pillar, at the same granularity as
[roadmap.sh/backend](https://roadmap.sh/backend) — from how the web works up through performance and
scalability at scale. Pair it with the concepts in [backend/README.md](README.md), the broader
[🗂️ GitHub repos & roadmaps index](../resources/github-repos.md), and the [📅 12-week plan](../plan/12-week-plan.md).

**How to read this**
- Within each **bold sub-label**, the first bullet is the top pick if you only want one.
- **[AI]** marks a resource beyond pure backend that matters to AI engineers — skip it if out of scope.
- _(verify)_ marks a canonical URL that automated checks couldn't confirm (bot-wall or TLS); the reasons
  are in [the notes at the bottom](#discarded-dead-and-unverified-links). Living docs drift — see
  [currency flags](#currency-flags-as-of-2026-12-17).

> **Verified 2026-12-17.** Every link here was fetched (HTTP 200 after redirects, page title checked),
> and every video confirmed via YouTube oEmbed. The handful of exceptions carry a _(verify)_ flag.

**Jump to:** 1 [Web/HTTP/DNS](#1-how-the-web-works-internet-http-https-dns) · 2 [OS & CS basics](#2-os-and-general-cs-basics) · 3 [Languages](#3-pick-a-language) · 4 [Git](#4-git--version-control) · 5 [Relational DBs](#5-relational-databases) · 6 [NoSQL](#6-nosql-families-when-to-use-which) · 7 [ORMs](#7-data-access-orms-and-query-building) · 8 [APIs](#8-api-paradigms-rest-grpc-graphql-and-api-design-guides) · 9 [AuthN/AuthZ](#9-authn--authz-oauth-20-oidc-jwt-session-vs-token) · 10 [Caching](#10-caching) · 11 [Web security](#11-web-security-owasp-httpstls-cors-csp-rate-limiting) · 12 [Testing](#12-testing-unit--integration--e2e-test-pyramid-contract-testing) · 13 [CI/CD](#13-cicd-github-actions-gitopsargo-cd-deployment-strategies) · 14 [Messaging](#14-message-brokers-and-streaming-kafka-rabbitmq-nats) · 15 [Search](#15-search-elasticsearchopensearch-inverted-index) · 16 [Observability](#16-observability-opentelemetry-prometheus-grafana-three-pillars) · 17 [Containers](#17-containers-and-orchestration-brief-see-the-kubernetes-section-for-depth) · 18 [Gateways & mesh](#18-api-gateways-and-service-mesh-envoy-istio) · 19 [Architecture](#19-architecture-and-scalability-patterns) · 20 [Performance & scale](#20-performance-and-scalability-fundamentals-load-balancing-scaling-statelessness)

---

### 1. How the web works (Internet, HTTP, HTTPS, DNS)

**The Internet and the web**
- [How the web works (MDN Learn)](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works) — Beginner walkthrough of browser, server, DNS, and packets.
- [How does the Internet work? (Cloudflare)](https://www.cloudflare.com/learning/network-layer/how-does-the-internet-work/) _(verify)_ — ISPs, routing, and IP at a conceptual level.

**HTTP**
- [Overview of HTTP (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview) — Canonical primer: client-server model, requests, responses, layered design.
- [HTTP messages (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages) — Exact anatomy of requests and responses, headers, and bodies.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) — Authoritative spec for methods, status codes, headers; use as reference.

**DNS**
- [What is DNS? (Cloudflare Learning Center)](https://www.cloudflare.com/learning/dns/what-is-dns/) _(verify)_ — Standard explainer of resolvers, root, TLD, and authoritative servers.
- [How DNS Works (DNSimple comic)](https://dnsimple.com/comics/how-dns-works/) — Friendly visual walk-through of recursive resolution.
- [Mess With DNS (Julia Evans)](https://messwithdns.net/) — Hands-on sandbox for experimenting with real DNS records.

**HTTPS and TLS**
- [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org/) — Every handshake byte explained; best deep dive available.
- [Transport Layer Security (MDN)](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Transport_Layer_Security) — What TLS guarantees and how to deploy it on websites.
- [How It Works (Let's Encrypt)](https://letsencrypt.org/how-it-works/) — How certificate issuance and ACME domain validation work.

**HTTP/2**
- [HTTP/2 (High Performance Browser Networking)](https://hpbn.co/http2/) — Multiplexing, header compression, flow control, with tuning advice.
- [HTTP/2 vs. HTTP/1.1 (Cloudflare)](https://www.cloudflare.com/learning/performance/http2-vs-http1.1/) _(verify)_ — Short comparison focused on multiplexing and head-of-line blocking.

**HTTP/3 and QUIC**
- [HTTP/3 explained (Daniel Stenberg)](https://http3-explained.haxx.se/) — Free book on QUIC and HTTP/3 by curl's author.
- [What is HTTP/3? (Cloudflare)](https://www.cloudflare.com/learning/performance/what-is-http3/) _(verify)_ — Why QUIC over UDP avoids TCP head-of-line blocking.

**Video**
- [Hyper Text Transfer Protocol Crash Course - HTTP 1.0, 1.1, HTTP/2, HTTP/3](https://www.youtube.com/watch?v=0OrmKCB0UrQ) (Hussein Nasser, 2019, 45 min) — Protocol evolution plus HTTPS basics, in one sitting.

---

### 2. OS and general CS basics

**Operating systems**
- [Operating Systems: Three Easy Pieces (OSTEP)](https://pages.cs.wisc.edu/~remzi/OSTEP/) — Free, readable textbook on virtualization, concurrency, and persistence.
- [MIT 6.1810 Operating System Engineering, Fall 2026](https://pdos.csail.mit.edu/6.S081/2026/) — Formerly 6.S081; xv6 kernel course with public materials.
- [Computer Systems: A Programmer's Perspective (CS:APP)](https://csapp.cs.cmu.edu/) — Programmer's view of memory, linking, processes, networking; book is paid.

**Concurrency and I/O models**
- [Concurrency is not parallelism (Rob Pike)](https://go.dev/blog/waza-talk) — Clearest framing of the distinction, with Go examples.
- [The C10K problem (Dan Kegel)](https://www.kegel.com/c10k.html) — Why event loops, epoll, and non-blocking I/O exist.

**Networking and sockets**
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) — Classic free sockets tutorial covering TCP, UDP, and polling.
- [Networking 101: Building Blocks of TCP (High Performance Browser Networking)](https://hpbn.co/building-blocks-of-tcp/) — Handshakes, slow start, congestion control, and why latency dominates.

**Performance intuition**
- [Latency Numbers Every Programmer Should Know](https://gist.github.com/jboner/2841832) — Orders of magnitude for cache, memory, disk, and network.
- [What Every Programmer Should Know About Memory (Ulrich Drepper, PDF)](https://www.akkadia.org/drepper/cpumemory.pdf) — CPU caches, NUMA, memory behavior; long but definitive.
- [Linux Performance (Brendan Gregg)](https://www.brendangregg.com/linuxperf.html) — Curated hub of Linux observability tools, diagrams, and methods.

**Tooling and the rest of CS**
- [The Missing Semester of Your CS Education (MIT)](https://missing.csail.mit.edu/) — Shell, editors, debugging, profiling: skills courses usually skip.
- [Teach Yourself Computer Science](https://teachyourselfcs.com/) — Opinionated, curated book and course list per CS core area.

**Video**
- [Operating Systems: Crash Course Computer Science #18](https://www.youtube.com/watch?v=26QPDBe-NB8) (CrashCourse) — Gentle OS intro. The full [Computer Science playlist](https://www.youtube.com/playlist?list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo) runs from hardware to software.
- Deeper alternate: [CS162 Lecture 1: What is an Operating System?](https://www.youtube.com/watch?v=pPzVV2kkGHc) (Berkeley, John Kubiatowicz) — University-level; use if Crash Course is too basic.

---

### 3. Pick a language

Python and TypeScript dominate AI-engineering codebases, so the extras lean that way.

**Go**
- [A Tour of Go](https://go.dev/tour/) — Official interactive intro; finishable in an afternoon.
- [Go by Example](https://gobyexample.com/) — Annotated runnable snippets; best second step.
- [Effective Go](https://go.dev/doc/effective_go) — Idiom guide; written early, so check against modern Go.

**Python**
- [The Python Tutorial (3.15)](https://docs.python.org/3/tutorial/) — Official, concise tour of the language.
- [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) — Free practical book for absolute beginners.
- [asyncio: Asynchronous I/O](https://docs.python.org/3/library/asyncio.html) — Official docs for the async model modern Python services use.
- **[AI]** [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) — De facto Python API framework; ties into the API section.

**Node.js / TypeScript**
- [Introduction to Node.js](https://nodejs.org/learn/getting-started/introduction-to-nodejs) — Official intro to the runtime, modules, and async model.
- [The Node.js Event Loop](https://nodejs.org/learn/asynchronous-work/event-loop-timers-and-nexttick) — Phases, timers, nextTick; the classic Node interview topic.
- **[AI]** [The TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) — Official guide to typed JavaScript.

**Java**
- [Dev.java Learn](https://dev.java/learn/) — Oracle's current official tutorial hub for modern Java.
- [The Java Tutorials](https://docs.oracle.com/javase/tutorial/) — Classic Oracle tutorial trails; thorough on fundamentals.

**Rust**
- [The Rust Programming Language ("the book")](https://doc.rust-lang.org/book/) — Official free book; best explanation of ownership.
- [Rustlings](https://github.com/rust-lang/rustlings) — Small exercises that teach by fixing compiler errors.
- [Rust By Example](https://doc.rust-lang.org/rust-by-example/) — Runnable examples; companion to the book.

**Video**
- [CS50's Introduction to Programming with Python (playlist)](https://www.youtube.com/playlist?list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V) (CS50, official) — Best free first-language course; course site is [cs50.harvard.edu/python](https://cs50.harvard.edu/python/).
- Single-video alternative: [Harvard CS50's Introduction to Programming with Python, Full Course](https://www.youtube.com/watch?v=nLRL_NcnK-4) (freeCodeCamp, about 16 hours).
- No comparable verified video picked for Go, Node, Java, or Rust.

---

### 4. Git / version control

**Book and reference**
- [Pro Git, 2nd ed. (Chacon and Straub)](https://git-scm.com/book/en/v2) — Definitive free book; read ch. 1-3, then ch. 10 (internals).
- [Git reference documentation](https://git-scm.com/docs) — Official man pages for flags and exact behavior.

**Interactive and tutorials**
- [Learn Git Branching](https://learngitbranching.js.org/) — Visual puzzles for branching, rebasing, and cherry-pick.
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials) — Clear task-oriented guides with diagrams, e.g. merge vs. rebase.
- [Oh Shit, Git!?!](https://ohshitgit.com/) — Plain-English recovery recipes for common mistakes.

**Mental model**
- [Git from the inside out (Mary Rose Cook)](https://codewords.recurse.com/issues/two/git-from-the-inside-out) — Builds the object model by walking through a repo.
- [Do we think of git commits as diffs, snapshots, and/or histories? (Julia Evans)](https://jvns.ca/blog/2024/01/05/do-we-think-of-git-commits-as-diffs--snapshots--or-histories/) — Clears up the confusion behind many Git errors.

**Workflow**
- [Patterns for Managing Source Code Branches (Martin Fowler)](https://martinfowler.com/articles/branching-patterns.html) — Taxonomy of branching strategies and their tradeoffs.
- [Trunk Based Development](https://trunkbaseddevelopment.com/) — The branching model high-performing CI/CD teams use.
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) — Commit convention enabling changelogs and automated releases.

**Video**
- [Lecture 6: Version Control (git) (2020)](https://www.youtube.com/watch?v=2sjqTHE0zok) (Missing Semester) — Teaches Git as a data model first. Written notes: [missing.csail.mit.edu/2020/version-control/](https://missing.csail.mit.edu/2020/version-control/).

---

### 5. Relational databases

**PostgreSQL**
- [PostgreSQL docs: Tutorial](https://www.postgresql.org/docs/current/tutorial.html) — Official SQL and Postgres basics (current docs are v19).
- [Don't Do This (PostgreSQL wiki)](https://wiki.postgresql.org/wiki/Don%27t_Do_This) — Community list of Postgres anti-patterns, each with a fix.
- [The Internals of PostgreSQL (Hironobu Suzuki)](https://www.interdb.jp/pg/) — Free book on processes, storage, MVCC, WAL, query processing.

**MySQL** (manual is now 9.7; 8.4 is also LTS)
- [MySQL Reference Manual: Tutorial](https://dev.mysql.com/doc/refman/en/tutorial.html) — Official hands-on intro to the mysql client and SQL.
- [InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/en/innodb-transaction-isolation-levels.html) — InnoDB defaults to REPEATABLE READ; explains locking reads.
- [How MySQL Uses Indexes](https://dev.mysql.com/doc/refman/en/mysql-indexes.html) — B-tree usage for lookups, joins, sorting; leftmost-prefix rule.

**SQL fundamentals**
- [SQLBolt](https://sqlbolt.com/) — Short interactive lessons; fastest way to learn SQL syntax.
- [Modern SQL (Markus Winand)](https://modern-sql.com/) — What SQL can do since SQL-92: CTEs, window functions, JSON.
- [PostgreSQL Exercises](https://pgexercises.com/) — Practice problems against a browser-based Postgres.

**Indexing and query plans**
- [Use The Index, Luke (Markus Winand)](https://use-the-index-luke.com/) — Best free guide to B-tree indexing; applies across SQL databases.
- [PostgreSQL docs: Indexes](https://www.postgresql.org/docs/current/indexes.html) — B-tree, GIN, GiST, BRIN: when each applies.
- [PostgreSQL docs: Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) — Reading plans, costs, and estimated vs. actual rows.
- [explain.dalibo.com](https://explain.dalibo.com/) — Paste a plan; visualizes the slow nodes.

**Transactions, ACID, and isolation levels**
- [PostgreSQL docs: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) — Precise read phenomena and per-level behavior with examples.
- [Hermitage (Martin Kleppmann)](https://github.com/ept/hermitage) — Tests showing how real databases differ at each isolation level.
- [Jepsen: Consistency Models](https://jepsen.io/consistency) — Interactive hierarchy of isolation and consistency models.

**Schema design**
- [A Simple Guide to Five Normal Forms (William Kent)](https://www.bkent.net/Doc/simple5.htm) — Short classic on normalization, easy to remember.

**Going deeper**
- [Designing Data-Intensive Applications (Martin Kleppmann)](https://dataintensive.net/) — Storage engines, replication, partitioning, transactions; the book to read.
- [CMU 15-445/645 Intro to Database Systems (Fall 2026)](https://15445.courses.cs.cmu.edu/fall2026/) — Free lectures on storage, indexes, execution, concurrency control.
- Scaling Postgres in production (replicas, pooling, overload): see the OpenAI case study in section 20.

**Video**
- [Transactions: myths, surprises and opportunities (Martin Kleppmann)](https://www.youtube.com/watch?v=5ZjhNTM8XU8) (Strange Loop 2015, 41 min) — Why "ACID" is vague and what isolation guarantees. 2015, but the content is timeless.

---

### 6. NoSQL families (when to use which)

**Overview and when to use which**
- [What is a NoSQL Database? (AWS)](https://aws.amazon.com/nosql/) — Neutral overview of key-value, document, wide-column, graph families.
- [Aggregate Oriented Database (Martin Fowler)](https://martinfowler.com/bliki/AggregateOrientedDatabase.html) — The core idea unifying key-value, document, and column stores.
- [Understanding Database Types (ByteByteGo)](https://blog.bytebytego.com/p/understanding-database-types) — Illustrated comparison to help choose a database family.

**Document (MongoDB)**
- [Data Modeling in MongoDB (manual)](https://www.mongodb.com/docs/manual/data-modeling/) — Embed vs. reference, schema patterns, flexible schemas.

**Key-value (DynamoDB, Redis)**
- [NoSQL design for DynamoDB (AWS docs)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html) — Access-pattern-first modeling versus relational normalization.
- [DynamoDB, explained](https://www.dynamodbguide.com/) — Hands-on primer: keys, indexes, queries, single-table design.
- [Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007, PDF)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) — Origin of consistent hashing, quorums, eventual consistency.
- [Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service (USENIX ATC 2022, PDF)](https://www.usenix.org/system/files/atc22-elhemali.pdf) — Optional: how DynamoDB evolved beyond the Dynamo paper.
- [Redis data types](https://redis.io/docs/latest/develop/data-types/) — Strings, hashes, sets, sorted sets, streams; model data around them.

**Wide-column (Cassandra, Bigtable)**
- [Cassandra architecture overview](https://cassandra.apache.org/doc/latest/cassandra/architecture/overview.html) — Ring, replication, tunable consistency, and the write path.
- [Bigtable: A Distributed Storage System for Structured Data (Google Research)](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/) — Original wide-column paper behind HBase and Cassandra's model.

**Graph**
- [What is a graph database? (Neo4j docs)](https://neo4j.com/docs/getting-started/graph-database/) — Property-graph model; when relationships are the query.

**Consistency tradeoffs**
- [Please stop calling databases CP or AP (Martin Kleppmann)](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html) — Why CAP labels mislead; use precise consistency models.
- See also the Jepsen consistency map in section 5. Vector databases belong to the RAG/vector sections.

**Video**
- [Introduction to NoSQL (Martin Fowler, GOTO 2012)](https://www.youtube.com/watch?v=qI_g07C_Q5I) — Why NoSQL emerged and polyglot persistence. Flag: 2012; concepts hold, products have changed.

---

### 7. Data access: ORMs and query building

**ORM tradeoffs**
- [OrmHate (Martin Fowler)](https://martinfowler.com/bliki/OrmHate.html) — Balanced defense: ORMs help the common case; keep SQL available.
- [Object-Relational Mapping is the Vietnam of Computer Science (Jeff Atwood)](https://blog.codinghorror.com/object-relational-mapping-is-the-vietnam-of-computer-science/) — The impedance-mismatch critique; read opposite Fowler.

**ORM architecture patterns**
- [Data Mapper (PoEAA)](https://martinfowler.com/eaaCatalog/dataMapper.html) — Architecture behind SQLAlchemy and Hibernate; keeps domain objects database-agnostic.
- [Active Record (PoEAA)](https://martinfowler.com/eaaCatalog/activeRecord.html) — Architecture behind Rails and Django; simple, but couples objects to tables.
- [Unit of Work (PoEAA)](https://martinfowler.com/eaaCatalog/unitOfWork.html) — How ORM sessions track changes and batch writes.

**Pick an ORM**
- [SQLAlchemy 2.0 Unified Tutorial](https://docs.sqlalchemy.org/en/20/tutorial/index.html) — Python's reference ORM plus Core, with sessions and relationships.
- [Django: Making queries](https://docs.djangoproject.com/en/stable/topics/db/queries/) — Django ORM QuerySet API, lookups, and relations (Active Record style).
- [Drizzle ORM overview](https://orm.drizzle.team/docs/overview) — SQL-like, type-safe TypeScript ORM with minimal abstraction.

**Query builders and SQL-first**
- [sqlc](https://sqlc.dev/) — Write SQL, generate type-safe code for Go and others.
- [Kysely](https://kysely.dev/) — Type-safe SQL query builder for TypeScript.
- [jOOQ](https://www.jooq.org/) — Typesafe SQL DSL for Java; SQL-first alternative to Hibernate.

**N+1 and loading strategies**
- [What is the N+1 Query Problem and How to Solve it? (PlanetScale)](https://planetscale.com/blog/what-is-n-1-query-problem-and-how-to-solve-it) — Framework-agnostic explanation with fixes.
- [N+1 query problem with JPA and Hibernate (Vlad Mihalcea)](https://vladmihalcea.com/n-plus-1-query-problem/) — Java-specific detection and fixes: join fetch, batching.

**Schema migrations**
- [Evolutionary Database Design (Sadalage and Fowler)](https://martinfowler.com/articles/evodb.html) — Migration-based, continuously integrated database change practices.
- [Alembic tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html) — Versioned migrations and autogenerate for SQLAlchemy.
- [strong_migrations](https://github.com/ankane/strong_migrations) — Catalog of unsafe Postgres/MySQL migrations with safe alternatives.
- [Redgate Flyway documentation](https://documentation.red-gate.com/fd) — Plain-SQL migration tool popular on the JVM.

**Video**
- [Raw SQL, SQL Query Builder, or ORM?](https://www.youtube.com/watch?v=x1fCJ7sUXCM) (ArjanCodes, 2023, 16 min) — Practical tradeoffs of the three approaches; Python-flavored.

---

### 8. API paradigms (REST, gRPC, GraphQL) and API design guides

**REST fundamentals**
- [Fielding dissertation, Chapter 5: Representational State Transfer](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) — Primary source: REST's constraints, defined by its author.
- [Richardson Maturity Model (Martin Fowler)](https://martinfowler.com/articles/richardsonMaturityModel.html) — Quick levels from RPC-style to hypermedia.
- [HTTP response status codes (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) — Reference for choosing correct codes; companion to RFC 9110.

**Design guides: Google**
- [Google API Design Guide](https://docs.cloud.google.com/apis/design) — Resource-oriented design, standard methods, errors, naming.
- [Google API Improvement Proposals (AIP)](https://google.aip.dev/) — Numbered, living rules: pagination, filtering, long-running operations.

**Design guides: Microsoft**
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines/blob/vNext/Guidelines.md) — Detailed conventions: versioning, errors, long-running operations, paging.
- [Web API design best practices (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design) — Shorter, pragmatic REST checklist.

**Design guides: Zalando**
- [Zalando RESTful API and Event Guidelines](https://opensource.zalando.com/restful-api-guidelines/) — Opinionated rule-by-rule guide with MUST/SHOULD levels; covers events.

**Exemplar public APIs: Stripe and Twilio**
- [Stripe API Reference](https://docs.stripe.com/api) — The reference style others copy; study expansion, pagination, idempotency.
- [APIs as infrastructure: future-proofing Stripe with versioning](https://stripe.com/blog/api-versioning) — How Stripe ships breaking changes without breaking users.
- [Twilio API overview](https://www.twilio.com/docs/usage/api) — Conventions shared across Twilio's REST APIs, from auth to SDKs.

**Errors and resource conventions**
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) — Standard JSON error format; supersedes RFC 7807.
- [JSON:API](https://jsonapi.org/) — Convention for resources, relationships, sparse fields, pagination.

**Spec-first (OpenAPI)**
- [OpenAPI Specification v3.2.1](https://spec.openapis.org/oas/latest.html) — The standard machine-readable REST API description format.
- [Learn OpenAPI: Getting Started](https://learn.openapis.org/) — Official tutorials from the OpenAPI Initiative.

**GraphQL**
- [Introduction to GraphQL (graphql.org/learn)](https://graphql.org/learn/) — Official intro: schema, queries, mutations, resolvers.
- [GraphQL Best Practices](https://graphql.org/learn/best-practices/) — Versioning, nullability, pagination, and batching guidance.
- [GraphQL Specification](https://spec.graphql.org/) — Reference for execution and validation; read selectively.

**gRPC and Protocol Buffers**
- [Introduction to gRPC](https://grpc.io/docs/what-is-grpc/introduction/) — HTTP/2, protobuf, and service definitions in five minutes.
- [Core concepts, architecture and lifecycle (gRPC)](https://grpc.io/docs/what-is-grpc/core-concepts/) — Unary vs. streaming RPCs, deadlines, cancellation, metadata.
- [Proto Best Practices (Dos and Don'ts)](https://protobuf.dev/best-practices/dos-donts/) — Field numbering and schema-evolution rules that avoid breaking changes.
- [Buf Docs](https://buf.build/docs/) — Linting, breaking-change detection, and registry for protobuf.

**Real-time APIs**
- [WebSocket API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) — Full-duplex browser connections for bidirectional messaging.
- [Using server-sent events (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) — One-way streaming over plain HTTP; how LLM APIs stream tokens.

**Video**
- [How To Design A Good API and Why it Matters](https://www.youtube.com/watch?v=aAb7hSCtvGw) (Joshua Bloch, Google TechTalks, 2007) — Timeless design principles. Flag: 2007 and Java-flavored.

---

### 9. AuthN / AuthZ (OAuth 2.0, OIDC, JWT, session vs token)

**Sessions vs. tokens, authentication basics.** No live dedicated "session vs token" explainer survived verification (see the dead-links note). Read the OWASP session sheet for the cookie side and the JWT items below for the token side.
- [Session Management Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — Server-side sessions: cookie attributes, rotation, expiry, logout.
- [Authentication Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — Practical checklist: credentials, MFA, error messages, recovery flows.
- [HTTP authentication (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Authentication) — Basic, Bearer, and WWW-Authenticate mechanics at the protocol level.

**OAuth 2.0 and 2.1**
- [OAuth 2.0 Simplified (oauth.com)](https://www.oauth.com/) — Most readable walkthrough of every grant type and when to use it.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html) — Current guidance: PKCE, no implicit flow, exact redirect matching.
- [RFC 10017: OAuth 2.0 for Browser-Based Applications](https://www.rfc-editor.org/rfc/rfc10017.html) — August 2026 BCP for SPAs; new, so many tutorials predate it.
- [OAuth 2.1 (oauth.net)](https://oauth.net/2.1/) — Consolidation of 2.0 plus BCPs; still an IETF draft (-18, Dec 2026).
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749.html) — The core spec; reference only.

**PKCE**
- [PKCE (oauth.net)](https://oauth.net/2/pkce/) — Code-challenge mechanism protecting authorization-code flows from interception.

**OpenID Connect**
- [How OpenID Connect Works (OpenID Foundation)](https://openid.net/developers/how-connect-works/) — Official short explainer: ID tokens, claims, flows.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — Normative spec; read ID Token and Authorization Code Flow.
- [OpenID Connect Protocol (Auth0 Docs)](https://auth0.com/docs/authenticate/protocols/openid-connect-protocol) — Vendor docs, but a clear walkthrough of flows and scopes.

**JWT**
- [JSON Web Token Introduction (jwt.io)](https://www.jwt.io/introduction) — Structure (header.payload.signature) and typical uses.
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725.html) — Pitfalls: algorithm confusion, weak keys, claim validation.
- [JSON Web Token Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html) — Implementation attacks and mitigations: storage, revocation, algorithm pinning.

**Authorization models (RBAC, ABAC, ReBAC)**
- [Authorization Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — Deny by default, least privilege, enforce on every request.
- [Zanzibar: Google's Consistent, Global Authorization System](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/) — Paper behind relationship-based access control systems.
- [Authorization Concepts (OpenFGA)](https://openfga.dev/docs/authorization-concepts) — Practical intro to Zanzibar-style modeling.
- [Open Policy Agent docs](https://www.openpolicyagent.org/docs) — Policy-as-code (Rego) for attribute-based decisions across services.

**Passwords and passkeys**
- [Password Storage Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — Argon2id, scrypt, bcrypt parameters and salting guidance.
- [passkeys.dev](https://passkeys.dev/) — Developer hub for implementing passkeys.
- [Guide to Web Authentication (webauthn.guide)](https://webauthn.guide/) — Visual explanation of registration and authentication ceremonies.

**AI**
- **[AI]** [MCP Specification: Authorization (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) — OAuth-based authorization for MCP servers; pinned to the current spec version.

**Video**
- [OAuth 2.0 and OpenID Connect (in plain English)](https://www.youtube.com/watch?v=996OiexHze0) (Nate Barbettini, OktaDev, 2018) — Best-known plain-English talk. Flag: 2018, and its implicit-flow coverage is outdated. Cross-check with RFC 9700 and OAuth 2.1.

---

### 10. Caching

**Redis and in-memory stores**
- [Redis documentation](https://redis.io/docs/latest/) — Official hub: data types, persistence, eviction, clustering.
- [Key eviction (Redis docs)](https://redis.io/docs/latest/develop/reference/eviction/) — maxmemory policies (LRU, LFU, TTL-based) and how eviction works.
- [Redis persistence (Redis docs)](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) — RDB snapshots vs. AOF: cache-only or durable store.
- [Valkey](https://valkey.io/) — Linux Foundation open-source Redis fork; drop-in alternative.
- [Memcached](https://memcached.org/) — Simple distributed memory cache; contrast with Redis features.

**Caching patterns (cache-aside, write-through, TTL)**
- [Cache-Aside Pattern (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) — Canonical pattern: load on miss, invalidate on write, caveats.
- [Caching strategies (Amazon ElastiCache)](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html) — Lazy loading vs. write-through, plus TTL, with pseudocode.
- [Caching challenges and strategies (AWS Builders' Library)](https://builder.aws.com/content/3K9TeXp6strMiJ4vhakpRD7BQWO/caching-challenges-and-strategies) — Amazon's lessons: latency wins, plus the failure modes that follow.

**Cache stampede and large-scale caching**
- [Cache stampede (Wikipedia)](https://en.wikipedia.org/wiki/Cache_stampede) — Mitigations: locking, external recomputation, probabilistic early expiration.
- [Optimal Probabilistic Cache Stampede Prevention (Vattani et al., VLDB 2015, PDF)](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf) — The XFetch early-recompute algorithm.
- [Scaling Memcache at Facebook (NSDI 2013, PDF)](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) — Leases against stale sets and thundering herds at scale.

**HTTP caching and CDNs**
- [HTTP caching (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) — Cache-Control, ETag validation, shared vs. private caches, freshness.
- [Caching best practices and max-age gotchas (Jake Archibald)](https://jakearchibald.com/2016/caching-best-practices/) — Hashed URLs plus immutable; the pattern most sites should use.
- [Content delivery networks (web.dev)](https://web.dev/articles/content-delivery-networks) — Edge caching, TTFB, and cache hit ratio explained.
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html) — Normative spec; reference only.

**AI**
- **[AI]** [Prompt caching (Claude Platform docs)](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) — LLM prefix caching: breakpoints, TTLs, and cost/latency tradeoffs.

**Video**
- [Caching in System Design Interviews w/ Meta Staff Engineer](https://www.youtube.com/watch?v=1NngTUYPdpI) (Hello Interview, Nov 2025, 30 min) — Where to cache, architectures, eviction, common failure modes. Flag: Hello Interview is a commercial interview-prep site; quality is high.

---

### 11. Web security (OWASP, HTTPS/TLS, CORS, CSP, rate limiting)

**Threat catalogs and standards**
- [OWASP Top 10:2025](https://top10.owasp.org/2025/) — Current edition of the standard awareness list.
- [OWASP ASVS](https://asvs.owasp.org/) — Testable security requirements; 5.0 is current.
- [OWASP API Security Top 10 (2023)](https://api-security.owasp.org/editions/2023/en/0x00-header/) — API-specific risks: broken object-level authorization, resource consumption.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — Concise, actionable guides; the practical companion to the Top 10.

**Injection, XSS, CSRF**
- [SQL Injection Prevention (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — Parameterized queries first; escaping only as a last resort.
- [Cross Site Scripting Prevention (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — Context-aware output-encoding rules.
- [Cross-Site Request Forgery Prevention (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — Tokens, SameSite cookies, and Origin checks.

**Hands-on practice**
- [Web Security Academy (PortSwigger)](https://portswigger.net/web-security) — Free labs covering every major web vulnerability class.

**CORS, CSP, and security headers**
- [Cross-Origin Resource Sharing (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) — Same-origin policy, preflights, and credentialed requests explained.
- [Content Security Policy (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — Directives and deployment strategy: nonces, report-only mode.
- [HTTP Headers Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) — Which security headers to set, with recommended values.
- [HTTP Observatory (MDN)](https://developer.mozilla.org/en-US/observatory) — Scan a site's headers and get a graded report.
- [CSP Evaluator (Google)](https://csp-evaluator.withgoogle.com/) — Paste a policy; flags bypassable directives.

**TLS configuration**
- [Transport Layer Security Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html) — Protocol versions, cipher suites, HSTS, certificate practices.
- [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/) — Copy-paste server configs for modern and intermediate profiles.
- Handshake internals: see the Illustrated TLS 1.3 Connection in section 1.

**Rate limiting**
- [Scaling your API with rate limiters (Stripe)](https://stripe.com/blog/rate-limiters) — Request limiters, concurrency limiters, and two load shedders.
- [An alternative approach to rate limiting (Figma)](https://www.figma.com/blog/an-alternative-approach-to-rate-limiting/) — Why Figma chose sliding-window counters in Redis.

**Secrets and API hardening**
- [Secrets Management Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — Storage, rotation, and least privilege for keys and credentials.
- [REST Security Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) — API-specific controls: auth, input validation, HTTP method hygiene.

**Threat modeling**
- [Threat Modeling Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) — Practical process: model, find threats, mitigate, validate.
- [Threat Modeling resources (Adam Shostack)](https://shostack.org/resources/threat-modeling) — Beginner's guide from the field's best-known author.

**AI**
- **[AI]** [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/) — Prompt injection, excessive agency, and the other LLM risks.
- **[AI]** [LLM01:2025 Prompt Injection (OWASP)](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) — The risk to understand first, with mitigations.

**Video**
- [CS 253 Web Security (playlist)](https://www.youtube.com/playlist?list=PL1y1iaEtjSYiiSGVlL1cHsXN_kvJOOhu-) (Stanford, Feross) — Full course on same-origin policy, XSS, CSRF, TLS, CSP. Publish year unconfirmed; the core topics are stable.
- Short alternate: [OWASP Top 10 2025: Your complete guide to securing your applications](https://www.youtube.com/watch?v=Jzr0Jdnq_EI) (Aikido Security, Dec 2025, 25 min) — Walkthrough of the current list; vendor-produced.

---

### 12. Testing (unit / integration / e2e, test pyramid, contract testing)

**Strategy and the test pyramid**
- [The Practical Test Pyramid (Ham Vocke)](https://martinfowler.com/articles/practical-test-pyramid.html) — Best end-to-end walkthrough of test levels, with code.
- [Test Sizes (Google Testing Blog)](https://testing.googleblog.com/2010/12/test-sizes.html) — Classify tests by resources used, not by vague labels.
- [Just Say No to More End-to-End Tests (Google Testing Blog)](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html) — Why E2E-heavy suites turn slow and flaky.
- [The Testing Trophy and Testing Classifications (Kent C. Dodds)](https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications) — Counterpoint that favors integration tests over the pyramid.

**Unit vs. integration, test doubles**
- [Unit Test (Martin Fowler)](https://martinfowler.com/bliki/UnitTest.html) — Solitary vs. sociable unit tests; what "unit" means.
- [Integration Test (Martin Fowler)](https://martinfowler.com/bliki/IntegrationTest.html) — Narrow vs. broad integration tests.
- [Mocks Aren't Stubs (Martin Fowler)](https://martinfowler.com/articles/mocksArentStubs.html) — Test double taxonomy; classical vs. mockist TDD.
- [Software Engineering at Google, Ch. 11: Testing Overview](https://abseil.io/resources/swe-book/html/ch11.html) — Test sizes and scopes at scale; free chapter. Related: [Ch. 12 Unit Testing](https://abseil.io/resources/swe-book/html/ch12.html), [Ch. 14 Larger Testing](https://abseil.io/resources/swe-book/html/ch14.html).

**Contract testing**
- [How Pact works (Pact docs)](https://docs.pact.io/getting_started/how_pact_works) — Consumer-driven contract testing flow with a broker.
- [Consumer-Driven Contracts: A Service Evolution Pattern (Ian Robinson)](https://martinfowler.com/articles/consumerDrivenContracts.html) — The original pattern write-up.
- [Testing Strategies in a Microservice Architecture (Toby Clemson)](https://martinfowler.com/articles/microservice-testing/) — Where unit, integration, component, contract, E2E tests fit.

**Tooling**
- [pytest documentation](https://docs.pytest.org/en/stable/) — Fixtures, parametrization, plugins; the Python standard.
- [Testcontainers: Getting Started](https://testcontainers.com/getting-started/) — Real databases and brokers in disposable containers for integration tests.
- [Playwright: Introduction](https://playwright.dev/docs/intro) — Modern cross-browser E2E testing.
- [Hypothesis documentation](https://hypothesis.readthedocs.io/en/latest/) — Property-based testing for Python.

**TDD and resilience**
- [Test Driven Development (Martin Fowler)](https://martinfowler.com/bliki/TestDrivenDevelopment.html) — Red/green/refactor in one page.
- [Principles of Chaos Engineering](https://principlesofchaos.org/) — Hypothesis-driven experiments on production resilience.
- LLM evals belong to the evals section, not here.

**Video**
- [TDD, Where Did It All Go Wrong](https://www.youtube.com/watch?v=EZ05e7EMOLM) (Ian Cooper, DevTernity, 63 min) — Test behaviors, not implementation; durable advice.

---

### 13. CI/CD (GitHub Actions, GitOps/Argo CD, deployment strategies)

**Concepts**
- [Continuous Integration (Martin Fowler)](https://martinfowler.com/articles/continuousIntegration.html) — Foundational practices article on integrating frequently.
- [Continuous Delivery (Jez Humble)](https://continuousdelivery.com/) — Principles and patterns behind the deployment pipeline.
- [Deployment Pipeline (Martin Fowler)](https://martinfowler.com/bliki/DeploymentPipeline.html) — Stages from commit to production, in one page.
- [DORA metrics guide](https://dora.dev/guides/dora-metrics/) — Research-backed software delivery performance metrics.

**GitHub Actions**
- [Understanding GitHub Actions (GitHub Docs)](https://docs.github.com/en/actions/get-started/understand-github-actions) — Workflows, jobs, runners, events: the mental model.
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) — Complete YAML reference: triggers, matrices, permissions, concurrency.
- [Secure use reference (GitHub Docs)](https://docs.github.com/en/actions/reference/security/secure-use) — Pin actions, least-privilege tokens, avoid script injection.
- [OpenID Connect (GitHub Docs)](https://docs.github.com/en/actions/concepts/security/openid-connect) — Short-lived cloud credentials without stored secrets.

**GitOps and Argo CD**
- [OpenGitOps](https://opengitops.dev/) — The four vendor-neutral GitOps principles.
- [Understand The Basics (Argo CD)](https://argo-cd.readthedocs.io/en/stable/understand_the_basics/) — Declarative GitOps CD for Kubernetes: apps, sync, health.
- [Core Concepts (Flux)](https://fluxcd.io/flux/concepts/) — The other major GitOps controller; compare with Argo CD.

**Deployment strategies**
- [Blue Green Deployment (Martin Fowler)](https://martinfowler.com/bliki/BlueGreenDeployment.html) — Two environments, switch traffic, instant rollback.
- [Canary Release (Martin Fowler)](https://martinfowler.com/bliki/CanaryRelease.html) — Gradual exposure to a subset of users.
- [Feature Toggles, aka Feature Flags (Pete Hodgson)](https://martinfowler.com/articles/feature-toggles.html) — Decouple deploy from release; categories and costs.

**Progressive delivery on Kubernetes**
- [Deployments (Kubernetes docs)](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — Rolling updates, rollbacks, and surge settings.
- [Argo Rollouts](https://argo-rollouts.readthedocs.io/en/stable/) — Canary and blue-green with automated analysis on Kubernetes.
- [Canarying Releases (Google SRE Workbook)](https://sre.google/workbook/canarying-releases/) — Practical canary analysis and release-velocity tradeoffs.

**Supply-chain security (extra)**
- [SLSA](https://slsa.dev/) — Framework of build-provenance and integrity levels.
- [Sigstore docs](https://docs.sigstore.dev/) — Keyless signing and verification of artifacts and images.

**Video**
- [GitHub Actions Tutorial - Basic Concepts and CI/CD Pipeline with Docker](https://www.youtube.com/watch?v=R8_veQiYBjI) (TechWorld with Nana, 2020, 32 min) — Concepts, then a Docker build/deploy pipeline. Flag: 2020; check action versions against current docs.
- Optional: [ArgoCD Tutorial for Beginners | GitOps CD for Kubernetes](https://www.youtube.com/watch?v=MeU5_k9ssrs) (TechWorld with Nana).

---

### 14. Message brokers and streaming (Kafka, RabbitMQ, NATS)

**Messaging concepts and reliability**
- [Messaging Patterns Overview (Enterprise Integration Patterns)](https://www.enterpriseintegrationpatterns.com/patterns/messaging/) — Canonical vocabulary: channels, routers, dead-letter, idempotent receiver.
- [You Cannot Have Exactly-Once Delivery (Tyler Treat)](https://bravenewgeek.com/you-cannot-have-exactly-once-delivery/) — Why at-least-once plus idempotent consumers is the practical answer.
- [Pattern: Transactional outbox (microservices.io)](https://microservices.io/patterns/data/transactional-outbox.html) — Atomically update the database and publish events without 2PC.

**Apache Kafka: official docs**
- [Apache Kafka: Introduction](https://kafka.apache.org/intro/) — Official intro: events, topics, partitions, producers, consumers, replication.
- [Kafka Design (v4.4 docs)](https://kafka.apache.org/44/design/design/) — Log storage, replication, and Message Delivery Semantics; the deep reference.

**Apache Kafka: explainers**
- [Kafka in a Nutshell (Kevin Sookocheff)](https://sookocheff.com/post/kafka/kafka-in-a-nutshell/) — Compact explainer: topics, partitions, consumer groups.
- [Apache Kafka 101 course (Confluent Developer)](https://developer.confluent.io/courses/apache-kafka/events/) — Free structured course from Kafka's commercial steward.

**Apache Kafka: foundational reading**
- [The Log: What every software engineer should know about real-time data's unifying abstraction (Jay Kreps)](https://www.linkedin.com/blog/engineering/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying) — The essay behind Kafka and event-driven architecture.
- [Exactly-once Semantics is Possible: Here's How Apache Kafka Does it (Confluent)](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/) — Idempotent producers and transactions explained.

**RabbitMQ**
- [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials) — From hello world to routing, topics, RPC, publisher confirms.
- [AMQP 0-9-1 Model Explained](https://www.rabbitmq.com/tutorials/amqp-concepts) — Exchanges, queues, bindings: the core mental model.
- [Reliability Guide (RabbitMQ)](https://www.rabbitmq.com/docs/reliability) — Acks, confirms, durability, redelivery for no-loss designs.

**NATS**
- [What is NATS?](https://docs.nats.io/concepts/what-is-nats) — Lightweight pub/sub, request/reply, and queue groups.
- [JetStream (NATS docs)](https://docs.nats.io/concepts/jetstream) — Persistence, replay, and consumers layered on core NATS.

**Managed and alternative brokers**
- [What is Amazon SQS? (Developer Guide)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) — Managed queues: standard vs. FIFO, visibility timeout, dead-letter queues.
- [What is Pub/Sub? (Google Cloud)](https://docs.cloud.google.com/pubsub/docs/overview) — Managed global pub/sub with push and pull subscriptions.
- [Pulsar Overview](https://pulsar.apache.org/docs/next/concepts-overview/) — Multi-tenant messaging with segmented storage; a Kafka alternative.
- [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/) — Lightweight log with consumer groups if Redis is already deployed.

**Choosing a broker**
- [RabbitMQ vs Kafka: when to use which (CloudAMQP)](https://www.cloudamqp.com/blog/when-to-use-rabbitmq-or-apache-kafka/) — Smart broker vs. distributed log; vendor hosts RabbitMQ, read critically.

**Video**
- [What is Apache Kafka?](https://www.youtube.com/watch?v=06iRM1Ghr1k) (Tim Berglund, Confluent, 2019, 11:42) — Brisk visual introduction; the 101 course above is the long version.

---

### 15. Search (Elasticsearch/OpenSearch, inverted index)

**Inverted index and full-text search fundamentals**
- [Let's build a Full-Text Search engine (Artem Krylysov)](https://artem.krylysov.com/blog/2020/07/28/lets-build-a-full-text-search-engine/) — Build tokenizer, inverted index, and ranking in Go.
- [Elasticsearch from the Bottom Up (Elastic)](https://www.elastic.co/blog/found-elasticsearch-from-the-bottom-up) — Analysis, inverted index, and shards from first principles.
- [Introduction to Information Retrieval (Stanford IR book)](https://nlp.stanford.edu/IR-book/) _(verify)_ — Canonical free IR textbook; TLS handshake failed under automated checks.

**Lucene internals**
- [Apache Lucene Core](https://lucene.apache.org/core/) — The library under Elasticsearch, OpenSearch, and Solr.
- [Changing Bits (Mike McCandless)](https://blog.mikemccandless.com/) — Deep dives on Lucene internals from a core committer.

**Elasticsearch, OpenSearch, Solr**
- [Elastic fundamentals (Elastic docs)](https://www.elastic.co/docs/get-started) — Official intro to indices, documents, mappings, and search.
- [OpenSearch documentation](https://docs.opensearch.org/latest/) — Apache-licensed fork; same core concepts as Elasticsearch.
- [Apache Solr Reference Guide](https://solr.apache.org/guide/solr/latest/) — The other Lucene-based server; mature faceting.

**Relevance and ranking (BM25)**
- [Practical BM25, Part 2: The BM25 Algorithm and its Variables (Elastic)](https://www.elastic.co/blog/practical-bm25-part-2-the-bm25-algorithm-and-its-variables) — TF saturation, IDF, length normalization, and the k1 and b parameters.
- [Practical BM25, Part 1: How Shards Affect Relevance Scoring (Elastic)](https://www.elastic.co/blog/practical-bm25-part-1-how-shards-affect-relevance-scoring-in-elasticsearch) — Why per-shard statistics skew scores.

**When you do not need a search cluster**
- [PostgreSQL Full Text Search: Introduction](https://www.postgresql.org/docs/current/textsearch-intro.html) — tsvector and tsquery; often enough before adding a search cluster.
- [Meilisearch docs](https://www.meilisearch.com/docs/getting_started/overview) — Typo-tolerant instant search with easy setup.
- [Typesense documentation](https://typesense.org/docs/) — In-memory typo-tolerant search with vector support.

**AI: hybrid search (BM25 plus vectors)**
- **[AI]** [Elasticsearch hybrid search: Overview and hybrid search queries (Elastic Search Labs)](https://www.elastic.co/search-labs/blog/hybrid-search-elasticsearch) — Combining lexical and vector retrieval.
- **[AI]** [Reciprocal rank fusion (Elasticsearch reference)](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion) — Merging rankings from multiple retrievers.
- **[AI]** [Improve search relevance with hybrid search (OpenSearch blog)](https://opensearch.org/blog/hybrid-search/) — Hybrid query pipelines in OpenSearch.
- Embeddings, vector databases, and RAG are covered in the AI sections.

**Video**
- [Elasticsearch Deep Dive w/ a Ex-Meta Senior Manager for System Design Interviews](https://www.youtube.com/watch?v=PuZvF2EyfBM) (Hello Interview, 44 min) — Lucene segments, inverted index (chapter at 32:24), sharding tradeoffs.
- Alternate: [Inverted Index - The Data Structure Behind Search Engines](https://www.youtube.com/watch?v=iHHqnyThrqE) (Arpit Bhayani, 2025, 14:45) — Focused 15-minute explainer.

---

### 16. Observability (OpenTelemetry, Prometheus, Grafana, three pillars)

**Concepts: logs, metrics, traces**
- [Observability primer (OpenTelemetry)](https://opentelemetry.io/docs/concepts/observability-primer/) — Vendor-neutral definitions: telemetry, signals, high cardinality.
- [Metrics, tracing, and logging (Peter Bourgon)](https://peter.bourgon.org/blog/2017/02/21/metrics-tracing-and-logging.html) — Classic essay on how the three pillars differ.
- [Logs vs Structured Events (Charity Majors)](https://charity.wtf/p/logs-vs-structured-events) — The case for wide structured events over three pillars.
- [Dapper (Google Research)](https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/) — The paper that originated distributed tracing's trace and span model.

**OpenTelemetry**
- [What is OpenTelemetry?](https://opentelemetry.io/docs/what-is-opentelemetry/) — APIs, SDKs, OTLP, and the Collector in one page.
- [Signals (OpenTelemetry)](https://opentelemetry.io/docs/concepts/signals/) — Traces, metrics, logs, baggage: definitions and data model.
- [Instrumentation (OpenTelemetry)](https://opentelemetry.io/docs/concepts/instrumentation/) — Automatic vs. manual instrumentation, and how to choose.
- [Collector (OpenTelemetry)](https://opentelemetry.io/docs/collector/) — Receivers, processors, exporters: the vendor-neutral telemetry pipeline.

**Prometheus**
- [Overview (Prometheus)](https://prometheus.io/docs/introduction/overview/) — Architecture: scrape model, time-series database, PromQL, Alertmanager.
- [Data model (Prometheus)](https://prometheus.io/docs/concepts/data_model/) — Metric names, labels, and what makes a time series.
- [Querying basics (PromQL)](https://prometheus.io/docs/prometheus/latest/querying/basics/) — Selectors, range vectors, operators, and functions.
- [Histograms and summaries (Prometheus)](https://prometheus.io/docs/practices/histograms/) — Choosing between them for latency quantiles.

**Grafana, Loki, Tempo**
- [Grafana fundamentals (tutorial)](https://grafana.com/tutorials/grafana-fundamentals/) — Hands-on: metrics, logs, dashboards, annotations, alert rules.
- [Grafana Loki docs](https://grafana.com/docs/loki/latest/) — Label-indexed log aggregation and LogQL.
- [Grafana Tempo docs](https://grafana.com/docs/tempo/latest/) — Object-storage-backed distributed tracing backend.

**SLIs, SLOs, and alerting**
- [Monitoring Distributed Systems (Google SRE Book)](https://sre.google/sre-book/monitoring-distributed-systems/) — The four golden signals; symptoms vs. causes.
- [Service Level Objectives (Google SRE Book)](https://sre.google/sre-book/service-level-objectives/) — SLI, SLO, SLA definitions and how to choose targets.
- [Alerting on SLOs (Google SRE Workbook)](https://sre.google/workbook/alerting-on-slos/) — Burn-rate alerting with multiwindow, multi-burn-rate recipes.

**Service-health methods**
- [The RED Method (Grafana Labs)](https://grafana.com/blog/the-red-method-how-to-instrument-your-services/) — Rate, Errors, Duration for request-driven services.
- [The USE Method (Brendan Gregg)](https://www.brendangregg.com/usemethod.html) — Utilization, Saturation, Errors for resources.

**AI**
- **[AI]** [OpenTelemetry GenAI Semantic Conventions (repo)](https://github.com/open-telemetry/semantic-conventions-genai) — Standard attributes for GenAI clients, MCP, and OpenAI; moved out of main semconv. The old opentelemetry.io page is only a "Moved" stub, so cite the repo.

**Video**
- [Open Source Observability Explained - The Grafana Stack](https://www.youtube.com/watch?v=WSW1urIXsfA) (Grafana, 2024, 19:32) — Loki, Prometheus/Mimir, Tempo, OpenTelemetry, and Grafana in one sitting. Vendor-produced.
- Alternates: [Introduction to the Prometheus Monitoring System](https://www.youtube.com/watch?v=STVMGrYIlfg) (PromLabs, 10:38); [Observability Crash Course: Logs, Metrics, Traces Explained](https://www.youtube.com/watch?v=umm-MyCl3Q4) (System Design Lab, Aug 2026; quality not independently vetted).

---

### 17. Containers and orchestration (brief; see the Kubernetes section for depth)

**Containers**
- [What is a container? (Docker docs)](https://docs.docker.com/learn/content/what-is-a-container/) — Isolated processes with their own filesystem; images vs. containers.
- [What even is a container: namespaces and cgroups (Julia Evans)](https://jvns.ca/blog/2016/10/10/what-even-is-a-container/) — The Linux primitives behind containers, demystified.
- [Building best practices (Docker docs)](https://docs.docker.com/build/building/best-practices/) — Multi-stage builds, layer caching, small base images, non-root.
- [Docker Curriculum](https://docker-curriculum.com/) — Hands-on beginner tutorial that deploys a small app.

**Container security**
- [Docker Engine security](https://docs.docker.com/engine/security/) — Namespaces, cgroups, capabilities, and the daemon's attack surface.
- [Distroless images (GoogleContainerTools)](https://github.com/GoogleContainerTools/distroless) — Minimal runtime images without shell or package manager.
- [Pod Security Standards (Kubernetes)](https://kubernetes.io/docs/concepts/security/pod-security-standards/) — Privileged, baseline, and restricted profiles for workloads.

**Orchestration**
- [Kubernetes Overview](https://kubernetes.io/docs/concepts/overview/) — What Kubernetes is, its components, and what it is not.
- [Learn Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) — Official tutorial: deploy, expose, scale, update.
- [Kubernetes the Hard Way (Kelsey Hightower)](https://github.com/kelseyhightower/kubernetes-the-hard-way) — Bootstrap a cluster manually to learn each component.
- Topic maps: [roadmap.sh/docker](https://roadmap.sh/docker) and [roadmap.sh/kubernetes](https://roadmap.sh/kubernetes).

**Video**
- [Containers From Scratch](https://www.youtube.com/watch?v=8fi7uSYlOdc) (Liz Rice, GOTO 2018, 42:54) — Builds a container in Go using namespaces, chroot, cgroups.

---

### 18. API gateways and service mesh (Envoy, Istio)

**Gateway and BFF patterns**
- [API gateways (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway) — Gateway responsibilities: routing, aggregation, offloading; options and tradeoffs.
- [Pattern: API Gateway / Backends for Frontends (microservices.io)](https://microservices.io/patterns/apigateway.html) — Pattern with forces, benefits, and drawbacks.
- [Backends For Frontends (Sam Newman)](https://samnewman.io/patterns/architectural/bff/) — Originator's description of per-client backends.
- Azure gateway pattern pages: [Routing](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-routing), [Aggregation](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation), [Offloading](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-offloading), [Backends for Frontends](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends).

**Gateway products and Kubernetes ingress**
- [Kong Gateway docs](https://developer.konghq.com/gateway/) — Plugin-driven API gateway: auth, rate limits, transformations.
- [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/) — Successor to Ingress: roles, routes, portable L4/L7 configuration.
- [Ingress NGINX Retirement: What You Need to Know (Kubernetes blog)](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) — Currency flag: ingress-nginx retired March 2026; migrate to Gateway API.

**Envoy**
- [What is Envoy (Envoy docs)](https://www.envoyproxy.io/docs/envoy/latest/intro/what_is_envoy) — The L7 proxy underneath Istio and many gateways.
- [Architecture overview (Envoy docs)](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/arch_overview) — Listeners, filters, clusters, xDS dynamic config, threading model.

**Service mesh (Istio, Linkerd)**
- [The Istio service mesh (Istio docs)](https://istio.io/latest/about/service-mesh/) — What a mesh provides: mTLS, traffic management, telemetry.
- [Ambient mode overview (Istio)](https://istio.io/latest/docs/ambient/overview/) — Sidecar-less data plane (ztunnel, waypoint); current Istio direction.
- [What is a service mesh? (Linkerd)](https://linkerd.io/what-is-a-service-mesh/) — Vendor primer for the lighter-weight Istio alternative.

**AI: LLM and agent gateways**
- **[AI]** [LiteLLM AI Gateway docs](https://docs.litellm.ai/docs/simple_proxy) — OpenAI-compatible proxy: routing, virtual keys, budgets, fallbacks.
- **[AI]** [Agent Router (formerly Envoy AI Gateway)](https://theagentrouter.ai/) — Envoy-based unified access to GenAI services. The old aigateway.envoyproxy.io redirects here.

**Video**
- [Istio & Service Mesh - simply explained in 15 mins](https://www.youtube.com/watch?v=16fgzklcF7Y) (TechWorld with Nana, 2021) — Sidecar-model mental model. Flag: 2021, so it predates ambient mode.
- Advanced alternate: [Envoy Internals Deep Dive](https://www.youtube.com/watch?v=gQF23Vw0keg) (Matt Klein, CNCF).

---

### 19. Architecture and scalability patterns

**Monolith vs. microservices**
- [Microservices (Martin Fowler and James Lewis)](https://martinfowler.com/articles/microservices.html) — The defining characterization; read before the opinion pieces.
- [Monolith First (Martin Fowler)](https://martinfowler.com/bliki/MonolithFirst.html) — Start monolithic; split once boundaries are understood.
- [Microservice Trade-Offs (Martin Fowler)](https://martinfowler.com/articles/microservice-trade-offs.html) — Costs vs. benefits; when the microservice premium pays off.
- [Deconstructing the Monolith (Shopify Engineering)](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity) — Modular-monolith case study at scale.

**Event-driven architecture**
- [What do you mean by "Event-Driven"? (Martin Fowler)](https://martinfowler.com/articles/201701-event-driven.html) — Four distinct patterns hidden behind one buzzword.
- [Event-Driven Architecture Style (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven) — Broker vs. mediator topologies, benefits, challenges.

**CQRS and event sourcing**
- [CQRS (Martin Fowler)](https://martinfowler.com/bliki/CQRS.html) — Separate read and write models; warns against overuse.
- [Event Sourcing (Martin Fowler)](https://martinfowler.com/eaaDev/EventSourcing.html) — Persist state as an event log; replay and audit.
- [CQRS Pattern (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) — Implementation guidance, consistency issues, and when to apply.

**Domain-driven design**
- [Domain Driven Design (Martin Fowler)](https://martinfowler.com/bliki/DomainDrivenDesign.html) — Short orientation: ubiquitous language and model-driven design.
- [Bounded Context (Martin Fowler)](https://martinfowler.com/bliki/BoundedContext.html) — The DDD concept that drives service boundaries.
- [DDD Reference (Eric Evans, Domain Language)](https://www.domainlanguage.com/ddd/reference/) — Free concise pattern summary from the author.

**Sagas and distributed transactions** (outbox pattern: see section 14)
- [Pattern: Saga (microservices.io)](https://microservices.io/patterns/data/saga.html) — Choreography vs. orchestration for multi-service consistency.
- [Saga Design Pattern (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga) — Compensating transactions and failure-handling considerations.
- **[AI]** [Understanding Temporal](https://docs.temporal.io/evaluate/understanding-temporal) — Durable execution; a modern alternative to hand-built sagas, used for agent workflows.

**Twelve-factor apps**
- [The Twelve-Factor App](https://12factor.net/) — Config, stateless processes, disposability, logs as streams.
- **[AI]** [12-Factor Agents (HumanLayer)](https://github.com/humanlayer/12-factor-agents) — Principles for building reliable LLM-powered software.

**Idempotency**
- [Designing robust and predictable APIs with idempotency (Stripe)](https://stripe.com/blog/idempotency) — Idempotency keys, safe retries, and what to store.
- [Implementing Stripe-like Idempotency Keys in Postgres (Brandur Leach)](https://brandur.org/idempotency-keys) — Worked implementation using atomic phases and recovery points.
- [The Idempotency-Key HTTP Header Field (IETF draft)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) — Standardization effort; still an Internet-Draft (-09, Nov 2026).

**Code-level architecture**
- [Hexagonal Architecture (Alistair Cockburn)](https://alistair.cockburn.us/hexagonal-architecture) — Ports and adapters: isolate domain logic from I/O.
- [The Clean Architecture (Robert C. Martin)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) — Dependency rule across concentric layers.

**Documenting decisions and systems**
- [Architectural Decision Records (adr.github.io)](https://adr.github.io/) — Lightweight records of significant design decisions.
- [The C4 model](https://c4model.com/) — Simple context, container, component, code diagrams.

**Pattern catalogs**
- [Cloud Design Patterns (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/patterns/) — Catalog including circuit breaker, bulkhead, CQRS, saga.
- [A pattern language for microservices (microservices.io)](https://microservices.io/patterns/index.html) — Chris Richardson's catalog of microservice patterns.
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) — Pillar-based review checklist for cloud workloads.

**Video**
- [The Many Meanings of Event-Driven Architecture](https://www.youtube.com/watch?v=STKCRSUsyP0) (Martin Fowler, GOTO 2017, 50 min) — Event notification, state transfer, event sourcing, CQRS.
- Alternate: [Microservices](https://www.youtube.com/watch?v=wgdBVIX9ifA) (Martin Fowler, GOTO 2014).

---

### 20. Performance and scalability fundamentals (load balancing, scaling, statelessness)

**Load balancing**
- [Load Balancing in the Datacenter (Google SRE Book)](https://sre.google/sre-book/load-balancing-datacenter/) — Round robin, least-loaded, weighted algorithms; subsetting; lame ducks.
- [Load Balancing at the Frontend (Google SRE Book)](https://sre.google/sre-book/load-balancing-frontend/) — DNS-based balancing and virtual IP addresses.
- [Using nginx as HTTP load balancer](https://nginx.org/en/docs/http/load_balancing.html) — Practical L7 methods: round-robin, least_conn, ip_hash.
- [How Elastic Load Balancing works (AWS)](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html) — Nodes, listeners, targets, and cross-zone behavior.
- [Cloud Load Balancing overview (Google Cloud)](https://docs.cloud.google.com/load-balancing/docs/load-balancing-overview) — L4 vs. L7, global vs. regional taxonomy.
- [Service (Kubernetes)](https://kubernetes.io/docs/concepts/services-networking/service/) — In-cluster discovery and balancing: ClusterIP, NodePort, LoadBalancer.

**Horizontal vs. vertical scaling and stateless services**
- [Scalable Web Architecture and Distributed Systems (AOSA, vol. 2)](https://aosabook.org/en/v2/distsys.html) — Classic primer: load balancers, caches, queues, proxies, sharding.
- [The System Design Primer (Donne Martin)](https://github.com/donnemartin/system-design-primer) — Free repo of scalability concepts, tradeoffs, and interview material.
- [Processes (The Twelve-Factor App)](https://12factor.net/processes) — Why stateless, share-nothing processes scale horizontally.
- [Notes on Distributed Systems for Young Bloods](https://www.somethingsimilar.com/2013/01/14/notes-on-distributed-systems-for-young-bloods/) — Pragmatic rules on coordination, failure, and metrics.

**Overload, retries, and cascading failure**
- [Timeouts, retries, and backoff with jitter (AWS Builders' Library)](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter) — Why naive retries amplify outages; jitter fixes it.
- [Using load shedding to avoid overload (AWS Builders' Library)](https://builder.aws.com/content/3Eun1EEyX6p2e3VYNyRLSJzLuMV/using-load-shedding-to-avoid-overload) — Shed excess load early to preserve goodput.
- [Addressing Cascading Failures (Google SRE Book)](https://sre.google/sre-book/addressing-cascading-failures/) — Causes and mitigations: load shedding, retries, deadlines.
- [Handling Overload (Google SRE Book)](https://sre.google/sre-book/handling-overload/) — Per-customer limits, client-side throttling, criticality.
- [Circuit Breaker (Martin Fowler)](https://martinfowler.com/bliki/CircuitBreaker.html) — The pattern in one page.

**Latency and tail behavior**
- [The Tail at Scale (Dean and Barroso, Google Research)](https://research.google/pubs/the-tail-at-scale/) — Why tail latency dominates in fan-out systems, and how to tame it.
- Order-of-magnitude latency table: see section 2.

**Distributed-systems fundamentals**
- [Catalog of Patterns of Distributed Systems (Unmesh Joshi)](https://martinfowler.com/articles/patterns-of-distributed-systems/) — Replicated log, leader and followers, quorum, lease explained.
- [Fallacies of distributed computing (Wikipedia)](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing) — Eight false assumptions about networks every designer should know.
- Book: Designing Data-Intensive Applications, listed in section 5.

**Metastable failures (advanced)**
- [Metastability and Distributed Systems (Marc Brooker)](https://brooker.co.za/blog/2021/05/24/metastable.html) — Why overload failures can persist after the trigger disappears.
- [Metastable Failures in the Wild (OSDI 2022)](https://www.usenix.org/conference/osdi22/presentation/huang-lexiang) — Empirical study of real-world metastable failures.

**AI-lab case study**
- **[AI]** [Scaling PostgreSQL to power 800 million ChatGPT users (OpenAI, Jan 22, 2026)](https://openai.com/index/scaling-postgresql/) — Single-primary Postgres plus nearly 50 read replicas; overload and retry-storm lessons.

**Video**
- [CS75 (Summer 2012) Lecture 9 Scalability](https://www.youtube.com/watch?v=-W9F__D3oY4) (David Malan, Harvard, 1:45:40) — Vertical vs. horizontal scaling, load balancing, caching, replication. Flags: 2012 vintage, and an unofficial upload by channel "archn" (the system-design-primer links it).
- Shorter alternates (Gaurav Sen): [What is LOAD BALANCING?](https://www.youtube.com/watch?v=K0Ta65OqQkY) and [System Design BASICS: Horizontal vs. Vertical Scaling](https://www.youtube.com/watch?v=xpDnVSmNFX0).

---

## Currency flags (as of 2026-12-17)

- **Security.** OWASP Top 10:2025, ASVS 5.0, API Security Top 10 2023, and LLM Top 10 2025 are all current. RFC 9700 (OAuth security BCP) and RFC 10017 (browser-based apps, Aug 2026) are current. OAuth 2.1 (draft -18) and the Idempotency-Key header (draft -09) are still Internet-Drafts.
- **Databases.** The PostgreSQL "current" docs are v19. The MySQL manual is 9.7 (8.4 is also LTS).
- **Streaming and specs.** Kafka is 4.4. `kafka.apache.org/documentation/` is a JS redirect stub, so this page cites `/intro/` and the versioned `/44/...` pages. OpenAPI is v3.2.1. The MCP spec "latest" resolves to 2026-07-28.
- **Kubernetes and gateways.** ingress-nginx was retired in March 2026; Gateway API is the path forward. Envoy AI Gateway was renamed Agent Router (theagentrouter.ai).
- **Observability.** OTel GenAI semconv now lives in its own repo, `open-telemetry/semantic-conventions-genai`.
- **Moved docs.**
  - Flyway docs moved to documentation.red-gate.com/fd.
  - The AWS Builders' Library moved to builder.aws.com.
  - Docker's learning content is at docs.docker.com/learn.
  - Anthropic docs are at platform.claude.com.
  - Elastic docs are at elastic.co/docs.
  - MIT 6.S081 is now 6.1810.
  - CMU 15-445 has a Fall 2026 site.
  - The Python docs are 3.15.x.
  - Django is at 6.1.

## Discarded, dead, and unverified links

**Dead or replaced (do not use)**
- tedneward.com "Vietnam of CS": 404. Replaced by Atwood's Coding Horror post.
- Braintree "safe operations" post: redirects to a PayPal payments page.
- `flywaydb.org/documentation/`: moved to documentation.red-gate.com/fd.
- `cryto.net/~joepie91/...stop-using-jwt-for-sessions` and part 2: 404.
- Auth0 "cookies vs tokens": redirects to an unrelated refresh-token article.
- FusionAuth jwt-vs-sessions, Okta identity-101 session-vs-token, Descope jwt-vs-sessions: all 404.
- roadmap.sh/guides session and JWT pages: 404.
- Twilio `twilios-response-to-http-requests` and `api/versioning`: 404.
- `docs.github.com/.../concepts/overview/about-github-actions`: 404. Replaced by get-started/understand-github-actions.
- AWS whitepaper "database caching strategies using Redis": redirects to the ElastiCache Memcached strategies page, which is what this page cites.
- Old `engineering.linkedin.com` "The Log" URL: 404. Replaced by the linkedin.com/blog/engineering URL.
- `confluent.io/learn/kafka-vs-rabbitmq`: 404.
- `bart.degoe.de`: domain does not resolve.
- `aigateway.envoyproxy.io`: redirects to theagentrouter.ai.
- `nginx.com/learn/api-gateway` and `nginx.com/resources/glossary/load-balancing`: redirect to F5 glossary pages.
- `university.redis.io`: page title is "Flockjay", too weak to cite.
- `opentelemetry.io/docs/specs/semconv/gen-ai/`: only a "Moved" stub. Cite the repo instead.
- `netflixtechblog.com`: resolves to the Medium home page only.
- `aosabook.org/en/distsys.html`: a "Redirecting..." stub. Use `/en/v2/distsys.html`.
- Prisma ORM docs: redirect to `/orm/v6/`. Prisma is left out.
- `learnk8s.io`: now learnkube.com (marketing-flavored, not cited).

**Blocked or unreachable (not machine-verified)**
- 6 Cloudflare Learning Center pages (dns/what-is-dns, network-layer/how-does-the-internet-work, performance/http2-vs-http1.1, performance/what-is-http3, plus ssl/what-is-https and ssl/what-happens-in-a-tls-handshake, the last two unused here). All return HTTP 403 "Just a moment..." to automated fetchers, and the bot challenge was not bypassed. The 4 used above are tagged _(verify)_ and are long-standing canonical URLs.
- `nlp.stanford.edu/IR-book/`: TLS handshake fails under automated checks (retried twice). Tagged _(verify)_.
- `wiki.mozilla.org/Security/Server_Side_TLS` (403) and `queue.acm.org/detail.cfm?id=2792420` (403): bot-blocked, dropped. `ssl-config.mozilla.org` covers the former.
- O'Reilly "Distributed Systems Observability" page: 403, dropped.
- `dev.mysql.com`: curl gets 403, but the three MySQL 9.7 manual pages loaded and matched through WebFetch. Kept.

**Gaps and caveats**
- No live, canonical "session vs token" explainer survived verification. The OWASP Session Management and JWT sheets plus RFC 8725 are the substitute.
- Only Python has a hand-picked language video (CS50P); no comparable verified pick for Go, Node, Java, or Rust.
- Dated videos, each flagged inline: Fowler NoSQL (2012), Bloch API design (2007), Kleppmann transactions (2015), OktaDev OAuth (2018, implicit-flow content outdated), Nana GitHub Actions (2020), Nana Istio (2021, predates ambient mode), and CS75 (2012, unofficial reupload).
- Hello Interview and Aikido are commercial or vendor-produced but high quality.

---

**See also:** [🧱 Backend concepts](README.md) · [🏛️ System Design](../system-design/README.md) · [🌐 Distributed Systems](../distributed-systems/README.md) · [⚙️ DevOps / SRE](../devops-sre/README.md) · [🤖 AI / LLM Engineering](../ai-engineering/llm-and-agents.md) · [🗂️ GitHub Repos & Roadmaps](../resources/github-repos.md) · [▶️ YouTube & Teachers](../resources/youtube-and-teachers.md) · [🏢 Company Eng Blogs](../resources/company-engineering-blogs.md)

_Links verified 2026-12-17. Found a dead link or a better resource? PRs welcome._