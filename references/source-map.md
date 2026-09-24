# Source Map and Conflict Resolutions

This skill synthesizes the sources below rather than reproducing them. The rules prioritize authoritative platform guidance, stronger usability evidence, product context, and the user's accepted resolutions over isolated numeric prescriptions.

## Sources

- [Best UX Practices for Designing a Sidebar — UX Planet](https://uxplanet.org/best-ux-practices-for-designing-a-sidebar-9174ee0ecaa2): width and collapse ranges, contextual navigation, account switching, disclosure, active states, prioritization, resizing, search, contextual actions, optional updates, theme support, and secondary quick-access navigation.
- [Sidebar Navigation Design — ALF Design Group](https://www.alfdesigngroup.com/post/improve-your-sidebar-design-for-web-apps): hierarchy, sizing, states, icon-label pairing, collapse persistence, mobile alternatives, scrolling, and a compact audit method.
- [Best UX Practices for Designing a Sidebar — daily.dev](https://daily.dev/posts/best-ux-practices-for-designing-a-sidebar-hl5ubfck5): a summary of the UX Planet recommendations; it is corroborating rather than independent evidence.
- [Sidebars — Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/sidebars): leading-side navigation, space tradeoffs, customization, disclosure, two-level hierarchy, adaptive tab/sidebar behavior, standard show/hide interactions, and platform-specific constraints.
- [Sidebar Guidelines — Mario A. Guzman](https://marioaguzman.github.io/design/sidebarguidelines/): Mac-specific sizing, splitters, bottom bars, contextual menus, search, hierarchy, customization, and standard system behavior. Treat current Apple HIG as authoritative if details differ.
- [Case Study Research: Sidebar Navigation — UX Planet](https://uxplanet.org/case-study-research-sidebar-navigation-b41272026c6d): findability, growth, scanning, collapse, workspace separation, themes, account placement, and an example of grouped deep hierarchy.
- [Left-Side Vertical Navigation on Desktop — Nielsen Norman Group](https://www.nngroup.com/articles/vertical-nav/): evidence and rationale for broad visible navigation, left/leading placement, scannability, content-space tradeoffs, label visibility, priority ordering, and avoiding duplicate or hidden navigation.

## Accepted conflict resolutions

These resolutions were explicitly accepted for this skill:

1. **Number of primary items:** Five to seven is a soft prioritization target, not a hard cap. A broad information architecture may show more specific categories when doing so improves findability.
2. **Compact-screen model:** Do not use a universal breakpoint. On mobile, the sidebar becomes an openable side drawer. Internal portals additionally show three to five high-frequency destinations in a bottom bar; public-facing products do not use bottom navigation.
3. **Hierarchy depth:** Limit the sidebar itself to two levels. Reject the case study's four-level pattern as a default; use another pane, list/browser view, or search for deeper structures.
4. **Icon-only collapse:** Keep labels visible by default. Allow icon-only collapse only as a user choice in frequently used applications, with accessible tooltips and remembered preference.
5. **Bottom content:** Reserve the bottom for secondary utilities or status. Never put the sole critical action there, and do not add marketing unless the product explicitly requires it.
6. **Width:** Use content-tested ranges—about 220–300 px expanded and 56–72 px collapsed on the web—rather than a fixed width. Native conventions override.
7. **Visual prominence:** Make the navigation and its active/focus states unmistakable without requiring a contrasting sidebar background.

## How to resolve future conflicts

1. Follow the user's explicit product decision.
2. For native software, follow the current platform HIG and system behavior.
3. Prefer task evidence, user research, analytics, content stress tests, and accessibility results over generic thresholds.
4. Prefer persistent orientation and low interaction cost over visual minimalism.
5. Treat exact widths, item counts, animation durations, and breakpoints as hypotheses to test unless a platform or design system requires them.
