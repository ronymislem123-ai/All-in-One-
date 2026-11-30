# OMEGA Infinity — Personal AI OS Extension Architecture

**Status:** Architecture baseline / first implementation slice  
**Date:** 2026-11-30  
**Base:** Existing `main` implementation, project documentation and repository inspection

## 1. Executive decision

Do not replace OMEGA Infinity and do not build a second dashboard. OMEGA already provides a working personal control plane: projects, ideas, knowledge, synchronization, GitHub inspection, conflict management, backups and the Werkstatt live board.

The missing layer is the **agent runtime and controlled execution layer**. The target architecture adds a Claude-centered agent runtime while keeping OMEGA as the durable source of project state, decisions and audit records.

Primary implementation principle:

> Claude reasons and delegates. Deterministic services enforce permissions, state transitions, budgets, validation and durable records. OMEGA remains the user-facing control plane.

## 2. Current-state findings

The repository documentation and code inspected on 2026-11-30 show:

- Node.js/TypeScript monorepo with Hono server, React web client, SQLite/better-sqlite3 and an MCP stdio server.
- OMEGA already has a versioned Ingest API, idempotent event processing, source-aware field ownership, conflict handling and a live development board.
- GitHub integration is explicitly read-only. The code explorer filters sensitive file types and redacts common secret patterns.
- Structured project/knowledge data and FTS5 search already exist. A dedicated vector database is not currently justified.
- Existing docs report 72 Vitest tests and 15 Playwright tests passing, but this report is dated 2026-11-06 and has not been independently rerun during this architecture pass.
- Project state says the real Claude Code MCP session, live Anthropic API features, public GitHub webhook delivery and production deployment remain unverified.
- Existing deployment/security TODOs include 2FA/passkeys, external backup verification, retention cleanup and a manual screen-reader test.

The current implementation is therefore a strong project-control foundation, not yet proof of autonomous multi-agent execution.

## 3. Target architecture

```text
User
  |
  v
OMEGA Web Control Plane
  |  task intake / approvals / project state / audit / live board
  v
Task Orchestrator (deterministic state machine)
  |  policy checks / budget / retries / approval gates
  v
Claude Agent SDK Runtime  <---->  Skills + Subagents
  |                                  |
  |                                  +--> Research / Architecture / QA / Security
  |                                  +--> UI / Product / Business skills
  |
  +---- MCP ----> OMEGA tools / GitHub read-only / approved external tools
  |
  +---- events --> OMEGA Ingest + Werkstatt
  |
  +---- artifacts --> feature branch / tests / report
```

### Layer responsibilities

| Layer | Responsibility | Rule |
|---|---|---|
| OMEGA control plane | Projects, knowledge, approvals, audit, user dashboard | Durable source of truth |
| Orchestrator | Task state, execution plan, retries, budget and permissions | Deterministic, not model-controlled |
| Claude Agent SDK | Main reasoning and coding loop, sessions, tools and delegation | Default engine for first release |
| Subagents | Independent, narrowly scoped specialist work | Few agents, isolated contexts, least privilege |
| Skills | Reusable domain knowledge and procedures | Load on demand |
| MCP | Typed access to external data/actions | Small tool surface, explicit scopes |
| Verification | Tests, security checks, evidence and review | Completion requires evidence |
| Memory | Profile, project knowledge, decisions and episodic summaries | Store selectively, retrieve by relevance |

## 4. Technology choices

### 4.1 Agent runtime — Claude Agent SDK (primary)

Use the official Claude Agent SDK in TypeScript for application-embedded agent execution. It provides the Claude Code agent loop and capabilities such as built-in tools, permissions, sessions, hooks, MCP, skills and subagents. This aligns with the existing TypeScript codebase and avoids building a custom tool loop.

The SDK must use supported API-key authentication for embedded third-party products. Do not attempt to reuse a consumer claude.ai login or undocumented session cookies.

Keep a small internal model-provider interface around the runtime boundary so another model provider can be evaluated later. Do not install a model gateway until multi-provider routing or spend-control requirements justify it.

### 4.2 Existing Claude Code CLI — local engineering surface

Keep Claude Code as the interactive local engineering environment. Use:
- `CLAUDE.md` for short always-on repository rules;
- `.claude/agents/` for task-specific subagents;
- `.claude/skills/` for reusable workflows and domain knowledge;
- hooks for deterministic checks at lifecycle boundaries;
- MCP for external tools and project-state reporting.

