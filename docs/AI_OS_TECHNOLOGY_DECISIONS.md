# Personal AI OS — Technology Decisions (Current Official Documentation)

**Reviewed:** 2026-11-30  
**Scope:** Official Anthropic/Claude Code and MCP documentation. This is a decision supplement to `AI_OS_ARCHITECTURE_V2.md`.

## 1. Claude runtime: choose by deployment requirement

The current official Claude Code Agent SDK documentation distinguishes three surfaces:

| Option | Execution location | Use when |
|---|---|---|
| Claude Code CLI | Interactive developer machine/session | Local build, iteration, manual steering |
| Claude Code Agent SDK | A process we operate; runs Claude Code's agent harness | Embed a controllable local agent in OMEGA, with local files/tools, hooks, permissions and resumable sessions |
| Claude Managed Agents (Beta) | Anthropic-managed sandbox or supported self-hosted sandbox | Long-running/asynchronous cloud execution where managed sandbox/session/event infrastructure is valuable |

**Decision for the first OMEGA release:** use the Agent SDK as the integration proof-of-concept because OMEGA is already a Node/TypeScript application and the owner wants local project control. Keep the runtime behind an adapter.

**Do not hard-code this as the only future option.** Managed Agents is an officially documented beta with persistent sessions, streamed events, built-in tools, MCP, skills, budgets, permission policies and multi-agent orchestration. Before implementing a long-running cloud worker, run a small capability, privacy, pricing, retention and access-eligibility review against Managed Agents. The current official overview marks this beta as not ZDR-eligible and not HIPAA-eligible; that is a material constraint for personal/customer data. If it meets requirements, it may reduce the custom runtime/sandbox burden.

**Authentication constraint:** Agent SDK integrations must use supported API-key authentication unless Anthropic has explicitly approved another arrangement. Do not reuse claude.ai session cookies, consumer subscription login or undocumented authentication.

## 2. Use native Claude Code extension points first

Official Claude Code documentation supports:
- `CLAUDE.md` for concise repository instructions;
- Skills for on-demand procedures (full body loads when invoked);
- Subagents for focused work in separate context windows with restricted tools;
- MCP for typed external tool/data connections;
- Hooks for deterministic lifecycle automation;
- permission settings and checkpoints for safety/recovery.

This validates the first implementation slice in this branch. Avoid recreating a custom skill loader or subagent system before the native extension points have been tested.

## 3. MCP compatibility and remote connector plan

The official MCP TypeScript SDK documentation indicates:
- v1.x is the maintenance line for the 2025-11-25 protocol and receives security/bug fixes;
- v2 is the current stable line for the 2026-07-28 specification, with package split into `@modelcontextprotocol/server` and `@modelcontextprotocol/client`.

OMEGA currently uses the earlier SDK shape in its local stdio MCP server. **Do not upgrade blindly.** Create a migration spike that checks:
1. Current installed version and lockfile.
2. v2 API changes and migration guide.
3. Compatibility with Claude Code/Desktop client versions.
4. Existing OMEGA tool schemas, event idempotency and tests.
5. Security behavior and transport changes.

Keep local stdio MCP as the first verified integration. A remote Claude.ai custom connector is a separate deployment: it needs an externally reachable HTTPS endpoint, supported authorization, scoped tokens, rate limiting, audit logs, and a reviewed network boundary. A localhost endpoint is not a cloud connector.

## 4. Autonomy model

Native SDK permissions, MCP scopes and server-side policy must be layered:
- prompt/skill instructions express intent;
- runtime permission callbacks classify tool use;
- OMEGA server authorization enforces scopes and approval states;
- durable run records log every action and result;
- tests prove denial and approval behavior.

A skill or subagent cannot elevate its permissions. Subagents should be read-only by default; implementation remains in the main session or a separately isolated worker.

## 5. Current capability boundary

The connected GitHub integration lets this development session create a feature branch and files in the repository. It does **not** give direct access to the owner's local Claude installation, local shell, API keys, or running OMEGA server. Therefore:
- repository changes can be prepared and reviewed through GitHub;
- local MCP connection and live API tests remain owner-machine verification steps;
- do not claim installed plugins, connected MCP sessions or passing runtime tests until verified.

## Official sources

- Agent SDK overview: https://code.claude.com/docs/en/agent-sdk/overview
- Claude Code overview and extension surfaces: https://code.claude.com/docs/en/overview
- Skills: https://code.claude.com/docs/en/skills
- Subagents: https://code.claude.com/docs/en/sub-agents
- Settings and scopes: https://code.claude.com/docs/en/settings
- MCP TypeScript SDK: https://ts.sdk.modelcontextprotocol.io/
- MCP 2026-07-28 specification announcement: https://blog.modelcontextprotocol.io/posts/2026-07-28/
- Managed Agents overview: https://platform.claude.com/docs/en/managed-agents/overview
