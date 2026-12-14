---
name: a28-web-tester
description: Exercise an existing website or web app in a real browser to reproduce user-flow, navigation, responsive, interaction, or accessibility issues. Use a28-qa-assistant for repository, CI, or release checks and a28-ui-ux-assistant for design critique or implementation.
---

# A28 Web Tester

Test the interface as the intended user. Start with the requested flow. Broaden only as needed or requested. Use findings to guide requested fixes. When available, use `a28-qa-assistant` for repository or release checks and `a28-ui-ux-assistant` for design work.

## Choose coverage

- **Reproduction.** Match the reported route, role, state, browser and viewport. Isolate the smallest repeatable failure.
- **Smoke test.** Follow the critical path to visible success. Try a relevant safe invalid input, empty state or recovery.
- **Responsive review.** Check desktop and mobile unless a narrower scope is requested. Verify intermediate sizes around relevant layout changes.
- **Comprehensive audit.** Use the [UI/UX testing checklist](references/ui-ux-testing-checklist.md) for broad or exhaustive coverage. Include representative desktop and mobile flows and track gaps.

## Set boundaries

Identify the authorized URL or static artifact, test data, role and observable success. Use an existing reachable app, preview or browser-openable file. Start a local server, including via a test runner, only when explicitly requested and permitted. If the target or browser is unavailable, inspect available screenshots or source. Mark unverified interactions and limit conclusions to observed evidence.

Follow project browser setup and installation permissions. Choose representative browsers and viewports. For cross-browser requests match requested targets and report unavailable coverage. Record the actual engine, viewport and device or emulation.

Respect authorized roles and data on shared or live targets. Actions that persist changes, message, publish, bill, refund, delete, change permissions or create external resources require an authorized test environment, disposable fixtures and sandbox integrations. Otherwise stop before submission and report the untested outcome. Mask credentials, tokens and personal data in captured evidence.

For every new file, follow project instructions, tooling and nearby examples for naming and placement. Reuse folders and leave unrelated files in place.

Store screenshots, traces and logs in a private task folder outside the project. Separate before/after evidence by phase. Report inline by default. Reuse the project’s existing external report folder and layout across skills. Otherwise save requested HTML reports with unique names under the sibling `<project>-reports/web-test/YYYY-MM-DD/`. Keep evidence and reports out of commits.

## Exercise and observe

1. Capture console and network errors from entry when supported. Wait for the relevant visible control or state. Inspect the rendered page through a snapshot, DOM or screenshot.
2. Use fresh accessibility references or semantic locators such as role and accessible name. Reinspect after navigation, dialogs, rerenders, viewport changes or other material changes. Try a fresh context when stale state may matter.
3. Assert the visible completion condition directly, such as an updated row, persisted result or correct URL. Avoid fixed sleeps and global network-idle waits. Check scroll reachability, visibility, keyboard operation and focus for relevant layout and accessibility issues.
4. Correlate visual, console and network symptoms with the triggering action. Capture the smallest useful screenshot, trace or log. For link checks, automatically navigate only confirmed read-only HTTP(S) routes in scope. Inspect action links and external destinations without triggering side effects.

## Report

State whether the flow reached its success criterion. Lead with confirmed findings by severity. Include route, role or fixture, browser, viewport, short steps, expected and observed results, failing step, impact, evidence and available workaround. Name important untested steps and reasons. Separate design suggestions and unreproduced observations from confirmed behavior.

- **Blocker** — Prevents a critical flow for the affected audience or causes material data loss.
- **High** — Breaks an important path or causes a serious accessibility or interaction failure.
- **Medium** — Degrades a task with a reasonable workaround or affects a non-core path.
- **Low** — Minor polish, copy or interaction defect with limited impact.
