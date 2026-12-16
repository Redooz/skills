# Code Review Rules

Repo-owned rules for `local-review` and human reviewers. Keep this file focused on real failure modes—omit formatting and style rules already enforced by linters or typecheckers.

## What Failure Looks Like

- <!-- Repo-specific bug classes, broken invariants, or domain pitfalls (e.g., tenant isolation, idempotency, partial writes) -->
- <!-- If DESIGN.md exists: UI changes that drift from DESIGN.md tokens, typography, or guardrails -->

## Paths to Skip

- Lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `uv.lock`, `go.sum`)
- Generated code (e.g., `sqlc`, protobuf, OpenAPI clients, build output)
- Snapshots and static test fixtures

## High-Risk Paths

Changes touching these paths keep full reviewer coverage on fix-diff passes and are flagged explicitly in review summaries:

- <!-- e.g., auth/, billing/, migrations/, .github/workflows/ -->

## Nit Policy

- Max `Nit` findings per round: `3`
- Exclude formatting, import order, and any rule already enforced by the repo's linter or typechecker
