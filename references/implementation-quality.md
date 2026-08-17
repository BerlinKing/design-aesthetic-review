# Implementation quality

Use for rendered HTML/apps, source code, PRs, and claims about responsive behavior, accessibility, performance, internationalization, or edge cases.

## Evidence order

1. Observe the rendered user-facing result when feasible.
2. Reproduce the relevant state or viewport.
3. Use DOM, computed styles, console, performance data, or source to confirm and locate the cause.
4. Distinguish static risk from runtime-verified behavior.

Do not infer final aesthetics from source alone. Do not read every file when the actual renderer and consumer can be located narrowly.

## Responsive and content resilience

- Test representative narrow, intermediate, and wide widths based on product breakpoints when known.
- Inspect hierarchy preservation, navigation adaptation, touch/pointer use, overflow, cropping, table/data strategy, fixed elements, safe areas, and orientation.
- Test short, long, localized, missing, sparse, and dense content where consequential.
- Verify zoom/text scaling when claiming accessibility resilience.

Responsive quality means an intentional layout at each width, not merely absence of horizontal scroll.

## Accessibility

Separate three evidence levels:

- visual risks: visible contrast, color-only cues, small targets, unclear affordance;
- implementation checks: semantics, labels, roles, heading order, alt text, focus styles, reduced motion, live regions;
- experiential tests: keyboard order, focus trapping/restoration, zoom/reflow, screen reader announcements, alternative input.

Do not claim compliance from screenshots or static code alone. Cite the exact behavior or criterion only when verified.

High-value checks include:

- semantic controls and navigable links;
- accessible names and state exposure;
- visible, unobscured focus and logical focus order;
- labels, instructions, errors, and recovery;
- non-color communication and measured contrast;
- target size and alternatives to hover/drag/gesture-only use;
- reduced motion and interruptible animation;
- text scaling, reflow, language, and assistive-technology clarity.

## Performance as experience

- Loading progression, responsiveness after input, layout shifts, image/font behavior, and animation smoothness.
- Confirm measurements with appropriate runtime evidence when available; perceived slowness alone is an observation.
- Connect performance issues to design consequences: delayed primary content, lost context, unstable targets, or broken feedback.

Avoid universal implementation prescriptions without profiling. A list size, animation property, or framework pattern is a risk prompt, not automatic proof.

## Internationalization and content

- Locale-aware numbers, dates, currency, pluralization, directionality, and input formats.
- Font/language coverage and fallback behavior.
- Text expansion/contraction, wrapping, truncation, and mirrored layout where required.
- Brand names, code tokens, user content, and translation boundaries.
- Do not treat English copy length as the design's stable shape.

## Component/code signals

Inspect when relevant:

- semantic HTML and event behavior;
- token usage and theme mapping;
- complete variants/states and component ownership;
- URL/state continuity and deep links;
- image dimensions/loading, font loading, hydration and console errors;
- motion cleanup, reduced-motion paths, and layout stability;
- duplicated one-offs, magic values, and local overrides that cause visible drift.

Classify source findings as `verified cause`, `probable cause`, or `static risk`.

## Edge cases

Select based on product risk: empty/error/loading, permissions, offline/stale, long lists, destructive actions, undo, session expiry, high contrast, dark/light themes, reduced motion, large text, mobile keyboard, and interrupted flows.

Do not claim exhaustive coverage. Name tested states and untested risk areas.

## Code-level reporting

For obvious, localized issues use concise `file:line` findings. For systemic issues trace definition → alias → component → consumer and explain blast radius. A clean code scan supplements the design review; it never replaces it.
