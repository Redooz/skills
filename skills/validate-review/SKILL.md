---
name: validate-review
description: Independently validate PR or code-review findings with a fresh, context-less read-only subagent before applying fixes or replying on the PR. Use when triaging PR review comments, acting on automated review feedback, or verifying findings from `/code-review`.
---

# Validate Review Findings

Verify every review finding in a fresh read-only context before changing code, implement only validated fixes in a separate context, and answer invalid findings with evidence.

## 1. Gather findings and repo standards

Collect every unresolved review comment or finding (from the PR via the tracker configured in `docs/agents/issue-tracker.md` or from local review output), plus the branch base ref, `AGENTS.md` / `CLAUDE.md`, and the originating spec or issue.

_Done when:_ every finding has an identifier, target location, and claimed defect.

## 2. Validate with a fresh, context-less read-only subagent

Dispatch one read-only subagent with **no prior implementation history** so it neither defends earlier edits nor accepts reviewer claims uncritically. If a readable `review-backend.md` exists (`.agents/review-backend.md` takes precedence over `~/.agents/review-backend.md`, unless the user has overridden it), dispatch the validator through that configured review backend; otherwise use the active harness's native read-only subagent. Give it the findings, base ref, and standards files, and require it to:

- Read the actual cited files and surrounding code (not just the diff hunk)
- Reproduce testable claims with the real command (test, lint, typecheck, build)
- Classify each finding as **`valid`**, **`partly`**, or **`invalid`**, with `file:line` evidence and—for `valid` or `partly`—the smallest fix consistent with repo standards
- Make zero edits and run no write or PR commands

_Done when:_ every finding has a verdict (`valid`, `partly`, or `invalid`), `file:line` evidence, and command reproduction where applicable.

## 3. Check the evidence in the main session

A subagent's verdict is evidence, not truth. Read the cited `file:line` locations yourself and verify each verdict against `AGENTS.md` and the originating spec before editing.

_Done when:_ every finding's final disposition is confirmed directly against the source.

## 4. Implement validated fixes in a separate context

Apply the minimal fix for each `valid` finding (and the valid part of each `partly` finding) in the main session or a separate implementer context—never in the validator context. Keep quality gates intact: fix the code rather than relaxing a lint rule, test assertion, threshold, or baseline to satisfy a comment. Run the repo's format, lint, typecheck, and test checks.

_Done when:_ every accepted finding is fixed minimally and all repo verification checks pass.

## 5. Respond with evidence (never merge)

For PR reviews, reply to each thread concisely: reference the fix for accepted findings, and answer `invalid` findings with concrete `file:line` or command evidence explaining why no change was made. Leave merging to the user.

_Done when:_ every finding is resolved in code or answered with evidence, and the working tree is clean and verified.
