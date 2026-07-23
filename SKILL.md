---
name: ai-testing-skill-suite
description: Decide what to test, whether it is worth testing, which layer it belongs in, and how to write it in the target stack's idiomatic style. Use when building or improving an AI testing agent for any codebase, auditing existing test coverage for gaps and shallow assertions, deciding whether a piece of code deserves a test, or classifying a testing need into unit, component, integration, or end-to-end layers. The core decision logic is stack-agnostic; adapters supply stack-specific file paths, tools, and style patterns.
---

# AI Testing Skill Suite

A stack-agnostic testing discipline extracted from a real production build, then generalized so any team, on any stack, can adopt the same decision-making without duplicating the reasoning per repo.

---

## Where This Came From

This suite was extracted from an AI testing agent built for `chg-letters-hub-service`, a Java/Spring Boot backend with a Vue/Vuex frontend and Playwright end-to-end tests. That agent audited real test files, found six integration tests that asserted only HTTP status 200 without checking response content, found a Vuex mutation with no branching logic that did not deserve a test, and traced a circular dependency in the frontend auth module that had silently blocked component testing for over a year. The reasoning behind those findings did not depend on Java or Vue. This suite separates that reasoning from the CHG-specific file paths and tools, so the same reasoning can drive a testing agent for a different stack.

---

## When to Use This Suite

Load this suite when:

- Building a new testing agent for a repository that does not have one yet
- Auditing existing test coverage for a specific behavior across a codebase
- Deciding whether a piece of code deserves a test at all
- Classifying a testing need into unit, component, integration, or end-to-end
- Writing a stack-specific adapter for a language or framework not yet covered

This suite governs testing decisions for any domain. It is not tied to CHG, to Java, or to any single stack.

---

## Quick Start

### Adopting This Suite in a New Repository

1. Load `skills/00-orchestrator.md` to route to the skill matching the current need.
2. Load `skills/01-coverage-audit.md`, `skills/02-value-screening.md`, and `skills/03-pyramid-classification.md`. These three apply as written, regardless of stack.
3. Check `adapters/` for an existing adapter matching the target stack. Load it alongside the three core skills.
4. If no adapter exists for the target stack, open `adapters/ADAPTER-CHECKLIST.md` and build one using `adapters/chg-java-vue-playwright.md` as the reference pattern.

### Building a New Stack Adapter

Follow `adapters/ADAPTER-CHECKLIST.md`. Do not write a new adapter from invented examples. Investigate the real target codebase the same way the CHG adapter was built: read the actual test files, find actual gaps, trace actual bugs.

---

## Skill Directory

| Skill | File | Governs |
|-------|------|---------|
| Orchestrator | `skills/00-orchestrator.md` | Routes to the correct skill for the current session state |
| Coverage Audit | `skills/01-coverage-audit.md` | Whether existing tests actually cover a behavior, including assertion depth |
| Value Screening | `skills/02-value-screening.md` | Whether a piece of code is worth testing at all |
| Pyramid Classification | `skills/03-pyramid-classification.md` | Which test layer a testing need belongs in |
| CHG Adapter (reference) | `adapters/chg-java-vue-playwright.md` | Stack-specific file paths, runners, and style for Java, Spring Boot, Vue, and Playwright |
| Salesforce Adapter | `adapters/salesforce-apex-lwc.md` | Stack-specific file paths, runners, and style for Salesforce Apex and Lightning Web Components (reference source: `chg-fox-monolith`) |
| Adapter Checklist | `adapters/ADAPTER-CHECKLIST.md` | The repeatable process for building a new adapter for a stack not yet covered |

---

## Ecosystem Governing File

`ecosystem-governing/testing-suite-governing.md` ties the three core skills and any adapter together, defines the handoff sequence between them, and documents the stack-agnostic versus stack-specific boundary.

---

## Design Decisions

- The three core skills contain no file paths, no tool names, and no language-specific syntax.
- Every stack-specific detail lives in an adapter file. A core skill is never edited to accommodate one stack.
- A new stack is a new adapter file, never a modification to a core skill.
- Every example in this suite is drawn from an actual investigation of a real codebase, not an invented placeholder.
- This suite does not write skill files, define structural standards, or govern skill versioning. Those disciplines belong to `skill-ecosystem-creator`, the framework used to build this suite.

---

## Relationship to `skill-ecosystem-creator`

This suite was built using the scoping, anatomy, and writing standards defined in the `skill-ecosystem-creator` framework. That framework governs how to build skill files for any domain. This suite is one product of that framework, specialized for testing decisions. Loading this suite does not require loading `skill-ecosystem-creator`; the two are independent once this suite is written.
