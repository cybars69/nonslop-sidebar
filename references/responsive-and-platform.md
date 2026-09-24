# Responsive and Platform Rules

Read this reference whenever the sidebar must work on compact screens, responsive web layouts, or native Apple platforms.

## Responsive web products

Choose behavior from available space and task needs rather than a universal pixel breakpoint. A breakpoint is an implementation outcome: it belongs where the sidebar and main task can no longer coexist usefully.

### Desktop and large windows

- Keep the sidebar visible by default on the leading side.
- Allow user-controlled collapse when content width benefits, but retain labels in the default state.
- If the window becomes too narrow, temporarily transition to compact behavior without overwriting the user's stored desktop preference.

### Mobile internal portals

Treat an internal portal like an application:

- Put the three to five most important and most frequently used destinations in a persistent bottom navigation bar.
- Keep the complete navigation in an openable side drawer.
- The bottom bar is a prioritized subset, not a second competing information architecture. Its destinations, labels, active state, and order must match the corresponding drawer entries.
- Do not exceed five bottom destinations. Move lower-priority destinations to the drawer.
- Keep the drawer trigger visible and conventionally placed. Closing the drawer returns focus to the trigger; selecting a destination closes the drawer and moves focus to the new view appropriately.

### Mobile public-facing products

- Use an openable full navigation drawer for the sidebar content.
- Do not add bottom navigation.
- Preserve the desktop information architecture, wording, grouping, and order where they remain understandable on mobile.
- Keep the menu trigger clearly visible. Do not assume users will discover an edge gesture.

For both product types, the open drawer must manage focus, expose its expanded state, provide an obvious close path, prevent unintended interaction with obscured content, and handle viewport and safe-area changes.

## Native Apple platforms

Prefer current Apple Human Interface Guidelines and system components over generic web dimensions or styling.

- Use a sidebar for navigation among major areas or top-level collections when the platform and available space support it.
- Keep the hierarchy broad and shallow; show no more than two levels. Add a content list or another split-view pane for deeper data.
- Let people customize important sidebar contents and ordering when appropriate.
- Let people hide and show the sidebar using platform-standard interactions, but do not hide it by default solely for visual cleanliness.
- On iOS and compact iPad layouts, consider a tab bar first when it can represent the main areas. Use the platform's adaptive sidebar/tab patterns when appropriate.
- On macOS, respect the user's system sidebar size and accent conventions. Avoid hard-coded icon colors unless color carries specific meaning.
- On macOS, consider automatic hide/reveal as the window resizes. Provide standard Show/Hide Sidebar commands or controls.
- Do not place the only critical information or action at the bottom of a macOS sidebar. A bottom bar can hold sidebar-related actions or status when those remain safe and discoverable.
- Treat current Liquid Glass or other platform visual material guidance as presentation-layer convention, not as a reason to change the information architecture.

Native platform behavior overrides the web width ranges in the main guidelines.
