# A28 Web Tester

A portable AI-agent skill for focused browser-based web and UI/UX testing, with Codex/OpenAI metadata included. Maintained by adhit28.

## What It Helps With

- Testing critical user flows in a real browser
- Checking broken or wrong links
- Finding blockers, broken controls, scroll issues, and animation problems
- Reviewing responsive behavior and basic accessibility
- Capturing console, network, screenshot, and reproduction evidence
- Keeping default scope focused unless a full audit is requested

## Usage

Invoke the skill from Codex:

```text
$a28-web-tester test this app for broken links, blockers, scrolling, animations, and confusing UX
```

For other LLM runtimes, use the same core `SKILL.md` workflow and check `adapters/` for runtime-specific notes.

For cross-browser testing, ask explicitly:

```text
$a28-web-tester run a cross-browser smoke test for this checkout flow
```

## Dependencies

Use whatever browser tooling is already available. For Playwright-based browser checks, install browsers only when needed and approved:

```bash
npx playwright install
npx playwright install firefox webkit
```

## Repository Topics

Suggested GitHub topics:

```text
ai-skill codex-skill claude-skill web-testing ui-ux qa playwright accessibility
```
