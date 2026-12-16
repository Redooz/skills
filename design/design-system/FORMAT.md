# DESIGN.md Format Reference

Normative reference for authoring `DESIGN.md` (aligned with the `@google/design.md` format). If `@google/design.md` is installed locally, invoke the resolved binary (`designmd` on `PATH` or `<project-root>/node_modules/.bin/designmd`) with `spec` for the full CLI specification.

## Two-layer structure

1. **YAML tokens** — Placed in frontmatter (`---` ... `---`) at the top of the file, or as fenced ```` ```yaml ```` blocks inside sections. Define each top-level schema key (`colors`, `typography`, `spacing`, `rounded`, `motion`, `components`) at most once across the entire file.
2. **Markdown body** — Human-readable rationale organized under `##` headings (optional `#` title at top).

## Token schema

```yaml
version: alpha             # optional
name: "<System Name>"
description: "<One-line summary>"
omitted:                   # optional; suppresses warnings for skipped token groups
  - motion
  - section: components
    reason: "Defined later when UI kit stabilizes"
colors:
  primary: "#1A1C1E"
  on-primary: "#FFFFFF"
  secondary: "#6C7278"
  tertiary: "#B8422E"
  neutral: "#F7F5F2"
  surface: "#FFFFFF"
  on-surface: "#1A1C1E"
  error: "#BA1A1A"
  # Optional nested mode groups (flattened to colors.light.surface, colors.dark.surface):
  # light: { surface: "...", on-surface: "..." }
  # dark: { surface: "...", on-surface: "..." }
typography:
  headline-lg:
    fontFamily: "Public Sans"
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.02em
  body-md:
    fontFamily: "Public Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
rounded:
  none: 0px
  sm: 4px
  md: 8px
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 12px
```

### Value and reference rules

- **Color**: Any CSS color (`#RRGGBB` recommended for tooling compatibility; `rgb()`, `hsl()`, `oklch()` also valid).
- **Dimension**: Number + `px`, `em`, or `rem` (e.g., `16px`, `-0.02em`). Unitless numbers are valid for `lineHeight`, `fontWeight`, and structural `spacing` counts (e.g., `columns: 12`).
- **Duration**: Number + `ms` (e.g., `100ms`).
- **Token reference**: `{path.to.token}` in quotes (e.g., `"{colors.primary}"`, `"{colors.dark.surface}"`). Avoid colliding flat hyphenated keys (`primary-light`) with nested groups (`primary.light`).
- **Component keys**: Supported properties are `backgroundColor`, `textColor`, `typography`, `rounded`, `padding`, `size`, `height`, `width`. Express interactive states as sibling entries (`button-primary-hover`, `button-primary-active`).
- **External references**: Point to sibling component kits or guides using inline code spans `` `@path/file.ext` `` or `` `@path/file.ext#fragment` `` resolved relative to the `DESIGN.md` directory.

## Canonical section order

Sections are optional, **each heading appears at most once**, and included sections follow this exact sequence:

1. `## Overview` *(alias: `Brand & Style`)* — Aesthetic thesis, visual density, material/atmospheric direction, and target context.
2. `## Colors` — Palette rationale mapping each semantic token to its role and contrast boundaries.
3. `## Typography` — Font pairings, scale intent, weight/tracking discipline, and numeric/monospace rules.
4. `## Layout` *(alias: `Layout & Spacing`)* — Grid model, container max-widths, spacing rhythm, and density rules.
5. `## Elevation & Depth` *(alias: `Elevation`)* — How hierarchy is expressed (tonal layering, hairline borders, or shadow specs).
6. `## Shapes` — Corner radius language, edge sharpness, and geometry rules.
7. `## Motion & Micro-interaction` *(aliases: `Motion & Micro-interactions`, `Motion`)* — What moves, duration/easing intent, and `prefers-reduced-motion` restraint.
8. `## Voice & Content Strategy` — Tone, capitalization, canonical terminology (reusing `GLOSSARY.md` terms when present), action-label grammar, and empty/error state conventions.
9. `## Components` — Key atoms/patterns (buttons, cards, inputs, navigation) and state transitions mapped to tokens.
10. `## Do's and Don'ts` — Falsifiable guardrails preventing generic aesthetic drift.

## Optional local CLI commands

When `@google/design.md` is already installed locally, invoke the resolved binary (`<designmd>` = `designmd` when on `PATH`, otherwise `<project-root>/node_modules/.bin/designmd`) from the directory containing `DESIGN.md`:

- `<designmd> lint DESIGN.md` (Schema, reference, and WCAG contrast check)
- `<designmd> export --format css-tailwind DESIGN.md` (Tailwind v4 `@theme`)
- `<designmd> export --format css-vars DESIGN.md` (CSS custom properties)
- `<designmd> export --format dtcg DESIGN.md` (W3C Design Tokens JSON)
- `<designmd> diff DESIGN.md DESIGN-v2.md` (Token and lint regression check)
