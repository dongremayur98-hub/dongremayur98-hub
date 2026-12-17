<div align="center">

# Mayur Dongre

**AI Engineer · Agentic AI · RAG Systems**

I build LLM systems that have to show their work: retrieval that cites its sources and says "I don't know" when the evidence is weak,<br/>
and agents that stop for human approval before they act. Quality claims come from evaluation runs, not demos.

[RAGOps](https://github.com/dongremayur98-hub/RAGOps) · [Autoflow](https://github.com/dongremayur98-hub/Autoflow-Agentic-Workflow-Platform) · [Email](mailto:dongremayur98@gmail.com)

</div>

---

## About

I work on the parts of an LLM application that decide whether it can be trusted: what the model is allowed to see, whether its citations hold up, when it should refuse to answer, and what an agent may do without asking.

How I approach it:

- **Measure before deciding.** Retrieval changes are experiments against a golden dataset with fixed dev and test splits, compared with bootstrap confidence intervals. Each decision is written down as an architecture decision record (ADR).
- **Enforce security outside the prompt.** Document access is enforced in PostgreSQL before retrieval, and the model never decides who may read what.
- **Treat model output and tool metadata as untrusted.** Citations are checked in code, retrieved text is quoted as data, and MCP tool annotations are hints, not guarantees.
- **Keep a human on side effects.** Agents pause for approval, and the pause survives a restart.

---

## Featured projects

### [RAGOps](https://github.com/dongremayur98-hub/RAGOps): enterprise RAG with checked citations and database-enforced access

**Problem.** Document chatbots over company files hallucinate, cite passages that don't support the claim, leak documents across teams, and can't show their own quality.

**What it does.** Ingests PDF, DOCX and Markdown and keeps each chunk's provenance: document, version, and page or section. It answers questions only from documents the asker is allowed to read. Every sentence of an answer must cite a source it was given, and the system abstains when the sources don't cover the question.

```mermaid
flowchart LR
  D["PDF · DOCX · Markdown"] --> W["Ingestion worker<br/>parse · clean · chunk · embed"]
  W --> DB[("PostgreSQL + pgvector<br/>Row-Level Security")]
  Q["Question"] --> API["FastAPI"]
  API --> R["Authorized retrieval<br/>vector + keyword → RRF"]
  R --> DB
  R --> G["Grounded answer<br/>Gemini"]
  G --> V["Citation validation<br/>and abstention"]
  V --> A["Cited answer"]
  API -.->|"complex questions,<br/>off by default"| AG["LangGraph agent<br/>decompose · retrieve · grade · rewrite"]
```

**Engineering decisions**

- **Authorization before retrieval.** SQL filters and forced PostgreSQL Row-Level Security policies isolate tenants. Document permissions decide what can be retrieved at all ([ADR-0014](https://github.com/dongremayur98-hub/RAGOps/blob/main/docs/adr/0014-authorization-prefilter-and-row-level-security.md), [threat model](https://github.com/dongremayur98-hub/RAGOps/blob/main/docs/threat-model.md)).
- **Deterministic citation validation, no LLM judge.** A citation to a source the model wasn't given is removed, and a sentence left with no valid source is dropped instead of being shown as grounded ([`citations.py`](https://github.com/dongremayur98-hub/RAGOps/blob/main/src/ragops/generation/citations.py)).
- **Hybrid retrieval chosen by experiment.** Six strategies were compared on dev, then confirmed once on test. Reciprocal rank fusion (RRF) of vector and keyword search became the default, and the ADR states that the gain is not yet statistically significant ([ADR-0029](https://github.com/dongremayur98-hub/RAGOps/blob/main/docs/adr/0029-default-retrieval-hybrid-rrf.md)).
- **An agent only where it earns its place.** The LangGraph agent is off by default. It has per-question budgets for model calls, tokens, cost and time, and is adopted only if evaluation shows it beats single-pass answering ([ADR-0027](https://github.com/dongremayur98-hub/RAGOps/blob/main/docs/adr/0027-agent-budgets.md)).
- **Evaluation that survives refactoring.** Golden evidence is recorded per page as an exact quote, not per chunk, so the dataset stays valid when chunking changes.

**Measured results.** These come from the Phase 1 baseline: vector retrieval over 16 public-domain government PDFs (1,661 chunks), on a 22-question golden set. They are development measurements, not production benchmarks.

| Hit@5 | MRR | Citation validity | Unanswerable questions abstained | Answerable questions answered |
|:---:|:---:|:---:|:---:|:---:|
| 0.833 | 0.607 | 1.0 | 4 / 4 | 18 / 18 |

Phase 3 compared retrieval strategies on separate splits. Hybrid RRF raised Hit@5 from 0.833 to 1.000 on dev (12 questions) and on test (6 questions). On dev, its MRR gain (+0.113) has a 95% confidence interval above zero. With this few questions, none of the Hit@5 gains is statistically significant ([experiments](https://github.com/dongremayur98-hub/RAGOps/blob/main/docs/experiments.md), [baselines](https://github.com/dongremayur98-hub/RAGOps/blob/main/docs/baselines.md)).

**Also built:**
- JWT logins with Argon2 and roles, an audit log, rate limits and a red-team suite
- Optional Cohere reranking, query rewriting and multi-query
- OCR, tables and figures through Gemini vision
- Answer cache, per-tenant budgets and fallback model
- Langfuse tracing with an export allowlist, a Docker image built in CI, and a release gate on evaluation summaries

**Stack:** Python 3.12 · FastAPI · PostgreSQL 17 + pgvector · SQLAlchemy · Alembic · LangGraph · LlamaIndex (chunking, BM25) · Gemini API · Chroma · Langfuse · Streamlit · Docker · GitHub Actions

**Status:** Phases 0–1 are done and tagged. Code for phases 2–8 is merged, with 650+ tests in CI against PostgreSQL + pgvector, 29 ADRs and an [architecture guide](https://github.com/dongremayur98-hub/RAGOps/blob/main/docs/architecture.md). The remaining work is acceptance runs, human labelling of judge outputs and deployment. It is not deployed.

---

### [Autoflow](https://github.com/dongremayur98-hub/Autoflow-Agentic-Workflow-Platform): agentic workflows with human approval and MCP tools

**Problem.** An agent that can call tools can also take actions nobody intended, especially when fetched web pages and third-party tool servers are untrusted input. When a write times out, nobody knows whether it happened: a blind retry can do it twice, and giving up can lose the work.

**What it does.** Takes a business request and drafts a plan. A person approves it, rejects it or sends feedback to revise it. Autoflow then executes the plan step by step with MCP tools and pauses again before any tool call that could change something. If a write's outcome is unknown, it pauses a third time and asks a person whether to retry it, skip it or record what happened. Workflows are checkpointed in PostgreSQL, so they can wait for approval, survive a crash and resume later from the CLI or the API.

```mermaid
flowchart LR
  S(("start")) --> P["plan"]
  P --> AP{{"approve plan<br/>(human)"}}
  AP -->|"feedback"| P
  AP -->|"reject"| X(("end"))
  AP -->|"approve"| E["execute step<br/>LLM + MCP tools"]
  E -->|"read-only call"| T["tools<br/>(through the ledger)"]
  E -->|"side-effecting call"| AT{{"approve tools<br/>(human)"}}
  AT --> T
  T --> E
  T -->|"write outcome unknown"| R{{"reconcile<br/>(human)"}}
  R --> T
  E -->|"all steps done"| X
```

**Engineering decisions**

- **The LLM proposes, deterministic code decides.** Plain code, not the model, decides whether a call needs approval, whether it has already run, whether it may be retried and when the workflow stops.
- **An execution ledger for every tool call.** Each call gets a database row before it runs, keyed by an idempotency key Autoflow derives itself. On resume, a finished call reuses its stored result instead of running again. An unfinished read or idempotent write runs again with the same key. An unfinished non-idempotent write is never re-run silently: it goes to a person ([`ledger.py`](https://github.com/dongremayur98-hub/Autoflow-Agentic-Workflow-Platform/blob/main/autoflow/ledger.py)).
- **Timeouts and retries that respect side effects.** Every tool call has a timeout. Transient errors are retried with exponential backoff and jitter, but only for calls that are safe to repeat. A write that times out is recorded as outcome unknown, never as failed ([`execution.py`](https://github.com/dongremayur98-hub/Autoflow-Agentic-Workflow-Platform/blob/main/autoflow/execution.py)).
- **Approval from MCP tool annotations, failing closed.** Only calls marked `readOnlyHint` run without asking, and a tool with no annotations needs approval. Annotations are the server's own claims, so a per-server `"approval": "always"` policy can stop trusting them. Each server receives only the environment variables listed for it, so the LLM API key never reaches a third-party server ([`mcp_client.py`](https://github.com/dongremayur98-hub/Autoflow-Agentic-Workflow-Platform/blob/main/autoflow/mcp_client.py)).
- **Approvals that can't go stale.** Workflow status is derived from the LangGraph checkpoint, never stored separately, and checkpoints are written synchronously so a crash can't lose the last one. An API answer must echo the interrupt it approves, so a retried or second-tab "yes" gets `409` instead of approving something the user never saw.

**Implemented**
- A LangGraph graph with three human checkpoints: plan approval, tool approval and reconciliation
- PostgreSQL checkpointing, workflow history and Alembic migrations
- Model retries, explicit `failed` and `stopped` outcomes, and resuming stopped workflows
- A FastAPI service to create, answer, resume, read and list workflows
- A CLI to start, list and reopen workflows
- A custom notes MCP server with idempotent saves, and the official fetch server, configured in JSON with no code change
- A provider-agnostic model through LangChain's `init_chat_model`
- 206 tests, including crash-and-resume, writes that time out after taking effect, stale approvals, migrations and a real MCP server over stdio

**Stack:** Python 3.12 · LangGraph · LangChain · MCP (langchain-mcp-adapters, FastMCP) · FastAPI · PostgreSQL · async SQLAlchemy · Alembic · psycopg 3 · Groq · pytest · pyright

**Status:** The workflow, persistence, API, MCP tools, recovery and execution reliability are done; the [README](https://github.com/dongremayur98-hub/Autoflow-Agentic-Workflow-Platform#readme) covers the design and its known limits. Next are API authentication with hash-bound approvals, a background worker with leases, observability, Docker and CI. There are no evaluation results yet, and it is not deployed.

---

## Technical skills

| | |
|---|---|
| **Languages** | Python, SQL |
| **LLM frameworks and APIs** | LangChain, LangGraph, LlamaIndex, Gemini API (generation, embeddings, vision), Groq |
| **Agentic AI** | LangGraph state graphs, human-in-the-loop interrupts, PostgreSQL checkpointing, MCP clients and servers, tool approval policies, agent budgets |
| **RAG and retrieval** | Hybrid search (vector + BM25, reciprocal rank fusion), reranking, query rewriting, chunking strategies, citation validation, abstention |
| **Evaluation and observability** | Golden datasets with dev/test splits, Hit@k, MRR, recall, LLM answer judges, paired bootstrap confidence intervals, release gates, Langfuse |
| **Databases** | PostgreSQL (Row-Level Security, full-text search), pgvector, Chroma, SQLite, SQLAlchemy 2, Alembic |
| **Backend** | FastAPI, async Python, Pydantic, JWT auth with Argon2, rate limiting, audit logging |
| **Infrastructure and tools** | Docker, GitHub Actions, uv, ruff, pytest, pyright, Streamlit |

---

## What I'm exploring

- **Agentic workflows:** when a multi-step agent actually beats a single-pass pipeline, and how to show it with a measured comparison.
- **RAG evaluation:** golden sets large enough for confidence intervals to separate retrieval strategies, and LLM judges checked against human labels.
- **MCP integrations:** treating third-party tool servers and their annotations as untrusted, and limiting what each server can see.
- **Human-in-the-loop AI:** approval checkpoints that survive restarts and can't be approved twice or out of date.
- **Production reliability:** budgets, timeouts, fallback models, retries and recovery for LLM calls and tool calls.

---

## Connect

[GitHub](https://github.com/dongremayur98-hub) · [Repositories](https://github.com/dongremayur98-hub?tab=repositories) · [dongremayur98@gmail.com](mailto:dongremayur98@gmail.com)
