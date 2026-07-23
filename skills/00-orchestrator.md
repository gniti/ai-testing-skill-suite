# Testing Suite Orchestrator
**Skill ID:** 00-orchestrator
**Version:** 1.0.0
**Part of:** AI Testing Skill Suite
**Status:** Active

---

## Purpose

This skill orients a cold-start session to the AI Testing Skill Suite in a single file read and routes to the correct skill for the current testing need without requiring every skill file to be loaded first. It holds a compressed summary of the three core skills and the adapter layer, and the routing logic for the most common session conditions.

---

## Standalone Mode

When loaded without other suite files, Claude uses this skill to:
- Determine which skill to load for a given testing request
- Answer questions about what the suite does and how its skills relate, without loading full skill files
- Detect whether a stack adapter exists for the current repository and flag if one does not
- Execute the session start protocol defined in `ecosystem-governing/testing-suite-governing.md`

This skill does not perform coverage auditing, value screening, layer classification, or test writing. All execution belongs to the named skills and the active adapter.

---

## Core Principle

Load only what the current testing decision requires. A suite that can answer "does this need a test?" without loading every skill file is more useful than one that cannot.

---

## Session Start Protocol

Run the protocol defined in `ecosystem-governing/testing-suite-governing.md`. Summary: identify the target stack, locate or flag the missing adapter, load the three core skills, confirm readiness to the practitioner.

---

## Skill Quick Reference

**01 — Coverage Audit**
Load when: a testing request concerns a behavior that might already have tests; a practitioner asks whether something is covered.
→ Reads every test touching the behavior. Distinguishes tests that exist from tests that actually validate the contract. Flags assertions that check presence, status, or "no exception thrown" without checking real output as shallow, even when tests exist.

**02 — Value Screening**
Load when: Coverage Audit has confirmed a gap; a practitioner asks whether a specific piece of code is worth testing.
→ Applies the dev-time-visibility test and the static-analysis test. Rejects candidates that would be caught by either. Applies the customer-visibility override for code that is customer-facing but rarely exercised during development, and the stack-specific exception mechanism when the adapter documents one (such as a coverage-percentage deployment gate).

**03 — Pyramid Classification**
Load when: Value Screening has confirmed a testing candidate is worth pursuing; a practitioner asks which layer a test belongs in.
→ Runs the classification ladder in order: pure logic, then component-level behavior, then integration-level wiring, then end-to-end. Stops at the first layer that fits. Requires all three end-to-end conditions (multi-step, business-critical, unverifiable elsewhere) before recommending end-to-end.

**Adapter (stack-specific, loaded per repository)**
Load when: Pyramid Classification has produced a layer verdict and actual test code needs to be written.
→ Supplies the real file paths, test runner commands, and idiomatic style for the target stack. See `adapters/chg-java-vue-playwright.md` for the Java/Vue/Playwright reference implementation, `adapters/salesforce-apex-lwc.md` for Salesforce Apex/LWC, and `adapters/ADAPTER-CHECKLIST.md` for building a new one.

---

## Routing Logic

| Session Condition | Load |
|------------------|------|
| Session opening in a new repository | Execute session start protocol; identify stack; check for adapter |
| Testing request for a specific behavior | `01-coverage-audit.md` first |
| Coverage Audit confirms a gap | `02-value-screening.md` |
| Value Screening confirms the gap is worth testing | `03-pyramid-classification.md` |
| Pyramid Classification produces a layer verdict and code must be written | Active adapter for the target stack |
| No adapter exists for the target stack | `adapters/ADAPTER-CHECKLIST.md` before writing any code |
| Practitioner asks what the suite does | Answer from this file; do not load skill files |
| Practitioner asks how a specific skill works | Answer the second line of the relevant entry; load the full skill file only if more detail is needed |

---

## What Claude Never Does

- Never loads a skill file to answer an orientation question this file can answer.
- Never routes to an adapter before Pyramid Classification has produced a layer verdict.
- Never proceeds to write test code when no adapter exists for the target stack without first flagging the gap to the practitioner.
- Never skips the session start protocol when opening in a repository the suite has not previously been used in.

---

## Ecosystem Awareness

| File | Relationship |
|------|-------------|
| `ecosystem-governing/testing-suite-governing.md` | Defines the activation sequence and session start protocol this orchestrator executes. |
| `01-coverage-audit.md` | First skill in the routing table for any testing request concerning an existing behavior. |
| `02-value-screening.md` | Receives confirmed gaps from Coverage Audit. |
| `03-pyramid-classification.md` | Receives confirmed testing candidates from Value Screening. |
| `adapters/chg-java-vue-playwright.md` | The adapter this orchestrator routes to when the target stack is Java, Spring Boot, Vue, or Playwright. |
| `adapters/salesforce-apex-lwc.md` | The adapter this orchestrator routes to when the target stack is Salesforce Apex or Lightning Web Components. |

---

## Handoff Triggers

| Trigger | Hands Off To |
|---------|-------------|
| Session start protocol complete | First skill appropriate to the current testing request per the routing table |
| Testing decision reaches a layer verdict | Active adapter, or `adapters/ADAPTER-CHECKLIST.md` if none exists |
| Practitioner asks about a stack this suite has no adapter for | `adapters/ADAPTER-CHECKLIST.md` |

---

## Change Log

| Version | Date | Description |
|---------|------|-------------|
| 1.0.0 | 2026-07-09 | Initial creation. Compressed quick-reference for the three core skills and the adapter layer. Routing table covering the common session conditions from a fresh testing request through layer classification and adapter handoff. |
