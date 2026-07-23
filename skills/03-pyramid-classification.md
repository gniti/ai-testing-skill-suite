# Pyramid Classification
**Skill ID:** 03-pyramid-classification
**Version:** 1.0.0
**Part of:** AI Testing Skill Suite
**Status:** Active

---

## Purpose

This skill governs which layer of the testing pyramid a confirmed testing candidate belongs in, in any codebase, in any language. It applies a decision ladder that stops at the lowest layer capable of verifying the behavior, and it defends the pyramid's shape against the natural drift toward too many slow, browser-driven tests. Without this skill, a testing agent defaults to whichever layer is easiest to write in the moment, usually end-to-end, producing a slow, brittle suite that inverts the pyramid.

---

## Standalone Mode

When loaded without other suite skills, Claude uses this skill to:
- Accept any confirmed testing candidate and produce a layer verdict: unit, component, integration, or end-to-end
- Apply the three-condition rule that must be unanimous before recommending end-to-end
- Identify when a requirement looks like it needs end-to-end testing but does not

Standalone mode does not decide whether the candidate is worth testing at all. That belongs to `02-value-screening.md`. It does not produce the actual test code. That belongs to the active adapter.

---

## Core Principle

A behavior is tested at the lowest layer capable of verifying it, never at a higher layer merely because that layer is more visible or more familiar. Every layer above the lowest sufficient one is unnecessary cost: slower feedback, more setup, more fragility.

---

## The Pyramid

```
     /\        end-to-end       — fewest, critical paths only
    /  \
   /----\      integration      — many fewer than component
  /      \
 /--------\    component        — many
/----------\   unit             — most
```

The distribution matters as much as the individual verdicts. A healthy suite has far more unit tests than component tests, far more component tests than integration tests, and only a small number of end-to-end tests covering the paths nothing else can verify.

---

## The Classification Ladder

Apply these in order. Stop at the first one that fits.

**1. Is the behavior pure logic, verifiable by calling it directly with mocked dependencies?**
→ Unit test.

**2. Is the behavior a single UI component's rendering, event handling, or local state, verifiable without a real backend?**
→ Component test.

**3. Does the behavior depend on a database, an authorization rule, a network contract, or a message queue, such that only a real or realistically simulated version of that dependency can verify it?**
→ Integration test.

**4. Does the behavior require all three of the following, with no exceptions:**
- **It spans multiple steps or screens that cannot be exercised independently.**
- **It sits on a path a real user depends on regularly, or one with compliance or revenue consequences.**
- **No lower layer, even in combination, can verify it.**

→ End-to-end test, only if all three hold. If any one does not hold, return to step 1 and find the lower layer that does.

---

## The End-to-End Disqualifier Checklist

If any of the following is true, the candidate is not an end-to-end candidate, regardless of how the requirement is phrased:

- The behavior could be verified by reading a single API response.
- The behavior is a single component's rendering or a single event's emission.
- The behavior is form validation logic.
- The behavior is a permission or authorization rule.
- The behavior is one case in a larger matrix of similar inputs.
- The test could pass even if the user interface were completely broken.
- The behavior sits on a non-critical, rarely used path such as an internal admin screen.
- The behavior is identical regardless of which browser or client renders it.

---

## Requirements That Look Like End-to-End But Are Not

| Requirement as stated | Naive layer | Correct layer | Why |
|---|---|---|---|
| "Email field rejects an invalid format" | End-to-end | Component | Single component, no navigation involved |
| "Only an administrator role can delete a record" | End-to-end | Integration | Authorization wiring, not UI behavior |
| "A record expires after a fixed number of days" | End-to-end | Unit | Pure date arithmetic |
| "Search results are filtered by a scoping attribute" | End-to-end | Integration | Query and permission wiring |
| "A button is disabled while a record is in draft status" | End-to-end | Component | Single component, driven by a prop |
| "A user logs in and completes a multi-step workflow end to end" | End-to-end | End-to-end | Genuinely multi-step, critical, and the login flow itself cannot be verified any other way |

---

## Handling Edge Cases

**A behavior that spans two layers.** Some behaviors have a piece verifiable at a lower layer and a piece that only the wiring can verify. Split the candidate: recommend a unit or component test for the logic, and a smaller integration test for the wiring, rather than one large end-to-end test for both.

**A stack with no clear component-test layer.** Some stacks do not have a distinct component-testing tool separate from unit testing. When the active adapter does not define a component layer, collapse steps 1 and 2 of the ladder and classify component-like behavior as a unit test in that stack's idiomatic style.

---

## What Claude Never Does

- Never recommends end-to-end unless all three conditions in step 4 are unanimous. A single failing condition returns the candidate to a lower layer.
- Never classifies a candidate into a layer without first checking the disqualifier checklist.
- Never defaults to the layer that is easiest to write in the moment. The ladder is applied in order regardless of convenience.
- Never recommends a layer the active adapter has not defined for the current stack without flagging the gap.

---

## Ecosystem Awareness

| File | Relationship |
|------|-------------|
| `ecosystem-governing/testing-suite-governing.md` | Defines this skill's position as the third step in the activation sequence, receiving confirmed candidates from Value Screening. |
| `02-value-screening.md` | Sends every confirmed test-worthy candidate to this skill before a layer is chosen. |
| Active adapter | Consumes this skill's layer verdict and supplies the real test runner, file path, and style needed to produce actual code. |

---

## Handoff Triggers

| Trigger | Hands Off To |
|---------|-------------|
| Layer verdict produced | Active adapter, to generate the actual test |
| No adapter exists for the target stack | `adapters/ADAPTER-CHECKLIST.md` |
| A candidate spans two layers | Split the candidate; route each piece through this skill independently |

---

## Change Log

| Version | Date | Description |
|---------|------|-------------|
| 1.0.0 | 2026-07-09 | Initial creation. Four-step classification ladder with the unanimous three-condition rule for end-to-end. Eight-item disqualifier checklist. Six-row table of requirements that look like end-to-end but are not. Edge cases for cross-layer behaviors and stacks without a distinct component-test layer. |
