# Contributing

Thanks for helping improve `nonslop-sidebar`. Contributions should make the skill better at deciding how navigation works, not merely make the documentation longer.

## Good contributions

- Correct outdated platform guidance using an authoritative source.
- Add a missing usability or accessibility constraint that changes design decisions.
- Clarify a rule that produces ambiguous or contradictory behavior.
- Improve the audit process with an observable test or meaningful invariant.
- Report a realistic prompt where the skill gives poor sidebar guidance.

Avoid generic design advice, exhaustive component styling, copied source material, speculative edge cases, and rules based on one product without explaining when they apply.

## Propose a change

1. Open an issue describing the user problem, relevant product context, and evidence.
2. Keep `SKILL.md` concise. Put substantial conditional guidance in the relevant reference file.
3. Update `references/source-map.md` when adding, replacing, or materially reinterpreting a source.
4. Preserve the accepted mobile behavior and conflict resolutions unless the proposal explicitly presents stronger evidence for reconsideration.
5. Validate the skill and review the resulting behavior on at least one realistic request.

## Validate locally

From the repository root, run:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py .
```

Also verify that:

- every reference linked from `SKILL.md` exists;
- no scaffold placeholders or unfinished notes remain;
- platform-specific rules do not leak into unrelated environments;
- numeric values are framed as requirements only when a platform or accessibility standard makes them requirements;
- the guidance distinguishes navigation sidebars from inspectors and other auxiliary panels.

## Pull requests

Keep pull requests focused. Explain the behavior that changes, the evidence behind it, and how you tested it. By contributing, you agree that your contribution is licensed under the repository's MIT License.
