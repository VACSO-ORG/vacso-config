# vacso-config

Shared configuration presets for [VACSO](https://github.com/VACSO-ORG) repos — automated dependency updates, commit conventions, and CI defaults.

> **VACSO** — sustainable materials company. Green steel R&D, AI operations, brand portfolio.
> See the [organisation profile](https://github.com/VACSO-ORG) for context.

## Renovate

All VACSO repos extend this preset by setting their `renovate.json` to:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>VACSO-ORG/vacso-config"]
}
```

### What the preset does

- Runs on weekends to keep weekday CI quiet
- Auto-merges patch and minor updates that pass CI
- Groups major updates for manual review
- Uses `bump` range strategy
- Adds a `dependencies` label to every PR
