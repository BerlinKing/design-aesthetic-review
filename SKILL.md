---
name: design-aesthetic-review
description: Review existing UI and UX artifacts—including screenshots, design files and Figma frames, mockups, prototypes, HTML, live or local pages, component libraries, source code, and pull requests—for evidence-based aesthetic quality, visual hierarchy, usability, interaction states, responsive behavior, accessibility risks, component and token coherence, and design-to-implementation fidelity. Use when the user asks whether an interface looks good, feels polished, works as a design, matches a reference, needs visual or UX critique, has component-system drift, or needs prioritized design improvements. This is a review skill rather than a page-generation skill; remain read-only unless the user explicitly requests implementation changes.
---

# Design Aesthetic Review

Review the artifact the user actually supplied. Produce contextual design judgment supported by evidence, not a generic checklist or a redesign in the reviewer's preferred style.

## Core contract

- Inspect the real artifact before judging it. A path, URL, code reference, or remembered prior state is not visual evidence by itself.
- Stabilize the target: page or flow, state, viewport, theme, language, content, user, and primary task.
- Remain read-only by default. Do not edit files, install packages, update baselines, create commits, or generate replacement designs unless explicitly requested.
- Keep absolute design quality separate from reference fidelity. A faithful implementation can preserve a weak design; an intentional deviation can improve it.
- Record the first visual reaction before loading long checklists or detector output.
- Distinguish verified facts, observations, inferences, taste risks, reference mismatches, and unverified areas.
- Preserve strengths and successful patterns, not only defects.
- Do not use an overall numeric score unless the user explicitly requests benchmarking. Never disguise visual judgment as measured precision.
- Treat aesthetic conventions as contextual hypotheses. Fonts, colors, cards, gradients, symmetry, minimalism, maximalism, and motion are not universally good or bad.

## Select the review mode

Choose one primary mode and only the additional lenses the evidence supports.

| Mode | Use for | Primary question |
|---|---|---|
| `artifact-review` | One or more screenshots, design frames, mockups, static prototypes | Does the design communicate and compose well? |
| `flow-review` | Multi-screen designs, clickable prototypes, onboarding, checkout, settings, task journeys | Can the intended user understand and complete the task? |
| `experience-review` | A live or local page/app that can be operated | What does the real rendered experience do across states and viewports? |
| `system-review` | Component libraries, Storybook, Figma libraries, tokens, UI source, PRs | Is the interface coherent and maintainable as a system? |
| `fidelity-review` | A reference design plus a rendered implementation | What differs, which differences matter, and which are acceptable? |
| `deep-review` | Multiple evidence types or an explicit comprehensive audit | What do the relevant modes reveal when cross-checked? |

Apply a depth separately:

- `quick`: first impression, strengths, highest-impact findings, top three moves, limits.
- `standard`: relevant review passes, root causes, prioritized report.
- `deep`: multiple states/pages/viewports, cross-page/system checks, edge cases, and independent verification where available.

Do not silently turn a bounded request into a full-site audit.

## Load only the needed references

- Always read [evidence-and-modes.md](references/evidence-and-modes.md) to route the input and establish evidence limits.
- For visual quality or "does this look good?", read [aesthetic-and-visual.md](references/aesthetic-and-visual.md).
- For journeys, workflows, navigation, forms, or product usability, read [ux-flow.md](references/ux-flow.md).
- For components, tokens, design systems, Storybook, or cross-page drift, read [components-and-systems.md](references/components-and-systems.md).
- When both a visual target and an implementation exist, read [fidelity.md](references/fidelity.md).
- For HTML, URLs, code, PRs, accessibility, responsive behavior, performance, or internationalization, read [implementation-quality.md](references/implementation-quality.md).
- Before delivering a substantive report, read [report-contract.md](references/report-contract.md).

Do not load every reference for a quick or single-surface review.

## Workflow

### 1. Confirm authority and scope

Determine whether the user requested review only, review plus recommendations, or implementation. Review plus recommendations is still read-only.

