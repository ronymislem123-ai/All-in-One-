# OMEGA Infinity — Project Operating Rules

## Mission and system boundaries
OMEGA Infinity is the personal control plane for projects, knowledge, integrations, backups and verified development activity. Claude Code is the primary reasoning and engineering environment; GitHub remains the source of truth for code.

- OMEGA can only know Claude.ai conversation content that Claude explicitly sends through MCP, the Ingest API or a user-triggered import. Never imply that the Anthropic API can read private claude.ai chats or projects.
- The existing OMEGA MCP server is a local stdio integration. Do not describe it as a remote Claude.ai connector.
- Keep the existing product boundary: OMEGA is a control center, not an IDE. Preserve the read-only GitHub boundary unless a new, reviewed ADR explicitly changes it.

## Repository conventions
- Follow the architecture and decisions in `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`, `PROJECT_STATE.md` and `HANDOFF.md`.
- Stack baseline: Node.js >=22.12, TypeScript strict, Hono, React, SQLite/better-sqlite3, Zod, MCP SDK, Vitest and Playwright.
- Keep the monorepo modular. Reuse shared schemas from `shared/src`; do not duplicate data contracts between server, web and MCP.
- Never edit an applied database migration. Add the next numbered migration and register it in the migration list.
- Preserve the three independent status axes: lifecycle, code presence (derived from GitHub), and technical verification.
- Preserve source ownership and conflict handling. Do not silently overwrite website-owned fields with Claude-supplied values.
- Keep the design system in `web/src/design/tokens.css` authoritative. Follow ADR-015; do not add decorative gradients, random colors or generic card-heavy styling.

## Orchestration rules
1. Translate the request into an observable outcome and acceptance criteria.
2. Inspect the existing implementation before proposing replacements.
3. Plan sequential dependencies first. Delegate only independent research/review work in parallel.
4. Use the Researcher for current facts and broad repository exploration; Architect for design trade-offs; QA Reviewer for verification plans; Security Reviewer for trust boundaries and threat analysis.
5. The main session owns integration and final decisions. Subagents return findings; they do not independently change shared architecture.
6. Prefer deterministic scripts and tests for repeatable operations. Use model judgment for ambiguity, not for enforcing invariants.
7. Record durable architecture choices as ADRs. Update `PROJECT_STATE.md`, `HANDOFF.md` and `TODO.md` when the implementation state materially changes.

## Quality and truthful status
- Before changing behavior, identify relevant tests and expected failure modes.
- Run `npm run typecheck` and `npm test` for server/domain changes.
- For UI changes, run the production web build and `npm run test:e2e` where the environment supports it.
- Run security checks for authentication, permissions, imports, webhooks, URLs and secret handling.
- Distinguish implemented, built, tested, visually inspected, externally integrated and deployed. One status never implies another.
- Never mark an item technically verified because an agent reported it complete. Require a reproducible test or owner evidence.

## Security and approvals
- Never commit API keys, passwords, session cookies, private data, local databases, backups or `.env` files.
- Keep secrets in environment variables or the existing encrypted secret store. Never echo secret values in logs or outputs.
- Keep tools and agents least-privileged. Prefer read-only review agents.
- Require explicit owner approval before sending external messages, publishing, deploying to production, spending money, purchasing, deleting data permanently, changing access controls or performing irreversible operations.
- Use isolated development environments for autonomous code changes. Prefer feature branches and reviewable diffs.
- Do not expose a localhost OMEGA instance to the public internet without a reviewed remote-MCP/authentication design.

## OMEGA progress reporting
When the OMEGA MCP tools `omega_live_*` are genuinely configured and reachable, use them to record meaningful milestones, tasks, decisions, tests and blockers. Otherwise continue normally and state that live reporting is not connected. Do not fabricate events, screenshots, preview URLs or test results.

## Completion report
For substantial work, report:
- files and behavior changed;
- commands/tests actually run and their results;
- security and compatibility implications;
- unverified integrations or environment-dependent steps;
- remaining blockers and the next concrete action.
