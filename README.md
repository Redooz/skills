# Redooz Agent Skills

Repo-agnostic skills for coding agents, split into installable groups: an **extension pack for [`mattpocock/skills`](https://github.com/mattpocock/skills)** (`engineering/`), **standalone AI evaluation & reliability skills** (`ai-evals/`), and **design-system authoring** (`design/`).

## Install

Install all skills globally:

```bash
npx skills add Redooz/skills -g
```

Install a single group:

```bash
# Engineering & Code Review (mattpocock/skills extension)
npx skills add Redooz/skills/engineering -g

# AI Evals & Reliability (standalone)
npx skills add Redooz/skills/ai-evals -g

# Design & Visual Systems (standalone)
npx skills add Redooz/skills/design -g
```

Install a single skill:

```bash
npx skills add Redooz/skills --skill local-review -g
```

### Companion setup (`mattpocock/skills`)

The **Engineering & Code Review** skills work standalone (degrading cleanly when optional docs/skills are absent), and are built to extend [`mattpocock/skills`](https://github.com/mattpocock/skills). For the complete workflow (`deliver-spec` composing `tdd`, `codebase-design`, and `pr`, plus repo conventions in `docs/agents/`), also install the companion skills and run `/setup-matt-pocock-skills` followed by `/setup-redoz-skills` once per repo:

```bash
npx skills add mattpocock/skills -g --skill setup-matt-pocock-skills tdd codebase-design code-review pr
```

The **AI Evals & Reliability** (`ai-evals/`) and **Design & Visual Systems** (`design/`) skills are completely standalone.

## Included Skills

### Engineering & Code Review (`engineering/` — extension to `mattpocock/skills`)

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`setup-redoz-skills`](./engineering/setup-redoz-skills/SKILL.md) | User-invoked (`/setup-redoz-skills`) | Configure a repository (`REVIEW.md`, `.agents/review-backend.md` or `~/.agents/review-backend.md`, mutation testing config, `AGENTS.md` conventions) and verify companion prerequisites. |
| [`deliver-spec`](./engineering/deliver-spec/SKILL.md) | User-invoked (`/deliver-spec`) | Deliver a spec as stacked PRs (one PR per deliverable), composing TDD, mutation testing, clean coordinators, local multi-agent review, and PR drafting with human approval between layers. |
| [`mutation-testing`](./engineering/mutation-testing/SKILL.md) | Model- or user-invoked | Mutation-test unit tests (`gremlins`, `stryker`, `mutmut`), triage surviving mutants at public seams (`Test gap`, `Dead code`, `Equivalent mutant`), and enforce efficacy thresholds. |
| [`local-review`](./engineering/local-review/SKILL.md) | Model- or user-invoked | Local multi-agent code review with configurable `N` parallel fresh-context reviewers, an independent verifier pass to drop false positives, and a 3-round diff-only convergence loop. |
| [`validate-review`](./engineering/validate-review/SKILL.md) | Model- or user-invoked | Verify PR or code-review findings in a fresh context-less read-only subagent (`valid` / `partly` / `invalid`) before fixing in a separate context and replying with evidence. |
| [`clean-coordinator`](./engineering/clean-coordinator/SKILL.md) | Model- or user-invoked | Structure or refactor orchestration entrypoints (`execute`, `apply`, handlers) so they read on one screen as named domain steps. |
| [`delete-comment`](./engineering/delete-comment/SKILL.md) | Model- or user-invoked | Audit, classify, and eliminate code comments (tautologies, stale notes, excuses, and decision records) across target files while preserving knowledge in issues or ADRs. |

### AI Evals & Reliability (`ai-evals/` — standalone)

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`eval-diagnosis`](./ai-evals/eval-diagnosis/SKILL.md) | Model- or user-invoked | Trace-based error analysis (Three Gulfs, open/axial coding, saturation, evaluator design, analyse-measure-improve loop) before changing prompts or architecture. |
| [`grader-calibration`](./ai-evals/grader-calibration/SKILL.md) | Model- or user-invoked | Choose, tune, and validate semantic grader thresholds against human labels with cost-of-error, precision/recall minimums, k-fold selection, and holdout verification. |
| [`pass-k-reliability`](./ai-evals/pass-k-reliability/SKILL.md) | Model- or user-invoked | Measure and report repeated-trial reliability with `pass^k` alongside `pass^1` per task and segment. |

### Design & Visual Systems (`design/` — standalone)

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`design-system`](./design/design-system/SKILL.md) | Model- or user-invoked | Author or update a spec-compliant `DESIGN.md` from a moodboard folder, visual references, or codebase styles and validate with `@google/design.md`. |

## Optional Review Backend

`local-review` and `validate-review` default to the active harness's native read-only subagents and stay completely harness-agnostic. To route reviewers and verifiers through a specific runner, model, or built-in review command without modifying the skills, create `.agents/review-backend.md` (repo-local, takes precedence and works in harnesses that sandbox `~/`) or `~/.agents/review-backend.md` (machine-local). Run `/setup-redoz-skills` to audit and configure these files for a repository.

## License

[MIT](./LICENSE)