Do not put the entire operating manual into `CLAUDE.md`; move specialist instructions into Skills. Do not confuse an instruction with an enforceable permission rule.

### 4.3 Workflow engine — start inside OMEGA

For the first increment, use a small deterministic task state machine in the existing Hono/SQLite architecture. Persist each transition, attempt, approval and tool result. This avoids adding a second workflow database before the reliability requirements are known.

Evaluate Temporal only when workflows must survive multi-hour/multi-day execution across worker restarts or multiple machines. Evaluate Mastra only if a provider-neutral TypeScript agent network becomes a concrete product requirement. Neither is required for the first Claude-centered iteration.

### 4.4 Storage and memory — extend before replacing

Keep SQLite as the canonical personal data store:
- structured user preferences and project facts;
- project/task state and decision records;
- event history and summarized agent runs;
- FTS5 for exact/keyword retrieval.

Add semantic embeddings only when observed retrieval misses justify them. At that point, benchmark a local vector extension against Postgres/pgvector using real OMEGA data and deletion/backup requirements. Do not deploy a vector database just because the product is AI-powered.

### 4.5 Automation — separate triggers from reasoning

Use OMEGA tasks and the agent runtime for reasoning-driven work. Add n8n or another external automation platform only for concrete event-driven integrations (scheduled syncs, webhooks, form intake). Keep financial actions, external messages and public publishing behind explicit approval gates.

### 4.6 Observability and cost

Add structured run IDs and OpenTelemetry-compatible traces for:
- model, agent and subagent;
- prompt/response token counts where provider usage is exposed;
- latency, retries and tool duration;
- outcome, failure class and approval wait time;
- estimated and billed cost where reliable pricing data exists.

Set a default per-run budget and maximum iteration/parallel-agent count. A budget dashboard without a hard server-side stop is not a budget control.

## 5. Agent topology

The main Claude session is the **Chief Orchestrator**. Do not create a second always-running "CEO agent" that only forwards messages.

Core specialist pool:

| Agent | Access | Output |
|---|---|---|
| Researcher | Read-only repo + current sources | Dated evidence brief |
| Architect | Read-only repo + docs | Architecture, trade-offs, ADR proposal |
| QA Reviewer | Read-only repo | Findings and test plan |
| Security Reviewer | Read-only repo + security sources | Threat model and ranked findings |

Additional roles are loaded when relevant:
- UI/UX Designer for visual direction and accessibility;
- Product/Business Strategist for customer problem, market, MVP and monetization;
- Finance Analyst for cost models and scenarios;
- Domain specialists for insurance, game development, content production, presentations or marketing.

Prefer a Skill for reusable expertise and a Subagent when a task needs an independent context, tool boundary or review. Never spawn the full roster for every request.

## 6. Workflow lifecycle

```text
INTAKE
  -> CLASSIFY
  -> PLAN
  -> POLICY CHECK
  -> APPROVAL (when required)
  -> EXECUTE (bounded iterations and concurrency)
  -> VERIFY
  -> REVIEW
  -> PERSIST MEMORY / PROJECT STATE
  -> COMPLETE or BLOCKED
```

Every run needs:
- stable run ID, user goal and acceptance criteria;
- selected agents/skills and tool scopes;
- state and timestamps for each stage;
- budget and iteration counters;
- approval requests and decisions;
- structured tool events and error classification;
- verification evidence;
- final summary and unresolved risks.

A tool call is not a success until its response is inspected. A subagent report is not a test result. A "done" event is not a deployment.

## 7. Memory design

| Layer | Store | Examples | Retention |
|---|---|---|---|
| Working memory | Run/session state | Current task, files in scope, short plan | Run lifetime |
| User profile | Structured OMEGA profile | Stable work preferences, design preferences, goals | Owner-controlled |
| Project memory | OMEGA project nodes and docs | Architecture, decisions, APIs, blockers | Project lifetime |
| Episodic memory | Run summaries and outcomes | What was attempted, what failed, verified fix | Configurable |
| Semantic index | FTS5 first; embeddings later | Relevant past project context | Rebuildable/deletable |

