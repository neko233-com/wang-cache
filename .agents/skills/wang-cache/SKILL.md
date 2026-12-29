---
name: wang-cache
description: "Build a bounded in-process TTL/LRU cache for Wang game or Web backend state."
---

<!-- wang-library-agent-skill:v1 -->
# wang-cache

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-cache`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `13e9d02dc5ccff3ceed55fa9074fb376365f9a3a` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `cache = { git = "https://github.com/neko233-com/wang-cache", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import cache;`. Do not silently update an existing lock.

## Choose the API

`NewBounded`, `NewCache`, `SetManualNow`, `SetForever`, `Get`, `Has`

- Prefer NewBounded for long-lived caches; deterministic manual clock is useful for TTL tests. Use Has to distinguish missing values from defaults.

## Boundaries

- Single-process cache only, no shared locking or persistence. Expired entries reclaimed before LRU eviction.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Cache.test.wang`.
- Example from repo root: `wang test tests/Cache.test.wang --strict -j 1` and `wang test tests/Cache.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
