# Adapter: Salesforce Apex / Lightning Web Components
**Adapter ID:** salesforce-apex-lwc
**Version:** 1.1.0
**Part of:** AI Testing Skill Suite
**Reference Source:** chg-fox-monolith (github.com/chghealthcare/chg-fox-monolith)
**Status:** Active

---

## Purpose

This adapter supplies the stack-specific detail the three core skills need to produce actual test code for a Salesforce Classic metadata monolith: Apex classes and triggers, and Lightning Web Components. Every example below is drawn from an actual investigation of `chg-fox-monolith` (~1,383 Apex classes under `force-app/main/default/classes`, 635 of them `*Test.cls`), not invented. Use `adapters/chg-java-vue-playwright.md` as the structural pattern this adapter follows; use this file itself as the pattern for a different Salesforce org whose conventions diverge.

---

## Test Directory Conventions

| Layer | Path | Runner |
|---|---|---|
| Pure logic ("unit") | `force-app/main/default/classes/*Test.cls` — any test method whose class under test issues no SOQL, DML, or callout | `sf apex run test --tests <ClassName>` (ad hoc), or bundled into the deploy pipeline below |
| Component | `force-app/main/default/lwc/<componentName>/__tests__/*.test.js` | `npm run test:unit` (`sfdx-lwc-jest`); `npm run test:lwc` scopes to `force-app/main/default/lwc` only |
| Integration | `force-app/main/default/classes/*Test.cls` — any test method whose class under test issues SOQL, DML, or a callout | Same Apex runner as pure logic; there is no separate command |
| End-to-end | Not present in this repository yet | N/A today. Playwright is the designated tool for when this layer is introduced — see "End-to-End Layer: Introduction Policy" below. Do not invent example paths or commands for it before it actually exists. |

**Stack-specific nuance not present in the reference adapter:** unlike a stack with a distinct tool per layer, every Apex test in this repo — pure-logic or integration — runs through the identical mechanism: `sf project deploy start --test-level RunSpecifiedTests|RunLocalTests|RunAllTestsInOrg` (see `Deployment/deploy.sh`), which is also how `Tools/`-driven CI triggers tests. The layer a given Apex test belongs to is determined entirely by what its test body touches (DML/SOQL/callout vs. none), never by which command runs it. Do not use "which runner invokes this" as a signal when classifying an Apex test's layer in this stack; it is always the same runner.

---

## End-to-End Layer: Introduction Policy

No end-to-end tooling exists in `chg-fox-monolith` today. This section documents intent, not a verified convention — do not treat it as equivalent to the real, evidence-backed rows above, and never fabricate example Playwright code or file paths under "Real Examples From This Codebase" for a layer that doesn't exist yet.

**When to introduce it.** Playwright is the designated tool once a genuine end-to-end candidate exists. Per `03-pyramid-classification.md`, that means a requirement must satisfy all three step-4 conditions at once — spans multiple steps/screens that can't be exercised independently, sits on a business-critical or compliance/revenue path, and no lower layer (pure-logic Apex, LWC component test, or integration-level Apex) can verify it. Run the disqualifier checklist first: most requirements that look like they need browser automation on this stack resolve at the Apex integration layer instead, since so much of this codebase's behavior is already SOQL/DML-backed.

**Where it will live.** Undecided. Two real options exist and the choice hasn't been made:
- Inside `chg-fox-monolith` itself (e.g. a new `e2e/` folder), matching how the reference adapter's stack keeps Playwright alongside the app it tests.
- A separate, dedicated e2e repo, since Playwright here would drive a live Salesforce org/sandbox through the browser rather than anything this repo builds — closer to QA automation against a deployed target than to app-repo-local tests.

Decide this when the first real candidate shows up, based on who owns e2e (dev team vs. a separate QA/SDET function) and how CI should gate on it. Do not default to one silently.

**Before writing the first real Playwright test for this stack:** re-run the relevant steps of `ADAPTER-CHECKLIST.md` (directory convention, style convention, one real classification example) against whatever gets built, and replace this section's guidance with real, evidence-backed content — the same way the other three layers in this adapter are documented.

---

## Style Conventions

**All Apex test classes.** Annotated `@isTest` (class and method), named `<ClassUnderTest>Test.cls` — mirroring the class it covers, per this repo's `CLAUDE.md`. A legacy `*_Test.cls` underscore form exists on 11 of 635 test classes; the repo's own documentation says not to introduce more of it. Match the modern form on any new test.

**Test data setup.** Wrap test bodies in `System.runAs(TestUtility.getDefaultUser())` (or `TestUtility.getSystemAdminUser()` / `TestUtility.getDefaultUserPerm()` for role-specific paths) to run under a realistic permission set rather than the deploying admin's full-access context. Bracket the code under test in `Test.startTest()` / `Test.stopTest()` so its governor limits are reset and asynchronous work (`@future`, Queueable, Batch) executes synchronously before assertions run.

