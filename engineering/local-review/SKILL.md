---
name: local-review
description: Run a local multi-agent code review with a configurable number of parallel fresh-context reviewers, an independent verifier pass to drop false positives, and a capped diff-only fix-and-converge loop. Use when reviewing a branch or diff locally before opening or updating a PR.
---

# Local Multi-Agent Code Review

Catch real bugs locally before human review using parallel fresh-context reviewers, an independent verifier pass that filters out false positives and style noise, and a capped convergence loop.

## 1. Pin scope, context, backend, and reviewer count (`N`)

Resolve the base ref (`main`, stacked parent branch, commit SHA, or merge-base), record the reviewed snapshot (`HEAD` commit, or working-tree state if uncommitted), and confirm the diff (`git diff --merge-base <base>` plus untracked files `git ls-files --others --exclude-standard`) is non-empty.

Load available review context (proceed silently when absent):

- `CLAUDE.md` or `AGENTS.md` (conventions, invariants, verification commands)
- `REVIEW.md` (repo-owned rules: failure modes, skip paths, high-risk paths, nit cap)
- Originating spec or ticket (via `docs/agents/issue-tracker.md` or caller-provided path)
- **Review backend:** check `.agents/review-backend.md`, then `~/.agents/review-backend.md` (explicit user override wins). When readable, use its YAML fields (`runner`, `reviewer_model`, `verifier_model`, `reviewer_1_command`) if present, or follow its prose dispatch instructions as written. Default to the active harness's native read-only subagents only when no readable config exists. If a configured runner, model, or command is unavailable, stop and report the error rather than falling back silently.

Set reviewer count **`N`**: use the caller-supplied count, or ask once (Quick = `1–2`, Standard = `3`, Deep = `5`, or custom `N`) scaled to change risk.

_Done when:_ base ref resolves with a non-empty diff, available context and review backend are resolved, and `N` is chosen.

## 2. Hunt bugs in parallel (`N` fresh read-only reviewers)

Dispatch **`N` read-only subagents in parallel** through the resolved review backend, each in a fresh context window with zero prior implementation history (honor `reviewer_1_command` for Reviewer 1 when configured). Pass every reviewer the base ref, diff commands, standards files, spec/ticket, and `REVIEW.md` rules + skip paths in full (fresh subagents have no access to main context). Assign distinct lenses so coverage widens:

- **Reviewer 1 — Correctness & Spec:** logic bugs, edge cases, regressions, missing or drifted spec requirements, `AGENTS.md` / `REVIEW.md` violations
- **Reviewer 2 — Security & Failure Modes:** auth/tenant isolation, secrets/token leakage, input validation, error handling, partial failures, rollback/idempotency
- **Reviewer 3 — Design & State:** concurrency/race hazards, state invariants, module depth/seams (`codebase-design`), coordinator clarity (`clean-coordinator`), diff simplification
- **Reviewers 4+:** split remaining focus across **Tests & Verification** (missing boundary/failure tests, brittle mocks), **Adversarial Edge Cases**, or distinct subsystem/file slices

Require every reviewer to stay strictly read-only, read full surrounding files (not isolated hunks), skip `REVIEW.md` skip paths and tooling-enforced style nits, and return either `ZERO FINDINGS` or a list where each item has: `file:line`, `bug class`, `concrete failure path`, and `evidence`.

_Done when:_ all `N` reviewers return their candidate findings (or `ZERO FINDINGS`).

## 3. Independently verify and filter findings

If all reviewers returned `ZERO FINDINGS`, proceed directly to Step 5.

Deduplicate overlapping candidates, then dispatch one **fresh, context-less read-only verifier subagent** (separate from every hunter and the implementer) through the resolved review backend (`verifier_model` when configured). Require it to:

- Read the cited `file:line` and full surrounding code
- Reproduce testable claims with real commands (tests, lint, typecheck, build)
- Return per candidate: **`verdict`** (`Important`, `Nit`, `Pre-existing`, or `Dropped`), `file:line`, reproduction/evidence, every instance of the **bug class**, and (for `Important` / `Nit`) the smallest compliant fix
- Tag real bugs, security/data flaws, broken invariants, or spec/standards breaches as **`Important`**; genuine small clarity wins (capped per `REVIEW.md`) as **`Nit`**; real defects untouched by this diff as **`Pre-existing`**; and false positives, speculation, or tooling-enforced style as **`Dropped`**

In the main session, read the cited `file:line` locations directly before acting—a subagent's verdict is evidence, not truth.

_Done when:_ every candidate is dropped with a reason or verified (`Important`, `Nit`, or `Pre-existing`) with confirmed `file:line` evidence.

## 4. Fix and converge (hard cap: 3 rounds)

Maintain a **seen-findings ledger** (`file:line` + bug class + fixed/dismissed reason) across rounds so previously answered or pre-existing items do not repeat.

- If zero unresolved `Important` findings remain (and chosen `Nit`s are addressed), proceed to Step 5.
- Apply minimal fixes covering the entire bug class in a **separate implementer context** (main session or fresh implementer subagent—separate from the verifier). Fix the code while keeping every lint rule, test assertion, threshold, and baseline intact.
- Run the repo's full verification suite (format, lint, typecheck, tests).
- **Re-review (Round 2+):**
  - Commit accepted fixes on a branch (or diff against the pre-fix snapshot plus any new untracked files when reviewing an uncommitted tree) before dispatching Round 2+ so the fix diff is never empty.
  - Review **diff-only** (`git diff <prev-round-head>..HEAD`, or the Round `k-1` → Round `k` fix patch + untracked files when uncommitted) and pass the seen-findings ledger.
  - Use `min(N, 2)` reviewers on fix-diff passes unless the fix touched high-risk paths (`REVIEW.md` high-risk paths, auth, billing, security, migrations, CI).
  - **Stop at Round 3:** if unresolved `Important` findings remain after 3 rounds, stop and ask the user to reconsider the design rather than churning.

_Done when:_ a round finishes with zero new verified `Important` findings and green checks, or Round 3 triggers a human stop.

## 5. Present the evidence summary

Report plainly (starting with counts) and leave merging to the user:

- **Convergence:** rounds run (`k/3`), reviewer count `N`, and status (`clean` or `stopped at round cap`)
- **Findings:** counts by `Important`, `Nit`, and `Pre-existing`; what was fixed (commits/files) and what was dismissed or deferred with evidence
- **Verification:** exact commands run and their results
- **Risky paths:** flag sensitive domains touched by the diff (auth, billing/credits, secrets, migrations, CI/CD) for human scrutiny
- **`REVIEW.md` candidate (optional):** if a recurring repo-specific failure mode surfaced, suggest one concrete rule for `REVIEW.md` without editing it unasked

_Done when:_ the evidence summary is reported and all verification checks pass on the final state (with a clean working tree when reviewing committed branch changes, or edits left uncommitted when reviewing an uncommitted tree).
