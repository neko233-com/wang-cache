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
