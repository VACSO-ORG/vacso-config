# VACSO Config — Shared Renovate Preset

## What This Project Is

Shared Renovate dependency management configuration for all VACSO organization repositories. Every repo extends this preset via `github>VACSO-ORG/vacso-config` in their own `renovate.json`.

**Stack**: JSON (Renovate configuration)

## How It Works

Other repos extend this preset:
```json
{
  "extends": ["github>VACSO-ORG/vacso-config"]
}
```

This centralizes dependency update policy so all 14+ repos share consistent behavior.

## Configuration

`renovate.json` defines:
- **Schedule**: Weekends only
- **Automerge**: Patch (auto), Minor (auto, grouped), Major (manual, grouped)
- **Labels**: `dependencies` on all PRs
- **Range strategy**: `bump`
- **Platform automerge**: Enabled (merges without manual approval for patch/minor)

## Coding Conventions

- Keep the preset minimal — only rules that should apply to ALL repos
- Test changes by checking Renovate logs on a single repo before merging
- Document any non-obvious rules with JSON comments (where supported)

## Related Projects

All VACSO repos consume this config. See `~/.claude/CLAUDE.md` for the full project portfolio.
