<div align="center">

# Nonslop Sidebar

### Sidebar UX that starts with how people navigate—not how the component looks.

[![GitHub stars](https://img.shields.io/github/stars/cybars69/nonslop-sidebar?style=for-the-badge&logo=github&label=Stars&color=F4B942)](https://github.com/cybars69/nonslop-sidebar/stargazers)
[![License: MIT](https://img.shields.io/github/license/cybars69/nonslop-sidebar?style=for-the-badge&color=4C956C)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/cybars69/nonslop-sidebar?style=for-the-badge&color=577590)](https://github.com/cybars69/nonslop-sidebar/commits/main)
[![Skill validation](https://img.shields.io/badge/skill-validation-passing-2A9D8F?style=for-the-badge)](SKILL.md)

An evidence-informed Codex skill for designing, auditing, and improving navigation sidebars across web apps, internal portals, public products, and native Apple applications.

[Install](#install) · [Use](#use-the-skill) · [Explore the guidance](#what-it-covers) · [Contribute](CONTRIBUTING.md)

</div>

---

## Why this exists

Sidebars often begin as useful navigation and slowly become a flat archive of everything a product has ever shipped. `nonslop-sidebar` keeps the work centered on information architecture and user behavior:

- Can people tell where they are?
- Can they reach important work without decoding icons?
- Does the hierarchy match their mental model?
- Does navigation remain usable across roles, languages, input methods, and window sizes?
- Does compact behavior preserve access without duplicating or hiding the product's structure?

The skill answers those questions before discussing polish.

## What it covers

| Area | Decisions the skill helps make |
| --- | --- |
| Information architecture | Grouping, ordering, labels, hierarchy depth, role-aware destinations |
| Orientation | Active location, disclosure behavior, focus, selection, contextual navigation |
| Responsive navigation | Desktop collapse, compact drawers, internal-portal bottom navigation |
| Content and controls | Search, account switching, contextual actions, utilities, customization |
| Accessibility | Semantics, keyboard flow, target sizes, contrast, zoom, RTL, reduced motion |
| Validation | Five-second tests, first-click tests, content stress tests, task observation |
| Native platforms | Apple HIG-aligned sidebar, split-view, tab, resizing, and system conventions |

### Mobile behavior is product-aware

| Product | Mobile navigation model |
| --- | --- |
| Internal portal | An openable full navigation drawer plus **3–5** highest-frequency destinations in a persistent bottom bar |
| Public-facing product | An openable full navigation drawer with **no** bottom navigation |

The bottom bar in an internal portal is a prioritized subset of the drawer, not a competing navigation system.

## Install

Clone the repository into the Codex skills directory:

```bash
git clone https://github.com/cybars69/nonslop-sidebar.git ~/.codex/skills/nonslop-sidebar
```

Or copy this repository into another skill directory supported by your agent environment. The repository root is the skill folder; no build step or runtime dependency is required.

## Use the skill

Invoke it directly:

```text
Use $nonslop-sidebar to audit the navigation sidebar in this product.
```

```text
Use $nonslop-sidebar to redesign this internal portal's desktop and mobile navigation.
```

```text
Use $nonslop-sidebar to review this macOS sidebar against current platform conventions.
```

The skill is also eligible for automatic selection when a request concerns navigation-sidebar structure, behavior, accessibility, or implementation.

## How the skill is organized

```text
nonslop-sidebar/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── audit-checklist.md
│   ├── responsive-and-platform.md
│   ├── sidebar-ux-guidelines.md
│   └── source-map.md
├── CITATION.cff
├── CONTRIBUTING.md
├── LICENSE
└── THIRD_PARTY_NOTICES.md
```

- [`SKILL.md`](SKILL.md) is the compact entry point and routes the agent to relevant detail.
- [`sidebar-ux-guidelines.md`](references/sidebar-ux-guidelines.md) contains the complete, UX-first decision framework.
- [`responsive-and-platform.md`](references/responsive-and-platform.md) covers mobile, responsive web, and native Apple behavior.
- [`audit-checklist.md`](references/audit-checklist.md) turns the guidance into an evidence-based review process.
- [`source-map.md`](references/source-map.md) records source provenance and the explicit resolution of conflicting advice.

## Design stance

> Structure first. Orientation always. Styling only when it improves use.

The skill intentionally avoids universal magic numbers. Five to seven primary items is a prioritization target, not a law. Widths and breakpoints are content-tested hypotheses. Platform conventions override generic web heuristics, and actual product evidence overrides both.

## Research foundation

The synthesis draws on guidance from [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/sidebars), [Nielsen Norman Group](https://www.nngroup.com/articles/vertical-nav/), UX Planet, ALF Design Group, daily.dev, and Mac-specific sidebar guidance. See the complete attribution and conflict record in [`references/source-map.md`](references/source-map.md) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Validation

The package passes the official skill structure validator:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py .
```

Structural validation checks packaging and metadata. It does not replace testing the guidance against realistic sidebar tasks and products.

## Contributing

Contributions are welcome when they improve navigation decisions, accessibility, platform accuracy, or the quality of the evidence. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request.

## Citation

If this skill supports published research, writing, or a public design system, cite the repository using [`CITATION.cff`](CITATION.cff).

## License

The original content and packaging in this repository are released under the [MIT License](LICENSE). External articles, platform documentation, names, and trademarks remain the property of their respective owners; see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

<div align="center">

If the skill helps you build navigation that feels obvious, consider leaving a ⭐.

</div>
