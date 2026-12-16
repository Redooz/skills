---
name: delete-comment
description: Audit, classify, and eliminate code comments (tautologies, stale notes, excuses, and decision records) across target files. Use when invoked as `/delete-comment`, cleaning up comments in a diff or slice, or satisfying a no-comments lint rule or ratchet.
---

# Delete Comment Workflow

Audit comments in the target slice, preserve any real engineering value in issues or ADRs, and remove the inline comments cleanly.

## 1. Scope the slice and read repo conventions

Identify the target files from the user's request, the current diff, or the repository's comment-ratchet manifest if one exists. Check `AGENTS.md` / `CLAUDE.md`, `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, and linter/formatter configs to discover:

- Where follow-up issues are filed
- Where ADRs live (typically `docs/adr/`) and any repo-specific ADR sync rules
- Whether a no-comments lint rule or comment-ratchet script is configured

_Done when:_ target files and repo conventions (tracker, ADR path, lint/ratchet commands) are identified.

## 2. Classify every comment

Read every human-authored comment in the target files in context and assign exactly one category:

| Category | Definition | Required action |
| --- | --- | --- |
| **Tautology** | Repeats what is already visible from types, names, or control flow | Delete |
| **Stale** | References outdated milestones, old schemas, draft notes, or deleted code | Delete |
| **Excuse** | Justifies a hack, silent `catch`, unsafe cast, or workaround | Delete and file an issue to fix the underlying hack |
| **Decision Record** | Documents a non-obvious architectural, security, privacy, concurrency, or domain invariant | Delete and record the decision as an ADR |

Keep required machine directives (e.g., `SPDX-License-Identifier`, `//go:embed`, `#!/usr/bin/env`, or compiler/formatter pragmas) unless the repo's lint rules ban them or the user asks to remove them; treat a lint/type-suppression directive that masks a hack as an **Excuse**.

_Done when:_ every comment in the target files has a category and disposition.

## 3. Preserve knowledge before deleting

- **Excuses:** File each underlying fix in the project's issue tracker (following `docs/agents/issue-tracker.md` if present, or the repo's configured tracker) naming the exact file, symbol, and hack. If the repo has no configured tracker, collect the excuses in a concise follow-up list for the user.
- **Decision Records:** Record each non-obvious invariant in `docs/adr/` (or the ADR location documented in `docs/agents/domain.md` / `AGENTS.md`), matching the repo's existing ADR numbering and format (or starting at `docs/adr/0001-<topic>.md` when none exists). Follow any extra ADR sync rules defined by the repo.

_Done when:_ every Excuse is tracked and every Decision Record is preserved in an ADR.

## 4. Remove comments and update any ratchet

Remove every classified comment from the target files. Keep edited blocks syntactically valid and lint-clean (e.g., use `continue` in an empty JS/TS drain loop, `pass` in an empty Python block, or simplify dead empty blocks). If the repo uses a comment-ratchet script, run it to lower the cap (never raise it).

_Done when:_ zero classified comments remain in the target files and any ratchet is updated downward.

## 5. Verify

Run the repository's configured verification checks (format, lint, comment-ratchet check if present, typecheck, and relevant tests), discovered from the repo's scripts/config (`package.json`, `pyproject.toml`, `Makefile`, or CI config).

_Done when:_ all relevant checks pass.
