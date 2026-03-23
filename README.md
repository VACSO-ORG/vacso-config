# vacso-config

Shared configuration presets for all VACSO repos.

## Renovate

All repos extend this preset by setting their `renovate.json` to:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>VACSO-ORG/vacso-config"]
}
```

### What the preset does

- Runs on weekends
- Auto-merges patch and minor updates
- Groups major updates for manual review
- Uses `bump` range strategy
- Adds `dependencies` label to PRs
