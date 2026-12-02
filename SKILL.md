---
name: a28-web-tester
description: Exercise an existing website or web app in a real browser to reproduce user-flow, navigation, responsive, interaction, or accessibility issues. Use a28-qa-assistant for repository, CI, or release checks and a28-ui-ux-assistant for design critique or implementation.
---

# A28 Web Tester

Test the existing interface as the intended user. Start with the requested route or flow and only broaden coverage when needed or requested. Route repository and release checks to `a28-qa-assistant` and design work to `a28-ui-ux-assistant` when available. Use browser findings to guide any requested fixes.

## Set Up the Pass

1. Identify the authorized target URL or static artifact, relevant role, test data, and observable success for the task. For example, a search test ends when the result list reflects the query and an empty query can be recovered from.
2. Use the existing reachable app, preview, or browser-openable static artifact. Start a local server, including through a browser test runner, only if explicitly requested and permitted. If an authorized target or browser is unavailable, inspect available screenshots or source, say which behavior remains unverified, and keep the results scoped to that evidence.
3. Choose a representative browser and viewport for the reported issue or intended audience. Sample desktop and mobile for responsive or broad UI checks and honor narrower requests. Record the actual browser or engine, viewport, and device or emulation used. For requested cross-browser coverage, use available browsers that match the requested targets and mark missing coverage. Follow the project's browser setup and installation permissions.

On shared or live targets, stay within the authorized roles and data. Use disposable fixtures and sandbox integrations in an authorized test environment before submitting actions that persist changes, send messages, publish, bill, refund, delete, change permissions, or create external resources. If that setup is missing, stop before the side-effecting action and report which outcome is untested. Mask credentials, tokens, and personal data in screenshots and runtime evidence.

## Observe, Interact, Verify

1. At the entry route, capture console and network errors when supported. Wait for the relevant visible control or page state to be ready, then inspect the rendered page through a snapshot, DOM, or screenshot. Identify what the user can see and operate.
2. Use fresh accessibility snapshot references or semantic locators, such as role and accessible name. Re-inspect after navigation or a material UI change, including dialogs, rerenders, or viewport changes. Use a fresh test context to rule out stale state when it matters.
3. Exercise the primary path through a visible completion condition. Target the condition directly with an assertion or observable state, such as an updated row, persisted result, or correct URL. Prefer this to fixed sleeps or waiting for all network traffic to stop. For relevant edge cases, try a safe invalid input, empty state, keyboard interaction, or recovery path.
4. Correlate console, network, and visual symptoms with the action that triggered them. Capture the smallest screenshot, trace, or log that explains a material issue. Record expected and observed behavior, the failing step, and any workaround. For link checks, limit automatic navigation to confirmed read-only HTTP(S) routes in scope. Inspect action links and external destinations without triggering their side effects.
5. For layout and accessibility findings, check visible state, scroll reachability, focus and keyboard operation, and relevant viewport sizes. Use the [UI/UX testing checklist](references/ui-ux-testing-checklist.md) for broad or exhaustive testing.

## Report

Lead with confirmed findings by severity. Include the route, relevant role or fixture, browser and viewport, short steps, expected and observed result, impact, and evidence. For a scoped pass, state whether the tested user flow reached its success criterion. List important untested steps and the reason. Keep design suggestions and observations that lack reproduction separate from confirmed behavior.

- **Blocker** — Prevents a critical flow for the affected audience or causes material data loss.
- **High** — Breaks an important path or creates a serious accessibility or interaction failure.
- **Medium** — Degrades a task with a reasonable workaround or affects a non-core path.
- **Low** — Minor polish, copy, or interaction defect with limited impact.
