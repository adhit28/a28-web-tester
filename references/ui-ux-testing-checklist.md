# UI/UX Testing Checklist

Use this checklist for broad browser-based UI/UX testing passes. Prioritize critical user flows and high-traffic surfaces before exhaustive coverage.

Do not run this entire checklist by default. Use a focused smoke and critical-flow pass unless the user explicitly asks for a full audit, exhaustive test, complete QA, all pages, all links, or every component.

## Browser Coverage

- Use the requested browser and device targets. When cross-browser coverage is requested without targets, sample available engines appropriate to the users and app.
- Record the actual browser or engine, operating system where relevant, viewport, and real or emulated device. Report Playwright WebKit or emulation as its own coverage when native Safari or a real iOS device is unavailable.
- If a required browser cannot be installed within project permissions, continue with available browsers and list the missing coverage.

## Test Charter

- Define the user type, goal, entry route, and success criteria for the pass.
- Identify the top flows that would block release if broken.
- State the intended scope: focused smoke, targeted flow test, broad audit, or exhaustive audit.
- Note assumptions about auth, data, feature flags, integrations, and device support.
- Decide the minimum viewport set before testing: desktop and mobile by default, tablet when layout changes meaningfully.
- Decide whether single-browser or cross-browser coverage is requested.
- Keep a coverage matrix with route or screen, role or auth state, viewport, actions tested, and evidence captured.

## Setup

- Identify routes, roles, auth state, feature flags, seed data, browser targets, viewport targets, and expected production base URL.
- Connect to the existing authorized target first. Start a local server only when explicitly requested and permitted. If the target is unavailable, record why and continue applicable static or screenshot review with browser interactions marked unverified.
- Open DevTools-equivalent telemetry: console messages, page errors, failed requests, and navigation events.
- Record tested browser, viewport sizes, route list, and test account or fixture state when relevant.

## Smoke

- Load the home or primary route with a cold session.
- Refresh each important route directly to catch client-side routing or server rewrite problems.
- Use browser back and forward after completing route changes.
- Confirm favicon, title, primary assets, fonts, and critical images load.
- Check loading states do not get stuck.

## Links and Navigation

- For focused passes, click primary nav, key CTAs, and obvious critical links only.
- For a full audit, inventory visible links and controls. Follow in-scope navigation that is known to be read-only. For action-like links, inspect their target and use the state-changing action boundary in the main skill.
- Check links with modified or dynamic destinations after selecting filters, tabs, or row items.
- Verify external links use correct domains and new-tab behavior when appropriate.
- Check disabled-looking links are not focusable/clickable unless intentional.
- Inspect generated anchors for empty hrefs, `#`, `javascript:`, stale localhost URLs, malformed mailto/tel links, and unexpected absolute domains.
- Confirm active navigation state follows the current route.

## UX Clarity

- Confirm the primary action is visually obvious on each important screen.
- Check labels, helper text, empty states, validation messages, and success messages for clarity.
- Verify the user always receives feedback after clicking, submitting, filtering, saving, deleting, or navigating.
- Look for hidden required actions, unclear next steps, duplicate competing CTAs, vague icon-only controls, and flows that rely on guesswork.
- Check whether users can recover from mistakes without losing work.
- Confirm copy matches the action outcome and does not overpromise, mislead, or hide important consequences.

## Visual Quality

- Check alignment, spacing rhythm, typography scale, contrast, icon consistency, button hierarchy, border radius, shadows, and state styling.
- Verify visual grouping matches task grouping.
- Look for overlapping text, clipped content, awkward wrapping, low-density pages that hide key actions, or dense pages with weak scanning structure.
- Confirm images, charts, avatars, and thumbnails render at useful sizes and do not appear distorted or accidentally cropped.

## Content and Data Stress

- Test long names, long titles, empty fields, dense lists, large numbers, missing avatars/images, and unusual characters.
- Check truncation, wrapping, tooltips, table columns, cards, filters, chips, badges, and notifications with realistic and worst-case content.
- Verify date, time, timezone, currency, pluralization, and number formatting when the product shows regional data.
- Check localization expansion or right-to-left layout only when the app supports or targets those languages.
- Look for accidental exposure of emails, tokens, internal IDs, private notes, or permission-limited content.

## Forms and Data Entry

