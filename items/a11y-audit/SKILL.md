---
name: a11y-audit
description: Audits a UI for WCAG accessibility issues and gives concrete fixes. Use when the user wants an accessibility review of a component, page, or app.
---

# Accessibility Audit

## What it does
Reviews UI markup and behavior against WCAG 2.1/2.2 success criteria, identifies real barriers for keyboard, screen-reader, and low-vision users, and provides specific code fixes. It prioritizes findings by severity rather than dumping a generic checklist.

## When Claude uses this
- The user asks for an "accessibility audit", "a11y review", or "WCAG check".
- A component or page must meet accessibility requirements before shipping.
- Users report keyboard, screen-reader, or contrast problems.

## How it works
1. Identify the components and interactions in scope and the relevant WCAG level (typically AA).
2. Check semantics: correct landmarks/headings, native elements over div-buttons, and proper labels for every control.
3. Verify keyboard operability — focus order, visible focus, no traps, and that all mouse actions have keyboard equivalents.
4. Inspect ARIA: roles/states/properties used only when needed and applied correctly (no redundant or broken ARIA).
5. Check perceivability: text alternatives for images, color-contrast ratios, not relying on color alone, and reflow/zoom.
6. Review dynamic behavior: live-region announcements, focus management on route/modal changes, and reduced-motion support.
7. Rank findings by severity and give a concrete before/after code fix for each.

## Output
A prioritized list of WCAG findings (criterion + severity), each with the failing pattern and a concrete code fix, plus quick verification steps for keyboard and screen-reader use.
