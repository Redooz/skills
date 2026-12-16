---
name: setup-redoz-skills
description: Configure a repository (and optional review backend) for Redooz's engineering skills—REVIEW.md, review-backend.md, mutation testing config, AGENTS.md/CLAUDE.md conventions, and companion docs/agents/ prerequisites.
disable-model-invocation: true
---

# Setup Redoz Skills

Configure a repository (and optional review backend) for Redooz's engineering skills (`deliver-spec`, `local-review`, `validate-review`, `mutation-testing`, `clean-coordinator`, `delete-comment`) idempotently—inspect existing setup first, ask only for unsettled choices, and write only what is needed.

## 1. Audit existing repo and machine configuration

Inspect the repository and local environment before proposing edits:

- **Standards & commands (`CLAUDE.md` / `AGENTS.md`):** which file(s) exist (`CLAUDE.md`, `AGENTS.md`, or both) and whether either is a symlink, verification commands (format, lint, typecheck, unit test, integration test, mutation test), branching/PR workflow, comment policy, and ADR location.
- **Companion `mattpocock/skills` docs:** `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, `docs/agents/domain.md`, `GLOSSARY.md`, `docs/adr/`.
- **Design system:** `DESIGN.md` (and visual reference folders such as `moodboard/`, `references/`, or `inspiration/` when `DESIGN.md` is absent).
- **Review config:**
  - `REVIEW.md` (repo-owned rules for `local-review`: failure modes, skip paths, nit cap, high-risk paths)
  - `.agents/review-backend.md` (repo-local) and `~/.agents/review-backend.md` (machine-local; note whether the active harness sandboxes `~/.agents/`)
- **Mutation testing config & toolchain:**
  - Build/task files: `Makefile`, `package.json`, `pyproject.toml`, `go.mod`, `mise.toml`
  - Existing mutation configs: `.gremlins.yaml` (Go), `stryker.config.*` (TS/JS), `[tool.mutmut]` in `pyproject.toml` (Python)
  - Installed binaries: `gremlins`, `stryker`, `mutmut`, `gh` / `glab`
- **Comment policy & linters:** `.golangci.yml`, `ruff`, `eslint.*`, or any comment-ratchet manifest/script.

Report a short status summary (**Configured / Partial / Missing / Sandboxed**) for each item before making changes.

_Done when:_ all existing configs, companion docs, and toolchain runners are inventoried.

## 2. Confirm missing configuration choices

Skip anything already settled by Step 1. For remaining decisions, lead each item with the recommended default so the user can accept quickly (using structured multi-choice questions if supported, otherwise one concise prompt):

1. **Companion docs (`docs/agents/*`):** If `docs/agents/issue-tracker.md` or `docs/agents/domain.md` are missing, ask whether to run `/setup-matt-pocock-skills` first (recommended) or create minimal `docs/agents/issue-tracker.md` + `docs/adr/` defaults now.
2. **`REVIEW.md` rules:** Confirm generated/vendor skip paths, max `Nit` cap per round (default `3`), and high-risk paths (e.g., auth, billing, migrations, CI) that keep full reviewer coverage on fix passes.
3. **Review backend (`review-backend.md`):** Confirm whether to:
   - Keep native read-only subagents only (recommended default—no file needed)
   - Create repo-local `.agents/review-backend.md` (readable even when `~/.agents/` is sandboxed; confirm whether to commit or `.gitignore`)
   - Create machine-local `~/.agents/review-backend.md` (or both), along with `runner`, `reviewer_model`, `verifier_model`, and optional `reviewer_1_command`
4. **Mutation testing:** For each detected language with unit tests, confirm efficacy threshold (default `80%`), exclusions (generated code, entrypoints/`cmd/*`, integration tests), and whether to expose a canonical command in `Makefile` / `package.json`.
5. **Repo instructions (`CLAUDE.md` / `AGENTS.md`):** Confirm adding/updating verification commands, stacked-PR / never-merge rules, and `delete-comment` + `docs/adr/` policy. If neither exists, ask which one to create; if both exist as separate non-symlink files, ask whether to consolidate into one (recommended) or keep both and mirror updates.
6. **Design system (`DESIGN.md`):** When `DESIGN.md` exists, confirm adding a `@DESIGN.md` pointer and `REVIEW.md` drift check. When a visual reference folder (`moodboard/`, etc.) exists without `DESIGN.md`, offer to run `design-system` first (or skip for non-UI repos).

_Done when:_ every unsettled configuration choice is confirmed with the user.

## 3. Configure `REVIEW.md` and `review-backend.md`

- **`REVIEW.md`:** Seed from [`REVIEW-TEMPLATE.md`](REVIEW-TEMPLATE.md) (or append missing sections in-place without overwriting existing rules). Include `DESIGN.md` token/guardrail drift under **What Failure Looks Like** when `DESIGN.md` exists.
- **`review-backend.md`** (only when opting out of native-only defaults): Seed new configs from [`REVIEW-BACKEND-TEMPLATE.md`](REVIEW-BACKEND-TEMPLATE.md) so `local-review` and `validate-review` read a consistent schema (keep existing valid prose configs as-is unless the user chooses to migrate them).
  - Write `.agents/review-backend.md` if chosen (and add it to `.gitignore` if personal-only).
  - Write `~/.agents/review-backend.md` if chosen and writable; if the harness sandboxes `~/.agents/`, print the exact YAML/Markdown block for the user to save locally and configure `.agents/review-backend.md` if they want this harness to read it.

_Done when:_ `REVIEW.md` and any chosen `review-backend.md` files are written cleanly.

## 4. Configure mutation testing, companion defaults, and repo instructions

- **Mutation testing** (following [`mutation-testing/RUNNERS.md`](../mutation-testing/RUNNERS.md)):
  - **Go:** create/update `.gremlins.yaml` (`unleash.threshold.efficacy`, `integration: false`, `exclude-files` for generated code, `cmd/.*`, and integration test packages).
  - **TypeScript / JavaScript:** create/update `stryker.config.*` (`thresholds.break`, `mutate` globs excluding tests/generated output).
  - **Python:** create/update `[tool.mutmut]` in `pyproject.toml`.
  - Wire the canonical mutation command in `Makefile` / `package.json` if used by the repo.
- **Repo instructions (`CLAUDE.md` / `AGENTS.md`):**
  - If only one exists (or one symlinks to the other), edit that file (following symlinks) without creating the other. If neither exists, create the file chosen in Step 2. If both exist as separate files, follow the user's Step 2 choice (consolidate cleanly without losing rules, or mirror updates to both so neither goes stale). Update sections in-place without clobbering user edits.
  - Document exact `format`, `lint`, `typecheck`, `test`, and `test-mutation` commands, branching/merge conventions, `@DESIGN.md` pointer when `DESIGN.md` exists, and (if enabled) `delete-comment` + `docs/adr/` rules.
- **Minimal companion fallback:** Only if the user declined `/setup-matt-pocock-skills`, create a minimal `docs/agents/issue-tracker.md` for their tracker (`gh` or `glab`) and `docs/adr/` if needed by `delete-comment`.

_Done when:_ mutation config, verification commands, and repo instructions are in place without clobbering existing content.

## 5. Verify setup and report

Run non-destructive validation checks:

1. Confirm configured CLI tools (`gh` / `glab`, lint, test, and mutation runner `--version` or dry-run) are available; if a runner is missing from `PATH`, report the exact install step (`mise.toml`, `npm`, `uv`, etc.).
2. Run the repo's fast lint and unit test checks to verify config changes did not break anything.
3. Summarize every file created or updated, any items intentionally skipped, and any manual step needed outside a harness sandbox.

_Done when:_ checks pass and the final configuration summary is reported.
