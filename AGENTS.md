# AGENTS — expac

expac component for SigmaOS.

Automated agents working on this component must:
- Maintain bash compatibility.
- Keep all documentation SigmaOS-native.
- Keep `COMPONENT.toml`, `README.md` (`## See Also`), and `tools-sigmaos.sh` up to date.

## Build & Test

```sh
true  # no build step — implementation pending
```

## Rules

- GPL-3.0-or-later license.
- No hardcoded secrets.
- Component manifest: `COMPONENT.toml`.

## Repository Skill

- Read `.agents/skills/sigmaos-expac-maintenance/SKILL.md` before changing code, tests, manifests, or documentation.
- Also load `~/.agents/skills/sigmaos-universal-component-maintenance/SKILL.md` (universal rules for all SigmaOS repos).
- Also load `~/.agents/skills/sigmaos-package-management-maintenance/SKILL.md` (domain-specific rules).
- Also load `.agents/skills/sigmaos-debian-mint-parity/SKILL.md`, `.agents/skills/sigmaos-testing-and-verification/SKILL.md`, and `.agents/skills/sigmaos-docs-wiki-and-security/SKILL.md`.
