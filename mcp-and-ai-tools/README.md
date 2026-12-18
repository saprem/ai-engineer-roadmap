# MCP & AI Tooling — Build & Deploy AI Tools at Scale

How to **build and ship the "wrappers" around models** — MCP servers, tool/function endpoints, RAG
services, and LLM gateways — and run them **reliably at production scale**. This is day-to-day work for
AI engineers and Forward Deployed Engineers, and it is high-signal in interviews: MCP is **Anthropic's
open protocol**, so being fluent in it (and in deploying AI tools at scale) maps directly to OpenAI/
Anthropic-tier loops.

> **Scope note:** this page uses **public** sources only. The Salesforce section below catalogs
> **publicly documented** Salesforce AI/MCP products (Agentforce, Salesforce-hosted MCP servers, agent
> skills, the Models API + Trust Layer, Heroku, Tableau MCP, MuleSoft, Data 360, Slack, Salesforce AI
> Research models) — nothing internal, and login-walled endpoints are named but not linked.

Jump to: [What MCP is](#what-mcp-is) · [Anatomy of a server](#anatomy-of-an-mcp-server) ·
[Minimal examples](#minimal-examples-illustrative) · [AI wrapper tools](#ai-wrapper-tools) ·
[Deploying at scale](#deploying-at-scale) · [Worked example](#worked-example-a-docs-search-mcp-server-at-scale) ·
[Salesforce AI & MCP](#salesforce-ai--mcp-ecosystem-public) · [Resources](#resources)

---

## What MCP is

The **Model Context Protocol (MCP)** is an open standard (introduced by Anthropic) that lets an AI
application talk to external capabilities through a uniform interface — think "USB-C for tools and
context." Instead of hand-wiring every model to every API, you expose capabilities once as an **MCP
server** and any **MCP client/host** (Claude Desktop, IDEs, your own agent) can use them.

Three things a server can expose:
- **Tools** — callable functions the model can invoke (e.g. `search_docs`, `create_ticket`). This is the
  big one for agents.
- **Resources** — readable data/context the host can load (files, records, query results).
- **Prompts** — reusable, parameterized prompt templates the user/host can trigger.

Two transports you'll meet:
- **stdio** — the server runs as a local subprocess; one client, great for desktop/IDE/local dev.
- **Streamable HTTP** (supersedes the older HTTP+SSE) — the server is a **network service**; this is what
  you deploy remotely and **scale horizontally**.

```mermaid
flowchart LR
    subgraph Host["AI host / client"]
        LLM["LLM / agent loop"]
        C["MCP client"]
    end
    LLM --> C
    C -->|"stdio (local)"| S1["MCP server"]
    C -->|"Streamable HTTP (remote)"| S2["MCP server"]
    S1 --> T1["Tools · Resources · Prompts"]
    S2 --> T2["Tools · Resources · Prompts"]
    T2 --> EXT["APIs · DBs · vector store · other services"]
```

How it fits the agent loop: the model decides *which* tool to call and with *what* arguments; the host
executes the MCP tool call; the result goes back into context; the loop continues. (See the agent-loop
section in [ai-engineering/llm-and-agents.md](../ai-engineering/llm-and-agents.md).)

---

## Anatomy of an MCP server

A server is mostly: **declare tools (name + typed input schema + description) → implement handlers →
pick a transport → run.** The protocol handles discovery (`tools/list`) and invocation (`tools/call`).

Design rules that matter at senior level:
- **Schemas are the contract.** Clear names, typed args, and crisp descriptions are what let the model
  call the tool correctly. Treat the tool description as a prompt.
- **Tools are an attack surface.** Inputs are effectively untrusted (model- or user-influenced).
  Validate, scope, and least-privilege everything (more in [Deploying at scale](#deploying-at-scale)).
- **Keep tools idempotent / safe where possible**, and make destructive actions explicit.
- **Return structured, compact results** — tokens cost money and latency.

---

## Minimal examples (illustrative)

> **Illustrative** (docs-search theme) — copy the **verbatim, current** quickstarts from the SDK READMEs
> (linked in [Resources](#resources)) as source of truth. The official SDKs moved to **v2** in 2026:
> Python is now `from mcp.server import MCPServer` (was `FastMCP`); TypeScript is now the
> `@modelcontextprotocol/server` package with `server.registerTool(...)` (was `@modelcontextprotocol/sdk`
> with `server.tool(...)`). The snippets below are v2 and were checked against the official SDKs on
> **2026-12-17**.

**Python** (official `mcp` SDK, **v2** — `MCPServer`):

```python
# server.py  —  pip install "mcp[cli]"   (v2; on the v1.x line use: pip install "mcp[cli]<2")
from mcp.server import MCPServer

mcp = MCPServer("docs-search")

@mcp.tool()
def search_docs(query: str, k: int = 5) -> list[str]:
    """Return the top-k documentation snippets most relevant to `query`."""
    return retrieve(query, k)        # your retriever / vector DB call

if __name__ == "__main__":
    mcp.run()                        # stdio by default; serve over streamable HTTP to deploy remotely
```

On the **v1.x maintenance line**, pin `pip install "mcp[cli]<2"` and use `from mcp.server.fastmcp import
FastMCP` (`FastMCP("docs-search")`); the [v1 → v2 migration guide](https://py.sdk.modelcontextprotocol.io/migration/)
maps the rest.

**TypeScript** (official SDK, **v2** — `@modelcontextprotocol/server`):

```ts
// server.ts  —  npm i @modelcontextprotocol/server zod   (v2; v1 was @modelcontextprotocol/sdk)
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import { z } from "zod";

function createServer() {
  const server = new McpServer({ name: "docs-search", version: "1.0.0" });
  server.registerTool(
    "search_docs",
    { description: "Top-k documentation snippets for a query",
      inputSchema: z.object({ query: z.string(), k: z.number().default(5) }) },
    async ({ query, k }) => ({
      content: [{ type: "text", text: JSON.stringify(await retrieve(query, k)) }],
    }),
  );
  return server;
}

void serveStdio(createServer);       // negotiates protocol per client; serve over HTTP to deploy remotely
```

`serveStdio` calls `createServer()` **per client**, so the factory must hand back a fresh server each time;
hand-wiring `server.connect(new StdioServerTransport())` still compiles but, per the official tutorial,
only serves 2025-era clients.

For a remote, scalable deployment you swap the stdio transport for **streamable HTTP** and run the server
as a normal web service (behind a load balancer, autoscaled) — see below.

---

## AI wrapper tools

"AI wrapper tool" = the **service layer you put around a model** so the rest of a system (or an agent) can
use it safely and reliably. MCP servers are one shape of this; others:

- **Tool / function endpoints** — a typed function the model can call (search, calculator, "create
  Jira issue"). MCP standardizes how these are exposed.
- **RAG service** — retrieval + prompt assembly + generation behind one API (see the RAG section in
  [ai-engineering/llm-and-agents.md](../ai-engineering/llm-and-agents.md)).
- **Structured-output endpoint** — takes NL in, returns validated JSON (schema-enforced) out.
- **LLM gateway / router** — one internal API in front of many providers/models, adding auth, quotas,
  caching, logging, fallback, and cost routing. (Salesforce's public **Models API** is this shape;
  see below.)
- **Agent service** — wraps an agent loop (plan → tool-calls → observe → repeat) behind an API with
  budgets and guardrails.

Whatever the shape, the **production concerns are the same** — which is the rest of this page.

---

## Deploying at scale

This is where infra/SRE/distributed-systems depth (the rest of this repo) pays off. The patterns below
are the difference between a demo and a service. Cross-references:
[DevOps/SRE](../devops-sre/README.md) · [Troubleshooting](../troubleshooting/README.md) ·
[AI/LLM production](../ai-engineering/llm-and-agents.md) · [Distributed systems](../distributed-systems/README.md).

```mermaid
flowchart TD
    CL["Clients / agents"] --> GW["API gateway · LB<br/>auth · rate limit · routing"]
    GW --> R1["MCP / tool server (stateless)"]
    GW --> R2["MCP / tool server (stateless)"]
    GW --> R3["MCP / tool server (stateless)"]
    R1 --> CACHE["Cache<br/>(semantic · response · embeddings)"]
    R1 --> VDB["Vector store / DB"]
    R1 --> LLMG["LLM gateway<br/>(model routing · fallback)"]
    R2 --> CACHE
    R3 --> CACHE
    R1 -. traces/metrics .-> OBS["Observability<br/>tokens · cost · latency · errors"]
    R2 -. traces/metrics .-> OBS
    R3 -. traces/metrics .-> OBS
```

**1. Transport & horizontal scale.** Use **streamable HTTP**, run **stateless** replicas behind a load
balancer, and autoscale on CPU/RPS/queue depth (HPA on Kubernetes — see [DevOps/SRE](../devops-sre/README.md)).
Any replica must be able to serve any request.

**2. State & sessions.** Externalize anything stateful (session, agent memory, conversation) to
**Redis/DB** so replicas stay interchangeable. Don't pin sessions to a pod.

**3. Concurrency.** These services are **I/O-bound** (LLM + DB + API calls). Use async I/O and
connection pooling; size worker/concurrency limits to the provider's rate limits, not the CPU.

**4. Auth, multi-tenancy & safety.** Remote MCP supports **OAuth**-based authorization — require it.
Scope tokens to least privilege, isolate per tenant, and **treat all tool inputs as untrusted**
(validate + sanitize). Defend against **prompt injection** for any tool that ingests user/web content,
and gate destructive actions. This is the #1 thing senior reviewers probe.

**5. Caching.** Layer it: provider **prompt caching**, **semantic/response cache** for repeated queries,
and an **embeddings cache**. Biggest single lever on cost and latency.

**6. Rate limiting, quotas & backpressure.** Per-tenant/per-key limits and **token budgets**; shed load
and return clear errors instead of melting. (See *Addressing Cascading Failures* and load-shedding in
[Troubleshooting](../troubleshooting/README.md).)

**7. Reliability patterns.** **Timeouts, retries with jitter, circuit breakers**, graceful degradation
(fall back to a smaller/cheaper model or cached answer), and **idempotency keys** for tool calls that
mutate state. (Nygard's *Release It!* stability patterns apply directly.)

**8. Cost & latency control.** **Model routing** (cheap model for easy calls, big model when needed),
streaming responses, sane `max_tokens`, batching where possible. **Measure cost + latency per call and
per tenant** — you can't control what you don't meter.

**9. Observability & tracing.** Structured logs + **distributed tracing (OpenTelemetry)** that spans each
tool call and each LLM call, with **token/cost/latency/error** metrics and p50/p95/p99. (Tail-latency and
the USE/RED methods are in [Troubleshooting](../troubleshooting/README.md).)

**10. Evaluation & guardrails.** Offline **eval suites** gated in CI (catch regressions before deploy) +
online guardrails (input/output validation, safety filters). Evals are to AI services what tests are to
code — see the evaluation section in [ai-engineering/llm-and-agents.md](../ai-engineering/llm-and-agents.md).

**11. Versioning & compatibility.** Version tool names/schemas; make changes backward-compatible and
deprecate deliberately — clients (and agents) are coupled to your tool contracts.

**12. Packaging & rollout.** Containerize with health/readiness probes, config via env, secrets in a
manager, and **canary/blue-green** rollouts (see [DevOps/SRE](../devops-sre/README.md)). Watch error/cost
dashboards on every deploy.

---

## Worked example: a "docs-search" MCP server at scale

A concrete build-and-deploy you can actually ship (great FDE/portfolio project):

1. **Tool contract.** `search_docs(query, k)` → top-k snippets with source URLs. Tight schema + a
   description written like a prompt.
2. **Retrieval.** Chunk + embed your corpus into a vector store; `search_docs` embeds the query and
   returns ranked snippets (+ an embeddings cache).
3. **Transport.** Expose it over **streamable HTTP**; containerize it.
4. **Scale.** Deploy **N stateless replicas** behind a gateway/LB with **HPA**; externalize any session
   state to Redis.
5. **Protect.** OAuth on the endpoint, per-tenant rate limits + token budgets, input validation,
   prompt-injection defenses on returned content.
6. **Harden.** Timeouts + retries w/ jitter + circuit breaker around the vector store and any LLM call;
   fall back to cached results on failure.
7. **See it.** OpenTelemetry traces per tool call, dashboards for latency/cost/error, alerts on p99 and
   error rate.
8. **Prove it.** An **eval set** of query→expected-sources, run in CI as a gate; track retrieval quality
   over time.

Ship that end-to-end and you've demonstrated backend + distributed + DevOps + AI + reliability in one
artifact — exactly the Senior/Lead AI-engineer and FDE signal.

---

## Salesforce AI & MCP ecosystem (public)

> Verified **2026-12-17** — every link here is a **public** developer doc, public GitHub repo, or public
> blog; nothing internal. Live MCP endpoints that require OAuth (e.g. `mcp.tableau.com`,
> `omni.mulesoft.com/mcp`, `mcp.slack.com/mcp`) are **named but not linked**, by design. **[AI]** throughout.

**Correctness heads-up (this reverses an earlier recommendation on this page):** the local **Salesforce DX
MCP server (`@salesforce/mcp`) reached end of life on 2026-11-02**. Its repo
([forcedotcom/mcp](https://github.com/forcedotcom/mcp)) is **archived / read-only** and the npm package is
deprecated (existing installs still run). Per the [EOL notice, issue #46](https://github.com/forcedotcom/mcp/issues/46):
*"Salesforce tooling is now delivered as skills. The public location for them is forcedotcom/sf-skills."*
Org access moved to **Salesforce-hosted MCP servers**. Don't start new work on `@salesforce/mcp`.

### Agent skills — the DX-server replacement
- [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) — "Salesforce's curated collection of
  agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools."
  (Apache-2.0, ~1.7k stars; skills live under `skills/`.) Install for any client:
  `npx skills add forcedotcom/sf-skills`. For Claude Code, use the **Salesforce Development plugin** —
  [overview](https://developer.salesforce.com/docs/platform/salesforce-skills-plugins/guide/salesforce-development-overview.html)
  · [install guide](https://developer.salesforce.com/docs/platform/salesforce-skills-plugins/guide/install-salesforce-development.html).

### Salesforce-hosted MCP servers — connect an org with no local server
An AI client (Claude, ChatGPT, Cursor, a custom agent) reads and acts on an org over MCP with **no local
server to run**. Auth is **per-user OAuth 2.0 with PKCE**, so every call executes with that user's own
permissions (CRUD/FLS/sharing apply). The flagship **Salesforce MCP Server** exposes **six tools** —
`discover` · `describe` · `dispatch` · `dispatch_readonly` · `display_widget` · `salesforce_home` — backed
by a skill library the agent browses at runtime; through them "agents can reach **over 28,000 Salesforce
APIs, and more than 10,000 of them are available exclusively to MCP clients**." Endpoints live on
`api.salesforce.com` (prod `…/platform/mcp/v1/platform/headless`, sandbox `…/v1/sandbox/platform/headless`).
It can write/deploy Apex and install packages — point it at a **sandbox or Dev Edition org**.
- [Overview](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html)
  · [choose a server](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/mcp-solutions.html)
  · [Salesforce MCP Server reference](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/references/reference/salesforce-mcp.html)
- [Build custom MCP servers](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/custom-servers.html)
  (from Flows / Apex / Named Queries) · [security best practices](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/security-best-practices.html)
  · [configure Claude](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/claude.html)

### More of the public Salesforce AI/MCP surface
_Links HTTP-checked 2026-12-17; descriptions are from public docs — confirm specifics on each page._
- **Agentforce** — build agents as **Agent Script** (`.agent`) bundles whose actions call Apex / Flows /
  Prompt Templates / **MCP tools**; invoke them via the **Agent API** and test via the **Testing API**.
  [Agent Script](https://developer.salesforce.com/docs/ai/agentforce/guide/agent-script.html) ·
  [Agent API](https://developer.salesforce.com/docs/ai/agentforce/guide/agent-api.html) ·
  [Testing API](https://developer.salesforce.com/docs/ai/agentforce/guide/testing-api-agentforce-get-started.html) ·
  [manage MCP servers with the `sf` CLI (Dev Preview)](https://developer.salesforce.com/docs/ai/agentforce/guide/agent-dx-mcp.html)
- **Models API + Einstein Trust Layer** — the "LLM gateway / router" shape: Apex + REST access to partner
  LLMs (Anthropic, Google, OpenAI) where **every call routes through the Trust Layer** (grounding, PII
  masking, toxicity, audit).
  [Models API](https://developer.salesforce.com/docs/ai/agentforce/guide/models-api.html) ·
  [REST](https://developer.salesforce.com/docs/ai/agentforce/guide/access-models-api-with-rest.html) ·
  [Apex](https://developer.salesforce.com/docs/ai/agentforce/guide/access-models-api-with-apex.html) ·
  [Trust Layer](https://developer.salesforce.com/docs/ai/agentforce/guide/trust.html)
- **Heroku** (Salesforce) — [Managed Inference & Agents](https://devcenter.heroku.com/articles/heroku-inference)
  (OpenAI-style API + an agents loop) · [working with MCP](https://devcenter.heroku.com/articles/heroku-inference-working-with-mcp)
  · [heroku/heroku-mcp-server](https://github.com/heroku/heroku-mcp-server) ·
  [AppLink](https://devcenter.heroku.com/articles/heroku-applink) (publish a Heroku app into Flow / Apex / Agentforce).
- **Tableau MCP** — [docs](https://tableau.github.io/tableau-mcp/) ·
  [tableau/tableau-mcp](https://github.com/tableau/tableau-mcp) (Apache-2.0). Runs hosted
  (`mcp.tableau.com`, OAuth — not linked), self-hosted over Streamable HTTP, or locally via
  `npx -y @tableau/mcp-server@latest`.
- **MuleSoft** — a local DX MCP server, a remote Platform MCP server (`omni.mulesoft.com/mcp`, OAuth — not
  linked), and an **MCP Connector** that turns a Mule app into an MCP server/client.
  [overview](https://docs.mulesoft.com/mulesoft-mcp-server/) ·
  [MCP Connector](https://docs.mulesoft.com/mcp-connector/latest/) ·
  [Agent Fabric](https://docs.mulesoft.com/agent-fabric/)
- **Data 360** (formerly Data Cloud) — RAG + agent memory:
  [Python connector](https://developer.salesforce.com/docs/data/data-cloud-query-guide/guide/get-started-dc-python.html)
  (`pip install salesforce-cdp-connector`) ·
  [Agent Memory](https://developer.salesforce.com/docs/data/agentic-memory-context/guide/agentic-memory-context-home.html) ·
  [salesforce-misc/agent-context-sdk](https://github.com/salesforce-misc/agent-context-sdk) (LangGraph / Claude / OpenAI / ADK adapters).
- **Slack** (Salesforce) — a Slack **MCP server** (`mcp.slack.com/mcp`, OAuth — not linked) and a Slackbot
  **MCP client**. [MCP server docs](https://docs.slack.dev/ai/slack-mcp-server/) ·
  [Slackbot MCP client](https://docs.slack.dev/ai/slackbot-mcp-client/) ·
  [bolt-js sample](https://github.com/slack-samples/bolt-js-slack-mcp-server).
- **Salesforce AI Research** — public models on [Hugging Face `Salesforce`](https://huggingface.co/Salesforce)
  / GitHub [`SalesforceAIResearch`](https://github.com/SalesforceAIResearch). **Mind the licenses:** several
  flagship *weights* are **non-commercial** — e.g. [Llama-xLAM-2-8b-fc-r](https://huggingface.co/Salesforce/Llama-xLAM-2-8b-fc-r)
  (a function-calling / agent model) is **cc-by-nc-4.0** (verified); the Moirai time-series and SFR-Embedding
  weights are also published non-commercially _(verify each model card)_. Apache-2.0 *code*:
  [xLAM](https://github.com/SalesforceAIResearch/xLAM) · [CodeGen](https://github.com/salesforce/CodeGen);
  agent/MCP benchmarks [MCP-Universe](https://github.com/SalesforceAIResearch/MCP-Universe) ·
  [CRMArena](https://github.com/SalesforceAIResearch/CRMArena). **Check each model card's license before commercial use.**

### Public engineering blog — at-scale write-ups [AI]
Design references, not APIs; the fuller catalogue lives in
[Company Eng Blogs](../resources/company-engineering-blogs.md). Two on-theme reads:
- [How AI Slashed 600-Test-Failure Triage From Days to 90 Minutes](https://engineering.salesforce.com/how-ai-slashed-600-test-failure-triage-from-days-to-90-minutes/)
  — an MCP-based tool (Claude Code + eight MCP tools) that auto-triages and routes test failures.
- [Building a Distributed Persistent Queue That Scaled AI Workloads 5x Under LLM Rate Limits](https://engineering.salesforce.com/building-a-distributed-persistent-queue-that-scaled-ai-workloads-5x-under-llm-rate-limits/)
  — fair-share + priority queueing to keep agents productive under a 300 RPM LLM cap.
- Also relevant: [Agentforce query-driven observability](https://engineering.salesforce.com/reducing-agentforce-ai-debugging-from-two-weeks-to-same-day-with-query-driven-observability/).

---

## Resources

**Spec & governance** — [modelcontextprotocol.io](https://modelcontextprotocol.io/) ·
[spec rev **2026-07-28** (current)](https://modelcontextprotocol.io/specification/2026-07-28) — JSON-RPC 2.0,
**stateless / per-request capability negotiation**, with opt-in extensions (Tasks, Skills-over-MCP, MCP Apps)
· Anthropic's [MCP announcement](https://www.anthropic.com/news/model-context-protocol).

**SDKs & tooling** — [python-sdk](https://github.com/modelcontextprotocol/python-sdk)
([v1 `FastMCP` → v2 `MCPServer` migration guide](https://py.sdk.modelcontextprotocol.io/migration/)) ·
[typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk)
([v2 docs](https://ts.sdk.modelcontextprotocol.io/v2/) — `@modelcontextprotocol/server`, `registerTool`, `serveStdio`) ·
[Inspector](https://github.com/modelcontextprotocol/inspector) (debug / load-test a server) ·
[official registry](https://registry.modelcontextprotocol.io/).

**Servers to read** — [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)
(educational reference impls — not production) ·
[punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) (largest catalog of real integrations).

**Auth & remote deploy** — authorization (OAuth 2.1) is specified under the spec's *Base Protocol*
(see [the spec](https://modelcontextprotocol.io/specification/2026-07-28)); for a worked remote deployment see
[Cloudflare's Agents / remote-MCP docs](https://developers.cloudflare.com/agents/) +
[workers-oauth-provider](https://github.com/cloudflare/workers-oauth-provider). Every major cloud now
documents hosting a remote MCP server (Cloudflare Workers, Google Cloud Run, AWS Bedrock AgentCore, Azure
Functions) — the [Deploying at scale](#deploying-at-scale) section above is the vendor-neutral checklist.

**Build patterns (Anthropic)** [AI] — [Writing effective tools for agents](https://www.anthropic.com/research/writing-tools-for-agents)
· [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) (cut context overhead
up to ~98.7%) · [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction)
(built with Anthropic).

**Deeper AI tooling list** → [ai-engineering/resources.md](../ai-engineering/resources.md).

Related in this repo: [AI / LLM & agents](../ai-engineering/llm-and-agents.md) ·
[DevOps / SRE](../devops-sre/README.md) · [Troubleshooting](../troubleshooting/README.md) ·
[Master resource list](../resources/README.md) · [Company eng blogs](../resources/company-engineering-blogs.md).
