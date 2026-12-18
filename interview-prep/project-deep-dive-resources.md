# Project Deep-Dive Round: CI/CD, Database Migrations, and ETL Resource Map

An exhaustive, **link-checked** reading map for the project deep-dive interview at Senior and Lead
level, the round where one real project is examined in depth, with CI/CD, database migrations, and
ETL or data pipelines as the three project families covered. The format is not standardized: the Aced
forward-deployed-engineer course defines the round as "a presentation and/or discussion around a
single project" that fills "an entire 45-minute round", IGotAnOffer describes Meta's version as
typically 45 minutes, and StaffEng describes a twenty-to-thirty-minute structured presentation as one
effective Staff-plus format. Meta's own 2022 engineering-leadership prep guide goes the other way,
describing its Technical Project Deep Dive as a 45-minute discussion rather than a presentation, with
slide decks discouraged. Pair it with [Behavioral & Leadership](behavioral.md), the
[System Design question bank](system-design-questions.md), the
[backend resource map](../backend/resources.md), and the [12-week plan](../plan/12-week-plan.md). This map is the
exhaustive companion to the [Project Deep-Dive primer](project-deep-dive.md) — start there for the how-to
(how the round works, the problem framings, how to tell the story), come here for the full reading list.

**How to read this**
- Each problem is a bold label, a one-line description, an italic *What good looks like:* line, and
  then one to three links.
- Within each **bold sub-label**, the first bullet is the top pick if you only want one.
- **[AI]** marks AI/LLM items (evals, RAG indexing, feature pipelines, AI-company interview variants) — skip it if out of scope.
- **(Premium)** marks a paid or partly paid page (only what the free view shows was checked), and
  **(Medium)** marks a Medium-hosted post that may show a login or metered prompt.