Memory rules:
- Do not store every conversation or raw transcript by default.
- Do not store secrets, authentication material or sensitive personal data in general project memory.
- Mark source, confidence, last-verified date and expiry where appropriate.
- Resolve contradictions by preserving both values and recording a review item; never silently overwrite.
- Provide owner review, export and deletion with clear retention semantics.

## 8. Permission model

| Tier | Examples | Default |
|---|---|---|
| Read | Read project files, search docs, inspect GitHub | Auto within granted scope |
| Local reversible | Edit on feature branch, generate docs, run safe tests | Auto in isolated workspace |
| Sensitive | Read personal folders, access external account data, inspect secrets | Ask or narrowly pre-authorize |
| External side effect | Send email/message, publish content, create public issue, deploy | Explicit approval |
| Financial/irreversible | Purchase, transfer money, paid subscription, permanent deletion, access-control change | Explicit approval every time |

Enforce these rules in server-side tools and permission callbacks. Prompt text alone is not enforcement.

## 9. MCP plan

The existing local stdio MCP server is the first integration and should remain the default for Claude Code/Desktop local workflows.

A Claude.ai custom connector requires a separately hosted remote MCP endpoint that is reachable from Anthropic's cloud, plus secure authentication and narrowly scoped tools. Do not expose the current local OMEGA port or a private database to the internet as a shortcut. Build a remote adapter only after OAuth, token audience, rate limiting, audit logging and threat review are designed.

Keep GitHub read-only for the first agent-runtime release. Write actions should be introduced as a separate permissioned toolset with branch/PR workflow and approval.

## 10. First release scope

### Included
- Claude Agent SDK proof of concept in TypeScript.
- One main orchestrator plus the four core review/research subagents.
- Agent and workflow run records in OMEGA.
- Structured progress events to the existing Werkstatt.
- Server-enforced approvals for external and irreversible tools.
- Per-run iteration/concurrency ceilings and usage recording.
- Tests for permission denials, retry behavior, idempotency and incomplete runs.

### Excluded initially
- Unbounded autonomous agent spawning.
- General access to every connector and local folder.
- Autonomous payments, purchases, outbound messages or publication.
- Automatic access to all claude.ai history.
- Vector database, Redis, Temporal or microservices without measured need.
- Production deployment without owner approval.

## 11. Implementation roadmap

1. **Connection verification:** run the existing OMEGA test suite and typecheck; connect its local MCP server to a real Claude Code session; verify status/list/upsert/progress/live events.
2. **Agent foundation:** add Agent SDK runtime wrapper, typed task input/output, run persistence and a single bounded execution path.
3. **Policy and approvals:** implement server-side tool scopes, action classification, hard budgets, approval queue and immutable audit events.
4. **Specialists and skills:** add the four core subagents, then domain skills for product discovery, premium UI, software delivery and release QA.
5. **Memory:** persist structured user/project preferences, decision records and compact run summaries; add retrieval tests and deletion rules.
6. **Observability:** add traces, usage attribution, run dashboards and error reporting.
7. **Automations and remote MCP:** only after local execution is proven and security-reviewed.
8. **Deployment:** container/service setup, TLS, backups and recovery rehearsal; production release only with explicit approval.

## 12. Acceptance criteria

The first autonomous release is not accepted until:
- a task can be submitted and resumed from OMEGA;
- every run has a traceable state and run ID;
- agents have independent and restricted tool permissions;
- tool actions are logged and idempotent where applicable;
- external/financial/destructive actions are blocked until approved;
- run budgets and iteration ceilings are enforced server-side;
- failed or interrupted runs can be inspected and safely retried;
- tests prove the approval and denial paths;
- the user can inspect the final artifacts and verification evidence;
- the system never labels an untested result as technically verified.

## 13. Reference documentation

- Claude Code extensions: https://code.claude.com/docs/en/features-overview
- Claude subagents: https://code.claude.com/docs/en/sub-agents
- Claude Agent SDK: https://code.claude.com/docs/en/agent-sdk/overview
- Claude MCP: https://code.claude.com/docs/en/mcp
- Claude settings and permissions: https://code.claude.com/docs/en/settings
- MCP specification: https://modelcontextprotocol.io/specification
- Mastra (future alternative): https://mastra.ai/docs/agents/overview
- Temporal (future durable workflow option): https://docs.temporal.io/durable-execution
