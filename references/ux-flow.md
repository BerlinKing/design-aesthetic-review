# UX flow review

Use for flows, journeys, navigation, forms, settings, onboarding, checkout, and interactive product surfaces.

## Establish the task

- Target user, starting context, desired outcome, frequency, urgency, and consequences of error.
- Entry point and completion signal.
- Required permissions, data, devices, and interruptions.
- Primary happy path plus the highest-risk alternate state.

Do not optimize click count alone. Prefer clear, low-risk decisions over fewer ambiguous steps.

## Walk the flow

For an operable artifact, observe and capture each meaningful state before proceeding:

1. What does the user see and believe now?
2. What action appears possible and primary?
3. What information is required to decide?
4. What changes after acting, and how quickly is it perceptible?
5. Can the user recover, go back, or understand failure?

For a static prototype, evaluate the intended transitions and label runtime behavior as unverified.

## Review lenses

### Entry and orientation

- Product/site identity, current location, page purpose, main sections, available actions, and path back.
- Labels use the user's conceptual model rather than implementation vocabulary.
- Navigation placement, terminology, and active state remain stable.

### Information architecture

- Grouping reflects user goals, objects, sequence, status, or time.
- Content priority matches task priority.
- Search, filter, sort, drill-down, breadcrumbs, and state-in-URL appear where the task benefits.
- Progressive disclosure reduces thinking without hiding required information.

### Action and decision quality

- Primary versus secondary actions are distinguishable.
- Labels predict outcomes and remain consistent across control, result, and confirmation.
- Constraints, costs, prerequisites, and destructive consequences appear before commitment.
- Defaults are useful and reversible; disabled controls do not become unexplained dead ends.

### Feedback and state continuity

- Every consequential action answers: did it work, what changed, what next?
- Loading preserves orientation; success is specific; errors identify cause/recovery when known.
- Back navigation preserves meaningful context such as form data, filters, selection, and scroll.
- Motion or transition clarifies state rather than delaying the task.

### State coverage

Inspect relevant states, not a ritualized exhaustive list:

- initial/default;
- loading or pending;
- empty/zero;
- populated sparse/dense;
- success;
- validation and system error;
- partial failure;
- permission/auth/offline/stale data;
- disabled/read-only;
- destructive confirmation and recovery.

Report missing states as verified only when the product must support them and the evidence confirms absence. Otherwise label as a coverage gap.

### Cognitive load and trust

- Recognition over memory; local context carried forward.
- Number and complexity of choices appropriate to expertise and frequency.
- Clear data source, freshness, permissions, costs, irreversible effects, and AI-generated content where relevant.
- No invented precision, misleading urgency, hidden conditions, or visual treatment that implies false certainty.

### Copy

- Plain, specific, consistent, active, audience-appropriate language.
- Controls say what happens; navigation names destinations.
- Help text earns its presence by reducing ambiguity, preventing error, or building justified trust.
- Empty and error states direct the next action without vague mood copy.

## Diagnose the cause

Use labels only when they clarify the fix:

- `execution gap`: the user cannot find or predict an action;
- `evaluation gap`: the user cannot tell what happened or what state exists;
- `slip risk`: the intention is correct but control layout/behavior invites wrong execution;
- `mental-model mismatch`: labels or structure lead to the wrong intention;
- `cognitive overload`: excessive choice, memory, switching, or visual competition;
- `feedback gap`, `recovery gap`, or `consistency break`.

Do not force every finding into a theory label.

## Priority test

Raise priority when a problem affects the primary task, irreversible action, vulnerable/assistive-technology users, first-run comprehension, trust, or repeated high-frequency work. Visual issues can be P1 when they materially distort hierarchy or credibility; not all visuals are polish.
