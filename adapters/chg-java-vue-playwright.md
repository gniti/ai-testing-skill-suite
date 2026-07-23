# Adapter: Java / Spring Boot / Vue / Playwright
**Adapter ID:** chg-java-vue-playwright
**Version:** 1.0.0
**Part of:** AI Testing Skill Suite
**Reference Source:** chg-letters-hub-service
**Status:** Active

---

## Purpose

This adapter supplies the stack-specific detail the three core skills need to produce actual test code for a Java/Spring Boot backend, a Vue/Vuex frontend, and Playwright end-to-end tests. It is the reference adapter for this suite: every example in it is drawn from an actual investigation of a real repository, not invented. Use it as the pattern to follow when building an adapter for a different stack.

---

## Test Directory Conventions

| Layer | Path | Runner |
|---|---|---|
| Unit | `src/test/java/**/unit/**/*Test.java` | `mvn test` |
| Component | `client/tests/unit/*.spec.js` | `npm run test:unit` |
| Integration | `src/test/java/**/integration/**/*IT.java` | `mvn verify` |
| End-to-end | `e2e-tests/tests/*.test.js` | `npx playwright test` |

---

## Style Conventions

**Backend unit and integration tests.** This codebase mixes JUnit 4 and JUnit 5 across different packages. Never assume one version. Read one or two neighboring test files in the same package before writing, and match whichever version is already in use there.

**Backend integration tests.** Use an embedded database rather than mocking the database layer. This codebase uses Zonky's embedded PostgreSQL rather than H2, because the schema depends on PostgreSQL-specific column types that H2 does not support.

**Frontend component tests.** This codebase uses Chai assertion syntax inside Jest test runs, not Jest's built-in `expect` matchers. Confirm the assertion library in a neighboring spec file before writing new assertions.

**End-to-end tests.** Page interactions are wrapped in a Page Object class extending a shared base class. Selectors are exposed as getters at the top of the class, not as inline strings inside action methods. Every test wraps its body in a try/catch that captures a screenshot on failure before re-throwing.

**Naming convention across all layers.** `doesExpectedBehavior_WhenGivenCondition`, for example `returns403_WhenUserLacksDivisionAccess`.

---

## Real Examples From This Codebase

**Coverage Audit finding.** Six integration tests calling `GET /v1/letters/filters` each asserted only that the HTTP response status was 200. None asserted which of the nine expected filter rows were actually present in the response body. A migration deleting rows from the underlying table would have passed all six tests silently.

**Value Screening rejection.** A Vuex mutation, `UPDATE_LAST_SEARCH_STRING`, assigned one payload value to one state field with no branching logic. Rejected as not worth testing: a broken assignment would be visible the first time a developer typed into the connected search field during normal development.

**Value Screening customer-visibility override.** A Flyway migration inserted a new logo record and renamed an existing footer label, both scoped to one specific customer division that developers do not routinely work in. Both were reclassified as test-worthy, and integration tests were added confirming the new logo's description and the renamed footer's label were both retrievable through the application's public data endpoints.

**Pyramid Classification verdict.** A requirement to filter search results by multiple division codes at once was classified as integration, not end-to-end, because the behavior could be fully verified by asserting the API response content for a request with multiple division values, with no UI interaction required.

**Pyramid Classification blocked layer.** A frontend component's routing logic could not be verified at the component-test layer because of a circular import dependency between the authentication store and the HTTP service module, discovered while attempting to write the test. The blocking dependency was documented and escalated rather than worked around, since the correct fix was in the application code, not in the test.

---

## Stack-Specific Notes for Value Screening

This stack has no coverage-percentage deployment gate. Every Value Screening decision in this stack uses the default dev-time-visibility and static-analysis tests, plus the customer-visibility override where applicable. No stack-specific exception is currently documented for this adapter.

---

## What Claude Never Does (Adapter-Specific)

- Never assumes JUnit version in this codebase. Every new backend test checks a neighboring file in the same package first.
- Never uses H2 for a backend integration test in this codebase. The schema requires Zonky's embedded PostgreSQL.
- Never uses Jest's built-in `expect` syntax in a frontend component test in this codebase without first confirming Chai is not the established convention in that specific test file's neighbors.
- Never writes a Playwright test without a try/catch capturing a failure screenshot, matching the established pattern.

---

## Ecosystem Awareness

| File | Relationship |
|------|-------------|
| `../skills/03-pyramid-classification.md` | Supplies the layer verdict this adapter converts into actual file paths and runners. |
| `../skills/02-value-screening.md` | This adapter documents no stack-specific exception to that skill's default screening; the customer-visibility override is the only override active in this stack. |
| `ADAPTER-CHECKLIST.md` | This adapter is the worked reference example the checklist points to when building a new adapter for a different stack. |

---

## Handoff Triggers

| Trigger | Hands Off To |
|---------|-------------|
| Test code is generated for this stack | Return the generated test to the practitioner in the conventions documented above |
| A test cannot be written because of a blocking issue in the application code itself | Flag the blocking issue explicitly; do not write a workaround test |

---

## Change Log

| Version | Date | Description |
|---------|------|-------------|
| 1.0.0 | 2026-07-09 | Initial creation. Extracted from a working testing agent built for chg-letters-hub-service. Test directory conventions, style conventions across four layers, five real examples drawn from an actual coverage audit and value screening session, and one blocked-layer example from a real circular dependency discovery. |
