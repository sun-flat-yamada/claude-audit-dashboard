# Group remaining npm minor/patch updates in Dependabot (#220)

Add a catch-all `other-minor-patch` group at the end of `npm.groups` in `.github/dependabot.yml` to prevent PR bursts and repeated `pnpm-lock.yaml` / `packages/dashboard/package.json` conflicts (Issue #220).

## User Review Required
> [!IMPORTANT]
> `CHG_DEV_AUTO_PILOT=false` in this repository, so this change opens a Draft PR and waits for maintainer review and merge. Major updates outside existing groups remain individual PRs.

## Proposed Changes
### CI / Dependencies
#### [MODIFY] [.github/dependabot.yml](../../../.github/dependabot.yml)
- Append `other-minor-patch` (`patterns: ['*']`, `update-types: ['minor', 'patch']`) to the end of `npm.groups`.

## Verification Plan
### Automated Tests
- `yaml.safe_load` check on `.github/dependabot.yml`
- `corepack pnpm change-dev:branch check`
- `corepack pnpm change-dev:plan-check`
- `corepack pnpm fork:verify && corepack pnpm typecheck && corepack pnpm test && corepack pnpm secret-scan && corepack pnpm build`
- `corepack pnpm lint && corepack pnpm format:check && corepack pnpm commit-email:check`
