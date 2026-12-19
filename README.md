# wang-cache

Small in-process TTL cache for Wang game backends, tools, and tests.

This is not Redis. It has no cross-process locking or persistence. `NewBounded(n)` adds deterministic LRU（优先回收过期项且不计 eviction；支持 `SetManualNow` 手动时钟） eviction; `NewCache()` remains unbounded. Use `wang-redis` when you need a shared cache.

## Status

`implemented`: `set`, `set_forever`, `get`, `has`, `delete`,
`purge_expired`, `size`, `hits`, `misses`, `clear`.

## Use

```toml
[dependencies]
cache = { git = "https://github.com/neko233-com/wang-cache", tag = "v0.1.0" }
```

```wang
import cache;

fn main() {
    let c = cache.new_cache();
    c.set("player:1", "Neko", 60000);
    io.println(c.get("player:1"));
    io.println(c.size());
}
```

## Test

```powershell
wang test tests/test_cache.wang -j 4
wang run tests/smoke.wang
```

- 2026-12-19: expanded API and VM/native tests.
