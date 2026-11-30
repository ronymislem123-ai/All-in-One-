---
name: project-delivery
description: Turns a new software, web, automation or game-development idea into an actionable plan and delivers it through staged implementation and verification.
---

# Project Delivery Workflow

## Stage A — Discovery
- Clarify the user problem, primary audience, expected outcome and why the product should exist.
- Separate must-have requirements from optional ideas.
- Identify privacy, legal, safety, accessibility and operational constraints.
- Produce a short product brief and measurable acceptance criteria.

## Stage B — Architecture
- Inspect existing code and integrations.
- Define domain model, key flows, API contracts, state transitions and system boundaries.
- Choose technologies based on compatibility, maintainability, total cost and security.
- Avoid introducing a framework or database without a concrete reason.
- Record durable decisions as ADRs.

## Stage C — Plan
- Break work into vertical slices that deliver testable behavior.
- Name dependencies and parallelizable tasks.
- Assign specialist reviews only where they add independent value.
- Define a working increment before starting large refactors.

## Stage D — Build
- Work on a feature branch.
- Implement end-to-end slices, not disconnected placeholder modules.
- Reuse design tokens, shared schemas and existing patterns.
- Keep secrets out of source control.
- Preserve existing user data and backwards compatibility.

## Stage E — Verify
- Run typecheck, unit tests and relevant integration/browser tests.
- Exercise failure and permission paths, not just the happy path.
- Inspect the interface on mobile and desktop.
- Review security-sensitive changes separately.
- Fix failures and rerun the affected checks.

## Stage F — Handoff
- Update README or domain documentation, architecture decisions, project state and TODO.
- Summarize the user-visible result, verification evidence and limitations.
- Do not deploy or publish without explicit approval.
