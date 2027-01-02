# wang-cache

[English](README.md) | 简体中文

面向 Wang 游戏后端、工具与测试的小型进程内 TTL 缓存。

它不是 Redis，没有跨进程锁或持久化。`NewBounded(n)` 增加确定性 LRU 淘汰（优先回收过期项且不计入淘汰次数；支持 `SetManualNow` 手动时钟）；`NewCache()` 仍是无界缓存。需要共享缓存时使用 `wang-redis`。

## 状态

`implemented`：`Set`、`SetForever`、`Get`、`Has`、`Delete`、`PurgeExpired`、`Size`、`Hits`、`Misses`、`Clear`。

## 使用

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

## 测试

```powershell
wang test tests/Cache.test.wang --strict -j1
wang run tests/Smoke.wang
```

- 2026-12-19：扩展 API 与 VM/native 测试。

`Has` 区分空字符串值与缺失项，保留访问统计；TTL 截止时间饱和至 Int64 最大值。核验 main 实际提交并保留锁文件。

`Lookup(key)` 是可选的存在性和值合并查询，返回 `CacheLookup` 的 `Found` 和 `Value`，无需先 `Has` 再 `Get` 即可区分空字符串与缺失或过期。它只执行一次普通 `Get` 的访问记账、过期清理和存活项 LRU 刷新；原有 `Get`、`Has` 行为不变。仅限单所有者进程内使用，不提供并发原子查询保证。

定向验证：Wang 1.1.0、`CWANG=0`、Linux x64，两个严格检查通过，两个 Lookup 用例在 Source 和 Native 各通过。共享工具链只读使用。不代表并发、持久化、WBC 或其他平台已验收。
