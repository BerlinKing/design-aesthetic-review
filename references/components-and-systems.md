# Components and design systems

Use for component libraries, Figma libraries, Storybook, tokens, themes, PRs, or repeated cross-surface drift.

## Trace the system

Identify the available sources of truth without assuming any one tool:

```text
design intent/spec
  → foundation/token definition
  → semantic alias/theme mapping
  → component API and variants
  → composed pattern
  → product consumer
  → rendered state
```

Inspect the narrowest links supported by evidence. A screenshot may reveal drift; source and library evidence are needed to locate it.

## Review dimensions

### Foundations and tokens

- Color, typography, spacing, radius, border, elevation, icon, motion, breakpoint, and z-index systems.
- Semantic naming and theme mappings rather than only raw values.
- Token aliases preserve intent across light/dark/high-contrast/brand themes.
- Exceptions are deliberate, documented, and scoped.

Hardcoded values are not automatically wrong. Flag values that duplicate an existing semantic token, introduce unexplained drift, or prevent coherent theming.

### Component contract

- Clear purpose, ownership, anatomy, slots, content rules, and composition boundaries.
- Variants reflect real semantic roles rather than accumulated appearance flags.
- Size and density variants remain optically balanced.
- Required states exist: default, hover/press, focus, selected, disabled/read-only, loading, error, success, empty when applicable.
- Accessible name, semantics, focus behavior, keyboard behavior, and target size are part of the contract.
- Responsive and localization behavior are documented or inferable.

### Consistency and concept constancy

- Same concept keeps the same name, visual role, component, icon, position, behavior, and feedback.
- Different concepts are not forced into one component merely because they look similar.
- Repeated components keep internal rhythm; intentional variants remain distinguishable.
- Cross-page tone, navigation, form behavior, data formatting, and error patterns remain coherent.

### Composed patterns

- Components combine without duplicated borders, nested cards, conflicting padding, focus traps, z-index collisions, or theme seams.
- The system supports the real workflow rather than requiring repeated local workarounds.
- Dense, mobile, empty, error, long-text, and permission states remain coherent at composition level.

## Classify deviation

- `local defect`: one consumer misuses an otherwise sound contract.
- `one-off implementation`: a duplicate bypasses the shared component.
- `missing token/variant/state`: the system lacks a needed semantic capability.
- `incorrect token mapping`: definition or theme alias produces the wrong result broadly.
- `conceptual mismatch`: the component/pattern does not fit the user task.
- `documented exception`: intentional and bounded.
- `system quality issue`: implementation is compliant but the shared design itself is weak.

Do not recommend migrating the whole system when a local fix is sufficient. Do not recommend local overrides when the defect is systemic.

## System-review output

For material findings identify, when available:

- source definition;
- alias/theme mapping;
- component or pattern owner;
- affected consumers/surfaces;
- whether the issue is visual, semantic, behavioral, or governance-related;
- narrowest safe fix and regression surface.

Keep design-system compliance separate from absolute design quality. A consistent system can consistently produce a poor outcome.
