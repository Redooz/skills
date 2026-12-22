---
name: eval-diagnosis
description: >
  Diagnose why an LLM application is failing and tag the gulf (comprehension, specification,
  or generalization) before changing prompts or architecture. Use when a prompt, agent, or
  eval suite regresses or fails intermittently, when deciding what to fix first or where to
  start with evals, or when triaging traces to name failure modes.
---

# Diagnose a failing LLM application

A failing application gives you a symptom. Diagnose the gulf from real traces and name the
observed failure modes before changing a prompt, model, or architecture.

## 1. Tag the gulf

| Gulf | The question it names | What it looks like | First remedy |
| --- | --- | --- | --- |
| **Comprehension** | Do we know what users send, and what the pipeline actually does? | A proof of concept that "kind of works"; nobody can name the failure modes; dashboards show numbers with no story | Error analysis on real traces (Step 2) |
| **Specification** | Does the instruction say what we mean? | Vague or contradictory prompts; the model rambles, guesses, burns tokens | Explicit constraints, positive and negative examples, define ambiguous terms |
| **Generalization** | Does it hold on the long tail, not just our examples? | Works in the demo; fails on a new input distribution, an edge case, an adversarial user | Decomposition, structured output, retrieval, drift monitoring |

Most failures in a new product are comprehension gulfs: inspect real inputs to learn what
"good" means before editing prompts.

Distinguish specification from generalization before choosing a lever—symptoms look alike,
but remedies differ:

- "The prompt never said what 'quick' means" → **specification** (fix the instruction).
- "The prompt is precise, but the task is too broad for one call" → **generalization** (split
  the task, add structure or retrieval, change the architecture).

_Done when:_ each symptom or failure mode is tagged with one gulf (defaulting to
comprehension when traces have not yet been inspected).

## 2. Analyse real traces

Run trace-based error analysis to name every observed failure mode:

1. **Open coding** — read individual traces and write free-form notes on what went wrong, with
   no categories yet.
2. **Axial coding** — group notes into named failure modes with counts and concrete exemplars.
3. **Saturation** — keep sampling until fresh traces stop producing new failure modes (rule of
   thumb: at least 30 real traces, typically 50, sometimes 100+).

Hard rules:

- **Domain experts label.** Keep judgment with the people who know what "good" means; do not
  outsource labeling.
- **The unit is the trace.** Inspect individual traces rather than dashboard aggregates, which
  hide distinct failure modes.

Starting trick: define "good" by listing concrete user unhappiness first ("allergic ingredient
present", "instructions unclear", "wrong complexity for the skill level"); the inverse is a
specification you can write.

_Done when:_ sampled real traces are coded by domain experts into named failure modes with
counts, exemplars, and updated gulf tags, and the trace count plus saturation observation
(fresh traces yielding no new modes under the 30/50/100+ rule of thumb) is recorded before
building any evaluator.

## 3. Measure each observed failure

Build one evaluator per observed failure mode—never for an imagined wish list. Choose the
cheapest mechanism that can decide it:

- **Reference-free** — check a property without a golden answer (code assertions: exact, free,
  reproducible).
- **Reference-based** — compare against a golden answer (useful in CI, limited on production
  traces).
- **LLM-as-judge** — for semantic judgments code cannot express. Keep verdicts binary rather
  than graded, validate against human labels before trusting scores, and re-validate whenever
  the rubric, model, extraction, or language changes. If `grader-calibration` is installed,
  use it for code-vs-model selection, human agreement, and threshold calibration.

Guard against overfitting by evaluating on held-out cases never used to write the rubric or
prompts, and keep checking that green eval scores still predict real-world quality.

_Done when:_ every observed failure mode has one cheapest-capable evaluator (zero evaluators
for unobserved failures), baseline scores are recorded before changes, held-out evaluation
cases are kept separate from rubric-authoring cases, and every semantic judge is binary and
validated against human labels.

## 4. Improve one lever at a time

Change one lever, re-run the same evaluation suite, and compare against the recorded baseline.
Order levers from cheapest and most attributable:

1. Prompt and specification fixes (for specification gulfs).
2. Architecture: decomposition, retrieval, structured output, or a stronger model (for
   generalization gulfs).
3. Fine-tuning last, only after simpler levers are exhausted.

For intermittent or stochastic failures, measure reliability across repeated independent
trials rather than treating one green re-run as proof; if `pass-k-reliability` is installed,
report `pass^1` and `pass^k` per task and segment.

_Done when:_ exactly one lever changed, the same suite re-ran against the recorded baseline
(across repeated trials for stochastic failures), and the before/after delta is measured.

## 5. Report per axis and segment

Report each failure axis and each segment separately; never average them into one composite
number. Include:

- Named failure modes with counts, exemplars, and gulf tags
- Evaluator per failure mode and its validation status
- The single lever changed
- Baseline vs. after results per axis and per segment

_Done when:_ every observed failure axis and every segment has its own baseline-vs-after
report with no averaged aggregate hiding regressions.