Resolve, when relevant:

- artifact and exact surface;
- target user and primary task;
- product/brand intent and declared design system;
- required states, routes, themes, languages, and viewports;
- whether a reference is context, inspiration, or a fidelity target.

Make small, reversible assumptions when needed and label them. Ask only when a missing choice would materially change the review.

### 2. Build an evidence manifest

List the available first-party evidence and inspect it with the appropriate format/tool capability. Validate that captures are visible, stable, correctly cropped, and show the intended state.

For each important artifact, record its source plus relevant viewport, state, theme, content, and capture time when known. Name missing evidence before making claims it cannot support.

Do not substitute search results, documentation, old memory, or source-code guesses for the requested artifact. They may provide context, not proof of the current experience.

### 3. Write a Context Read

In two to four lines, state:

- surface type, target user, and primary task;
- intended or inferred brand/product character;
- important constraints;
- current expressiveness, motion, and density tendencies;
- which parts are user-provided versus inferred.

Use the context to calibrate judgment. Do not force marketing-page expressiveness onto dense tools or enterprise conventions onto brand/editorial work.

### 4. Capture an unanchored first impression

Before consulting detailed rules, record:

- what the artifact communicates in the first few seconds;
- the first three visual attention points and whether they match the intended hierarchy;
- the strongest successful decision;
- the most important tension or ambiguity;
- whether the expression feels specific to this subject or readily replaceable with a peer product.

This pass is evidence, not a final verdict. Revisit it after the systematic review.

### 5. Run only the relevant review passes

Use the selected references to inspect supported dimensions:

- aesthetic intent, first impression, composition, hierarchy, typography, color, imagery, motion, and finish;
- task entry, information architecture, choices, feedback, copy, trust, recovery, and state continuity;
- components, tokens, variants, states, semantic consistency, and systemic root causes;
- responsive behavior, accessibility, performance, internationalization, real content, and edge cases;
- fidelity, only when source and implementation evidence are aligned.

For live experiences, observe before acting, capture important states in sequence, and verify saved screenshots before using them as evidence. For code-backed reviews, inspect the rendered result first whenever feasible, then use source to confirm or locate causes.

### 6. Add deterministic checks without surrendering judgment

Use DOM, computed styles, code, tests, or standards checks only where relevant. Keep this pass separate from the first-impression pass.

Classify each machine- or rule-generated result as:

- confirmed issue;
- likely issue requiring runtime or product verification;
- false positive;
- contextual taste prompt rather than a defect.

### 7. Synthesize symptoms into causes

Merge repeated symptoms. Prefer the narrowest supported root cause:

- content or information-architecture mismatch;
- hierarchy or composition mismatch;
- missing or incorrect token;
- inconsistent component, variant, or state;
- interaction or feedback gap;
- implementation defect;
- intentional constraint or documented deviation;
- contextual taste risk;
- unknown pending more evidence.

Do not inflate one systemic issue into many low-value findings.

### 8. Deliver the review

Use [report-contract.md](references/report-contract.md). Lead with the outcome, then strengths, prioritized findings, top next moves, and evidence limits.

Every material finding must identify its location and include evidence, impact, a bounded change, and a verification method. State confidence when the evidence is incomplete or the judgment is taste-dependent.

### 9. Implement only when explicitly requested

If the user asks to fix issues, first locate the real source owner and preserve unrelated work. Apply the smallest coherent changes, then recapture the same viewport and state. Report each change as `verified`, `best-effort`, `reverted`, or `deferred`.

Do not equate a code change, clean test run, or closer screenshot with a fully improved experience; verify the original user-facing concern.

## Stop or narrow the claim when

- the supplied artifact cannot be opened or does not show the requested state;
- source and implementation cannot be normalized for fidelity comparison;
- authentication, data, permissions, or environment block a required flow;
- screenshots cannot verify keyboard, assistive-technology, responsive, or performance claims;
- the requested conclusion exceeds the evidence.

Return the useful partial review and name the exact verification gap. Do not manufacture completeness.
