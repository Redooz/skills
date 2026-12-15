---
name: local-review
description: Run a local multi-agent code review with a configurable number of parallel fresh-context reviewers, an independent verifier pass to drop false positives, and a capped diff-only fix-and-converge loop. Use when reviewing a branch or diff locally before opening or updating a PR, or when invoked by `deliver-spec`.
---

# Local Multi-Agent Code Review

Catch real bugs locally before human review using parallel fresh-context reviewers, an independent verifier pass that filters out false positives and style noise, and a capped convergence loop.

## 1. Pin scope, context, and reviewer count (`N`)

Resolve the base ref (`main`, stacked parent branch, commit SHA, or merge-base) and verify the diff (`git diff --merge-base <base>` plus untracked files `git ls-files --others --exclude-standard`) is non-empty.

Load repo review context if present (proceed silently when absent):

- `AGENTS.md` or `CLAUDE.md` (conventions, invariants, verification commands)
- `REVIEW.md` (repo-owned review rules: what failure looks like, paths to skip, nit caps)
- Originating spec or ticket (via `docs/agents/issue-tracker.md` or path passed by the caller)
- Optional review backend config (checked in order: repo-local `.agents/review-backend.md`, then machine-local `~/.agents/review-backend.md`) specifying preferred runner, default model, or built-in base review command; when both are absent or unreadable, use the active harness's native read-only subagents

Set reviewer count **`N`**: use the value supplied by the caller, or ask the user once (Quick = `1–2`, Standard = `3`, Deep = `5`, or any custom `N`) scaled to the change's risk.

_Done when:_ base ref resolves with a non-empty diff, available context files are located, and `N` is chosen.

## 2. Hunt bugs in parallel (`N` fresh read-only reviewers)

Dispatch **`N` read-only subagents in parallel**, each in a fresh context window with no prior implementation history. When a readable `review-backend.md` exists (`.agents/review-backend.md` takes precedence over `~/.agents/review-backend.md`, unless an explicit user override applies), dispatch through that configured backend and honor any base review command it defines for Reviewer 1; otherwise use the active harness's native read-only subagents. Give every reviewer the base ref, diff commands, standards files, optional `REVIEW.md`, and spec/ticket, and assign distinct focus lenses so reviewers widen coverage rather than duplicate each other:

- **Reviewer 1 — Correctness & Spec:** logic bugs, edge cases, regressions, missing or drifted spec requirements, `AGENTS.md` / `REVIEW.md` violations
- **Reviewer 2 — Security & Failure Modes:** auth/tenant isolation, secrets/token leakage, input validation, error handling, partial failures, rollback/idempotency
- **Reviewer 3 — Design & State:** concurrency/race hazards, state invariants, module depth/seams (`codebase-design`), coordinator clarity (`clean-coordinator`), diff simplification
- **Reviewers 4+:** split remaining focus across **Tests & Verification** (missing boundary/failure tests, brittle mocks), **Adversarial Edge Cases**, or distinct subsystem/file slices

Require each reviewer to:

- Read full surrounding files (never judge from a hunk alone) and respect `REVIEW.md` skip paths
- Cite exact `file:line`, explain the concrete failure path, and name the **class of bug** so every instance gets fixed, not one line
- Omit formatting, style-only nits, and anything the repo's linter/typechecker already enforces
- Make zero edits

_Done when:_ all `N` reviewers return their candidate findings (or report zero findings).

## 3. Independently verify and filter findings

If all reviewers returned zero candidates, proceed directly to Step 5.

Deduplicate overlapping candidates, then dispatch a **fresh, context-less read-only verifier subagent** (never one of the hunters or the implementer) through the configured backend in `review-backend.md` (`.agents/review-backend.md`, then `~/.agents/review-backend.md`) if present and readable—otherwise a native read-only subagent—to validate every candidate:

- Read the actual cited `file:line` and surrounding code
- Reproduce testable claims with real commands (tests, lint, typecheck, build)
- Drop false positives, speculative guesses, and style/tooling noise
- Tag every surviving finding as **`Important`** (real bug, security/data flaw, broken invariant, or spec/standards breach), **`Nit`** (genuine small clarity/maintainability win, capped per `REVIEW.md`), or **`Pre-existing`** (real defect in code the diff did not introduce—never blame on the change)
- Rank survivors by severity (`Important` first), list every instance of the **class of bug**, and state the smallest compliant fix

In the main session, read the cited `file:line` locations directly before acting—a subagent's verdict is evidence, not truth.

_Done when:_ every candidate is either dropped with a reason or verified and tagged (`Important`, `Nit`, or `Pre-existing`) with confirmed `file:line` evidence.

## 4. Fix and converge (hard cap: 3 rounds)

Maintain a **seen-findings ledger** (`file:line` + bug class + fixed/dismissed reason) across rounds so previously posted or answered findings are never repeated.

- If zero unresolved `Important` findings remain (and any chosen `Nit`s are addressed), proceed to Step 5.
- Apply minimal fixes for every accepted finding (covering the entire bug class) in a **separate implementer context** (main session or fresh implementer subagent—never the verifier). Keep gates intact: fix the code rather than relaxing a lint rule, test assertion, threshold, or baseline.
- Run the repo's full verification commands (format, lint, typecheck, tests).
- **Re-review (Round 2+):**
  - Review **diff-only** (`git diff <prev-round-head>..HEAD`) and pass the seen-findings ledger so answered/pre-existing items do not re-trigger.
  - Use `min(N, 2)` reviewers on fix-diff passes unless the fix touched high-risk paths (auth, billing/credits, security, migrations, CI).
  - **Stop at Round 3:** if unresolved `Important` findings remain after 3 rounds, stop the loop and ask the user to step back and reconsider the design rather than churning.

_Done when:_ a round finishes with zero new verified `Important` findings and green checks, or Round 3 triggers a human stop.

## 5. Present the evidence summary

Report plainly (starting with counts) and never merge:

- **Convergence:** rounds run (`k/3`), reviewer count `N`, and status (`clean` or `stopped at round cap`)
- **Findings:** counts by `Important`, `Nit`, and `Pre-existing`; what was fixed (commits/files) and what was dismissed or deferred with evidence
- **Verification:** exact commands run and their results
- **Risky paths:** explicitly flag if the diff touches sensitive domains (auth, billing/credits, secrets, schema migrations, CI/CD) for human scrutiny
- **`REVIEW.md` candidate (optional):** if a recurring repo-specific failure mode surfaced, suggest one concrete rule for `REVIEW.md` without editing it unasked

_Done when:_ the evidence summary is reported and the working tree is clean.
