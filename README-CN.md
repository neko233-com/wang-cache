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
