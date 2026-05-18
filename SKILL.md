---
name: a28-web-tester
description: Browser-based web and UI/UX testing for websites and web apps. Use when an assistant needs to act like a human product tester in a real browser and evaluate whether the interface is usable, understandable, polished, and functionally sound, including user flows, broken or wrong links, navigation, forms, buttons, modals, animation and transition behavior, scroll behavior, responsive layouts, blockers, visual regressions, confusing UX, console errors, network failures, accessibility basics, cross-browser checks when requested, and release-readiness issues before shipping.
---

# A28 Web Tester

Part of the `a28` custom skill set, maintained by adhit28.

## Overview

Use this skill to test an interface as a user would: run the app when needed, open it in a real browser, interact with visible controls, judge whether the experience is clear and usable, and report evidence-backed issues. Prefer Playwright or another real browser automation path over static inspection whenever the app can be run locally or reached by URL.

Default to a focused pass, not a full-site audit. Test the primary route, top navigation, and the most critical user flows that can be inferred from the app. Only do exhaustive route/link/component coverage when the user explicitly asks for a full audit, complete test pass, exhaustive QA, or all pages.

## Boundary

Use `a28-web-tester` when the task is to exercise an existing UI and find user-facing issues. Use `a28-ui-ux-assistant` when the task is to design, redesign, polish, critique, or implement UI improvements. If a request includes both testing and fixing, test first with this skill, then use the findings to guide implementation or design work.

## Browser Dependencies

Default to one available browser, usually Chromium, for speed. Use equivalent browser automation, screenshot, or browser-inspection tools when Playwright is unavailable. For requested cross-browser coverage, use Chromium, Firefox, and WebKit/Safari when available. If required Playwright browsers or dependencies are missing, ask before installing them; do not install automatically.

When the user approves installation, use the project's normal Playwright setup when present, or suggest commands such as `npx playwright install` or `npx playwright install firefox webkit`. If installation is not approved or not possible, continue with available browsers and report cross-browser coverage as untested.

## Workflow

1. Establish the target: app URL, local run command, expected primary user flows, supported viewports, and any auth or seed data needed. If missing, infer from the repo and package scripts before asking the user.
2. Start or connect to the app. If a dev server is required, run it and keep the session alive until testing is complete.
3. Define a lightweight test charter: user type, goal, entry route, success criteria, risky assumptions, and must-test flows. Keep scope focused unless the user asks for exhaustive testing.
4. Test in a browser. Use realistic user actions: click, type, tab, submit forms, open menus, scroll, resize viewports, navigate back/forward, and wait for animations or async states.
5. Evaluate UX quality. Check whether the page hierarchy, labels, feedback, state changes, spacing, motion, and recovery paths make the task easy to understand and complete.
6. Capture evidence. Track URLs, selectors or visible labels, console errors, failed network requests, screenshots when useful, and exact reproduction steps.
7. Report findings first, ordered by severity. Include only issues observed directly or strongly supported by code plus runtime evidence.

## Test Coverage

Cover the highest-risk surfaces first. For default runs, sample representative areas and prioritize likely blockers over exhaustive enumeration:

- **Navigation and links**: Verify header/footer/sidebar links, CTAs, cards, breadcrumbs, back buttons, deep links, external links, and links opened in new tabs. Flag broken links, wrong destinations, accidental reloads, unexpected route changes, and missing active states.
- **Core flows**: Exercise the flows users are most likely to complete, including happy paths and common invalid inputs. Confirm that task order, labels, loading, empty, success, error, and disabled states are understandable and recoverable.
- **UX clarity**: Flag confusing hierarchy, unclear CTAs, ambiguous labels, missing feedback, weak affordances, hidden required actions, poor information order, or flows that force guessing.
- **Visual quality**: Check spacing, alignment, typography, contrast, icon use, state styling, image rendering, density, visual consistency, and obvious polish regressions.
- **Controls and blockers**: Check buttons, menus, tabs, accordions, filters, date pickers, uploads, dialogs, overlays, toasts, and keyboard focus. Flag controls that do nothing, block interaction, trap focus, hide content, or cannot be dismissed.
- **Scrolling and layout**: Test vertical and horizontal scroll, sticky headers, sidebars, anchors, scroll restoration, modals on small screens, overflow clipping, and content at page bottom. Verify no important content is unreachable.
- **Animation and motion**: Trigger transitions, hover states, drag/drop, carousels, skeletons, spinners, and route animations. Flag jank, flicker, layout shift, endless animations, hidden final states, or animations that block interaction.
- **Responsive behavior**: Test at least desktop and mobile widths unless the user narrows scope. Include tablet when layouts meaningfully change.
- **Runtime health**: Watch console logs, uncaught exceptions, hydration errors, 404s, CORS failures, failed API calls, failed image/font loads, and unusually slow responses.
- **Accessibility basics**: Check keyboard navigation, focus visibility, labels for inputs/buttons, dialog semantics, contrast risks visible by inspection, reduced-motion handling when relevant, and screen-reader-hostile unlabeled icon buttons.
- **Trust and destructive actions**: Check delete, payment, checkout, account, permission, and irreversible flows for confirmations, clear consequences, undo or recovery, and truthful success/error messages.
- **Content and data stress**: Check long names, empty data, dense data, unusual characters, date/time/currency formatting, localization expansion, and privacy-sensitive content exposure when relevant.

For a detailed checklist, read `references/ui-ux-testing-checklist.md` only when planning or auditing a broad UI/UX test pass. Do not apply the whole checklist by default.

## Browser Practice

- Prefer Playwright screenshots, accessibility snapshots, locator actions, console listeners, network listeners, and viewport resizing.
- Use visual inspection from screenshots for spacing, overlap, clipping, disabled styling, scroll reachability, and animation end states.
- Run targeted link checks by collecting anchors from the DOM and verifying reachable internal routes in the browser. For external links, check href correctness and avoid aggressive crawling unless the user asks.
- Build a small coverage matrix while testing. Track route or screen, viewport, role or auth state, main actions tested, and evidence collected.
- Do not mark an issue as a bug just because a speculative path might fail. Reproduce it or cite the specific code/runtime evidence.
- Avoid testing only static page load. A UI/UX testing pass must interact with the app and judge the resulting user experience.

## Reporting Format

When issues are found, lead with findings:

```markdown
Findings

- High: [short title] - [file/route/screen or visible label]
  Evidence: [observed behavior, console/network/screenshot reference]
  Repro: [short steps]
  Impact: [how this affects the user or product]
  Expected: [expected user-visible behavior]
  Suggested fix: [short practical fix direction when clear]

Open Questions

- [Only include if a requirement is genuinely ambiguous.]

Coverage

- Tested: [routes/screens, flows, roles/auth states, viewports, browsers]
- Not tested: [blocked or out-of-scope areas]
- Residual risk: [important areas not fully covered]
```

If no issues are found, say that clearly and include the tested coverage and residual risks. Do not bury severe blockers in a long narrative.
