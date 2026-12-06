---
name: rescoping-and-shipping
description: Decide how to ship the valuable core while cutting or splitting non-core work. Use when a sub-feature or dependency blocks delivery, when a bundled nicety assumed to be free gains cost, when acceptance of a shippable core is gated by a separable increment, or when “almost done” hides a costly tail.
---

# Rescoping and shipping

Default to rescoping a separable blocker instead of waiting. Ship the thinnest end-to-end slice that reaches a real consumer.

## Decision procedure

1. **Locate the blocker.** Decide whether it blocks the core outcome or only a separable increment.
2. **If separable:**
   - define the core outcome;
   - carve the increment into its own bounded ticket or follow-up;
   - name the increment's real dependency or permission;
   - find the minimal default, fallback, or hardcoded path that lets the core run;
   - repoint dependencies to that minimal change;
   - accept the core on its own criteria.
3. **If inseparable:** escalate honestly. Name the owner, exact ask, and why it gates the core. Do not fake or hand-build acceptance evidence.
4. **Record the cut when authorized:** put the history in a dated comment and rewrite the ticket body as the current plan. For review-only tasks, propose the comment and body change without writing them.

Use `$value-epic-design` to test whether the core reaches a consumer. Use `$systems-review` when the alternative adds non-trivial complexity.

## Anti-patterns

- “It is basically free” without enumerating permissions, integration, tests, and maintenance.
- Hand-building an artifact to bypass a real gate.
- Escalating an avoidable dependency that a rescope could remove.
- Gold plating because the builder is already in the code.
- Trusting “almost done” without pricing the remaining work.
- Building speculative capability for a future case.
- Marking an item complete when its acceptance criteria remain open.
- Calling code shipped when no live consumer receives its output.
- Writing changelog prose into the ticket description instead of keeping the body current.

## Output

```text
Core outcome: [consumer-visible value]
Blocked part: [core or separable]
Decision: [ship, split, cut, or escalate]
Minimal path: [smallest safe implementation]
Carved-out increment: [scope and real gate]
Acceptance: [criteria for the core]
Record: [authorized comment/description change or proposed text]
```

Do not perform Linear, repository, or ADR writes unless the user's request authorizes those changes. A rescope recommendation alone is read-only.
