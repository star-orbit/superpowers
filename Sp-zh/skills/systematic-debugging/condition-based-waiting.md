# 基于条件的等待（Condition-Based Waiting）

## 概述

脆弱测试常用随意 `sleep`/`setTimeout` 猜耗时，易在负载或 CI 下 race：**有时绿有时红**。

**核心原则：** 等待你**真正关心的条件**成立，而不是猜「要等多久」。

## 何时使用

```dot
digraph when_to_use {
    "测试用了 setTimeout/sleep？" [shape=diamond];
    "是否在测计时行为本身？" [shape=diamond];
    "写明为何需要固定延迟" [shape=box];
    "使用 condition-based waiting" [shape=box];

    "测试用了 setTimeout/sleep？" -> "是否在测计时行为本身？" [label="是"];
    "是否在测计时行为本身？" -> "写明为何需要固定延迟" [label="是"];
    "是否在测计时行为本身？" -> "使用 condition-based waiting" [label="否"];
}
```

**适用于：**
- 任意延迟（`setTimeout`、`sleep`、`time.sleep()`）
- Flaky（偶发失败）
- 并行跑超时
- 等异步收尾

**不适用于：** 正在测 debounce/throttle 等**真实计时语义**——若必须用固定超时，注释写清 WHY。

## 核心模式

```typescript
// ❌ 猜时间
await new Promise(r => setTimeout(r, 50));
const result = getResult();
expect(result).toBeDefined();

// ✅ 等条件
await waitFor(() => getResult() !== undefined);
const result = getResult();
expect(result).toBeDefined();
```

## 常见模式（速查）

| 场景 | 模式 |
|----------|---------|
| 等事件 | `waitFor(() => events.find(e => e.type === 'DONE'))` |
| 等状态 | `waitFor(() => machine.state === 'ready')` |
| 等数量 | `waitFor(() => items.length >= 5)` |
| 等文件 | `waitFor(() => fs.existsSync(path))` |
| 复合条件 | `waitFor(() => obj.ready && obj.value > 10)` |

通用轮询实现见本目录 `condition-based-waiting-example.ts`。

## 常见错误

**轮询过密：** 1ms 一次浪费 CPU → 通常 10ms 一级较合理  

**无 timeout：** 条件永不成立会死循环 → 必须超时 + 清晰错误  

**数据陈旧：** 在循环外缓存状态 → 条件函数内重新读取  

## 何时固定延迟也正确

要先 `waitFor` 到触发条件，再基于**已知**间隔（非瞎猜）等固定时长，并在注释写明计算依据（例如「100ms tick，需观测 2 个 tick → 200ms」）。

## 实际效果（节选）

某次会话：15 条 flaky tests → 通过率 60%→100%，耗时还降约 40%。
