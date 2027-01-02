---
name: wang-cache
description: "Build a bounded in-process TTL/LRU cache for Wang game or Web backend state."
---

<!-- wang-library-agent-skill:v1 -->
# wang-cache

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-cache`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Historical reviewed source revision: `13e9d02dc5ccff3ceed55fa9074fb376365f9a3a` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Cache = { git = "https://github.com/neko233-com/wang-cache", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Cache;`. Do not silently update an existing lock.

## Choose the API

`NewBounded`, `NewCache`, `SetManualNow`, `SetForever`, `Get`, `Has`

- Prefer NewBounded for long-lived caches; deterministic manual clock is useful for TTL tests. Use Has to distinguish missing keys from an empty stored string; access metrics retain Get behavior. Positive TTL deadlines saturate at Int64 max rather than wrapping.
- For presence and value together, opt into `Lookup(key)` returning `CacheLookup{Found,Value}`; exactly one ordinary `Get` access, including hit/miss, expiry cleanup and live LRU refresh. A stored empty value has `Found=true`; missing/expired has `Found=false`. Existing `Get` and `Has` semantics stay unchanged. No concurrent atomicity or persistence claim.

## Boundaries

- Single-process cache only, no shared locking or persistence. Expired entries reclaimed before LRU eviction.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Cache.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Cache.test.wang --strict -j 1` and `CWANG=0 wang test tests/Cache.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- Use canonical source and exact reviewed Git pins; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

- Canonical migration acceptance: compiler SHA-256 f8303db48a093b74e3ba1adf12b2ecd46d1b04853b11157df075572e2818b3c2, Mac arm64 source VM, strict ownership zero, 7/7 targeted tests. Other backends not rerun in this stage.

- Lookup focused verification: Wang 1.1.0, `CWANG=0`, Linux x64; strict source/test 2/2, selected Source 2/2 and Native 2/2. Shared stock toolchain remained read-only. Single-owner behavior only; no concurrent, persistence, WBC, other-platform or full-suite qualification.
