# Mutation Testing Runners

Reference for language-specific mutation runners when the repo does not define a wrapper command in `AGENTS.md`, `Makefile`, or package scripts.

## Go (`gremlins`)

- **Diff-scoped (preferred for PRs/branches):** `gremlins unleash --diff <base> --threshold-efficacy <pct>`
- **Package-scoped:** `gremlins unleash --threshold-efficacy <pct> ./internal/...`
- **Config:** `.gremlins.yaml` under `unleash:` (`diff`, `threshold.efficacy`, exclusions). Exclude generated code (e.g., `sqlc` output), `cmd/*` composition roots, and `//go:build integration` files so runs stay fast on pure unit tests.
- **Exit status:** exit code `10` signals efficacy below `--threshold-efficacy`.

## TypeScript / JavaScript (`stryker`)

- **Incremental / scoped:** `npx stryker run --incremental` or `npx stryker run --mutate "<changed-file-globs>"`
- **Config:** `stryker.config.*` (`thresholds.break` enforces the minimum mutation score).

## Python (`mutmut`)

- **Scoped:** `mutmut run --paths-to-mutate <changed-paths>`, then inspect survivors with `mutmut results` and `mutmut show <id>`.
- **Config:** `pyproject.toml` under `[tool.mutmut]`.

## Missing runner

If the detected runner binary is unavailable in `PATH`, report the missing tool and how to install it without fabricating mutation counts or skipping silently.
