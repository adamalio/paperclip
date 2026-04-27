# Paperclip — Product Requirements Document

## Document control

- Product: Paperclip
- Repository: `adamalio/paperclip`
- Status: living PRD
- Last updated: 2026-04-27

## 1. Purpose

Open-source orchestration for AI-agent companies: define companies, agents, goals, budgets, governance, and execution workflows from a server, CLI, and React UI.

## 2. Target users

- Builders running teams of AI agents
- Operators who need agent governance, budgets, approvals, and visibility
- Developers building adapters or plugins

## 3. Goals and success metrics

| Goal | Metric |
| --- | --- |
| Create and run an agent company | Quickstart creates usable local company state |
| Govern work safely | Approvals, budgets, auth, and audit paths are documented and tested |
| Support developers | CLI, plugin, adapter, and deployment docs stay consistent

## 4. Current scope

- Server, CLI, UI, database packages, adapters, plugins, docs, Docker deployment, release automation, tests and evals

## 5. Out of scope

- Managed cloud billing or hosted SaaS unless separately specified
- Running untrusted agents without sandbox policy
- Replacing human approval for sensitive actions

## 6. Requirements

1. Users can define companies, agents, goals, and projects.
2. Agents can run through configured adapters.
3. Approvals, budget controls, and audit logs protect sensitive work.
4. CLI and docs must remain aligned with implementation.
5. Release and smoke tests must pass before publishing.

## 7. Tech baseline

- Node.js/TypeScript monorepo
- React UI
- pnpm workspaces
- Database package and migrations
- Adapter/plugin packages
- Playwright and Vitest

## 8. Verification

```bash
pnpm install
pnpm run typecheck
pnpm run test:run
pnpm run build
```

## 9. Roadmap

- Keep docs/PRD, ROADMAP, and product docs cross-linked.
- Maintain adapter/plugin authoring docs.
- Continue release smoke coverage and governance hardening.
