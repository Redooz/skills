---
name: delete-comment
description: Audit, classify, and eliminate code comments (tautologies, stale notes, excuses, and decision records) across target files while preserving engineering value in issues or ADRs. Use when cleaning up comments in a diff or slice, or satisfying a no-comments lint rule or ratchet.
---

# Delete Comment Workflow

Audit comments in the target slice, preserve any real engineering value in issues or ADRs, and remove the inline comments cleanly.

## 1. Scope the slice and read repo conventions

Identify the target files from the user's request, the current diff, or the repository's comment-ratchet manifest if one exists. Check `CLAUDE.md` / `AGENTS.md`, `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, and linter/formatter configs to discover:

- Where follow-up issues are filed
- Where ADRs live (typically `docs/adr/`) and any repo-specific ADR sync rules
- Whether a no-comments lint rule, comment-ratchet script, or public API docstring rule (e.g., `revive`, `ruff`, `jsdoc`) is configured

_Done when:_ target files and repo conventions (tracker, ADR path, lint/docstring/ratchet rules) are identified.

## 2. Classify every comment

Read every comment in the target files in context. First apply the **Keep** boundary rules below; assign every remaining delete-eligible comment exactly one delete category:

| Category | Definition | Required action |
| --- | --- | --- |
| **Tautology** | Repeats what is already visible from types, names, or control flow | Delete |
| **Stale** | References outdated milestones, old schemas, draft notes, or deleted code | Delete |
| **Excuse** | Justifies a hack, silent `catch`, unsafe cast, or workaround | Delete and file an issue to fix the underlying hack |
| **Decision Record** | Documents a non-obvious architectural, security, privacy, concurrency, or domain invariant | Delete and record the decision as an ADR |

**Keep** boundary rules (exempt from deletion unless overridden):

- **Machine directives:** Mark required directives (`SPDX-License-Identifier`, `//go:embed`, `#!/usr/bin/env`, compiler/formatter pragmas) as **Keep** unless the repo's lint rules ban them or the user asks to remove them. Classify any lint/type-suppression directive masking a hack as an **Excuse**.
- **Public API doc comments:** Mark exported doc comments (Go exported-symbol comments, public JSDoc/TSDoc, Python public docstrings) as **Keep** when the repo's linter or public API contract requires them; classify and delete them when the repo enforces a strict zero-comments rule or the user explicitly asks to remove docstrings too.

_Done when:_ every comment in the target files is either marked **Keep** under the boundary rules or assigned one delete category.

## 3. Preserve knowledge before deleting

- **Excuses:** File each underlying fix in the project's issue tracker (following `docs/agents/issue-tracker.md` if present, or the repo's configured tracker) naming the exact file, symbol, and hack. If the repo has no configured tracker, collect the excuses in a concise follow-up list for the user.
- **Decision Records:** Record each non-obvious invariant in `docs/adr/` (or the ADR location documented in `docs/agents/domain.md` / repo instructions), matching the repo's existing ADR numbering and format (or starting at `docs/adr/0001-<topic>.md` when none exists). Follow any extra ADR sync rules defined by the repo.

_Done when:_ every Excuse is tracked and every Decision Record is preserved in an ADR.

## 4. Remove comments and update any ratchet

Remove every delete-categorized comment from the target files. Keep edited blocks syntactically valid and lint-clean (e.g., use `continue` in an empty JS/TS drain loop, `pass` in an empty Python block, or simplify dead empty blocks). If the repo uses a comment-ratchet script, run it to lower the cap.

_Done when:_ zero delete-categorized comments remain in the target files and any ratchet is updated downward.

## 5. Verify

Run the repository's configured verification checks (format, lint, comment-ratchet check if present, typecheck, and relevant tests), discovered from the repo's scripts/config (`package.json`, `pyproject.toml`, `Makefile`, or CI config).

_Done when:_ all relevant checks pass.
