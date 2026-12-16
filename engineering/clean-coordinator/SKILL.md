---
name: clean-coordinator
description: Structure or refactor a use-case or orchestration entrypoint (`execute`, `apply`, `run`, handler, worker job) so it reads on one screen as named domain steps. Use when writing or refactoring a coordinator, reviewing a long orchestration method, or splitting inlined business rules out of a feature entrypoint.
---

# Clean Coordinator

A coordinator only coordinates. A use-case entrypoint (`execute`, `apply`, `run`, route/tool/job handler) reads top-to-bottom on one screen as a sequence of named domain steps; the modules that own each rule hold the logic.

## 1. Map the use-case narrative

Locate the orchestration entrypoint and write down its intended sequence of domain steps in order (for example: gather input → validate invariants → run domain logic → persist or emit → return).

_Done when:_ the use case is stated as 3–8 sequential domain steps at one level of abstraction.

## 2. Spot work that does not belong in the coordinator

Scan the coordinator body for mechanics that obscure the sequence:

- Loops applying a rule or transforming collections
- Inline parsing, normalization, or payload mapping
- Nested conditionals computing a business outcome or policy decision
- Retry, batching, or error-shaping mechanics mixed into domain steps
- A body longer than one screen (~30–50 lines) or longer than the modules it coordinates

Keep short, straight-line wiring (under ~15 lines with no inlined domain rules, collection loops, non-trivial parsing, or outcome branches) inline; extract only blocks that own a distinct domain rule or obscure the step sequence.

_Done when:_ every flagged inlined rule, loop, non-trivial parse, or outcome branch is paired with the module that owns that rule.

## 3. Extract rules to their owner modules

Move each flagged block into a named function inside the module that owns that concept or rule (or a new sibling module when it represents a genuinely separate responsibility).

Apply the **deletion test** from `codebase-design` to every extraction: keep only functions that own a real rule, decision, or transformation under an honest domain name. Skip 1-line pass-through wrappers (Fowler's Middle Man), `utils`/`helpers` dumps, and splits made purely by syntax layer.

_Done when:_ every extracted function lives with the rule it owns and passes the deletion test.

## 4. Rewrite the coordinator as named steps

Compose the entrypoint so it gathers inputs, calls one named function per step, passes results along, and returns the outcome at one uniform abstraction level.

_Done when:_ the coordinator fits on one screen, reads top-to-bottom as named domain steps, and holds zero flagged rule loops, non-trivial parsing, or outcome-computing branches.

## 5. Verify through the interface

Run the repo's test, lint, and typecheck commands so existing public-seam tests verify behavior is unchanged. Add new behavioral tests only at real pre-agreed module seams (external seams, or documented internal seams confirmed with the user per `tdd` and `codebase-design`) when extracted rules expose untested edge cases—keep tests decoupled from private pass-through helpers.

_Done when:_ external behavior is unchanged and all verification checks pass.
