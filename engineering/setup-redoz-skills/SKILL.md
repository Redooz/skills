---
name: setup-redoz-skills
description: Configure a repository (and optional review backend) for Redooz's engineering skills—`REVIEW.md`, `review-backend.md`, mutation testing config, `AGENTS.md`/`CLAUDE.md` verification and comment rules, and companion `docs/agents/` prerequisites. Use when the user invokes `/setup-redoz-skills`, `$setup-redoz-skills`, or asks to configure Redooz skills in a repo.
---

# Setup Redoz Skills

Configure a repository (and optional review backend) for Redooz's engineering skills (`deliver-spec`, `local-review`, `validate-review`, `mutation-testing`, `clean-coordinator`, `delete-comment`) idempotently—inspecting existing setup first, asking only for missing choices, and writing only what is needed.

## 1. Audit existing repo and machine configuration

Inspect the repository and local environment before proposing edits:

- **Standards & commands (`AGENTS.md` / `CLAUDE.md`):** verification commands (format, lint, typecheck, unit test, integration test, mutation test), branching/PR workflow, comment policy, and ADR location.
- **Companion `mattpocock/skills` docs:** `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, `docs/agents/domain.md`, `GLOSSARY.md`, `docs/adr/`.
- **Design system:** `DESIGN.md` (and visual reference folders such as `moodboard/`, `references/`, or `inspiration/` when `DESIGN.md` is absent).
- **Review config:**
  - `REVIEW.md` (repo-owned rules for `local-review`: failure modes, skip paths, nit cap, high-risk paths)
  - `.agents/review-backend.md` (repo-local review backend) and `~/.agents/review-backend.md` (machine-local review backend; note whether the active harness blocks reading `~/.agents/`)
- **Mutation testing config & toolchain:**
  - Build/task files: `Makefile`, `package.json`, `pyproject.toml`, `go.mod`, `mise.toml`
  - Existing mutation configs: `.gremlins.yaml` (Go), `stryker.config.*` (TS/JS), `[tool.mutmut]` in `pyproject.toml` (Python)
  - Installed binaries: `gremlins`, `stryker`, `mutmut`, `gh` / `glab`
- **Comment policy & linters:** `.golangci.yml`, `ruff`, `eslint.*`, or any comment-ratchet manifest/script.

Report a short status summary (**Configured / Partial / Missing / Sandboxed**) for each item before making changes.

_Done when:_ all existing configs, companion docs, and toolchain runners are inventoried.

## 2. Confirm missing configuration choices

Ask the user only for decisions that are missing or ambiguous (using structured multi-choice questions if supported, otherwise one concise prompt):

1. **Companion docs (`docs/agents/*`):** If `docs/agents/issue-tracker.md` or `docs/agents/domain.md` are missing, ask whether to run `/setup-matt-pocock-skills` first (recommended) or create minimal `docs/agents/issue-tracker.md` + `docs/adr/` defaults now.
2. **`REVIEW.md` rules:** Confirm generated/vendor skip paths, max `Nit` cap per round (for example, `3` or `5`), and high-risk paths (such as auth, billing/credits, migrations, CI) where `local-review` keeps full reviewer count on fix passes.
3. **Review backend (`review-backend.md`):** Ask whether to:
   - Keep native read-only subagents only (no file needed—default)
   - Create **repo-local** `.agents/review-backend.md` (readable across all harnesses, including those that sandbox `~/.agents/`; confirm whether to commit it or add it to `.gitignore` as a personal override)
   - Create **machine-local** `~/.agents/review-backend.md` (or both), along with preferred runner, reviewer model, verifier model, and optional Reviewer 1 base command
4. **Mutation testing:** For each detected language with unit tests, confirm efficacy threshold (default `80%`), exclusion patterns (generated code, entrypoints/`cmd/*`, integration tests), and whether to expose a canonical command in `Makefile` / `package.json`.
5. **Conventions in `AGENTS.md` / `CLAUDE.md`:** Confirm whether to add or update verification commands, stacked-PR / never-merge rules, and `delete-comment` (no-comments + ADR preservation) policy.
6. **Design system (`DESIGN.md`):** When `DESIGN.md` exists, confirm adding a `@DESIGN.md` pointer in `AGENTS.md` / `CLAUDE.md` and token/guardrail drift checks in `REVIEW.md`. When a visual reference folder (`moodboard/`, etc.) exists without `DESIGN.md`, offer to run `design-system` first (or skip for non-UI repos).

_Done when:_ every missing configuration choice is confirmed with the user.

## 3. Configure `REVIEW.md` and `review-backend.md`

- **`REVIEW.md`** (create, or append missing sections without overwriting existing rules):
  - **What Failure Looks Like:** repo-specific bug classes and invariants to catch (include `DESIGN.md` token and guardrail drift when `DESIGN.md` exists)
  - **Paths to Skip:** generated code, lockfiles, snapshots/fixtures, build artifacts
  - **High-Risk Paths:** paths requiring full reviewer coverage on fix rounds
  - **Nit Policy:** max `Nit` count per review round, excluding style/lint items already enforced by tooling
- **`review-backend.md`** (only when opting out of native-only defaults):
  - Write `.agents/review-backend.md` if chosen (and add `.agents/review-backend.md` to `.gitignore` if the user wants it kept local-only).
  - Write `~/.agents/review-backend.md` if chosen and writable; if the harness sandboxes `~/.agents/`, print the exact Markdown snippet and shell command so the user can create it locally, and ensure `.agents/review-backend.md` is configured if they want this harness to read it.
  - Specify preferred runner/harness, default reviewer model(s), fresh-context verifier model, and optional Reviewer 1 base review command.

_Done when:_ `REVIEW.md` and any chosen `review-backend.md` files are written cleanly.

## 4. Configure mutation testing, companion defaults, and `AGENTS.md`

- **Mutation testing** (following [`mutation-testing/RUNNERS.md`](../mutation-testing/RUNNERS.md)):
  - **Go:** create/update `.gremlins.yaml` (`unleash.threshold.efficacy`, `integration: false`, `exclude-files` for generated `sqlc`/proto files, `cmd/.*`, and integration test packages).
  - **TypeScript / JavaScript:** create/update `stryker.config.*` (`thresholds.break`, `mutate` globs excluding tests/generated output).
  - **Python:** create/update `[tool.mutmut]` in `pyproject.toml`.
  - Wire the canonical mutation command in `Makefile` / `package.json` if used by the repo.
- **`AGENTS.md` / `CLAUDE.md`:** Make surgical additions only—document exact `format`, `lint`, `typecheck`, `test`, and `test-mutation` commands, branching/merge conventions, `@DESIGN.md` pointer when `DESIGN.md` exists, and (if enabled) `delete-comment` + `docs/adr/` rules.
- **Minimal companion fallback:** Only if the user chose not to run `/setup-matt-pocock-skills`, create a minimal `docs/agents/issue-tracker.md` for their tracker (`gh` or `glab`) and `docs/adr/` directory if needed by `delete-comment`.

_Done when:_ mutation config, verification commands, and repo instructions are in place without clobbering existing content.

## 5. Verify setup and report

Run non-destructive validation checks:

1. Confirm configured CLI tools (`gh` / `glab`, lint, test, and mutation runner `--version` or dry-run) are available; if a runner is missing from `PATH`, report the exact install step (`mise.toml`, `npm`, `uv`, etc.).
2. Run the repo's fast lint and unit test checks to verify config changes did not break anything.
3. Summarize every file created or updated, any items intentionally skipped, and any manual step needed outside a harness sandbox.

_Done when:_ checks pass and the final configuration summary is reported.
