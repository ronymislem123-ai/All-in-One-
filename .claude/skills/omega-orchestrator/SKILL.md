---
name: omega-orchestrator
description: Orchestrates substantial OMEGA or personal AI OS tasks from goal definition through specialist review, implementation, testing and handoff. Use for multi-step work, not simple questions.
---

# OMEGA Task Orchestration

## 1. Convert the request into a contract
Before acting, define:
- desired user outcome;
- deliverables and affected systems;
- acceptance criteria;
- constraints, dependencies and external actions;
- approval gates.

Do not ask again for information already present in the conversation or repository. If a necessary detail is unknown, make the safest reversible assumption and record it.

## 2. Inspect before designing
Read the relevant code, docs and recent project state. Search for existing features before adding a new subsystem. Treat `docs/DECISIONS.md` as binding unless a new ADR explicitly supersedes it.

## 3. Create a dependency-aware plan
Use sequential steps for dependent work. Parallelize only independent research or isolated reviews. The main session owns integration and decisions.

Suggested specialist routing:
- Research Analyst: changing external facts, APIs, software and market research.
- Architect: system boundaries, APIs, data ownership and migrations.
- Security Reviewer: new integrations, permissions, external exposure and data handling.
- QA Reviewer: implementation diff and release gate.
- Use the main session as implementation owner unless the task clearly benefits from an independent coding workstream.

## 4. Execute in controlled slices
For each slice:
1. State the expected behavior.
2. Make the smallest coherent change.
3. Run focused tests.
4. Inspect the diff.
5. Record a meaningful progress event if OMEGA live tools are connected.
6. Continue only when dependencies and acceptance checks pass.

Do not run several agents against the same files at the same time. Avoid unbounded agent recursion.

## 5. Treat external actions separately
Require owner approval before public release, production deployment, purchases, financial transactions, external messages, destructive data operations or access-control changes. The request to plan or implement a feature does not automatically authorize those actions.

## 6. Completion
Update relevant project-state and handoff documents. Report actual files changed, tests run, evidence, remaining risks and unverified external integrations. Never use "done" as a synonym for "tested" or "deployed".
