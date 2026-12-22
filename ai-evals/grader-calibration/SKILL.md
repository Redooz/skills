---
name: grader-calibration
description: >
  Calibrate and validate a semantic grader's decision threshold against human labels. Use when
  choosing between a code grader and a model grader, measuring agreement with human labels,
  defining minimum precision and recall, setting a threshold for a decision model or LLM
  judge, or reading a probability as confidence.
---

# Calibrate and validate a semantic grader

A semantic grader's decision threshold is a product decision derived from error cost, not an
arbitrary default. Gate mechanical checks with code first, verify human agreement next, and
only then calibrate thresholds on saved scores.

## 1. Start with code when the failure is mechanical

A model adds cost, latency, variance, and a calibration obligation; reach for one only when
the judgment is semantic:

- **Decidable in code:** structural invariants (turn order, single writer, monotonic sequence,
  schema validity), existence and counting (did the tool call happen, how many retries), exact
  values (ids, dates, times, language), hard limits (token, time, frame budgets).
- **Needs a model:** politeness, register, whether a refusal was appropriate rather than
  merely present, whether an objective was met when completion exists only as language.
- **Mixed shape:** code extracts and counts, the model supplies the judgment, code aggregates.
  Counting never moves into the model.

_Done when:_ every mechanical check is assigned to code and only semantic judgments proceed.

## 2. Freeze versions and pre-register bars before looking

Satisfy every precondition and write down every bar before inspecting scored data:

- **Dataset preconditions:** roughly 80–100 human-labelled trials minimum (smaller sets cannot
  separate a real effect from noise); split labels by speaker or session rather than utterance
  so no speaker appears on both sides; retain raw probabilities per trial so analysis reuses
  saved scores without re-calling the provider.
- **Frozen versions:** lock rubric, grader/model, extraction, and score-matrix versions. Any
  change starts a new run, not a tweak.
- **Pre-registered bars:** decide the cost of each error direction (false alarm vs. missed
  failure), then record:
  - acceptable agreement divergence (overall plus a separate tolerance for each error
    direction),
  - **minimum precision** and **minimum recall** for the use case,
  - **minimum detectable effect (MDE)** you will treat as real (any held-out difference
    smaller than roughly one standard deviation of fold-to-fold variation is noise, not a
    finding).

_Done when:_ dataset split, saved-probability storage, frozen versions, agreement tolerances,
precision/recall minimums, and MDE are recorded before opening scored results.

## 3. Validate agreement with people before calibration

**Agreement with people** (how often the model's verdict matches an expert's) decides whether
a semantic axis is usable at all. **Probability calibration** (whether a score of 0.8 means
roughly 80 in 100) makes thresholds and confidence readings meaningful, and is worthless if
agreement fails.

1. Experts label first, blind to the model—golden labels are the reference and are never
   informed by the model.
2. Double-label a subset and report inter-expert agreement as the ceiling; demanding model
   agreement above expert agreement measures noise.
3. Check agreement on held-out cases never used to write the rubric, or it is memorisation.
4. Read individual disagreements, not only the rate. Classify each as an ambiguous rubric,
   missing transcript evidence, or model error; fix rubric ambiguity and missing evidence
   before rewording the prompt (wording is the last lever).
5. Re-establish agreement whenever the reference moves: rubric version, model version,
   extraction version, or a new language.

Hold the pre-registered agreement bar: if agreement sits below it, stop and treat that as a
finding about the rubric or axis rather than softening the bar.

_Done when:_ blind expert agreement on rubric-held-out cases meets the pre-registered overall
and directional tolerances within the double-labelled ceiling, or the axis is halted for
rubric/evidence repair.

## 4. Select the threshold on calibration data

Treat `0.50` as an arbitrary convention, not a finding—optimal thresholds vary by model in
either direction, so keep the default until your own labels justify moving it.

1. Exclude any candidate that cannot meet both pre-registered minimum precision and minimum
   recall, at any price.
2. Rank surviving candidates by error cost. Use F1 only to rank candidates inside an analysis;
   never optimise it without minimums.
3. On the calibration split only, run stratified k-fold over the saved raw probabilities: for
   each fold, choose a threshold on the training part restricted to values that meet both
   pre-registered minimums.
4. Where no threshold qualifies, record the fold as **infeasible** and say so; never relax a
   minimum to make a fold qualify.

_Done when:_ infeasible candidates are excluded, survivors are ranked by cost, and calibration
thresholds (plus every infeasible fold) are recorded strictly from the calibration split.

## 5. Measure once on holdout and calibrate confidence only if needed

1. Evaluate the chosen threshold once on held-out data and compare against the untouched
   `0.50` default. Keep the tuned threshold only if held-out performance improves by at least
   the pre-registered MDE (tuning can overfit and land below default).
2. Calibrate probabilities **only if** scores will be read as confidence: fit any probability
   correction on training folds, apply it out-of-fold, and keep the correction only if it
   beats its uncorrected baseline on held-out data by at least the pre-registered MDE (for
   some models it does nothing or slightly hurts).

_Done when:_ holdout is evaluated once, any adopted threshold or probability correction beats
its untouched baseline by at least the pre-registered MDE, and no post-hoc retuning occurs.

## 6. Report per axis and segment and record the run

Report **precision and recall per axis and per segment**—never report F1 or another composite
score as an axis. Include:

- Held-out precision and recall per axis and per segment, alongside the untouched `0.50`
  default for comparison
- The count of infeasible folds
- Inter-expert ceiling and model agreement (overall and per error direction)
- The chosen threshold, selection procedure, calibration/holdout split, and frozen rubric,
  grader, extraction, and score-matrix versions

_Done when:_ every axis and segment reports precision, recall, `0.50` comparison,
infeasible-fold count, agreement metrics, and full run provenance (threshold, procedure,
split, and frozen versions) with no composite score reported as an axis.
