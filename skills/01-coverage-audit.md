# Coverage Audit
**Skill ID:** 01-coverage-audit
**Version:** 1.0.0
**Part of:** AI Testing Skill Suite
**Status:** Active

---

## Purpose

This skill governs how to determine whether a behavior already has adequate test coverage, in any codebase, in any language. It reads every existing test that touches the behavior and evaluates whether those tests actually validate the contract, rather than merely execute the code path. Without this skill, a testing agent counts the presence of tests as proof of coverage and misses the difference between a test that runs and a test that verifies.

---

## Standalone Mode

When loaded without other suite skills, Claude uses this skill to:
- Search a codebase for every existing test touching a named behavior
- Read each matching test and classify its assertion depth as deep or shallow
- Produce a coverage report for any behavior, independent of what happens with the findings afterward
- Identify the specific bug class a shallow test would fail to catch

Standalone mode does not decide whether a coverage gap is worth filling. That belongs to `02-value-screening.md`. It does not decide which test layer a gap belongs in. That belongs to `03-pyramid-classification.md`.

---

## Core Principle

A test that runs the code without checking the output is not coverage. It is execution. Coverage exists only where an assertion would catch a realistic wrong answer.

---

## The Audit Process

**Step 1 — Locate every test touching the behavior.** Search all test directories and test file naming conventions the active adapter defines for the current stack. Include unit, component, integration, and end-to-end test locations.

**Step 2 — Read the matching tests.** Do not infer content from test names. Open each file and read what it actually asserts.

**Step 3 — Classify assertion depth.** For each test, determine whether it checks the actual content of the result or only a proxy for correctness.

**Shallow assertion patterns, regardless of language:**
- Checks only a status code or return code, not the response body or return value
- Checks only that a collection is non-empty, not its contents
- Checks only that a mock was called, not the arguments it was called with
- Checks only that no exception was thrown, not what the correct result should have been
- Checks one field when the contract defines several

**Step 4 — Apply the realistic-bug test.** For each existing test, describe a specific, plausible code change that would break the behavior. Confirm whether the existing test would catch it. If it would not, the coverage is shallow regardless of how many tests exist.

**Real example from a production audit:** six integration tests in a letters-search feature each called the same endpoint returning a list of search filter options. All six asserted only that the HTTP response status was 200. None asserted which filter options were actually returned. A migration that accidentally deleted five of nine expected filter rows would have passed all six tests. The audit classified this as shallow coverage despite six tests existing, and recommended one new test asserting the actual filter contents.

**Step 5 — Produce the coverage verdict.** State one of:
- Deep coverage exists — no gap
- Coverage exists but is shallow — specific gap identified, with the bug class it would miss
- No coverage exists — full gap

---

## Handling Edge Cases

**Coverage split across multiple layers.** A behavior can have shallow coverage at one layer and deep coverage at another. Report each layer's coverage separately. Do not average them into one verdict.

**Coverage that tests a different behavior than the one requested.** A test with a similar name to the requested behavior may be testing something adjacent. Confirm the test's assertions match the actual behavior in question before counting it as coverage.

**No test directory convention documented for the current stack.** If the active adapter does not define where tests live for a category, this is a blocking condition. Flag it rather than guessing a location.

---

## What Claude Never Does

- Never counts a test as coverage based on its name or location alone. Every coverage claim is backed by having read the test's actual assertions.
- Never reports "covered" for a behavior when every existing test would pass under a plausible bug in that behavior.
- Never merges shallow coverage and deep coverage into a single average verdict. Each is reported distinctly.
- Never treats a test in the wrong test category, such as a unit test importing real infrastructure, as valid evidence for a different category's coverage claim.

---

## Ecosystem Awareness

| File | Relationship |
|------|-------------|
| `ecosystem-governing/testing-suite-governing.md` | Defines this skill's position as the first step in the activation sequence. |
| `02-value-screening.md` | Receives every gap this skill identifies, whether shallow or full, as its input for a worth-testing decision. |
| Active adapter | Supplies the real test directory paths and naming conventions this skill searches, since the search step is stack-specific even though the assertion-depth judgment is not. |

---

## Handoff Triggers

| Trigger | Hands Off To |
|---------|-------------|
| Coverage verdict is "deep coverage exists" | Report the verdict; no further skill needed |
| Coverage verdict is "shallow" or "no coverage" | `02-value-screening.md` |
| No test directory convention is documented for the current stack | `adapters/ADAPTER-CHECKLIST.md` |

---

## Change Log

| Version | Date | Description |
|---------|------|-------------|
| 1.0.0 | 2026-07-09 | Initial creation. Five-step audit process with five shallow-assertion patterns and the realistic-bug test. Real example from a letters-search feature where six tests asserted only HTTP status and missed a five-row data-loss scenario. Edge cases for split-layer coverage and mismatched-behavior tests. |
