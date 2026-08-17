# Design-to-implementation fidelity

Use only when both a source visual target and a rendered implementation are available.

## Required pair

- Source target: Figma frame, design board, mockup, image, screenshot, or approved capture.
- Implementation: local/deployed page, app screen, component, or current screenshot.

If either cannot be opened, report fidelity as blocked. Do not compare implementation against memory or code paths alone.

## Normalize before judging

Align or explicitly account for:

- route/component and content;
- viewport, crop, scale, device frame, and density;
- theme, language, auth/data, and interaction state;
- browser chrome or surrounding design canvas;
- capture timing and animation state.

If they do not represent the same state, avoid pixel-level claims.

Place both images in the same comparison context when possible. Do not rely on alternating memory between separate views.

## Comparison passes

### Full view

Compare composition, hierarchy, region proportions, information density, content order, and responsive structure.

### Focused regions

Inspect regions where full-view evidence is too small: typography, icons, logos, assets, controls, tables, forms, navigation, dense UI, and interaction states.

### Required fidelity surfaces

- typography: family/fallback, weight, scale, line height, tracking, wrapping, truncation;
- spacing/layout: frame, crop, grid, margins, gaps, sizes, radii, borders, shadows;
- color/tokens: palette, gradient, opacity, contrast, semantic states, theme mapping;
- imagery/assets: subject, crop, aspect, scale, sharpness, masking, official assets;
- content: app-specific copy, numbers, icons, labels, missing/extra elements;
- behavior: visible states, transitions, responsive changes, overflow and interaction affordance.

Do not score a state that the reference does not define; label it `reference gap` and review absolute quality separately.

## Classify each difference

- `actionable mismatch`: unintended and materially changes meaning, hierarchy, identity, behavior, or visible craft.
- `acceptable variance`: design intent is preserved despite nonessential difference.
- `intentional deviation`: product/platform/accessibility/technical constraint justifies the change.
- `reference gap`: source does not specify the needed state.
- `implementation improvement`: deviation improves an identified weakness; record it rather than calling it drift.
- `unverified`: evidence is not aligned or detailed enough.

Keep `fidelity impact` separate from `quality impact`.

## Finding format

For each important mismatch state:

```text
Location
Reference: what the target shows
Current: what the implementation shows
Fidelity impact
Quality/user impact
Classification
Concrete change or approval decision
Same-state verification method
```

## Iteration

When the user explicitly requests fixes:

1. Save the current comparison and issue set.
2. Change the narrowest owner.
3. Re-render at the same viewport, state, theme, and content.
4. Recompare full view and affected regions.
5. Record resolved, remaining, newly introduced, and accepted differences.

Set an iteration budget appropriate to scope. Escalate when repeated changes do not converge or the reference is internally inconsistent.

Use `passed` only for an explicit fidelity gate with no remaining unacceptable differences. It does not mean the product is broadly usable, accessible, performant, or well designed.
