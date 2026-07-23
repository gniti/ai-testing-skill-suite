# Building a New Stack Adapter

This checklist governs how to build a new adapter for a stack this suite does not yet cover, such as Salesforce or Node.js. Follow it against a real, accessible codebase. Do not build an adapter from invented examples.

---

## Why This Rule Exists

The reference adapter, `chg-java-vue-playwright.md`, is credible because every example in it was found by actually reading real test files in a real repository. A fabricated adapter, built without a real codebase to investigate, would have to invent its examples. That directly violates this suite's own design decision that every example is drawn from an actual investigation, never a placeholder. An invented adapter is not a faster version of a real one. It is a different, weaker thing.

---

## Prerequisites

- Read access to a real, representative repository written in the target stack
- Enough familiarity with the target stack's testing tools to identify its unit, component, integration, and end-to-end layers

If either prerequisite is missing, stop. Do not proceed with guessed content.

---

## The Process

**Step 1 — Identify the four layers in the target stack.** Find the actual tool used for unit tests, the actual tool for component-level tests if the stack has a distinct one, the actual tool for integration tests, and the actual tool for end-to-end tests. Name the real commands that run each.

**Step 2 — Find the real test directory conventions.** Locate where each layer's tests actually live in the target repository. Do not assume a convention from another stack transfers.

**Step 3 — Run a real Coverage Audit.** Pick an actual behavior in the target repository that has existing tests. Read those tests. Find at least one real example of either deep coverage or shallow coverage, the same way the CHG adapter's six-tests-checking-only-status-200 example was found.

**Step 4 — Run a real Value Screening pass.** Pick an actual piece of code in the target repository. Apply the dev-time-visibility test and the static-analysis test to it. Record a real rejection example and, if one exists, a real acceptance example.

**Step 5 — Check for a stack-specific exception.** Ask whether the target stack has a structural constraint that creates a legitimate exception to Value Screening's default rule, the way a Salesforce org's minimum Apex coverage percentage for deployment creates a documented exception. Not every stack has one. Do not invent one if none exists.

**Step 6 — Run a real Pyramid Classification.** Pick an actual testing requirement in the target repository. Apply the classification ladder. Record which layer it landed in and why.

**Step 7 — Write the adapter file.** Follow the exact section structure of `chg-java-vue-playwright.md`: Purpose, Test Directory Conventions, Style Conventions, Real Examples From This Codebase, Stack-Specific Notes for Value Screening, What Claude Never Does, Ecosystem Awareness, Handoff Triggers, Change Log.

**Step 8 — Confirm no core skill was edited.** Adapters supply detail. They never change the verdict logic in `01-coverage-audit.md`, `02-value-screening.md`, or `03-pyramid-classification.md`. If building this adapter revealed a genuine gap in a core skill's reasoning, that is a signal to revise the core skill directly, not to route around it inside the adapter.

---

## What a Completed Adapter Must Have

- At least one real Coverage Audit example with a specific bug class it would catch or miss
- At least one real Value Screening rejection example
- The real test directory paths and runner commands for all four layers, or a documented reason a layer does not apply to this stack
- An explicit statement of whether a stack-specific Value Screening exception exists, and what it is if so
- Zero invented examples

---

## What Claude Never Does

- Never writes an adapter section under "Real Examples" using a hypothetical or invented scenario.
- Never publishes an adapter without having read actual test files in the target repository.
- Never copies an example from a different adapter and relabels it for the new stack.
- Never edits a core skill file to accommodate a new stack. A new stack is always a new adapter file.

---

## Change Log

| Version | Date | Description |
|---------|------|-------------|
| 1.0.0 | 2026-07-09 | Initial creation. Eight-step process requiring a real target codebase at every step. Completion checklist and explicit prohibition on invented examples. |