- Submit required fields empty and verify inline errors.
- Submit invalid formats, long text, special characters, pasted content, and leading/trailing spaces.
- Verify success and error states after a permitted submission with test data and sandbox integrations as applicable.
- Check duplicate-submit protection and recovery in a controlled test environment where multiple attempts are authorized and safe.
- Check checkbox, radio, select, autocomplete, date, file, slider, and toggle controls by keyboard and pointer.
- Confirm user-entered data persists, resets, or clears according to expected flow.

## Trust and Destructive Actions

- For delete, cancel, refund, payment, checkout, account change, permission change, publish, and irreversible flows, verify the visible path to the safe boundary. Submit only in an authorized test environment with disposable data and sandboxed integrations. Report any untested outcome.
- Confirm destructive actions have appropriate confirmation, clear consequences, and an undo or recovery path when expected.
- Verify success messages are truthful: the UI should not claim completion before the server confirms it.
- Check that failed destructive or payment actions leave data in a recoverable state.
- Confirm disabled or permission-limited actions explain why they are unavailable when the user can reasonably expect access.

## Interactive Components

- Open and close modals, popovers, tooltips, dropdowns, command palettes, drawers, accordions, tabs, carousels, and toasts.
- Check outside click, Escape, close buttons, focus return, and background scroll locking.
- Verify hidden overlays do not block clicks.
- Confirm z-index layering is correct for nested menus, sticky headers, dialogs, and toasts.
- Test drag/drop or reorder interactions if present.

## Scroll and Layout

- Scroll every major page to top and bottom on desktop and mobile.
- Check sticky elements do not cover anchors, headings, form fields, or CTAs.
- Verify modals, drawers, tables, and sidebars are usable when content overflows.
- Look for accidental horizontal scroll, clipped text, overlapping controls, unreachable footer actions, and content hidden under fixed bars.
- Check scroll restoration after route changes, back navigation, filter changes, and modal close.

## Animation and Motion

- Trigger hover, focus, active, page transition, drawer, modal, carousel, skeleton, shimmer, and drag animations.
- Wait for final states and verify controls are usable before, during, and after motion.
- Flag flicker, layout shift, stutter, infinite spinners, stuck skeletons, and delayed click targets.
- Check reduced-motion behavior when the app has substantial motion or user preference handling.

## Responsive

- Test at mobile, tablet, and desktop breakpoints when possible. Use app-specific breakpoints if the code reveals them.
- Verify nav collapse, menus, tables, grids, cards, charts, and forms remain usable.
- Check touch target size, text wrapping, viewport-safe bottom actions, and keyboard-opening behavior for mobile forms.
- Rotate mobile viewport if orientation-specific layouts exist.

## Accessibility Basics

- Tab through core flows and confirm visible focus order.
- Ensure icon-only buttons and inputs have accessible names.
- Verify dialogs focus inside on open and restore focus on close.
- Check headings, landmarks, alt text for meaningful images, and table headers when visible structure suggests them.
- Identify contrast risks by visible inspection; run automated accessibility checks only as supporting evidence, not a replacement for interaction testing.

## Runtime and Performance Signals

- Capture uncaught exceptions, hydration mismatches, failed API calls, 404/500 requests, CORS errors, failed images/fonts, CSP errors, and source map noise that hides real errors.
- Watch for obvious performance blockers: long blank screens, delayed input response, route changes with no feedback, repeated network loops, or growing duplicate requests.
- Confirm offline or API failure behavior only when relevant to the product.

## Coverage Matrix

Use a concise matrix in the final report for non-trivial passes:

```markdown
| Area | Role/state | Browser and viewport | Actions tested | Evidence |
| --- | --- | --- | --- | --- |
| /example | signed-in test account | WebKit, 390 × 844 emulated | nav, test form submit, error state | screenshot, console clean |
```

## Evidence Standards

- Use the severity scale in [the main skill](../SKILL.md). Include route, viewport, browser, visible text or selector, steps, observed result, expected result, and console or network evidence when applicable.
- Attach or reference screenshots for visual issues such as overlap, clipping, wrong state, or animation end-state problems.
- Mask personal data, authentication tokens, and sensitive request or response values in captured evidence.
- Separate confirmed issues from assumptions, questions, and out-of-scope observations.
- Include user impact and suggested fix direction when clear, but do not invent requirements or solutions that are not supported by the product context.