**Callout mocking.** Use `Test.setMock(HttpCalloutMock.class, new <SomeName>Mock())` implementing `HttpCalloutMock`, branching the mock's `respond()` on `req.getEndpoint()` — see `ClientAddressVerificationBatchJobTest.AddressServiceTestCalloutMock`. Never let a test perform a live callout.

**Assertions.** This codebase mixes the legacy `System.assertEquals(...)` / `system.assertEquals(...)` (Apex identifiers are case-insensitive; both cases appear) with the newer `Assert.areEqual(...)` / `Assert.isFalse(...)` style. Read a neighboring test in the same package before choosing which to match — do not assume one has fully replaced the other across the codebase.

**LWC component tests.** Mock any `@salesforce/apex/<Controller>.<method>` import with `jest.mock('@salesforce/apex/...', () => ({ default: jest.fn() }), { virtual: true })` — the `{ virtual: true }` option is required because the module doesn't physically exist outside a real org. Create the component with `createElement` from `@lwc/engine-dom`, append it to `document.body`, and assert on dispatched custom events (e.g. `lightning__showtoast`, `lightning__closeactionscreen`) captured via `element.addEventListener(...)` + `jest.fn()` — not on internal component state. See `lettersButton.test.js` for the full pattern, including asserting the exact constructed `window.open` URL rather than just that `window.open` was called.

---

## Real Examples From This Codebase

**Coverage Audit finding (shallow).** `ExpenseRedirectControllerTest.cls` has three test methods (`testAssignment`, `testJob`, `testPresent`) exercising `ExpenseRedirectController.redirect()`, which branches three ways depending on whether an `Expense__c` record's `job__c`, `assignment__c`, or `present__c` lookup is populated, returning a different `PageReference` URL for each. All three tests call `controller.redirect()` (lines 92, 108, 127) and discard the return value — none assert on the returned `PageReference` or its `.getUrl()`. A swapped branch order, or a typo in one of the three hardcoded page URLs in `ExpenseRedirectController.cls`, would pass all three tests silently. This is the same shape as the CHG adapter's six-tests-checking-only-status-200 finding, and it is not isolated: a bulk scan of all 635 `*Test.cls` files found 57 with zero `assert`-family calls anywhere in the file.

**Value Screening rejection.** `SMSOptOut.trigger` is a single line: `SMSOptOutHandler.onSMSOptOutEvent(Trigger.new);` — no branching, no conditional logic of its own (the same shape holds for `AccountTrigger.trigger` → `new DomainAccounts().triggerHandler()` and `HospitalPrivilegeAfterTrigger.trigger` → `HospitalPrivilegeEventManager.flowCOVIDFields(Trigger.new)`). Rejected as not worth a dedicated trigger-level test: a broken method name or argument here fails Apex compilation immediately (caught by the static-analysis test), and `SMSOptOutHandlerTest.testSMSOptOutEventSubscription` already calls `SMSOptOutHandler.onSMSOptOutEvent(...)` directly with the identical argument shape the trigger passes, so the logic path is already asserted.

**Value Screening acceptance.** `ClientAddressVerificationBatchJob.finish()` only sends a "bad addresses" internal notification email when `Datetime.now().hour() == 13` — i.e., only during one specific hour of whichever day the nightly batch happens to run. This branch is invisible during normal development: no developer manually clicks through to trigger a scheduled batch's `finish()` method at a specific hour, and static analysis cannot tell you whether the hour-gate or the `Run_Address_Verification_Flows__c.Enabled__c` kill switch actually fires correctly. Accepted as test-worthy, and it already has a real test: `ClientAddressVerificationBatchJobTest.testBatchJob` inserts accounts with unverified addresses, mocks the address-verification callout, runs the batch via `Database.executeBatch`, and asserts `Internal_Email__c` count equals 1 — the actual side effect, not just that the batch ran without throwing.

**Pyramid Classification verdict.** `DateUtil.cls` (~15 static methods: month/date parsing, MM/YYYY and MM/DD/YYYY validation, Julian date conversion) issues zero SOQL, zero DML, and zero callouts across the entire class — it classifies as the pure-logic/unit layer by the classification ladder's first rung. `DateUtilTest` shows both the right and the wrong way to test it side by side: three of its four test methods (`testGetFormattedDate`, `testJulianDateConversion`, `testUTCConversion` — 7 assertions total) correctly need no org data and use none. Its fourth and largest method, `testDateUtil`, wraps all 18 of its assertions in `System.runAs(TestUtility.getDefaultUser())` and calls `PrepTestDataUtils.insertContact()` (a DML insert), even though only one of those 18 assertions (`getDateTimeDifference`, which needs a real `CreatedDate`) actually requires it — the other 17 (`isValidMMYYYY`, `isValidMMDDYYYY`, `convertMonthNameToInt`, date-format conversions) needed no org data and were needlessly coupled to integration-level setup anyway. When writing a new pure-logic test in this codebase, do not reflexively copy a neighboring test method's `System.runAs` + DML scaffolding if the specific assertion being added does not itself require persisted data — split it into its own DML-free method the way this file's other three methods already do.

