# Review report contract

Use this structure for substantive reviews. Compress it for quick reviews and omit empty sections.

## Default report

### 1. Overall judgment

- One concise outcome tied to the user's goal.
- Context Read: surface, user/task, intended or inferred character, key constraints.
- Evidence scope: what was actually inspected.

### 2. What already works

Name two to four specific decisions worth preserving. Cite the page, state, component, or visible region.

### 3. Prioritized findings

Lead with material issues rather than a score. Group only when it improves comprehension, for example:

- aesthetic/visual;
- UX/flow;
- components/system;
- implementation/accessibility/responsive;
- fidelity.

### 4. Top next moves

List up to three coherent moves, ordered by impact and dependency. Distinguish quick correction from structural work.

### 5. Evidence limits

State untested pages, states, viewports, themes, assistive technologies, implementation layers, or reference gaps that constrain the conclusion.

## Finding schema

```text
[P0/P1/P2/P3] Short finding title
Location: page / step / region / component / selector / file:line
Evidence: specific current observation or verification
Type: Observed / Verified / Inferred / Taste risk / Reference mismatch
Impact: user task, comprehension, trust, brand, accessibility, or system effect
Root cause: supported cause or Unknown
Change: bounded and implementable recommendation
Verify: how to determine that the change improved the original concern
Confidence: High / Medium / Low, when useful
```

Avoid combining unrelated problems in one finding. Consolidate repeated symptoms caused by one system issue.

## Priority

- `P0`: blocks a core task, creates severe deception/data risk, or excludes a user group from the core outcome.
- `P1`: materially damages comprehension, trust, primary-task effectiveness, brand expression, or system coherence.
- `P2`: noticeable friction, inconsistency, responsive/state problem, or craft drift worth fixing in the current design cycle.
- `P3`: optional polish or exploratory improvement.

Assign priority by impact, not category. A visual hierarchy problem can be P1; an isolated accessibility speculation is not automatically P0 without evidence.

## Writing quality

- Prefer specific nouns, locations, and observed relationships.
- Say "the primary action competes with..." rather than "hierarchy feels off."
- Recommend an outcome and bounded change, not a wholesale redesign by default.
- Preserve uncertainty: use questions or assumptions for potentially intentional deviations.
- Explain taste risks through context, repetition, and consequences—not prohibited style names.
- Include positive evidence to protect successful decisions during revision.

## Optional benchmark

Only when the user requests comparison or scoring, rate supported dimensions as:

- `Strong`: intentional and well supported by evidence;
- `Adequate`: works with limited or local issues;
- `Weak`: materially undermined by supported findings;
- `Unverified`: insufficient evidence.

Do not compute a weighted total by default. State the evidence and task-specific importance of each dimension.

## Review-only handoff

End with actionable recommendations, not file edits. If implementation would help, offer it as a distinct next phase rather than assuming authorization.

## Review-plus-fix handoff

For each change report:

- original finding;
- files/components changed;
- before/after evidence;
- verification performed;
- status: `verified`, `best-effort`, `reverted`, or `deferred`;
- remaining risk or untested states.
