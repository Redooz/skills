---
name: mutation-testing
description: Mutation-test unit tests and triage surviving mutants at public seams. Use after adding or modifying unit tests, when validating unit test quality, or when invoked by `deliver-spec`.
---

# Mutation Testing

Verify that unit tests catch real behavioral regressions by mutating changed code, triaging every surviving mutant at public **seams**, and enforcing the repo's efficacy gate.

## 1. Pin scope, runner, and gate

Resolve the target scope: prefer the branch diff against `<base>` (parent branch or `main`), or specific packages when invoked directly on a slice.

Check `AGENTS.md` / `CLAUDE.md`, `Makefile` / `package.json` / `pyproject.toml`, and repo mutation configs (`.gremlins.yaml`, `stryker.config.*`, `pyproject.toml`) to locate:

- The repo's mutation command (preferred over defaults)
- Excluded paths (generated code, composition roots, integration-tagged tests)
- The minimum efficacy threshold

See [`RUNNERS.md`](RUNNERS.md) for Go (`gremlins`), TypeScript (`stryker`), and Python (`mutmut`) commands and diff flags when the repo does not define its own command.

If the diff touches zero unit-testable code (docs, schemas, config, or generated files only), note the skip and stop. If the configured runner binary is missing, report it clearly rather than guessing a score.

_Done when:_ scope, runner command, and efficacy gate are pinned (or a skip/missing-runner stop is recorded).

## 2. Run the mutation suite

Execute the diff-scoped (or package-scoped) mutation command against fast unit tests only. Capture exact `killed`, `lived`, and `efficacy %` counts plus every surviving mutant's `file:line` and mutation type.

_Done when:_ exact killed, lived, and efficacy counts and every surviving mutant's location and type are captured.

## 3. Classify every survivor

Read full surrounding code for each surviving mutant and assign exactly one disposition:

| Disposition | Meaning | Required action |
| --- | --- | --- |
| **Test gap** | Mutant changes observable behavior at a public **seam** that tests miss | Add or sharpen a behavioral unit test at the public **seam** (following `tdd`) that goes **red** on the mutant |
| **Dead code** | Unreachable branch, redundant check, or unused defensive guard | Simplify or remove the dead code |
| **Equivalent mutant** | Syntactically different, behaviorally identical | Record `file:line` and reason in the report; leave source files unchanged |

_Done when:_ every surviving mutant has one disposition and a concrete reason.

## 4. Close test gaps and remove dead code

Implement behavioral tests at public **seams** for every **Test gap** (following `tdd`—independent expected values, zero internal coupling) and simplify every **Dead code** branch.

Keep every configured threshold and mutator intact; raise test quality or remove dead code rather than lowering the gate. Run the repo's full unit test and lint checks after edits.

_Done when:_ every **Test gap** has a public-seam test, every **Dead code** branch is simplified or removed, and unit tests and lint pass.

## 5. Re-run and report evidence

Re-run the same mutation command on the same scope.

Report plainly:

- **Command & scope:** exact command run and diff base / packages
- **Score:** `killed`, `lived`, and `efficacy %` against the threshold
- **Changes:** tests added/sharpened and dead code removed
- **Equivalent mutants:** `file:line` and brief reason for any documented equivalents

If the score remains below the threshold after every **Test gap** and **Dead code** mutant is resolved (for example, due to equivalent mutants), stop and escalate the remaining list to the user rather than lowering the threshold.

_Done when:_ the re-run passes the gate (or remaining equivalent mutants blocking the gate are escalated to the user) and the evidence summary is reported.
