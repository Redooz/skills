# Skill Security Boundaries: Repo-Scoped Setup and No Runtime Package Fetches

New and updated skills in this repository—starting with `setup-redoz-skills` and `design-system`—keep setup strictly inside the target repository (never inspecting or writing `~/` or probing harness sandbox boundaries) and avoid package runners that auto-download unpinned packages at runtime (such as `npx --yes`). Both patterns triggered Snyk Agent Scan `CRITICAL E004` failures on `skills.sh`—in `setup-redoz-skills` for probing/working around `~/.agents/` sandboxes, and in `design-system` for unpinned `npx --yes @google/design.md` execution labeled as an "official validator".

## Considered Options

- **Keep `~/.agents/` writes in `setup-redoz-skills` and only reword sandbox handling:** Rejected because writing persistent agent-routing config outside the repository still carries `E004`/`W013` risk under recall-first scanners.
- **Pin `npx @google/design.md@<version>` without `--yes`:** Rejected because `npx` still fetches remote packages at runtime (and in npm 7+ non-TTY/CI shells silently auto-installs with only a warning) and requires continuous version bumps for an early `0.x` package.
- **Drop `~/.agents/review-backend.md` from `local-review` and `validate-review` too:** Deferred to keep existing user-managed machine-local defaults working while focusing changes on skills with active Snyk findings.

## Consequences

- `setup-redoz-skills` and its template configure only repo-local `.agents/review-backend.md`; users who want a machine-local `~/.agents/review-backend.md` fallback for `local-review` and `validate-review` create and manage that file themselves.
- `design-system` validates `DESIGN.md` directly against `FORMAT.md` by default and invokes the resolved local `designmd` binary directly (`designmd` on `PATH` or `<project-root>/node_modules/.bin/designmd`) only when already installed, with no `npx` package fetch.
- Future skills must avoid probing harness boundaries, writing outside the active repository, or invoking auto-downloading package runners (`npx --yes`, `uvx`, `curl | sh`) without explicit local installation.
