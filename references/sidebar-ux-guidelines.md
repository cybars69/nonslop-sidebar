# Sidebar UX Guidelines

Use these guidelines for navigation sidebars. They do not apply unchanged to inspectors, filter panels, carts, or other auxiliary side panels.

## Choose the pattern deliberately

A sidebar is a strong fit when the product has a broad or growing information architecture, users move often among peer areas, or persistent orientation matters. It trades content width for visible navigation. Check that the resulting content-to-chrome ratio remains appropriate at realistic window sizes.

Do not compress a naturally broad information space into vague categories merely to hit a small item count. Conversely, do not use a sidebar to legitimize an unprioritized feature inventory.

## Build the information architecture

- Rank destinations using task frequency, importance, user research, analytics, and the user's mental model.
- Treat five to seven primary items as a prioritization target, not a hard cap. A broad information architecture may expose more specific top-level categories when this reduces digging and ambiguity.
- Keep the most important items near the start of the reading order and above likely folds. Put less important destinations lower.
- Group related destinations and distinguish primary navigation, secondary navigation, and utilities. Do not give every item equal weight.
- Use succinct, descriptive, keyword-front-loaded labels. Do not shorten labels until they become vague merely to save width.
- Use at most two hierarchy levels in the sidebar. For deeper structures, add an intermediate list or browser view, another pane, or search. Do not build a deeply nested accordion tree by default.
- Use disclosure controls for genuine parent-child relationships, not as a way to hide arbitrary clutter. The control must communicate whether the group is expanded and what it controls.
- Render role- or permission-specific items conditionally while preserving a stable overall model. Do not make separate, divergent navigation systems for every role without a product reason.
- Do not duplicate the same global navigation in both vertical and horizontal menus. A top bar may contain global utilities while the sidebar owns primary navigation.

## Preserve orientation

- The current location must be evident immediately after render, deep linking, refresh, or history navigation. Use programmatic current-page semantics as well as a visible active state.
- Distinguish active, hover, focus, disabled, expanded, and selected states where they have different meanings. Never rely on color alone.
- Keep the sidebar visually distinguishable from content, but do not require a high-contrast or decorative background. Separation, alignment, and state treatment can provide sufficient salience.
- Make parent selection and parent expansion separate only when the model truly requires both. If both exist, provide distinct targets and predictable keyboard behavior.
- When navigation changes context—for example, from global navigation to settings—preserve orientation and provide an obvious route back to the primary navigation.

## Keep labels primary and icons supportive

- Show text labels in the normal expanded state. Icons supplement labels; they do not replace unfamiliar concepts.
- Use familiar, consistent icons only where they improve recognition. Avoid mixing icon styles or assigning decorative color without meaning.
- An icon-only collapsed state is acceptable only as a user-controlled space-saving mode for a frequently used application. Provide accessible names and hover/focus tooltips, retain a clear expand control, and remember the preference.
- Do not default a public or occasionally used product to icon-only navigation. The decoding and interaction cost is too high.
- A logo may link to the product home if that behavior is conventional and separately understandable; it must not be the sole way to reach home.

## Size from content and context

Use dimensions as starting hypotheses, not universal requirements:

- Expanded web sidebar: usually about 220–300 px, widened when real labels, localization, or user-created names require it.
- Collapsed web sidebar: usually about 56–72 px, sufficient for targets, focus indicators, and icons.
- Rows: commonly 40–48 px high, subject to the product's input method and accessibility requirements.
- Labels: generally 14–16 px for primary navigation; do not shrink type to rescue a crowded information architecture.

Test the minimum, default, and maximum width using real and translated content. Truncation must expose the full name accessibly. If resizing is useful, provide a discoverable resize affordance, sensible limits, live feedback, and persistence. Do not make resizing mandatory for basic usability.

## Collapse, scroll, and persistence

- Keep desktop navigation visible by default. Do not hide it behind a hamburger merely to create visual minimalism.
- Offer collapse when users spend long periods in one section, main content is width-sensitive, or smaller laptop windows need the space.
- Keep the collapse/expand control obvious and reachable in both states. Remember the user's choice unless the available width forces a temporary adaptation.
- Let a long navigation region scroll independently so destinations remain reachable. Keep persistent utilities outside that scrolling region only when doing so does not obscure content or platform conventions.
- Avoid placing the sole critical action or critical status at the bottom edge. Bottom utilities can disappear below a fold, behind a system area, or outside a repositioned native window.

## Place actions and utilities carefully

- Keep account, settings, help, and other secondary utilities visually separate from primary destinations.
- Put frequent contextual actions near the object or group they affect. An adjacent add action can be appropriate for channels, pages, or projects when its scope is clear.
- Use contextual menus for secondary item actions. Do not hide a frequent or critical action exclusively in a context menu.
- A bottom area may contain noncritical utilities, status, or duplicated common actions. Do not add announcements, promotions, or marketing merely because space exists; include them only when the product explicitly requires them and they do not compete with navigation.
- If users switch accounts or workspaces, make the active context unmistakable, expose identifying information needed to avoid mistakes, and provide immediate feedback after switching.
- Add a secondary rail or sidebar only when it serves a distinct, frequent quick-access purpose that cannot be expressed clearly in the primary hierarchy. Let users configure it where appropriate, and do not duplicate the primary navigation.

## Add search and customization when the scale warrants them

- Add filtering or search when the sidebar may contain many destinations or user-created objects. Make the search scope clear.
- Place search where users can find it without displacing more important global search. A product may use sidebar-local filtering and top-level global search simultaneously if their scopes are explicit.
- Provide shortcuts for frequent search or navigation actions when the audience benefits, but never make shortcuts the only path.
- Let users reorder, pin, show, or hide sidebar contents when their workflows genuinely vary. Preserve mandatory destinations and provide a recovery path to defaults.

## Accessibility and input

- Use native navigation, list, link, button, and disclosure semantics appropriate to the platform. Match element type to behavior.
- Support logical keyboard traversal, activation, disclosure, and escape/close behavior. Focus must remain visible and must move predictably when groups collapse or a drawer closes.
- Ensure targets are large enough for the relevant pointer or touch input. Adjacent row actions must not steal the row's target or create ambiguous activation.
- Provide accessible names for icon controls, state announcements for expandable items, and current-page semantics for the active destination.
- Meet applicable contrast requirements for text, icons, focus, and interactive states. Test forced colors, text zoom, browser zoom, and reduced motion as relevant.
- If the product supports light, dark, or system themes, preserve readability, contrast, state recognition, and information density in every mode. Do not add a theme switcher to primary navigation solely because a sidebar exists.
- Mirror placement, indentation, chevrons, and reading order for right-to-left interfaces. The sidebar belongs on the leading side, not always the physical left.
- Keep expansion and collapse motion brief and nonessential; respect reduced-motion settings.

## Validate behavior, not taste

Test representative tasks with new and experienced users. Useful evidence includes task success, time to destination, wrong turns, search use, recovery, and whether users can identify the current location and the most important destinations at a glance. Test with realistic content, different roles, empty and large datasets, narrow windows, localization, zoom, keyboard-only use, screen readers, and touch where applicable.