- _(verify)_ marks a canonical URL that automated checks couldn't confirm (bot-wall or TLS); the reasons
  are in [the notes at the bottom](#discarded-dead-and-unverified-links). Living docs drift — see
  [currency flags](#currency-flags-as-of-2026-12-17).

> **Verified 2026-12-17.** Every link here was fetched (HTTP 200 after redirects, page title checked), and every video confirmed via YouTube oEmbed. The handful of exceptions carry a _(verify)_ flag.
> Aced course pages (a single-page-app shell that returns 200 for any path) and Levels.fyi articles (405 "Human Verification" to curl) were confirmed through the Aced sitemap and a browser-style fetch (WebFetch) rather than a plain HTTP title check. MySQL manual pages answered curl with 403 "Technical Difficulties" on the first pass (a later recheck returned 200) and were also confirmed with WebFetch, and the titles of the two Meta PDFs were read from the first page of each file; see [the notes at the bottom](#discarded-dead-and-unverified-links).

**Jump to:** 1 [How the round works](#1-how-the-deep-dive-round-works) · 2 [CI/CD](#2-cicd-systems-real-problems) · 3 [DB migrations](#3-database-migrations-real-problems) · 4 [ETL and pipelines](#4-etl-and-data-pipelines-real-problems) · 5 [Telling the story](#5-telling-the-story-structure-artifacts-practice)

---

### 1. How the deep-dive round works

The round goes by several names (project deep dive, project retrospective, technical retrospective), and the sources below disagree on format, so each block answers one question and attributes its claims to the page that makes them. Most pages are vendor or practitioner guides; the company-authored ones are Meta's two 2022 leadership guides (copies hosted on IGotAnOffer's CDN), OpenAI's interview guide, and Anthropic's guidance on candidates' AI use.

**What the round is and how it is scored**

One past project is examined for about 45 minutes and scored on named competencies rather than on a single right answer.
*What good looks like:* Knows which competencies the chosen project can evidence (scope and impact, trade-offs, metrics, leadership, technical depth, self-awareness, communication) and which version of the round is running (technical or non-technical, discussion or presentation).

- [Meta Project Retrospective Interview (for EM and other roles) (IGotAnOffer)](https://igotanoffer.com/en/advice/meta-project-retrospective) — Describes the round as typically 45 minutes and "a discussion and not a presentation", splits it into technical and non-technical versions (an engineering manager can get both), lists seven scored areas, and names Senior and Staff software engineers (E6 and above) among the roles that get it; the sample questions are Glassdoor-derived and EM-focused. Last updated Oct 7, 2025.
- [What are FDE Project Deep Dives? (Aced)](https://www.aced.io/courses/fde-project-deep-dives/what-are-project-deep-dives) — Free lesson and the source of the "presentation and/or discussion around a single project" definition; expects technical depth plus business outcomes and slides, presented to one or two tech leads or engineers who go deep with follow-ups and tangents, and lists OpenAI, Cognition, Cohere, and Labelbox as companies that run it.
- [Introduction to Project Retrospective Questions (Aced)](https://www.aced.io/courses/project-retro/retro-intro) — Free lesson; calls the retrospective "also known as a technical deep-dive" and a conversational interview about a project worked on directly, cites Stripe (a presentation on a recent project), Dropbox (an hour-long deep-dive round), Airbnb, and Amazon (a 1-2 page written assignment before the onsite), and lists technical competencies, communication, and culture fit as the assessed areas. Written for engineering-manager candidates.

**Company-published round descriptions (Meta)**

Meta's own prep guides for the engineering-leadership loop describe the retrospective and deep-dive rounds in the company's words.
*What good looks like:* Treats the guides as one company's stated format for one loop (engineering leadership, 2022), prepares to move from high-level design to low-level detail with a diagram or whiteboard and no slide deck, and keeps the retrospective version from sinking into technical minutiae.

- [Software Engineering Leadership Onsite Interview Guide (Meta, via IGotAnOffer)](https://d3no4ktch0fdq4.cloudfront.net/public/course/files/SWE_engineering_leadership_-_onsite_guide.pdf) — PDF listing 45-minute onsite rounds, including a Project Retrospective (run by an engineering leader; requirements and planning, stakeholder negotiation, success metrics, design trade-offs, scaling; common errors are too much technical detail) and a Technical Project Deep Dive (run by a senior engineer; a discussion and not a presentation, slide decks discouraged, diagrams and whiteboarding welcome).
- [Software Engineering Leadership Initial Interview Guide (Meta, via IGotAnOffer)](https://d3no4ktch0fdq4.cloudfront.net/public/course/files/278974234_540863524067315_8253745447065436450_n5.pdf) — PDF for the earlier stage: a 45-minute discussion with an engineering manager that includes technical design and architecture, with sample questions on how a design was evaluated, how performance and scalability were tested, whether the design iterated, and what would be done differently.

**Variants by company and role**

The same idea appears as a presentation, a written assignment, a discussion, or a design round built around a migration, depending on the company and the level.
*What good looks like:* Asks the recruiter which variant is scheduled, then prepares the project at several depths: a short overview, a diagram-backed walk-through, and low-level detail on request.

- [Special Interview Types (Hello Interview)](https://www.hellointerview.com/learn/behavioral/course/special-interview-types) (Premium) — Lesson on adapting behavioral preparation to specialized rounds; its visible text names the "Project Deep Dive" alongside recruiter screens, cross-functional rounds, leadership interviews, and follow-up rounds, says each has different rules and expectations, and keeps the same three steps (decode the signal, select stories, deliver clearly).
- [Comparing interviews at 8 large tech companies (The Pragmatic Engineer)](https://blog.pragmaticengineer.com/comparing-interviews-at-8-large-tech-companies/) — One candidate's account (a Principal Software Engineer hire at Atlassian after 60-plus interviews at 11 companies): Salesforce's system-design round was a migration problem testing end-to-end ownership with customers at the centre, and the behavioral rounds were "make or break for levelling" at Staff-plus.
- **[AI]** [Tips for Anthropic Staff Engineer project deep dive interview (Hello Interview)](https://www.hellointerview.com/community/discussion/staff-engineer-deep-dive) — Per its title, a thread about a project deep dive for a Staff Engineer role at an AI lab; user-generated, so only the title was checked.

**AI-lab interview processes (company-published)**

What two AI labs state publicly about their loops and about candidate use of AI tools during them.
*What good looks like:* Reads the lab's own process page before the loop, notes which stages restrict AI assistance, and does not assume a project deep-dive round exists where the page does not list one.

- **[AI]** [Interview Guide (OpenAI)](https://openai.com/interview-guide/) — Process overview: résumé review, introductory calls, a skills-based assessment (pair coding, take-home projects, or technical tests), then 4-6 hours of final interviews with 4-6 people over 1-2 days; expectations for AI tools vary by interview. It does not name a project deep-dive round.
- **[AI]** [Guidance on Candidates' AI Usage (Anthropic)](https://www.anthropic.com/candidate-ai-guidance) — Last updated Jul 10, 2025; sets per-stage rules (a first draft written by the candidate for applications, no AI for take-homes or live interviews unless stated, AI welcome for preparation). It is a policy on AI use, not a description of round formats.

**How expectations change from Senior to Staff and Lead**

The same project story is read against a level: interviewers judge whether the scope of what was done matches a junior, senior, or staff engineer.
*What good looks like:* Picks a story whose scope already sits at the target level (multiple teams, ambiguity, technical risk), states the personal contribution explicitly, and shows leadership beyond pure technical work.

- [How candidates are evaluated in behavioral interviews at top tech companies (Tech Interview Handbook)](https://www.techinterviewhandbook.org/behavioral-interview-rubrics/) — Contributed by Lior Neu-ner (a former Meta engineering manager); lists the focus areas interviewers score, says that for each one they judge whether the scope of the situation fits a junior, senior, or staff engineer, and gives example questions and sample answers per area.
- [The Art of the Example: Nailing Your FAANG Behavioral Interview (Hello Interview)](https://www.hellointerview.com/blog/ace-faang-behavioral-interview) — Evan King, a former Meta tech lead, names not tailoring answers to the target level as the number one mistake and gives sample answers per level up to E6 (Staff/Principal); points to the free Story Builder tool.

**How Staff-plus loops are built**

Staff-plus loops are less standardized than Senior loops, and a project discussion or a presentation is one of the formats used to evaluate them.
*What good looks like:* Asks what the Staff-plus loop contains, prepares materials for any presentation round, and brings projects that show cross-team scope rather than only individual delivery.

- [Interviewing for Staff-plus roles (StaffEng)](https://staffeng.com/guides/interviewing-staff-plus-roles/) — Will Larson's guide says most companies struggle with Staff-plus loops (the loop may match a Senior loop or an engineering-manager loop with a coding question added), that without deep dives into past accomplishments or presentation opportunities it is hard to show Staff-plus expertise, and to prepare materials for any presentation interviews.
- [Staff-plus interview processes (StaffEng)](https://staffeng.com/guides/staff-plus-interview-process/) — Written for hiring teams; lists formats that surface Staff-plus signal: a structured presentation (twenty to thirty minutes on a narrow topic to a group of peers), a code review, data modeling and architecture, subject-matter expertise, and a mentorship panel.
- [Interviewing for Staff-plus roles. (Lethain)](https://lethain.com/interviewing-staff-plus-roles/) — The November 20, 2020 original of the StaffEng guide above, with the same text; useful for the surrounding staff-plus tag archive.

**Where the round sits in the loop**

A full loop mixes coding, system design, and behavioral or project rounds, and the project round is not always listed under its own name.
*What good looks like:* Maps each scheduled round to what it measures, expects the project discussion to carry much of the behavioral and leveling signal, and budgets preparation time across every round and not only the project.

- [Interview format at top companies (Tech Interview Handbook)](https://www.techinterviewhandbook.org/interview-formats-top-companies/) — Round-by-round formats for large employers, including an Airbnb loop with "1 x Past experience/project"; dated and front-end-skewed, with a COVID-era note, so formats should be confirmed with the recruiter.
- [A Senior Engineer's Guide to FAANG Interviews (interviewing.io)](https://interviewing.io/guides/hiring-process) — Part 1 scores how standardized each large employer's process is (a "Chaos Score" out of 20) and Part 2 walks through Meta, Amazon, Apple, Netflix, Google, and Microsoft; it has no project-round content, so it only sets context.
- [Interviewing as an Experienced SWE (Hello Interview)](https://www.hellointerview.com/blog/prepare-as-experienced-engineer) — Stefan Mai's overview of four preparation areas (coding, behavioral interviewing, system design, and company- or position-specific prep) and a budget of a couple of days to 2-3 weeks depending on how rusty the candidate is.

**Choosing the project**

The candidate is usually asked to pick the project, and an interviewer may instead zoom in on one listed on the resume, per the IGotAnOffer page above.
*What good looks like:* Ranks candidate projects against the target role's focus, picks one that was personally owned and defensible down to the reason behind each decision, and checks that nothing on the resume is a project that cannot be defended.

- [How to Choose Your Project (Aced)](https://www.aced.io/courses/fde-project-deep-dives/choose-deep-dive-project) (Premium) — Three filters in order: rank by relevance to the job description, check ownership (able to speak with authority on the project), and confirm depth in at least one area; the red-flag example is a candidate who could not explain why a certain tool was chosen, only that a manager decided it.
- [Brainstorming Project Retrospective Ideas (Aced)](https://www.aced.io/courses/project-retro/project-retro-brainstorming) (Premium) — Three steps (skills to highlight, a brainstormed list, the top three) and criteria of recency (past 2-3 years), measurable business impact, direct responsibility, complexity, and personal interest; written with engineering-manager candidates in mind.

**Which kinds of project read well, and which read poorly**

Opinions differ on whether certain project types, migrations in particular, make a strong subject, so the two sources below are one practitioner's view and one vendor's data.
*What good looks like:* For a migration project, opens with the old system's constraints and failure modes so the difficulty is visible, then shows the cutover plan, validation, and rollback instead of leaving the interviewer to infer why it was hard.

- [Guide to Technical Presentations / Retrospectives (Tony Wu)](https://tonygwu.medium.com/interview-prep-project-presentations-technical-retrospectives-4348a8467218) (Medium) — October 2023 post by a Director of Engineering (ex-Facebook, Uber, Twitter) separating "Technical Deep Dives" from "Technical/Project Presentations"; names six difficulty dimensions (scale, availability and reliability, latency and throughput, customers and business, security and privacy, multi-modal), favors 0-to-1, 1-to-10, well-known, and platform projects, advises against migrations and simple features because their complexity (operational overhead, feature parity, backfilling) is hard to convey without context, and covers pre-drawn diagrams and simple slides that lead with business context and constraints. One practitioner's opinion; the Salesforce migration round in the Pragmatic Engineer account above shows migrations are not off the table everywhere.
- [Stop memorizing STAR. Start selecting better stories. (interviewing.io)](https://interviewing.io/blog/stop-memorizing-star-for-behavioral-interviews-start-selecting-better-stories) — Gilad Naor (a former Meta and Amazon engineering leader and coach) argues that at senior-plus levels the choice of story matters more than its structure, backed by interviewing.io's own mock-interview data on candidates who passed but were recommended for a down-level (a vendor claim).

---

### 2. CI/CD systems: real problems

Each block below is one problem a CI/CD project tends to run into. Find the block closest to the project being presented, read the top pick, and check the *What good looks like* line against the project's own story.

**Flaky tests: root causes**

Tests that pass and fail on the same code, and the usual reasons behind that.
*What good looks like:* Names the cause class (shared state and test order, async waits, wall-clock time, remote services, leaked resources), shows how the flake rate was measured, and separates "the test is badly written" from "the product code has a real race".

- [Eradicating Non-Determinism in Tests (Martin Fowler)](https://martinfowler.com/articles/nonDeterminism.html) — Cause list (isolation, asynchronous behavior, remote services, time, resource leaks) plus the quarantine tactic.
- [Where do our flaky tests come from? (Google Testing Blog)](https://testing.googleblog.com/2017/04/where-do-our-flaky-tests-come-from.html) — Google's data on how flakiness rises with test size.
- [Flaky Tests at Google and How We Mitigate Them (Google Testing Blog)](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html) — How a very large CI system lives with flakiness and responds to it.

**Flaky tests: detection, quarantine, and ownership**

Finding flaky tests automatically and routing each one to an owner instead of relying on engineers to notice.
*What good looks like:* Detects by rerunning on the same commit plus statistical history, quarantines with an owner and an expiry so the quarantine list shrinks, and tracks the trend (flake rate, time lost to reruns) instead of running a one-off cleanup.

- [Taming Test Flakiness: How We Built a Scalable Tool to Detect and Manage Flaky Tests (Atlassian)](https://www.atlassian.com/blog/how-we-build/taming-test-flakiness-how-we-built-a-scalable-tool-to-detect-and-manage-flaky-tests) — Flakinator: retry- and Bayesian-based detection, automated quarantine, and ownership routed through Jira and Slack.
- [Handling Flaky Tests at Scale: Auto Detection & Suppression (Slack Engineering)](https://slack.engineering/handling-flaky-tests-at-scale-auto-detection-suppression/) — Automatic detection and suppression, judged against CI stability and time-to-merge.
- [Test Flakiness: Methods for identifying and dealing with flaky tests (Spotify Engineering)](https://engineering.atspotify.com/2019/11/test-flakiness-methods-for-identifying-and-dealing-with-flaky-tests) — Write-up of a 2019 Spotify talk on identification and handling methods.

**Flaky tests: build-health automation at platform scale**

Turning flake handling into a platform feature with before-and-after numbers.
*What good looks like:* Quantifies the change (share of commits hitting a flaky failure, engineer hours lost to reruns), automates the repetitive triage, and keeps a human-owned queue for what automation cannot fix.

- [Reducing flaky builds by 18x (GitHub Blog)](https://blog.github.com/engineering/engineering-principles/reducing-flaky-builds-by-18x/) — About 9% of commits hit a flaky failure before the work, under 0.5% after.
- [Athena: Our automated build health management system (Dropbox)](https://dropbox.tech/infrastructure/athena-our-automated-build-health-management-system) — Automated build health management across 35,000+ builds a day.
- [Manage flaky tests (Azure Pipelines, Microsoft Learn)](https://learn.microsoft.com/en-us/azure/devops/pipelines/test/flaky-test-management?view=azure-devops) — A product's view of the workflow: rerun-based detection, custom detection hooks, per-branch flaky status, and reporting.

**Flaky tests: probability and the price of a retry**

Whether a test is flaky is the wrong question; how flaky, and what each retry costs, is the useful one.
*What good looks like:* Treats flakiness as a rate per test, states the retry budget and what it hides (real intermittent bugs, extra capacity), and does not adopt "retry until green" as policy without measuring both.

- [Probabilistic flakiness: How do you test your tests? (Engineering at Meta)](https://engineering.fb.com/2020/12/10/developer-tools/probabilistic-flakiness/) — Argues for asking how flaky a test is and defines a probabilistic flakiness score.
- [The Unreasonable Effectiveness of Test Retries: An Android Monorepo Case Study (Shopify Engineering)](https://shopify.engineering/unreasonable-effectiveness-test-retries-android-monorepo-case-study) — What retries bought and cost in one large Android monorepo.
- [Test Flakiness: One of the main challenges of automated testing, Part I (Google Testing Blog)](https://testing.googleblog.com/2020/12/test-flakiness-one-of-main-challenges.html) — First half of a two-part Google series ([Part II](https://testing.googleblog.com/2021/03/test-flakiness-one-of-main-challenges.html) follows).

**Flaky tests: language and domain specifics**

Flake causes differ by stack, so mitigations copied from another company's playbook can miss.
*What good looks like:* Ties each mitigation to a cause seen in the project's own failures (async in JavaScript, thread timing on the JVM, infrastructure in a database-scale suite) instead of citing a generic list.

- [Handling Flaky Unit Tests in Java (Uber Engineering)](https://www.uber.com/blog/handling-flaky-tests-java/) — Uber's account of handling flaky unit tests in Java.
- [An Empirical Study of Flaky Tests in JavaScript (arXiv)](https://arxiv.org/abs/2207.01047) — Causes and fixes of flaky tests in JavaScript projects.
- [Flaky Tests in a Large Industrial Database Management System (arXiv)](https://arxiv.org/abs/2602.03556) — Fixed issue reports for SAP HANA, a view from a database-scale test estate.

**Flaky tests: research foundations**

Peer-reviewed grounding for the cause taxonomy and for what practitioners report.
*What good looks like:* Cites at least one empirical source for the cause categories and says which category matched the project's own data.

- [An Empirical Analysis of Flaky Tests (Luo et al., FSE 2014)](https://doi.org/10.1145/2635868.2635920) _(verify)_ — Foundational empirical study of flaky-test root causes.
- [A Survey of Flaky Tests (TOSEM 2021)](https://doi.org/10.1145/3476105) _(verify)_ — Literature survey covering causes, detection, and fixes.
- [A Qualitative Study on the Sources, Impacts, and Mitigation Strategies of Flaky Tests (arXiv)](https://arxiv.org/abs/2112.04919) — Interviews with 14 practitioners on how flakiness is perceived and handled.

**Flaky tests: developer cost, resources, and shared root causes**

What flakiness costs people, and how infrastructure and shared causes make it worse.
*What good looks like:* Fixes shared causes (a slow dependency, a starved runner) once instead of chasing individual tests, and checks whether CI resource limits explain a flake before blaming the test.

- [Systemic Flakiness: An Empirical Analysis of Co-Occurring Flaky Test Failures (arXiv)](https://arxiv.org/abs/2504.16777) — Flaky failures that cluster around shared root causes.
- [The Effects of Computational Resources on Flaky Tests (arXiv)](https://arxiv.org/abs/2310.12132) — How CPU and memory limits change flake rates, studied across 52 projects.
- [A Survey on How Test Flakiness Affects Developers and What Support They Need To Address It (arXiv)](https://arxiv.org/abs/2203.00483) — Developer survey on the day-to-day impact of flakiness.

**Test strategy: the pyramid and test sizes**

Choosing how many fast, narrow tests to run against slow, broad ones.
*What good looks like:* Defines test sizes by what a test may touch (network, disk, multiple processes) and enforces the limits in the runner, and says which bug class each layer catches that the layer below cannot.

- [Test Pyramid (Martin Fowler)](https://martinfowler.com/bliki/TestPyramid.html) — The metaphor and its usual misreadings in one page.
- [The Practical Test Pyramid (Martin Fowler's site)](https://martinfowler.com/articles/practical-test-pyramid.html) — Worked walk-through of what to test at each layer of a service.
- [Test Sizes (Google Testing Blog)](https://testing.googleblog.com/2010/12/test-sizes.html) — Small, medium, and large defined by constraints rather than names.

**Test strategy: end-to-end and larger tests**

When broad, slow tests earn their cost, and what they need to stay useful.
*What good looks like:* Keeps a thin end-to-end layer for the critical journeys, pushes everything else down, and runs the large tests with their own flake and ownership policy because they are the slowest and flakiest layer.

- [Just Say No to More End-to-End Tests (Google Testing Blog)](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html) — The argument for a few end-to-end tests and many smaller ones.
- [Software Engineering at Google, ch. 14: Larger Testing (abseil.io)](https://abseil.io/resources/swe-book/html/ch14.html) — Types of larger tests, how to structure them, and their costs.
- [Software Engineering at Google, ch. 11: Testing Overview (abseil.io)](https://abseil.io/resources/swe-book/html/ch11.html) — Why test, test size and scope, and how Google frames the test mix.

**Test strategy: testing a rewrite of a critical system**

Gaining confidence in a replacement for something users depend on.
*What good looks like:* Explains how failures were generated (randomized or simulated rather than hand-picked cases), what the oracle was, and what the tests found that code review had not.

- [Testing sync at Dropbox (Dropbox Tech)](https://dropbox.tech/infrastructure/-testing-our-new-sync-engine) — How Dropbox tested its sync-engine rewrite: designing for testability, then randomized testing systems (CanopyCheck and Trinity).

**Slow pipelines: profile before optimizing**

A pipeline that takes too long, and the discipline of finding out why before touching anything.
*What good looks like:* Breaks wall-clock time into queueing, setup, build, test, and publish, optimizes the critical path rather than the average, and reports the before-and-after percentile (p50 and p95), not a single run.

- [Keeping Developers Happy with a Fast CI (Shopify Engineering)](https://shopify.engineering/faster-shopify-ci) — A case study that took p95 CI time from 45 to 18 minutes.
- [Breaking down build performance (Bazel Documentation)](https://bazel.build/advanced/performance/build-performance-breakdown) — Uses deterministic proxy metrics per build phase to track performance.
- [JSON Trace Profile (Bazel Documentation)](https://bazel.build/advanced/performance/json-trace-profile) — Reading a build's timeline profile with chrome://tracing and other tools.

**Slow pipelines: running fewer tests and test budgets**

Keeping feedback time bounded as the suite grows.
*What good looks like:* States the feedback-time budget, shows what is skipped or deferred and how the skip is made safe, and checks that the cheaper path did not raise escaped defects.

- [Test Budget: Time Constrained CI Feedback (Shopify Engineering)](https://shopify.engineering/test-budget-time-constrained-ci-feedback) — Bounding CI feedback time for a suite of 170,000+ tests.
- [Spark Joy by Running Fewer Tests (Shopify Engineering)](https://shopify.engineering/spark-joy-by-running-fewer-tests) — A dynamic-analysis system that selects tests per change, plus approaches the team tried and rejected.

**Hermetic builds: why a cache is only as correct as the build**

A hermetic build produces the same outputs from the same declared inputs, and that property is what makes caching and remote execution safe.
*What good looks like:* Can name the leaks found in the project (undeclared inputs, timestamps, network access during the build, host tools), how each was detected, and what the cache-hit rate did afterward.

- [Hermeticity (Bazel Documentation)](https://bazel.build/basics/hermeticity) — Benefits, how to identify non-hermeticity, and how to troubleshoot it.
- [Build systems a la carte: theory and practice (Microsoft Research)](https://www.microsoft.com/en-us/research/publication/build-systems-a-la-carte/) — Paper that classifies build systems by scheduler and rebuilder.
- [Why a Build System? (Bazel Documentation)](https://bazel.build/basics/build-systems) — Task-based versus artifact-based builds, and why correctness limits parallelism.

**Remote caching and remote execution**

Sharing build outputs across developers and CI so unchanged work is never repeated.
*What good looks like:* Lets CI populate the cache while developers read from it, protects against cache poisoning, measures hit rate and download cost, and opts out any target that cannot be made reproducible.

- [Remote Caching (Bazel Documentation)](https://bazel.build/remote/caching) — Setting up a cache server and controlling who reads and writes it.
- [Remote Execution Overview (Bazel Documentation)](https://bazel.build/remote/rbe) — Distributing actions across a worker pool.
- [bazelbuild/remote-apis (GitHub)](https://github.com/bazelbuild/remote-apis) — The API specification that Bazel, Buck2, and other clients and servers share.

**Build caches on the JVM and JavaScript stacks**

Task-output caching for Gradle and JavaScript monorepo tools, which gets most of the same benefit without adopting Bazel.
*What good looks like:* Declares task inputs and outputs accurately (a wrong declaration produces a wrong cache hit), and compares local and remote cache behavior before turning on a shared cache.

- [Build Cache (Gradle User Manual)](https://docs.gradle.org/current/userguide/build_cache.html) — How Gradle reuses task outputs locally and remotely.
- [Remote Caching (Turborepo)](https://turborepo.dev/docs/core-concepts/remote-caching) — Sharing task outputs across machines in a JavaScript monorepo.

**Build caches in containers and CI runners**

Layer caches and dependency caches for pipelines that build images or install packages.
*What good looks like:* Orders the Dockerfile so slow-changing layers come first, keys CI caches on lockfile hashes, and knows when a restored cache costs more time than a clean install.

- [Docker build cache (Docker Docs)](https://docs.docker.com/build/cache/) — How layer caching works and what invalidates it.
- [Optimize cache usage in builds (Docker Docs)](https://docs.docker.com/build/cache/optimize/) — Practical ordering and cache-backend options.
- [Dependency caching reference (GitHub Docs)](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) — Cache keys, restore keys, and scoping rules for Actions.

**Moving a large codebase onto Bazel or Buck2**

A build-system migration, which is usually a multi-quarter program rather than a tooling swap.
*What good looks like:* Migrates incrementally with the old and new systems both green, publishes a metric that justifies the cost (build time, cache hit rate, flake rate), and says what had to be rewritten.

- [Building Uber's Go Monorepo with Bazel (Uber Engineering)](https://www.uber.com/blog/go-monorepo-bazel/) — Moving a large Go monorepo onto Bazel.
- [Continuous integration and deployment with Bazel (Dropbox Tech)](https://dropbox.tech/infrastructure/continuous-integration-and-deployment-with-bazel) — How Dropbox built CI and deployment around Bazel.
- [Build faster with Buck2: Our open source build system (Engineering at Meta)](https://engineering.fb.com/2023/04/06/open-source/buck2-open-source-large-scale-build-system/) — Meta's Buck2 announcement and design goals.

**Build-system migrations on mobile**

Android and iOS builds, where tooling is slower and device farms add a second bottleneck.
*What good looks like:* Splits the plan into measurable stages, reports build and test time per stage, and treats device or simulator capacity as part of the pipeline.

- [Modernizing our Android build system: Part I, the planning (Dropbox Tech)](https://dropbox.tech/mobile/modernizing-our-android-build-system-part-i-the-planning) — Why and how the migration was scoped.
- [Modernizing our Android build system: Part II, the execution (Dropbox Tech)](https://dropbox.tech/mobile/modernizing-our-android-build-system-part-ii-the-execution) — What the rollout looked like in practice.
- [Revamping the Android testing pipeline at Dropbox (Dropbox Tech)](https://dropbox.tech/mobile/revamping-the-android-testing-pipeline-at-dropbox) — Reworking the test side of the same pipeline.


**Monorepo or polyrepo: the decision**

Whether one repository for many projects pays for itself, and what it demands from tooling and process.
*What good looks like:* States the forcing function (atomic cross-project changes, one dependency upgrade for everyone), names the costs accepted (tooling investment, build-graph discipline, access control), and does not present a monorepo as the default.

- [Why Google Stores Billions of Lines of Code in a Single Repository (Google Research)](https://research.google/pubs/why-google-stores-billions-of-lines-of-code-in-a-single-repository/) — Google's own account of why it uses one repository and what that takes.
- [Advantages and Disadvantages of a Monolithic Codebase (Google Research)](https://research.google/pubs/advantages-and-disadvantages-of-a-monolithic-codebase/) — Study of the tradeoffs against per-project repos (ICSE SEIP 2018).
- [Software Engineering at Google, ch. 16: Version Control and Branch Management (abseil.io)](https://abseil.io/resources/swe-book/html/ch16.html) — Version-control and branching approaches, including how Google does it at scale.

**Monorepo at scale: Git performance and repository size**

Clone, status, and checkout times degrade as a repository grows, and that cost is paid by every engineer every day.
*What good looks like:* Starts from the developer-facing symptom (clone and status time), picks the smallest fix that restores it, and rolls the change out without breaking existing clones.

- [The largest Git repo on the planet (Brian Harry's Blog)](https://devblogs.microsoft.com/bharry/the-largest-git-repo-on-the-planet/) — Microsoft's update on GVFS, which scales Git by virtualizing the .git folder and the working directory.
- [Speeding up a Git monorepo at Dropbox with <200 lines of code (Dropbox Tech)](https://dropbox.tech/application/speeding-up-a-git-monorepo-at-dropbox-with--200-lines-of-code) — Upstream Git improvements plus a small wrapper, without splitting the repository.
- [Reducing our monorepo size to improve developer velocity (Dropbox Tech)](https://dropbox.tech/infrastructure/reducing-our-monorepo-size-to-improve-developer-velocity) — Repository size as a velocity problem, including a compression change that backfired and the rollout.

**Affected-only builds in a monorepo**

Building and testing only what a change can influence.
*What good looks like:* Computes the affected set from the dependency graph, falls back to a full run when the graph or the CI config itself changes, and tracks escaped failures to show the pruning is safe.

- [Run Only Tasks Affected by a PR (Nx)](https://nx.dev/docs/features/ci-features/affected) — Runs only tasks whose inputs the change touches.
- [Software Engineering at Google, ch. 18: Build Systems and Build Philosophy (abseil.io)](https://abseil.io/resources/swe-book/html/ch18.html) — Why dependency-aware, artifact-based builds make incremental work possible.
- [Monorepo Explained (monorepo.tools)](https://monorepo.tools/) — Primer on monorepo concepts and tools; vendor-produced by Nx, so weigh the comparisons accordingly.

**Test impact analysis: run less, safely**

Selecting the tests a change can affect instead of running the whole suite on every commit.
*What good looks like:* Explains how the impact map is built (coverage, build graph, or learned), states the failure mode (a missed dependency is a missed bug), and keeps a periodic full run as the safety net with the added feedback delay stated openly.

- [The Rise of Test Impact Analysis (Martin Fowler's site)](https://martinfowler.com/articles/rise-test-impact-analysis.html) — Survey of ways to shorten test runs, including Microsoft's TIA work.
- [Use Test Impact Analysis (Azure Pipelines, Microsoft Learn)](https://learn.microsoft.com/en-us/azure/devops/pipelines/test/test-impact-analysis?view=azure-devops) — Product documentation for running only the tests a change impacts.
- [Taming Google-Scale Continuous Testing (Google Research)](https://research.google/pubs/taming-google-scale-continuous-testing/) — Google's paper on continuous testing at its scale.

**Predictive test selection**

Learning which tests are likely to fail for a given change, instead of deriving it from dependencies.
*What good looks like:* Evaluates the model on historical changes, reports both the cost saved and the failures that would have been missed, and handles flaky tests explicitly so noise does not train the model.

- [Predictive test selection to ensure reliable code changes (Engineering at Meta)](https://engineering.fb.com/2018/11/21/developer-tools/predictive-test-selection/) — Meta's production deployment of a learned selector.
- [Predictive Test Selection (arXiv 1810.05286)](https://arxiv.org/abs/1810.05286) — Reports half the testing infrastructure cost while still reporting over 95% of individual test failures and over 99.9% of faulty changes.

**Merge queues: the Not Rocket Science Rule**

Never let the mainline hold code that did not pass the full suite as it will actually land.
*What good looks like:* Explains the race the rule closes (two changes that pass alone but fail together), the price paid (queue latency, CI capacity), and the compromise chosen (batching, speculative testing, an emergency bypass policy).

- [not rocket science (graydon2)](https://graydon2.dreamwidth.org/1597.html) _(verify)_ — Origin of the rule, from the story of monotone and bors. Archived copy: [Wayback Machine snapshot](https://web.archive.org/web/20260727233623/https://graydon2.dreamwidth.org/1597.html).
- [Strict Mode for your Continuous Testing (bors-ng)](https://bors.tech/) — A bot that implements the rule; the bors-ng repository is archived, so read it as history (see Currency flags).

**Merge queues: product behavior and tradeoffs**

Hosted queues that test each pull request against the latest base plus the changes ahead of it.
*What good looks like:* Knows how the queue is configured (group size, required checks, timeout, merge method), what happens when a queued item fails, and what the queue did to lead time and CI spend.

- [Managing a merge queue (GitHub Docs)](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) — Reference for setup and behavior of GitHub's merge queue.
- [How GitHub uses merge queue to ship hundreds of changes every day (GitHub Blog)](https://blog.github.com/engineering/engineering-principles/how-github-uses-merge-queue-to-ship-hundreds-of-changes-every-day/) — How merge queue changed the way GitHub deploys changes to production at scale.
- [GitHub merge queue is generally available (GitHub Blog)](https://blog.github.com/news-insights/product-news/github-merge-queue-is-generally-available/) — The general-availability announcement and its framing of the problem.

**Merge trains and gating in other systems**

The same idea in GitLab, Zuul, and Mergify, with different defaults.
*What good looks like:* Compares at least two implementations on the points that matter (speculative parallel testing, batching, cross-repository gating) and says why the chosen one fit the project.

- [Merge trains (GitLab Docs)](https://docs.gitlab.com/ci/pipelines/merge_trains/) — How GitLab queues merge requests and tests each against the ones ahead.
- [Project Gating (Zuul documentation)](https://zuul-ci.org/docs/zuul/latest/gating.html) — Gating concepts including parallel testing and cross-project testing.
- [Merge Queue (Mergify docs)](https://docs.mergify.com/merge-queue/) — Tests each pull request on top of the latest base and the pull requests ahead of it.

**Speculative builds and conflict analysis at scale**

When the queue itself becomes the bottleneck, which pull requests can be tested together or in parallel.
*What good looks like:* Quantifies how often changes actually conflict, uses that to batch or speculate, and shows the throughput and latency effect instead of asserting it.

- [Keeping master green at scale (Uber Engineering, archived copy)](https://web.archive.org/web/20220701063500/https://eng.uber.com/research/keeping-master-green-at-scale/) — Uber's SubmitQueue paper page (the live Uber URLs are gone). Paper DOI: [10.1145/3302424.3303970](https://doi.org/10.1145/3302424.3303970) _(verify)_.
- [Keeping master green at scale (The Morning Paper)](https://blog.acolyer.org/2019/04/18/keeping-master-green-at-scale/) — Readable summary: a change-management system that integrates changes while always keeping the mainline green.
- [Introducing the Merge Queue (Shopify Engineering)](https://shopify.engineering/introducing-the-merge-queue) — Shopify's merge queue for a trunk-based monolithic Rails app serving 600,000+ merchants.

**Culprit finding: which change broke the build?**

Identifying the offending change when many land between two green runs.
*What good looks like:* Automates the search so authors hear within minutes, makes bisection deterministic (same inputs, stated rerun policy), and accounts for flaky tests so a flake is not blamed on an innocent commit.

- [Who Broke the Build? Automatically Identifying Changes That Induce Test Failures In Continuous Integration at Google Scale (Google Research)](https://research.google/pubs/who-broke-the-build-automatically-identifying-changes-that-induce-test-failures-in-continuous-integration-at-google-scale/) — Google's culprit-finding system.
- [git-bisect (Git documentation)](https://git-scm.com/docs/git-bisect) — Binary search through history between a known good and a known bad commit.
- [Debugging with Git (Pro Git)](https://git-scm.com/book/en/v2/Git-Tools-Debugging-with-Git) — Bisecting and other history-search tools in context.

**Reproducibility and nondeterminism in builds**

Getting the same artifact from the same source, on any machine, at any time.
*What good looks like:* Treats a build that only works on one developer's machine as a build-input problem, pins toolchains and dependencies, and can reproduce a past artifact or explain exactly why it cannot.

- [Documentation (reproducible-builds.org)](https://reproducible-builds.org/docs/) — Documentation hub of the Reproducible Builds project.

**Continuous integration as an engineering discipline**

The practices behind CI, as opposed to the tool that runs it.
*What good looks like:* Compares the team's real practice against the classic list (integrate to mainline at least daily, build every commit, fix a red build first, keep the build fast) and names where it deliberately differs.

- [Continuous Integration (Martin Fowler)](https://martinfowler.com/articles/continuousIntegration.html) — The canonical article on CI practices.
- [Continuous integration (DORA capability)](https://dora.dev/capabilities/continuous-integration/) — The research-backed capability page.
- [Software Engineering at Google, ch. 23: Continuous Integration (abseil.io)](https://abseil.io/resources/swe-book/html/ch23.html) — Which tests run on presubmit, which are deferred, and how the system under test is represented at each point.

**Self-testing code and honest CI**

Trust in the green build is what CI sells; this block is about keeping it earned.
*What good looks like:* Can say what a green build does and does not guarantee, how coverage gaps are tracked, and what stops a team from muting a red check instead of fixing it.

- [Self Testing Code (Martin Fowler)](https://martinfowler.com/bliki/SelfTestingCode.html) — The practice that lets a build act as a gate.
- [Continuous Integration Certification (Martin Fowler)](https://martinfowler.com/bliki/ContinuousIntegrationCertification.html) — A short test of whether a team really does CI.
- [Test automation (DORA capability)](https://dora.dev/capabilities/test-automation/) — DORA's capability page on automated testing.

**Trunk-based development**

Short-lived branches and frequent integration instead of long-lived feature branches.
*What good looks like:* Explains how incomplete work is hidden (flags, branch by abstraction), how review keeps up with small frequent changes, and how release branches, if any, are cut.

- [Trunk Based Development](https://trunkbaseddevelopment.com/) — Reference site on short-lived branches and integrating to trunk.
- [Trunk-based development (DORA capability)](https://dora.dev/capabilities/trunk-based-development/) — DORA's capability page on the practice.

**Measuring delivery performance (DORA)**

The shared vocabulary for speed and stability of delivery.
*What good looks like:* Reports the metrics before and after the change with their definitions (what counted as a deployment, what counted as a failure) and does not use them to rank teams.

- [DORA's software delivery performance metrics (dora.dev)](https://dora.dev/guides/dora-metrics/) — Current definitions of the five metrics, including failed deployment recovery time (the renamed MTTR).
- [Research (DORA)](https://dora.dev/research/) — The research program behind the metrics and capabilities.
- [Accelerate (IT Revolution)](https://itrevolution.com/product/accelerate/) — The book that introduced the delivery-performance metrics; paid.

**Canarying and automated analysis**

Releasing to a small slice first and deciding with data whether to continue.
*What good looks like:* Fixes the success metrics and thresholds before the rollout, compares the canary against a concurrent baseline instead of against yesterday, and automates the rollback decision.

- [Canarying Releases (Google SRE Workbook)](https://sre.google/workbook/canarying-releases/) — Canary release design, metrics, and tradeoffs.
- [Automated Canary Analysis at Netflix with Kayenta (Netflix Tech Blog)](https://netflixtechblog.com/automated-canary-analysis-at-netflix-with-kayenta-3260bc7acc69) (Medium) — Automated canary judgment between a baseline and a canary.
- [Automating safe, hands-off deployments (AWS Builders' Library)](https://builder.aws.com/content/3ErTKQOTKc5NIw031UePBPxTQ6I/automating-safe-hands-off-deployments) — Pipelines that test, stage, monitor, and roll back without human intervention.

**Rollback safety**

Assuming every deploy might need to be undone, and designing so that undoing it is safe.
*What good looks like:* Keeps data formats and protocols compatible across two adjacent versions, has rehearsed a rollback, and can say which kinds of change are not rollback-safe and how they are staged.

- [Ensuring rollback safety during deployments (AWS Builders' Library)](https://builder.aws.com/content/3F04j2yRAAMBuPSPs50xwXZqg01/ensuring-rollback-safety-during-deployments) — Version compatibility, testing, and protocol rules that avoid failed rollbacks.
- [Deployment reliability at GitHub (GitHub Blog)](https://blog.github.com/developer-skills/github/deployment-reliability-at-github/) — How GitHub approaches reliable deployments.
- [How GitHub uses eBPF to improve deployment safety (GitHub Blog)](https://blog.github.com/engineering/infrastructure/how-github-uses-ebpf-to-improve-deployment-safety/) — Detecting and preventing circular dependencies in deployment tooling.

**Release engineering and deployment pipelines**

Turning a merged change into a running release, repeatably.
*What good looks like:* Describes the pipeline stages and gates, who can bypass them and how that is audited, and what a release costs in human time.

- [Release Engineering (Google SRE Book)](https://sre.google/sre-book/release-engineering/) — Role of the release engineer and best practices.
- [Rapid release at massive scale (Engineering at Meta)](https://engineering.fb.com/2017/08/31/web/rapid-release-at-massive-scale/) — Chuck Rossi's account of how Facebook releases code rapidly at massive scale.
- [Automatic Deployment at Shopify (Shopify Engineering)](https://shopify.engineering/automatic-deployment-at-shopify) — Shipping automatically when a developer merges, which removes the final manual step.

**Deployment tooling and release culture**

Tooling choices and team norms that make frequent deployment safe.
*What good looks like:* Ties each tool or norm to an incident or metric that motivated it, rather than listing tools.

- [Introducing Shipit (Shopify Engineering)](https://shopify.engineering/introducing-shipit) — Shopify's open-sourced deployment tool, built for dozens of teams deploying several times a day.
- [Software Release Culture at Shopify (Shopify Engineering)](https://shopify.engineering/software-release-culture-shopify) — Release tooling and norms aimed at making shipping feel like a celebration, not a chore.
- [How we scale deployments with a custom GitOps engine (LinkedIn Engineering)](https://www.linkedin.com/blog/engineering/infrastructure/how-we-scale-deployments-with-a-custom-gitops-engine) — A custom GitOps engine behind 100,000+ deployments a week across 250+ Kubernetes clusters.

**Feature flags and progressive exposure**

Separating deploy from release so incomplete or risky work can ship dark.
*What good looks like:* Distinguishes short-lived release flags from long-lived operational ones, has a removal date and an owner for each flag, and tests both sides of the flag in CI.

- [Feature Toggles (aka Feature Flags) (Martin Fowler's site)](https://martinfowler.com/articles/feature-toggles.html) — Categories of toggles and the practices for managing them.
- [How we ship code faster and safer with feature flags (GitHub Blog)](https://blog.github.com/engineering/infrastructure/ship-code-faster-safer-feature-flags/) — GitHub's flag practice.
- [Using Betas to Deploy New Features Safely (Shopify Engineering)](https://shopify.engineering/using-betas-to-deploy-new-features-safely) — Beta flags as a way to de-risk new features under continuous deployment.

**Pipeline security: compromised third-party actions**

A CI pipeline runs other people's code with access to secrets, so it is part of the attack surface.
*What good looks like:* Pins third-party actions to commit SHAs, scopes tokens and secrets to the minimum, and can say what the tj-actions compromise would have exposed in the project's own workflows.

- [Supply Chain Compromise of Third-Party tj-actions/changed-files (CVE-2025-30066) (CISA)](https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-tj-actionschanged-files-cve-2025-30066-and-reviewdogaction) — The March 2025 alert; the compromise allowed disclosure of secrets from workflow logs.
- [Secure use reference (GitHub Docs)](https://docs.github.com/en/actions/reference/security/secure-use) — GitHub's hardening guidance for workflows.
- [SLSA (Supply-chain Levels for Software Artifacts)](https://slsa.dev/) — Framework for build provenance and integrity levels.

**CI cost and capacity**

What the pipeline costs per minute and per merged change, and where the spend goes.
*What good looks like:* Knows the cost per merged change, which jobs dominate it, and which savings (caching, fewer reruns, smaller runners, path filters) were measured rather than assumed.

- [Actions runner pricing (GitHub Docs)](https://docs.github.com/en/billing/reference/actions-runner-pricing) — Per-minute prices by runner type.
- [Billing and usage (GitHub Docs)](https://docs.github.com/en/actions/concepts/billing-and-usage) — How Actions usage is metered and billed.
- [Update to GitHub Actions pricing (GitHub Changelog)](https://blog.github.com/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/) — December 2025 pricing announcement; the self-hosted charge it mentioned was later postponed (see Currency flags).

**Hosted versus self-hosted runners**

Where jobs run, and who patches, scales, and secures the machines.
*What good looks like:* Chooses by workload (isolation, hardware, network access, cost), runs self-hosted runners as ephemeral and autoscaled, and has a patching story.

- [When to choose GitHub-hosted runners or self-hosted runners with GitHub Actions (GitHub Blog)](https://blog.github.com/enterprise-software/ci-cd/when-to-choose-github-hosted-runners-or-self-hosted-runners-with-github-actions/) — Decision guide with the tradeoffs.
- [How GitHub uses GitHub Actions and Actions larger runners to build and test github.com (GitHub Blog)](https://blog.github.com/engineering/infrastructure/how-github-uses-github-actions-and-actions-larger-runners-to-build-and-test-github-com/) — GitHub's own CI for its main application.

**Mobile CI infrastructure**

Device and simulator capacity, slow builds, and signing make mobile pipelines their own problem.
*What good looks like:* Treats simulator, device, and macOS-host capacity as part of the pipeline, reports build time per build, and shows how builds were made elastic.

- [Scaling iOS CI with Anka (Shopify Engineering)](https://shopify.engineering/scaling-ios-ci-with-anka) — Moving to one scalable build system for mobile CI/CD, built on Anka macOS virtualization.
- [Building a Dynamic Mobile CI System (Shopify Engineering)](https://shopify.engineering/building-a-dynamic-mobile-ci-system) — A mobile CI system that keeps builds under 10 minutes.
- [How GitHub reduced testing time for iOS apps with new runner features (GitHub Blog)](https://blog.github.com/engineering/infrastructure/how-github-reduced-testing-time-for-ios-apps-with-new-runner-features/) — Runner-feature changes that shortened iOS test time.


**ML and data pipelines in CI/CD**

Extending the pipeline from application code to the data and models that ship with an AI feature.
*What good looks like:* States which automation level the team actually runs (manual, an automated training pipeline, or automated CI/CD of the pipeline itself), puts data and model validation in the pipeline as gates, and can say which versioned code and data produced a given model.

- **[AI]** [MLOps: Continuous delivery and automation pipelines in machine learning (Google Cloud Architecture Center)](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning) — Continuous integration, delivery, and training for ML systems, laid out as MLOps levels 0 to 2 (manual process, ML pipeline automation, CI/CD pipeline automation).
- **[AI]** [Keeping your data pipelines healthy with the Great Expectations GitHub Action (GitHub Blog)](https://blog.github.com/enterprise-software/ci-cd/keeping-your-data-pipelines-healthy-with-the-great-expectations-github-action/) — Hamel Husain's 2020 post on testing, documenting, and profiling data pipelines inside a GitHub Actions workflow.

**LLM evals as the regression suite**

Prompt, model, and retrieval changes need a test suite that runs on every change, the way code changes do.
*What good looks like:* Defines measurable success criteria before writing evals, mixes cheap deterministic checks with model-graded checks calibrated against human judgment, runs the suite on every prompt or model change with a failure threshold, and tracks cost next to quality.

- **[AI]** [CI/CD Integration for LLM Eval and Security (Promptfoo)](https://www.promptfoo.dev/docs/integrations/ci-cd/) — Running evals from GitHub Actions, GitLab CI, Jenkins, CircleCI, and others, with quality gates that fail the build under a threshold.
- **[AI]** [Define success criteria and build evaluations (Claude Platform Docs)](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) — Measurable success criteria and eval designs ranging from exact-match checks to LLM-based grading.
- **[AI]** [Evaluation best practices (OpenAI API)](https://developers.openai.com/api/docs/guides/evaluation-best-practices) — Eval-driven development, automating scoring where possible, and using human feedback to calibrate automated scores.

**LLM nondeterminism: the new flaky test**

The same input can produce different outputs, so a failing LLM test is not automatically a regression and a passing one is not automatically safe.
*What good looks like:* Separates sampling variance, inference-stack nondeterminism, and real regressions, runs several trials per case and reports a pass rate instead of one pass or fail, and pins what can be pinned (model version, prompt, sampling settings).

- **[AI]** [Defeating Nondeterminism in LLM Inference (Thinking Machines Lab)](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) — Horace He's September 2025 post traces nondeterminism to floating-point non-associativity and a lack of batch invariance, and shows how to make kernels batch-invariant.
- **[AI]** [Demystifying evals for AI agents (Anthropic)](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) — Defines task, trial, and grader, and runs multiple trials per task because model outputs vary between runs.
- **[AI]** [Your AI Product Needs Evals (Hamel Husain)](https://hamel.dev/blog/posts/evals/) — Three levels of evaluation: unit tests, human and model eval, and A/B testing.

**Agents inside the pipeline**

Background agents that handle the judgment-heavy work CI cannot express as pass or fail rules.
*What good looks like:* Scopes what the agent may do (read-only analysis versus opening a pull request), keeps a human approval in front of anything that merges, and treats agent output as untrusted input to the rest of the pipeline.

- **[AI]** [Continuous AI in practice: What developers can automate today with agentic CI (GitHub Blog)](https://blog.github.com/ai-and-ml/generative-ai/continuous-ai-in-practice-what-developers-can-automate-today-with-agentic-ci/) — Continuous AI framed as natural-language rules plus agentic reasoning that runs in the repository and produces artifacts for developers to review, with sections on permissions and safe outputs.

**Practice questions**
- [Design a Flaky Test Detection Service (Hello Interview)](https://www.hellointerview.com/community/questions/flaky-test-detection/cmud309493hqc08adtmdqt9vg) — Identify flaky tests in a CI pipeline and stop them from blocking deploys unnecessarily; tagged Microsoft.
- [What CI tools have you used in your previous projects? (Hello Interview)](https://www.hellointerview.com/community/questions/ci-tools-used/cmmnsqjff06vx08ad89cdj9zc) — Tagged NVIDIA; the write-up says interviewers probe depth of use, ownership, and seniority fit, not just tool names.
- [Design a service deployment system (Hello Interview)](https://www.hellointerview.com/community/questions/service-deployment-system/cmh28z8gj01uz08adpxk12m12) — Roll out service versions to devices worldwide with version management, scheduling, and reliable updates; tagged Axon and Coursera.
- [Explain the Deployment Process of Your Projects (Hello Interview)](https://www.hellointerview.com/community/questions/deployment-process-projects/cm6jwvolp0075ui4bm3gyogb7) — Short prompt tagged Amazon; the project-talk version of walking through how code ships.
- [Debug a build/CI system for a particular scenario or slow builds (Aced)](https://www.aced.io/questions/2213/debug-build-ci-system-scenario) — A single reported Google software-engineer question; the page is thin on detail.

**Video**
- [GTAC 2016: How Flaky Tests in Continuous Integration](https://www.youtube.com/watch?v=CrzpkF1-VsA) (John Micco and Atif Memon, Google and University of Maryland, 2016, 62 min) — Flaky tests in CI at Google scale; Micco also wrote the 2016 Google Testing Blog post on how Google mitigates flaky tests, linked under "Flaky tests: root causes". Flags: 2016 vintage; the page gives only the speaker line.
- [GTAC 2015: Your Tests Aren't Flaky](https://www.youtube.com/watch?v=hmk1h40shaE) (Alister Scott, Automattic, 2015, 31 min) — Argues for building more deterministic, more testable systems instead of more resilient tests, with examples of flakiness hiding real problems in the system. Flags: 2015 vintage.
- [GTAC 2014: Move Fast & Don't Break Things](https://www.youtube.com/watch?v=j_JviA5nvS0) (Ankit Mehta, Google, 2014, 65 min) — A Google test lead who focuses on the balance between velocity and quality. Flags: 2014 vintage; the page gives a speaker bio, not an abstract.
- [BazelCon 2018 Day 1: Faster Builds With Remote Execution and Caching](https://www.youtube.com/watch?v=5a0ENnZivo0) (Steven Bergsieker, Google, BazelCon 2018, 24 min) — Remote execution and caching as presented at BazelCon 2018. Flags: 2018 talk uploaded in 2025; the page lists only the speaker.
- [Bazel Remote Execution and Remote Caching w/ Uber and TwoSigma](https://www.youtube.com/watch?v=ZXJTgdqUp_E) (George Gensure of Uber and Alpha Lam of Two Sigma, upload 2025, 28 min) — Remote execution and remote caching from two practitioner organizations. Flags: the page does not state the event year; 2025 is the upload year.
- [Merge Queue at Uber Scale](https://www.youtube.com/watch?v=OnztXPi0OgA) (Dhruva Juloori, Uber, DPE Summit 2025, 14 min) — Design and evolution of Uber's MergeQueue: speculative validation, build-time and change-success predictions, and conflict resolution. Flags: the abstract's figures (about 53% less CI resource usage, 37% lower P95 wait) are the speaker's own claims.
- [Tango: Computing Exactly What Changed in Uber's 3-Million-Target Bazel Monorepo](https://www.youtube.com/watch?v=Rn5bCsXulAc) (Xiao Yan, Uber, Seattle Build Meetup 2026, 12 min) — Why building everything and file-path heuristics fail at monorepo scale, and how Tango hashes targets and caches on git tree hashes. Flags: posted on EngFlow's channel (a build-tooling vendor).
- [What is a merge queue?](https://www.youtube.com/watch?v=BfQcqfZgdhk) (Graphite, 2026, 6 min) — Semantic merge conflicts, why requiring a rebase on the latest main does not scale, and how a queue tests the exact history a PR will land on. Flags: vendor explainer from a company that sells a merge queue.
- [Reproducible Builds, a very brief summary of the last 12 years and a glimpse into the future](https://www.youtube.com/watch?v=YN1XiflsK2w) (Holger Levsen, transparency-dev, 2025, 16 min) — Lightning talk on what the Reproducible Builds project achieved and how transparency logs could join it.
- [Pinterest’s journey to a Bazel monorepo](https://www.youtube.com/watch?v=FT-R4dru6Rk) (Eden JnBaptiste, BazelCon 2020, 16 min) — Bazel adoption across Pinterest's Cpp, Go, and Java repos and the plan for one multi-language monorepo, including a single version for third-party dependencies and language-independent versioned releases. Flags: 2020 talk uploaded in 2025.
- **[AI]** [How to Automate AI Evals (Correctly)](https://www.youtube.com/watch?v=tqUDjc1HzO4) (Shreya Shankar, Hamel Husain's channel, 2026, 27 min) — Error analysis before rubrics: why no tool can fully automate evals, the analyze-measure-improve lifecycle, common mistakes such as asking AI to "find the issues", and a demo of an Error Discovery skill that updates a failure-mode taxonomy as traces are annotated. Flags: the description promotes a paid Maven cohort; 2026 is the upload year.
- **[AI]** [Why AI evals are the hottest new skill for product builders | Hamel Husain & Shreya Shankar](https://www.youtube.com/watch?v=BsWxPI9UM4c) (Hamel Husain and Shreya Shankar, Lenny's Podcast, 2025, 107 min) — A step-by-step walkthrough of creating an effective eval, error analysis, open and axial coding, code-based evals versus LLM-as-judge, and common pitfalls. Flags: long-form podcast; the guests teach a paid evals course and the description carries sponsor reads; 2025 is the upload year.


---

### 3. Database migrations: real problems

Each block below is one problem a database-migration project tends to run into. Find the block closest to the project being presented, read the top pick, and check the *What good looks like* line against the project's own story. Re-embedding and swapping a vector index follows the same copy-then-switch shape and is covered in [Section 4](#4-etl-and-data-pipelines-real-problems).

**Expand and contract: changing a schema without a flag day**

Splitting a breaking change into additive, compatible steps so old and new application versions can run against the same schema while a deploy rolls out.
*What good looks like:* Lists the phases (add the new structure, write to both, backfill, switch reads, stop writing the old structure, drop it), says which deploy shipped each phase, and explains why old and new application versions had to coexist.

- [Parallel Change (Martin Fowler)](https://martinfowler.com/bliki/ParallelChange.html) — Danilo Sato's 2014 entry on parallel change, also called expand and contract: a pattern for backward-incompatible changes that separates making the change from updating every usage.
- [Using the expand and contract pattern for schema changes (Prisma Data Guide)](https://www.prisma.io/dataguide/types/relational/expand-and-contract-pattern) — What the pattern is, how to apply it to a schema change, and a worked example.
- [Backward compatible database changes (PlanetScale)](https://planetscale.com/blog/backward-compatible-databases-changes) — Taylor Barnett's 2023 argument for never coupling a schema change to an application code change, with five reasons, the first being that deploying two critical systems at once doubles the risk.

**Operation-by-operation rules for avoiding downtime**

A per-operation checklist (drop a column, rename a column, change a type, add or drop an index, rename a table) for what is safe on a live system and what needs several releases.
*What good looks like:* Knows why each operation is dangerous (the ORM caches the schema, a rename breaks running code, an index build blocks writes) and names the helper or rule used for each, instead of describing the work as careful.

- [Avoiding downtime in migrations (GitLab Docs)](https://docs.gitlab.com/development/database/avoiding_downtime_in_migrations/) — Per-operation guide for dropping and renaming columns (ActiveRecord caches the schema, so an ignore rule ships first), changing constraints and types, adding and dropping indexes, and adding, dropping, and renaming tables.
- [Migration Style Guide (GitLab Docs)](https://docs.gitlab.com/development/migration_style_guide/) — GitLab's house rules, written because its migrations run on installations of every size: migrations must apply online and may never require taking an installation offline.
- [Safely making database schema changes (PlanetScale)](https://planetscale.com/blog/safely-making-database-schema-changes) — Taylor Barnett's 2023 case that smaller, more frequent schema changes are easier to test and verify, and that the bottleneck is usually too few database experts or restrictive rules; mixes general practice with PlanetScale features.

**Evolutionary database design and database refactoring**

Treating the schema as something that changes continuously, under version control and automated tests, with developers and database administrators working together.
*What good looks like:* Shows schema changes moving through the same pipeline as application code (versioned, tested, deployed automatically) and can say what the database team owned versus what product teams could ship alone.

- [Evolutionary Database Design (Martin Fowler)](https://martinfowler.com/articles/evodb.html) — Techniques that apply continuous integration and automated refactoring to database development, built on close collaboration between database administrators and developers.
- [Refactoring Databases: Evolutionary Database Design (databaserefactoring.com)](https://databaserefactoring.com/) — Catalog of database refactorings grouped by kind (structural, data quality, architectural, and others).
- [Database change management (DORA)](https://dora.dev/capabilities/database-change-management/) — DORA's capability page: database changes are often a major source of risk and delay, and integrating database work into the delivery process positively contributes to continuous delivery.

**Postgres: the lock queue and lock_timeout**

A harmless-looking ALTER TABLE can wait behind a long transaction, and every query that arrives after it then waits too, which is how a short migration becomes an outage.
*What good looks like:* Explains the lock queue (the migration waits, then everything else waits behind the migration), sets `lock_timeout` so the migration aborts instead of stalling the application, and retries with backoff.

- [Schema changes and the Postgres lock queue (Xata)](https://xata.io/blog/migrations-and-exclusive-locks) — Andrew Farries on how schema changes can lock out reads and writes, and how lock timeouts with backoff and retry avoid it (first posted 2024, updated 2025).
- [Zero-downtime Postgres schema migrations need this: lock_timeout and retries (PostgresAI)](https://postgres.ai/blog/20210923-zero-downtime-postgres-schema-migrations-lock-timeout-and-retries) — The same technique from a 2021 post that the Postgres.FM show notes credit to Nikolay.
- [Client Connection Defaults (PostgreSQL Documentation)](https://www.postgresql.org/docs/current/runtime-config-client.html) — Reference for `lock_timeout`: aborts any statement that waits too long for a lock, applies to each lock acquisition separately, and is not recommended in postgresql.conf because it would affect all sessions.

**Postgres: what each statement locks, and the non-blocking variants**

Which lock each DDL statement takes, and which options (concurrent index builds, NOT VALID constraints) trade one long lock for a longer but safer process.
*What good looks like:* Reads the lock mode from the documentation instead of guessing, uses `CREATE INDEX CONCURRENTLY` and add-then-validate for constraints, and knows what has to be cleaned up when a concurrent build fails.

- [Explicit Locking (PostgreSQL Documentation)](https://www.postgresql.org/docs/current/explicit-locking.html) — Table-level, row-level, and page-level lock modes, which modes conflict, deadlocks, and advisory locks.
- [ALTER TABLE (PostgreSQL Documentation)](https://www.postgresql.org/docs/current/sql-altertable.html) — Most forms of ADD constraint need an ACCESS EXCLUSIVE lock while ADD FOREIGN KEY needs only SHARE ROW EXCLUSIVE, and NOT VALID with a later VALIDATE CONSTRAINT separates adding a constraint from checking existing rows.
- [CREATE INDEX (PostgreSQL Documentation)](https://www.postgresql.org/docs/current/sql-createindex.html) — A standard build locks out writes but not reads, CONCURRENTLY avoids blocking inserts, updates, and deletes, and a failed concurrent build leaves an invalid index that still costs update overhead.

**Postgres: a per-operation rulebook from a payments company**

A worked catalog of which Postgres DDL operations are safe on a live primary, how long locks may be held, and what to do instead, from a team with no scheduled downtime.
*What good looks like:* Walks operation by operation (add column, change type, create index, add constraint, enum changes) through the lock taken and the safe sequence, states the lock-time budget, and says how the rules were enforced in tooling and not in a wiki.

- [PostgreSQL at Scale: Database Schema Changes Without Downtime (The PayPal Technology Blog)](https://medium.com/paypal-tech/postgresql-at-scale-database-schema-changes-without-downtime-20d3749ed680) (Medium) — James Coleman's February 2019 redux of an earlier Braintree post: Braintree allows zero scheduled functional downtime for its payments services, so DDL may hold exclusive locks for at most about 2 seconds, schemas must be forward- and backward-compatible, rollbacks never revert the schema, and DDL statements are not combined in one transaction; it then covers table, column, index, constraint, and enum operations and ends by open-sourcing the pg_ha_migrations library for Rails.

**Postgres online schema-change tooling**

Tools that serve the old and new schema side by side, or rebuild a table in the background and swap it in, so a change does not need one long lock.
*What good looks like:* Says why a tool was chosen over hand-written SQL (two schema versions served at once, reversibility, no long table-rewrite lock) and what happened to in-flight writes and to rollback during the change.

- [Introducing pgroll: zero-downtime, reversible, schema migrations for Postgres (Xata)](https://xata.io/blog/pgroll-schema-migrations-postgres) — Carlos Pérez-Aradros Herce's 2023 launch post: safe, reversible migrations by serving multiple schema versions at the same time.
- [Reshape (GitHub)](https://github.com/fabianlindfors/reshape) — Zero-downtime schema-migration tool for Postgres where the old and new schema are available at the same time, without excessive locking.
- [pg-osc (GitHub)](https://github.com/shayonj/pg-osc) — CLI tool for zero-downtime schema changes and backfills in PostgreSQL.

**Postgres maintenance that interacts with migrations: bloat, vacuum, and wraparound**

Rewriting a bloated table without an outage, and the vacuum behavior that can take a database down when it is neglected.
*What good looks like:* Knows which maintenance operations take exclusive locks, why a table rewrite is not a free cleanup, and which autovacuum signals were monitored.

- [pg_repack (GitHub)](https://github.com/reorg/pg_repack) — Removes bloat from tables and indexes online; unlike CLUSTER and VACUUM FULL it does not hold an exclusive lock on the processed tables during processing.
- [Transaction ID Wraparound in Postgres (Sentry Blog)](https://blog.sentry.io/transaction-id-wraparound-in-postgres/) — David Cramer's July 2015 post-incident write-up: Sentry was down for most of a US working day on July 20, with the explanation of vacuuming and autovacuum behind it.

**MySQL: built-in online DDL and metadata locks first**

InnoDB can run many ALTER TABLE operations in place or without blocking DML, and metadata locks decide whether even a fast ALTER can start.
*What good looks like:* Checks the operation against the online-DDL reference before reaching for an external tool, and can explain how a long-open transaction holds up a DDL statement through metadata locks.

- [InnoDB and Online DDL (MySQL Reference Manual)](https://dev.mysql.com/doc/refman/en/innodb-online-ddl.html) — The manual's overview of online DDL in InnoDB (section 17.12).
- [Online DDL Operations (MySQL Reference Manual)](https://dev.mysql.com/doc/refman/en/innodb-online-ddl-operations.html) — The manual's reference page for online DDL operations (section 17.12.1), for checking a specific ALTER TABLE change before choosing a tool.
- [Metadata Locking (MySQL Reference Manual)](https://dev.mysql.com/doc/refman/en/metadata-locking.html) — Locks acquired during a transaction are held until it ends, so a DDL statement on a table used by an uncompleted transaction in another session waits until that transaction finishes.

**MySQL external tools: trigger-based versus triggerless**

Online schema-change tools build a shadow table, copy rows into it, keep it in sync with live writes, and swap it in; they differ in whether the sync uses triggers or the binary log.
*What good looks like:* States why built-in DDL was not enough, why triggers or the binary log fit the workload (write load on the primary, foreign keys, replica topology), and how the final swap was made safe.

- [gh-ost: GitHub's online schema migration tool for MySQL (GitHub Blog)](https://blog.github.com/news-insights/company-news/gh-ost-github-s-online-migration-tool-for-mysql/) — Shlomi Noach's 2016 announcement: the existing options (replica promotion, InnoDB online DDL, pt-online-schema-change, Facebook OSC, LHM, oak-online-alter-table), what is wrong with trigger-based migrations, and how gh-ost works and runs at GitHub.
- [pt-online-schema-change (Percona Toolkit Documentation)](https://docs.percona.com/percona-toolkit/pt-online-schema-change.html) — Reference for the trigger-based tool gh-ost positions itself against; it alters a table's structure without blocking reads or writes.
- [Spirit (GitHub)](https://github.com/block/spirit) — Online schema change and data operations for MySQL 8.0 and later, now under the block organization (formerly cashapp).

**gh-ost in depth: design, limits, and cut-over**

The project documentation behind a binlog-based tool: why it avoids triggers, what it needs from the servers, and how the final table swap works.
*What good looks like:* Names the constraints that applied to the project (row-based binary logs, a replica to read from, no foreign keys or triggers on the table, a shared unique key) and explains why the swap needed an atomic step and how it was achieved.

- [Why triggerless (gh-ost documentation)](https://github.com/github/gh-ost/blob/master/doc/why-triggerless.md) — pt-online-schema-change, Facebook OSC, LHM, and oak-online-alter-table all use triggers; most apply changes synchronously to the shadow table, while Facebook's tool appends them to a changelog table and applies them later.
- [Requirements and limitations (gh-ost documentation)](https://github.com/github/gh-ost/blob/master/doc/requirements-and-limitations.md) — Needs MySQL 5.7 or later and row-based binary logs with FULL row image, prefers to run against a replica, does not support foreign keys or triggers, and needs the two tables to share a PRIMARY or other UNIQUE key.
- [Cut-over (gh-ost documentation)](https://github.com/github/gh-ost/blob/master/doc/cut-over.md) — MySQL supports an atomic table swap but not from a connection that holds the tables under lock; Facebook's tool renames in two steps and leaves a brief gap, while gh-ost uses an atomic two-step blocking swap.

**Throttling background work against replica lag and load**

Backfills, row copies, and schema-change tools must slow down when replicas fall behind or the primary is busy, or the migration becomes the incident.
*What good looks like:* Names the signals that trigger throttling (replica lag, primary load, a custom metric), shows the throttle engaging during the run, and explains what happens to progress when it stays engaged for hours.

- [Mitigating replication lag and reducing read load with freno (GitHub Blog)](https://blog.github.com/engineering/infrastructure/mitigating-replication-lag-and-reducing-read-load-with-freno/) — 2017 post covering throttling, an operational anti-pattern, the introduction of freno (a cooperative, highly available throttler service), master reads, and scaling freno.
- [Throttling (gh-ost documentation)](https://github.com/github/gh-ost/blob/master/doc/throttle.md) — While throttled, gh-ost stops writing row data and inspecting binlog entries, so unlike trigger-based tools the migration's write load on the primary is actually removed; throttling is typically driven by replication lag or primary load.
- [Tablet throttler (Vitess Docs)](https://vitess.io/docs/reference/features/tablet-throttler/) — A VTTablet service that observes load and serves VReplication, Online DDL, and other consumers by comparing shard metrics such as replica lag against thresholds.

**Online DDL across a sharded fleet (Vitess and PlanetScale)**

Running one schema change safely across many shards, with scheduling, status, cancellation, and reverts handled by the platform instead of by hand.
*What good looks like:* Explains which strategy was used (managed online DDL, declarative or versioned migrations), how progress and failures were observed across shards, and how a bad change was reverted.

- [Making Schema Changes (Vitess Docs)](https://vitess.io/docs/user-guides/schema-changes/) — The Vitess guide: managed online schema changes and DDL strategies, table lifecycle, declarative, postponed, revertible, and recoverable migrations, INSTANT DDL, and concurrent migration execution.
- [Non-blocking schema changes (PlanetScale Docs)](https://planetscale.com/docs/vitess/schema-changes) — PlanetScale's product documentation for non-blocking schema changes, built on its branching workflow.
- [Behind the scenes: How schema reverts work (PlanetScale)](https://planetscale.com/blog/behind-the-scenes-how-schema-reverts-work) — Holly Guevara and Shlomi Noach's 2022 post on instantly reverting a recently deployed schema change without losing the data written in the meantime.

**Moving a live database with a reversible cut-over**

Copying a terabyte-scale database while it serves traffic, validating the copy, then switching reads and writes in one controlled step that can be undone.
*What good looks like:* Names the validation done before the switch (production-traffic testing or row diffs), the length of the write pause or buffering window, the rollback path, and what would be done differently next time.

- [Zero downtime migrations at petabyte scale (PlanetScale)](https://planetscale.com/blog/zero-downtime-migrations-at-petabyte-scale) — Matt Lord's August 2024 post on migrating terabyte-to-petabyte databases: heavy testing with production traffic, queries buffered during the switch (typically under a second), and reverse replication so a cut-over can be reverted without data loss.
- [MoveTables (Vitess Docs)](https://vitess.io/docs/reference/vreplication/movetables/) — Moves tables from an external database or an existing keyspace into a new keyspace, used to migrate into Vitess or for vertical sharding; it can load source tablets, so `--vreplication-copy-phase-max-*` flags limit the impact.
- [VReplication (Vitess Docs)](https://vitess.io/docs/reference/vreplication/) — Hub page for VReplication commands and related topics, with child pages for MoveTables, Reshard, Materialize, VDiff, and VStream.

**Migration linters in CI: Rails**

Static checks that fail the pull request when a migration contains an operation known to lock a large table, so the safe pattern is enforced instead of remembered.
*What good looks like:* Shows the linter catching a real unsafe change before merge, explains how a deliberate exception is recorded (a reviewed override, not a silent skip), and says which patterns the team added beyond the defaults.

- [strong_migrations (GitHub)](https://github.com/ankane/strong_migrations) — Catches unsafe migrations in development: detects dangerous operations, prevents them by default, and shows safer instructions; supports PostgreSQL, MySQL, and MariaDB, and is described as battle-tested at Instacart.
- [online_migrations (GitHub)](https://github.com/fatkodima/online_migrations) — Catches unsafe PostgreSQL migrations and adds helpers for running them in production, such as table and column renaming, changing column types, adding columns with defaults, and background migrations.
- [Zero-downtime Postgres migrations - a little help (GoCardless)](https://gocardless.com/blog/zero-downtime-postgres-migrations-a-little-help) — Short post (a 3-minute read) announcing GoCardless's ActiveRecord::SaferMigrations library.

**Migration linters in CI: Postgres SQL files**

Linters that read migration SQL directly, whatever framework produced it.
*What good looks like:* Runs the linter on every migration in CI, treats a finding as a blocker with a documented override, and can show a real example the linter caught.

- [squawk (GitHub)](https://github.com/sbdchd/squawk) — Linter, code formatter, and language server for Postgres migrations and SQL.
- [eugene (GitHub)](https://github.com/kaaveland/eugene) — "Careful With that Lock, Eugene": traces and lints the locks Postgres migrations take.
- [Squawk (squawkhq.com)](https://squawkhq.com/) — Project site: lint schema changes to prevent blocking reads and writes, a GitHub App that lints pull requests, a VS Code extension, and the rule list.

**Migration safety for Django and Elixir: a linter and a guide**

The same idea for stacks whose migration tool is not Rails: a linter for Django and a written guide for Ecto.
*What good looks like:* Names the framework-specific footguns covered (for example a migration that is backward-incompatible with the code still running during a deploy) and wires the check or the guide into the pull-request process.

- [django-migration-linter (GitHub)](https://github.com/David-Wobrock/django-migration-linter) — Detects backward-incompatible migrations in a Django project.
- [Safe Ecto Migrations (GitHub)](https://github.com/fly-apps/safe-ecto-migrations) — Guide to safe Ecto migrations from the fly-apps organization.

**Large backfills: batching, throttling, and resumability**

Rewriting millions or billions of rows after a schema change without long transactions, replica lag, or a job that restarts from zero when it fails.
*What good looks like:* Processes in small keyed batches, records progress so the job resumes, throttles on replica lag and load, and reconciles old and new values at the end instead of assuming the job worked.

- [Batched background migrations (GitLab Docs)](https://docs.gitlab.com/development/database/batched_background_migrations/) — GitLab's framework for data migrations that exceed its time limits (for example moving a single JSON column into a separate table); it replaced the legacy background migrations.
- [maintenance_tasks (GitHub)](https://github.com/Shopify/maintenance_tasks) — Shopify's Rails engine for data migrations: adding a NOT NULL column means adding it nullable, backfilling, then tightening it, and this engine handles the backfill with tasks that can be paused or interrupted.
- [How GitHub converts previously encrypted and unencrypted columns to ActiveRecord encrypted columns (GitHub Blog)](https://blog.github.com/engineering/infrastructure/how-github-converts-previously-encrypted-and-unencrypted-columns-to-activerecord-encrypted-columns/) — Kylie Stradley's November 2022 part-two post: the migration plan and a simplified pattern to encrypt or re-encrypt existing data.

**Dual writes: the four-step pattern and its hazards**

Writing to the old and new stores at once while reads move over, and the reasons a naive version leaves the two stores inconsistent.
*What good looks like:* Lays out the sequence (dual write, backfill, read from new with comparison, write only to new, remove old), says what happens when one of the two writes fails, and shows how consistency was measured instead of assumed.

- [Online migrations at scale (Stripe)](https://stripe.com/blog/online-migrations) — Jacqueline Xu's 2017 write-up of migrating hundreds of millions of Subscriptions objects with the common four-step dual-writing pattern (dual write, read from new, write only to new, remove old), checking read paths with GitHub's Scientist.
- [Using logs to build a solid data infrastructure (or: why dual writes are a bad idea) (Confluent)](https://www.confluent.io/blog/using-logs-to-build-a-solid-data-infrastructure-or-why-dual-writes-are-a-bad-idea/) — Martin Kleppmann's edited transcript of his 2015 Craft Conference talk on why writing to several systems from application code goes wrong.
- [Reliable Microservices Data Exchange With the Outbox Pattern (Debezium)](https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/) — Gunnar Morling's 2019 post on the outbox pattern, a way to avoid dual writes by recording events in the same transaction as the data change.

**Verifying a replacement against production traffic**

Running old and new code paths (or old and new systems) side by side on real inputs and comparing results before anyone depends on the new one.
*What good looks like:* Shows the comparison mechanism (shadow reads, an experiment library, or replayed traffic), reports the mismatch rate and what the mismatches turned out to be, and sets the exit criterion for flipping traffic.

- [Scientist: Measure Twice, Cut Once (GitHub Blog)](https://blog.github.com/developer-skills/application-development/scientist/) — Jesse Toth's February 2016 post releasing Scientist 1.0, a library for carefully refactoring critical paths by running a new path alongside the old.
- [Move Fast and Fix Things (GitHub Blog)](https://blog.github.com/engineering/engineering-principles/move-fast/) — Vicent Martí's December 2015 account of rewriting the merge-commit path in libgit2 with experiments ("The SCIENCE! behind a merge commit").
- [Migrating Critical Traffic At Scale with No Downtime — Part 1 (Netflix TechBlog)](https://netflixtechblog.com/migrating-critical-traffic-at-scale-with-no-downtime-part-1-ba1c7a1c7835) (Medium) — Replay traffic testing, comparing live traffic, load testing, and the added difficulty of stateful systems.

**Cut-over mechanics: client-transparent switches and read-after-write consistency**

During a cut-over a user who just wrote to the new store can read from the old one and see stale data, and solving that is the hard part of zero downtime.
*What good looks like:* States the consistency guarantee the product needed (read-your-writes for the same user), names the approaches rejected and why, and shows how the switch avoided both lost writes and stale reads.

- [The Database Pin: Zero-Downtime Database Migrations with Strong Read-After-Write Consistency (LinkedIn Engineering)](https://www.linkedin.com/blog/engineering/infrastructure/the-database-pin-zero-downtime-database-migrations-with-strong-read-after-write-consistency) — Krithika Ramaswamy's November 2026 post for LinkedIn's Business Platform (payments and billing); a figure lists five established live-migration approaches and the failure mode each hits under zero-loss, zero-downtime needs.
- [How Stripe's document databases supported 99.999% uptime with zero-downtime data migrations (Stripe Dot Dev Blog)](https://stripe.dev/blog/how-stripes-document-databases-supported-99.999-uptime-with-zero-downtime-data-migrations) — Jimmy Morzaria and Suraj Narkhede's June 2024 post on the Data Movement Platform: client-transparent migrations with zero downtime across thousands of shards.

**Sharding an existing database**

Splitting a single-primary relational database across many shards: choosing a shard key, deciding the shard count, and moving traffic over in stages.
*What good looks like:* Justifies the shard key against the access patterns, explains how the shard count was chosen and what room it leaves, and describes the staged rollout with its rollback path and the application changes it required.

- [Herding elephants: Lessons learned from sharding Postgres at Notion (Notion)](https://www.notion.com/blog/sharding-postgres-at-notion) — Garrett Fidalgo's 2021 post: 480 logical shards (Postgres schemas, 15 per database) spread evenly over 32 physical databases.
- [How Figma's Databases Team Lived to Tell the Scale (Figma Blog)](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/) — Sammy Steele's March 2024 account of a nine-month journey to horizontally shard Figma's Postgres stack, which had grown almost 100x since 2020, with vertical partitioning as the stepping stone.
- [A Pods Architecture To Allow Shopify To Scale (Shopify Engineering)](https://shopify.engineering/a-pods-architecture-to-allow-shopify-to-scale) — Xavier Denis's 2018 post: in 2015 it was no longer possible to keep buying a larger database server, so Shopify sharded and lost resilience, which led to the 2016 reorganization of its runtime architecture.

**Vertical partitioning and virtual partitions as steps before sharding**

Cheaper intermediate moves (separate databases per feature, virtual partitions inside the application) that buy runway and reduce what must be moved later.
*What good looks like:* Explains what each intermediate step bought, how much runway remained, and why the team moved on (or stopped) at that point.

- [The growing pains of database architecture (Figma Blog)](https://www.figma.com/blog/how-figma-scaled-to-multiple-databases/) — Tim Liang's post on 2020: database traffic was growing about 3x annually while most metadata sat in one large Amazon RDS database, and the team reduced instability by scaling to multiple databases.
- [Partitioning GitHub's relational databases to handle scale (GitHub Blog)](https://blog.github.com/engineering/infrastructure/partitioning-githubs-relational-databases-scale/) — Thomas Maurer's September 2021 post on the 2019 plan to improve GitHub's ability to partition relational databases: virtual partitions, moving data without downtime, and results.

**Re-sharding, rebalancing, and tenant moves without downtime**

Moving data between shards or physical databases while it stays live, either to rebalance load or to add capacity.
*What good looks like:* Describes the move as phases (bulk copy, change capture, verified cut-over, cleanup), what was verified before the switch, how the control plane was updated, and what happened to the stale copy.

- [The Great Re-shard: adding Postgres capacity (again) with zero downtime (Notion)](https://www.notion.com/blog/the-great-re-shard) — Notion's 2023 account of swapping its live Postgres cluster for a larger one without downtime, after some of its 32 shards exceeded 90% CPU at peak, many neared their IOPS limits, and the PgBouncer deployment hit connection limits.
- [Shard Balancing: Moving Shops Confidently with Zero-Downtime at Terabyte-scale (Shopify Engineering)](https://shopify.engineering/mysql-database-shard-balancing-terabyte-scale) — A shop move runs in three phases: batch copy and binlog tailing with Ghostferry, cut-over, then updating the control plane and cleaning up stale data.
- [Ghostferry (GitHub)](https://github.com/Shopify/ghostferry) — "The swiss army knife of live data migrations": a library for selectively copying data between MySQL instances with minimal downtime, inspired by gh-ost, with a TLA+ model of its algorithm.

**Adopting Vitess for an existing fleet**

Putting a sharding layer in front of a production MySQL fleet and moving tables and traffic onto it gradually.
*What good looks like:* Explains what the layer replaced, how tables moved onto it one at a time, what application changes were needed, and what operational surface (new failure modes, new tooling) the team took on.

- [Scaling Datastores at Slack with Vitess (Slack Engineering)](https://slack.engineering/scaling-datastores-at-slack-with-vitess/) — December 2020 story of moving from active-active MySQL clusters to Vitess: the migration began in 2017, Vitess then served 99% of the query load, and full migration was expected by the end of 2020.
- [Horizontally scaling the Rails backend of Shop app with Vitess (Shopify Engineering)](https://shopify.engineering/horizontally-scaling-the-rails-backend-of-shop-app-with-vitess) — Hammad Khalid's January 2024 post on introducing Vitess to a Ruby on Rails app after hockey-stick growth pushed the MySQL backend toward its limit.

**Changing the datastore under a live product**

Replacing the database engine or data model behind a product that cannot go offline.
*What good looks like:* States what was wrong with the old store in measurable terms, how the new data model differs, how reads and writes were migrated and verified, and what the rollback path was at each stage.

- [Migrating Messenger storage to optimize performance (Engineering at Meta)](https://engineering.fb.com/2018/06/26/core-infra/migrating-messenger-storage-to-optimize-performance/) — Xiang Li and Thomas Georgiou's June 2018 post on moving Messenger from HBase to MyRocks, with a redesigned schema, a new source-of-truth index, and flash storage.
- [How Discord Stores Trillions of Messages (Discord)](https://discord.com/blog/how-discord-stores-trillions-of-messages) — Bo Ingram's March 2023 post: the Cassandra cluster grew from 12 nodes in 2017 to 177 by early 2022 and became a high-toil system, which changed how Discord stores messages.
- [How Uber Migrated Financial Data from DynamoDB to Docstore (Uber Engineering)](https://www.uber.com/blog/dynamodb-to-docstore-migration/) — Uber's account of moving financial data from DynamoDB to its Docstore; the page renders client-side, so only the title was checked.

**Database upgrades with a rollback path**

Upgrading a production database fleet where the new version may behave differently and the old one must stay reachable.
*What good looks like:* Describes how the upgrade was rehearsed on real workloads, how each cluster could be rolled back and for how long, and which behavior differences surfaced late.

- [Upgrading GitHub.com to MySQL 8.0 (GitHub Blog)](https://blog.github.com/engineering/infrastructure/upgrading-github-com-to-mysql-8-0/) — December 2023 post with sections on motivation, preparing the journey, the upgrade plan, the ability to roll back, challenges, and learnings.
- [Upgrading MySQL at Shopify (Shopify Engineering)](https://shopify.engineering/upgrading-mysql-shopify) — Moving Percona Server from 5.7.21 to 5.7.32, with rollback testing, internal tooling, and guidelines.
- [Upgrading Uber's MySQL Fleet to version 8.0 (Uber Engineering)](https://www.uber.com/blog/upgrading-ubers-mysql-fleet/) — Uber's fleet-wide move to MySQL 8.0; the page renders client-side, so only the title was checked.

**Blue/green and replication-based upgrades**

Building the new version next to the old one, keeping it in sync, and switching over when it has been checked.
*What good looks like:* Says what keeps the two environments in sync, what is verified before the switch, how long the switch takes, and what the way back looks like.

- [Using Amazon RDS Blue/Green Deployments for database updates (AWS Documentation)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html) — Copies a production environment to a synchronized staging environment where changes can be made before switching over.
- [Chapter 29. Logical Replication (PostgreSQL Documentation)](https://www.postgresql.org/docs/current/logical-replication.html) — Lists replicating between different major versions of PostgreSQL as a use case, and has an Upgrade section (29.14) covering preparing publishers and subscribers and upgrading logical replication clusters.

**Testing migrations on production-like data**

Running a schema change or backfill against a realistic copy of the data before it touches production.
*What good looks like:* Names what the copy was (a snapshot, a thin clone, a replica), what the rehearsal measured (duration, locks, replica lag), and what the rehearsal caught that review had not.

- [DBLab Engine (GitHub)](https://github.com/postgres-ai/database-lab-engine) — Database branching and thin cloning for Postgres, aimed at testing database changes in CI/CD.
- [Automating MySQL schema migrations with GitHub Actions and more (GitHub Blog)](https://blog.github.com/enterprise-software/automation/automating-mysql-schema-migrations-with-github-actions-and-more/) — Shlomi Noach's February 2020 deep dive on how daily schema migrations became toil for the database infrastructure team and how the manual parts were automated.
- [MySQL infrastructure testing automation at GitHub (GitHub Blog)](https://blog.github.com/engineering/infrastructure/mysql-testing-automation-at-github/) — July 2017 post on building trust in the MySQL infrastructure through continuous testing of backups, failovers, and schema migrations.

**Failover, backup, and restore around a migration**

The safety net under every migration: a database that can fail over, be backed up, and be restored within a known time.
*What good looks like:* States the recovery time and recovery point objectives, shows that restores were actually exercised, and says what a migration could not roll back and how that risk was covered.

- [MySQL High Availability at GitHub (GitHub Blog)](https://blog.github.com/engineering/infrastructure/mysql-high-availability-at-github/) — Shlomi Noach's 2018 post (updated 2020) on GitHub's HA setup with orchestrator, Consul, and GLB, plus semi-synchronous replication, heartbeat injection, and the limitations and drawbacks.
- [Orchestrator at GitHub (GitHub Blog)](https://blog.github.com/engineering/infrastructure/orchestrator-github/) — December 2016 post on automated MySQL failovers: failure detection, failover, anti-flapping and acknowledgements, topology management, and chatops integration.
- [How Shopify Manages Petabyte Scale MySQL Backup and Restore (Shopify Engineering)](https://shopify.engineering/shopify-manages-petabyte-scale-mysql-backup-restore) — Akshay Suryawanshi's October 2019 post on moving from XtraBackup file backups to disk-based snapshots, cutting the recovery time objective to under 30 minutes.

**When a schema or permission change takes production down**

Incidents where a routine database change had an outsized blast radius.
*What good looks like:* Reconstructs the chain (the change, the assumption it broke, why testing did not catch it, how it was detected and reverted) and names the guardrail added afterward.

- [Zero-downtime Postgres migrations - the hard parts (GoCardless)](https://gocardless.com/blog/zero-downtime-postgres-migrations-the-hard-parts) — Chris Sinjakli on about 15 seconds of unexpected API downtime during a planned migration, with advice to set `lock_timeout` to a pause the application can tolerate (aborting a deploy beats taking the application down), log lock waits, and split schema changes.
- [Cloudflare outage on November 18, 2025 (Cloudflare Blog)](https://blog.cloudflare.com/18-november-2025-outage/) — A change to a database system's permissions made the database output multiple entries into a Bot Management feature file, which doubled in size and exceeded a software size limit.

**Database incident postmortems worth studying**

Long-form incident reports where the database recovery path itself was the problem.
*What good looks like:* Separates trigger from root cause, says which safeguards (backups, replication, runbooks) turned out not to work, and lists the fixes with owners.

- [Postmortem of database outage of January 31 (GitLab)](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) — Chain of events: load from a user-removal job, replication lag, a secondary resync with pg_basebackup, and no WAL archiving.
- [October 21 post-incident analysis (GitHub Blog)](https://blog.github.com/news-insights/company-news/oct21-post-incident-analysis/) — Jason Warner's October 2018 report on 24 hours and 11 minutes of degraded service, with no user data lost but manual reconciliation of seconds of database writes.

**Versioned migration frameworks (JVM and polyglot)**

Tools that apply an ordered list of migration scripts and record what has run.
*What good looks like:* Explains how migrations are validated in CI, how a failed or out-of-order migration is handled, and how rollbacks work (undo scripts, or forward fixes only).

- [Redgate Flyway Documentation](https://documentation.red-gate.com/flyway) — Commands (migrate, clean, info, validate, undo, baseline, repair, check, snapshot), SQL or Java migrations, and CI/CD use.
- [Liquibase documentation](https://docs.liquibase.com/) — The docs root now leads with Liquibase Secure 6.0 (it says Community is documented separately), with journeys for authoring a changelog, automating with flow files, running changes through CI/CD, and rolling back a change.
- [Sqitch: Sensible database change management](https://sqitch.org/) — "Sensible database-native change management for framework-free development and dependable deployment."

**ORM migration frameworks: Alembic, Django, Rails**

The migration systems built into the common Python and Ruby stacks, and what they do and do not do automatically.
*What good looks like:* Knows what autogeneration misses, what is transactional on the database in use, and how data migrations are separated from schema migrations.

- [Tutorial (Alembic documentation)](https://alembic.sqlalchemy.org/en/latest/tutorial.html) — Full introduction to Alembic's change-management scripts for relational databases, using SQLAlchemy as the underlying engine.
- [Migrations (Django documentation)](https://docs.djangoproject.com/en/stable/topics/migrations/) — Covers DDL transactions (MySQL and Oracle lack them), `atomic = False`, and `RunPython` data migrations.
- [Active Record Migrations (Ruby on Rails Guides)](https://guides.rubyonrails.org/active_record_migrations.html) — `change`, `reversible`, and `up`/`down` migrations, reverting previous migrations, and raising an error to prevent a revert.

**Declarative (state-based) versus versioned migrations**

Describing the desired schema and letting a tool compute the change, versus writing every change step by hand.
*What good looks like:* States which model was used and why, how a computed plan is reviewed before it runs, and how drift between environments is detected.

- [Declarative (State-based) vs Versioned Migrations (Atlas Docs)](https://atlasgo.io/concepts/declarative-vs-versioned) — Introduces the two workflows Atlas supports and the separation of concerns the declarative approach gives application and infrastructure engineers.
- [Skeema.io: Safe schema management for MySQL and MariaDB](https://www.skeema.io/) — Declarative SQL-based schema management: track the desired state as CREATE statements in a repository and the tool works out how to apply the changes.
- [Auto Generating Migrations (Alembic documentation)](https://alembic.sqlalchemy.org/en/latest/autogenerate.html) — States that autogenerate is not intended to be perfect, and lists what it detects and what it does not.

**Lightweight migration runners**

Small standalone tools that apply SQL migrations without a framework around them.
*What good looks like:* Says why a lightweight runner fit the project (language, deployment model, team size) and how it was kept consistent across environments.

- [goose (GitHub)](https://github.com/pressly/goose) — A database migration tool that supports SQL migrations and Go functions.
- [golang-migrate (GitHub)](https://github.com/golang-migrate/migrate) — Database migrations as a CLI and a Go library.
- [dbmate (GitHub)](https://github.com/amacneil/dbmate) — A lightweight, framework-agnostic database migration tool.

**Rails data-model changes that need more than add_column**

Changes to keys and polymorphic associations that touch performance and stored data at the same time.
*What good looks like:* Quantifies the payoff that justified the risk, explains the staged rollout across code and data, and says how correctness was checked before the old representation was removed.

- [How to Introduce Composite Primary Keys in Rails (Shopify Engineering)](https://shopify.engineering/how-to-introduce-composite-primary-keys-in-rails) — John Arthorne's October 2020 post on changing the database design of Shopify's primary Rails application to unlock more efficient data access.
- [Changing a polymorphic_type in Rails (Shopify Engineering)](https://shopify.engineering/changing-polymorphic-type-rails) — Diego Gilon's February 2022 post on redefining how one polymorphic association is stored in the Shopify codebase.

**Breaking changes for external consumers: API versioning**

Schema and model changes that leak into a public API need a compatibility story for clients who cannot upgrade on the provider's schedule.
*What good looks like:* Names the versioning scheme, the deprecation window, and how clients were told and measured, rather than promising never to break anyone.

- [How Shopify Manages API Versioning and Breaking Changes (Shopify Engineering)](https://shopify.engineering/shopify-manages-api-versioning-breaking-changes) — Tom Newton's December 2019 post on the first official API version and a versioning scheme meant to give apps stable behavior and predictable timelines.

**Migration strategy and program management**

Choosing an approach for a migration that spans teams and quarters, and keeping it from stalling.
*What good looks like:* Picks an approach with stated trade-offs (incremental, big-bang, dual-run), names the owner and the exit criterion, and shows the burn-down of what remained.

- [Migrations Done Well: Typical Migration Approaches (The Pragmatic Engineer)](https://blog.pragmaticengineer.com/typical-migration-approaches/) — Free excerpt of the guide to executing migrations well at small and large scale.
- [Migrations Done Well (The Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/migrations) (Premium) — The full guide behind the excerpt, published March 2022 for paid subscribers; only the free preview was checked.
- **[AI]** [The Pulse: We need to talk about migrations with AI (The Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/the-pulse-we-need-to-talk-about-migrations) (Premium) — August 2026 issue on AI-assisted migrations, including Asana finishing a testing-framework migration off Enzyme in two weeks; only the free preview was checked.

**Strategy write-ups as worked examples**

Written strategies and post-mortems for migrations and decompositions, useful as models for the project's own narrative.
*What good looks like:* Shows the diagnosis, the guiding policy, and the concrete actions in that order, and is honest about what the migration cost and where it stalled.

- [Uber's service migration strategy circa 2014 (Lethain)](https://lethain.com/uber-service-migration-strategy/) — Will Larson's January 2025 account of how four engineers migrated 1,000+ services onto a new service platform.
- [Should we decompose our monolith? (Lethain)](https://lethain.com/decompose-monolith-strategy/) — September 2024 strategy write-up on the monolith-versus-microservices decision, which it calls one of the least-reversible decisions most engineering organizations make.
- [Your migration probably isn't failing due to insufficient staffing (Lethain)](https://lethain.com/migration-isnt-failing-due-to-lack-of-staffing/) — May 2022 post on a mandated migration off a monolith and monorepo that stalled; after the infrastructure team stopped supporting the monolith, engineers were quitting two years later to avoid working on either side.

**Large-scale changes and deprecation**

Changing or retiring something that many teams depend on, without a flag day.
*What good looks like:* Shows how the change was split into reviewable pieces, how the old path was deprecated with a deadline and tooling, and what finally forced the stragglers.

- [Software Engineering at Google, ch. 15: Deprecation (abseil.io)](https://abseil.io/resources/swe-book/html/ch15.html) — Hyrum Wright on why it is often better to invest in turning off obsolete systems than to let them linger beside their replacements.
- [Software Engineering at Google, ch. 22: Large-Scale Changes (abseil.io)](https://abseil.io/resources/swe-book/html/ch22.html) — Hyrum Wright's chapter opens with how many files a team can reliably update in a single commit and what constrains that number, then covers changes larger than that.
- [Incrementally migrating over one million lines of code from Python 2 to Python 3 (Dropbox Tech)](https://dropbox.tech/application/incrementally-migrating-over-one-million-lines-of-code-from-python-2-to-python-3) — Cary Yang's February 2019 post on a migration of more than one million lines of Python in the desktop client, with the learnings.

**Strangler fig, branch by abstraction, and legacy displacement**

Named patterns for replacing a system gradually while it keeps running.
*What good looks like:* Names the seam where old and new were joined, shows the order in which capabilities moved, and can say what was left in the old system on purpose.

- [Strangler Fig (Martin Fowler)](https://martinfowler.com/bliki/StranglerFigApplication.html) — The metaphor for gradually replacing a legacy system, updated August 2024.
- [Branch By Abstraction (Martin Fowler)](https://martinfowler.com/bliki/BranchByAbstraction.html) — A technique for making a large-scale change gradually so the system can be released regularly while the change is in progress.
- [Patterns of Legacy Displacement (Martin Fowler's site)](https://martinfowler.com/articles/patterns-legacy-displacement/) — Patterns for breaking the cycle of half-completed replacements by displacing legacy systems in parts and delivering increments (March 2024).

**Infrastructure swaps that follow the same playbook**

Replacing a core piece of traffic or runtime infrastructure under live load.
*What good looks like:* Quantifies the old system's pain points, shows the staged traffic shift and comparison testing, and lists the problems found along the way.

- [How we migrated Dropbox from Nginx to Envoy (Dropbox Tech)](https://dropbox.tech/infrastructure/how-we-migrated-dropbox-from-nginx-to-envoy) — Alexey Ivanov and Oleg Guba's July 2020 post: the old Nginx-based traffic infrastructure, its pain points, the Envoy-based replacement, and the issues encountered, while moving a system that already handles tens of millions of open connections.
- [How we rolled out one of the largest Python 3 migrations ever (Dropbox Tech)](https://dropbox.tech/application/how-we-rolled-out-one-of-the-largest-python-3-migrations-ever) — Max Bélanger and Damien DeVille's September 2018 post on moving the desktop client from Python 2 to Python 3, including the "anti-freeze" and Hydra steps.

**Practice questions**
- [Design a Database Migration System with OCR Transformation (Hello Interview)](https://www.hellointerview.com/community/questions/legacy-database-migration/cmn59vxh605bh09ad7sqdf75v) — Migrate 50 million documents from a legacy raw-payload database to a new database of OCR-extracted text while 50,000 new documents arrive daily, with a one-hour ingestion-delay limit, an OCR quota of 50 documents per second, and a 7-day deadline; tagged Brain Co.
- [High-Volume Database Migration Strategy (Hello Interview)](https://www.hellointerview.com/community/questions/sql-nosql-migration/cmmo08jtg0f4q08adbbdwx1ew) — Move from SQL to NoSQL while staying available at 10,000 queries per second, with failure modes and recovery; tagged LinkedIn, Tesla, and DigitalOcean.
- [Design a data migration validator (Hello Interview)](https://www.hellointerview.com/community/questions/event-migration-validator/cmnc422v809240eadtw5tl4wa) — Check that a data migration service delivers events within K seconds without corruption or missing records; tagged MongoDB and Microsoft.
- [Design a backfill framework (Hello Interview)](https://www.hellointerview.com/community/questions/historical-data-backfill/cmlwgumsj0d6s08ad5t9zyi90) — Retrieve and populate historical data for users from external APIs, with sync and error recovery; tagged Pinterest.
- [Design a data migration service for GCP (Hello Interview)](https://www.hellointerview.com/community/questions/gcp-data-migration/cmgjodbag04hl08ad8h12hlh1) — Migrate large datasets from existing sources to GCP, with task scheduling and very large file transfers; tagged Google.
- [Monolith to Microservices Migration (Hello Interview)](https://www.hellointerview.com/community/questions/monolith-microservices-migration/cmuevgorq1jnt08adiharbi3f) — Challenges, strategies, and trade-offs of the move; tagged BNSF, with a mid-level candidate's report from September 2026.
- [Tell me about a time you led or managed a large-scale migration from one system or platform to another, including how you handled unexpected issues and ensured a smoother process going forward (Hello Interview)](https://www.hellointerview.com/community/questions/large-scale-migration/cmwte6v1h0v0201adxb729ff4) — Behavioral version, tagged LinkedIn; a senior candidate's October 2026 report lists follow-ups about migrating all jobs to a new Job Orchestrator, a dependent team's latency spike after the first production job moved, and preventing a repeat after a rollback.
- [Design a solution to move the data from Cassandra in System X to system Y. (Aced)](https://www.aced.io/questions/4555/design-cassandra-data-migration-architecture) — A single reported Google engineering-manager system-design question; no community answers were contributed.
- [We are replacing an old metrics storage system with scaling issues. How would you migrate the data without interrupting live traffic or losing any internal data? (Aced)](https://www.aced.io/questions/6312/plan-metrics-storage-migration) — A single reported Apple engineering-manager system-design question.

**Video**
- [gh-ost: GitHub's online schema migrations tool for MySQL - GitHub Universe 2016](https://www.youtube.com/watch?v=2zksJnRSgv0) (Shlomi Noach, GitHub, GitHub Universe 2016, 44 min) — The case for a triggerless, controllable, auditable, suspendable, and testable schema-migration tool: the reasoning, the existing MySQL migration landscape, gh-ost's logic, operational perks, and future plans. Flags: 2016 vintage.
- [Introducing gh-ost GitHub's triggerless, painless schema migrations for MySQL](https://www.youtube.com/watch?v=StEySY2GBLw) (Daniël Van Eeden and Shlomi Noach, FOSDEM 2017, 23 min) — A shorter version of the same story: triggerless, controllable, auditable, with low write load on the primary. Flags: uploaded in 2018; the event year comes from the video description and the [FOSDEM 2017 schedule page](https://fosdem.org/2017/schedule/event/ghost/).
- [Vitess: Schema Changes at Scale - Rohit Nayak & Shlomi Noach, PlanetScale](https://www.youtube.com/watch?v=Zbi46yTlSVo) (Rohit Nayak and Shlomi Noach, PlanetScale, Vitess maintainer track, 2025, 38 min) — Non-blocking schema changes on high-traffic workloads across many shards, with a preview of planned features. Flags: 2025 is the upload year; the speakers work for PlanetScale, which sells the product discussed.
- [Zero-downtime migrations | Postgres.FM 048 | #PostgreSQL #Postgres podcast](https://www.youtube.com/watch?v=mr_J5v398Qo) (Nikolay and Michael, Postgres.FM, 2023, 32 min) — Why zero-downtime schema migrations are hard, a range of cases, and what to do about them; the show notes link the lock_timeout post, Brandur's "Fast Column Creation with Defaults", and the GoCardless and GitLab material above. Flags: podcast format; 2023 is the upload year.
- [Update your Database Schema with Zero Downtime Migrations | DevNation Tech Talk](https://www.youtube.com/watch?v=3mj6Ni7sRN4) (Red Hat Developer webinar, 2017, 39 min) — Built around the idea that code may be easy while data is hard. Flags: 2017 vintage; the page does not name the speaker, and 2017 is the upload year.
- [What is the Dual Write Problem? | Designing Event-Driven Microservices](https://www.youtube.com/watch?v=FpLXCBr7ucA) (Confluent, 2024, 6 min) — If one write fails while the other succeeds the stores disagree; walks through valid and invalid solutions. Flags: vendor course material from Confluent.
- [Shlomi Noach - Planet Scale -Revertible, Recoverable Schema Migrations in Vitess - Percona Live 2021](https://www.youtube.com/watch?v=kB7ziLxXft4) (Shlomi Noach, PlanetScale, Percona Live 2021, 28 min) — Vitess online schema migrations built on VReplication: DDL treated as little more than a transaction, revertible and recoverable (failover-agnostic) lossless migrations, with a demo. Flags: vendor-affiliated speaker.

---

### 4. ETL and data pipelines: real problems

Each block below is one problem a data-pipeline project tends to run into. The blocks start with batch foundations (idempotency, backfills, orchestration), then cover streaming correctness, schemas and contracts, data quality, change data capture, and architecture choices, and end with the AI blocks on feature, embedding, and RAG-indexing pipelines. Find the block closest to the project being presented, read the top pick, and check the *What good looks like* line against the project's own story. Dual writes and the migration side of backfills are covered in [Section 3](#3-database-migrations-real-problems), and testing and shipping pipeline changes is covered in [Section 2](#2-cicd-systems-real-problems).

**Idempotent, re-runnable tasks**

Designing each task so that a retry, a crash-and-resume, or a manual re-run leaves the same data behind, with no duplicates and no gaps.
*What good looks like:* Names the mechanism (overwrite the partition the run owns, delete then write for the run's window, upsert on a key, or one transaction that commits or rolls back as a unit) and describes a real failure it prevented, such as a retry that double-counted.

- [Functional Data Engineering — a modern paradigm for batch data processing (Maxime Beauchemin)](https://maximebeauchemin.medium.com/functional-data-engineering-a-modern-paradigm-for-batch-data-processing-2327ec32c42a) (Medium) — The Airflow creator's January 2018 essay on treating batch ETL like functional programming: pure tasks, table partitions as immutable objects, a persistent immutable staging area, and late-arriving facts.
- [How to make data pipelines idempotent (Start Data Engineering)](https://www.startdataengineering.com/post/why-how-idempotent-data-pipeline/) — Joseph Machado's May 2021 walkthrough of the delete-write pattern (delete the existing data before writing the new data), with a worked example in which a re-run without it leaves stale data from the previous run.
- [How to write transactional workflows (Prefect Docs)](https://www.prefect.io/docs/v3/advanced/transactions) — Groups tasks into transactions that commit or roll back together, with control over commit timing, as a building block for idempotent workflows.

**Backfills and reprocessing history**

Re-running a pipeline over past periods after a bug fix, a schema change, or a late source, without disturbing live runs.
*What good looks like:* States how a backfill differs from a normal run (date range, logic version, which outputs get overwritten), how it was throttled and resumed after a failure, and how the result was reconciled against the old numbers.

- [Backfill (Apache Airflow Docs)](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/backfill.html) — Three reprocessing options for a backfill: Missing Runs, Missing and Errored Runs, or All Runs.
- [Dag Runs (Apache Airflow Docs)](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html) — How a run's data interval and logical date define the slice of data it owns, which is what makes re-running a single period well defined.
- [Partitions and backfills (Dagster Docs)](https://dagster.io/docs/guides/build/partitions-and-backfills) — Dagster's guide to partitioned assets and backfills; the page renders client-side, so only the title was checked.

**Incremental loads without duplicates or gaps**

Processing only new or changed rows instead of rebuilding a table, which makes the run boundary, the unique key, and the strategy choice the main sources of duplicates and missing rows.
*What good looks like:* Names the incremental key and strategy (append, merge on a unique key, delete and insert, or microbatch), says what happens when a run is repeated, and describes the full-refresh path for when the incremental state turns out to be wrong.

- [Idempotence in dbt (dbt Developer Hub)](https://docs.getdbt.com/best-practices/idempotence) — Transformations should be safe to re-run and always give the same result: tables and views rebuild on each run, incremental models need deliberate configuration, and the common pitfall is appending without deduplication or a reliable `unique_key`.
- [About incremental strategy (dbt Developer Hub)](https://docs.getdbt.com/docs/build/incremental-strategy) — The choice of strategy depends on data volume, how reliable the `unique_key` is, and what the platform supports, with microbatch aimed at large time-series data.
- [About microbatch incremental models (dbt Developer Hub)](https://docs.getdbt.com/docs/build/incremental-microbatch) — Batches defined by `event_time` and `batch_size`, a `lookback` setting that reprocesses recent batches to capture late-arriving records, and retries of only the failed batches.

**Late-arriving data in batch jobs**

Rows that show up after the period they belong to has already been processed, which batch jobs handle with a lookback window or with change-based processing.
*What good looks like:* Defines lateness for the source (how late, how often), chooses between a fixed lookback window and incremental change processing, and can state what that choice costs in reprocessed data.

- [Configure incremental models (dbt Developer Hub)](https://docs.getdbt.com/docs/build/incremental-models) — Updates existing rows by `unique_key`, shows a lookback-filter example for late rows, and covers `incremental_predicates`; the page carried a Snowflake column-size banner at the time of checking.
- [Incremental Processing using Netflix Maestro and Apache Iceberg (Netflix TechBlog)](https://netflixtechblog.com/incremental-processing-using-netflix-maestro-and-apache-iceberg-b8ba072ddeeb) (Medium) — November 2023 post by Jun He, Yingyi Zhang, and Pawan Dixit that compares a lookback-window design with incremental change processing on Maestro and Iceberg.

**Slowly changing dimensions and history tables**

Keeping history for attributes that change over time, so reports can show what was true when an event happened.
*What good looks like:* Says which attributes get history and why, names the technique (overwrite, add a row with valid-from and valid-to dates, or keep a mini-dimension), and covers what happens when a change is detected late.

- [Add snapshots to your DAG (dbt Developer Hub)](https://docs.getdbt.com/docs/build/snapshots) — Records changes to a mutable table over time and implements type-2 slowly changing dimensions.
- [Change data capture in dbt (dbt Developer Hub)](https://docs.getdbt.com/best-practices/how-we-handle-cdc/1-intro) — Contrasts an incremental model, which replaces the old row for the same `unique_key`, with a snapshot, which adds a row with `dbt_valid_from` and `dbt_valid_to`; snapshots capture changes only when they run, so they need a schedule.
- [Dimensional Modeling Techniques (Kimball Group)](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) — The canonical catalog of dimensional-modeling techniques, including slowly changing dimension types 0 through 7.

**Code-first ETL and SQL modelling**

Choosing where transformation runs and how it is written, from drag-and-drop ETL tools to version-controlled code and SQL models inside the warehouse.
*What good looks like:* Explains why the transformation moved (or stayed), what testing and documentation came with it, and what the team gave up in the trade.

- [The Rise of the Data Engineer (Maxime Beauchemin, freeCodeCamp)](https://www.freecodecamp.org/news/the-rise-of-the-data-engineer-91be18f1e603/) — January 2017 essay on ETL moving from drag-and-drop tools such as Informatica and IBM DataStage to a programmatic approach built on orchestrators such as Airflow, Oozie, Azkaban, and Luigi, arguing that code is the best abstraction.
- [How to Build a Production Grade Workflow with SQL Modelling (Shopify Engineering)](https://shopify.engineering/build-production-grade-workflow-sql-modelling) — Michelle Ark and Chris Wu's November 2020 post on moving from Starscream, a PySpark-based pipeline platform built in 2014 that now runs 76,000 jobs and writes 300 terabytes a day, to SQL modelling on dbt with added testing and documentation tooling.
- [Materializations best practices (dbt Developer Hub)](https://docs.getdbt.com/best-practices/materializations/1-guide-overview) — dbt's guide to choosing materializations, with an in-depth section on incremental models.

**Orchestrators in operation at scale**

Running a scheduler for thousands of pipelines, where scheduling latency, noisy neighbors, and dependency sprawl are what break first.
*What good looks like:* Gives the numbers (pipelines, runs per day, peak concurrency), names the bottleneck found first (scheduler, metadata database, worker pool, or one team's burst), and the isolation or guardrail added in response.

- [Lessons Learned From Running Apache Airflow at Scale (Shopify Engineering)](https://shopify.engineering/lessons-learned-apache-airflow-scale) — Megan Parker and Sam Wheating's May 2022 post: the largest environment runs over 10,000 Dags, averages over 400 tasks running at a given moment, and handles over 150,000 runs a day, on Airflow 2.2 with the Celery executor on Kubernetes and MySQL 8.
- [Maestro: Data/ML Workflow Orchestrator at Netflix (Netflix TechBlog)](https://netflixtechblog.com/maestro-netflixs-workflow-orchestrator-ee13a06f9c78) (Medium) — July 2024 post: hundreds of thousands of workflows migrated to Maestro, with about half a million jobs a day on average and about 2 million on busy days; the URL slug still carries the older title.
- [Maestro (Netflix, GitHub)](https://github.com/Netflix/maestro) — The open-source repository; the README describes a fully managed workflow-as-a-service for thousands of users that schedules hundreds of thousands of workflows and millions of jobs a day, with a strict SLO through traffic spikes.

**Task dependencies, retries, and failure handling**

How an orchestrator models dependencies between tasks, what it does when one fails, and which states a task can be in.
*What good looks like:* Describes retry and timeout settings per task, which failures should page someone and which should retry silently, and what downstream tasks do when an upstream one fails or is skipped.

- [Tasks (Apache Airflow Docs)](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/tasks.html) — Task states including `upstream_failed`, `up_for_retry`, `up_for_reschedule`, and `deferred`, plus operators, sensors, and the TaskFlow API.
- [Dags (Apache Airflow Docs)](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html) — How task dependencies are declared and how callbacks run when a whole workflow completes.
- [Best Practices (Apache Airflow Docs)](https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html) — Organized as a three-step process: write the Dag, test it, and configure the environment.

**Data-aware scheduling: assets instead of clocks**

Scheduling by the data that must exist rather than by the time of day, so a downstream job runs when its inputs have actually been updated.
*What good looks like:* Says what triggers each run (an upstream update, a freshness policy, or a cron) and what happens when an upstream is late, instead of padding the schedule with sleep time.

- [Assets (Dagster Docs)](https://dagster.io/docs/guides/build/assets) — Defines an asset as an object in persistent storage, such as a table, file, or persisted machine learning model, and an asset definition as code describing how to produce and update it.
- [Asset-Aware Scheduling (Apache Airflow Docs)](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html) — Added in Airflow 2.4: a Dag can be scheduled on an asset update, an asset counts as updated only if the producing task succeeds, and a Dag that consumes several assets runs once all have been updated since its last run.
- [LakeChime: A Data Trigger Service for Modern Data Lakes (LinkedIn Engineering)](https://www.linkedin.com/blog/engineering/data-management/lakechime-a-data-trigger-service-for-modern-data-lakes) — May 2024 post by Walaa Eldin Moustafa and co-authors on data triggers that signal when data is available, tied to the lake's metadata and table format.

**Freshness SLAs and when batch is enough**

Agreeing how fresh the data has to be, measuring it, and deciding whether a batch tool can meet the target or a streaming system is needed.
*What good looks like:* States the freshness target in minutes or hours with a measured number, shows how staleness is detected, and justifies batch versus streaming by the requirement rather than by preference.

- [Source freshness (dbt Developer Hub)](https://docs.getdbt.com/docs/deploy/source-freshness) — An interface over source-freshness checks that shows whether source data is meeting the service level agreement (SLA) defined for it; the page is marked as a dbt platform feature.
- [Near real-time data in dbt (dbt Developer Hub)](https://docs.getdbt.com/best-practices/how-we-handle-real-time-data/1-intro) — dbt is batch-oriented, 5 to 15 minute freshness is feasible, and sub-second latency needs a streaming database; the patterns covered include incremental models, dynamic tables, materialized views, and lambda views.

**Late and out-of-order events: event time, watermarks, and triggers**

Streaming data arrives out of order and late, so results depend on whether the pipeline windows by event time or processing time and on when it decides a window is complete.
*What good looks like:* Distinguishes event time from processing time, says how lateness is bounded (watermark and allowed lateness) and what happens to data that arrives after that, and shows how results are refined or corrected.

- [Streaming 101: The world beyond batch (Tyler Akidau, O'Reilly)](https://www.oreilly.com/radar/the-world-beyond-batch-streaming-101/) — Event time versus processing time and why the difference matters for correctness.
- [Streaming 102: The world beyond batch (Tyler Akidau, O'Reilly)](https://www.oreilly.com/radar/the-world-beyond-batch-streaming-102/) — The four questions (what is computed, where in event time, when in processing time, and how refinements relate), with watermarks, triggers, and accumulation.
- [Timely Stream Processing (Apache Flink Docs)](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/) — Event time and watermarks, lateness, and windowing in Flink's documentation.

**The Dataflow model: one description for batch and streaming**

Describing a computation once (what, where in event time, when, how) so the same logic covers bounded and unbounded data.
*What good looks like:* Explains the model well enough to place the project's windowing, trigger, and accumulation choices in it, and says what the runner guaranteed versus what the application had to handle.

- [The Dataflow Model: A Practical Approach to Balancing Correctness, Latency, and Cost in Massive-Scale, Unbounded, Out-of-Order Data Processing (VLDB 2015)](https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf) — The Dataflow Model paper, whose title states the trade-off between correctness, latency, and cost for unbounded, out-of-order data.
- [Basics of the Beam model (Apache Beam Docs)](https://beam.apache.org/documentation/basics/) — The core concepts of the Beam model, with sections on watermarks and late data and on triggers.
- [Beam Programming Guide (Apache Beam Docs)](https://beam.apache.org/documentation/programming-guide/) — A language-agnostic, high-level guide to building and testing pipelines with the Beam SDKs.

**Delivery semantics: at-most-once, at-least-once, exactly-once**

What a broker or engine can actually guarantee when a process crashes mid-message, and what that implies for the pipeline built on top.
*What good looks like:* Says which guarantee each hop provides (source, processing, sink), why "exactly once" holds only inside a defined boundary, and where duplicates were still possible.

- [Fault Tolerance (Apache Flink Docs)](https://nightlies.apache.org/flink/flink-docs-stable/docs/learn-flink/fault_tolerance/) — Defines at-most-once, at-least-once, and exactly-once guarantees, with a section on exactly-once end to end.
- [Transactions in Apache Kafka (Confluent)](https://www.confluent.io/blog/transactions-apache-kafka/) — Apurva Mehta and Jason Gustafson's November 2017 post on how Kafka transactions work, a follow-up to an earlier post on exactly-once semantics; it carries a pointer to a newer resource.
- [KIP-98 - Exactly Once Delivery and Transactional Messaging (Apache Kafka Wiki)](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/66854913/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging) — The design proposal behind Kafka's idempotent producer and transactions; the page lists its status as Adopted.

**End-to-end exactly-once into sinks**

Extending exactly-once past the stream processor to the table, topic, or warehouse that receives the output, usually with two-phase commits, transactional writes, or idempotent writes.
*What good looks like:* Names the sink's mechanism (two-phase commit, transactional write stream, or idempotent upsert) and describes what a failure between pre-commit and commit looked like.

- [An Overview of End-to-End Exactly-Once Processing in Apache Flink (with Apache Kafka, too!) (Apache Flink Blog)](https://flink.apache.org/2018/02/28/an-overview-of-end-to-end-exactly-once-processing-in-apache-flink-with-apache-kafka-too/) — Piotr Nowojski and Mike Winters' February 2018 post, adapted from a Flink Forward Berlin 2017 talk, on end-to-end exactly-once with Flink and Kafka and the `TwoPhaseCommitSinkFunction`.
- [Introduction to the Storage Write API (gRPC) (BigQuery Docs)](https://docs.cloud.google.com/bigquery/docs/write-api-grpc) — A streaming and batch ingestion API over gRPC whose features include stream-level transactions and exactly-once delivery semantics.
- [Real-Time Exactly-Once Ad Event Processing with Apache Flink, Kafka, and Pinot (Uber Engineering)](https://www.uber.com/blog/real-time-exactly-once-ad-event-processing/) — Uber's write-up on exactly-once ad-event processing; the page renders client-side, so only the title was checked.

**Idempotency keys and idempotent consumers**

Making repeated delivery harmless: a unique ID per operation so the receiver recognizes a retry and applies it once.
*What good looks like:* Says where the key comes from, where it is stored, how long it is kept, and what the consumer returns on a repeat, with a concrete duplicate that was prevented.

- [Pattern: Idempotent Consumer (microservices.io)](https://microservices.io/patterns/communication-style/idempotent-consumer.html) — A broker with at-least-once delivery may deliver the same message repeatedly, so the consumer must be idempotent: processing a message again must have the same outcome as processing it once.
- [Designing robust and predictable APIs with idempotency (Stripe)](https://stripe.com/blog/idempotency) — Brandur Leach's February 2017 post: a client-generated unique ID per operation lets a retried request avoid double-charging.
- [Building Resilient GraphQL APIs Using Idempotency (Shopify Engineering)](https://shopify.engineering/building-resilient-graphql-apis-using-idempotency) — Todd Jefferson's August 2019 post on adding idempotency to Shopify's GraphQL APIs so the Payment Service avoids double-charging.

**Deduplication and upserts**

Removing duplicate rows when the source or the pipeline can deliver the same record more than once.
*What good looks like:* Names the dedup key and the tie-breaker (first, last, or highest version), bounds how long state is kept, and shows where dedup happens relative to the sink.

- [Deduplication (Apache Flink Docs)](https://nightlies.apache.org/flink/flink-docs-stable/docs/sql/reference/queries/deduplication/) — Removes rows duplicated over a set of columns, keeping the first or last, using `ROW_NUMBER()`; notes that duplicates reach the sink after a failover when upstream ETL is not end-to-end exactly-once, and break `SUM` and `COUNT`.
- [Structured Streaming Programming Guide (Apache Spark Docs)](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html) — Shows `withWatermark("timestamp", "10 minutes")` with a windowed `groupBy` and `dropDuplicates`; without a bound on lateness, the state kept for deduplication grows.
- [Table deletes, updates, and merges (Delta Lake Docs)](https://docs.delta.io/delta-update/) — Upsert with `MERGE`, with sections on deduplicating when writing into Delta tables, a type-2 slowly changing dimension operation, writing change data, and upserting from streaming queries with `foreachBatch`.

**Atomic publishes: table formats and transaction logs**

Making a batch write visible all at once, or not at all, so readers never see half a load.
*What good looks like:* Explains the commit mechanism and how a failed job leaves the table unchanged, instead of saying only that the format is ACID.

- [Delta Lake: High-Performance ACID Table Storage over Cloud Object Stores (VLDB 2020)](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf) — The Delta Lake paper on ACID table storage over cloud object stores.
- [Iceberg Table Spec (Apache Iceberg)](https://iceberg.apache.org/spec/) — The specification for managing a large, slow-changing collection of files as a table; versions 1, 2, and 3 are adopted and version 4 is under active development.
- [Introduction (Apache Iceberg Docs)](https://iceberg.apache.org/docs/latest/) — The documentation overview, whose user-experience claims include schema evolution that works and won't inadvertently un-delete data.

**Write-Audit-Publish**

Writing new data somewhere consumers cannot see, validating it, and only then publishing it.
*What good looks like:* Names where the staged data lived, what the audit checked, and how the publish step was made atomic.

- [Data Engineering Patterns: Write-Audit-Publish (WAP) (lakeFS)](https://lakefs.io/blog/data-engineering-patterns-write-audit-publish/) — Robin Moffatt's post (May 2023, updated August 2025) on the pattern, which it says Netflix popularized in a 2017 DataWorks Summit talk by Michelle Winters.
- [Branching and Tagging (Apache Iceberg Docs)](https://iceberg.apache.org/docs/latest/branching/) — Covers branches and tags, including an Audit Branch workflow enabled with `write.wap.enabled`.

**Schema evolution without breaking consumers**

Adding, removing, or changing fields in an event or table while producers and consumers deploy on different schedules.
*What good looks like:* States the compatibility rule enforced (backward, forward, or full), where it is checked (registry or CI), and how a breaking change was rolled out when one was unavoidable.

- [Schema Evolution and Compatibility for Schema Registry on Confluent Platform (Confluent Docs)](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html) — Defines the Backward, Forward, and Full compatibility types, with transitive variants.
- [Schema evolution in Avro, Protocol Buffers and Thrift (Martin Kleppmann)](https://martin.kleppmann.com/2012/12/05/schema-evolution-in-avro-protocol-buffers-thrift.html) — Martin Kleppmann's December 2012 comparison of schema evolution in the three formats.
- [Apache Avro specification (Apache Avro)](https://avro.apache.org/docs/current/specification/) _(verify)_ — The canonical Avro specification.

**Data contracts**

A written, versioned agreement between a data producer and its consumers about shape, meaning, and guarantees, enforced in tooling instead of in a wiki.
*What good looks like:* Names who owns the contract, what it contains (schema, semantics, freshness, quality rules), how a violation is caught before consumers see it, and how a change is negotiated.

- [The Rise of Data Contracts (Chad Sanderson, Data Products)](https://dataproducts.substack.com/p/the-rise-of-data-contracts) — Chad Sanderson's August 2022 essay introducing data contracts.
- [Open Data Contract Standard (Bitol)](https://bitol-io.github.io/open-data-contract-standard/latest/) — The Open Data Contract Standard (ODCS): the keys and values expected in a YAML data contract, with sections that include Fundamentals, Schema, Data Quality, and Pricing.
- [datacontract-cli (Data Contract, GitHub)](https://github.com/datacontract/datacontract-cli) — Open-source data contract testing, built on the Open Data Contract Standard.

**Contracts, versions, and ownership inside the warehouse**

Enforcing shape guarantees on shared models and giving each dataset an owner, so downstream teams can depend on a table without reading its SQL.
*What good looks like:* Shows which models are public interfaces, what the contract guarantees (columns, types, constraints), how breaking changes are versioned, and who is accountable when a model breaks.

- [Model contracts (dbt Developer Hub)](https://docs.getdbt.com/docs/mesh/govern/model-contracts) — Defines a model's shape as a set of upfront guarantees, which dbt verifies while building the model.
- [Model versions (dbt Developer Hub)](https://docs.getdbt.com/docs/mesh/govern/model-versions) — A dbt Mesh feature for tracking changes and updates to models over time.
- [Data Mesh Principles and Logical Architecture (Zhamak Dehghani, martinfowler.com)](https://martinfowler.com/articles/data-mesh-principles.html) — Zhamak Dehghani's December 2020 article laying out four principles: domain ownership, data as a product, a self-serve data platform, and federated computational governance.

**Lineage and impact analysis**

Knowing which jobs and datasets feed which, so a failure or a schema change can be traced to what it affects.
*What good looks like:* Shows a concrete question lineage answered (what breaks if this column changes, which dashboards are stale) and how lineage is captured (emitted by jobs or reverse-engineered from SQL).

- [OpenLineage (project site)](https://openlineage.io/) — An open framework for lineage collection and analysis that tracks metadata about datasets, jobs, and runs.
- [Rebuilding Data Lineage at LinkedIn: From Storage to Compute (LinkedIn Engineering)](https://www.linkedin.com/blog/engineering/infrastructure/rebuilding-data-lineage-at-linkedin-from-storage-to-compute) — November 2026 post by Yang Yang and co-authors, at a scale of tens of thousands of workflows, millions of datasets, and tens of millions of lineage events a day.

**Tests inside the pipeline**

Assertions that run with the data (nulls, uniqueness, accepted values, schema, freshness) and stop bad data from moving downstream.
*What good looks like:* Separates blocking checks from warnings, says which failures page someone, and gives a real bad-data incident the tests caught or missed.

- [Add data tests to your DAG (dbt Developer Hub)](https://docs.getdbt.com/docs/build/data-tests) — Data tests are assertions about models and other resources in a dbt project; the page also notes that tests are now called data tests to separate them from unit tests.
- [Testing assets with asset checks (Dagster Docs)](https://dagster.io/docs/guides/test/asset-checks) — Checks attached to assets, with examples such as a null-column check, schema adherence, and freshness.
- [Great Expectations documentation (Great Expectations)](https://docs.greatexpectations.io/docs/home/) — Documentation for GX Core, the Great Expectations Python library for data validation.

**Testing a pipeline change before it reaches production**

Running a changed transformation against realistic data in CI, including the incremental path that only misbehaves against existing state. Wiring data checks into a CI workflow is covered in [Section 2](#2-cicd-systems-real-problems).
*What good looks like:* Tests both the incremental and the full-refresh path, builds the CI environment from production-like data without copying everything, and cleans it up afterward.

- [Clone incremental models as the first step of your CI job (dbt Developer Hub)](https://docs.getdbt.com/best-practices/clone-incremental-models) — Uses `dbt clone` (dbt 1.6 or newer, on warehouses with zero-copy clones) so a CI job can test incremental models in both incremental and full-refresh modes.

**Validation libraries for dataframes and Spark**

Libraries that express data checks as code and run them inside a job or a notebook.
*What good looks like:* Chooses the library for a stated reason (engine, scale, who writes the checks) and shows what a failed check does to the run.

- [Deequ (AWS Labs, GitHub)](https://github.com/awslabs/deequ) — A library built on Apache Spark for defining "unit tests for data", which measure data quality in large datasets.
- [Pandera documentation (Pandera)](https://pandera.readthedocs.io/en/stable/) — A Union.ai open-source API for validating dataframe-like objects (pandas, polars, dask, modin, ibis, and others) at runtime inside data pipelines.
- [Soda documentation (Soda)](https://docs.soda.io/) — Covers data contracts, metric monitoring, and reconciliation checks that compare a migrated or synced dataset with its source; the page carried a banner for a December 15 launch at the time of checking.

**Data quality programs at scale**

Company-wide data quality efforts: how checks, ownership, and scoring were rolled out across thousands of datasets.
*What good looks like:* Describes what was measured, who was accountable, how coverage grew, and what changed in the incident rate or time to detect.

- [Data Quality at Airbnb. Part 1 — Rebuilding at Scale (Airbnb Engineering)](https://medium.com/airbnb-engineering/data-quality-at-airbnb-e582465f3ef7) (Medium) — November 2020 post by Jonathan Parks, Vaughn Quoss, and Paul Ellwood on rebuilding data quality at Airbnb.
- [Balancing quality and coverage with our data validation framework (Dropbox Tech)](https://dropbox.tech/infrastructure/balancing-quality-and-coverage-with-our-data-validation-framework) — Alexey Sanko's February 2023 post on a validation framework for a data lake of more than 55 PB.
- [Scalable Automated Config-driven data Validation with ValiData (LinkedIn Engineering)](https://www.linkedin.com/blog/engineering/data-management/scalable-automated-config-driven-data-validation) — Bharadwaj Jayaraman and Manoj Kumar's March 2024 post on validation that compares metric values of test datasets against production or source-of-truth datasets.

**Anomaly detection on pipeline metrics**

Statistical monitoring of row counts, distributions, and freshness, for the failures no hand-written rule anticipated.
*What good looks like:* Explains the false-positive and false-negative trade-off the team accepted, what is monitored automatically versus asserted by hand, and who gets alerted.

- [Monitoring Data Quality at Scale with Statistical Modeling (Uber Engineering)](https://www.uber.com/blog/monitoring-data-quality-at-scale/) — Uber's post on statistical monitoring of data quality; the page renders client-side, so only the title was checked.

**Log-based versus query-based change capture**

Capturing row-level changes from a database by reading its transaction log, or by polling tables with timestamps or version columns.
*What good looks like:* Explains why the team picked log-based or query-based capture (deletes, ordering, load on the source, schema changes) and what the capture process guarantees on restart.

- [Debezium Architecture (Debezium Docs)](https://debezium.io/documentation/reference/stable/architecture.html) — Debezium is most commonly deployed through Kafka Connect, with the MySQL connector reading the binlog and the PostgreSQL connector reading a logical replication stream.
- [Turning the database inside-out with Apache Samza (Martin Kleppmann)](https://martin.kleppmann.com/2015/03/04/turning-the-database-inside-out.html) — March 2015 transcript of a Strange Loop 2014 talk that treats the database as an always-growing collection of immutable facts, with indexes and caches as derived data.
- [Capturing Every Change From Shopify's Sharded Monolith (Shopify Engineering)](https://shopify.engineering/capturing-every-change-shopify-sharded-monolith) — John Martin and Adam Bellemare's March 2021 post on moving from query-based change capture (Longboat) to log-based capture with Kafka Connect and Debezium.

**Initial loads and incremental snapshots**

Bootstrapping a downstream copy from a table that is still being written, and re-snapshotting without pausing the change stream.
*What good looks like:* Explains how the snapshot is reconciled with the live change stream (watermarks, chunked reads), what happens if the log has already been trimmed, and how a re-sync is triggered on demand.

- [Incremental Snapshots in Debezium (Debezium Blog)](https://debezium.io/blog/2021/10/07/incremental-snapshots/) — Jiri Pechanec's October 2021 post on incremental snapshots, which build on the DBLog watermark approach.
- [DBLog: A Watermark Based Change-Data-Capture Framework (arXiv)](https://arxiv.org/abs/2010.12597) — The DBLog paper behind the watermark approach.
- [DBLog: A Generic Change-Data-Capture Framework (Netflix TechBlog)](https://netflixtechblog.com/dblog-a-generic-change-data-capture-framework-69351fb9099b) (Medium) — December 2019 post: transaction logs have limited retention, so dumps are needed, and existing tools stall log processing during dumps, lack on-demand dumps, or lock tables.

**Postgres logical decoding and replication slots**

How a Postgres-backed capture pipeline reads changes, and the operational risk of a replication slot that nobody is consuming.
*What good looks like:* Knows what a replication slot retains, how its lag is monitored, and what happened when a stalled consumer let write-ahead log pile up.

- [Logical Decoding Concepts (PostgreSQL Documentation)](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html) — The concepts chapter of the Postgres manual (section 47.2 in the version 19 docs) behind logical decoding and replication slots.
- [Mastering Postgres Replication Slots: Preventing WAL Bloat and Other Production Issues (Gunnar Morling)](https://www.morling.dev/blog/mastering-postgres-replication-slots/) — July 2025 post on preventing WAL bloat and other production issues with replication slots.
- [Debezium connector for PostgreSQL (Debezium Docs)](https://debezium.io/documentation/reference/stable/connectors/postgresql.html) — How the Debezium connector reads changes from Postgres.

**The outbox pattern and avoiding dual writes**

Publishing events reliably by writing them to an outbox table in the same transaction as the business change and capturing that table, instead of writing to the database and the broker separately. The migration-side hazards of dual writes are covered in [Section 3](#3-database-migrations-real-problems).
*What good looks like:* Explains the failure the dual write caused or would cause, how an outbox row becomes an event, and how consumers handle duplicates.

- [Outbox Event Router (Debezium Docs)](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) — Debezium's single message transform for capturing an outbox table and routing its rows as events.
- [Capturing Data Evolution in a Service-Oriented Architecture (Airbnb Engineering)](https://medium.com/airbnb-engineering/capturing-data-evolution-in-a-service-oriented-architecture-72f7c643ee6f) (Medium) — Jad Abi-Samra's August 2018 post on SpinalTap, which argues that log-based capture retains ordering and transaction boundaries that dual writes cannot.

**Kafka Connect failure handling**

What a connector does with a record it cannot convert or write: stop, skip it, or park it in a dead-letter queue.
*What good looks like:* States the error-tolerance setting chosen and why, where bad records go, who looks at them, and how they are replayed.

- [Kafka Connect Deep Dive – Error Handling and Dead Letter Queues (Confluent)](https://www.confluent.io/blog/kafka-connect-deep-dive-error-handling-dead-letter-queues/) — Robin Moffatt's March 2019 post: dead letter queues are available from Kafka 2.0, and `errors.tolerance = none` is the default.
- [KIP-618: Exactly-Once Support for Source Connectors (Apache Kafka Wiki)](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/153816406/KIP-618+Exactly-Once+Support+for+Source+Connectors) — Chris Egerton's proposal for exactly-once support in source connectors; the page lists its status as Accepted and was last updated in June 2023.

**Operating Kafka as the event bus**

Running the event backbone itself: producers in application code, multi-tenant clusters, and cross-region mirroring.
*What good looks like:* Gives concrete numbers and failure modes (producer blocking, partition skew, consumer lag, mirroring lag) and shows what the team standardized so product teams could not break the bus.

- [Kafka Producer Pipeline for Ruby on Rails (Shopify Engineering)](https://shopify.engineering/kafka-producer-pipeline-for-ruby-on-rails) — Simon Eskildsen's July 2014 post on integrating Kafka, which runs on the JVM, into an infrastructure that is mainly Ruby on Rails and Go.
- [Running Apache Kafka on Kubernetes at Shopify (Shopify Engineering)](https://shopify.engineering/running-apache-kafka-on-kubernetes-at-shopify) — Sam Obeid's November 2018 post: Kafka adopted in 2014, regional clusters mirrored into an aggregate cluster for the data warehouse with MirrorMaker, and many multi-tenant clusters by 2016.

**High-volume event ingestion**

Collecting product and telemetry events at very high rates and landing them reliably for downstream consumers.
*What good looks like:* Gives events per day and peak per second, says where the asynchronous boundary and the buffering live, and how event types and schemas are governed at the edge.

- [Rebuilding LinkedIn's Tracking Infrastructure: Scaling, Migrating, and Hardening a High-Volume Event Pipeline (LinkedIn Engineering)](https://www.linkedin.com/blog/engineering/infrastructure/rebuilding-linkedins-tracking-infrastructure-scaling-migrating-and-hardening-a-high-volume-event-pipeline) — October 2026 post by Pravesh Gupta and Pranav Mutharia: hundreds of billions of events a day, millions per second at peak, and several hundred event types; the post says the work was not simply a REST-to-gRPC migration, with Kafka as the asynchronous boundary.
- [The evolution of the Venice ingestion pipeline (LinkedIn Engineering)](https://www.linkedin.com/blog/engineering/infrastructure/evolution-of-the-venice-ingestion-pipeline) — Gaojie Liu and Jialin Liu's November 2025 post on the ingestion pipeline behind Venice, which serves over 2,600 production stores.
- [Evolution of the Netflix Data Pipeline (Netflix TechBlog)](https://netflixtechblog.com/evolution-of-the-netflix-data-pipeline-da246ca36905) (Medium) — February 2016 post tracing Chukwa V1.0, V1.5 (with a real-time branch), and V2.0, the Kafka-fronted Keystone pipeline that went live in December 2015.

**Lambda versus Kappa**

Whether to keep a batch layer and a speed layer (Lambda) or treat everything as a stream and reprocess by replaying the log (Kappa).
*What good looks like:* States the requirement that drove the choice (reprocessing, correctness, operational cost), what the second code path cost, and how reprocessing worked in practice.

- [Questioning the Lambda Architecture (Jay Kreps, O'Reilly)](https://www.oreilly.com/radar/questioning-the-lambda-architecture/) — Jay Kreps's July 2014 post; the Kappa site credits an article by Kreps with first describing the Kappa idea.
- [Kappa Architecture - Where Every Thing Is A Stream (kappa-architecture.com)](https://milinda.pathirage.org/kappa-architecture.com/) — Describes Kappa as Lambda with the batch processing system removed: an append-only immutable log is streamed through a computation system into serving stores, and only one set of code needs to be maintained.
- [Lambda architecture (Wikipedia)](https://en.wikipedia.org/wiki/Lambda_architecture) — Overview of the batch, speed, and serving layers, with a criticism section that covers the Kappa alternative.

**Unifying batch and stream code paths**

Removing the duplicate logic of a Lambda setup by running one definition of the computation over both history and live data.
*What good looks like:* Quantifies what the unification saved (processing time, code paths, on-call load) and what had to change in the data model to make one pipeline serve both.

- [Unified Streaming And Batch Pipelines At LinkedIn: Reducing Processing time by 94% with Apache Beam (LinkedIn Engineering)](https://www.linkedin.com/blog/engineering/data-streaming-processing/unified-streaming-and-batch-pipelines-at-linkedin-reducing-proc) — March 2023 post by Yuhong Cheng, Shangjin Zhang, Xinyu Liu, and Yi Pan: a previous Lambda setup used two different systems for batch and stream processing, and the unified Apache Beam pipeline reduced processing time by 94%.
- [Venice Hybrid: Doing Lambda Better (LinkedIn Engineering)](https://www.linkedin.com/blog/engineering/open-source/venice-hybrid-doing-lambda-better) — Matthew Wise's December 2017 post on Venice hybrid stores, which consume both batch and streaming sources.
- [Real-time Data Infrastructure at Uber (arXiv)](https://arxiv.org/abs/2104.00087) — Yupeng Fu and Chinmay Soman's paper on Uber's real-time data infrastructure.

**Lakehouse and medallion layering**

Organizing data into raw, cleaned, and aggregated layers on open table formats, so one copy serves analytics and machine learning.
*What good looks like:* Defines what each layer guarantees and who may read it, where quality checks sit between layers, and what was deliberately left unmodeled.

- [What is Medallion Architecture? (Databricks)](https://www.databricks.com/blog/what-is-medallion-architecture) — The bronze (raw), silver (cleaned), and gold (aggregated) layering pattern.
- [Lakehouse: A New Generation of Open Platforms that Unify Data Warehousing and Advanced Analytics (CIDR 2021)](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf) — The CIDR 2021 paper whose title states the lakehouse proposition: one open platform for data warehousing and advanced analytics.

**Growing a data platform: scale, peaks, and migrations**

Surviving a 10x growth in data or a seasonal peak without a rewrite, through capacity planning and by changing the ingestion design.
*What good looks like:* Gives growth rates and the specific bottleneck each stage hit, and describes the redesign (not just a bigger cluster) together with its migration plan.

- [Building and scaling Notion's data lake (Notion)](https://www.notion.com/blog/building-and-scaling-notions-data-lake) — Data grew 10x in three years and doubles every 6 to 12 months; the post traces the move from 480 hourly Fivetran connectors (one per Postgres shard) into Snowflake to Debezium, Kafka, Hudi, Spark, and S3.
- [How to Reliably Scale Your Data Platform for High Volumes (Shopify Engineering)](https://shopify.engineering/reliably-scale-data-platform) — Arbab Ahmed and Bruno Deszczynski's December 2020 post on preparing the data platform for Black Friday and Cyber Monday, when it saw an average throughput increase of 150 percent during a record weekend of more than $5.1 billion in sales.

**Training-serving skew and ML technical debt**

ML pipelines fail in ways ordinary ETL does not: features computed differently in training and serving, hidden data dependencies, and feedback loops.
*What good looks like:* Names where skew could enter (logging, transformations, time), what is logged at serving time and reused for training, and which tests (data, model, infrastructure) gate a release.

- **[AI]** [Rules of Machine Learning: Best Practices for ML Engineering (Google for Developers)](https://developers.google.com/machine-learning/guides/rules-of-ml) — Martin Zinkevich's rules, including Rule #29: log the features used at serving time and use them for training.
- **[AI]** [Hidden Technical Debt in Machine Learning Systems (NIPS 2015)](https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) — Sculley et al.; the abstract lists boundary erosion, entanglement, hidden feedback loops, undeclared consumers, and data dependencies, among other problems.
- **[AI]** [The ML Test Score: A Rubric for ML Production Readiness and Technical Debt Reduction (Google Research)](https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/) — Breck et al. (IEEE Big Data 2017) on testing and monitoring as the keys to production readiness of an ML system.

**Point-in-time-correct features**

Building training sets with the feature values that were known at the time of each label, so the model is not trained on information from the future.
*What good looks like:* Explains how leakage was prevented (as-of joins on event timestamps), how the same definitions serve training and online serving, and how feature backfills were validated.

- **[AI]** [Point-in-time joins (Feast Docs)](https://docs.feast.dev/getting-started/concepts/point-in-time-joins) — Feature values in Feast are modeled as time-series records, the basis for point-in-time-correct training sets; the page is labeled Alpha.
- **[AI]** [Chronon - Open-Source Feature Platform for Machine Learning (chronon.ai)](https://chronon.ai/) — An open-source feature platform that advertises guaranteed point-in-time correctness to eliminate data leakage, with one API across batch, streaming, and serving.
- **[AI]** [Feast: the Open Source Feature Store (Feast Docs)](https://docs.feast.dev/) — Introduces Feast as an open-source feature store for defining, managing, validating, and serving features in batch and real-time environments.

**Validating data and monitoring drift for models**

Checking training and serving data against a schema and watching for distribution shift after launch.
*What good looks like:* Names the statistics tracked, the thresholds, and the response to an alert (retrain, roll back, or investigate the upstream feed), with an example of drift the monitoring caught.

- **[AI]** [Get started with TensorFlow Data Validation (TFX)](https://www.tensorflow.org/tfx/data_validation/get_started) — Analyzes training and serving data to compute descriptive statistics, infer a schema, and detect data anomalies.
- **[AI]** [Data Distribution Shifts and Monitoring (Chip Huyen)](https://huyenchip.com/2022/02/07/data-distribution-shifts-and-monitoring.html) — February 2022 note created for Stanford's CS 329S, on distribution shifts and how to monitor for them.
- **[AI]** [Real-time machine learning: challenges and solutions (Chip Huyen)](https://huyenchip.com/2022/01/02/real-time-machine-learning-challenges-and-solutions.html) — January 2022 post, updated in January 2023 to separate real-time features from near real-time features.

**ML platforms**

The shared platform around feature pipelines, training, and serving that individual teams build on.
*What good looks like:* Explains what the platform standardized, what it left to teams, and how a model moves from notebook to production.

- **[AI]** [Meet Michelangelo: Uber's Machine Learning Platform (Uber Engineering)](https://www.uber.com/blog/michelangelo-machine-learning-platform/) — Uber's post on its ML platform; the page renders client-side, so only the title was checked.
- **[AI]** [The Magic of Merlin: Shopify's New Machine Learning Platform (Shopify Engineering)](https://shopify.engineering/merlin-shopify-machine-learning-platform) — Isaac Vidas's April 2022 post on a platform built to handle different, often conflicting, requirements, inputs, data types, dependencies, and integrations.
- **[AI]** [Unlocking Real-time Predictions with Shopify's Machine Learning Platform (Shopify Engineering)](https://shopify.engineering/shopifys-machine-learning-platform-real-time-predictions) — Isaac Vidas's March 2023 follow-up on adding online inference to Merlin, which is built on Ray.

**Operating many AI pipelines on one platform**

A common ecosystem for running thousands of AI pipelines instead of one-off scripts per team.
*What good looks like:* Describes the shared abstractions, how pipelines are tested and promoted, and how failures are isolated per team.

- **[AI]** [OpenConnect: LinkedIn's Next-Generation AI Pipeline Ecosystem (LinkedIn Engineering)](https://www.linkedin.com/blog/engineering/infrastructure/openconnect-linkedins-next-generation-ai-pipeline-ecosystem) — July 2025 post by Ankit Goyal and co-authors on an AI pipeline ecosystem that runs thousands of AI pipelines daily.

**RAG ingestion: parsing, chunking, and context**

Turning documents into retrievable chunks: parsing, splitting, adding context, and deciding what metadata to carry.
*What good looks like:* States the chunking choice and the retrieval metric that justified it, shows how adding context or metadata affected recall, and says what changed for tables, code, or scanned pages.

- **[AI]** [Introducing Contextual Retrieval (Anthropic)](https://www.anthropic.com/research/contextual-retrieval) — September 2024 post that starts from a primer on RAG and introduces contextual retrieval; it reports failed retrievals cut by 49%, or by 67% with reranking.
- **[AI]** [Chunking Strategies for LLM Applications (Pinecone)](https://www.pinecone.io/learn/chunking-strategies/) — Roie Schwaber-Cohen and Arjun Patel's guide to what chunking is, why applications need it, and how to choose a strategy; the page is dated October 22, 2026.

**Re-ingestion without duplicates or stale chunks**

Updating a document corpus so changed documents replace their old chunks and deleted documents disappear.
*What good looks like:* Describes the stable ID scheme or content hash, how deletions propagate, and how the index was verified against the source after a re-run.

- **[AI]** [Upsert data (Pinecone Docs)](https://docs.pinecone.io/guides/data/upsert-data) — If an ID already exists, upserting overwrites the entire document; the page also covers batching for throughput and namespaces for partitioning.
- **[AI]** [Ingestion Pipeline (LlamaIndex Docs)](https://developers.llamaindex.ai/python/framework/module_guides/loading/ingestion_pipeline/) — Caches each node-and-transformation pair, and with a docstore keeps a map of document ID to hash: a changed hash re-processes and upserts the document, and an unchanged hash skips it.

**Re-embedding and index swaps**

Replacing an embedding model or index without downtime: build the new index in the background, then switch readers with an alias.
*What good looks like:* Explains how the new index was validated against the old one before cutover, how rollback works, and how long the old index was kept.

- **[AI]** [Collections (Qdrant Docs)](https://qdrant.tech/documentation/manage-data/collections/) — Collection aliases switch atomically: build a second collection in the background, then switch the alias without affecting concurrent requests.
- **[AI]** [Aliases (Elastic Docs)](https://www.elastic.co/docs/manage-data/data-store/aliases) — The aliases API performs multiple actions in a single atomic operation, so an alias can be swapped with no downtime.
- **[AI]** [Collection aliases (Weaviate Docs)](https://docs.weaviate.io/weaviate/manage-collections/collection-aliases) — Added in v1.32; aliases are useful for migrating between collections without downtime.

**Batch inference for bulk LLM jobs**

Running large offline jobs (embedding, classification, enrichment, evals) through a batch API at lower cost instead of per-request calls.
*What good looks like:* States the discount and the turnaround trade-off, how requests are keyed so results can be matched and retried, and how partial failures are handled.

- **[AI]** [Batch processing (Claude Platform Docs)](https://platform.claude.com/docs/en/build-with-claude/batch-processing) — 50% off, up to 100,000 requests or 256 MB per batch, most batches finish within an hour, and batches expire after 24 hours.
- **[AI]** [Batch API (OpenAI API)](https://developers.openai.com/api/docs/guides/batch) — 50% lower cost, up to 50,000 requests and a 200 MB input file per batch, a 24-hour completion window, and a unique `custom_id` per request.
- **[AI]** [Batch processing with the Batch API (OpenAI Cookbook)](https://developers.openai.com/cookbook/examples/batch_processing) — A worked recipe that the page marks as archived and possibly referencing outdated models or APIs.

**Large text-data pipelines for LLM training**

Filtering, deduplicating, and tokenizing web-scale text for pretraining, where the pipeline's decisions shape the model.
*What good looks like:* Explains the filters and dedup stages, how each was validated, and how the pipeline was parallelized.

- **[AI]** [FineWeb: decanting the web for the finest text data at scale (Hugging Face)](https://huggingface.co/spaces/HuggingFaceFW/blogpost-fineweb-v1) — Hugging Face's write-up of how the FineWeb dataset was built; the page renders client-side, so only the title was checked.
- **[AI]** [DataTrove (Hugging Face, GitHub)](https://github.com/huggingface/datatrove) — A library to process, filter, and deduplicate text data at a very large scale, with platform-agnostic pipelines that run locally or on a Slurm cluster.

**Practice questions**
- [CSV Parser for Data Ingestion and Classification (Hello Interview)](https://www.hellointerview.com/community/questions/csv-ingestion-pipeline/cmn5o8c6s095o08adq9z04qiq) — Build an ingestion pipeline that parses and models CSV files as Java records, uses an LLM API to enrich and categorize the data, and outputs JSON files; tagged Scale AI, with reports from late April to mid May 2026 at senior, mid-level, and manager levels.
- [Design an end-to-end RAG application with ingestion pipeline (Hello Interview)](https://www.hellointerview.com/community/questions/rag-ingestion-pipeline/cmhf7yl9701os08adtcpxgu37) — Ingest documents, process them through an embedding pipeline, and answer from retrieved context; tagged SAP and Zscaler.
- [Design a RAG Pipeline (Hello Interview)](https://www.hellointerview.com/community/questions/rag-pipeline-design/cms3ph2vm23in07adi4qja9op) — Low-level design covering ingestion, embedding, retrieval, and response generation; tagged Visa, with a senior-level report from late July 2026.
- [Design a billing metrics processing pipeline (Hello Interview)](https://www.hellointerview.com/community/questions/billing-metrics-pipeline/cml7uz9qz0odt08admlpjstnp) — A cloud provider collects billing metrics from all customers, processes and stores them, and forwards them to downstream invoicing and analytics; tagged Nutanix.
- [Design a Zoom Meeting Data Ingestion and Processing Pipeline (Hello Interview)](https://www.hellointerview.com/community/questions/zoom-data-pipeline/cmt8xw68r035508advlz0l0jc) — Retrieve video and meeting data from Zoom, run a black-box model-generation step that produces N output models, and give consuming systems reliable access to the results; tagged Gong.
- [Can anyone share resources associated with data pipeline related questions and answers for a data engineer? (Hello Interview)](https://www.hellointerview.com/community/discussion/data-pipeline-resources) — A user-started discussion thread; user-generated, so only the title was checked.
- [Has Anyone recently appeared for Software Engineer || role of Microsoft, how was the rounds basically i got email from Recruiter saying round 1 on problem solving,round2 on etl design i am surprised (Hello Interview)](https://www.hellointerview.com/community/discussion/microsoft-etl-interview) — Per its title, a candidate was told the Microsoft loop included a problem-solving round and an ETL design round; user-generated, so only the title was checked.
- [One of our clients said that the data quality that Scale AI supplies has degraded in the past month. Diagnose the issue. (Aced)](https://www.aced.io/questions/7340/diagnose-data-quality-issue-scale-ai) — A single reported Scale AI Deployment Strategist question, categorized Analytical; the interview note says the technical round involved live SQL on a shared screen; no community answers were contributed.
- [Design a system that flags schema drift. (Aced)](https://www.aced.io/questions/7303/design-system-flags-schema-drift) — A single reported HackerRank Data Engineer question, categorized Data Pipeline Design and System Design; the interview note mentions Spark, partitions, and managing an end-to-end pipeline; no community answers were contributed.

**Video**
- [Functional Data Engineering - A Set of Best Practices | Lyft](https://www.youtube.com/watch?v=4Spo2QRTz1k) (Maxime Beauchemin, Lyft, 2018, 40 min) — The functional-programming paradigm applied to batch ETL, with reproducible and scalable practices. Flags: the description links slides on datacouncil.ai but does not name the event; 2018 is the upload year.
- [Open-source Change Data Capture With Debezium (Gunnar Morling)](https://www.youtube.com/watch?v=G7TvRzPQH-U) (Gunnar Morling, Red Hat, CMU Vaccination Database Tech Talks, March 2022, 69 min) — Gunnar Morling on open-source change data capture with Debezium. Flags: the description gives the speaker, the date (March 14, 2022), and sponsors rather than an abstract.
- [Change Data Streaming Patterns With Debezium & Apache Flink | Decodable](https://www.youtube.com/watch?v=Vd1z9Z2-8VE) (Gunnar Morling, Decodable, 2023, 43 min) — The outbox pattern without unsafe dual writes, strangler-fig service extraction with change data capture, and change-data-capture-based saga orchestration. Flags: 2023 is the upload year; the speaker works at Decodable, a Flink vendor; the event is not named.
- [Apache Kafka® Transactions: Message Delivery and Exactly-Once Semantics](https://www.youtube.com/watch?v=Ki2D2o9aVl8) (Jun Rao, Confluent, 2022, 14 min) — What exactly-once semantics guarantee, how transactions deliver them, failure handling, and caveats. Flags: vendor course material (Kafka Internals 101, module 7); 2022 is the upload year.
- [Building Resilient Data Pipelines: The Power of Idempotency - Mihir Kavatkar](https://www.youtube.com/watch?v=kT8YWX4NE2o) (Mihir Kavatkar, PyCon US, 2025, 25 min) — Pitfalls of non-idempotent pipelines, a methodology for idempotent Python pipelines, and pytest testing strategies. Flags: 2025 is the upload year.
- [Fundamentals of stream processing with Apache Beam - Tyler Akidau @ Google (Eng)](https://www.youtube.com/watch?v=_lne0yuTHCw) (Tyler Akidau, Google, 2016, 54 min) — Out-of-order stream processing and the four questions of the Dataflow model. Flags: 2016 vintage from Beam's early Apache-incubator days; the event is not named; 2016 is the upload year.
- [Building Reliable Data Pipelines with Apache Iceberg’s Write–Audit–Publish Pattern](https://www.youtube.com/watch?v=kSrZI4LaqfA) (Maxim Lukichev, Apache Iceberg Meetup San Francisco, October 2025, 21 min) — Per its title, building reliable data pipelines with Iceberg's Write-Audit-Publish pattern. Flags: the description lists only the speaker and the meetup date (October 1, 2025), with no abstract.
- [Why You'll Need Data Contracts (w/ Chad Sanderson + Prukalpa)](https://www.youtube.com/watch?v=ZBV6p1defro) (Chad Sanderson and Prukalpa Sankar, The Analytics Engineering Podcast, dbt Labs, 2024, 49 min) — Collaboration between data producers and consumers and building trust in data quality. Flags: podcast format; published by dbt Labs; 2024 is the upload year; the speaker bios in the description predate the upload.
- **[AI]** [Creating a large dataset for pretraining LLMs by Guilherme Penedo](https://www.youtube.com/watch?v=dRT5Vf9_OYw) (Guilherme Penedo, Data Makers Fest, 2025, 24 min) — The steps in building a large pretraining dataset, with lessons from RefinedWeb, Dolma, Yi, and open-source tools such as Datatrove. Flags: 2025 is the upload year.


---

### 5. Telling the story: structure, artifacts, practice

A common arc for the walk-through is the problem, its constraints, the options considered, the
decision and its trade-offs, execution and what broke, the outcome, and what would change today.
The sources below name the pieces differently (STAR, CARL, or an impact, requirements, design, and
zoom-in outline), so each block attributes its claims to the page that makes them. The blocks cover
structuring and rehearsing the telling, artifacts that can serve as story material (design docs,
decision records, diagrams, postmortems, a brag document), how level and company expectations shape
the answer, mock-interview options, questions for the interviewers, and a short group on
data-pipeline design interviews as an adjacent round. Most pages are vendor or practitioner guides
rather than company-published material, and several are partly paid (marked Premium).

**Structure for the walk-through**

A project walk-through needs a skeleton that survives interruptions, because follow-up questions can cut a chronological telling short.
*What good looks like:* Opens with the business problem and a measurable outcome, states the few requirements and constraints that shaped the design, shows one diagram, then zooms into the hardest decision with the alternatives considered, where reality diverged from the plan, and what would change today.

- [How to Prepare Your Project (Aced)](https://www.aced.io/courses/fde-project-deep-dives/prepare-deep-dive-project) (Premium) — Four core sections (impact with a measurable outcome, one to three functional and non-functional requirements, a high-level design diagram, and a zoom-in on the most complex or role-relevant area) in roughly four or five slides, with no extra credit for polish; the zoom-in is expected to draw questions on what made it complex, the alternatives weighed, where production diverged from the plan, and how it would be improved today.
- [Behavioral interviews for senior candidates (Tech Interview Handbook)](https://www.techinterviewhandbook.org/behavioral-interview-senior-candidates/) — Written with Austen McDonald (a former Meta senior engineering manager and hiring committee chair); says traditional STAR breaks down for long stories and recommends a "table of contents" opening (its example is a migration with three named parts), front-loading the impact because interruptions may prevent reaching the conclusion, and keeping modular components that can be expanded or condensed.
- [Story Crafting 101: Constructing Engaging Behavioral Interview Stories (Hello Interview)](https://www.hellointerview.com/blog/story-crafting-101) — Evan King (formerly of Meta) walks through STAR (situation, task, action, result) and notes a tight window of just 35 minutes in which to tell the story.

**Story frameworks (STAR, CARL) and story selection**

Frameworks and a catalog of stories keep answers consistent across rounds, and the selection step decides which project is told for which question and level.
*What good looks like:* Keeps a catalog of stories rated on scope, relevance, uniqueness, and recency, tells each in a context, actions, results, learnings arc, and decides in advance what to cut when a multi-month project must fit the time available.

- [Select: Choosing Responses Strategically (Hello Interview)](https://www.hellointerview.com/learn/behavioral/course/select-choosing-responses-strategically) (Premium) — Story-catalog lesson with four selection criteria (scope, relevance, uniqueness, recency) and expectations across levels L3 to L7.
- [Deliver: Telling a Good Story (Hello Interview)](https://www.hellointerview.com/learn/behavioral/course/deliver-telling-a-good-story) (Premium) — Video lesson on the CARL framework (context, actions, results, learnings), which details to include or cut, handling complex multi-month projects, and preparing for follow-ups.
- [Story Builder (Hello Interview)](https://www.hellointerview.com/learn/behavioral/story-builder) — Free tool that asks targeted questions about past experiences and drafts level-specific, company-tailored stories; a vendor product.

**How interviewers decode and score behavioral answers**

Interviewers score against a predefined rubric of competencies and signals and make two separate calls (hire or no-hire, and level), so a story is read for scope and signal as well as for polish.
*What good looks like:* Frames each story so the competency it evidences is obvious, states the personal contribution and the scope explicitly, and treats delivery as part of the evidence.

- [Why the Behavioral Interview Matters (Hello Interview)](https://www.hellointerview.com/learn/behavioral/course/why-the-behavioral-matters) — Free first lesson of the Hello Interview behavioral course, built by a former Meta hiring committee chair with more than 1,000 behavioral interviews; argues that this is the round that determines the level.
- [How Behavioral Interviews Really Work (Hello Interview)](https://www.hellointerview.com/blog/how-behavioral-interviews-really-work) — Stefan Mai: most down-leveling decisions come from behavioral interview performance, interviewers score against a predefined rubric of competencies and signals, and hire or no-hire and level are decided separately.
- [Learnings from conducting ~1,000 interviews at Amazon (The Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/learnings-from-conducting-1000-interviews) — Free excerpt from Steve Huynh's book "Technical Behavioral Interview: An Insider's Guide" (he was a Principal Engineer at Amazon for 17 years, with nearly 1,000 interviews, about 600 of them as a Bar Raiser): delivery matters as much as the story, the interview works as an audition for working together, and level follows four dimensions (scope, contribution, impact, difficulty).

**What interviewers look for, and common pitfalls (paid lessons)**

Two more lessons from the same Hello Interview course cover the evaluation frameworks and the most frequent mistakes.
*What good looks like:* Can say which signal areas a story evidences and what the company's stated values add, and avoids the common failure patterns, such as missing the underlying assessment or closing on a fairy-tale ending.

- [Decode: How Behavioral Interviews Work (Hello Interview)](https://www.hellointerview.com/learn/behavioral/course/decode-how-behavioral-interviews-work) (Premium) — Three evaluation frameworks: signal areas, company values, and cultural assessment.
- [Common Pitfalls & Advice I Give Every Day (Hello Interview)](https://www.hellointerview.com/learn/behavioral/course/common-pitfalls) (Premium) — The most frequent mistakes (missing the underlying assessment, "fairy tale endings") plus pitfalls by signal area and level.

**Worked examples of a project retrospective**

Annotated and contrasted examples show what a finished retrospective sounds like and how it is built.
*What good looks like:* Covers context, technical detail, people management, stakeholders, results, and personal reflection, then compresses them into a story with measured impact and a clear personal role.

- [Creating Your Project Retrospective (Aced)](https://www.aced.io/courses/project-retro/project-retro-create) (Premium) — Elaborate each project across six dimensions (context, technical detail, people management, stakeholders, results, personal reflections), then translate with STAR; budget at least one hour of discussion per project and quantify impact wherever possible. It advises team-oriented wording over first-person singular wording, which contrasts with the Hello Interview write-ups below that urge a legible personal role.
- [Project Retrospective Example (Aced)](https://www.aced.io/courses/project-retro/project-retro-example) (Premium) — An engineering manager discusses launching a notifications service across web and mobile to increase retention (about 300 queries per second with caching, and a nearly 20% increase in user retention), with annotated commentary.
- [Describe your Proudest Project (Aced)](https://www.aced.io/courses/behavioral/describe-your-proudest-project) (Premium) — Sophie, CEO of Formation and a former software engineer at Meta and Nextdoor, contrasts a bad and a good answer to the proudest-project question.

**Opening answers (self-introduction and favorite project)**

The opening question often sets up the project discussion, and a good self-introduction plants one or two threads for the interviewer to follow.
*What good looks like:* Gives a short introduction tailored to the role and company that ends on a thread worth probing, and has a favorite-project answer ready that can expand into the full deep dive.

- [Preparing for the Big Three Questions (Hello Interview)](https://www.hellointerview.com/learn/behavioral/course/preparing-for-the-big-three-questions) (Premium) — Covers the three questions the lesson singles out: the self-introduction, the favorite-project question, and the conflict question.
- [Software Engineer interviews: Crafting the perfect self introduction (Tech Interview Handbook)](https://www.techinterviewhandbook.org/self-introduction/) — Written with Austen McDonald; advises tailoring the introduction to the role and company, and its practice prompt uses a developer-tools role with a flaky-test-runner and CI-reliability sample answer, plus the hint to choose one thread the interviewer can follow up on.

**Behavioral prep overviews**

General preparation guides cover question types, structure, and practice, with project questions as one category among them.
*What good looks like:* Prepares a small catalog of stories and maps each to several question types instead of memorizing separate answers.

- [Behavioral interviews for Software Engineers: How to prepare (Tech Interview Handbook)](https://www.techinterviewhandbook.org/behavioral-interview/) — Written with Austen McDonald; question types include discussing experiences or projects from the resume, the round has two purposes (a history of the right behaviors, and a read on seniority), and five preparation steps are listed (STAR, common questions, culture and values fit, mock interviews, structured courses).
- [How to Prep for Behavioral Interviews (Levels.fyi)](https://www.levels.fyi/blog/behavioral-interview-prep.html) — March 3, 2022 article on story preparation and STAR; it does not cover choosing a project or running a deep dive.
- [40+ Most Common Behavioral Interview Questions (+ answers) (IGotAnOffer)](https://igotanoffer.com/blogs/tech/behavioral-interview-questions) — April 27, 2026 vendor guide with company sections (including Apple, Capital One, and OpenAI); the vendor claims its own answer method beats STAR.

**Behavioral question banks**

Question lists show how often a project prompt appears and how it is phrased.
*What good looks like:* Has a prepared answer for each recurring project prompt (the current project, the most challenging project, an interesting recent project) and reuses the same story catalog across them.

- [The 30 most common Software Engineer behavioral interview questions (Tech Interview Handbook)](https://www.techinterviewhandbook.org/behavioral-interview-questions/) — Includes questions on the current project, its most challenging aspect, and a difficult project challenge; its practice prompt asks whether one project can answer both a conflict question and a failure question.
- [11 most-asked software engineer behavioral interview questions (+ answers) (IGotAnOffer)](https://igotanoffer.com/blogs/tech/software-engineer-behavioral-interview-questions) — August 4, 2026 vendor guide built from 300-plus Glassdoor reports (Google, Amazon, Facebook, Microsoft, Airbnb, LinkedIn); its list includes the interesting-recent-project question, with advice to pick a project that was led.

**Presenting the project**

Presentation-style rounds are judged on delivery as well as content, and the audience's preferred way of taking in information shapes what works.
*What good looks like:* Practices at least one full mock with an engineering peer, keeps notes as prompts instead of a script, admits what is unknown, and adapts to whether the interviewer wants detail or a summary.

- [Presentation Tips From Interviewers (Aced)](https://www.aced.io/courses/fde-project-deep-dives/deep-dive-presentation-tips) (Premium) — Tips from interviewers and coaches at OpenAI, Ripple, Cognition AI, and LangChain: expect to be stumped (admitting a gap and circling back beats guessing), be excited, do not use a script, and run at least one mock presentation (solo first, then the whole round with an engineering peer; an AI partner is acceptable).
- [Present to executives (StaffEng)](https://staffeng.com/guides/present-to-executives/) — Argues that each executive "preprocesses reality" in one preferred way; a pattern-matching executive asks detailed, seemingly random questions and is bored by a structured academic presentation.

**Design docs and RFCs as story material**

A written design doc or RFC records the context, goals, alternatives, and trade-offs that a deep dive probes, so it can double as a script for the decision narrative.
*What good looks like:* Retells the doc as a story: context and scope, goals and non-goals, the chosen design and its trade-offs, and the alternatives rejected with the reasons.

- [Design Docs at Google (Industrial Empathy)](https://www.industrialempathy.com/posts/design-docs-at-google/) — Structure of a design doc: context and scope, goals and non-goals, the actual design (with a focus on trade-offs), alternatives considered, and cross-cutting concerns; also covers when not to write one and the design-doc lifecycle.
- [Companies Using RFCs or Design Docs and Examples of These (The Pragmatic Engineer)](https://blog.pragmaticengineer.com/rfcs-and-design-docs/) — Free blog version: RFCs and design docs clarify assumptions and circulate plans earlier, and writing an RFC is compared to writing tests; includes examples from companies.
- [Engineering Planning with RFCs, Design Documents and ADRs (The Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/rfcs-and-design-docs) (Premium) — June 21, 2022 issue; topics include Uber's evolution of planning processes, reviewing RFCs, architecture documents, Sourcegraph's use of RFCs, Stedi's RFCs and decision records, and Design Docs at Google; only the free preview was checked.

**Architecture decision records**

A decision record captures one significant decision, its context, and its consequences, which is the unit a deep dive keeps returning to.
*What good looks like:* Can state for each central decision the context, the options, the choice, the consequences accepted (not only the positive ones), and whether a later decision superseded it.

- [Architectural Decision Records (ADRs) (adr.github.io)](https://adr.github.io/) — Definitions of an architectural decision, an architecturally significant requirement, an ADR, and a decision log, with links to practices, templates, and tools.
- [Documenting Architecture Decisions (Cognitect)](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) — Michael Nygard's November 15, 2011 post proposing a short record with a title, context, decision, status (proposed, accepted, deprecated, or superseded), and consequences (all of them, not only the positive ones), kept to one or two pages.
- [Architecture Decision Record (Martin Fowler)](https://martinfowler.com/bliki/ArchitectureDecisionRecord.html) — Entry dated 24 March 2026: a short document of a couple of pages capturing a decision, its context, and its significant ramifications; a record is not edited but linked to a superseding decision, and writing it also clarifies thinking.

**ADR guidance from cloud vendors**

Three cloud vendors publish decision-record guidance with advice on lifecycle, scope, and placement.
*What good looks like:* Records only decisions that affect structure or key quality attributes or are hard to reverse, notes the alternatives that were ruled out, and keeps the record near the code.

- [Architectural decision record process (AWS Prescriptive Guidance)](https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html) — ADRs have states and a lifecycle: an accepted ADR becomes immutable, and a new ADR is written when a decision changes; the appendix has an example.
- [Architecture decision records overview (Google Cloud Architecture Center)](https://docs.cloud.google.com/architecture/architecture-decision-records) — An ADR captures the key options, the main requirements, and the decision, usually as Markdown near the code; last reviewed 2024-08-16.
- [Maintain an architecture decision record (ADR) (Microsoft Azure Well-Architected Framework)](https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record) — Treats the ADR as a core architect deliverable, scoped to choices that affect structure or key quality attributes or are hard to reverse, with ruled-out alternatives recorded and the record started at the onset of a workload.

**ADR templates and examples**

Template collections show the formats used in practice.
*What good looks like:* Uses one lightweight template consistently and keeps each record near the code or system it governs.

- [architecture-decision-record (GitHub)](https://github.com/architecture-decision-record/architecture-decision-record) — Collection of ADR templates and examples (the repository moved from the joelparkerhenderson account); its README advises readers to do their own due diligence before using the resources in critical systems.
- [About MADR (adr.github.io)](https://adr.github.io/madr/) — A streamlined Markdown template for decision records, with a pointer to an accompanying scientific publication.
- [Lightweight Architecture Decision Records (Thoughtworks)](https://www.thoughtworks.com/radar/techniques/lightweight-architecture-decision-records) — May 2018 Technology Radar entry rated Adopt; the page marks it as not on the current edition, so it is a historical endorsement and not a current rating.

**Diagrams for the walk-through**

One or two clean diagrams anchor a verbal walk-through, and the C4 model gives a vocabulary for choosing the level of detail.
*What good looks like:* Starts from a system context or container diagram and zooms into only the component that matters, so the interviewer can follow the level of abstraction under discussion.

- [The C4 model for visualising software architecture (c4model.com)](https://c4model.com/) — Hierarchical abstractions (software systems, containers, components, code) and the diagram types that go with them (system context, containers, components, code), plus supporting diagrams (system landscape, dynamic, deployment).
- [Diagrams (c4model.com)](https://c4model.com/diagrams) — States that the system context and container diagrams are sufficient for most teams, and describes the supporting diagrams.

**Decisions, trade-offs, and disagreement**

A shareholder letter, a Lethain post, and a StaffEng guide supply vocabulary for the why-this-option part of a story: how reversible a decision is, how a strategy is tested, and how disagreement is handled.
*What good looks like:* Separates reversible from irreversible decisions, states how fast each was made and by whom, and describes a disagreement as an exchange that left room for others to contribute.

- [2015 Letter to Shareholders (Jeff Bezos, SEC.gov)](https://www.sec.gov/Archives/edgar/data/1018724/000119312516530910/d168744dex991.htm) — Describes Type 1 decisions as irreversible and consequential "one-way doors" to be made methodically and slowly, and Type 2 decisions as reversible "two-way doors" to be made quickly by high-judgment individuals or small groups.
- [Strategy testing: avoid the waterfall strategy trap with iterative refinement. (Lethain)](https://lethain.com/testing-strategy-iterative-refinement/) — September 25, 2024 post arguing that premature pressure on a strategy's rollout prevents evaluating it, and that most strategies are developed waterfall-style, with the proposal to test and refine them iteratively.
- [Learn to never be wrong (StaffEng)](https://staffeng.com/guides/learn-to-never-be-wrong/) — Being right while leaving space for others: listen, clarify, and read the room; useful framing for how a disagreement over a design was handled.

**Failure and incident stories**

Failure and incident questions are common follow-ups, and public postmortems show the expected shape: timeline, impact, root causes, and action items, written without blame.
*What good looks like:* Tells a failure with the diagnosis, personal ownership, the change in practice afterward, and completed follow-up actions, in blameless terms that name causes and not individuals.

- [Postmortem Culture: Learning from Failure (Google SRE Book)](https://sre.google/sre-book/postmortem-culture/) — Chapter on Google's postmortem philosophy; blameless postmortems are a tenet of SRE culture, with advice on cultivating that culture.
- [Example Postmortem (Google SRE Book)](https://sre.google/sre-book/example-postmortem/) — The Shakespeare Sonnet++ postmortem (incident #465, October 21, 2015): about 66 minutes of downtime and roughly 1.21 billion queries lost, caused by a cascading failure from very high load plus a resource leak, written up as a worked example with summary, impact, and root-cause sections.
- [Incident Review and Postmortem Best Practices (The Pragmatic Engineer)](https://blog.pragmaticengineer.com/postmortem-best-practices/) — Free blog version covering what happens after mitigation: root-cause analysis that digs past the first obvious cause, and blameless reviews that avoid blaming a single person; the postmortem templates are subscriber-only.

**Quantifying impact and keeping a record**

A running record of projects and their measurable impact makes the numbers in a story easy to recall and defend.
*What good looks like:* Keeps a dated list of what shipped, which metric moved, and who else was involved, so latency, cost, error-rate, or hours-saved figures and the personal contribution can be stated precisely.

- [Get your work recognized: write a brag document (Julia Evans)](https://jvns.ca/blog/brag-documents/) — June 28, 2019 post on keeping a brag document, including how to capture fuzzy work, with reflection questions such as which projects had the intended effect and what could have gone better.
- [Promotion packets (StaffEng)](https://staffeng.com/guides/promo-packets/) — Advises starting the Staff promotion packet early as a guide, in the way a brag document is used.

**Visibility and promotion preparation**

How visibility and a promotion case are built over time is the same raw material that Senior and Staff stories are drawn from.
*What good looks like:* Can name which projects served company priorities and which results were visible beyond the team.

- [Being visible (StaffEng)](https://staffeng.com/guides/being-visible/) — Frames reputation as a requirement for reaching Staff; the single best way to create internal visibility is to work on what matters to the company and its leadership.
- [Preparing for Promotions Ahead of Time (The Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/preparing-for-promotions) (Premium) — September 28, 2021 issue on promotions at Big Tech, covering the philosophy versus the reality of how they work; only the free preview was checked.

**Staff-level scope**

What Staff-plus engineers are expected to do shapes which projects count as Staff-level scope.
*What good looks like:* Picks a project whose scope matches the target archetype (tech lead, architect, solver, or right hand) and does not assume that one large named project is a prerequisite for the level.

- [Staff projects (StaffEng)](https://staffeng.com/guides/staff-projects/) — Takes on the idea that a Staff project is required for promotion: most engineers do not complete one on the way to a Staff role, although a large minority do, particularly those promoted at a company they grew up in.
- [Staff archetypes (StaffEng)](https://staffeng.com/guides/staff-archetypes/) — Four common shapes of Staff-plus roles: the Tech Lead, the Architect, the Solver, and the Right Hand.
- [What do Staff engineers actually do? (StaffEng)](https://staffeng.com/guides/what-do-staff-engineers-actually-do/) — Opens with Diana Pojar's description of the role: projects with strategic value for the company, driving technical design, and up-leveling the team.

**Engineering quality and strategy**

Quality and strategy are recurring themes in Staff-plus discussions of a project: how the technical bar was raised and how decisions fit a written direction.
*What good looks like:* Explains the project in terms of the quality gap it closed (hot spots, practices, leverage points, measurement) and ties the design decisions to a written direction and not to one-off preference.

- [Manage technical quality (StaffEng)](https://staffeng.com/guides/manage-technical-quality/) — Argues that low technical quality is the normal state and offers a toolkit (fix hot spots, adopt best practices, prioritize leverage points, align technical vectors, measure quality, spin up a quality team, run a quality program), advising the cheapest, most straightforward tool likely to work.
- [Writing engineering strategy (StaffEng)](https://staffeng.com/guides/engineering-strategy/) — Method for writing strategy by writing five design documents and pulling the similarities out.
- [Write five, then synthesize: good engineering strategy is boring. (Lethain)](https://lethain.com/good-engineering-strategy-is-boring/) — The original post behind the StaffEng guide above, with the same text.

**Levels and calibration**

Level names differ by company, so calibration against a common framework avoids over- or under-claiming scope.
*What good looks like:* Knows which level the target role maps to at each company and what scope is expected there, and picks a project whose scope fits it.

- [Engineering levels (Tech Interview Handbook)](https://www.techinterviewhandbook.org/engineering-levels/) — A generic ladder from junior to distinguished with typical responsibilities at each step; company ladders vary.
- [Software Engineer Levels: The Levels.fyi Standard SWE Level Framework (Levels.fyi)](https://www.levels.fyi/blog/swe-level-framework.html) — Six-level framework for comparing levels across companies; first published Feb 1, 2021 and updated Nov 12, 2026.
- [Big Tech Software Engineer Levels Compared: Google, Meta, Amazon and Microsoft (2026) (Levels.fyi)](https://www.levels.fyi/blog/big-tech-engineering-levels-compared.html) — Nov 12, 2026 comparison that places Google L5, Meta E5, Amazon SDE III (L6), and Microsoft Senior SDE (63 and 64) all at the senior engineer level.

**Career ladders and role descriptions**

Public ladders and role descriptions show what each level is expected to own.
*What good looks like:* Reads a few company ladders and matches the project's scope (team, multi-team, organization) against the expectations at the target level.

- [Staff-plus career ladders (StaffEng)](https://staffeng.com/guides/staff-career-ladders/) — Recommends reading a half-dozen public ladders before designing one (it names Rent the Runway, Kickstarter, and Patreon) and notes that ladders describe populations better than individuals.
- [Engineering Career Paths at Big Tech and High-Growth Startups (The Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/engineering-career-paths) (Premium) — October 26, 2021 issue on levels at Big Tech (such as L3 or E6), the most common career paths, and what comes after Staff; only the free preview was checked.
- [What is a Staff+ Engineer? (The Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/what-is-a-staff-engineer) (Premium) — January 31, 2023 issue written by former principal engineer Nicky Wrightson on what the Staff+ role involves; only the free preview was checked.

**Senior and Staff expectations in depth (paid)**

Two further paid issues cover what a senior engineer is expected to do in Big Tech and how Staff and Principal engineers lose effectiveness.
*What good looks like:* Checks the story against the target level's expectations and against the common ways experienced engineers stall after joining at a high level.

- [What is a Senior Software Engineer in Big Tech? (The Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/what-is-a-senior-software-engineer) (Premium) — July 4, 2023 issue starting from the observation that a senior engineer gets things done without much guidance, with company-type nuance; only the free preview was checked.
- [Ways Staff and Principal Engineers get Stuck (and how to get Unstuck) (The Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/ways-staff-engineers-get-stuck) (Premium) — April 26, 2022 issue that opens with a Staff hire who feels out of place and stuck, then covers ways Staff and Principal engineers get stuck and how to get unstuck; only the free preview was checked.

**Avoiding down-leveling**

Down-leveling is a main risk for Senior and Staff candidates, and three Aced lessons cover how it happens and how senior-level signals are sent in a behavioral round.
*What good looks like:* Clarifies the target level early, demonstrates breadth across teams, and acknowledges the limits of what is known instead of bluffing.

- [Avoiding Downleveling (Aced)](https://www.aced.io/courses/fde-behavioral/avoiding-downleveling) (Premium) — Names the causes as insufficient impact scope, poor communication, weak BATNA (best alternative to a negotiated agreement) signals, and structural factors (Meta and Google are described as notorious for it); signals come mainly from the system-design and behavioral rounds.
- [Be Seen as a Senior Engineer (Part 1: Mock Interview) (Aced)](https://www.aced.io/courses/fde-behavioral/behavioral-senior-engineer) (Premium) — Mock interview between Prasanna (a Netflix Senior Software Engineer) and Jon (a Senior Software Engineer), presented as an example of sending the right microsignals to avoid a down-level.
- [Do You Meet the Senior+ Bar? (Part 1) (Aced)](https://www.aced.io/courses/fde-behavioral/senior-plus-faang) (Premium) — Mock behavioral round in which Michelle Brenner (a Netflix senior engineer) interviews Kashish Singhal (a Meta senior engineer), framed around the senior-plus bar.

**Staff-level design discussions (adjacent round)**

Staff-level system design interviews are run by senior engineers who listen for different signals than at lower levels; the post below is about that round and not the project round.
*What good looks like:* Matches the depth of communication to the interviewer's level, finds the crux, cuts complexity, shows depth where it matters, and draws on instincts from experience.

- [5 Keys to Staff-Level System Design Interviews (Hello Interview)](https://www.hellointerview.com/blog/staff-level-system-design) — Stefan Mai (a senior manager with more than 2,000 interviews conducted, who has coached 100-plus candidates) lists five keys: match communication to the interviewer's level, identify the crux, ruthlessly cut complexity, demonstrate depth, and show off instincts.

**Amazon Leadership Principles and the Amazon loop**

Amazon-focused prep guides organize behavioral questions around the company's 16 Leadership Principles, so project stories are usually mapped onto them.
*What good looks like:* Maps each project story to two or three principles (for example Ownership, Dive Deep, and Deliver Results), with data behind each claim and a clearly personal contribution.

- [Amazon Leadership Principles: Values and company culture (About Amazon)](https://www.aboutamazon.com/about-us/leadership-principles) — Amazon's own statement of its 16 principles.
- [Amazon Leadership Principles Interview (questions + tips) (interviewing.io)](https://interviewing.io/guides/amazon-leadership-principles) — A Senior Engineer's Guide to the Amazon Leadership Principles interview covering what to expect, avoid, and do, how to practice, and question examples; built from the vendor's community of 100-plus current and former Amazon engineers and close to 500 Leadership Principles mock interviews (a vendor claim).
- [Amazon Behavioral Interview Questions (+ answers, method) (IGotAnOffer)](https://igotanoffer.com/blogs/tech/amazon-behavioral-interview) — September 28, 2026 vendor guide with example questions per principle, including project-shaped ones (a project requiring a deep dive into analysis, the most complex problem worked on, the most challenging project).

**Big Tech behavioral expectations**

Scale and culture at large employers shape behavioral expectations.
*What good looks like:* Adapts the same project story to each company's vocabulary (Amazon's Leadership Principles, Google's Googleyness) without changing the facts.

- [Adapting to Big Tech Behaviorals (Hello Interview)](https://www.hellointerview.com/learn/behavioral/course/adapting-to-big-tech-behaviorals) (Premium) — How scale and culture at FAANG-level companies shape behavioral expectations.
- [Google Behavioral Interview (questions, method, prep) (IGotAnOffer)](https://igotanoffer.com/blogs/tech/google-behavioral-interview) — August 19, 2026 vendor guide: focus on stories that demonstrate Googleyness, prepare well but do not rely too much on a script, and expect Google software engineer questions that include a recent or interesting project.

**Rehearsing the story**

Rehearsal turns a prepared story into one that survives interruptions, and the lessons below cover self-recording, peer feedback, and a progression from solo practice to coaching.
*What good looks like:* Records the walk-through and listens back, runs at least one full round with a peer who interrupts, and keeps notes as prompts and not a script.

- [Practice: Rehearse Your Story (Aced)](https://www.aced.io/courses/project-retro/practice-project-retro) (Premium) — Four steps: a five-minute mirror reflection, self-recording, peer feedback through Aced's database, and live daily matching sessions; jotted notes serve as prompts and not scripts.
- [Practicing for Behavioral Interviews (Hello Interview)](https://www.hellointerview.com/learn/behavioral/course/practicing) (Premium) — A progressive plan from solo recording to AI tools to peer mocks to coaching.

**Finding mock-interview partners**

Peer practice with another engineer is the most direct way to rehearse the interruptions of a deep dive.
*What good looks like:* Picks a partner who can ask follow-ups about trade-offs and gives feedback on one observable behavior at a time.

- [Behavioral Mock Interviews - Practice Free with Peers (Pramp)](https://www.pramp.com/dev/uc-behavioral) — Peer mock-interview landing page; its sign-up call to action now reads "Sign up to Aced Practice".
- [Best mock coding interview platforms for Software Engineers (Tech Interview Handbook)](https://www.techinterviewhandbook.org/mock-interviews/) — Coding-centered and built around interviewing.io, with a suggestion to partner with a friend, but it closes with a routine that carries over to any round: give the partner one behavior to watch, ask for a specific example, replay that moment, and get a second assessment.

**Questions to ask the interviewers**

The closing questions are a signal too, and a reverse interview before accepting an offer tests the team itself.
*What good looks like:* Asks specific questions about the team's engineering challenges and how recent incidents were handled.

- [Software Engineer interviews: Best end of interview questions to ask (Tech Interview Handbook)](https://www.techinterviewhandbook.org/final-questions/) — End-of-interview questions grouped by purpose, with the ones likely to prompt a pause set in bold; includes questions on engineering challenges and on how the worst recent technical blunder was handled.
- [Reverse Interviewing Your Future Manager and Team (The Pragmatic Engineer)](https://blog.pragmaticengineer.com/reverse-interviewing/) — Recommends reverse-interviewing the future team after negotiating the offer and before accepting it.
- [Finding the right company (StaffEng)](https://staffeng.com/guides/finding-the-right-company/) — On picking a company where Staff-plus growth is realistic: negotiate the title while switching roles, or "bake in place" with an empowered sponsor.

**Data-pipeline design interviews as an adjacent round: format and rubric**

ETL and data-pipeline design questions are scenario interviews of 45 to 60 minutes per the Aced course, a different round from the project deep dive that overlaps with it when the project is itself a pipeline.
*What good looks like:* Clarifies requirements first, chooses ETL or ELT for a stated reason, and addresses scale, failure handling, and monitoring, using the rubric's five themes as a checklist.

- [Introduction to ETL Design Questions (Aced)](https://www.aced.io/courses/data-pipeline-design-interviews/etl-pipeline-intro) — Free lesson: 45-to-60-minute scenario interviews and six preparation strategies (key concepts, real-world scenarios, popular tools such as Spark and Airflow, cloud platforms, data modeling, performance optimization); no companies are named.
- [Rubric for ETL Questions (Aced)](https://www.aced.io/courses/data-pipeline-design-interviews/etl-pipeline-rubric) (Premium) — Five themes (problem understanding and requirements gathering, technical design and architectural approach, performance and scalability, communication and articulation, adaptability and iteration), each rated Very Weak, Weak, Strong, or Very Strong.
- [ETL vs. ELT (Aced)](https://www.aced.io/courses/data-pipeline-design-interviews/etl-vs-elt) (Premium) — ETL transforms before loading and ELT loads raw data and transforms in the destination; ELT is more popular with cloud warehouses such as BigQuery and Redshift.

**Data-pipeline design interviews: scaling, fault tolerance, and performance**

Three lessons on the topics that follow-up questions on a pipeline design commonly reach: scaling, failure handling, and performance.
*What good looks like:* Names the specific technique used for each concern (partitioning, retries with backoff, checkpoints, skew handling) and the trade-off it carried.

- [Scaling an ETL Pipeline (Aced)](https://www.aced.io/courses/data-pipeline-design-interviews/scaling-etl-pipeline) (Premium) — Parallelism, partitioning, resource allocation, asynchronous processing, and distributed frameworks (Spark, including Adaptive Query Execution).
- [Making your ETL Pipeline Fault-Tolerant (Aced)](https://www.aced.io/courses/data-pipeline-design-interviews/etl-pipeline-fault-tolerant) (Premium) — Seven techniques: error detection and handling (retries with exponential backoff), checkpoints and backups, parallelism, redundancy and failover, testing and validation, monitoring and alerts, and documentation and postmortems.
- [Performance Optimization Strategies (Aced)](https://www.aced.io/courses/data-pipeline-design-interviews/performance-optimization-etl-pipelines) (Premium) — Eight strategies: partitioning and clustering, columnar storage, data skew handling (salting, broadcast joins), caching and materialized views, query optimization, lazy evaluation, compression, and indexing.

**Data-pipeline design interviews: worked walk-throughs**

Recorded walk-throughs of pipeline design answers for named scenarios.
*What good looks like:* Moves from requirements through ingestion, transformation, storage, and serving, with explicit batch-versus-streaming trade-offs.

- [Design a Data Pipeline for Reality Labs (Aced)](https://www.aced.io/courses/data-pipeline-design-interviews/design-a-data-pipeline-for-reality-labs) (Premium) — Interviewer Preetham Eranki (a Senior+ Data Engineer at Meta) and interviewee Shashwat Kapoor (a former Data Engineer at Tools for Humanity); covers extraction, transformation, loading, and performance, scalability, and fault tolerance.
- [Design Netflix's Clickstream Data Pipeline (Aced)](https://www.aced.io/courses/data-pipeline-design-interviews/netflix-clickstream-data-pipeline) (Premium) — Video walk-through of near-real-time ingestion of clickstream and playback data for churn and path analysis, using Kafka, Spark, and NoSQL storage, with streaming-versus-batch trade-offs.
- **[AI]** [Design an ETL Pipeline for a ML Platform for AWS (Aced)](https://www.aced.io/courses/data-pipeline-design-interviews/aws-ml-data-pipeline) (Premium) — Video walk-through of ETL for an internal AWS machine-learning platform that processes real-time customer interactions for personalized recommendations, from ingestion and feature processing to training-data preparation and model serving.

**Practice questions**
- [Past Project Technical Overview (Hello Interview)](https://www.hellointerview.com/community/questions/technical-project-overview/cmmmozzdx00ht07ade785rs7k) — A walk-through of a significant technical project covering challenges, approach, and lessons; tagged Apple, ServiceTitan, Anthropic, Microsoft, and 12 more, with reports including Staff at Anthropic (mid November 2026), Principal at Microsoft (late October 2026), and Senior at Confluent (late October 2026).
- [Tell me about your most challenging project (Hello Interview)](https://www.hellointerview.com/community/questions/challenging-project/cmnbz8oyk01uo0dadn40oq74u) — Tagged Meta, Revolut, Bloomberg, NVIDIA, and 11 more; the write-up says interviewers look for scope appropriate to the level, how uncertainty and setbacks were navigated, and a legible personal role.
- [Walk through one or two projects you are proud of: design decisions and tradeoffs (Hello Interview)](https://www.hellointerview.com/community/questions/project-design-tradeoffs/cmmwa9f830t0807adx9hv3mfh) — Tagged Datadog, Asana, and Stripe, with reports at manager level (Stripe, late September 2026; Datadog, mid March 2026) and mid-level (Asana, mid August 2026).
- [Tell me about one project you are proud of and how you would do it differently if you could redo it (Hello Interview)](https://www.hellointerview.com/community/questions/project-retrospective/cmhi4bw8t00in08ad69k6nx5p) — Tagged Oracle and Okta; the write-up says a project with some "scar tissue" is often better than a flawless one and warns against hiding behind team-level wording.
- [Tell me about a project where you failed (Hello Interview)](https://www.hellointerview.com/community/questions/project-failure-retrospective/cm730xpyt00023b6r54v44ctj) — Tagged Anduril, Datology, Confluent, Grab, and 5 more; the write-up says that at higher levels interviewers also look for whether the response matched the scope of the failure, and links the Hello Interview common-questions video below, which breaks the question down starting at 47:59.
- [Tell me about a time you had to divide a complex project into manageable parts (Hello Interview)](https://www.hellointerview.com/community/questions/complex-project-decomposition/cms3ph51o23i607adwnkrl28g) — Tagged Visa; the write-up says interviewers care about the reasoning behind boundaries, dependencies, and sequence.
- [A few questions regarding technical project retrospective (Hello Interview)](https://www.hellointerview.com/community/discussion/technical-project-retrospective) — Per its title, a candidate's questions about the technical project retrospective round; user-generated, so only the title was checked.
- [Technical project retrospective tips (Hello Interview)](https://www.hellointerview.com/community/discussion/technical-retrospective-tips) — A user-started discussion thread; user-generated, so only the title was checked.
- [Any recent experience going through Tech Retrospective interview for EM at Microsoft/Meta? (Hello Interview)](https://www.hellointerview.com/community/discussion/tech-retrospective-interview) — Per its title, a request for recent accounts of the Tech Retrospective round for engineering-manager roles at Microsoft and Meta; user-generated, so only the title was checked.
- [Tips on Project Retrospective for EM / Calibration for M1/M2 (Hello Interview)](https://www.hellointerview.com/community/discussion/project-retrospective-engineering-manager) — Per its title, tips on the project retrospective for engineering-manager roles and on calibration at the M1 and M2 levels; user-generated, so only the title was checked.
- [How to prepare for manager project retrospective (Hello Interview)](https://www.hellointerview.com/community/discussion/manager-project-retrospective) — A user-started discussion thread; user-generated, so only the title was checked.
- [(Senior folks) Can someone share their actual project? (Hello Interview)](https://www.hellointerview.com/community/discussion/senior-project-discussion) — Per its title, a request for senior engineers to share their actual project; user-generated, so only the title was checked.
- [do interviewers ask the deep dive questions or do they expect you to know it (Hello Interview)](https://www.hellointerview.com/community/discussion/interview-deep-dive-questions) — Per its title, a question about whether interviewers ask the deep-dive questions or expect the candidate to know the material already; user-generated, so only the title was checked.
- [Stripe behaviour interview structure (Hello Interview)](https://www.hellointerview.com/community/discussion/stripe-interview-project) — Per its title, about the structure of Stripe's behavioral interview; user-generated, so only the title was checked.

**Video**
- **[AI]** [Crack the Project Retro / Technical Deep Dive Interview at OpenAI & Anthropic](https://www.youtube.com/watch?v=Y_D114Tr5nI) (ShowOffer, 2026, 38 min) — Chaptered coverage of what the technical deep dive is, how to pick the project, how to structure and deliver it, and a two-week preparation plan. Flags: commercial coaching channel promoting paid live courses and mock sessions; 2026 is the upload year.
- [Meta Technical Project Retrospective Interview for EMs - a deep-dive](https://www.youtube.com/watch?v=KhEvEWzMvcE) (Prepfully, 2024, 6 min) — Short chaptered overview of Meta's technical project retrospective for engineering managers: context, what to expect, identifying relevant datasets, and interview tips. Flags: coaching-marketplace content; engineering-manager focused; 2024 is the upload year.
- [Behavioral Interview Discussion with Ex-Meta Hiring Committee Member](https://www.youtube.com/watch?v=bBvPQZmPXwQ) (Stefan Mai and Austen McDonald, Hello Interview, 2025, 40 min) — Austen McDonald (a former senior engineering manager and hiring committee member at Meta) on how behavioral interviews are assessed, how to present experience, common candidate mistakes and red flags, and team match. Flags: vendor content promoting the Hello Interview course and Story Builder; 2025 is the upload year.
- [Behavioral Interview: Common Questions Broken Down by Ex-Meta & Amazon Senior Managers](https://www.youtube.com/watch?v=CAda15Tawlg) (Austen McDonald and Stefan Mai, Hello Interview, 2025, 67 min) — Question-by-question breakdowns, including the most-proud-of project question (27:57) and the project-failure question (47:59), plus conflict and risk questions. Flags: vendor content promoting the Hello Interview course; 2025 is the upload year.
- [Senior FAANG Engineer Behavioral Mock Interview | With Analysis](https://www.youtube.com/watch?v=c3TE7h9gA4g) (Jonathan, a senior FAANG engineer, Aced, 2025, 78 min) — A backend project walked through (high-volume submissions, resilience with a circuit breaker, S3 versus a database, release management), then a debrief on leveling and communication. Flags: vendor content promoting Aced's behavioral course; 2025 is the upload year.
- **[AI]** [Behavioral Mock Interview with Staff ML Engineer](https://www.youtube.com/watch?v=sa41eWwM7iI) (Andrey Tech and Jani Kaimuldenov, Staff ML Engineer at BP, 2025, 45 min) — Mock behavioral round whose questions include the most technically challenging project led, defining a roadmap, a significant conflict, and a project that did not go as planned, followed by feedback. Flags: the description promotes paid mentorship and a course; 2025 is the upload year.

---

## Currency flags (as of 2026-12-17)

- **Orchestration and processing.** Airflow is 3.4.1 (released 2026-12-14), and its docs now spell "Dags" and "Dag Runs". Dagster is 1.13.34, Prefect is 3.9.8, Beam is v2.78.0, and the Spark "latest" docs are 4.3.0. The Flink "stable" docs show v2.3.1, and the Debezium docs list 3.8 as the latest stable version.
- **Transformation, quality, and lineage.** dbt's latest release is v2.0.15 (the `dbt-core` repository now redirects to `dbt-labs/dbt`). Soda Core is v4.35.0, Great Expectations is 1.25.0 (the repository is now `fivetran/great_expectations`), Deequ is 2.1.0, pandera is v0.37.0, OpenLineage is 1.56.0, datacontract-cli is v1.2.12, and the Open Data Contract Standard is v3.2.0.
- **Table formats and data versioning.** Iceberg is 1.12.0, Delta is 4.5.0, and lakeFS is v1.89.0.
- **Databases.** The PostgreSQL "current" docs are v19, and the site banner reads "November 19, 2026: PostgreSQL 19 Released!". The MySQL manual is 9.7, Vitess is v24.0.6, and the Django docs are 6.1.
- **Migration tools.** Latest releases at check time are Flyway 13.15.0, Liquibase v5.0.5, Alembic 1.20.1, Atlas v1.4.0, golang-migrate v4.20.1, goose v3.30.2, dbmate v2.39.0, Skeema v1.14.2, sqitch v1.6.1, and DBLab v4.2.2.
- **Online schema change and migration safety.** gh-ost is v1.1.11, Spirit is v0.21.0, pg-osc is v0.9.10 (released 2024-10-13), Reshape is v0.11.2, pgroll is v0.16.3, squawk is v2.75.0, eugene is 0.8.5, django-migration-linter is v7.0.0 (the 3YOURMIND repository redirects to David-Wobrock), maintenance_tasks is v2.17.0, and Ghostferry is v1.3.1. Scientist is v1.6.5 (released 2024-12-16) and freno is v1.3.1 (released 2023-01-26), both cited through blog posts. percona-toolkit, pg_repack, strong_migrations, and online_migrations were each last pushed between 2026-12-08 and 2026-12-16, while safe-ecto-migrations was last pushed 2025-09-16. None of these repositories is archived.
- **Vendor and licensing changes.** Liquibase Community is licensed under the Functional Source License (FSL), Liquibase Secure is the commercially licensed edition, and the Liquibase docs root now leads with "Liquibase Secure 6.0 documentation". The Reshape README now promotes Specific, "a complete cloud platform designed for coding agents", and the cited Xata pgroll post carries a "Xata is joining ClickHouse!" banner.
- **Build tooling.** Bazel is 9.3.3, remote-apis is v2.12.0, Gradle is v9.9.4, Nx is 24.1.1, and Turborepo is v2.11.17.
- **Merge queues and CI hosting.** The bors-ng repository is archived (last pushed 2024-04-04), so the bors.tech page is history. GitHub's December 2025 Actions pricing changelog now opens with an update: the announced billing change for self-hosted runners (a $0.002 per minute charge from March 1, 2026) is postponed, and the hosted-runner price reduction of up to 39% on January 1, 2026 stays in place.
- **CI supply chain.** The CISA alert covers the March 2025 tj-actions/changed-files compromise, and the action's latest release is v47.0.6 (2026-04-18).
- **AI and ML data tooling.** Feast is v0.69.0 (its point-in-time joins page is marked Alpha), Chronon's latest release is v0.0.101 (July 2025), datatrove is v0.11.0, promptfoo is 0.128.0, LlamaIndex is v0.14.26, and Qdrant is v1.20.4. The cited Weaviate aliases page shows a banner saying the GraphQL API is deprecated and will be switched off on Weaviate Cloud on May 1, 2027. The old OpenAI evals guide path now serves a "Migrate from OpenAI Evals" page that the docs navigation lists under "Legacy APIs", and the cited OpenAI cookbook batch recipe is marked as archived.
- **Banners and notes on cited pages.** The Confluent transactions post (November 17, 2017) opens with a note pointing to "Building Systems Using Transactions in Apache Kafka" on Confluent Developer for the latest. The dbt incremental-models page carries a Snowflake column-size banner (a default string and binary column size increase planned for September 2026), and the Soda docs carry a "Watch the Dec 15th launch" banner. The free Pragmatic Engineer blog pages still carry a banner for The Pragmatic Summit of 11 February 2026.
- **Interview-prep pages.** All nine cited Tech Interview Handbook pages show "Updated Dec 17, 2026" (the check date) and an embedded practice prompt with a hint, so the stamp does not date the text, and the interview-formats page still carries a COVID-era note. Pramp's sign-up call to action now reads "Sign up to Aced Practice". The Levels.fyi level framework was first published Feb 1, 2021 and updated Nov 12, 2026. Anthropic's candidate AI guidance was last updated Jul 10, 2025, Fowler's ADR page is dated 24 March 2026, the Google Cloud ADR overview was last reviewed 2024-08-16, and the Thoughtworks ADR blip was last updated May 15, 2018 and is marked as not on the current Radar edition. The PDF metadata dates both Meta guides to March 2022, and Tony Wu's post dates from October 2023.
- **Moved docs.**
  - Dagster docs moved from docs.dagster.io to dagster.io/docs.
  - Prefect docs moved from docs.prefect.io to www.prefect.io/docs.
  - LlamaIndex docs moved from docs.llamaindex.ai to developers.llamaindex.ai.
  - OpenAI platform docs and the OpenAI cookbook moved to developers.openai.com.
  - Anthropic's contextual retrieval post moved from /news/ to /research/.
  - Qdrant's collections page moved from /documentation/concepts/collections/ to /documentation/manage-data/collections/.
  - Pinecone's upsert page moved from /guides/index-data/upsert-data to /guides/data/upsert-data.
  - Delta's update docs moved from docs.delta.io/latest/delta-update.html to docs.delta.io/delta-update/.
  - Databricks' medallion architecture page moved from /glossary/ to /blog/.
  - Google Cloud docs moved from cloud.google.com to docs.cloud.google.com, and the BigQuery write API page is now write-api-grpc.
  - AWS Builders' Library articles moved from aws.amazon.com/builders-library/ to builder.aws.com (two are cited).
  - Stripe's document-database post moved from stripe.com to stripe.dev.
  - Exponent is now Aced: tryexponent.com redirects to aced.io, whose title reads "Aced (formerly Exponent)".
  - Turborepo docs moved from turborepo.com to turborepo.dev, and the Nx affected page moved to nx.dev/docs/features/ci-features/affected.
  - Flyway docs moved from flywaydb.org to documentation.red-gate.com (flywaydb.org/documentation/ redirects to documentation.red-gate.com/fd, and the cited /flyway path also resolves).
  - Version aliases resolve to the current release: the unversioned MySQL manual path to 9.7, Django's /en/stable/ to 6.1, and Vitess's /docs/ to /docs/24.0/.
  - The GitHub blog now answers at blog.github.com (github.blog URLs redirect there), and the blog.github.com form is the one cited.
  - Uber and Stripe blog pages may add a country path such as /in/ when fetched, so the cited URLs omit it.

## Discarded, dead, and unverified links

**Dead or replaced (do not use)**
- `eng.uber.com/research/keeping-master-green-at-scale/`, `www.uber.com/blog/keeping-master-green-at-scale/`, and `www.uber.com/blog/research/keeping-master-green-at-scale/`: 404. The Wayback snapshot, the Morning Paper summary, and the paper DOI are cited instead.
- `mir.cs.illinois.edu/marinov/publications/LuoETAL14FlakyTests.pdf`: 404. The paper DOI is cited instead.
- `research.google/pubs/advantages-and-disadvantages-of-a-monolithic-repository/`: 404. The live slug ends in `-monolithic-codebase`.
- `nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/sql/queries/deduplication/`: 404. The Flink 2.x path is `docs/sql/reference/queries/deduplication/`.
- `lambda-architecture.net`: returns a Zscaler block page (403) to automated checks. Dropped.
- `docs.langchain.com/oss/python/langchain/overview`: the resolver timed out, and it is where the old LangChain indexing page (`python.langchain.com/docs/how_to/indexing/`) now redirects. The LangChain indexing guide is dropped.
- `docs.unstructured.io`: redirects to a generic first-document getting-started page. Dropped.
- `fly.io/phoenix-files/safe-ecto-migrations/`: connection reset. The GitHub repository `fly-apps/safe-ecto-migrations` is cited instead.
- `www.notion.com/blog/herding-elephants`: 404. The live post is `www.notion.com/blog/sharding-postgres-at-notion`, titled "Herding elephants: Lessons learned from sharding Postgres at Notion".
- `www.uber.com/blog/migrating-from-dynamodb-to-docstore/` and `eng.uber.com/dynamodb-to-docstore-migration/`: 404. The cited slug is `www.uber.com/blog/dynamodb-to-docstore-migration/`.
- `github.blog/engineering/infrastructure/move-fast-and-fix-things/`, `github.blog/engineering/infrastructure/move-fast-fix-things/`, and `github.blog/news-insights/the-library/move-fast-and-fix-things/`: 404. The cited post is `blog.github.com/engineering/engineering-principles/move-fast/`, and `githubengineering.com/move-fast/` is only a "Redirecting..." stub.
- `braintreepayments.com/blog/safe-operations-for-high-volume-postgresql/`: redirects to a PayPal developer payments API page. The 2019 PayPal Technology Blog redux is cited instead.
- `martinfowler.com/bliki/TransitionalArchitecture.html`: 404.
- `developers.openai.com/api/docs/guides/evals`: now a "Migrate from OpenAI Evals" page, so it is the wrong target. The cited evaluation best-practices guide replaces it.
- `www.hellointerview.com/learn/behavioral/course` and `www.hellointerview.com/learn/behavioral/overview`: 404. Per-lesson URLs under `/course/` work, and `/learn/behavioral` redirects to the first lesson.
- `lethain.com/staff-engineer-interview/`: 404.
- `turborepo.com/docs/...`: redirects to turborepo.dev. `nx.dev/ci/features/affected`: redirects to `nx.dev/docs/features/ci-features/affected`. The new forms are cited.
- `www.amazon.jobs/content/en/our-workplace/leadership-principles`: redirects to atoz.amazon. The aboutamazon.com page is cited.
- `github.com/joelparkerhenderson/architecture-decision-record`: redirects to `github.com/architecture-decision-record/architecture-decision-record`, which is cited.
- `cloud.google.com/architecture/architecture-decision-records`: redirects to docs.cloud.google.com, which is cited.
- `blog.pramp.com`: redirects to Medium. Not cited.
- `tryexponent.com`: redirects to aced.io. The aced.io lesson URLs are cited.

**Blocked or unreachable (not machine-verified)**
- Three DOIs (`doi.org/10.1145/2635868.2635920` for Luo et al. FSE 2014, `doi.org/10.1145/3476105` for the TOSEM 2021 survey, and `doi.org/10.1145/3302424.3303970` for the Uber SubmitQueue paper): they resolve to ACM Digital Library pages, which return 403 to automated fetchers (the `dl.acm.org/doi/10.1145/3476105` page answers with a "Just a moment..." interstitial). Tagged _(verify)_ as long-standing canonical identifiers.
- `cacm.acm.org/research/why-google-stores-billions-of-lines-of-code-in-a-single-repository/`: 403, dropped. The Google research page for the same paper is cited.
- `graydon2.dreamwidth.org/1597.html`: 403 to automated fetchers. Tagged _(verify)_, with a Wayback Machine snapshot (title confirmed) linked next to it.
- `avro.apache.org/docs/current/specification/`: returns 200, but the page title is the placeholder "/docs/++version++/specification/" and the body renders client-side, so the content was not confirmed. Tagged _(verify)_.
- `dev.mysql.com`: curl got 403 ("Technical Difficulties") on the first pass and 200 on a later recheck. The three MySQL manual pages cited (online DDL, online DDL operations, metadata locking) also loaded and matched through WebFetch, which resolved them to the 9.7 manual. Kept untagged.
- `www.levels.fyi`: the three cited blog pages return 405 "Human Verification" to curl and were confirmed through WebFetch. Kept untagged.
- Aced course pages: a single-page-app shell that returns 200 for any path, so they were confirmed through the Aced sitemap and WebFetch and not through the HTTP title.
- The two Meta PDFs have no HTML title. The link text matches the title in the PDF metadata and the first page.
- Medium-hosted posts return a bare "Medium" as the raw page title, so the link text was checked against each post's og:title and first heading.
- The Bezos shareholder letter on sec.gov has the raw page title "EX-99.1", so the link text comes from the letter itself.

**Gaps and caveats**
- Title-only checks: the Hello Interview community question and discussion pages (user-submitted, with company and level tags that are user-reported), the FineWeb Hugging Face Space, the body of the Dagster partitions-and-backfills page, and the Uber posts on the MySQL fleet, DynamoDB to Docstore, data quality, ad events, and Michelangelo.
- RAG-ingestion coverage rests on LlamaIndex, Pinecone, Qdrant, and Weaviate documentation plus Anthropic's contextual retrieval post, because the LangChain indexing and Unstructured docs were dropped.
- Hello Interview course lessons are Premium except `why-the-behavioral-matters` (the Story Builder tool is free), and only what the free view shows was checked. The Aced lessons `retro-intro`, `what-are-project-deep-dives`, and `etl-pipeline-intro` are free, and the other Aced lessons cited are Premium.
- Aced `project-retro` lessons are written with engineering-manager candidates in mind. Aced's advice to use team-oriented wording contrasts with the Hello Interview advice to keep a legible personal role, and both are noted inline. Company names in Aced and Hello Interview material were not independently confirmed.
- The Pragmatic Engineer paid issues show only a free preview. The engineering-career-paths issue has the title "High-Growth Startups" in the page title and "Scaleups" in its H1.
- Commercial or vendor-produced sources: ShowOffer, Prepfully, Andrey Tech, Aced, Hello Interview, IGotAnOffer, interviewing.io, Graphite, EngFlow's channel, the PlanetScale, Xata, Stripe, Confluent, lakeFS, and Pinecone blogs and videos, and dbt Labs and Decodable-affiliated videos. monorepo.tools is produced by Nx, and the Hamel Husain and Shreya Shankar video description promotes a paid Maven cohort.
- Video years are upload years unless the line says otherwise. The oldest talks (GTAC 2014 to 2016, GitHub Universe 2016, FOSDEM 2017, the 2017 DevNation webinar, and Akidau 2016) predate current tool versions, and several video descriptions give only a speaker line or bio and no abstract.
- No author is attributed for databaserefactoring.com. The OpenAI cookbook batch recipe is marked archived on its own page.
- Prep sources: the Tech Interview Handbook interview-formats page is dated and front-end-skewed, and its mock-interviews page is coding-centered. IGotAnOffer guides are vendor content, and its Meta page's sample questions are Glassdoor-derived and engineering-manager-focused. The Lethain posts on staff-plus interviews and engineering strategy repeat the StaffEng guides, and the StaffEng staff-plus-interview-process guide is written for hiring teams. The interviewing.io hiring-process guide has no project-round content, and its story-selection post and Leadership Principles guide cite its own mock-interview data (vendor claims). The Pragmatic Engineer comparing-interviews post is one candidate's account, the Levels.fyi behavioral-prep article does not cover choosing a project, and the Bezos letter and Lethain strategy posts are general essays.
- Company material is thin. The OpenAI guide does not name a project deep-dive round, Anthropic's page is a policy on AI use, and the two Meta PDFs are from 2022, focus on engineering managers, and are hosted on IGotAnOffer's CDN. The StaffEng career-ladders page points to progression.fyi, which was not verified and is not linked. The ADR GitHub README advises readers to do their own due diligence.

---

**See also:** [Behavioral & Leadership](behavioral.md) · [System Design question bank](system-design-questions.md) · [Backend resource map](../backend/resources.md) · [DevOps / SRE](../devops-sre/README.md) · [Distributed Systems](../distributed-systems/README.md) · [Case Studies](../case-studies/README.md) · [Company engineering blogs](../resources/company-engineering-blogs.md) · [YouTube & Teachers](../resources/youtube-and-teachers.md)

_Links verified 2026-12-17, with a full re-check on 2026-12-18. Tool and version snapshots in the currency
flags are as of 2026-12-17. Found a dead link or a better resource? PRs welcome._
