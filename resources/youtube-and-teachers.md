# ▶️ YouTube & Teachers

The channels, teachers, talks, and free courses worth your time — grouped into eight pillars. Watching is a
*supplement*: pair every video with building and reps (see the [12-week plan](../plan/12-week-plan.md)). For the
AI/LLM reading list (repos, papers, books, production posts, interview prep) see the
**[AI/LLM resource list](../ai-engineering/resources.md)**.

> **Verified 2026-12-17.** 820 items — **392 videos, 151 playlists, 66 channels, 211 course/reference pages** —
> across 8 pillars. Every YouTube video/playlist URL was confirmed via YouTube oEmbed (or a watch/playlist-page
> title fallback, flagged on the line); every `@handle` was resolved and matched to its channel's canonical
> name + subscriber count (approximate); every course/reference URL returned HTTP 200. Dead handles,
> wrong-channel look-alikes, and moved URLs are in the [Appendix](#appendix-dead-handles-and-urls-that-do-not-work-verified-2026-12-17).
>
> **Flags.** **[AI]** = especially relevant to AI-engineer loops (sections 7–8 are mostly [AI]). _(verify)_ =
> the page loads but a claim (free access or content) is unconfirmed. _(page-verified only; embedding disabled)_
> = oEmbed is blocked, but the watch/playlist page loads and shows the stated title. Subscriber counts and
> "free" labels reflect what each page showed on 2026-12-17 — re-check at publish time (DeepLearning.AI's free
> access is a limited-time platform-beta label; newer "Enroll Now" courses are flagged _(verify)_).
>
> **Line format:** `[title](url) — channel or author, why`. Conference talks show `speaker (venue)`.

**Jump to:** [1 Backend & databases](#1-backend-and-databases) · [2 System design](#2-system-design) · [3 Distributed systems](#3-distributed-systems) · [4 Classic talks & craft](#4-classic-talks-and-engineering-craft) · [5 DevOps / K8s / SRE](#5-devops-kubernetes-docker-observability-and-sre) · [6 Performance & debugging](#6-performance-profiling-and-debugging) · [7 AI engineering](#7-ai-engineering-ai) · [8 Interview prep](#8-interview-prep-from-coding-rounds-to-ai-and-leadership) · [Appendix: dead / wrong handles](#appendix-dead-handles-and-urls-that-do-not-work-verified-2026-12-17)

## 1. Backend and databases

### 1.1 Standout single videos (start here)
- [How to Become a Good Backend Engineer (Fundamentals)](https://www.youtube.com/watch?v=V3ZPPPKEipA) — Hussein Nasser, Backend engineering path through concepts and fundamentals rather than tools
- [What Happens When You Type a URL Into Your Browser?](https://www.youtube.com/watch?v=AlkDbnbv7dk) — ByteByteGo, End-to-end walkthrough of what happens after a URL is entered
- [The Critical Data Structure for Databases (B-trees)](https://www.youtube.com/watch?v=5jC2nebEvas) — Ben Dicken, B-tree mechanics with insertion splits and deletion merges
- [Write-Ahead Logs: The Secret to Fast Database Queries](https://www.youtube.com/watch?v=s3hKYMOpp3E) — Ben Dicken, Write-ahead logs turn random disk writes into sequential ones
- [Transactions, ACID, and Isolation Levels (DDIA chapter 7)](https://www.youtube.com/watch?v=AiYvR8yBMaU) — Ben Dicken, ACID and the isolation levels, following DDIA chapter 7
- [Log-Structured Merge Trees and Tuples (lecture 4)](https://www.youtube.com/watch?v=IHtVWGhG0Xg) — CMU Database Group, Andy Pavlo's Fall 2024 lecture on LSM trees and tuples
- [Opening Old Wounds: Why Uber Engineering Switched from Postgres to MySQL](https://www.youtube.com/watch?v=_E43l5EbNI4) — Hussein Nasser, Revisits Uber's 2016 move from Postgres to MySQL
- [Postgres Explain Explained: How Databases Prepare Optimal Query Plans to Execute SQL](https://www.youtube.com/watch?v=P7EUFtjeAmI) — Hussein Nasser, How EXPLAIN works in PostgreSQL
- [PostgreSQL Internals in Action: MVCC](https://www.youtube.com/watch?v=TBmDBw1IIoY) — Denis Magda, Row versions and snapshot visibility under MVCC
- [How Kafka Actually Achieves Exactly-Once Semantics](https://www.youtube.com/watch?v=iRhDCIzhm4A) — Arpit Bhayani, How Kafka achieves exactly-once semantics
- [Why and How Is Single-Threaded Redis Fast and Can Handle Multiple Connections? (Redis Internals)](https://www.youtube.com/watch?v=h30k7YixrMo) — Arpit Bhayani, Single-threaded Redis speed and handling many connections
- [OAuth 2.0 and OpenID Connect (in Plain English)](https://www.youtube.com/watch?v=996OiexHze0) — OktaDev, Nate Barbettini's 2018 talk; implicit-flow content now dated
- [gRPC Crash Course: Modes, Examples, Pros and Cons](https://www.youtube.com/watch?v=Yw4rkaTc0f8) — Hussein Nasser, gRPC over HTTP/2 and Protocol Buffers: modes, examples, trade-offs

### 1.2 More single videos by topic

**Web, HTTP and networking**

- [How the Internet Works in 9 Minutes](https://www.youtube.com/watch?v=sMHzfigUxz4) — ByteByteGo, Nine-minute overview of how the internet works
- [Everything You Need to Know About DNS: Crash Course System Design #4](https://www.youtube.com/watch?v=27r4Bzuj5NQ) — ByteByteGo, DNS in the crash course series
- [HTTP Crash Course and Exploration](https://www.youtube.com/watch?v=iYM2zFP3Zn0) — Traversy Media, Request/response cycle, status codes and headers, with Postman examples
- [HTTP/1 to HTTP/2 to HTTP/3](https://www.youtube.com/watch?v=a-sBfyiXysI) — ByteByteGo, How HTTP evolved across versions 1, 2 and 3
- [HTTP 1 vs HTTP 2 vs HTTP 3](https://www.youtube.com/watch?v=UMwQjFzTQXw) — ByteByteGo, Side-by-side comparison of the three HTTP versions
- [Proxy vs Reverse Proxy (Real-world Examples)](https://www.youtube.com/watch?v=4NB0NDtOwIQ) — ByteByteGo, Proxy versus reverse proxy, with real-world examples
- [What Is a CDN? How Does It Work?](https://www.youtube.com/watch?v=RI9np1LWzqw) — ByteByteGo, What a CDN is and how it works
- [SSL, TLS, HTTPS Explained](https://www.youtube.com/watch?v=j9QmMEWmcfo) — ByteByteGo, SSL, TLS and HTTPS explained
- [TLS Handshake Explained](https://www.youtube.com/watch?v=86cQJ0MMses) — Computerphile, Dr Mike Pound on how client and server set up encryption
- [WebSockets Crash Course: Handshake, Use-cases, Pros and Cons](https://www.youtube.com/watch?v=2Nt-ZrNP22A) — Hussein Nasser, WebSocket handshake, use cases, pros and cons
- [1.1 Introduction (reposted): What Is the Internet](https://www.youtube.com/watch?v=74sEFYBBRAY) — Jim Kurose, Opening lecture, matching section 1.1 of Kurose and Ross's textbook
- [3.4-1 Principles of Reliable Data Transfer (Part 1)](https://www.youtube.com/watch?v=nyUHUtmxWg0) — Jim Kurose, Mechanisms for reliable data transfer and building an rdt protocol

**APIs, RPC and serialization**

- [What Is REST API? Examples And How To Use It: Crash Course System Design #3](https://www.youtube.com/watch?v=-mN3VyJuCjM) — ByteByteGo, REST API basics with examples
- [Good APIs vs Bad APIs: 7 Tips for API Design](https://www.youtube.com/watch?v=_gQaygjm_hg) — ByteByteGo, Seven tips for API design
- [Top 6 Most Popular API Architecture Styles](https://www.youtube.com/watch?v=4vLxWqE94l4) — ByteByteGo, Six popular API architecture styles
- [Top 7 Ways to 10x Your API Performance](https://www.youtube.com/watch?v=zvWKqUiovAM) — ByteByteGo, Seven ways to improve API performance
- [API Pagination: Making Billions of Products Scrolling Possible](https://www.youtube.com/watch?v=14K_a2kKTxU) — ByteByteGo, API pagination for scrolling through very large catalogs
- [What Is RPC? gRPC Introduction](https://www.youtube.com/watch?v=gnchfOojMk4) — ByteByteGo, RPC concepts and an introduction to gRPC
- [Protocol Buffers Crash Course](https://www.youtube.com/watch?v=46O73On0gyI) — Hussein Nasser, Rebuilds a JSON app with protobuf and compares the two
- [GraphQL Course for Beginners](https://www.youtube.com/watch?v=5199E50O7SI) — freeCodeCamp, GraphQL core principles and how it compares with REST

**Auth and security**

- [OAuth 2 Explained In Simple Terms](https://www.youtube.com/watch?v=ZV5yTm4pT8g) — ByteByteGo, OAuth 2 explained in simple terms
- [What Is Single Sign-on (SSO)? How It Works](https://www.youtube.com/watch?v=O1cRJWYF-g4) — ByteByteGo, What SSO is and how it works
- [Session vs JWT: The Differences You May Not Know](https://www.youtube.com/watch?v=fyTxwIa-1U0) — ByteByteGo, Session versus JWT differences
- [Session vs Token Authentication in 100 Seconds](https://www.youtube.com/watch?v=UBUNrFtufWo) — Fireship, Session versus token authentication in 100 seconds

**Storage engines and transactions**

- [Database Internals: The Many Ways to Organize Data (chapter 1)](https://www.youtube.com/watch?v=HibHalGlIes) — Ben Dicken, Row vs column storage, buffering and data order, chapter 1
- [ACID Properties in Databases With Examples](https://www.youtube.com/watch?v=GAe5oB742dw) — ByteByteGo, ACID properties with examples
- [Relational Database ACID Transactions (Explained by Example)](https://www.youtube.com/watch?v=pomxJOFVcQs) — Hussein Nasser, The four ACID properties, worked by example
- [B-tree vs B+ tree in Database Systems](https://www.youtube.com/watch?v=UzHl2VzyZS4) — Hussein Nasser, Why B-trees and B+ trees exist, with trade-offs
- [B-Tree vs B+Tree in Production Database Systems](https://www.youtube.com/watch?v=a1Z40OC553Y) — Hussein Nasser, B-tree versus B+tree as used in production databases
- [LSM Tree + SSTable Database Indexes (Systems Design Interview: 0 to 1)](https://www.youtube.com/watch?v=ciGAVER_erw) — Jordan has no life, LSM trees and SSTables from the 0 to 1 series
- [Snapshot Isolation (Systems Design Interview: 0 to 1)](https://www.youtube.com/watch?v=Tgpa9TrxsfU) — Jordan has no life, Snapshot isolation from the 0 to 1 series
- [Database Engines Crash Course (MyISAM, Aria, InnoDB, XtraDB, LevelDB and RocksDB)](https://www.youtube.com/watch?v=K9Qd3UMHUQ4) — Hussein Nasser, Storage engines from MyISAM and InnoDB to LevelDB and RocksDB
- [What Every Programmer Has to Know About Database Storage](https://www.youtube.com/watch?v=e1wbQPbFZdk) — Alex Petrov (Devoxx), Choosing storage by read, write and memory overhead
- [Algorithms Behind Modern Storage Systems](https://www.youtube.com/watch?v=wxcCHvQeZ-U) — InfoQ, Talk on the algorithms behind modern storage systems
- [Bloom Filters Explained by Example](https://www.youtube.com/watch?v=gBygn3cVP80) — Hussein Nasser, Why bloom filters exist and where to use them
- [Lec 18 Part 1: Intro to Transactions](https://www.youtube.com/watch?v=F7iVHszHjI8) — CS186 Berkeley, Berkeley CS186 lecture 18, introduction to transactions
- [Lecture 20 Part 5: Intro to Write-Ahead Logging](https://www.youtube.com/watch?v=ixDvm9qw2JA) — CS186 Berkeley, Berkeley CS186 lecture 20, write-ahead logging

**PostgreSQL internals and query planning**

- [How Nested Loop, Hash and Merge Joins Work](https://www.youtube.com/watch?v=-htbah3eCYg) — Arpit Bhayani, Nested loop, hash and merge join algorithms
- [Explaining the Postgres Query Optimizer](https://www.youtube.com/watch?v=svqQzYFBPIo) — Bruce Momjian (Postgres Open), Bruce Momjian explains the Postgres query optimizer
- [MVCC Unmasked](https://www.youtube.com/watch?v=KVEfxb5lid8) — Bruce Momjian (HighLoad), Bruce Momjian (EnterpriseDB) on MVCC at HighLoad++
- [MVCC and Autovacuum Internals in PostgreSQL 14](https://www.youtube.com/watch?v=meU2qKRzkCM) — Avinash Vallarapu (Percona), How Postgres MVCC manages undo and why vacuum is needed
- [All Postgres Locks Explained: A Deep Dive](https://www.youtube.com/watch?v=URwmzTeuHdk) — Hussein Nasser, Deep dive into every lock Postgres acquires
- [PostgreSQL Connection Management and Per-Client Process Model Explained](https://www.youtube.com/watch?v=o7qLKfILuD8) — Arpit Bhayani, Connection management and Postgres's per-client process model

**Scaling a database**

- [Database Partitioning Crash Course (with Postgres)](https://www.youtube.com/watch?v=sitUYx2EfhY) — Hussein Nasser, Partitioning types, partitioning versus sharding, with a Postgres demo
- [Database Replication Crash Course (with Postgres 13)](https://www.youtube.com/watch?v=9aFu7APZQmY) — Hussein Nasser, Master/standby, multi-master, synchronous versus asynchronous replication
- [Database Sharding Crash Course (with Postgres examples)](https://www.youtube.com/watch?v=d1fXBLqnFvc) — Hussein Nasser, Sharding, consistent hashing, partitioning versus sharding, pros and cons
- [Best Practices Working with Billion-row Tables in Databases](https://www.youtube.com/watch?v=wj7KEMEkMUE) — Hussein Nasser, Three methods for working with billion-row tables

**Caching, Redis and search**

- [Basic Caching Techniques Explained: Spatial, Temporal, Distributed, Write-Through, Write-Back, Aside](https://www.youtube.com/watch?v=ccemOqDrc2I) — Hussein Nasser, Spatial, temporal, distributed, write-through and write-back caches
- [System Design: Why Is Single-Threaded Redis So Fast?](https://www.youtube.com/watch?v=5TRFpFBccQM) — ByteByteGo, Why a single-threaded Redis is so fast
- [What Is Redis Really About? Why Is It So Popular?](https://www.youtube.com/watch?v=z_NbVtbgBJw) — ByteByteGo, What Redis is and why it is popular
- [Redis Course: In-Memory Database Tutorial](https://www.youtube.com/watch?v=XCsS_NVAa1g) — freeCodeCamp, Beginner Redis crash course on the in-memory data structure store
- [What Is Elasticsearch?](https://www.youtube.com/watch?v=ZP0NmfyfsoM) — IBM Technology, Lightboard intro to Elasticsearch and the ELK stack

**Messaging (Kafka and RabbitMQ)**

- [Apache Kafka Fundamentals You Should Know](https://www.youtube.com/watch?v=-RDyEFvnTXI) — ByteByteGo, Kafka fundamentals overview
- [Apache Kafka 101 Is Back! (2025 Edition ft. Tim Berglund)](https://www.youtube.com/watch?v=hyfX3_RB5cw) — Confluent Developer, Tim Berglund on Kafka treating data as events
- [3. Apache Kafka Fundamentals](https://www.youtube.com/watch?v=B5j3uNBH8X4) — Confluent, Architecture, partitions, brokers, replication, producers, consumer groups and offsets
- [Kafka Crash Course: Hands-On Project](https://www.youtube.com/watch?v=B7CwU_tNYIE) — TechWorld with Nana, Hands-on Kafka project with Python and Docker
- [RabbitMQ Crash Course](https://www.youtube.com/watch?v=Cie5v59mrTg) — Hussein Nasser, RabbitMQ concepts and the problem it was built to solve

**Foundations as full courses on YouTube**

- [SQL Tutorial: Full Database Course for Beginners](https://www.youtube.com/watch?v=HXV3zeQKqGY) — freeCodeCamp, Database basics and SQL using MySQL
- [Harvard CS50's Intro to Databases with SQL: Full University Course](https://www.youtube.com/watch?v=WXk7yDqsKxs) — freeCodeCamp, CS50's SQL course: CRUD operations and modeling entities and relationships
- [Learn PostgreSQL Tutorial: Full Course for Beginners](https://www.youtube.com/watch?v=qw--VYLpxG4) — freeCodeCamp, PostgreSQL full course for beginners
- [Database Design Course: Learn How to Design and Plan a Database for Beginners](https://www.youtube.com/watch?v=ztHopE5Wnpc) — freeCodeCamp, Database design concepts for beginners
- [Relational Database Design: Full Course](https://www.youtube.com/watch?v=26ls5lNiijk) — freeCodeCamp, Eight-week curriculum: SQL, ER modeling, normalization, indexing, query optimization
- [Node.js and Express.js: Full Course](https://www.youtube.com/watch?v=Oe421EPjeBE) — freeCodeCamp, Node and Express fundamentals, then a REST API and MERN app
- [Python API Development: Comprehensive Course for Beginners](https://www.youtube.com/watch?v=0sOvCWFmrtA) — freeCodeCamp, Builds a full API in Python using FastAPI
- [FastAPI Course for Beginners](https://www.youtube.com/watch?v=tLKKmouUams) — freeCodeCamp, Full FastAPI crash course for building APIs
- [Git and GitHub for Beginners: Crash Course](https://www.youtube.com/watch?v=RGOj5yH7evk) — freeCodeCamp, Git and GitHub basics for managing software versions
- [How Does the Internet Work? (Full Course)](https://www.youtube.com/watch?v=zN8YNNHcaZc) — freeCodeCamp, Internet and networking fundamentals for non-technical learners
- [Introduction to Linux: Full Course for Beginners](https://www.youtube.com/watch?v=sWbUDq4S6Y8) — freeCodeCamp, Beginner Linux course covering tools used by sysadmins
- [Operating Systems Course for Beginners](https://www.youtube.com/watch?v=yK1uBHPdp30) — freeCodeCamp, Operating system concepts; its description says 25 hours
- [Harvard CS50 (2026): Full Computer Science University Course](https://www.youtube.com/watch?v=gmuTjeQUbTM) — freeCodeCamp, The 2026 edition of Harvard's CS50 intro course
- [CS162 Lecture 1: What Is an Operating System?](https://www.youtube.com/watch?v=pPzVV2kkGHc) — John Kubiatowicz (UC Berkeley), Opening lecture of Berkeley's CS162

### 1.3 Playlists and full courses
- [Database Engineering](https://www.youtube.com/playlist?list=PLQnljOFTspQXjD0HOzN7P2tgzu7scWpl2) — Hussein Nasser, Hussein Nasser's database engineering series
- [Backend Engineering (Beginner)](https://www.youtube.com/playlist?list=PLQnljOFTspQUNnO4p00ua_C5mKTfldiYT) — Hussein Nasser, Beginner tier of the backend engineering series
- [Backend Engineering (Intermediate)](https://www.youtube.com/playlist?list=PLQnljOFTspQWGuRmwojJ6LiV0ejm6eOcs) — Hussein Nasser, Intermediate tier of the backend engineering series
- [Backend Engineering (Advanced)](https://www.youtube.com/playlist?list=PLQnljOFTspQUybacGRk1b_p13dgI-SmcZ) — Hussein Nasser, Advanced tier of the backend engineering series
- [PostgreSQL](https://www.youtube.com/playlist?list=PLQnljOFTspQWGrOqslniFlRcwxyY94cjj) — Hussein Nasser, Postgres videos from Hussein Nasser
- [Distributed Systems](https://www.youtube.com/playlist?list=PLQnljOFTspQUVDsQcPnmdbtLUhqODSV1F) — Hussein Nasser, Distributed systems videos from Hussein Nasser
- [Load Balancing](https://www.youtube.com/playlist?list=PLQnljOFTspQWdgYcGXCTkjda8vd2jWJYt) — Hussein Nasser, Load balancing videos from Hussein Nasser
- [Message Queues and PubSub Systems](https://www.youtube.com/playlist?list=PLQnljOFTspQVcumYRWE2w9kVxxIXy_AMo) — Hussein Nasser, Message queue and pub-sub videos from Hussein Nasser
- [Backend Outage Analysis of Large Companies](https://www.youtube.com/playlist?list=PLQnljOFTspQXdkZLiYCCh_5RBP1-T-Rnx) — Hussein Nasser, Outage analyses of large companies' backends
- [CMU Intro to Database Systems (15-445, Fall 2025)](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYMAgsGH-GtY5rJYZ6zjsd5) — CMU Database Group, Fall 2025 lectures of CMU's intro database course
- [CMU Intro to Database Systems (15-445, Fall 2024)](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYDBpQnSymaectKjxCy6BYq) — CMU Database Group, Fall 2024 lectures of the same course
- [CMU Advanced Database Systems (15-721, Spring 2024)](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYa_zX-KeMJui7pcN1rIaIJ) — CMU Database Group, Spring 2024 lectures on modern database system internals
- [CMU Special Topics in Database: Query Optimization (15-799, Spring 2025)](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYCZfIbmEWH7f6MnYqyPwCE) — CMU Database Group, Spring 2025 lectures on query optimization
- [PostgreSQL vs. The World Seminar Series (Spring 2026)](https://www.youtube.com/playlist?list=PLSE8ODhjZXjZEVnVTtgDWw6P3wA_gDwj4) — CMU Database Group, Spring 2026 seminar series on Postgres versus other systems
- [PostgreSQL Database Talks](https://www.youtube.com/playlist?list=PLQlTLlQlOig8) — CMU Database Group, CMU Database Group's PostgreSQL talks
- [CMU Database Seminar](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYaHQP-kZcZSCv3bYWV3ZfD) — CMU Database Group, CMU Database Group's seminar talks
- [PostgreSQL and MySQL Internals](https://www.youtube.com/playlist?list=PLsdq-3Z1EPT1cL2FsCkxLlw-VLqK0GU-F) — Arpit Bhayani, Postgres and MySQL internals videos from Arpit Bhayani
- [Concurrency in Depth](https://www.youtube.com/playlist?list=PLsdq-3Z1EPT3VjDhjMb5yBsgn0wn2-fjp) — Arpit Bhayani, Concurrency videos from Arpit Bhayani
- [Transactions and Concurrency I](https://www.youtube.com/playlist?list=PLzzVuDSjP25R_ZIrC6_E5A2u2NYxu901p) — CS186 Berkeley, CS186 lectures on transactions and concurrency
- [Recovery](https://www.youtube.com/playlist?list=PLzzVuDSjP25SYn9hULcyF4FnKe8mIBfjm) — CS186 Berkeley, CS186 lectures on recovery
- [Apache Kafka 101: Confluent's Flagship Course on Apache Kafka Fundamentals ft. Tim Berglund](https://www.youtube.com/playlist?list=PLf38f5LhQtheK16nwnCYFqH23WUUvZfSb) — Confluent Developer, Confluent's flagship Kafka fundamentals course
- [Apache Kafka Architecture: Kafka's Internal Components and How They Work](https://www.youtube.com/playlist?list=PLa7VYi0yPIH14oEOfwbcE9_gM5lOZ4ICN) — Confluent, Kafka's internal components and how they work
- [Apache Kafka Tutorials: Kafka 101](https://www.youtube.com/playlist?list=PLa7VYi0yPIH0KbnJQcMv5N9iW8HkZHztH) — Confluent, Confluent's Kafka 101 tutorial playlist
- [Design Patterns in Object Oriented Programming](https://www.youtube.com/playlist?list=PLrhzvIcii6GNjpARdnO4ueTUAVR9eMBpc) — Christopher Okhravi, Object-oriented design patterns series
- [Missing Semester IAP 2020](https://www.youtube.com/playlist?list=PLyzOVJj3bHQuloKGG59rS43e29ro7I57J) — Missing Semester (MIT), Lecture videos for MIT's Missing Semester, IAP 2020
- [Missing Semester IAP 2026](https://www.youtube.com/playlist?list=PLyzOVJj3bHQunmnnTXrNbZnBaCA-ieK4L) — Missing Semester (MIT), Lecture videos for MIT's Missing Semester, IAP 2026

### 1.4 Free course sites and interactive labs
- [Backend Developer Roadmap](https://roadmap.sh/backend) — roadmap.sh, Step by step guide to becoming a backend developer (2026)
- [CMU 15-445/645 Intro to Database Systems (Fall 2025)](https://15445.courses.cs.cmu.edu/fall2025/) — CMU, Fall 2025 course site (archived); links to the latest offering
- [CMU 15-445/645 Intro to Database Systems (Fall 2026)](https://15445.courses.cs.cmu.edu/) — CMU, Current offering: storage, indexes, transactions, recovery, query processing
- [CMU 15-721 Advanced Database Systems (Spring 2024)](https://15721.courses.cs.cmu.edu/spring2024/) — CMU, Internals of modern database systems, large-scale analytical focus
- [Carnegie Mellon Database Group](https://db.cs.cmu.edu/) — CMU, Research group on database systems, data management and data-intensive computing
- [CS 186 Introduction to Database Systems](https://cs186berkeley.net/) — UC Berkeley, Fall 2026 course site with a week-to-week content description
- [The Internals of PostgreSQL](https://www.interdb.jp/pg/) — Hironobu Suzuki, Web book on PostgreSQL internals
- [Web Security Academy](https://portswigger.net/web-security) — PortSwigger, Free online web application security training with interactive labs
- [OWASP Top 10](https://owasp.org/projects/top-ten) — OWASP Foundation, Reference standard for the most critical web application security risks
- [Confluent Developer Courses](https://developer.confluent.io/courses/) — Confluent, Kafka and Flink courses; the site navigation labels them Free Courses
- [Apache Kafka 101 course page](https://developer.confluent.io/courses/apache-kafka/events/) — Confluent, Apache Kafka 101 course: 16 lessons, starting with events
- [MongoDB University](https://learn.mongodb.com/) — MongoDB, MongoDB courses; its description says you can start for free
- [Redis University](https://university.redis.io/) _(verify)_ — Redis, Page title reads Flockjay; free access unconfirmed
- [CS50x](https://cs50.harvard.edu/x/) — Harvard, Harvard's introduction to computer science, 2026 edition
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) — Remzi Arpaci-Dusseau, Free book chapters of the operating systems textbook
- [Computer Networking: A Top-Down Approach (9E)](https://gaia.cs.umass.edu/kurose_ross/) — Kurose and Ross, Authors' companion site for the textbook, 9th edition
- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/) — MIT, Course on tool proficiency that classes rarely cover
- [6.1810 Operating System Engineering](https://pdos.csail.mit.edu/6.1810/) — MIT PDOS, Schedule, xv6 labs and the xv6 book
- [CS 162 Operating Systems](https://cs162.org/) — UC Berkeley, Fall 2026 course page with calendar and Pintos docs
- [CS 144 Introduction to Computer Networking](https://cs144.github.io/) — Stanford, Fall 2026 course page with lectures and lab sessions
- [CS:APP3e](https://csapp.cs.cmu.edu/) — Bryant and O'Hallaron, Companion site for the textbook, with student site and web asides
- [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) — DataTalksClub, Free 12-week course on building production-ready data pipelines

### 1.5 Channels
- [Hussein Nasser (@hnasr)](https://www.youtube.com/@hnasr) — ~528K subscribers, Backend, networking and database internals videos
- [CMU Database Group (@CMUDatabaseGroup)](https://www.youtube.com/@CMUDatabaseGroup) — ~93.5K subscribers, Database lectures, seminars and Postgres talks
- [Arpit Bhayani (@AsliEngineering)](https://www.youtube.com/@AsliEngineering) — ~222K subscribers, Arpit Bhayani on system architecture, language internals and distributed databases
- [freeCodeCamp.org (@freecodecamp)](https://www.youtube.com/@freecodecamp) — ~12M subscribers, Free full-length courses on many foundation topics
- [CS50 (@CS50)](https://www.youtube.com/@CS50) — ~2.55M subscribers, CS50 courses, shows and explainers from David J. Malan's team
- [JimKurose (@JimKurose)](https://www.youtube.com/@JimKurose) — ~38.1K subscribers, Networking lectures from the textbook author
- [CS186Berkeley (@CS186Berkeley)](https://www.youtube.com/@CS186Berkeley) — ~13.1K subscribers, Berkeley database lectures
- [Confluent, an IBM Company (@confluent)](https://www.youtube.com/@confluent) — ~96.5K subscribers, Kafka and streaming talks and courses
- [MIT OpenCourseWare (@mitocw)](https://www.youtube.com/@mitocw) — ~6.61M subscribers, MIT OpenCourseWare lectures
- [Missing Semester (@MissingSemester)](https://www.youtube.com/@MissingSemester) — ~125K subscribers, The MIT Missing Semester tooling lectures
- [mCoding (@mCoding)](https://www.youtube.com/@mCoding) — ~249K subscribers, Python programming videos, including async generator cleanup pitfalls
- [ArjanCodes (@ArjanCodes)](https://www.youtube.com/@ArjanCodes) — ~347K subscribers, Videos about programming and software design

## 2. System design

AI and ML system design walkthroughs (ChatGPT, recommendation, moderation) are in section 8.2.

### 2.1 Standout single videos (start here)
- [How to Answer Any System Design Interview (The Delivery Framework)](https://www.youtube.com/watch?v=FkLAEAcQXcc) — Hello Interview, A repeatable structure for the whole interview
- [8 Patterns to Pass Your System Design Interview](https://www.youtube.com/watch?v=Rd_2oviGqnA) — Hello Interview, Reusable patterns that recur across design questions
- [System Design Interview: A Step-By-Step Guide](https://www.youtube.com/watch?v=i7twT3x5yv8) — ByteByteGo, Step-by-step method for any design prompt
- [System Design Interview - Step By Step Guide](https://www.youtube.com/watch?v=bUHFg8CZFws) — System Design Interview, A second step-by-step method, different style
- [System Design Primer: How to Start With Distributed Systems?](https://www.youtube.com/watch?v=SqcXvc3ZmRU) — Gaurav Sen, Orientation to distributed systems vocabulary and trade-offs
- [20 System Design Concepts Explained in 10 Minutes](https://www.youtube.com/watch?v=i53Gi_K3o7I) — NeetCode, Fast tour of the standard building blocks
- [Latency Numbers Programmer Should Know: Crash Course System Design #1](https://www.youtube.com/watch?v=FqR5vESuKe0) — ByteByteGo, Latency orders of magnitude for estimating designs
- [Back-Of-The-Envelope Estimation / Capacity Planning](https://www.youtube.com/watch?v=UC5xf8FbdJc) — ByteByteGo, Estimation method for sizing a system
- [Distributed Transactions Explained: 2 Phase Commit vs Saga Pattern](https://www.youtube.com/watch?v=DOFflggE_0Q) — Hello Interview, When to pick two-phase commit or sagas
- [DB Indexing in System Design Interviews: B-tree, Geospatial, Inverted Index](https://www.youtube.com/watch?v=BHCSL_ZifI0) — Hello Interview, Which index type fits which access pattern
- [CAP Theorem in System Design Interviews](https://www.youtube.com/watch?v=VdrEq0cODu4) — Hello Interview, CAP framed the way interviewers use it
- [Senior System Design Mock Interview: Design an E-commerce Platform](https://www.youtube.com/watch?v=RuGY_1pap74) — Hello Interview, Senior-level mock for calibrating depth
- [System Design Concepts Course and Interview Prep](https://www.youtube.com/watch?v=F2FmTdLtb_4) — freeCodeCamp, Long-form course over the standard concept set

### 2.2 More single videos by topic

**Interview strategy**

- [How to Crack Any System Design Interview](https://www.youtube.com/watch?v=o-k7h2G3Gco) — ByteByteGo, General approach to system design interviews
- [System Design Interview: BIGGEST Mistakes to Avoid](https://www.youtube.com/watch?v=OvufRkoD-D0) — ByteByteGo, Common candidate mistakes and how to avoid them
- [How to Answer System Design Interview Questions (Complete Guide)](https://www.youtube.com/watch?v=L9TfZdODuFQ) — Aced (formerly Exponent), Complete guide to structuring an answer
- [System Design Was HARD, Until You Knew the Trade-Offs (Part 1)](https://www.youtube.com/watch?v=1nENigGr-a0) — ByteByteGo, Trade-off vocabulary for design discussions
- [System Design Was HARD, Until You Knew the Trade-Offs (Part 2)](https://www.youtube.com/watch?v=2g1G8Jr88xU) — ByteByteGo, Second set of common trade-offs

**Core concepts and building blocks**

- [7 System Design Concepts Explained in 10 Minutes](https://www.youtube.com/watch?v=Qd9tJ3H_hPE) — ByteByteGo, Seven building blocks in one sitting
- [20 System Design Concepts You Must Know (Final Part)](https://www.youtube.com/watch?v=uq-JpclPQV4) — ByteByteGo, Closing part of the 20-concept series
- [System Design Basics: Horizontal vs. Vertical Scaling](https://www.youtube.com/watch?v=xpDnVSmNFX0) — Gaurav Sen, Scaling out versus scaling up
- [What Is Load Balancing?](https://www.youtube.com/watch?v=K0Ta65OqQkY) — Gaurav Sen, Load balancing concepts for system design
- [8 Most Important Tips for Designing Fault-Tolerant Systems](https://www.youtube.com/watch?v=3Lis4w4_bBc) — ByteByteGo, Eight practical fault-tolerance tips
- [Cache Systems Every Developer Should Know](https://www.youtube.com/watch?v=dGAgxozNWFE) — ByteByteGo, Overview of caching systems
- [Top 5 Most Used Architecture Patterns](https://www.youtube.com/watch?v=f6zXyq4VPP8) — ByteByteGo, Five commonly used architecture patterns
- [What Are Microservices Really All About? (And When Not To Use It)](https://www.youtube.com/watch?v=lTAcCNbJ7KE) — ByteByteGo, Microservices basics, and when not to use them
- [Top 7 Most-Used Distributed System Patterns](https://www.youtube.com/watch?v=nH4qjmP2KEE) — ByteByteGo, Seven commonly used distributed system patterns
- [Networking Essentials for System Design Interviews](https://www.youtube.com/watch?v=SHkbPm1Wrno) — Hello Interview, Networking concepts that come up in design rounds
- [Kafka vs RabbitMQ](https://www.youtube.com/watch?v=1HOVtQ-_fcE) — Hello Interview, Kafka versus RabbitMQ trade-offs

**Consistency, replication, sharding and algorithms**

- [CAP Theorem Simplified](https://www.youtube.com/watch?v=BHqjEjzAicA) — ByteByteGo, Short CAP refresher
- [Data Consistency and Tradeoffs in Distributed Systems](https://www.youtube.com/watch?v=m4q7VkgDWrM) — Gaurav Sen, Consistency options and what each costs
- [Distributed Consensus and Data Replication Strategies on the Server](https://www.youtube.com/watch?v=GeGxgmPTe4c) — Gaurav Sen, Consensus and replication approaches compared
- [What Is Database Sharding?](https://www.youtube.com/watch?v=5faMjKuB9bc) — Gaurav Sen, Why and how to shard
- [Consistent Hashing: Easy Explanation for System Design Interviews](https://www.youtube.com/watch?v=vccwdhfqIrI) — Hello Interview, Consistent hashing in interview framing
- [What Is Consistent Hashing and Where Is It Used?](https://www.youtube.com/watch?v=zaRkONvyGr8) — Gaurav Sen, Intuition and real uses of consistent hashing
- [Consistent Hashing (Algorithms You Should Know #1)](https://www.youtube.com/watch?v=UF9Iqmg94tk) — ByteByteGo, ByteByteGo's consistent hashing explainer
- [Bloom Filters (Algorithms You Should Know #2)](https://www.youtube.com/watch?v=V3pzxngeLqw) — ByteByteGo, Bloom filters with real-world examples
- [Designing a Location Database: QuadTrees and Hilbert Curves](https://www.youtube.com/watch?v=OcUKFIjhKu0) — Gaurav Sen, Spatial indexing for location services

**Technology deep dives**

- [Kafka System Design Deep Dive](https://www.youtube.com/watch?v=DU8o-OTeoCc) — Hello Interview, Kafka deep dive for design interviews
- [Redis Deep Dive](https://www.youtube.com/watch?v=fmT5nlEkl3U) — Hello Interview, Redis deep dive for design interviews
- [DynamoDB Deep Dive](https://www.youtube.com/watch?v=2X2SO3Y-af8) — Hello Interview, DynamoDB deep dive for design interviews
- [Elasticsearch Deep Dive for System Design Interviews](https://www.youtube.com/watch?v=PuZvF2EyfBM) — Hello Interview, Elasticsearch deep dive for design interviews
- [Durable Execution (Temporal and Inngest)](https://www.youtube.com/watch?v=GT9k8OSjzX8) — Jordan has no life, How durable execution engines like Temporal work
- [Introduction to Vector Search](https://www.youtube.com/watch?v=uiXi_-1JlZk) [AI] — Jordan has no life, Vector search basics for system design
- [Spanner: The Perfect Database?](https://www.youtube.com/watch?v=BNK_JMYoPyc) — Jordan has no life, Spanner's design choices and trade-offs
- [Facebook Memcache: The Need for Speed](https://www.youtube.com/watch?v=Y8StDey3_6Q) — Jordan has no life, Deep dive on Facebook's memcache architecture
- [Scaling Memcache at Facebook](https://www.youtube.com/watch?v=uS8f5SSYDck) — Gaurav Sen, Another explainer on Facebook's memcache scaling

**Worked designs: Hello Interview walkthroughs**

- [Beginner System Design Interview: Design Bitly](https://www.youtube.com/watch?v=iUU4O1sWtJA) — Hello Interview, Beginner-friendly URL shortener walkthrough
- [Design Uber: System Design Interview Breakdown](https://www.youtube.com/watch?v=lsKU38RKQSo) — Hello Interview, Ride-hailing design walkthrough
- [System Design Interview: Design Ticketmaster](https://www.youtube.com/watch?v=fhdPyoO6aXI) — Hello Interview, Ticket booking design walkthrough
- [Design Dropbox or Google Drive: System Design Interview](https://www.youtube.com/watch?v=_UZ1ngy-kOI) — Hello Interview, Dropbox and Google Drive design walkthrough
- [Design WhatsApp: System Design Interview](https://www.youtube.com/watch?v=cr6p0n0N-VA) — Hello Interview, Chat messaging design walkthrough
- [Design a Distributed Rate Limiter: System Design Breakdown](https://www.youtube.com/watch?v=MIJFyUPG4Z4) — Hello Interview, Distributed rate limiter walkthrough
- [System Design Interview Walkthrough: Design Twitter](https://www.youtube.com/watch?v=Nfa-uUHuFHg) — Hello Interview, Twitter timeline design walkthrough
- [System Design Interview: Design YouTube](https://www.youtube.com/watch?v=IUrQ5_g3XKs) — Hello Interview, YouTube design walkthrough
- [Design an Ad Click Aggregator: System Design Interview](https://www.youtube.com/watch?v=Zcv_899yqhI) — Hello Interview, Streaming aggregation design
- [Design a Web Crawler: System Design Interview](https://www.youtube.com/watch?v=krsuaUp__pM) — Hello Interview, Web crawler design walkthrough

**Worked designs: other channels**

- [How Does a URL Shortener Work?](https://www.youtube.com/watch?v=HHUi8F_qAXM) — ByteByteGo, URL shortener design basics
- [Rate Limiter System Design: Token Bucket, Leaky Bucket, Scaling](https://www.youtube.com/watch?v=YXkOdWBwqaA) — ByteByteGo, Rate limiting algorithms and scaling
- [FAANG System Design Interview: Design a Chat System](https://www.youtube.com/watch?v=okrR1KXNLtA) — ByteByteGo, Chat system for WhatsApp-style apps
- [System Design: Design YouTube](https://www.youtube.com/watch?v=jWRW2xGMqSw) — ByteByteGo, Video platform design, short version
- [Design a Web Crawler: FAANG Interview Question](https://www.youtube.com/watch?v=6u25GckPhLU) — ByteByteGo, Crawler design walkthrough
- [FAANG System Design Interview: Design a Location Based Service](https://www.youtube.com/watch?v=M4lR_Va97cQ) — ByteByteGo, Yelp or Google Places style design
- [System Design Interview: Top K Problem (Heavy Hitters)](https://www.youtube.com/watch?v=kx-XDoPjoHw) — System Design Interview, Streaming top-K counting
- [System Design Interview: Distributed Cache](https://www.youtube.com/watch?v=iuqZvajTOyA) — System Design Interview, Distributed cache design walkthrough
- [System Design Interview: Rate Limiting (Local and Distributed)](https://www.youtube.com/watch?v=FU4WlwfS3G0) — System Design Interview, Local and distributed rate limiting
- [System Design Interview: Notification Service](https://www.youtube.com/watch?v=bBTPZ9NdSk8) — System Design Interview, Notification service design walkthrough
- [System Design Interview: Distributed Message Queue](https://www.youtube.com/watch?v=iJLL-KPqBpM) — System Design Interview, Distributed message queue design walkthrough
- [Design YouTube: System Design Interview](https://www.youtube.com/watch?v=jPKTo1iGQiE) — NeetCode, Video platform walkthrough
- [Design Google Docs: System Design Interview](https://www.youtube.com/watch?v=9JKBlkwg0yM) — NeetCodeIO, Collaborative editing design
- [Design a URL Shortener (TinyURL, Bit.ly)](https://www.youtube.com/watch?v=xFeWVugaouk) — Jordan has no life, URL shortener in the Systems Design 3.0 series
- [WhatsApp System Design: Chat Messaging Systems for Interviews](https://www.youtube.com/watch?v=vvhC64hQZMk) — Gaurav Sen, Chat messaging design

**Real-world architectures**

- [How Google Manages 2 Billion Lines of Code in a Single Repository](https://www.youtube.com/watch?v=l6oPw2prTXE) — Arpit Bhayani, Monorepo scale and tooling at Google
- [Live Streaming at World-Record Scale (Ashutosh Agrawal, ex-Hotstar)](https://www.youtube.com/watch?v=qXJ3S3T3xJY) — The Pragmatic Engineer, 32 million concurrent viewers, how it was built

**Mock interviews (non-AI)**

- [System Design Mock Interview: Design a Rate Limiter](https://www.youtube.com/watch?v=SgWb6tWx3S8) — Aced (formerly Exponent), Mock with a Meta engineering manager
- [Two Ex-Google System Design Experts Compete (Part 1)](https://www.youtube.com/watch?v=Zi0pPkiFemE) — interviewing.io, Two experts design the same system, then compare

### 2.3 Playlists and full courses
- [System Design Walkthroughs](https://www.youtube.com/playlist?list=PL5q3E8eRUieWtYLmRU3z94-vGRcwKr9tM) — Hello Interview, Hello Interview's worked design problems
- [Deep Dives](https://www.youtube.com/playlist?list=PL5q3E8eRUieUHnsz0rh0W6AzwdVJBwEK6) — Hello Interview, Technology and concept deep dives
- [Basics](https://www.youtube.com/playlist?list=PL5q3E8eRUieVFeK1oLahJ8KONkAxDpqk2) — Hello Interview, Delivery framework, patterns, message queues and Kafka vs RabbitMQ
- [Mock Interviews](https://www.youtube.com/playlist?list=PL5q3E8eRUieVY17pmb27YdiuxABm0mB9t) — Hello Interview, Mocks including senior e-commerce and online auction
- [Low-Level Design Breakdowns](https://www.youtube.com/playlist?list=PL5q3E8eRUieUQCl6CAF4AlOZnmICKmAec) — Hello Interview, Object-oriented and low-level design breakdowns
- [System Design In the Wild](https://www.youtube.com/playlist?list=PLd4xFIe2glwQ) — Hello Interview, Real-company case studies, for example Shopify's Redis to MySQL move
- [System Design Interview](https://www.youtube.com/playlist?list=PLCRMIe5FDPseVvwzRiCQBmNOVUIZSSkP8) — ByteByteGo, ByteByteGo's interview walkthrough series
- [System Design Fundamentals](https://www.youtube.com/playlist?list=PLCRMIe5FDPsd0gVs500xeOewfySTsmEjf) — ByteByteGo, Crash Course System Design series on core concepts
- [System Design Playlist](https://www.youtube.com/playlist?list=PLMCXHnjXnTnvo6alSjVkgxV-VH6EPyvoX) — Gaurav Sen, Gaurav Sen's core system design series
- [Low Level Design](https://www.youtube.com/playlist?list=PLMCXHnjXnTnvQVh7WsgZ8SurU1O2v_UM7) — Gaurav Sen, Low-level design mocks (cache, chess, inventory)
- [Systems Design Questions 3.0](https://www.youtube.com/playlist?list=PLjTveVh7FakLGZ36GbWAk_DMf_0xBZpGv) — Jordan has no life, Jordan's third-generation design question series
- [Deep Dives](https://www.youtube.com/playlist?list=PLjTveVh7FakK3c6rb-1-_KO4k8r3--8CU) — Jordan has no life, Iggy vs Kafka, durable execution, vector search
- [System Design](https://www.youtube.com/playlist?list=PLsdq-3Z1EPT27BuTnJ_trF7BsaTpYLqst) — Arpit Bhayani, Arpit's system design series
- [Research Paper Dissections](https://www.youtube.com/playlist?list=PLsdq-3Z1EPT2XEJ0AmF02LBK1RFNd-jK8) — Arpit Bhayani, Walkthroughs of systems papers
- [Engineering Blogs Dissections](https://www.youtube.com/playlist?list=PLsdq-3Z1EPT0RrDebPvBNlmuXDfT6Qs2T) — Arpit Bhayani, Walkthroughs of company engineering blog posts
- [System Design](https://www.youtube.com/playlist?list=PLot-Xpze53le35rQuIbRET3YwEtrcJfdt) — NeetCode, Twitter, YouTube and a production app anatomy
- [System Design Interview](https://www.youtube.com/playlist?list=PLQpVsaqBj4RL9mw5IMNKYWccqKMUGBEaM) — NeetCodeIO, Newer NeetCode interview-style designs
- [System Design](https://www.youtube.com/playlist?list=PLQpVsaqBj4RLFfvGzdJs5PZnQy77YMoQL) — NeetCodeIO, NeetCode's system design set
- [Crash Courses](https://www.youtube.com/playlist?list=PLQpVsaqBj4RI5JlYgN5Pi9AfLhGJbkskW) — NeetCodeIO, NeetCode's short crash courses
- [System Designs](https://www.youtube.com/playlist?list=PLQnljOFTspQXSevtRqvMNycWfHM7cXc3d) — Hussein Nasser, System design discussions from a backend specialist
- [System Design 101](https://www.youtube.com/playlist?list=PL2We04F3Y_42gZom7191PoUZWOrK-LUrG) — KodeKloud, Beginner series from KodeKloud
- [System Design Course: APIs, Databases, Caching, CDNs, Load Balancing and Production Infra](https://www.youtube.com/watch?v=C842vFY5kRo) — freeCodeCamp, Course covering the stack end to end
- [System Design for Beginners Course](https://www.youtube.com/watch?v=m8Icp_Cid5o) — freeCodeCamp, Beginner course from freeCodeCamp
- [System Design for Beginners (2026)](https://www.youtube.com/watch?v=SE2KF-vxvS0) — KodeKloud, Beginner course, current edition

### 2.4 Free course sites and references
- [System Design in a Hurry](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction) — Hello Interview, Written course; lock-icon Premium extras are optional, per the page
- [The System Design Primer](https://github.com/donnemartin/system-design-primer) — Donne Martin, Open-source primer on large-scale design
- [Amazon Builders' Library](https://aws.amazon.com/builders-library/) — AWS, Amazon engineers on real design practices
- [Numbers Every Programmer Should Know By Year](https://colin-scott.github.io/personal_website/research/interactive_latency.html) — Colin Scott, Interactive latency numbers by year
- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) — Jeff Dean and Luiz Barroso, Why tail latency dominates large fan-out systems

### 2.5 Channels
- [Hello Interview (@hello_interview)](https://www.youtube.com/@hello_interview) — ~281K subscribers, Interview prep for software engineers: system design, behavioral and ML design
- [ByteByteGo (@ByteByteGo)](https://www.youtube.com/@ByteByteGo) — ~1.44M subscribers, Animated system design explainers and the crash-course series
- [Gaurav Sen (@gkcs)](https://www.youtube.com/@gkcs) — ~769K subscribers, Gaurav Sen on system design, algorithms, data structures and AI
- [System Design Interview (@SystemDesignInterview)](https://www.youtube.com/@SystemDesignInterview) — ~116K subscribers, Interview-style designs for caches, queues and rate limiters
- [Jordan has no life (@jordanhasnolife5163)](https://www.youtube.com/@jordanhasnolife5163) — ~131K subscribers, Long-form system design and distributed systems deep dives

## 3. Distributed systems

### 3.1 Standout single videos (start here)
- [Lecture 1: Introduction](https://www.youtube.com/watch?v=cQP8WApzIQQ) — MIT 6.824: Distributed Systems, Opening lecture of the Spring 2020 course
- [Lecture 6: Fault Tolerance: Raft (1)](https://www.youtube.com/watch?v=64Zp3tzNbpE) — MIT 6.824: Distributed Systems, First of the Raft lectures in the course
- [Designing for Understandability: The Raft Consensus Algorithm](https://www.youtube.com/watch?v=vYp4LYbnnW8) — John Ousterhout (CS at Illinois, on Diego Ongaro's channel), Raft's design rationale from a co-author
- [Paxos vs Raft: Have We Reached Consensus on Distributed Consensus?](https://www.youtube.com/watch?v=0K6kt39wyH0) — Heidi Howard (Hydra), Compares the two consensus families
- [Turning the Database Inside Out with Apache Samza](https://www.youtube.com/watch?v=fU9hR3kiOK0) — Martin Kleppmann (Strange Loop), Log-centric view of databases and streams
- [Transactions: Myths, Surprises and Opportunities](https://www.youtube.com/watch?v=5ZjhNTM8XU8) — Martin Kleppmann (Strange Loop), What transaction isolation does and does not guarantee
- [Designing Data-intensive Applications with Martin Kleppmann](https://www.youtube.com/watch?v=SVOrURyOu_U) — The Pragmatic Engineer, Interview with the DDIA author
- [Distributed Systems 8.2: Google's Spanner](https://www.youtube.com/watch?v=oeycOVX70aE) — Martin Kleppmann, Spanner lecture from the Cambridge course
- [Jepsen II: Linearizable Boogaloo](https://www.youtube.com/watch?v=QdkS6ZjeR7Q) — Kyle Kingsbury (Strange Loop), Testing databases against consistency claims
- [Jepsen 15: What Even Are Transactions?](https://www.youtube.com/watch?v=ecZp6cWhDjg) — Kyle Kingsbury (TigerBeetle), What transactions mean, per Jepsen's testing
- [Black-box Isolation Checking with Elle](https://www.youtube.com/watch?v=OPJ_IcdSqig) — Kyle Kingsbury (CMU Database Group), How Elle detects isolation anomalies
- [Lamport TLA+ Course, Lecture 1: Introduction to TLA+](https://www.youtube.com/watch?v=p54W-XOIEF8) — Leslie Lamport, Start of the TLA+ specification video course
- [Thinking Above the Code](https://www.youtube.com/watch?v=-4Yp3j_jk8Q) — Leslie Lamport (Microsoft Research), Why specify before coding

### 3.2 More single videos by topic

**Fundamentals and failure**

- [Distributed Systems in One Lesson](https://www.youtube.com/watch?v=Y6Ev8GIlbxc) — Tim Berglund (Devoxx Poland), One-hour overview of the core ideas
- [Four Distributed Systems Architectural Patterns](https://www.youtube.com/watch?v=BO761Fj6HH8) — Tim Berglund (Devoxx Poland), Four recurring distributed architecture patterns
- [Jepsen 9: A Fsyncing Feeling](https://www.youtube.com/watch?v=tRc0O9VgzB0) — Kyle Kingsbury (GOTO 2018), A Jepsen talk on database correctness failures

**CRDTs and local-first**

- [CRDTs and the Quest for Distributed Consistency](https://www.youtube.com/watch?v=B5NULPSiOGw) — Martin Kleppmann (QCon, on InfoQ), CRDTs as a route to eventual consistency
- [CRDTs: The Hard Parts](https://www.youtube.com/watch?v=x7drE24geUw) — Martin Kleppmann, Where CRDT designs get difficult
- [New Algorithms for Collaborative Text Editing](https://www.youtube.com/watch?v=Mr0a5KyD6BU) — Martin Kleppmann (Strange Loop 2023), Newer algorithms for concurrent text editing
- [The Past, Present, and Future of Local-First](https://www.youtube.com/watch?v=NMq0vncHJvU) — Martin Kleppmann (Local-First Conf), Local-first software history and open problems

**How real systems are built (AWS, Meta, CMU)**

- [Amazon DynamoDB Deep Dive: Advanced Design Patterns (re:Invent 2018)](https://www.youtube.com/watch?v=HaEPXoXVf2k) — Amazon Web Services, DynamoDB modeling patterns, older edition
- [Dive Deep into Amazon DynamoDB (re:Invent 2025)](https://www.youtube.com/watch?v=B05YpQ089w8) — AWS Events, Latest DynamoDB deep dive
- [Dive Deep on Amazon S3 (re:Invent 2024)](https://www.youtube.com/watch?v=NXehLy7IiPM) — AWS Events, S3 deep dive from AWS
- [Deep Dive on Amazon S3 (re:Invent 2025)](https://www.youtube.com/watch?v=S4swTRi1i0w) — AWS Events, Newer S3 deep dive
- [Deep Dive into Amazon Aurora and Its Innovations (re:Invent 2024)](https://www.youtube.com/watch?v=kVVdHezNTpw) — AWS Events, Aurora architecture deep dive
- [Deep Dive into Amazon Aurora DSQL and Its Architecture (re:Invent 2024)](https://www.youtube.com/watch?v=huGmR_mi5dQ) — AWS Events, Aurora DSQL architecture deep dive
- [Transactions and Coordination in Amazon Aurora DSQL](https://www.youtube.com/watch?v=rLjK64J8ev4) — CMU Database Group, How DSQL handles transactions and coordination
- [Millions of Tiny Databases (NSDI 2020)](https://www.youtube.com/watch?v=ZO9AxJTlgsU) — USENIX, NSDI paper talk on running very many small databases
- [Facebook and memcached](https://www.youtube.com/watch?v=UH7wkvcf0ys) — Meta Developers, Facebook tech talk on its memcached deployment

### 3.3 Playlists and full courses
- [MIT 6.824 Distributed Systems (Spring 2020)](https://www.youtube.com/playlist?list=PLrw6a1wE39_tb2fErI4-WkMbsvGQk9_UB) — MIT 6.824: Distributed Systems, Full Spring 2020 lecture series
- [Distributed Systems lecture series (Cambridge)](https://www.youtube.com/playlist?list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB) — Martin Kleppmann, Cambridge course, pairs with the notes PDF
- [OSDI '25](https://www.youtube.com/playlist?list=PLbRoZ5Rrl5ldgLWhge-mHG95001gKFhtw) — USENIX, Operating systems design and implementation talks
- [NSDI '25](https://www.youtube.com/playlist?list=PLbRoZ5Rrl5ldg7vbAXVzYHcvROJNC2BDi) — USENIX, Networked systems design talks
- [FAST '25](https://www.youtube.com/playlist?list=PLbRoZ5Rrl5lfxphS1YbR2eHQLMj_pdvcN) — USENIX, File and storage technologies talks
- [FAST '26](https://www.youtube.com/playlist?list=PLbRoZ5Rrl5ld5WyFj_doGpwf5jevliyHc) — USENIX, Newest storage conference talks
- [USENIX ATC '25](https://www.youtube.com/playlist?list=PLbRoZ5Rrl5lddtu72yA6-7BPc46TDd25Q) — USENIX, Annual technical conference talks
- [USENIX Security '25 (Paper Presentations)](https://www.youtube.com/playlist?list=PLbRoZ5Rrl5ldYBeWL_T1Ei3uefAy1VtNB) — USENIX, Security research talks

### 3.4 Free course sites and references
- [MIT 6.5840 (formerly 6.824) Distributed Systems](https://pdos.csail.mit.edu/6.824/) — MIT, Course schedule, labs and notes
- [Concurrent and Distributed Systems (2021-22)](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/) — University of Cambridge, Course page with lecture recordings
- [Distributed Systems lecture notes (PDF)](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf) — Martin Kleppmann, Written companion to the Cambridge lectures
- [The Raft Consensus Algorithm](https://raft.github.io/) — Raft authors, Paper, visualization and implementations
- [Raft Visualization (The Secret Lives of Data)](http://thesecretlivesofdata.com/raft/) — Ben Johnson, Animated Raft walkthrough
- [Consistency Models](https://jepsen.io/consistency) — Jepsen, Map of consistency models and how they relate
- [Jepsen Analyses](https://jepsen.io/analyses) — Jepsen, Reports on real databases' correctness claims
- [The TLA+ Video Course](https://lamport.azurewebsites.net/video/videos.html) — Leslie Lamport, Hosting page for the full TLA+ lecture series

### 3.5 Channels
- [MIT 6.824: Distributed Systems (@6.824)](https://www.youtube.com/@6.824) — ~58.8K subscribers, Channel carrying the MIT 6.824 Spring 2020 lecture videos
- [PapersWeLove (@PapersWeLove)](https://www.youtube.com/@PapersWeLove) — ~23.5K subscribers, Talks on computer science papers
- [USENIX (@UsenixOrg)](https://www.youtube.com/@UsenixOrg) — ~43.1K subscribers, Systems conference talks (OSDI, NSDI, FAST, SREcon)
- [AWS Events (@AWSEventsChannel)](https://www.youtube.com/@AWSEventsChannel) — ~187K subscribers, re:Invent and AWS deep-dive sessions

## 4. Classic talks and engineering craft

### 4.1 Standout single videos (start here)
- [Simple Made Easy](https://www.youtube.com/watch?v=SxdOUGdseq4) — Rich Hickey (Strange Loop 2011), Simple versus easy as a design vocabulary
- [The Mess We're In](https://www.youtube.com/watch?v=lKXe3HUG2l4) — Joe Armstrong (Strange Loop), Software complexity from an Erlang co-inventor
- [Systems That Run Forever, Self-Heal and Scale](https://www.youtube.com/watch?v=cNICGEwmXLU) — Joe Armstrong (Strange Loop 2013), Fault-tolerant design lessons from Erlang
- [Go Concurrency Patterns](https://www.youtube.com/watch?v=f6kdp27TYZs) — Rob Pike (Google I/O 2012), Goroutines and channels in practice
- [The Philosophy of Software Design](https://www.youtube.com/watch?v=lz451zUlF-k) — John Ousterhout (The Pragmatic Engineer), Complexity and deep modules from the author
- [TDD, Where Did It All Go Wrong](https://www.youtube.com/watch?v=EZ05e7EMOLM) — Ian Cooper (DevTernity), Argues tests should target behaviors, not classes
- [Building Software Systems at Google and Lessons Learned](https://www.youtube.com/watch?v=modXC5IWTJI) — Jeff Dean (Stanford), Google's infrastructure and lessons, 2010 talk
- [What the Heck Is the Event Loop Anyway?](https://www.youtube.com/watch?v=8aGhZQkoFbQ) — Philip Roberts (JSConf EU), Visual explanation of the JavaScript event loop

### 4.2 More single videos by topic

**Simplicity, design and idiomatic code**

- [The Value of Values](https://www.youtube.com/watch?v=-6BsiVyC1kM) — Rich Hickey (InfoQ), Immutable values as a design principle
- [Beyond PEP 8: Best Practices for Beautiful Intelligible Code](https://www.youtube.com/watch?v=wf-BqAjZb8M) _(page-verified only; embedding disabled)_ — Raymond Hettinger (PyCon 2015), Python style beyond the formatting rules
- [Transforming Code into Beautiful, Idiomatic Python](https://www.youtube.com/watch?v=OSGv2VnC0go) — Raymond Hettinger (Next Day Video), Refactoring Python into idiomatic forms

**Architecture and domain modeling**

- [Microservices](https://www.youtube.com/watch?v=wgdBVIX9ifA) — Martin Fowler (GOTO 2014), Fowler's definition and trade-offs of microservices
- [When To Use Microservices (And When Not To!)](https://www.youtube.com/watch?v=GBTdnfD6s5Q) — Sam Newman and Martin Fowler (GOTO 2020), A balanced look at microservice adoption
- [Monolith Decomposition Patterns](https://www.youtube.com/watch?v=9I9GdSQ1bbM) — Sam Newman (GOTO 2019), Patterns for splitting a monolith
- [The Many Meanings of Event-Driven Architecture](https://www.youtube.com/watch?v=STKCRSUsyP0) — Martin Fowler (GOTO 2017), Fowler's breakdown of what event-driven can mean
- [Event Sourcing](https://www.youtube.com/watch?v=ck7t592bvBg) — Martin Fowler (YOW! 2016), Event sourcing explained by Fowler
- [Event Sourcing](https://www.youtube.com/watch?v=8JKjvY4etTY) — Greg Young (GOTO 2014), Event sourcing from Greg Young
- [A Decade of DDD, CQRS, Event Sourcing](https://www.youtube.com/watch?v=LDW0QWie21s) — Greg Young (DDD Europe), Lessons from ten years of applying these patterns
- [What Is DDD?](https://www.youtube.com/watch?v=pMuiVlnGqjk) — Eric Evans (DDD Europe 2019), Domain-driven design from its originator
- [Bounded Contexts](https://www.youtube.com/watch?v=am-HXycfalo) — Eric Evans (DDD Europe 2020), Bounded contexts from the DDD author

**Resilience and chaos engineering**

- [Mastering Chaos: A Netflix Guide to Microservices](https://www.youtube.com/watch?v=CZ3wIuvmHeM) — InfoQ (QCon), Netflix's approach to microservice resilience
- [Chaos and Intuition Engineering at Netflix](https://www.youtube.com/watch?v=Q4nniyAarbs) — Casey Rosenthal (GOTO 2016), Chaos experiments from Netflix's chaos team

**Concurrency in practice**

- [Python Concurrency From the Ground Up: LIVE!](https://www.youtube.com/watch?v=MCs5OvhV9S4) _(page-verified only; embedding disabled)_ — David Beazley (PyCon 2015), Live-coded concurrency from scratch
- [Fear and Awaiting in Async](https://www.youtube.com/watch?v=E-1Y4kSsAFc) _(page-verified only; embedding disabled)_ — David Beazley (PyOhio, Next Day Video), Live exploration of Python coroutines and async

**Jeff Dean on AI**

- [The 1% Rule for Building in AI](https://www.youtube.com/watch?v=CxXgV54KzpQ) [AI] — Jeff Dean (Y Combinator), Jeff Dean on how to approach building in AI
- [Distinguished Colloquium: Jeff Dean, February 10, 2026](https://www.youtube.com/watch?v=UTTeXZrpMR0) [AI] — Jeff Dean (Princeton), Important trends in AI and where they lead

### 4.3 Free references
- [Concurrency Is Not Parallelism](https://go.dev/blog/waza-talk) — Rob Pike (go.dev), Official write-up and slides of the Waza talk

### 4.4 Channels
- [Strange Loop Conference (@StrangeLoopConf)](https://www.youtube.com/@StrangeLoopConf) — ~88.3K subscribers, Videos from the Strange Loop conference in St. Louis
- [GOTO Conferences (@GOTO-)](https://www.youtube.com/@GOTO-) — ~1.05M subscribers, GOTO conference talks from Fowler, Newman, Young and others
- [InfoQ (@InfoQ)](https://www.youtube.com/@InfoQ) — ~234K subscribers, QCon talks on architecture and engineering practice

## 5. DevOps, Kubernetes, Docker, observability and SRE

### 5.1 Standout single videos (start here)
- [Docker Tutorial for Beginners [FULL COURSE in 3 Hours]](https://www.youtube.com/watch?v=3c-iBn73dDE) — TechWorld with Nana, Full Docker course in a single video
- [Kubernetes Tutorial for Beginners [FULL COURSE in 4 Hours]](https://www.youtube.com/watch?v=X48VuDVv0do) — TechWorld with Nana, Full Kubernetes course in a single video
- [Kubernetes Explained in 6 Minutes (k8s Architecture)](https://www.youtube.com/watch?v=TlHvYWVUZyc) — ByteByteGo, Cluster architecture overview in six minutes
- [Kubernetes for SysAdmins](https://www.youtube.com/watch?v=HlAXp0-M6SY) — Kelsey Hightower (PuppetConf 2016, on Perforce Puppet), Kubernetes overview and demo for operations engineers
- [Containers From Scratch](https://www.youtube.com/watch?v=8fi7uSYlOdc) — Liz Rice (GOTO Amsterdam 2018), Live-coded container showing namespaces and cgroups
- [Cgroups, namespaces, and beyond: what are containers made from?](https://www.youtube.com/watch?v=sK5i-N34im8) — Jérôme Petazzoni (on Docker's channel), Kernel features behind containers, with a demo
- [CI/CD Explained in 5 Minutes](https://www.youtube.com/watch?v=ddDJxFnv-qs) — TechWorld with Nana, Five-minute CI/CD overview
- [The Art of SLOs (Service Level Objectives)](https://www.youtube.com/watch?v=E3ReKuJ8ewA) — Riccardo Carlesso (Google Cloud Tech), SLOs, SLIs and choosing reliability targets
- [Keys to SRE (SREcon14)](https://www.youtube.com/watch?v=n4Wf14e2jxQ) — Ben Treynor (on USENIX), Talk by the founder of Google's SRE team
- [Distributed Tracing Explained: OpenTelemetry & Jaeger Tutorial](https://www.youtube.com/watch?v=Oa-zqv-EBpw) — DevOps & AI Toolkit, Why averages hide slow requests, and how tracing helps
- [A Beginner's Guide to eBPF Programming](https://www.youtube.com/watch?v=lrSExTfS-iQ) — Liz Rice (on eBPF & Cilium Community), How to start writing eBPF programs

### 5.2 More single videos by topic

**Docker and containers**

- [Docker Crash Course for Absolute Beginners [NEW]](https://www.youtube.com/watch?v=pg19Z8LL06w) — TechWorld with Nana, Crash-course version of the Docker material
- [Learn Docker in 2 Hours - A Full Tutorial (2025)](https://www.youtube.com/watch?v=zJ6WbK9zFpI) — KodeKloud, Two-hour Docker tutorial, 2025 edition
- [Learn Docker - Full DevOps Course for Deploying Containerized Apps](https://www.youtube.com/watch?v=rjjES5IsPdg) — freeCodeCamp.org, Docker course focused on deploying containerized apps
- [Docker Tutorial for Beginners - A Full DevOps Course on How to Run Applications in Containers](https://www.youtube.com/watch?v=fqMOX6JJhGo) — freeCodeCamp.org, Full course on running applications in containers
- [Docker Containers and Kubernetes Fundamentals - Full Hands-On Course](https://www.youtube.com/watch?v=kTp5xUtcalw) — freeCodeCamp.org, Hands-on Docker plus Kubernetes fundamentals
- [How Docker Works - Intro to Namespaces](https://www.youtube.com/watch?v=-YnMr1lj4Z8) — LiveOverflow, Linux namespaces behind Docker containers
- [Big Misconceptions about Bare Metal, Virtual Machines, and Containers](https://www.youtube.com/watch?v=Jz8Gs4UHTO8) — ByteByteGo, Bare metal, VMs and containers compared

**Kubernetes**

- [Kubernetes Crash Course for Absolute Beginners [NEW]](https://www.youtube.com/watch?v=s_o8dwzRlu4) — TechWorld with Nana, Crash-course version of the Kubernetes material
- [Kubernetes Course - Full Beginners Tutorial (Containerize Your Apps!)](https://www.youtube.com/watch?v=d6WC5n9G_sM) — freeCodeCamp.org, Full beginner course on containerizing apps
- [Learn Kubernetes in 6 Hours - Full Course with Real-World Project](https://www.youtube.com/watch?v=_4uQI4ihGVU) — freeCodeCamp.org, Six-hour course ending in a real-world project
- [Kubernetes Crash Course: Learn the Basics and Build a Microservice Application](https://www.youtube.com/watch?v=XuSQU5Grv1g) — KodeKloud, Basics, then a microservice application build
- [Kubernetes Services explained: ClusterIP vs NodePort vs LoadBalancer vs Headless Service](https://www.youtube.com/watch?v=T4Z7visMM4E) — TechWorld with Nana, Compares the four Service types
- [Kubernetes Ingress Tutorial for Beginners (Kubernetes Tutorial 22)](https://www.youtube.com/watch?v=80Ew_fsV4rM) — TechWorld with Nana, Ingress explained simply
- [What is Helm in Kubernetes? Helm and Helm Charts explained (Kubernetes Tutorial 23)](https://www.youtube.com/watch?v=-ykwb1d0DXU) — TechWorld with Nana, Helm and chart basics
- [Istio & Service Mesh - simply explained in 15 mins](https://www.youtube.com/watch?v=16fgzklcF7Y) — TechWorld with Nana, Service mesh concepts through Istio
- [Why is Kubernetes everywhere?](https://www.youtube.com/watch?v=MQbkN99eBD8) — Kelsey Hightower (on The Secret Sauce), Podcast on Kubernetes' evolution and open source

**CI/CD, GitOps and deployment**

- [GitHub Actions Tutorial - Basic Concepts and CI/CD Pipeline with Docker](https://www.youtube.com/watch?v=R8_veQiYBjI) — TechWorld with Nana, Actions concepts plus a Docker CI/CD pipeline
- [ArgoCD Tutorial for Beginners (GitOps CD for Kubernetes)](https://www.youtube.com/watch?v=MeU5_k9ssrs) — TechWorld with Nana, GitOps-style continuous delivery on Kubernetes
- [What is GitOps, How GitOps works and Why it's so useful](https://www.youtube.com/watch?v=f5EpcWp0THw) — TechWorld with Nana, What GitOps is and why teams adopt it
- [Top 5 Most-Used Deployment Strategies](https://www.youtube.com/watch?v=AWVTKBUnoIg) — ByteByteGo, Five common deployment strategies compared

**Infrastructure as code**

- [Terraform explained in 15 mins (Terraform Tutorial for Beginners)](https://www.youtube.com/watch?v=l5k1ai_GBDE) — TechWorld with Nana, Terraform basics in fifteen minutes
- [Terraform Course - Automate your AWS cloud infrastructure](https://www.youtube.com/watch?v=SLB_c_ayRMo) — freeCodeCamp.org, Terraform applied to AWS infrastructure
- [Complete Terraform Course - From BEGINNER to PRO! (Learn Infrastructure as Code)](https://www.youtube.com/watch?v=7xngnjfIlK4) — DevOps Directive, Beginner-to-advanced Terraform course

**Linux and networking for DevOps**

- [Linux Commands in 30 Mins (Real-World Example)](https://www.youtube.com/watch?v=fwP2JW_VnZI) — TechWorld with Nana, Core Linux commands in a worked example
- [Linux Crash Course for Beginners (Free Linux Lab Access)](https://www.youtube.com/watch?v=a3ujwK65dgs) — KodeKloud, Linux crash course with free lab access
- [Networking Concepts Every DevOps Engineer Must Know](https://www.youtube.com/watch?v=w0SQGCt-6Ro) — TechWorld with Nana, Networking fundamentals for DevOps work

**Observability and eBPF**

- [Learn Observability in 5 hours (Tool wise Demo + Complete Demo using Open Telemetry)](https://www.youtube.com/watch?v=cYAE0ZhT43c) — Abhishek Veeramalla, Five-hour course including an OpenTelemetry demo
- [Prometheus FULL Course: Docker/K8s, PromQL, Grafana & MORE!](https://www.youtube.com/watch?v=zZcxdWJ_tRc) — Rayan Slim, Prometheus, PromQL and Grafana in one course
- [Distributed Tracing in Microservices (System Design)](https://www.youtube.com/watch?v=XYvQHjWJJTE) — ByteMonk, Under-ten-minute tracing overview covering OpenTelemetry
- [Observability and Complex Systems: What Got You Here Won't Get You There](https://www.youtube.com/watch?v=_5io6Px9-2A) — Charity Majors (CAST 2019 keynote, on Association for Software Testing), Observability for modern distributed infrastructure
- [Observability: it's not just an ops thing](https://www.youtube.com/watch?v=ACHr-qwHS8Y) — Charity Majors (NDC Conferences), Why every engineer owns instrumentation
- [Tutorial: Getting Started with eBPF](https://www.youtube.com/watch?v=TJgxjVTZtfw) — Liz Rice (Isovalent, on The Linux Foundation), Hands-on eBPF labs covering programs and maps

**SRE and reliability**

- [Getting started with SLOs](https://www.youtube.com/watch?v=U53wC2A75Is) — Google Cloud Tech, First episode of Google Cloud's reliability series
- [Site Reliability Engineering (SRE) Fundamentals](https://www.youtube.com/watch?v=eopc_ijIfLg) — Pamella Canova (Google Cloud Events), SRE principles and practices session
- [It's a Trap! How Abstractions Have Failed Us. (SREcon20 Americas)](https://www.youtube.com/watch?v=bkZxgQ4BjFg) — André Henry (on USENIX), Talk on layered abstractions in complex systems

### 5.3 Playlists and conference series
- [Docker Tutorial for Beginners](https://www.youtube.com/playlist?list=PLy7NrYWoggjzfAHlUusx2wuDwfCrmJYcs) — TechWorld with Nana, Docker tutorial series
- [Complete Kubernetes Tutorial for Beginners](https://www.youtube.com/playlist?list=PLy7NrYWoggjziYQIDorlXjTvvwweTYoNC) — TechWorld with Nana, Kubernetes tutorial series
- [CI/CD Tutorials](https://www.youtube.com/playlist?list=PLy7NrYWoggjzSIlwxeBbcgfAdYoxCIrM2) — TechWorld with Nana, CI/CD tutorial series
- [Prometheus Monitoring Full Tutorial](https://www.youtube.com/playlist?list=PLy7NrYWoggjxCF3av5JKwyG7FFF9eLeL4) — TechWorld with Nana, Prometheus monitoring series
- [Infrastructure as Code (IaC) Tutorials](https://www.youtube.com/playlist?list=PLy7NrYWoggjzmPAyfDQgthSgx6VEVlS0-) — TechWorld with Nana, IaC tutorial series
- [DevOps Bootcamp](https://www.youtube.com/playlist?list=PLy7NrYWoggjwwEpZO8sscD9X6EH39njz6) — TechWorld with Nana, DevOps bootcamp lessons as a playlist
- [Crossplane Tutorial](https://www.youtube.com/playlist?list=PLyicRj904Z99i8U5JaNW5X3AyBvfQz-16) — DevOps & AI Toolkit, Crossplane tutorial series
- [Observability](https://www.youtube.com/playlist?list=PLyicRj904Z9-kyG_J5DAXbYhRmWUJ-Iqf) — DevOps & AI Toolkit, Observability series from DevOps & AI Toolkit
- [SREcon26 Americas](https://www.youtube.com/playlist?list=PLbRoZ5Rrl5lfnl2qlgWH48uttpkVF4-4R) — USENIX, Newest SREcon Americas talks
- [SREcon25 Americas](https://www.youtube.com/playlist?list=PLbRoZ5Rrl5letLDlvWuS1r8CZokFl-Is6) — USENIX, SREcon25 Americas talks
- [SREcon24 Europe/Middle East Africa](https://www.youtube.com/playlist?list=PLbRoZ5Rrl5lcJ9iY2CuY4pT5Ko6TQY_kf) — USENIX, SREcon24 EMEA talks

### 5.4 Free courses, labs and references
- [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) — Kelsey Hightower, Bootstrap a cluster manually, no scripts
- [Kubernetes Tutorials](https://kubernetes.io/docs/tutorials/) — Kubernetes project, Official tutorials index
- [Learn Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) — Kubernetes project, Official tutorial module on Kubernetes basics
- [Docker Learn (Get Started)](https://docs.docker.com/get-started/) — Docker, Guided learning paths, videos and hands-on guides from Docker's docs
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/) — OpenTelemetry project, Official OpenTelemetry documentation
- [Prometheus Overview](https://prometheus.io/docs/introduction/overview/) — Prometheus project, Official introduction to Prometheus
- [Google SRE Books](https://sre.google/books/) — Google, Index of Google's SRE book collection
- [Site Reliability Engineering (the SRE book)](https://sre.google/sre-book/table-of-contents/) — Google, Table of contents of the online SRE book
- [The Site Reliability Workbook](https://sre.google/workbook/table-of-contents/) — Google, Table of contents of the online SRE workbook
- [Introduction to Kubernetes (LFS158)](https://training.linuxfoundation.org/training/introduction-to-kubernetes/) — Linux Foundation, Page describes it as a free course
- [Introduction to DevOps and SRE (LFS162)](https://training.linuxfoundation.org/training/introduction-to-devops-and-site-reliability-engineering-lfs162/) — Linux Foundation, Page describes it as a free course
- [Introduction to Linux (LFS101)](https://training.linuxfoundation.org/training/introduction-to-linux/) — Linux Foundation, Page describes it as a free training course
- [Killercoda Interactive Environments](https://killercoda.com/) — Killercoda, Interactive playgrounds, with CKA, CKAD and CKS certification sections
- [Play with Docker](https://labs.play-with-docker.com/) — Play with Docker, Free in-browser Docker sandbox, per its page
- [iximiuz Labs](https://labs.iximiuz.com/) — iximiuz, Hands-on Linux, Docker, Kubernetes and networking labs; free account

### 5.5 Channels
- [TechWorld with Nana (@TechWorldwithNana)](https://www.youtube.com/@TechWorldwithNana) — ~1.51M subscribers, DevOps and cloud education: Docker, Kubernetes, CI/CD, Terraform videos
- [KodeKloud (@KodeKloud)](https://www.youtube.com/@KodeKloud) — ~538K subscribers, Learn-by-doing DevOps and cloud training; Docker and Kubernetes videos
- [DevOps & AI Toolkit (@DevOpsToolkit)](https://www.youtube.com/@DevOpsToolkit) — ~99.2K subscribers, Tool and process tutorials: Kubernetes, Crossplane, observability
- [DevOps Directive (@DevOpsDirective)](https://www.youtube.com/@DevOpsDirective) — ~107K subscribers, Complete beginner-to-pro courses on Terraform, Docker, Kubernetes and GitHub Actions
- [Abhishek.Veeramalla (@AbhishekVeeramalla)](https://www.youtube.com/@AbhishekVeeramalla) — ~685K subscribers, DevOps courses, including the observability course above
- [TrainWithShubham (@TrainWithShubham)](https://www.youtube.com/@TrainWithShubham) — ~202K subscribers, Hindi-language DevOps, cloud and Python tutorials
- [CNCF [Cloud Native Computing Foundation] (@CNCF)](https://www.youtube.com/@CNCF) — ~142K subscribers, Educational cloud native computing content from the CNCF
- [Grafana (@Grafana)](https://www.youtube.com/@Grafana) — ~42.8K subscribers, Official Grafana Labs channel with LGTM stack tutorials
- [Honeycomb (@honeycombio)](https://www.youtube.com/@honeycombio) — ~1.47K subscribers, Observability platform built for the new shape of software; O11yDay talks
- [OpenTelemetry (@otel-official)](https://www.youtube.com/@otel-official) — ~3.15K subscribers, Official OpenTelemetry project channel

## 6. Performance, profiling and debugging

### 6.1 Standout single videos (start here)
- [Linux Performance Analysis in 60 seconds](https://www.youtube.com/watch?v=ZdVpKx6Wmc8) — Brendan Gregg, Video for Netflix's 60-second Linux triage post
- [Linux Performance Tools, part 1 of 2](https://www.youtube.com/watch?v=FJW8nGV4jxY) — Brendan Gregg (Velocity 2015 tutorial), How Linux performance tools fit together
- [Linux Performance Tools, part 2 of 2](https://www.youtube.com/watch?v=zrr2nUln9Kk) — Brendan Gregg (Velocity 2015 tutorial), Second half of the Velocity tutorial
- [Give me 15 minutes and I'll change your view of Linux tracing](https://www.youtube.com/watch?v=GsMs3n8CB6g) — Brendan Gregg (LISA 2016 demo), Live demo spanning ftrace, perf and BPF
- [Visualizing Performance: The Developers' Guide to Flame Graphs](https://www.youtube.com/watch?v=VMpTU15rIZY) — Brendan Gregg (YOW! 2022, on GOTO Conferences), Flame graphs explained for developers
- [How NOT to Measure Latency](https://www.youtube.com/watch?v=lJ8ydIuPFeU) — Gil Tene (Strange Loop), Common pitfalls when measuring latency and response time
- [Performance Matters](https://www.youtube.com/watch?v=r-TLSBdHe1A) — Emery Berger (Strange Loop), Why evaluating and optimizing performance often fails
- [Debugging Under Fire: Keep your Head when Systems have Lost their Mind](https://www.youtube.com/watch?v=30jNsCVLpAE) — Bryan Cantrill (GOTO Chicago 2017), Debugging service defects that hit many users
- [The Hurricane's Butterfly: Debugging Pathologically Performing Systems](https://www.youtube.com/watch?v=7AO4wz6gI3Q) — Bryan Cantrill (on Jane Street), Performance debugging in complicated production systems
- [Achieving Rapid Response Times in Large Online Services](https://www.youtube.com/watch?v=1-3Ahy7Fxsc) — Jeff Dean (Velocity 2014 keynote, on O'Reilly), Keynote on fast responses from shared datacenter clusters

### 6.2 More single videos by topic

**Methodology and Linux systems performance**

- [Performance Analysis Methodology (LISA '12)](https://www.youtube.com/watch?v=abLan0aXJkw) — Brendan Gregg (on USENIX), Centers on the USE Method
- [Linux Systems Performance (LISA19)](https://www.youtube.com/watch?v=fhBHvsi0Ql0) — Brendan Gregg (on USENIX), Tours six areas of Linux systems performance
- [Linux Performance Analysis: New Tools and Old Secrets (LISA14)](https://www.youtube.com/watch?v=R4IKeMQhM0Y) — Brendan Gregg (on USENIX), Observability tools used on Netflix cloud instances
- [Cloud Performance Root Cause Analysis at Netflix](https://www.youtube.com/watch?v=LLZmTuTSEB8) — Brendan Gregg (YOW! 2018, on GOTO Conferences), Root-cause analysis for cloud performance at Netflix

**Flame graphs, BPF and eBPF**

- [Visualizing Performance with Flame Graphs (USENIX ATC '17)](https://www.youtube.com/watch?v=D53T1Ejig1Q) — Brendan Gregg (on USENIX), How software consumes CPU, shown as flame graphs
- [Velocity 2017: Performance Analysis Superpowers with Linux eBPF](https://www.youtube.com/watch?v=bj3qdEDbCD4) — Brendan Gregg, eBPF for performance observability and debugging
- [eBPF: Fueling New Flame Graphs & more](https://www.youtube.com/watch?v=HKQR7wVapgk) — Brendan Gregg (YOW! 2022, on GOTO Conferences), New flame graph types enabled by eBPF
- [BPF performance analysis at Netflix (re:Invent 2019, OPN303-R1)](https://www.youtube.com/watch?v=16slh29iN1g) — Brendan Gregg (on AWS Events), Tour of BPF tracing for performance analysis

**Profiling in practice**

- [Python Performance Matters (Strange Loop 2022)](https://www.youtube.com/watch?v=vVUnCXKuNOg) — Emery Berger (on Strange Loop Conference), Introduces Scalene, a CPU, GPU and memory profiler

**Performance work in the AI era**

- [Performance Tools and Prompts](https://www.youtube.com/watch?v=RyO7vdjpfes) [AI] — Brendan Gregg, OpenAI (Linux Plumbers Conference), Asking AI to run performance analysis via prompts
- [AI flame graphs with eBPF](https://www.youtube.com/watch?v=W4IaI-OEFf8) [AI] — Brendan Gregg and Ben Olson (Linux Plumbers Conference), Open-source AI flame graphs for datacenter cost cuts

### 6.3 Playlists and courses
- [Linux Performance Tools, Brendan Gregg, O'Reilly Velocity](https://www.youtube.com/playlist?list=PLhhdIMVi0o5RNrf8E2dUijvGpqKLB9TCR) — Brendan Gregg, Playlist version of the Velocity tutorial
- [MIT 6.172 Performance Engineering of Software Systems, Fall 2018](https://www.youtube.com/playlist?list=PLUl4u3cNGP63VIBQVWguXxZZi0566y7Wf) — MIT OpenCourseWare, Full university lecture series on performance engineering

### 6.4 Free courses and references
- [MIT 6.172 Performance Engineering of Software Systems (Fall 2018)](https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/) — MIT OpenCourseWare, Course page with lecture materials
- [Brendan Gregg's Homepage](https://www.brendangregg.com/) — Brendan Gregg, Hub for his performance writing, tools and talks
- [Linux Performance](https://www.brendangregg.com/linuxperf.html) — Brendan Gregg, Linux performance resources page
- [The USE Method](https://www.brendangregg.com/usemethod.html) — Brendan Gregg, Utilization, saturation and errors checklist method
- [Flame Graphs](https://www.brendangregg.com/flamegraphs.html) — Brendan Gregg, Flame graph reference from their creator
- [Linux perf Examples](https://www.brendangregg.com/perf.html) — Brendan Gregg, Worked examples of the perf profiler
- [Linux eBPF Tracing Tools](https://www.brendangregg.com/ebpf.html) — Brendan Gregg, Guide to eBPF tracing tools
- [BPF Performance Tools (book)](https://www.brendangregg.com/bpf-performance-tools-book.html) — Brendan Gregg, Book page for BPF performance analysis
- [Brendan Gregg's Blog](https://www.brendangregg.com/blog/index.html) — Brendan Gregg, Blog posts on performance and tracing

### 6.5 Channels
- [Brendan Gregg (@BrendanGregg)](https://www.youtube.com/@BrendanGregg) — ~11.1K subscribers, Brendan Gregg's Linux performance and eBPF talks and demos

## 7. AI engineering [AI]

Everything in this section is tagged [AI]. AI and ML system design interview material is in section 8.2, lab interview processes are in 8.1, and the Jeff Dean talks on AI are in 4.2.

### 7.1 Standout single videos (start here)
- [[1hr Talk] Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) [AI] — Andrej Karpathy, One-hour introduction to large language models
- [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) [AI] — Andrej Karpathy, Deep dive into ChatGPT-style language models
- [How I use LLMs](https://www.youtube.com/watch?v=EWvNQjAaOHw) [AI] — Andrej Karpathy, How Karpathy uses LLMs in practice
- [Andrej Karpathy: Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) [AI] — Y Combinator, Karpathy's YC talk on how software is changing again
- [Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY) [AI] — Andrej Karpathy, Build a GPT from scratch in code
- [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) [AI] — 3Blue1Brown, Short visual explainer of large language models
- [Transformers, the tech behind LLMs (Deep Learning Chapter 5)](https://www.youtube.com/watch?v=wjZofJX0v4M) [AI] — 3Blue1Brown, Visual explanation of transformers, chapter 5
- [How We Build Effective Agents: Barry Zhang, Anthropic](https://www.youtube.com/watch?v=D7_ipDqhtwk) [AI] — AI Engineer, Anthropic's Barry Zhang on building effective agents
- [Tips for building AI agents](https://www.youtube.com/watch?v=LP5OCa20Zpg) [AI] — Anthropic, Anthropic's own tips for building AI agents
- [The Model Context Protocol (MCP)](https://www.youtube.com/watch?v=CQywdSdi5iA) [AI] — Anthropic, MCP talk with Theo Chu, David Soria Parra and Alex Albert
- [AI prompt engineering: A deep dive](https://www.youtube.com/watch?v=T9aRN5JkmL8) [AI] — Anthropic, Anthropic's deep dive on prompt engineering
- [12-Factor Agents: Patterns of reliable LLM applications (Dex Horthy, HumanLayer)](https://www.youtube.com/watch?v=8kMaTybvDUw) [AI] — AI Engineer, Patterns for reliable LLM applications from Dex Horthy
- [Context Engineering for Agents - Lance Martin, LangChain](https://www.youtube.com/watch?v=_IlTcWciEC4) [AI] — Latent Space, Lance Martin on context engineering for agents
- [LLM Evals: Common Mistakes](https://www.youtube.com/watch?v=GL0XhAj5LPE) [AI] — Hamel Husain, Common LLM evaluation mistakes, with Shreya Shankar
- [The Rise of the AI Engineer - Shawn Swyx Wang, React Summit US 2023](https://www.youtube.com/watch?v=NaKCw2p382s) [AI] — React Conferences by GitNation, swyx on the rise of the AI engineer role
- [AI Engineering with Chip Huyen](https://www.youtube.com/watch?v=98o_L3jlixw) [AI] — The Pragmatic Engineer, Chip Huyen on AI engineering

### 7.2 More single videos by topic

**LLM foundations and transformers**

- [Attention in transformers, step-by-step (Deep Learning Chapter 6)](https://www.youtube.com/watch?v=eMlx5fFNoYc) [AI] — 3Blue1Brown, Attention mechanism walked through step by step
- [How might LLMs store facts (Deep Learning Chapter 7)](https://www.youtube.com/watch?v=9-Jl0dxWQs8) [AI] — 3Blue1Brown, Chapter 7 on how LLMs might store facts
- [Transformers Step-by-Step Explained (Attention Is All You Need)](https://www.youtube.com/watch?v=avjX3QrYkls) [AI] — ByteByteGo, Transformer walkthrough based on Attention Is All You Need
- [Learn how ChatGPT and DeepSeek models work: How Transformer LLMs Work [Free Course]](https://www.youtube.com/watch?v=k1ILy23t89E) [AI] — Jay Alammar, Transformer LLM course; its description gives about 90 minutes
- [The Illustrated Word2vec - A Gentle Intro to Word Embeddings in Machine Learning](https://www.youtube.com/watch?v=ISPId9Lhc1g) [AI] — Jay Alammar, Gentle introduction to word embeddings
- [State of GPT (BRK216HFS)](https://www.youtube.com/watch?v=bZQun8Y4L2A) [AI] — Microsoft Developer, Andrej Karpathy's State of GPT talk
- [Developing an LLM: Building, Training, Finetuning](https://www.youtube.com/watch?v=kPGTx4wcm_w) [AI] — Sebastian Raschka, Building, training and finetuning an LLM
- [Building LLMs from the Ground Up: A 3-hour Coding Workshop](https://www.youtube.com/watch?v=quh7z1q7-uc) [AI] — Sebastian Raschka, Three-hour coding workshop on building LLMs from scratch
- [How DeepSeek Rewrote the Transformer [MLA]](https://www.youtube.com/watch?v=0VLAoVGf_74) [AI] — Welch Labs, DeepSeek's changes to the transformer, centered on MLA
- [20 AI Concepts Explained in 40 Minutes](https://www.youtube.com/watch?v=OYvlznJ4IZQ) [AI] — Gaurav Sen, Twenty AI concepts in forty minutes
- [Harvard CS50's Artificial Intelligence with Python - Full University Course](https://www.youtube.com/watch?v=5NgNicANyqM) [AI] — freeCodeCamp.org, Harvard CS50 AI course taught with Python
- ["Catching up on the weird world of LLMs" - Simon Willison (North Bay Python 2023)](https://www.youtube.com/watch?v=h8Jth_ijZyY) [AI] — North Bay Python, Simon Willison's 2023 overview of the weird world of LLMs
- [A Hackers' Guide to Language Models](https://www.youtube.com/watch?v=jkrNMKz9pWU) [AI] — Jeremy Howard, Jeremy Howard's practitioner tour of language models

**Karpathy: building it from scratch**

- [The spelled-out intro to neural networks and backpropagation: building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) [AI] — Andrej Karpathy, Backpropagation built from scratch in micrograd
- [The spelled-out intro to language modeling: building makemore](https://www.youtube.com/watch?v=PaCmpygFfXo) [AI] — Andrej Karpathy, Language modeling introduced by building makemore
- [Building makemore Part 2: MLP](https://www.youtube.com/watch?v=TCH_1BHY58I) [AI] — Andrej Karpathy, makemore part 2, a multilayer perceptron
- [Building makemore Part 3: Activations & Gradients, BatchNorm](https://www.youtube.com/watch?v=P6sfmUTpUmc) [AI] — Andrej Karpathy, makemore part 3, activations, gradients and BatchNorm
- [Building makemore Part 4: Becoming a Backprop Ninja](https://www.youtube.com/watch?v=q8SA3rM6ckI) [AI] — Andrej Karpathy, makemore part 4, backprop by hand
- [Building makemore Part 5: Building a WaveNet](https://www.youtube.com/watch?v=t3YJ5hKiMQ0) [AI] — Andrej Karpathy, makemore part 5, a WaveNet-style model
- [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) [AI] — Andrej Karpathy, Build the GPT tokenizer from scratch
- [Let's reproduce GPT-2 (124M)](https://www.youtube.com/watch?v=l8pRSuU81PU) [AI] — Andrej Karpathy, Reproduce the 124M-parameter GPT-2

**Implementing transformers and LLaMA from scratch (Umar Jamil)**

- [Coding a Transformer from scratch on PyTorch, with full explanation, training and inference.](https://www.youtube.com/watch?v=ISNdQcPhsts) [AI] — Umar Jamil, Transformer coded in PyTorch, with training and inference
- [Attention is all you need (Transformer) - Model explanation (including math), Inference and Training](https://www.youtube.com/watch?v=bCz4OMemCcA) [AI] — Umar Jamil, Transformer explained with the math, inference and training
- [LLaMA explained: KV-Cache, Rotary Positional Embedding, RMS Norm, Grouped Query Attention, SwiGLU](https://www.youtube.com/watch?v=Mn_9W1nCFLo) [AI] — Umar Jamil, LLaMA's architecture pieces, from KV-cache to SwiGLU
- [Coding LLaMA 2 from scratch in PyTorch - KV Cache, Grouped Query Attention, Rotary PE, RMSNorm](https://www.youtube.com/watch?v=oM4VmoabDAI) [AI] — Umar Jamil, LLaMA 2 coded from scratch in PyTorch

**Prompting and context engineering**

- [Prompting 101 (Code w/ Claude)](https://www.youtube.com/watch?v=ysPbXH0LpIE) [AI] — Anthropic, Prompting session with Hannah Moran and Christian Ryan
- [Context Engineering for Agents](https://www.youtube.com/watch?v=4GiqzUHD5AA) [AI] — LangChain, Context engineering framed as write, select, compress, isolate

**RAG and retrieval**

- [Learn RAG From Scratch - Python AI Tutorial from a LangChain Engineer](https://www.youtube.com/watch?v=sVcwVQRHIc8) [AI] — freeCodeCamp.org, RAG from scratch in Python, taught by a LangChain engineer
- [RAG Fundamentals and Advanced Techniques - Full Course](https://www.youtube.com/watch?v=ea2W8IogX80) [AI] — freeCodeCamp.org, Full course on RAG fundamentals and advanced techniques
- [Production RAG with LangChain & Vector Databases - Full Course](https://www.youtube.com/watch?v=mHxLXzYjQRE) [AI] — freeCodeCamp.org, Production RAG with LangChain and vector databases
- [RAG & MCP Fundamentals - A Hands-On Crash Course](https://www.youtube.com/watch?v=I7_WXKhyGms) [AI] — freeCodeCamp.org, Hands-on crash course covering both RAG and MCP
- [The 5 Levels Of Text Splitting For Retrieval](https://www.youtube.com/watch?v=8OJC21T2SL4) [AI] — Greg Kamradt, Five levels of text splitting for retrieval
- [Retrieval Augmented Generation (RAG) Explained: Embedding, Sentence BERT, Vector Database (HNSW)](https://www.youtube.com/watch?v=rhZgXNdhWDY) [AI] — Umar Jamil, RAG with embeddings, Sentence BERT and HNSW
- [Building Production-Ready RAG Applications: Jerry Liu](https://www.youtube.com/watch?v=TRjq7t2Ms5I) [AI] — AI Engineer, Jerry Liu on production-ready RAG applications

**Agents, tool use and MCP**

- [Building LLM Agents with Tool Use](https://www.youtube.com/watch?v=5drn2DO7gNY) [AI] — Jay Alammar, Jay Alammar on LLM agents that use tools
- [What Are AI Agents Really About?](https://www.youtube.com/watch?v=eHEHE2fpnWQ) [AI] — ByteByteGo, ByteByteGo's explainer on what AI agents are
- [Why Everyone's Talking About MCP?](https://www.youtube.com/watch?v=_d0duu3dED4) [AI] — ByteByteGo, ByteByteGo on why MCP is in the news
- [What Is the Most Popular Open-Source AI Stack?](https://www.youtube.com/watch?v=hFURlsMwU7c) [AI] — ByteByteGo, Tour of a popular open-source AI stack
- [AI Agents: Architecture, Usecases & Future Applications](https://www.youtube.com/watch?v=VDhQFBxIgtI) [AI] — Gaurav Sen, Agent architecture, use cases and future applications
- [Model Context Protocol: A Deep Dive into the future of AI systems](https://www.youtube.com/watch?v=uBL0siiliGo) [AI] — Gaurav Sen, Gaurav Sen's deep dive on MCP
- [MCP Explained Simply - What It Is and Why It Exists](https://www.youtube.com/watch?v=oblaHqULUHk) [AI] — TechWorld with Nana, MCP explained simply, and why it exists
- [Building Agents with Model Context Protocol - Full Workshop with Mahesh Murag of Anthropic](https://www.youtube.com/watch?v=kQmXtrmQ5Zg) [AI] — AI Engineer, Full workshop on building agents with MCP
- [Don't Build Agents, Build Skills Instead - Barry Zhang & Mahesh Murag, Anthropic](https://www.youtube.com/watch?v=CEvIs9y1uog) [AI] — AI Engineer, Anthropic argues for building skills instead of agents
- [Intro to Agent Builder](https://www.youtube.com/watch?v=44eFf-tRiSg) [AI] — OpenAI, OpenAI's introduction to Agent Builder
- [What's next for AI agentic workflows ft. Andrew Ng of AI Fund](https://www.youtube.com/watch?v=sal78ACtGTc) [AI] — Sequoia Capital, Andrew Ng of AI Fund on what is next for agentic workflows

**Coding agents and AI-assisted engineering**

- [Mastering Claude Code in 30 minutes](https://www.youtube.com/watch?v=6eBSHbLKuN0) [AI] — Anthropic, Advanced features, shortcuts and workflows for Claude Code
- [Anthropic's Boris Cherny, Creator of Claude Code Talks About AI's Past, Present, and Future](https://www.youtube.com/watch?v=djDt8J2_YVs) [AI] — Computer History Museum, Boris Cherny on AI's past, present and future
- [Boris Cherny: We Cut 80% of Claude Code's Prompt](https://www.youtube.com/watch?v=qyPCVqFUyDo) [AI] — Y Combinator, Boris Cherny at Y Combinator on trimming Claude Code's prompt
- [Simon Willison: Engineering practices that make coding agents work - The Pragmatic Summit](https://www.youtube.com/watch?v=owmJyKVu5f8) [AI] — The Pragmatic Engineer, Engineering practices that make coding agents work
- [Andrej Karpathy: From Vibe Coding to Agentic Engineering w/ Stephanie Zhan](https://www.youtube.com/watch?v=96jN2OCOfLs) [AI] — Sequoia Capital, Karpathy and Stephanie Zhan on vibe coding to agentic engineering

**Evals and observability**

- [Why AI evals are the hottest new skill for product builders](https://www.youtube.com/watch?v=BsWxPI9UM4c) [AI] — Lenny's Podcast, Hamel Husain and Shreya Shankar on AI evals
- [How to Systematically Setup LLM Evals (Metrics, Unit Tests, LLM-as-a-Judge)](https://www.youtube.com/watch?v=a3SMraZWNNs) [AI] — Dave Ebbelaar, Metrics, unit tests and LLM-as-a-judge for evals
- [The Future of Evals: From LLM as a Judge to Agent as a Judge - Aparna Dhinakaran, Arize AI](https://www.youtube.com/watch?v=q2JrUKBMf0w) [AI] — AI Engineer, From LLM-as-a-judge to agent-as-a-judge
- [Engineering Better Evals: Scalable LLM Evaluation Pipelines That Work - Dat Ngo, Aman Khan, Arize](https://www.youtube.com/watch?v=spvXj9tnWAQ) [AI] — AI Engineer, Scalable LLM evaluation pipelines from Arize
- [Stanford CME295 Transformers and LLMs (Autumn 2025), Lecture 8: LLM Evaluation](https://www.youtube.com/watch?v=8fNP4N46RRo) [AI] _(page-verified only; embedding disabled)_ — Stanford Online, Stanford lecture on evaluating LLMs

**Inference, serving, quantization and GPUs**

- [Fast LLM Serving with vLLM and PagedAttention](https://www.youtube.com/watch?v=5ZlavKF_98U) [AI] — Anyscale, Fast LLM serving with vLLM and PagedAttention
- [vLLM: Easy, Fast, and Cheap LLM Serving for Everyone - Woosuk Kwon & Xiaoxuan Liu, UC Berkeley](https://www.youtube.com/watch?v=9ih0EmcXRHE) [AI] — PyTorch Foundation, vLLM talk by Woosuk Kwon and Xiaoxuan Liu
- [Quantization Fundamentals - How LLMs are Served Efficiently with Low Memory - Inference Engineering](https://www.youtube.com/watch?v=FZQpsLfr4xY) [AI] — Arpit Bhayani, Quantization fundamentals for serving LLMs with low memory
- [Quantization explained with PyTorch - Post-Training Quantization, Quantization-Aware Training](https://www.youtube.com/watch?v=0VdNflU08yA) [AI] — Umar Jamil, Post-training and quantization-aware training in PyTorch
- [Faster LLMs: Accelerate Inference with Speculative Decoding](https://www.youtube.com/watch?v=VkWlLSTdHs8) [AI] — IBM Technology, Speculative decoding; description claims a two to four times speedup
- [Flash Attention derived and coded from first principles with Triton (Python)](https://www.youtube.com/watch?v=zy8ChVd_oTM) [AI] — Umar Jamil, Flash Attention derived and coded in Triton
- [Lecture 3: Getting Started With CUDA for Python Programmers](https://www.youtube.com/watch?v=4sgKnKbR-WE) [AI] — GPU MODE, Getting started with CUDA for Python programmers
- [Lecture 1 How to profile CUDA kernels in PyTorch](https://www.youtube.com/watch?v=LuhJEEJQgUM) [AI] — GPU MODE, Profiling CUDA kernels in PyTorch
- [Building a distributed training framework from first principles](https://www.youtube.com/watch?v=XoGvCBRnwLs) [AI] — Umar Jamil, Distributed training framework built from first principles

**Fine-tuning and post-training**

- [LoRA: Low-Rank Adaptation of Large Language Models - Explained visually + PyTorch code from scratch](https://www.youtube.com/watch?v=PXWYUTMt-AU) [AI] — Umar Jamil, LoRA explained visually, with PyTorch code
- [Direct Preference Optimization (DPO) explained: Bradley-Terry model, log probabilities, math](https://www.youtube.com/watch?v=hvGa5Mba4c8) [AI] — Umar Jamil, DPO explained with the Bradley-Terry model and math
- [Reinforcement Learning from Human Feedback explained with math derivations and the PyTorch code.](https://www.youtube.com/watch?v=qGyFrqc34yc) [AI] — Umar Jamil, RLHF with math derivations and PyTorch code

**Safety, security and interpretability**

- [Explained: The OWASP Top 10 for Large Language Model Applications](https://www.youtube.com/watch?v=cYuesqIKf9A) [AI] — IBM Technology, OWASP Top 10 risks for LLM applications
- [Interpretability: Understanding how AI models think](https://www.youtube.com/watch?v=fGKNUvivvnc) [AI] — Anthropic, Anthropic researchers Josh Batson, Emmanuel Ameisen and Jack Lindsey

**The AI engineer role and ML systems design**

- [What You MUST Know About AI Engineering](https://www.youtube.com/watch?v=p7F4f42iZ-c) [AI] — The MAD Podcast with Matt Turck, Chip Huyen, author of AI Engineering, on what to know
- [From ML Engineering to AI Engineering](https://www.youtube.com/watch?v=a9YAMqT-nQE) [AI] — Association for Computing Machinery (ACM), Chip Huyen's ACM talk on moving to AI engineering
- [Stanford MLSys Seminar Episode 5: Chip Huyen](https://www.youtube.com/watch?v=c_AUuTuPA5k) [AI] — Stanford MLSys Seminars, Chip Huyen on principles of good ML systems design
- [Designing Machine Learning Systems Q&A](https://www.youtube.com/watch?v=nhu0l-ShmN8) [AI] — Chip Huyen, Chip Huyen answers questions on Designing Machine Learning Systems
- [Building LLM Applications for Production (Chip Huyen, LLMs in Prod Conference)](https://www.youtube.com/watch?v=spamOhG7BOA) [AI] — AAIF Live, Chip Huyen on building LLM applications for production

### 7.3 Playlists and university courses

**From-scratch and fundamentals series**

- [Neural Networks: Zero to Hero](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) [AI] — Andrej Karpathy, Karpathy's series on building neural networks up to GPT
- [Neural networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) [AI] — 3Blue1Brown, 3Blue1Brown's visual neural networks series
- [Build a Large Language Model (From Scratch)](https://www.youtube.com/playlist?list=PLTKMiZHVd_2IIEsoJrWACkIxLRdfMlw11) [AI] — Sebastian Raschka, Raschka's series on building an LLM from scratch
- [Neural Networks / Deep Learning](https://www.youtube.com/playlist?list=PLblh5JKOoLUIxGDQs4LFFD--41Vzf-ME1) [AI] — StatQuest with Josh Starmer, StatQuest's neural networks and deep learning series
- [Practical Deep Learning for Coders](https://www.youtube.com/playlist?list=PLfYUBJiXbdtSvpQjSnJJ_PmDQB_VyT5iU) [AI] — Jeremy Howard, Part 1 of Jeremy Howard's free Practical Deep Learning course
- [Practical Deep Learning Part 2](https://www.youtube.com/playlist?list=PLfYUBJiXbdtRUvTUYpLdfHHp9a58nWVXP) [AI] — Jeremy Howard, Part 2 of the course, foundations through Stable Diffusion
- [MIT 6.S191: Introduction to Deep Learning](https://www.youtube.com/playlist?list=PLtBw6njQRU-rwp5__7C0oIVt26ZgjG9NI) [AI] — Alexander Amini, MIT's introductory deep learning lecture series

**Stanford courses**

- [Stanford CS336 Language Modeling from Scratch (2025)](https://www.youtube.com/playlist?list=PLoROMvodv4rOY23Y0BoGoBGgQ1zmU_MT_) [AI] — Stanford Online, 2025 offering of the language modeling course
- [Stanford CS336: Language Modeling from Scratch (Spring 2026)](https://www.youtube.com/playlist?list=PLoROMvodv4rMqXOcazWaTUHhq-yembLCV) [AI] — Stanford Online, Spring 2026 offering of the same course
- [Stanford CME295: Transformers and Large Language Models (Autumn 2025)](https://www.youtube.com/playlist?list=PLoROMvodv4rOCXd21gf0CF4xr35yINeOy) [AI] — Stanford Online, Autumn 2025 lectures on transformers and LLMs
- [Stanford CME295: Transformers and Large Language Models (Autumn 2026)](https://www.youtube.com/playlist?list=PLakGfbKCei80) [AI] — Stanford Online, Autumn 2026 offering of CME295
- [Stanford CS25 - Transformers United](https://www.youtube.com/playlist?list=PLoROMvodv4rNiJRchCzutFw5ItR_Z27CM) [AI] — Stanford Online, Transformers United seminar series
- [Transformers](https://www.youtube.com/playlist?list=PLoROMvodv4rPZxxeUFvQHCkZJsaEBdDZj) [AI] — Stanford Online, Stanford Online's Transformers playlist
- [Large Language Models (LLMs)](https://www.youtube.com/playlist?list=PLoROMvodv4rObv1FMizXqumgVVdzX4_05) [AI] — Stanford Online, Stanford Online's LLM playlist
- [Stanford CS224N Natural Language Processing with Deep Learning (Spring 2024)](https://www.youtube.com/playlist?list=PLoROMvodv4rOaMFbaqxPDoLWjDaRAdP9D) [AI] — Stanford Online, Spring 2024 NLP lectures from Christopher Manning
- [Stanford CS224N: Natural Language Processing with Deep Learning (2023)](https://www.youtube.com/playlist?list=PLoROMvodv4rMFqRtEuo6SGjY4XbRIVRd4) [AI] _(page-verified only; embedding disabled)_ — Stanford Online, 2023 offering of CS224N
- [Stanford CS224N: Natural Language Processing with Deep Learning (Winter 2021)](https://www.youtube.com/playlist?list=PLoROMvodv4rOSH4v6133s9LFPRHjEmbmJ) [AI] — Stanford Online, Winter 2021 offering of CS224N
- [Stanford CS229 Machine Learning (Spring 2026)](https://www.youtube.com/playlist?list=PLaqpC4kq8Gpw) [AI] — Stanford Online, Spring 2026 offering of CS229
- [Stanford CS229: Machine Learning led by Andrew Ng (Autumn 2018)](https://www.youtube.com/playlist?list=PLoROMvodv4rMiGQp3WXShtMGgzqpfVfbU) [AI] _(page-verified only; embedding disabled)_ — Stanford Online, Andrew Ng's 2018 CS229 lectures
- [Stanford CS230: Deep Learning I Autumn 2025](https://www.youtube.com/playlist?list=PLoROMvodv4rNRRGdS0rBbXOUGA0wjdh1X) [AI] — Stanford Online, Autumn 2025 deep learning lectures
- [Stanford CS231N Deep Learning for Computer Vision I 2025](https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16) [AI] — Stanford Online, 2025 deep learning for computer vision lectures
- [Stanford CS224R Deep Reinforcement Learning](https://www.youtube.com/playlist?list=PLoROMvodv4rPwxE0ONYRa_itZFdaKCylL) [AI] — Stanford Online, Deep reinforcement learning lectures
- [Stanford CS329H: Machine Learning from Human Preferences I Autumn 2024](https://www.youtube.com/playlist?list=PLoROMvodv4rNm525zyAObP4al43WAifZz) [AI] — Stanford Online, Autumn 2024 lectures on learning from human preferences
- [CS329A Self-Improving AI Agents](https://www.youtube.com/playlist?list=PLangBM27OtEA) [AI] — Stanford Online, Stanford lectures on self-improving AI agents
- [Stanford CS329Z Engineering AI Agents (Autumn 2026)](https://www.youtube.com/playlist?list=PLPRcF5HR02_U) [AI] — Stanford Online, Autumn 2026 lectures on engineering AI agents
- [Stanford CS193T Thinking with AI (Autumn 2026)](https://www.youtube.com/playlist?list=PLDrJO3v_iAZY) [AI] — Stanford Online, Autumn 2026 course on thinking with AI
- [Stanford CS153 Frontier Systems](https://www.youtube.com/playlist?list=PLoROMvodv4rN447WKQ5oz_YdYbS74M5IA) [AI] — Stanford Online, Stanford's Frontier Systems lectures
- [Stanford CS221: Artificial Intelligence: Principles and Techniques (Autumn 2025)](https://www.youtube.com/playlist?list=PLoROMvodv4rMeDqwS1yFl3j3sR_-MQNEN) [AI] _(page-verified only; embedding disabled)_ — Stanford Online, Autumn 2025 AI principles and techniques lectures

**Berkeley RDI agent courses**

- [LLM Agents MOOC Fall 2024](https://www.youtube.com/playlist?list=PLS01nW3RtgopsNLeM936V4TNSsvvVglLc) [AI] — Berkeley RDI, Fall 2024 lectures of the LLM agents MOOC
- [Advanced LLM Agents MOOC Spring 2025](https://www.youtube.com/playlist?list=PLS01nW3RtgorL3AW8REU9nGkzhvtn6Egn) [AI] — Berkeley RDI, Spring 2025 lectures of the advanced agents MOOC
- [Agentic AI MOOC Fall 2025](https://www.youtube.com/playlist?list=PLS01nW3RtgoqGkm4UeqNeZLccW-OGc1fJ) [AI] — Berkeley RDI, Fall 2025 lectures of the Agentic AI MOOC
- [Understanding Large Language Models: Foundations and Safety](https://www.youtube.com/playlist?list=PLS01nW3RtgopGBSzwzIQL6SAZFGFh5B4b) [AI] _(page-verified only; embedding disabled)_ — Berkeley RDI, Taught by Prof. Dawn Song, per its description

**Hugging Face courses**

- [The Agents Course](https://www.youtube.com/playlist?list=PLo2EIpI_JMQvNwIEfFWkqFrKdFr-ikRUP) [AI] — Hugging Face, Hugging Face's Agents Course on video
- [Course: Intro to Agents](https://www.youtube.com/playlist?list=PLo2EIpI_JMQsw73Q7febEuUFBFcqIg2Mq) [AI] — Hugging Face, Intro to Agents course unit playlist
- [MCP Course](https://www.youtube.com/playlist?list=PLo2EIpI_JMQsPJATwtcwi0Kw0io7Izloi) [AI] — Hugging Face, Hugging Face's MCP course on video
- [Deep Reinforcement Learning Course](https://www.youtube.com/playlist?list=PLo2EIpI_JMQtycKADxAmr47KL_uOPKmz3) [AI] — Hugging Face, Hugging Face's deep reinforcement learning course

**LangChain**

- [LangChain Academy](https://www.youtube.com/playlist?list=PLfaIDFEXuae1opD3AuXZiwCfQTi8s2pBw) [AI] — LangChain, LangChain Academy course videos
- [LangChain 101](https://www.youtube.com/playlist?list=PLfaIDFEXuae2kPmRKuZDcSCNJiAnVVknU) [AI] — LangChain, LangChain 101 tutorial series
- [RAG From Scratch](https://www.youtube.com/playlist?list=PLfaIDFEXuae2LXbO1_PKyVJiQ23ZztA0x) [AI] — LangChain, LangChain's RAG from scratch series
- [Deep Agents Quickstarts](https://www.youtube.com/playlist?list=PLfaIDFEXuae2wxMwj_UOgjml3OCfIfsrl) [AI] — LangChain, Quickstarts for building deep agents
- [LangSmith Evaluations](https://www.youtube.com/playlist?list=PLfaIDFEXuae0um8Fj0V4dHG37fGFU8Q5S) [AI] — LangChain, LangSmith evaluation tutorials
- [Introduction to LangSmith: LangChain Academy Full Course](https://www.youtube.com/playlist?list=PLdFlSlnk1J2Q) [AI] — LangChain, LangChain Academy full course on LangSmith
- [Interrupt 2025](https://www.youtube.com/playlist?list=PLfaIDFEXuae3LIv3FbwVmqxw-s_WqP8iy) [AI] — LangChain, Talks from LangChain's Interrupt 2025 conference

**AI Engineer conference playlists**

- [AIE World's Fair 2026 Complete Playlist](https://www.youtube.com/playlist?list=PLDyBmFH9HlVc) [AI] — AI Engineer, Complete AI Engineer World's Fair 2026 talks
- [Full Workshops: AI Engineer World's Fair 2026](https://www.youtube.com/playlist?list=PLdaH-g_u9XSM) [AI] — AI Engineer, Full workshops from World's Fair 2026
- [AIE NYC 2026 Complete Playlist](https://www.youtube.com/playlist?list=PLLKkCXQeuCis) [AI] — AI Engineer, Complete AI Engineer NYC 2026 talks
- [AIE CODE 2026 Complete Playlist](https://www.youtube.com/playlist?list=PLZUQJ1aon-40) [AI] — AI Engineer, Complete AI Engineer CODE 2026 talks
- [AIE World's Fair 2025 Online](https://www.youtube.com/playlist?list=PLcfpQ4tk2k0Vu8ZKg_5TzN87mRhRJt71Y) [AI] — AI Engineer, AI Engineer World's Fair 2025 talks
- [Full Workshops: AI Engineer World's Fair 2025](https://www.youtube.com/playlist?list=PLcfpQ4tk2k0XfT3YLdjLXKHAaBJ9MX6re) [AI] — AI Engineer, Full workshops from World's Fair 2025
- [SWE Agents: AI Engineer World's Fair 2025](https://www.youtube.com/playlist?list=PLcfpQ4tk2k0UwfWS-f6KDInzHc3um4naZ) [AI] — AI Engineer, SWE agents track from World's Fair 2025
- [Infra: AI Engineer World's Fair 2025](https://www.youtube.com/playlist?list=PLcfpQ4tk2k0WntXiXlXc5lpkDqvOzt5hi) [AI] — AI Engineer, Infra track from World's Fair 2025
- [Complete AI Engineer Summit NY 2025 Playlist](https://www.youtube.com/playlist?list=PLcfpQ4tk2k0VGHcZxjSoAe_r5VbdHXmjy) [AI] — AI Engineer, Complete AI Engineer Summit NY 2025 talks
- [Agentic Engineering @ AI Engineer](https://www.youtube.com/playlist?list=PLQorOn5nOmSA) [AI] — AI Engineer, Agentic engineering talks across AI Engineer events
- [Platform Engineering (Sandboxing, Orchestration etc) @ AI Engineer](https://www.youtube.com/playlist?list=PLEHFHSBaOThI) [AI] — AI Engineer, Sandboxing and orchestration talks across AI Engineer events
- [Computer Use (CUA) @ AI Engineer](https://www.youtube.com/playlist?list=PLEz0frWjePik) [AI] — AI Engineer, Computer use agent talks across AI Engineer events
- [FDE (Forward Deployed Engineering) @ AI Engineer](https://www.youtube.com/playlist?list=PLI-xoFgNbc_E) [AI] — AI Engineer, Forward deployed engineering talks across AI Engineer events
- [Memory & Continual Learning @ AI Engineer](https://www.youtube.com/playlist?list=PLJiIolUBAW0E) [AI] — AI Engineer, Memory and continual learning talks
- [Reinforcement Learning & Reasoning @ AI Engineer](https://www.youtube.com/playlist?list=PLcfpQ4tk2k0V16VYYwnwF2g-EsKRIkJaC) [AI] — AI Engineer, Reinforcement learning and reasoning talks
- [Post-training @ AI Engineer](https://www.youtube.com/playlist?list=PLbJzt_272Brg) [AI] — AI Engineer, Post-training talks across AI Engineer events

**Other AI series and podcasts**

- [Latent Space - The AI Engineer Podcast (Video Podcast)](https://www.youtube.com/playlist?list=PLWEAb1SXhjlfkEF_PxzYHonU_v5LPMI8L) [AI] — Latent Space, Video episodes of the AI Engineer podcast
- [LLM Bootcamp - Spring 2023](https://www.youtube.com/playlist?list=PL1T8fO7ArWleyIqOy37OVXsP4hFXymdOZ) [AI] — The Full Stack, Spring 2023 Full Stack LLM Bootcamp lectures
- [LLM Zoomcamp 2026](https://www.youtube.com/playlist?list=PL3MmuxUbc_hJAmLLf2x1LSKRKbZwKXoHd) [AI] — DataTalksClub, 2026 edition of DataTalksClub's LLM Zoomcamp
- [LLM Zoomcamp](https://www.youtube.com/playlist?list=PL3MmuxUbc_hLZFNgSad56pDBKK8KO0XIv) [AI] — DataTalksClub, DataTalksClub's LLM Zoomcamp lessons
- [AI Agents](https://www.youtube.com/playlist?list=PL8motc6AQftk6O7TXrLrTyuHSWLmafYqU) [AI] — Sam Witteveen, Sam Witteveen's AI agents series
- [LangGraph](https://www.youtube.com/playlist?list=PL8motc6AQftlE8U8IQrftOUyzI_00PObk) [AI] — Sam Witteveen, Sam Witteveen's LangGraph series
- [RAG for Beginners](https://www.youtube.com/playlist?list=PL2We04F3Y_40zygjjpuy-6tCNEFuHNkcM) [AI] — KodeKloud, KodeKloud's beginner RAG series
- [AI Tutorials](https://www.youtube.com/playlist?list=PLy7NrYWoggjwaatYXUpRgJSVvT1cmHuct) [AI] — TechWorld with Nana, TechWorld with Nana's AI tutorial series
- [Artificial Intelligence (AI)](https://www.youtube.com/playlist?list=PLyicRj904Z9-8uW54pt6lOpu6UggbFSCb) [AI] — DevOps & AI Toolkit, DevOps & AI Toolkit's AI playlist
- [A.I. Engineering Playlist](https://www.youtube.com/playlist?list=PLMCXHnjXnTnt-aA0yHoa6QcVdQ0Mu3g9j) [AI] — Gaurav Sen, Gaurav Sen's AI engineering series
- [Inference Engineering](https://www.youtube.com/playlist?list=PLd4XYhTv06GI) [AI] — Arpit Bhayani, Arpit Bhayani's inference engineering series
- [GPU MODE x ScaleML Speaker Series on Frontiers in Language Model Systems & Algorithms](https://www.youtube.com/playlist?list=PLgE2fNm9NzK1yvZcVzuZXreyMB42AVeGl) [AI] — GPU MODE, Speaker series on language model systems and algorithms

### 7.4 Free courses and references
> Where a page states that a course is free, the line says so; otherwise free access is not claimed. DeepLearning.AI short courses below carry "Learn for Free" or "Enroll for Free" labels, with access free for a limited time during the platform beta. Re-check at publish time.

**Roadmap and reading**

- [AI Engineer Roadmap](https://roadmap.sh/ai-engineer) [AI] — roadmap.sh, Step by step guide to becoming an AI Engineer in 2026
- [Prompt Engineering Guide](https://www.promptingguide.ai/) [AI] — promptingguide.ai, Guide covering LLM settings, prompting basics and design tips
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) [AI] — Jay Alammar, Visual transformer walkthrough; the page lists many translations
- [Dive into Deep Learning](https://d2l.ai/) [AI] — Alexander J. Smola, Built from scratch; each section is an interactive notebook; read freely online
- [Machine Learning Systems: The AI Engineering Textbook](https://mlsysbook.ai/) [AI] — Vijay Janapa Reddi (Harvard), Open textbook on ML systems, free to read online
- [OWASP Top 10 for LLMs and Gen AI Apps (LLMRisks Archive)](https://genai.owasp.org/llm-top-10/) [AI] — OWASP Gen AI Security Project, Top 10 risks and mitigations for LLM and gen AI apps
- [What is the Model Context Protocol (MCP)?](https://modelcontextprotocol.io/) [AI] — Model Context Protocol, Official MCP documentation, starting with what MCP is

**Anthropic**

- [Claude Academy](https://academy.claude.com/) [AI] — Anthropic, Free courses on Claude and AI, per the page
- [Introduction to Model Context Protocol (Claude Academy)](https://academy.claude.com/courses/introduction-to-model-context-protocol) [AI] — Anthropic, MCP servers and clients from scratch with the Python SDK
- [Anthropic Courses](https://anthropic.skilljar.com/) [AI] — Anthropic, Anthropic Academy course catalog on Skilljar
- [Claude 101](https://anthropic.skilljar.com/claude-101) [AI] — Anthropic, Everyday work with Claude; the page lists registration as free
- [Claude Platform 101](https://anthropic.skilljar.com/claude-platform-101) [AI] — Anthropic, Build on the Claude Platform from the ground up
- [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api) [AI] — Anthropic, Full spectrum of working with Anthropic models via the Claude API
- [Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol) [AI] — Anthropic, MCP servers and clients in Python: tools, resources, prompts
- [Model Context Protocol: Advanced Topics](https://anthropic.skilljar.com/model-context-protocol-advanced-topics) [AI] — Anthropic, Sampling, notifications, file system access and transport mechanisms
- [Claude Code 101](https://anthropic.skilljar.com/claude-code-101) [AI] — Anthropic, Use Claude Code effectively in a daily development workflow
- [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action) [AI] — Anthropic, Long hands-off Claude Code sessions: steer, configure, automate, verify
- [Introduction to agent skills](https://anthropic.skilljar.com/introduction-to-agent-skills) [AI] — Anthropic, Build, configure and share Skills in Claude Code
- [Introduction to subagents](https://anthropic.skilljar.com/introduction-to-subagents) [AI] — Anthropic, Use and create sub-agents in Claude Code to manage context
- [Claude with Amazon Bedrock](https://anthropic.skilljar.com/claude-in-amazon-bedrock) [AI] — Anthropic, Anthropic's AWS accreditation course, published in full
- [Claude on Google Cloud](https://anthropic.skilljar.com/claude-with-google-vertex) [AI] — Anthropic, Working with Anthropic models on Google Cloud
- [AI Fluency: Framework & Foundations](https://anthropic.skilljar.com/ai-fluency-framework-foundations) [AI] — Anthropic, Collaborate with AI effectively, efficiently, ethically and safely
- [AI Fluency for Builders](https://anthropic.skilljar.com/ai-fluency-for-builders) [AI] — Anthropic, AI fluency for builders owning the arc from problem to solution
- [anthropics/courses](https://github.com/anthropics/courses) [AI] — Anthropic, Anthropic's educational courses on GitHub
- [Interactive Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) [AI] — Anthropic, Anthropic's interactive prompt engineering tutorial
- [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks) [AI] — Anthropic, Collection of notebooks and recipes for working with Claude

**OpenAI, LangChain, Hugging Face and Microsoft**

- [OpenAI Academy](https://academy.openai.com/) [AI] — OpenAI, Learning hub with events, courses and communities
- [OpenAI Cookbook](https://cookbook.openai.com/) [AI] — OpenAI, Cookbooks to help you build with OpenAI models
- [openai-cookbook](https://github.com/openai/openai-cookbook) [AI] — OpenAI, Examples and guides for using the OpenAI API
- [LangChain Academy](https://academy.langchain.com/) [AI] — LangChain, Course catalog; the page says course content is always free
- [langchain-academy](https://github.com/langchain-ai/langchain-academy) [AI] — LangChain, Course materials repository for LangChain Academy
- [Hugging Face Learn](https://huggingface.co/learn) [AI] — Hugging Face, Hub for Hugging Face courses on LLMs, agents and more
- [Introduction (Hugging Face LLM Course)](https://huggingface.co/learn/llm-course/chapter1/1) [AI] — Hugging Face, First chapter of the Hugging Face LLM Course
- [Welcome to the AI Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction) [AI] — Hugging Face, Unit 0 of the AI Agents Course
- [Welcome to the Model Context Protocol (MCP) Course](https://huggingface.co/learn/mcp-course/unit0/introduction) [AI] — Hugging Face, Unit 0 of the MCP course
- [Welcome to the Deep Reinforcement Learning Course](https://huggingface.co/learn/deep-rl-course/unit0/introduction) [AI] — Hugging Face, Unit 0 of the deep RL course
- [Open-Source AI Cookbook](https://huggingface.co/learn/cookbook/index) [AI] — Hugging Face, Hugging Face's open-source AI cookbook index
- [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners) [AI] — Microsoft, 21 lessons to get started building with generative AI
- [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) [AI] — Microsoft, 18 lessons to get started building AI agents
- [MCP for Beginners](https://github.com/microsoft/mcp-for-beginners) [AI] — Microsoft, Open-source curriculum introducing MCP fundamentals

**Other free and open course sites**

- [Practical Deep Learning for Coders](https://course.fast.ai/) [AI] — fast.ai, Free course for people with some coding experience
- [Machine Learning Specialization](https://www.coursera.org/specializations/machine-learning-introduction) [AI] — Stanford Online and DeepLearning.AI, Offered by Stanford Online and DeepLearning.AI; description says enroll for free
- [BlueDot Impact](https://bluedot.org/) [AI] — BlueDot, Free courses on making AI go well, per its description
- [LLM Zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp) [AI] — DataTalksClub, Free online course on real-life LLM applications
- [MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) [AI] — DataTalksClub, Free MLOps course from DataTalks.Club
- [LLM Bootcamp (The Full Stack)](https://fullstackdeeplearning.com/llm-bootcamp/) [AI] — The Full Stack, Free recordings and materials on building LLM-powered apps
- [Made With ML](https://madewithml.com/) [AI] — Anyscale, Design, develop, deploy and iterate on production ML applications
- [Pinecone Learning Center](https://www.pinecone.io/learn/) [AI] — Pinecone, Guides on vector databases, embeddings, RAG and AI agents
- [LLM University (LLMU)](https://cohere.com/llmu) [AI] — Cohere, Cohere's hub of courses and guides for enterprise AI
- [Machine Learning (Google for Developers)](https://developers.google.com/machine-learning/crash-course) [AI] — Google, Google for Developers machine learning course page
- [Beginner: Introduction to Generative AI](https://www.skills.google/paths/118) [AI] _(verify)_ — Google Skills, Learning path from LLM fundamentals to responsible AI
- [Kaggle Learn](https://www.kaggle.com/learn) [AI] _(verify)_ — Kaggle, Page blocked by a bot check; contents unconfirmed

**University and MOOC course sites**

- [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) [AI] — Andrej Karpathy, Course on building neural networks from scratch, in code
- [nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero) [AI] — Andrej Karpathy, GitHub repository for Neural Networks: Zero to Hero
- [Stanford CS336: Language Modeling from Scratch (Spring 2026)](https://cs336.stanford.edu/) [AI] — Stanford, Official site with schedule, assignments and course materials
- [Stanford CS224N: Natural Language Processing with Deep Learning](https://web.stanford.edu/class/cs224n/) [AI] — Stanford, Course site for CS224N
- [CS25: Transformers United V6](https://web.stanford.edu/class/cs25/) [AI] — Stanford, Open to audit in person or by Zoom livestream
- [CS 329S course site](https://stanford-cs329s.github.io/) [AI] — Stanford, Lecture notes became the book Designing Machine Learning Systems
- [Large Language Model Agents MOOC (Fall 2024)](https://llmagents-learning.org/f24) [AI] — Berkeley RDI, Course site for the Fall 2024 LLM agents MOOC
- [Advanced Large Language Model Agents MOOC (Spring 2025)](https://llmagents-learning.org/sp25) [AI] — Berkeley RDI, Course site; the page says the course has completed
- [Agentic AI MOOC (Fall 2025)](https://agenticai-learning.org/f25) [AI] — Berkeley RDI, Course site with instructors and guest lecturers
- [MIT 6.5940 TinyML and Efficient Deep Learning Computing (Fall 2024)](https://hanlab.mit.edu/courses/2024-fall-65940) [AI] — MIT HAN Lab, Efficient machine learning and systems techniques
- [Deep Learning Systems](https://dlsyscourse.org/) [AI] — CMU, Course site for Fall 2026, Algorithms and Implementation

**DeepLearning.AI: catalog**

- [DeepLearning.AI course catalog](https://www.deeplearning.ai/courses) [AI] — DeepLearning.AI, Catalog of the courses listed below

**DeepLearning.AI: prompting, structured output and LangChain basics**

- [ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/courses/chatgpt-prompt-eng) [AI] — DeepLearning.AI, Prompting: summarizing, inferring, transforming and expanding text
- [Building Systems with the ChatGPT API](https://www.deeplearning.ai/courses/chatgpt-building-system) [AI] — DeepLearning.AI, Chain LLM calls and evaluate inputs and outputs for safety
- [Getting Structured LLM Output](https://www.deeplearning.ai/courses/getting-structured-llm-output) [AI] — DeepLearning.AI, Generate structured outputs for production-ready LLM software
- [Pydantic for LLM Workflows](https://www.deeplearning.ai/courses/pydantic-for-llm-workflows) [AI] — DeepLearning.AI, Structured outputs and validated data with Pydantic
- [Function-calling and data extraction with LLMs](https://www.deeplearning.ai/courses/function-calling-and-data-extraction-with-llms) [AI] — DeepLearning.AI, Apply function-calling to expand LLM and agent capabilities
- [LangChain for LLM Application Development](https://www.deeplearning.ai/courses/langchain) [AI] — DeepLearning.AI, Prompts, parsing, memory, chains, question answering and agents
- [LangChain Chat with Your Data](https://www.deeplearning.ai/courses/langchain-chat-with-your-data) [AI] — DeepLearning.AI, Chatbot over private documents, taught by Harrison Chase
- [Functions, Tools and Agents with LangChain](https://www.deeplearning.ai/courses/functions-tools-agents-langchain) [AI] — DeepLearning.AI, LLM API advances and LangChain Expression Language (LCEL)
- [Improving Accuracy of LLM Applications](https://www.deeplearning.ai/courses/improving-accuracy-of-llm-applications) [AI] — DeepLearning.AI, Improve accuracy with evaluation, prompting and memory tuning

**DeepLearning.AI: RAG, embeddings and vector search**

- [Building and Evaluating Advanced RAG](https://www.deeplearning.ai/courses/building-evaluating-advanced-rag) [AI] — DeepLearning.AI, Sentence-window and auto-merging retrieval, plus pipeline evaluation
- [Advanced Retrieval for AI with Chroma](https://www.deeplearning.ai/courses/advanced-retrieval-for-ai) [AI] — DeepLearning.AI, Improve retrieved results and use LLMs to improve queries
- [Knowledge Graphs for RAG](https://www.deeplearning.ai/courses/knowledge-graphs-rag) [AI] — DeepLearning.AI, Knowledge graphs for RAG using Neo4j's Cypher query language
- [Vector Databases: from Embeddings to Applications](https://www.deeplearning.ai/courses/vector-databases-embeddings-applications) [AI] — DeepLearning.AI, Hybrid and multilingual search applications on vector databases
- [Building Applications with Vector Databases](https://www.deeplearning.ai/courses/building-applications-vector-databases) [AI] — DeepLearning.AI, Six applications including semantic search, RAG and anomaly detection
- [Large Language Models with Semantic Search](https://www.deeplearning.ai/courses/large-language-models-semantic-search) [AI] — DeepLearning.AI, Cohere Rerank and embeddings for dense retrieval
- [Understanding and Applying Text Embeddings](https://www.deeplearning.ai/courses/google-cloud-vertex-ai) [AI] — DeepLearning.AI, Text embeddings for sentence and paragraph meaning
- [Embedding Models: from Architecture to Implementation](https://www.deeplearning.ai/courses/embedding-models-from-architecture-to-implementation) [AI] — DeepLearning.AI, Build embedding models and semantic retrieval systems
- [Retrieval Optimization: Tokenization to Vector Quantization](https://www.deeplearning.ai/courses/retrieval-optimization-from-tokenization-to-vector-quantization) [AI] — DeepLearning.AI, Faster, more relevant vector search for LLM applications
- [Building Agentic RAG with Llamaindex](https://www.deeplearning.ai/courses/building-agentic-rag-with-llamaindex) [AI] — DeepLearning.AI, Agentic RAG with LlamaIndex for document Q&A and summarization
- [Semantic Caching for AI Agents](https://www.deeplearning.ai/courses/semantic-caching-for-ai-agents) [AI] — DeepLearning.AI, Reuse responses by meaning to cut agent latency and cost
- [Preprocessing Unstructured Data for LLM Applications](https://www.deeplearning.ai/courses/preprocessing-unstructured-data-for-llm-applications) [AI] — DeepLearning.AI, Extract and normalize PDFs, PowerPoints and HTML for RAG
- [Prompt Compression and Query Optimization](https://www.deeplearning.ai/courses/prompt-compression-and-query-optimization) [AI] — DeepLearning.AI, Optimize efficiency, security, speed and cost of RAG applications
- [Building Multimodal Search and RAG](https://www.deeplearning.ai/courses/building-multimodal-search-and-rag) [AI] — DeepLearning.AI, Multimodal retrieval and generation for search and RAG

**DeepLearning.AI: agents, memory, MCP and orchestration**

- [AI Agents in LangGraph](https://www.deeplearning.ai/courses/ai-agents-in-langgraph) [AI] — DeepLearning.AI, Agentic workflows with LangGraph and Tavily agentic search
- [Long-Term Agentic Memory With LangGraph](https://www.deeplearning.ai/courses/long-term-agentic-memory-with-langgraph) [AI] — DeepLearning.AI, Agents with long-term memory using LangGraph and LangMem
- [LLMs as Operating Systems: Agent Memory](https://www.deeplearning.ai/courses/llms-as-operating-systems-agent-memory) [AI] — DeepLearning.AI, MemGPT agents that manage their own memory
- [Multi AI Agent Systems with crewAI](https://www.deeplearning.ai/courses/multi-ai-agent-systems-with-crewai) [AI] — DeepLearning.AI, Teams of AI agents for business workflows with crewAI
- [AI Agentic Design Patterns with AutoGen](https://www.deeplearning.ai/courses/ai-agentic-design-patterns-with-autogen) [AI] — DeepLearning.AI, Multi-agent systems with diverse roles using AutoGen
- [Building Code Agents with Hugging Face smolagents](https://www.deeplearning.ai/courses/building-code-agents-with-hugging-face-smolagents) [AI] — DeepLearning.AI, Agents that write and execute code with smolagents
- [Building Coding Agents with Tool Execution](https://www.deeplearning.ai/courses/building-coding-agents-with-tool-execution) [AI] — DeepLearning.AI, Coding agents running in sandboxed cloud environments
- [Building AI Browser Agents](https://www.deeplearning.ai/courses/building-ai-browser-agents) [AI] — DeepLearning.AI, Agents that navigate websites, and how to make them reliable
- [Building toward Computer Use with Anthropic](https://www.deeplearning.ai/courses/building-toward-computer-use-with-anthropic) [AI] — DeepLearning.AI, How an AI assistant is built to use computers
- [MCP: Build Rich-Context AI Apps with Anthropic](https://www.deeplearning.ai/courses/mcp-build-rich-context-ai-apps-with-anthropic) [AI] — DeepLearning.AI, AI apps that access tools, data and prompts through MCP
- [Claude Code: A Highly Agentic Coding Assistant](https://www.deeplearning.ai/courses/claude-code-a-highly-agentic-coding-assistant) [AI] — DeepLearning.AI, Explore, build and refine codebases with Claude Code
- [DSPy: Build and Optimize Agentic Apps](https://www.deeplearning.ai/courses/dspy-build-optimize-agentic-apps) [AI] — DeepLearning.AI, Build, debug and optimize agents using DSPy and MLflow
- [Orchestrating Workflows for GenAI Applications](https://www.deeplearning.ai/courses/orchestrating-workflows-for-genai-applications) [AI] — DeepLearning.AI, Turn a GenAI prototype into an Apache Airflow pipeline
- [Event-Driven Agentic Document Workflows](https://www.deeplearning.ai/courses/event-driven-agentic-document-workflows) [AI] — DeepLearning.AI, Document workflows using RAG and human-in-the-loop feedback
- [Building and Evaluating Data Agents](https://www.deeplearning.ai/courses/building-and-evaluating-data-agents) [AI] — DeepLearning.AI, Multi-agent system that plans, connects to data and gives insights
- [Governing AI Agents](https://www.deeplearning.ai/courses/governing-ai-agents) [AI] — DeepLearning.AI, Integrate data governance into an agent's workflow
- [Building AI Voice Agents for Production](https://www.deeplearning.ai/courses/building-ai-voice-agents-for-production) [AI] — DeepLearning.AI, Responsive, scalable AI voice applications
- [Agentic Knowledge Graph Construction](https://www.deeplearning.ai/courses/agentic-knowledge-graph-construction) [AI] — DeepLearning.AI, Multi-agent system that constructs a knowledge graph
- [Nvidia’s NeMo Agent Toolkit: Making Agents Reliable](https://www.deeplearning.ai/courses/nvidia-nat-making-agents-reliable) [AI] — DeepLearning.AI, Observability, evaluation and deployment for production-ready agents

**DeepLearning.AI: evals, safety and LLMOps**

- [Evaluating AI Agents](https://www.deeplearning.ai/courses/evaluating-ai-agents) [AI] — DeepLearning.AI, Systematically evaluate, improve and iterate on AI agents
- [Evaluating and Debugging Generative AI](https://www.deeplearning.ai/courses/evaluating-debugging-generative-ai) [AI] — DeepLearning.AI, MLOps tools for versioning, debugging and experimenting
- [Quality and Safety for LLM Applications](https://www.deeplearning.ai/courses/quality-safety-llm-applications) [AI] — DeepLearning.AI, Evaluate the safety and security of LLM applications
- [Red Teaming LLM Applications](https://www.deeplearning.ai/courses/red-teaming-llm-applications) [AI] — DeepLearning.AI, Red teaming to find and evaluate LLM application vulnerabilities
- [Safe and reliable AI via guardrails](https://www.deeplearning.ai/courses/safe-and-reliable-ai-via-guardrails) [AI] — DeepLearning.AI, Add guardrails to move LLM apps beyond proof-of-concept
- [Automated Testing for LLMOps](https://www.deeplearning.ai/courses/automated-testing-llmops) [AI] — DeepLearning.AI, CI pipeline that evaluates LLM applications on every change
- [LLMOps](https://www.deeplearning.ai/courses/llmops) [AI] — DeepLearning.AI, LLMOps practices to fine-tune and deploy an LLM

**DeepLearning.AI: models, fine-tuning, serving and quantization**

- [How Transformer LLMs Work](https://www.deeplearning.ai/courses/how-transformer-llms-work) [AI] — DeepLearning.AI, The transformer architecture that powers LLMs
- [Attention in Transformers: Concepts and Code in PyTorch](https://www.deeplearning.ai/courses/attention-in-transformers-concepts-and-code-in-pytorch) [AI] — DeepLearning.AI, Implement the attention mechanism in PyTorch
- [Pretraining LLMs](https://www.deeplearning.ai/courses/pretraining-llms) [AI] — DeepLearning.AI, Essential steps to pretrain an LLM from scratch
- [Finetuning Large Language Models](https://www.deeplearning.ai/courses/finetuning-large-language-models) [AI] — DeepLearning.AI, Finetuning versus prompting, data preparation, training and evaluation
- [Post-training of LLMs](https://www.deeplearning.ai/courses/post-training-of-llms) [AI] — DeepLearning.AI, SFT, DPO and online RL for adapting LLMs
- [Reinforcement Learning From Human Feedback](https://www.deeplearning.ai/courses/reinforcement-learning-from-human-feedback) [AI] — DeepLearning.AI, RLHF tuning and evaluation, fine-tuning Llama 2
- [Reinforcement Fine-Tuning LLMs With GRPO](https://www.deeplearning.ai/courses/reinforcement-fine-tuning-llms-grpo) [AI] — DeepLearning.AI, Improve LLM reasoning with reward functions and reinforcement fine-tuning
- [Efficiently Serving LLMs](https://www.deeplearning.ai/courses/efficiently-serving-llms) [AI] — DeepLearning.AI, Next-token prediction, KV caching and serving many users
- [Quantization Fundamentals with Hugging Face](https://www.deeplearning.ai/courses/quantization-fundamentals) [AI] — DeepLearning.AI, Quantize open-source models with Transformers and Quanto
- [Quantization in Depth](https://www.deeplearning.ai/courses/quantization-in-depth) [AI] — DeepLearning.AI, Linear quantization variants: symmetric versus asymmetric, different granularities
- [Open Source Models with Hugging Face](https://www.deeplearning.ai/courses/open-source-models-hugging-face) [AI] — DeepLearning.AI, Build AI apps with open-source models and Hugging Face tools
- [AI Python for Beginners](https://www.deeplearning.ai/courses/ai-python-for-beginners) [AI] — DeepLearning.AI, Python with AI assistance for writing, testing and debugging

**DeepLearning.AI: longer courses whose pages say you can audit for free (no certificate)**

- [Agentic AI](https://www.deeplearning.ai/courses/agentic-ai) [AI] — DeepLearning.AI, Andrew Ng's course on iterative, multi-step agentic workflows
- [Retrieval Augmented Generation (RAG)](https://www.deeplearning.ai/courses/retrieval-augmented-generation) [AI] — DeepLearning.AI, Production RAG from architecture to evaluation; free first-module preview
- [Generative AI with Large Language Models](https://www.deeplearning.ai/courses/generative-ai-with-llms) [AI] — DeepLearning.AI, GenAI lifecycle, transformers, training and tuning; first module free to preview
- [Build with Andrew](https://www.deeplearning.ai/courses/build-with-andrew) [AI] — DeepLearning.AI, For non-coders: under 30 minutes, describe an idea and get an app

**DeepLearning.AI: newer courses with access terms not confirmed**

- [Context Engineering](https://www.deeplearning.ai/courses/context-engineering) [AI] _(verify)_ — DeepLearning.AI, Context for agents, built with Chroma and taught by Jeff Huber
- [Agent Skills with Anthropic](https://www.deeplearning.ai/courses/agent-skills-with-anthropic) [AI] _(verify)_ — DeepLearning.AI, Equip agents with expert on-demand knowledge
- [A2A: The Agent2Agent Protocol](https://www.deeplearning.ai/courses/a2a-the-agent2agent-protocol) [AI] _(verify)_ — DeepLearning.AI, Connect agents across frameworks and teams using A2A
- [Agent Harness Engineering: Build an agent by wrapping an LLM with a harness](https://www.deeplearning.ai/courses/agent-harness-engineering) [AI] _(verify)_ — DeepLearning.AI, Wrap an LLM in code that calls it in a loop
- [Agent Memory: Building Memory-Aware Agents](https://www.deeplearning.ai/courses/agent-memory-building-memory-aware-agents) [AI] _(verify)_ — DeepLearning.AI, Memory system to store, retrieve and refine knowledge across sessions
- [Evaluating and Improving Agentic Applications](https://www.deeplearning.ai/courses/evaluating-and-improving-agentic-applications) [AI] _(verify)_ — DeepLearning.AI, Tests and validated LLM judges for grading agents
- [Spec-Driven Development with Coding Agents](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents) [AI] _(verify)_ — DeepLearning.AI, Write clear specs for coding agents instead of vibe coding
- [Fast & Efficient LLM Inference with vLLM](https://www.deeplearning.ai/courses/fast-and-efficient-llm-inference-with-vllm) [AI] _(verify)_ — DeepLearning.AI, Optimize, deploy and benchmark an open-source LLM with vLLM
- [Transformers in Practice](https://www.deeplearning.ai/courses/transformers-in-practice) [AI] _(verify)_ — DeepLearning.AI, Taught by Sharon Zhou: reason about and debug model behavior
- [Fine-tuning & RL for LLMs: Intro to Post-training](https://www.deeplearning.ai/courses/fine-tuning-and-reinforcement-learning-for-llms-intro-to-post-training) [AI] _(verify)_ — DeepLearning.AI, Fine-tuning and RL to shape behavior and reasoning
- [Machine Learning in Production](https://www.deeplearning.ai/courses/machine-learning-in-production) [AI] _(verify)_ — DeepLearning.AI, Design an ML production system: scoping, data, modeling, deployment

### 7.5 Channels
- [Andrej Karpathy (@AndrejKarpathy)](https://www.youtube.com/@AndrejKarpathy) [AI] — ~1.81M subscribers, Zero to Hero series, GPT-2 and tokenizer builds, LLM talks
- [3Blue1Brown (@3blue1brown)](https://www.youtube.com/@3blue1brown) [AI] — ~8.84M subscribers, Visual math and CS, including the neural network and transformer chapters
- [Stanford Online (@stanfordonline)](https://www.youtube.com/@stanfordonline) [AI] — ~1.39M subscribers, Stanford School of Engineering's portal for academic and professional education
- [StatQuest with Josh Starmer (@statquest)](https://www.youtube.com/@statquest) [AI] — ~1.73M subscribers, Statistics, machine learning, data science and AI explained in small steps
- [Umar Jamil (@umarjamilai)](https://www.youtube.com/@umarjamilai) [AI] — ~94.3K subscribers, Machine learning engineer teaching deep learning, with from-scratch coding videos
- [Yannic Kilcher (@YannicKilcher)](https://www.youtube.com/@YannicKilcher) [AI] — ~334K subscribers, Machine learning research paper videos and AI community issues
- [Sebastian Raschka (@SebastianRaschka)](https://www.youtube.com/@SebastianRaschka) [AI] — ~104K subscribers, LLM research engineer; author of Build a Large Language Model From Scratch
- [Jay Alammar (@arp_ai)](https://www.youtube.com/@arp_ai) [AI] — ~65.6K subscribers, Jay Alammar's videos, including the Illustrated Word2vec and LLM agents talks
- [LangChain (@LangChain)](https://www.youtube.com/@LangChain) [AI] — ~213K subscribers, LangChain channel with Academy course videos and conference talks
- [Hugging Face (@HuggingFace)](https://www.youtube.com/@HuggingFace) [AI] — ~156K subscribers, Hugging Face channel hosting the Agents, MCP and deep RL courses
- [Sam Witteveen (@samwitteveenai)](https://www.youtube.com/@samwitteveenai) [AI] — ~148K subscribers, Deep learning practitioner since 2014; AI agents and LangGraph series
- [Latent Space (@LatentSpacePod)](https://www.youtube.com/@LatentSpacePod) [AI] — ~562K subscribers, Podcast and newsletter where AI Engineers talk models, tools and ideas
- [GPU MODE (@GPUMODE)](https://www.youtube.com/@GPUMODE) [AI] — ~35.5K subscribers, GPU reading group and community, created by Mark Saroufim and Andreas Köpf
- [Berkeley RDI (@BerkeleyRDI)](https://www.youtube.com/@BerkeleyRDI) [AI] — ~42.3K subscribers, UC Berkeley RDI: agentic AI MOOCs and the Agentic AI Summit
- [The Full Stack (@The_Full_Stack)](https://www.youtube.com/@The_Full_Stack) [AI] — ~36.8K subscribers, News, courses and community for people working with AI agents
- [DataTalksClub (@DataTalksClub)](https://www.youtube.com/@DataTalksClub) [AI] — ~86.8K subscribers, Data professionals community behind the LLM and MLOps Zoomcamps
- [Jeremy Howard (@howardjeremyp)](https://www.youtube.com/@howardjeremyp) [AI] — ~151K subscribers, Free deep learning courses from Jeremy Howard, per the channel description
- [Alexander Amini (@AAmini)](https://www.youtube.com/@AAmini) [AI] — ~359K subscribers, Alexander Amini's channel with the MIT 6.S191 deep learning lectures
- [DeepLearningAI (@DeepLearningAI)](https://www.youtube.com/@DeepLearningAI) [AI] — ~754K subscribers, Official DeepLearning.AI channel with course videos and recorded events
- [Anthropic (@anthropic-ai)](https://www.youtube.com/@anthropic-ai) [AI] — ~885K subscribers, AI safety and research company; talks on Claude, MCP, agents and interpretability
- [OpenAI (@OpenAI)](https://www.youtube.com/@OpenAI) [AI] — ~2.2M subscribers, Mission: AGI that benefits humanity; hosts the Intro to Agent Builder video
- [AI Engineer (@aiDotEngineer)](https://www.youtube.com/@aiDotEngineer) [AI] — ~1.11M subscribers, AI Engineer events turned into free learning content: talks and workshops

## 8. Interview prep, from coding rounds to AI and leadership

Interview material for general system design is in section 2. This section adds lab-specific processes, AI and ML design walkthroughs, behavioral and leadership prep, and coding practice.

### 8.1 Standout single videos (start here)
- [AI System Design: Design ChatGPT](https://www.youtube.com/watch?v=2ynr8i0pY7Q) [AI] — Aced (formerly Exponent), AI system design walkthrough: designing ChatGPT
- [AI System Design Mock Interview: Design Claude Code](https://www.youtube.com/watch?v=20pf1nnpXnM) [AI] — Aced (formerly Exponent), AI system design mock interview on designing Claude Code
- [Anthropic Software Engineer Interview Process and Questions](https://www.youtube.com/watch?v=6Dx2EOh53VQ) [AI] — Aced (formerly Exponent), Covers Anthropic's software engineer interview process and questions
- [OpenAI Software Engineer Interview Process](https://www.youtube.com/watch?v=MDpiy0vi-vY) [AI] — Aced (formerly Exponent), Covers OpenAI's software engineer interview process
- [AI Coding Interview w/ Meta Staff Engineer](https://www.youtube.com/watch?v=A1kX8fJx53c) [AI] — Hello Interview, AI coding interview with a Meta staff engineer
- [Behavioral Interview: Common Questions Broken Down by Ex-Meta & Amazon Senior Managers](https://www.youtube.com/watch?v=CAda15Tawlg) — Hello Interview, Common behavioral questions broken down by ex-Meta and Amazon managers
- [Confessions from a Big Tech Hiring Manager: Tips for Software Engineering Interviews](https://www.youtube.com/watch?v=vFOw_m5zNCs) — The Pragmatic Engineer, A Big Tech hiring manager's tips for software engineering interviews
- [I gave 15 Forward Deployed Engineer Interviews. Here's what they ask.](https://www.youtube.com/watch?v=VnIDWlOzb6s) [AI] — Anu Sharma, What forward deployed engineer interviews ask, from someone who gave 15

### 8.2 AI and ML system design walkthroughs
- [Design ChatGPT - System Design Mock Interview (with eBay EM)](https://www.youtube.com/watch?v=I9-PUPYZyiw) [AI] — Aced (formerly Exponent), Design ChatGPT mock interview with an eBay engineering manager
- [Design YouTube Recommendation System: Systems Design Interview with a Google Engineer](https://www.youtube.com/watch?v=qHNlmSnxal0) [AI] — interviewing.io, Recommendation system design interview with a Google engineer
- [Harmful Content Detection / Content Moderation: ML System Design Problem Breakdown](https://www.youtube.com/watch?v=9KUC_nHydZg) [AI] — Hello Interview, ML system design breakdown for harmful content detection
- [Bot Detection: ML System Design Problem Breakdown](https://www.youtube.com/watch?v=wI4L11EoW3I) [AI] — Hello Interview, ML system design breakdown for bot detection
- [Embeddings Explained for ML Engineering Interviews](https://www.youtube.com/watch?v=zColCgWc3NY) [AI] — Hello Interview, Embeddings background aimed at ML engineering interviews
- [Vector Databases Explained for System Design Interviews](https://www.youtube.com/watch?v=Fq73E8DQprc) [AI] — Hello Interview, Vector databases background aimed at system design interviews

### 8.3 Senior and lead track
- [What is a Principal Engineer at Amazon? With Steve Huynh](https://www.youtube.com/watch?v=vZGycBUc1vM) — The Pragmatic Engineer, Steve Huynh on what a principal engineer does at Amazon
- [Technical leadership and glue work](https://www.youtube.com/watch?v=KClAPipnKqw) — Tanya Reilly (LeadDev New York), Tanya Reilly's LeadDev talk on technical leadership and glue work
- [The revised rules of engineering management with Will Larson](https://www.youtube.com/watch?v=Prl858_AovM) — The Pragmatic Engineer, Will Larson on the revised rules of engineering management
- [Staff Engineer: Leadership beyond the management track](https://staffeng.com/) — Will Larson, Branch after Senior: management or technical path to Staff Engineer

### 8.4 Playlists

**AI, ML and forward deployed interview prep**

- [ML System Design Walkthroughs](https://www.youtube.com/playlist?list=PL5q3E8eRUieVx_cUnx-pFiIi4b04RvKgB) [AI] — Hello Interview, Hello Interview's ML system design problem walkthroughs
- [Machine Learning](https://www.youtube.com/playlist?list=PLm6XThSMgu_HIAImyxahaH0Vq0vyAwtao) [AI] — interviewing.io, interviewing.io's machine learning interview playlist
- [Machine Learning Interview Prep](https://www.youtube.com/playlist?list=PLrtCHHeadkHqYX7O5cjHeWHzH2jzQqWg5) [AI] — Aced (formerly Exponent), Aced's machine learning interview prep playlist
- [AI Interviews & Trends](https://www.youtube.com/playlist?list=PLrtCHHeadkHpD297J5dIxol2Exn_PdU12) [AI] — Aced (formerly Exponent), Aced's playlist on AI interviews and trends
- [Forward Deployed Engineer Interview Prep](https://www.youtube.com/playlist?list=PLrtCHHeadkHqIG9GGyyaJRpVT4vnPWbk3) [AI] — Aced (formerly Exponent), Aced's forward deployed engineer interview prep playlist

**Behavioral**

- [Behavioral](https://www.youtube.com/playlist?list=PLm6XThSMgu_F7qBnIVsM1b80rhgwAd37W) — interviewing.io, interviewing.io's behavioral interview playlist
- [Behavioral Interview Prep](https://www.youtube.com/playlist?list=PLrtCHHeadkHoz6FF4gL9eb0PFrFDoNhzw) — Aced (formerly Exponent), Aced's behavioral interview prep playlist

**Coding and algorithms**

- [Interview Prep](https://www.youtube.com/playlist?list=PLot-Xpze53lcBX3BPCUoqlt4-KL-3XFHz) — NeetCode, NeetCode's interview prep playlist
- [NeetCode 250](https://www.youtube.com/playlist?list=PLot-Xpze53ldOyuteC44ap08G1YvCc0Gy) — NeetCode, NeetCode's 250-problem list, worked in video
- [NeetCode 150 - Review](https://www.youtube.com/playlist?list=PLot-Xpze53lfJlNm5S0fq3AmoyugNGqPk) — NeetCode, NeetCode's 150-problem list, as a review playlist
- [Leetcode BLIND-75 Solutions](https://www.youtube.com/playlist?list=PLot-Xpze53ldVwtstag2TL4HQhAnC8ATf) — NeetCode, Solutions to the Blind 75 LeetCode list
- [MIT 6.006 Introduction to Algorithms, Spring 2020](https://www.youtube.com/playlist?list=PLUl4u3cNGP63EdVPNLG3ToM6LaEUuStEY) — MIT OpenCourseWare, Full Spring 2020 lecture series on algorithms

### 8.5 Free sites and references
- [Machine Learning System Design in a Hurry](https://www.hellointerview.com/learn/ml-system-design/in-a-hurry/introduction) [AI] — Hello Interview, ML system design essentials; the page is partly Premium
- [Introduction to Machine Learning Interviews Book](https://huyenchip.com/ml-interviews-book/) [AI] — Chip Huyen, Machine learning interviews book, hosted on Chip Huyen's site
- [machine-learning-systems-design](https://github.com/chiphuyen/machine-learning-systems-design) [AI] — Chip Huyen, Booklet on machine learning systems design, with exercises
- [Tech Interview Handbook](https://www.techinterviewhandbook.org/) — Tech Interview Handbook, Free curated interview preparation materials for busy people
- [tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) — yangshun on GitHub, Curated coding interview preparation materials for busy software engineers
- [NeetCode Roadmap](https://neetcode.io/roadmap) _(verify)_ — NeetCode, Structured courses and 1,000+ problems; free access not confirmed
- [Learning Center (interview guides)](https://www.interviewing.io/guides) — interviewing.io, Interview prep, company hiring processes and salary negotiation materials
- [VisuAlgo](https://visualgo.net/en) — Steven Halim (NUS), Steven Halim's NUS tool for learning data structures and algorithms
- [CSES Problem Set](https://cses.fi/problemset/) — CSES, Task list starting with introductory problems, with solve statistics
- [Introduction to Algorithms (6.006, Spring 2020)](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) — MIT OpenCourseWare, Taught by Demaine, Ku and Solomon; course page with materials

### 8.6 Channels

**Coding interviews and algorithms**

- [NeetCode (@NeetCode)](https://www.youtube.com/@NeetCode) — ~1.13M subscribers, Technical interview preparation; the description points to neetcode.io
- [NeetCodeIO (@NeetCodeIO)](https://www.youtube.com/@NeetCodeIO) — ~353K subscribers, Hosts NeetCode's system design interview playlists and crash courses
- [take U forward (@takeUforward)](https://www.youtube.com/@takeUforward) — ~1.14M subscribers, Educator Raj (Striver), a software engineer who worked at Google and Amazon
- [WilliamFiset (@WilliamFiset-videos)](https://www.youtube.com/@WilliamFiset-videos) — ~229K subscribers, Educational computer science and mathematics videos
- [Back To Back SWE (@BackToBackSWE)](https://www.youtube.com/@BackToBackSWE) — ~253K subscribers, Initiative adding to the community of programming interview preparation
- [Abdul Bari (@abdul_bari)](https://www.youtube.com/@abdul_bari) — ~1.33M subscribers, Difficult computer science topics explained simply and in detail

**Mock interviews, interview processes and engineering leadership**

- [interviewing.io (@interviewingio)](https://www.youtube.com/@interviewingio) — ~94.6K subscribers, Anonymous interviews and mentorship sessions with feedback from senior engineers
- [Aced (formerly Exponent) (@aced_io)](https://www.youtube.com/@aced_io) [AI] — ~514K subscribers, Tech interview prep: courses, coaching and practice
- [The Pragmatic Engineer (@pragmaticengineer)](https://www.youtube.com/@pragmaticengineer) — ~566K subscribers, Interviews about software engineering, Big Tech and startups

## Appendix. Dead handles and URLs that do NOT work (verified 2026-12-17)

Every handle and URL below was fetched on 2026-12-17. Do not use the left-hand form. A replacement follows the arrow only where one was verified, and each replacement is already used in the sections above.

### A.1 Channel handles that return 404 (no such channel)
- @GOTOConferences -> use @GOTO-
- @MITOpenCourseWare -> use @mitocw
- @USENIXAssociation -> use @UsenixOrg
- @alexxubyte -> use @ByteByteGo (the channel description says Alex Xu and Sahn Lam manage it)
- @Gaurav-Sen -> use @gkcs
- @AnthropicAI -> use @anthropic-ai
- @fastai, @fastdotai, @jeremyphoward, @jph00 -> use @howardjeremyp
- @jayalammar, @JayAlammar -> use @arp_ai (channel title Jay Alammar)
- @fullstackdeeplearning -> use @The_Full_Stack
- @SystemsWeLove -> no such channel; the related verified channel is @PapersWeLove (section 3.5)
- @interviewing.io -> use @interviewingio
- @Abhishek.Veeramalla -> use @AbhishekVeeramalla
- @ExponentTV -> use @aced_io (Aced, formerly Exponent)
- @honeycomb-io, @honeycomb_io -> use @honeycombio
- @MartinKleppmann, @hamelhusain, @HamelHusain, @TechInterviewHandbook -> no verified channel found; link the individual talks or sites instead
- @GoogleSRE, @sre_google -> no such channel; the only Google SRE channel found is @GoogleSREProdcast, a podcast channel, not used here

### A.2 Handles that resolve, but to the WRONG channel
- @Honeycomb -> a musician and beatboxer (Gable Johnson III); use @honeycombio
- @honeycombhq -> "Honeycomb HQ by Clogenta", a 3-subscriber marketing channel; use @honeycombio
- @HelloInterview -> an unrelated Hindi-language channel (24 subscribers); use @hello_interview
- @USENIX -> music videos, not conference talks; use @UsenixOrg
- @gauravsen, @GauravSen -> a 5-video channel with 44 subscribers; use @gkcs
- @AIEngineer -> a photographer's channel (6 subscribers); use @aiDotEngineer
- @OpenTelemetry -> a 2-subscriber channel named "Otel" whose one video is "English Songs"; use @otel-official
- @AbdulBari -> a different 32-subscriber "Abdul Bari" channel; use @abdul_bari
- @Exponent -> a 12-subscriber channel named "exponent"; use @aced_io
- @tryexponent -> 99 subscribers; its description says the channel moved to @aced_io
- @JeremyHoward -> 19 subscribers; use @howardjeremyp
- @TheFullStack -> an Arduino and micro:bit channel (130 subscribers); use @The_Full_Stack
- @andypavlo -> a small "Andy Pavlo" channel (233 subscribers); the CMU lectures are on @CMUDatabaseGroup
- @ChipHuyen, @chiphuyen -> a near-empty channel (2 videos, description "Coming soon ..."); link the talks directly
- @simonw, @SimonWillison -> channels with no videos
- @qconferences -> QCon promo clips; the talks are on @InfoQ
- @PiyushGarg -> "Piyush Garg - Canada", a channel about Masters study in Canada
- @rayanslim -> "MAKER BUILDER MADMAN", unrelated
- @genenatalijr.4629, @hufsmissingsemester571 -> near-matches for Missing Semester (a personal-finance channel and a Korean university channel); use @MissingSemester

### A.3 URLs that failed or are unreliable
- https://15721.courses.cs.cmu.edu/spring2025/ -> 404; use the Spring 2024 page, https://15721.courses.cs.cmu.edu/spring2024/
- https://academy.claude.com/courses/claude-with-the-anthropic-api -> 404; use https://anthropic.skilljar.com/claude-with-the-anthropic-api
- https://cacm.acm.org/research/the-tail-at-scale/ -> 403 to non-browser clients; use https://research.google/pubs/the-tail-at-scale/
- https://www.cloudflare.com/learning/ -> 403 to non-browser clients; not used
- https://www.kaggle.com/learn -> serves a reCAPTCHA "Checking your browser" page to scripts; kept only as _(verify)_
- https://university.redis.io/ -> HTTP 200, but the page title reads "Flockjay"; kept only as _(verify)_
- https://wandb.ai/site/courses -> redirects to https://builders.coreweave.com/; not used
- https://github.com/karpathy/LLM101n -> archived repo whose README says "this course does not yet exist"; not used
- https://www.deeplearning.ai/short-courses/ (old URL pattern) -> now redirects to /courses/; use the /courses/ links in section 7.4

### A.4 Redirects, renamed pages and caveats on pages that do work
- https://anthropic.com/learn -> redirects to https://academy.claude.com/
- https://www.interviewing.io/guides -> redirects to https://interviewing.io/learn#interview-guides
- https://modelcontextprotocol.io/ -> redirects to a dated docs path (/docs/2026-07-28/getting-started/intro), so the target may move
- https://pdos.csail.mit.edu/6.824/ -> the course is now titled 6.5840; the YouTube lectures are the Spring 2020 6.824 series
- https://ocw.mit.edu/courses/6-824-distributed-computer-systems-engineering-spring-2006/ -> an older, different 6.824 course from 2006; not used
- https://15445.courses.cs.cmu.edu/ -> the Fall 2026 offering, whose lecture video links go to CMU's Panopto host rather than YouTube; the YouTube playlists in section 1 are Fall 2025 and Fall 2024
- https://www.hellointerview.com/learn/ml-system-design/in-a-hurry/introduction -> works, but some content is behind lock icons for Premium

### A.5 What the flags in the sections above mean
- _(verify)_ (15 lines): the page does not confirm free access or could not be read by a script. This covers 11 newer DeepLearning.AI courses that show only "Enroll Now", plus neetcode.io/roadmap, Kaggle Learn, Redis University and skills.google.
- _(page-verified only; embedding disabled)_ (8 lines): YouTube oEmbed returned 401 because the owner disabled embedding, so title and channel were confirmed from the watch or playlist page instead.
- One embed-disabled video (LPv1KfUXLCo) was dropped rather than listed.

### A.6 Known gaps (no official source found)
- Course sites linked without a verified official YouTube series: MIT 6.1810 (xv6), Stanford CS144 and CS:APP. The available 6.S081 YouTube copies are third-party. For Berkeley CS162 only Lecture 1, on the instructor's own channel (John Kubiatowicz), was verified.
- No YouTube copy of "The Tail at Scale" from an official channel; the Google Research page is linked instead.
- No official GPU MODE lectures playlist; the channel plus Lectures 1 and 3 are linked.
- Rob Pike's "Concurrency Is Not Parallelism": the only YouTube copy (oV9rvDllKEg) is a third-party re-upload, so go.dev/blog/waza-talk is linked.

---

_See also: [📚 Master resource list](README.md) · [🏢 Company engineering blogs](company-engineering-blogs.md) · [GitHub repos & roadmaps](github-repos.md) · [📚 AI/LLM resource list](../ai-engineering/resources.md). Watching is a supplement — anchor it with the [📅 12-week plan](../plan/12-week-plan.md)._
