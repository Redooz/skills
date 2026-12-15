# Redooz Agent Skills

Repo-agnostic skills for coding agents: an **extension pack for [`mattpocock/skills`](https://github.com/mattpocock/skills)** (stacked-PR delivery, mutation testing, local multi-agent code review, independent finding validation, coordinator refactoring, and comment elimination) plus **standalone AI evaluation & reliability skills**.

## Install

Install all skills globally:

```bash
npx skills add Redooz/skills -g
```

Install a single skill:

```bash
npx skills add Redooz/skills --skill local-review
```

### Companion setup (`mattpocock/skills`)

The **Engineering & Code Review** skills work standalone (degrading cleanly when optional docs/skills are absent), and are built to extend [`mattpocock/skills`](https://github.com/mattpocock/skills). For the complete workflow (`deliver-spec` composing `tdd`, `codebase-design`, and `pr`, plus repo conventions in `docs/agents/`), also install the companion skills and run `/setup-matt-pocock-skills` followed by `/setup-redoz-skills` once per repo:

```bash
npx skills add mattpocock/skills -g --skill setup-matt-pocock-skills tdd codebase-design code-review pr
```

The **AI Evals & Reliability** skills (`eval-diagnosis`, `grader-calibration`, `pass-k-reliability`) are completely standalone.

## Included Skills

### Engineering & Code Review *(extension to `mattpocock/skills`)*

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`setup-redoz-skills`](./skills/setup-redoz-skills/SKILL.md) | User-invoked (`/setup-redoz-skills`) | Configure a repository (`REVIEW.md`, `.agents/review-backend.md` or `~/.agents/review-backend.md`, mutation testing config, `AGENTS.md` conventions) and verify companion prerequisites. |
| [`deliver-spec`](./skills/deliver-spec/SKILL.md) | User-invoked (`/deliver-spec`) | Deliver a spec as stacked PRs (one PR per deliverable), composing TDD, mutation testing, clean coordinators, local multi-agent review, and PR drafting with human approval between layers. |
| [`mutation-testing`](./skills/mutation-testing/SKILL.md) | Model- or user-invoked | Mutation-test unit tests (`gremlins`, `stryker`, `mutmut`), triage surviving mutants at public seams (`Test gap`, `Dead code`, `Equivalent mutant`), and enforce efficacy thresholds. |
| [`local-review`](./skills/local-review/SKILL.md) | Model- or user-invoked | Local multi-agent code review with configurable `N` parallel fresh-context reviewers, an independent verifier pass to drop false positives, and a 3-round diff-only convergence loop. |
| [`validate-review`](./skills/validate-review/SKILL.md) | Model- or user-invoked | Verify PR or code-review findings in a fresh context-less read-only subagent (`valid` / `partly` / `invalid`) before fixing in a separate context and replying with evidence. |
| [`clean-coordinator`](./skills/clean-coordinator/SKILL.md) | Model- or user-invoked | Structure or refactor orchestration entrypoints (`execute`, `apply`, handlers) so they read on one screen as named domain steps. |
| [`delete-comment`](./skills/delete-comment/SKILL.md) | Model- or user-invoked | Audit, classify, and eliminate code comments (tautologies, stale notes, excuses, and decision records) across target files while preserving knowledge in issues or ADRs. |

### AI Evals & Reliability *(standalone)*

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`eval-diagnosis`](./skills/eval-diagnosis/SKILL.md) | Model- or user-invoked | Trace-based error analysis (Three Gulfs, open/axial coding, saturation, evaluator design, analyse-measure-improve loop) before changing prompts or architecture. |
| [`grader-calibration`](./skills/grader-calibration/SKILL.md) | Model- or user-invoked | Choose, tune, and validate semantic grader thresholds against human labels with cost-of-error, precision/recall minimums, k-fold selection, and holdout verification. |
| [`pass-k-reliability`](./skills/pass-k-reliability/SKILL.md) | Model- or user-invoked | Measure and report repeated-trial reliability with `pass^k` alongside `pass^1` per task and segment. |

## Optional Review Backend

`local-review` and `validate-review` default to the active harness's native read-only subagents and stay completely harness-agnostic. To route reviewers and verifiers through a specific runner, model, or built-in review command without modifying the skills, create `.agents/review-backend.md` (repo-local, takes precedence and works in harnesses that sandbox `~/`) or `~/.agents/review-backend.md` (machine-local). Run `/setup-redoz-skills` to audit and configure these files for a repository.

## License

[MIT](./LICENSE)
