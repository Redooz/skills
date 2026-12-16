---
name: validate-review
description: Independently validate PR or code-review findings with a fresh, context-less read-only subagent before applying fixes or replying on the PR. Use when triaging PR review comments, acting on automated review feedback, or verifying findings from `/code-review`.
---

# Validate Review Findings

Verify every review finding in a fresh read-only context before changing code, implement only validated fixes in a separate context, and answer invalid findings with evidence.

## 1. Gather findings and repo standards

Collect every unresolved review comment or finding (from the PR via `docs/agents/issue-tracker.md` or local review output), plus the branch base ref, `CLAUDE.md` / `AGENTS.md`, `REVIEW.md` (if present), and the originating spec or issue.

_Done when:_ every finding has an identifier, target location, and claimed defect.

## 2. Validate with a fresh, context-less read-only subagent

Resolve the review backend in order: explicit user override, `.agents/review-backend.md`, `~/.agents/review-backend.md`, or native read-only subagents only when no readable config exists. When a config file is readable, use its YAML fields (`runner`, `verifier_model`) if present, or follow its prose dispatch instructions as written. If a configured runner or model is unavailable, stop and report the error rather than falling back silently. Dispatch one **fresh read-only validator subagent** with zero prior implementation history so it neither defends earlier edits nor accepts reviewer claims uncritically.

Pass the findings, base ref, standards files, and spec/issue in full, and require it to stay strictly read-only, read full surrounding files (not isolated hunks), reproduce testable claims with real commands (tests, lint, typecheck, build), and return per finding:

- **`finding id`** and **`verdict`** (`valid`, `partly`, or `invalid`)
- **`file:line` + command evidence**
- **`smallest compliant fix`** (for `valid` or `partly`, aligned with repo standards)

_Done when:_ every finding has a verdict (`valid`, `partly`, or `invalid`), `file:line` evidence, and command reproduction where applicable.

## 3. Check the evidence in the main session

A subagent's verdict is evidence, not truth. Read the cited `file:line` locations directly and verify each verdict against repo standards and the originating spec before editing.

_Done when:_ every finding's final disposition is confirmed directly against the source.

## 4. Implement validated fixes in a separate context

Apply the minimal fix for each `valid` finding (and the valid part of each `partly` finding) in the main session or a fresh implementer context—separate from the validator. Fix the code while keeping every lint rule, test assertion, threshold, and baseline intact. Run the repo's format, lint, typecheck, and test checks.

_Done when:_ every accepted finding is fixed minimally and all repo verification checks pass.

## 5. Respond with evidence (never merge)

For PR reviews, reply concisely to each thread: reference the fix for accepted findings, and answer `invalid` findings with concrete `file:line` or command evidence explaining why no change was made. Leave merging to the user.

_Done when:_ every finding is resolved in code or answered with evidence, and all verification checks pass (with a clean working tree when committing fixes on a branch).
