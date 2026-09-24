---
name: nonslop-sidebar
description: Design, audit, or improve navigation sidebars for web apps, portals, and native apps with an information-architecture and usability focus. Use for sidebar structure, labels, hierarchy, states, collapse behavior, responsive navigation, accessibility, and navigation-specific implementation decisions; do not use for unrelated auxiliary panels or visual styling alone.
metadata:
  short-description: Design usable, adaptive navigation sidebars
license: MIT
---

# Nonslop Sidebar

Design the sidebar as a wayfinding system, not a decorated list of links. Optimize first for orientation, findability, task frequency, information scent, and content space. Treat visual styling as support for those outcomes.

## Establish the context

Before changing the sidebar, determine from the request or product evidence:

- whether the product is public-facing, an internal portal, or a frequently used application;
- the target platforms, reading direction, viewport and window-size range;
- the most frequent and important user tasks, including role-specific differences;
- the breadth and depth of the information architecture;
- whether the sidebar contains destinations, user-created objects, contextual actions, or a mixture.

Infer what is evident from the product. Ask only when a missing choice would materially change the navigation model.

## Make UX decisions in this order

1. Confirm that a sidebar fits the information architecture. Prefer it for broad or growing navigation on large screens. For a shallow public site, compare it with simpler persistent navigation rather than assuming a sidebar.
2. Inventory destinations and actions. Rank them by frequency, importance, and user mental model—not release history or organizational ownership.
3. Define primary, secondary, and utility groups. Keep common destinations visible, use specific keyword-front-loaded labels, and avoid redundant navigation.
4. Define behavior for selection, disclosure, scrolling, resizing, collapse, window changes, roles, and user customization.
5. Define compact-screen behavior from the product type. Follow the accepted mobile rules in [references/responsive-and-platform.md](references/responsive-and-platform.md).
6. Specify only the UI details needed to preserve the UX: readable widths, visible labels, clear states, usable targets, focus treatment, and appropriate icon support.
7. Validate with realistic content, long and translated labels, keyboard-only use, zoom, narrow windows, different roles, and representative tasks.

For the complete design rules, read [references/sidebar-ux-guidelines.md](references/sidebar-ux-guidelines.md). For responsive or native-platform work, also read [references/responsive-and-platform.md](references/responsive-and-platform.md). When reviewing an existing product, use [references/audit-checklist.md](references/audit-checklist.md).

## Deliver useful artifacts

Match the output to the task. A sidebar proposal or implementation plan should normally make these decisions explicit:

- why the sidebar pattern fits;
- ordered groups and labels;
- hierarchy and disclosure behavior;
- active, hover, focus, expanded, collapsed, loading, empty, and permission-dependent states as relevant;
- desktop, compact-screen, and window-resize behavior;
- keyboard, screen-reader, localization, and target-size requirements;
- assumptions, evidence, unresolved risks, and a validation plan.

When implementing, preserve the product's established stack and design system. Do not introduce a new visual language merely to satisfy the sidebar task. When auditing, distinguish observed problems from recommendations and rank findings by user impact.

## Source authority

The synthesized rules and user-approved conflict resolutions are recorded in [references/source-map.md](references/source-map.md). Use that file when traceability matters or when a request appears to conflict with this skill. Platform conventions override generic web heuristics for native apps; product evidence overrides numeric rules of thumb.
