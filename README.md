# A28 Web Tester

## Overview

A reusable coding-agent skill for focused browser-based web and UI/UX testing, with an `agents/openai.yaml` metadata file for Codex. Maintained by adhit28.

## Why Use It

Use this skill when static code review is not enough to establish whether an interface works for users. It exercises real user flows in an available browser, captures reproducible browser, console, network, and screenshot evidence, and keeps a default pass focused on the highest-risk routes rather than implying exhaustive coverage.

## What It Helps With

- Testing critical user flows in a real browser
- Checking broken or wrong links
- Finding blockers, broken controls, scroll issues, and animation problems
- Reviewing responsive behavior and basic accessibility
- Capturing console, network, screenshot, and reproduction evidence
- Keeping default scope focused unless a full audit is requested

## Use in Codex

Invoke the skill from Codex:

```text
$a28-web-tester test this app for broken links, blockers, scrolling, animations, and confusing UX
```

For other LLM runtimes, use the same core `SKILL.md` workflow and check `adapters/` for runtime-specific notes.

For cross-browser testing, ask explicitly:

```text
$a28-web-tester run a cross-browser smoke test for this checkout flow
```

## Requirements and Scope

Use whatever browser tooling is already available. For Playwright-based browser checks, install browsers only when needed and approved:

```bash
npx playwright install
npx playwright install firefox webkit
```

Without a runnable target or browser access, the skill cannot establish browser behavior; it should report that coverage as untested. Cross-browser coverage is performed only when requested and supported by available browsers.

## Workflow references

- [Anthropic webapp-testing](https://github.com/anthropics/skills/blob/main/skills/webapp-testing/SKILL.md#reconnaissance-then-action-pattern) informed the rendered-page inspection step before selecting and exercising controls.
- [Microsoft Playwright CLI skill](https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/tools/skills/playwright-cli/SKILL.md#snapshots) informed the use of fresh snapshots and semantic locators to identify interactive controls as the page changes.

## AI Model Support

This package declares no model-specific requirement. In Codex, use the model configured for the session, provided it can load skills. Outside Codex, a coding agent may use the Markdown instructions when it can read `SKILL.md` and access a browser or browser-automation tool. The skill does not add model capabilities, browser binaries, credentials, or permissions.

## Repository Topics

Suggested GitHub topics:

```text
ai-skill codex-skill claude-skill web-testing ui-ux qa playwright accessibility
```
