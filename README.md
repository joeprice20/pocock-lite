# pocock-lite

A trimmed copy of [Matt Pocock's skills](https://github.com/mattpocock/skills) (v1.3.1), MIT licensed (see `LICENSE`).
The skill files are unchanged from upstream.

| Skill | How it starts | Notes |
|---|---|---|
| `grill-me` | `/grill-me` (you only) | Runs `grilling` |
| `grill-with-docs` | `/grill-with-docs` (you only) | Runs `grilling` + `domain-modeling` |
| `teach` | `/teach` (you only) | Self-contained |
| `grilling` | Claude or `/grilling` | Dependency of the two grill skills |
| `domain-modeling` | Claude or `/domain-modeling` | Dependency of `grill-with-docs` |

## Install

```bash
claude plugin marketplace add https://github.com/<you>/pocock-lite.git
claude plugin install pocock-lite@joe-skills
```

## Updating from upstream

Copy the five skill folders from a fresh checkout of `mattpocock/skills` over the ones in `skills/`,
then bump `version` in `.claude-plugin/plugin.json`.
