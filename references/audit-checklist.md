# Sidebar UX Audit

Use this checklist to review an existing sidebar. Report evidence and user impact before suggesting changes. Rank findings as blocking, high, medium, or low impact; do not inflate styling preferences into UX failures.

## Fit and architecture

- Does a sidebar suit the breadth, growth, and task-switching needs of the product?
- Can a new user identify the current location and the most important destinations within a few seconds?
- Do labels use the user's vocabulary and front-load distinguishing words?
- Are primary, secondary, and utility items visibly and semantically grouped?
- Are important destinations visible before likely folds, with less important ones lower?
- Is the hierarchy two levels or fewer? If deeper, is there a clearer list, search, browser, or split-view model?
- Is any navigation duplicated without a distinct purpose?
- Do role-based variations preserve a stable mental model?

## Interaction and orientation

- Is the active destination correct on first render, deep links, refresh, redirects, and browser history navigation?
- Are hover, focus, active, disabled, selected, and expanded states distinct where relevant?
- Can every function be reached and operated with a keyboard in a logical order?
- When a group collapses, a drawer closes, or navigation completes, does focus move predictably?
- Are expand/collapse, row navigation, and adjacent actions unambiguous?
- Does the sidebar scroll independently when long, without hiding key destinations or utilities?
- Are user choices such as width, order, pins, and collapse state persisted appropriately?

## Labels, icons, and content

- Are labels visible by default and understandable without decoding icons?
- Are icons familiar, consistent, and accessible rather than decorative substitutes for text?
- Do truncated labels expose their complete value on hover, focus, and to assistive technology?
- Does the design survive long names, user-created names, translated strings, empty states, and large datasets?
- Is account or workspace context clear enough to prevent acting in the wrong place?

## Responsive behavior

- At each meaningful window size, is there enough space for both navigation and the primary task?
- Does a desktop sidebar remain visible by default rather than disappearing behind a menu without need?
- For a mobile internal portal, are exactly three to five high-frequency destinations in the bottom bar and the full navigation in a drawer?
- For a mobile public-facing product, is the full navigation in a drawer with no bottom navigation?
- Are the drawer trigger, close path, overlay behavior, focus containment, return focus, active state, and safe areas correct?
- Does responsive adaptation preserve the user's stored desktop preference rather than overwrite it?

## Accessibility and resilience

- Are landmarks, lists, links, buttons, current-page state, and disclosure state represented semantically?
- Are text, icons, focus indicators, and states sufficiently contrasted without relying on color alone?
- Are targets usable with touch and pointer input, including adjacent actions?
- Does the sidebar work at browser/text zoom, with reduced motion, in forced colors, and in right-to-left layouts?
- Are screen-reader announcements concise and accurate when groups or drawers open and close?

## Fast evaluation methods

- Five-second test: show the sidebar without explanation and ask where the user is and where they would begin three core tasks.
- Tree or first-click test: evaluate labels and grouping before polishing visuals.
- Keyboard pass: traverse every interactive element and operate all disclosures and the drawer.
- Narrow-window pass: reduce width until the layout adapts; check for content obstruction and horizontal scrolling.
- Content stress test: use the longest realistic labels, translations, roles, and item counts.
- Task test: observe representative users completing frequent and infrequent navigation tasks; record wrong turns and recovery, not preference alone.
