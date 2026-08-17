# Evidence and mode selection

## Input routing

| Evidence | Strongest supported claims | Common unsupported claims |
|---|---|---|
| Static screenshot/design frame | Composition, hierarchy, visible typography/color/imagery, content density, visible state | Interaction behavior, keyboard access, implementation, full responsiveness |
| Multi-screen design/prototype | Intended flow, IA, state continuity, copy, visible branches | Real latency, focus behavior, implementation correctness |
| Live/local experience | Rendered visuals, behavior, real states, responsive layouts, visible performance feel | Untested auth/data branches, full assistive-tech compliance |
| HTML/source/PR | Semantics, tokens, component use, potential state/a11y/performance risks | Final visual quality without rendering |
| Component/design-system library | API, tokens, variants, states, reuse and governance | Correct use in every product surface |
| Reference + implementation | Fidelity at aligned states and viewports | Absolute design quality or unshown states |

Use the least expensive mode that answers the user's question. Add a secondary mode only when its evidence exists.

## Evidence manifest

Record only relevant fields:

```text
Artifact: screenshot / Figma frame / prototype / URL / code / design system / reference
Source: path, URL, node, route, or file
Role: subject / context / reference target / implementation
State: route, auth, data, interaction state
Viewport: width x height and density when known
Theme/language: when relevant
Validity: inspected / blocked / mismatched / stale
```

Reject or qualify evidence that is blank, loading, cropped incorrectly, from the wrong window, mismatched in state, or too small to inspect.

## Evidence labels

- `Observed`: directly visible in the current artifact or captured flow.
- `Verified`: confirmed through DOM, computed style, code, test, measurement, or aligned dual evidence.
- `Inferred`: supported by evidence but still needs product/user validation.
- `Taste risk`: contextual aesthetic judgment, not a universal defect.
- `Reference mismatch`: differs from an explicit target; quality impact is assessed separately.
- `Unverified`: current evidence cannot support the claim.

Never promote a label merely because a checklist mentions it.

## Stable-target rules

- Freeze the page/step, content, viewport, theme, and interaction state before comparing.
- For live flows, capture in sequence and note consequential actions; avoid destructive actions unless explicitly in scope.
- For responsive review, use product breakpoints when known. Otherwise choose representative narrow, intermediate, and wide widths and label them as test samples.
- For design files, distinguish the frame being reviewed from nearby explorations or historical variants.
- For code, find the actual renderer and consumer before attributing a visual symptom to a file.

## Claim boundaries

- A screenshot can reveal a contrast risk but normally cannot establish the computed ratio.
- A DOM/code inspection can reveal missing semantics but not prove screen-reader usability.
- One viewport cannot prove responsive quality.
- A design reference cannot prove intended runtime states it does not show.
- A clean implementation check cannot establish aesthetics.
- A comparator or inspiration source can sharpen a judgment but is not evidence that the current design is wrong.

When blocked, return supported observations plus the exact missing evidence rather than replacing the audit with indirect research.
