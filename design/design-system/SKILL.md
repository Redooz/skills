---
name: design-system
description: Author or update a DESIGN.md file from a moodboard folder, visual references, or codebase styles. Use when creating a new DESIGN.md or modifying design tokens; applying an existing DESIGN.md to UI code only requires reading DESIGN.md itself.
---

# Design System

Translate a reference folder (such as `moodboard/`, `references/`, or `inspiration/`) and repo context into a spec-compliant `DESIGN.md` at the project root. Keep every token and rule **grounded** in observed visual or code evidence.

## 1. Survey references and repo

Locate the reference folder the user named; when none is named, check `moodboard/`, `references/`, `inspiration/`, and `design/`.

- **Visual assets**: open every image directly to inspect dominant surfaces, ink/text tones, accent colors, lighting, material finish, geometry/corners, typography cues, and spatial density.
- **Notes and specs**: read any Markdown, text, JSON, or CSS files in the folder for brand terms, constraints, or palette notes.
- **Codebase context**: inspect `package.json`, existing stylesheets or theme configs, `CLAUDE.md` / `AGENTS.md`, `GLOSSARY.md` (if present), and any existing `DESIGN.md`.

_Done when:_ every file in the reference folder has been directly inspected and existing stack, glossary, and theme constraints are recorded (or confirmed greenfield).

## 2. Distill the aesthetic thesis

Synthesize your observations into a concrete design direction before writing tokens:

- **Aesthetic thesis**: name the tactile world, era, material tension, and emotional register observed in the references.
- **Core system decisions**: map palette roles (`primary`, `secondary`, `tertiary`, `neutral`, `surface`, `on-surface`, `error`), typography pairing (matching the reference mood and web/stack availability), layout rhythm, elevation mechanism (tonal layers, borders, or shadows), and shape language.
- **Resolve open choices**: when a material product choice is ambiguous (target medium, light vs. dark default when references span both, or brand name), ask one concise round of questions with proposals grounded in the moodboard. Proceed directly when the direction is already clear or the user requested an immediate draft, marking assumptions clearly.

_Done when:_ the thesis, core palette roles, typography pairing, elevation model, and target medium are settled.

## 3. Author `DESIGN.md`

Read [FORMAT.md](FORMAT.md) first and follow its token schema, canonical section order, and section rules.

- Express normative values in YAML tokens (hex colors, explicit `px`/`rem`/`em` dimensions, `ms` durations, `{path.to.token}` references) and explain intent and usage boundaries in Markdown prose.
- Reuse canonical domain vocabulary from `GLOSSARY.md` (if present) in `## Voice & Content Strategy` rather than redefining terms.
- Write **falsifiable** rules and **Do's and Don'ts**—checkable constraints that preserve the moodboard's signature traits rather than vague adjectives.
- Omit sections that do not apply and record intentionally omitted token categories under `omitted` so linting stays clean.

_Done when:_ `DESIGN.md` is written with valid YAML tokens, grounded prose in canonical section order, and every section complete.

## 4. Verify and wire

Validate `DESIGN.md` directly against [FORMAT.md](FORMAT.md):

- Check YAML syntax, unique top-level schema keys, unique `##` headings in canonical order, valid units (`px`/`rem`/`em`/`ms`), and that every `{path.to.token}` reference resolves.
- Check for orphaned tokens and verify WCAG contrast (`>= 4.5:1` body text, `>= 3:1` large text and UI components), wiring or documenting intentional choices.
- If `@google/design.md` is already installed locally (`designmd` on `PATH` or `<project-root>/node_modules/.bin/designmd`), invoke that resolved binary directly from the directory containing `DESIGN.md` (e.g., `designmd lint DESIGN.md` or `<project-root>/node_modules/.bin/designmd lint DESIGN.md`) and resolve every reported error.
- Offer to add a `@DESIGN.md` pointer to whichever of `CLAUDE.md` or `AGENTS.md` already exists (editing the existing file rather than creating the other; ask before creating one if neither exists).

_Done when:_ every schema, reference, and contrast check passes (including the local `@google/design.md` lint when installed) and the user receives a concise summary of the aesthetic thesis, key token choices, verification result, and any assumptions.
