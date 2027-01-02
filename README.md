# wang-cache

English | [简体中文](README-CN.md)

Small in-process TTL cache for Wang game backends, tools, and tests.

This is not Redis. It has no cross-process locking or persistence. `NewBounded(n)` adds deterministic LRU eviction (expired entries are reclaimed first and do not count as evictions; supports `SetManualNow` for a manual clock); `NewCache()` remains unbounded. Use `wang-redis` when you need a shared cache.

## Status

`implemented`: `Set`, `SetForever`, `Get`, `Has`, `Delete`,
`PurgeExpired`, `Size`, `Hits`, `Misses`, `Clear`.

## Use

```toml
[dependencies]
Cache = { git = "https://github.com/neko233-com/wang-cache", branch = "main" }
```

```wang
import Cache;

fn main() {
    const c = Cache.NewCache();
    c.Set("player:1", "Neko", 60000);
    Io.Println(c.Get("player:1"));
    Io.Println(c.Size());
}
```

## Test

```powershell
wang test tests/Cache.test.wang --strict -j1
wang run tests/Smoke.wang
```

- 2026-12-19: expanded API and VM/native tests.

`Has` checks real key presence even for stored empty strings and retains access bookkeeping. TTL deadlines saturate at Int64 max; verify the resolved main commit and preserve the dependency lock.

`Lookup(key)` is an opt-in presence-and-value read. Its `CacheLookup` result has `Found` and `Value`, so a stored empty string is distinguishable from a missing or expired key without calling `Has` followed by `Get`. It performs one ordinary `Get` access (including one hit or miss, expiry cleanup and live LRU refresh); existing `Get` and `Has` bookkeeping is unchanged. Single-owner in-process use only, not an atomic concurrent lookup.

Focused verification: Wang 1.1.0, `CWANG=0`, Linux x64; both strict checks and both selected Lookup cases passed in Source and Native. The shared stock toolchain was read-only. No concurrent, persistence, WBC or other-platform qualification is claimed.
