---
description: Why the app and the infra package pin different prerelease Effect versions, and what has to move together when bumping either
paths:
  - "package.json"
  - "bun.lock"
  - "infra/package.json"
  - "infra/bun.lock"
alwaysApply: false
---

# Version pins

Two Effect versions are in this repository on purpose, one per package
(ADR-0007, see [`deploy.md`](./deploy.md)):

- **The app** (`package.json`) pins `effect@4.0.0-beta.107` (npm `beta` dist-tag). The
  `effect-ts-beta` skill's source clone at `~/.claude/skills/effect-ts-beta/.source/`
  matches that tag, and the parser's `Schema` code was written against it.
- **`infra/`** (`infra/package.json`) pins `alchemy`, `@alchemy.run/cloudflare` and
  `@alchemy.run/github` at `2.0.0-beta.88`, with `effect` and `@effect/platform-{bun,node}`
  at `4.2.0`, because that alchemy requires `effect ~4.2.0`. The provider packages peer on
  the exact alchemy version, so bump all three together.

They stay apart because `infra/` is separately installed — its own `bun.lock` and
`node_modules` — so each `effect` import resolves to the version its importer asked for.
Do not merge them into a workspace; `scripts/infra-isolation.test.ts` fails if you do.

**Bumping the app's Effect means bumping the skill's source clone with it.** Don't bump
one alone. Bumping alchemy is `infra/`-local and does not touch the app's pin.

**Alchemy must support the shared state store's version.** Every project on the Cloudflare
account uses one `alchemy-state-store` Worker, and a newer alchemy in any of them can
upgrade it. CI then fails here until this pin catches up. Compare `STATE_STORE_VERSION` in
`@alchemy.run/cloudflare/src/StateStore/Api.ts` with the store's `/version` route (v9 for
beta.88). Never deploy with a pin older than the store: beta.75 tried to redeploy its own
older store over it. beta.88 refuses instead.

Always install in both places after a pin change: `bun install && bun run infra:install`.
