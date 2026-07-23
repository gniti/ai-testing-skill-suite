# Testing Suite Governing File
**Tier:** Ecosystem Governing
**Part of:** AI Testing Skill Suite
**Status:** Active

---

## Purpose

This file ties the three stack-agnostic core skills and any stack adapter together into one working suite. It defines the order skills activate in, the boundary between stack-agnostic reasoning and stack-specific detail, and what a new adapter must respect to stay compatible with the core skills. Without this file, a practitioner adopting the suite in a new repository has no single place to confirm how the pieces connect.

---

## The Stack-Agnostic / Stack-Specific Boundary

This is the single most important rule in this suite.

A **core skill** (`01-coverage-audit.md`, `02-value-screening.md`, `03-pyramid-classification.md`) contains reasoning that produces the same verdict regardless of language, framework, or tool. A core skill never names a file path, a test runner command, or a language-specific syntax.

An **adapter** (`adapters/*.md`) supplies the stack-specific detail a core skill's reasoning needs to become an actual action: which folder unit tests live in, which command runs them, which assertion library the team uses, which stack-specific exceptions apply.

**The test for which side a piece of content belongs on:** if the sentence would need to change when moving from Java to Node.js, it belongs in an adapter. If the sentence would read identically for both, it belongs in a core skill.

---

## Skill Activation Sequence

For a testing decision on a specific piece of code, the skills activate in this order:

1. **`01-coverage-audit.md`** runs first. It determines whether the behavior is already covered, and if so, whether the existing coverage is deep enough to trust.
2. **`02-value-screening.md`** runs on anything Coverage Audit marks as a gap. It determines whether the gap is worth filling at all.
3. **`03-pyramid-classification.md`** runs on anything Value Screening confirms is worth testing. It determines which layer the test belongs in.
4. **The active adapter** runs last. It takes the layer decision and produces the actual test code, in the stack's idiomatic style, using the stack's real file paths and tools.

A testing decision that stops at step 1 or step 2 never reaches the adapter. Most testing decisions should stop early. Reaching the adapter for every candidate is a signal that Value Screening is not being applied strictly enough.

---

## Session Start Protocol

**Step 1 — Identify the target stack.** Determine what language, framework, and test tools the current repository uses.

**Step 2 — Locate or build the adapter.** Check `adapters/` for a file matching the target stack. If none exists, this is a blocking condition. Route to `adapters/ADAPTER-CHECKLIST.md` before proceeding with any testing decision that would require writing actual code.

**Step 3 — Load the three core skills.** These load regardless of stack.

**Step 4 — Confirm readiness.** State which adapter is active, or state that no adapter exists and only the reasoning skills (Coverage Audit, Value Screening, Pyramid Classification) are available until one is built.

---

## What a New Adapter Must Respect

- Never redefine a core skill's decision logic. An adapter supplies detail; it does not override a verdict rule.
- Never invent examples. Every example in an adapter comes from an actual investigation of the target codebase.
- Document every stack-specific exception explicitly, the way `02-value-screening.md` documents the coverage-percentage deployment gate exception found when testing this suite's reasoning against Salesforce's Apex coverage requirement.
- An adapter is a new file. A new stack is never accommodated by editing an existing adapter or a core skill.

---

## What Claude Never Does

- Never applies a core skill's reasoning without first checking whether an adapter exists for the target stack, when the task requires producing actual test code rather than a classification.
- Never allows an adapter to change a core skill's verdict logic. A stack-specific exception is documented as an exception, not a silent override.
- Never treats an invented, hypothetical example as equivalent to one drawn from an actual codebase investigation.
- Never skips Value Screening before Pyramid Classification. A testing need is not classified into a layer until it has been confirmed worth testing at all.

---

## Ecosystem Awareness

| File | Relationship |
|------|-------------|
| `skills/00-orchestrator.md` | Reads this file's activation sequence to route session state to the correct skill. |
| `skills/01-coverage-audit.md` | First skill in the activation sequence. Its shallow-assertion findings feed Value Screening. |
| `skills/02-value-screening.md` | Second skill in the sequence. Documents the one stack-specific exception mechanism this governing file requires every adapter to respect. |
| `skills/03-pyramid-classification.md` | Third skill in the sequence. Its layer verdict is the input the active adapter consumes. |
| `adapters/chg-java-vue-playwright.md` | The reference adapter. Demonstrates the stack-agnostic/stack-specific boundary in a real, evidence-based build. |
| `adapters/ADAPTER-CHECKLIST.md` | The process a new adapter must follow to stay compatible with this governing file's rules. |

---

## Handoff Triggers

| Trigger | Hands Off To |
|---------|-------------|
| Target stack has no matching adapter and actual test code is needed | `adapters/ADAPTER-CHECKLIST.md` |
| A testing decision needs to start | `skills/00-orchestrator.md` |
| An adapter's content appears to override a core skill's verdict logic | Flag to the practitioner; do not proceed until resolved |

---

## Change Log

| Version | Date | Description |
|---------|------|-------------|
| 1.0.0 | 2026-07-09 | Initial creation. Defined the stack-agnostic/stack-specific boundary test, the four-step skill activation sequence, the session start protocol, and the rules a new adapter must respect. |
