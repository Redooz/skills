---
name: pass-k-reliability
description: >
  Measure pass^k reliability across repeated independent trials. Use when choosing how many
  trials or rounds to run, when asked whether an agent works every time, when comparing pass@k
  with pass^k, or when a passing suite or healthy pass^1 still hides user-facing failures.
---

# Report reliability with pass^k

## Definition and formula

`pass^k` is the probability that an agent succeeds on **all** `k` independent trials of the
same task—answering "does this work every time we need it to?" rather than "did it work when
we looked?". `pass^1` is the ordinary per-trial success rate; `pass^k` for `k > 1` is the
reliability bar a user actually experiences.

With `n` independent trials per task and `c` successes (`n ≥ k`), compute per task as the
fraction of `k`-subsets that are all successes:

```
pass^k = C(c, k) / C(n, k)
```

For `k = 1` this collapses to `c/n` (`pass^1`), which is why both are reported together.

Reliability decays exponentially with `k`: at 0.75 per-trial success, `pass^3 ≈ 0.42` (three
trials turn a "mostly works" agent into one that fails most sessions). Plan backwards from the
target using `target^(1/k)`: a 90% chance of 3 clean trials requires per-trial success
`≥ 0.965`, and 10 clean trials require `≥ 0.989`.

## Ceiling and floor: pass@k vs pass^k

- **pass@k (ceiling):** probability that at least one of `k` attempts succeeds—can it do it at
  all if we keep trying? Use where you can sample and pick.
- **pass^k (floor):** probability that every one of `k` attempts succeeds—can we rely on it?

At `k = 3` and 0.75 per-trial success, `pass@3 ≈ 0.98` while `pass^3 ≈ 0.42`—same agent, same
data, opposite headlines.

## Rules (apply every rule on every run)

- **Pre-register `k` and the target before running.** Derive `k` from the user-facing
  consecutive-success requirement (there is no partial credit: 2 of 3 clean fails `k = 3`),
  and keep `k` and the target fixed once results exist—changing `k` after seeing results is
  the same failure as lowering a threshold.
- **Pre-register `n` well above `k` with a brief justification.** Estimates get noisy quickly
  as `k` approaches `n` (maximally noisy at `n = k`); record `n` and why its sampling
  precision supports the decision.
- **Compute `pass^k` per task and report the distribution**—**never aggregate per-trial rates
  across tasks and then exponentiate.** A suite of six tasks at 50%, 100%, 100%, 100%, 100%,
  100% averages 0.917, yet one task in six fails half the time.
- **Report `pass^1` and `pass^k` together per task and per segment** (language, locale, input
  class)—never quote `pass^k` alone. A task at `pass^1 = 0` and a task that flakes half the
  time both drag `pass^k` down, so `pass^1` is required to separate a hard task from an
  unreliable agent.
- **Treat a low `pass^k` beside a healthy `pass^1` as a variance finding, not a quality
  finding.** Inspect nondeterminism (sampling temperature, seeds, tool timing, retries) before
  rewriting prompts. If `eval-diagnosis` is installed, use trace-based error analysis to
  diagnose the failures behind the variance or separate hard tasks from flaky ones.
- **Quote `pass^k` only from a validated grader.** Validate semantic graders against human
  labels before quoting reliability figures—`pass^k` amplifies grader mistakes alongside agent
  consistency. If `grader-calibration` is installed, use it to validate agreement and
  calibrate the threshold first.

## Assumptions and limits

- **Independence.** Trials must be clean and independent. Correlated trials—same seed, warm
  cache, shared module state, or a provider outage across the run—break the assumption and
  usually *inflate* `pass^k`, making environment-wide failures look like task properties
  rather than flakes.
- **Narrow graders.** If only one phrasing counts as success, `pass^k` measures the grader's
  strictness as much as the agent's consistency.
