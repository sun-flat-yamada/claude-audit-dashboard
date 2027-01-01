# Walkthrough: Group remaining npm minor/patch updates (#220)

## Summary
- Added `other-minor-patch` (`minor` / `patch`) at the end of `npm.groups` in [`.github/dependabot.yml`](../../../.github/dependabot.yml).

## Verification
| Check | Result |
| :--- | :--- |
| YAML syntax (`ruby -ryaml`) | PASS |
| `pnpm change-dev:branch check` | PASS |
| `pnpm change-dev:plan-check` | PASS |
| `pnpm fork:verify` | PASS |
| `pnpm typecheck` | PASS |
| `pnpm test` | PASS |
| `pnpm secret-scan` | PASS |
| `pnpm build` | PASS |
| `pnpm lint` | PASS |
| `pnpm format:check` | PASS |
| `pnpm commit-email:check` | PASS |
