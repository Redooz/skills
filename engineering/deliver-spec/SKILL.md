---
name: deliver-spec
description: Deliver a spec as a stacked set of PRs (one PR per deliverable), composing TDD, mutation testing, clean coordinators, local multi-agent review, and PR drafting with human approval between layers.
disable-model-invocation: true
---

# Deliver Spec (Stacked PRs)

Deliver an entire spec as one **stack of PRs**—one focused deliverable per branch and PR—using local multi-agent review before every PR and stopping for explicit human approval between layers.

Read `AGENTS.md` / `CLAUDE.md` and `docs/agents/issue-tracker.md` (if present) first to follow the repo's tracker, branching, and verification conventions. Use plain `git` + stacked base PRs by default (`gh pr create --base <parent>` / `glab mr create --target-branch <parent>`); use a dedicated stack CLI (`gh stack`, `gt`, `jj`) only when the repo already configures it.

## 1. Plan the deliverable stack and reviewer count

Read the spec and its tickets (from the issue tracker or user-provided paths). Order deliverables from foundation to top of stack (`D1` → `D2` → … → `Dk`) respecting all blocking dependencies, and confirm two things with the user before writing code:

- The ordered deliverable stack (one cohesive, reviewable PR per deliverable)
- The default **`local-review` reviewer count `N`** (e.g., Quick = `1–2`, Standard = `3`, Deep = `5`)

_Done when:_ the ordered deliverable stack and reviewer count `N` are confirmed with the user.

## 2. Branch the next deliverable onto its stack parent

- For `D1`, create a feature branch off the repo's default branch (`main` / latest remote default).
- For `D<k>`, create a feature branch off `D<k-1>`'s branch (or its direct dependency branch) using `<type>/<short-slug>`.
- If an earlier PR in the stack received fixes or merged, rebase/restack cleanly onto the updated parent and verify existing tests stay green before implementing.

_Done when:_ checked out on a clean branch directly atop its stack parent.

## 3. Implement the deliverable

Implement only the current deliverable (`D<k>`), delegating hands-on coding to a fresh implementer context when helpful, and composing the model-invoked skills:

- Invoke **`tdd`** to build behavior red-green-refactor at clean seams
- Invoke **`codebase-design`** when creating or reshaping module interfaces and seams
- Invoke **`clean-coordinator`** for any use-case or orchestration entrypoint (`execute`, `apply`, handlers)

Follow every coding standard in `AGENTS.md` / `CLAUDE.md`, run the repo's full verification suite (format, lint, typecheck, tests), and commit cleanly on the deliverable branch.

_Done when:_ the deliverable meets its acceptance criteria, all local verification checks pass, and changes are committed on the branch.

## 4. Run mutation testing

Whenever `D<k>` adds or modifies unit-testable production code or unit tests, invoke **`mutation-testing`** scoped to the diff against `<parent-branch>`. Keep every configured threshold intact and commit any strengthened tests or dead-code simplifications on the branch.

If `D<k>` changes no unit-testable code (for example, docs or schema-only work), note the skip and continue.

_Done when:_ diff-scoped mutation testing meets the repo's gate (or is cleanly skipped for non-unit-testable changes) and updates are committed on the branch.

## 5. Run local multi-agent review

Invoke **`local-review`** against `<parent-branch>` with the chosen **`N`** reviewers. Let it run parallel fresh-context hunters, independent verification, separate-context fixes, and diff-only convergence (capped at 3 rounds).

If `local-review` stops at the 3-round cap with unresolved `Important` findings, pause and surface them to the user before opening a PR. If `local-review` modifies production code or unit tests, re-run `mutation-testing` on the diff before opening the PR.

_Done when:_ `local-review` converges cleanly and verification checks pass on the branch head.

## 6. Open or update the stacked PR (never merge)

Push the deliverable branch and invoke **`pr`** to write the PR body, including:

- Stack position and parent (`Stack: D<k> of D<total>`, base: `<parent-branch>`)
- Ticket / spec references
- Verification commands, `mutation-testing` score (`killed / lived / efficacy %`), `local-review` summary, risk tier, and rollback note

Open (or update) the PR targeting `<parent-branch>`. When external or human review comments arrive later on any PR in the stack, invoke **`validate-review`** to verify, fix minimally, restack downstream branches if needed, and reply with evidence.

_Done when:_ the stacked PR is open/updated against `<parent-branch>` with full verification evidence.

## 7. Stop for explicit human approval

Report the PR link, stack progress (`D<k>` of `D<total>`), `mutation-testing` score, and `local-review` evidence summary, then **stop and wait for explicit user approval** before starting `D<k+1>`.

Leave every merge to the user—approval to begin the next deliverable is never permission to merge.

_Done when:_ the user approves starting the next deliverable (return to Step 2) or all deliverables in the spec are delivered.