---

## Stack-Specific Notes for Value Screening

This stack has the documented exception: Salesforce enforces a minimum org-wide Apex code coverage percentage (75%) as a condition of deploying to production. `Deployment/deploy.sh` parses `runTestResult.codeCoverageWarnings` from `sf project deploy start`'s JSON output and fails the deploy if present. This means a piece of code that Value Screening's default dev-time-visibility and static-analysis tests would otherwise reject may still need a minimal test purely to keep the org above the coverage threshold. Mark any such test explicitly as gate-only in a code comment or PR description — it is not evidence the code is well-tested, only that the org can deploy. Do not let a gate-only test's existence suppress a real Value Screening acceptance finding elsewhere in the same class.

---

## What Claude Never Does (Adapter-Specific)

- Never writes a dedicated test for a single-line trigger dispatch in this codebase without first checking whether the invoked handler already has its own test class covering the identical call.
- Never assumes `Assert.areEqual` has fully replaced `System.assertEquals` in this codebase, or vice versa — check a neighboring test in the same file/package first.
- Never performs a live HTTP callout in a test; always mock via `Test.setMock(HttpCalloutMock.class, ...)`.
- Never mocks an `@salesforce/apex` import without `{ virtual: true }` in an LWC Jest test — the import path does not exist as a real module outside an org.
- Never classifies an Apex test's layer by which command runs it in this stack; every Apex test runs through the same `sf project deploy` / `sf apex run test` mechanism regardless of layer.
- Never claims this repository has end-to-end test coverage; no such tooling exists here as of this adapter's writing.
- Never introduces Playwright, or writes an example against it, until a specific requirement has actually passed all three of Pyramid Classification's step-4 conditions — introducing it "just in case" inverts the pyramid this suite exists to prevent.
- Never picks a repo location for e2e tests unprompted; that decision is explicitly open (see "Where it will live" above) and belongs to the practitioner.

---

## Ecosystem Awareness

| File | Relationship |
|------|-------------|
| `../skills/01-coverage-audit.md` | Supplies the shallow-assertion reasoning the `ExpenseRedirectControllerTest` finding above applies; the 57-file zero-assertion scan is this adapter's evidence that the pattern is systemic, not a one-off. |
| `../skills/02-value-screening.md` | This adapter's rejection and acceptance examples apply that skill's dev-time-visibility and static-analysis tests; the Apex coverage-gate exception that skill already documents generically (line 86) is confirmed concretely here via `Deployment/deploy.sh`'s `codeCoverageWarnings` handling. |
| `../skills/03-pyramid-classification.md` | Supplies the layer ladder this adapter converts into actual file paths and runners; the `DateUtil` finding is a real instance of that ladder's first rung (pure logic) being misclassified in practice. |
| `ADAPTER-CHECKLIST.md` | The process this adapter followed: real repository clone, real test files read, real coverage/value/classification findings recorded before writing this file. |
| `chg-java-vue-playwright.md` | The structural pattern this adapter's section layout follows. |

---

## Handoff Triggers

| Trigger | Hands Off To |
|---------|-------------|
| Test code is generated for this stack | Return the generated test to the practitioner in the conventions documented above |
| A testing need looks like it needs end-to-end browser coverage | Run the disqualifier checklist and lower-layer ladder first; most candidates resolve at unit/component/integration. Only if all three step-4 conditions hold, apply the "End-to-End Layer: Introduction Policy" above — and flag that the repo location for e2e tests is still an open decision. |
| The first real Playwright test is written for this stack | Re-run the relevant `ADAPTER-CHECKLIST.md` steps and replace the Introduction Policy section with real, evidence-backed conventions |
| A test is being added solely to satisfy the org-wide coverage percentage | Mark it gate-only per the Value Screening exception above; do not present it as a value-adding test |

---

## Change Log

| Version | Date | Description |
|---------|------|-------------|
| 1.0.0 | 2026-07-16 | Initial creation. Extracted from a real investigation of `chg-fox-monolith`. Test directory conventions for Apex (pure-logic and integration share one runner) and LWC Jest, confirmed absence of an end-to-end layer, four real examples (one shallow-coverage finding backed by a 57-file zero-assertion scan, one rejection, one acceptance, one pyramid-classification misclassification), and confirmation of the Apex org-wide coverage-percentage deployment gate already documented generically in `02-value-screening.md`. |
| 1.1.0 | 2026-07-31 | Added the "End-to-End Layer: Introduction Policy" section naming Playwright as the designated (not-yet-implemented) e2e tool, gated on Pyramid Classification's unanimous three-condition rule. Re-confirmed Playwright is still absent from `chg-fox-monolith` before writing this. Left the e2e test repo location (same repo vs. dedicated e2e repo) explicitly undecided per practitioner input, rather than assuming one. No real examples added for this layer — none exist yet. |
