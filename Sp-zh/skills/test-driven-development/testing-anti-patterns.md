# Testing Anti-Patterns

**何时加载：** 编写或改动测试、增加 mocks，或 tempted 给 production class 加 test-only API 时。

## 概述

测试必须验证**真实行为**，不是 mock 行为。Mocks 是用来隔离的工具，不是被测对象。

**Core principle：** 测代码做了什么，不测 mocks 做了什么。

**严格遵循 TDD 能避免这些反模式。**

## 铁律

```
1. NEVER test mock behavior
2. NEVER add test-only methods to production classes
3. NEVER mock without understanding dependencies
```

## Anti-Pattern 1：测 Mock 行为

**错误示例：**
```typescript
// ❌ BAD: Testing that the mock exists
test('renders sidebar', () => {
  render(<Page />);
  expect(screen.getByTestId('sidebar-mock')).toBeInTheDocument();
});
```

**为何错：**
- 验证的是 mock 在不在，而不是组件是否真的工作
- mock 在有就绿、拆掉就红
- 对真实行为零信息

**human partner 式纠错：**「我们这是在测 mock 的行为吗？」

**修法：**
```typescript
// ✅ GOOD: Test real component or don't mock it
test('renders sidebar', () => {
  render(<Page />);  // Don't mock sidebar
  expect(screen.getByRole('navigation')).toBeInTheDocument();
});

// OR if sidebar must be mocked for isolation:
// Don't assert on the mock - test Page's behavior with sidebar present
```

### 门禁

```
在对任何 mock 元素断言之前：
  问：「我测的是真实组件行为，还是在测 mock 存在？」

  若是后者：
    停——删断言或解开 mock

  改测真实行为
```

## Anti-Pattern 2：Production 里的 Test-Only 方法

（代码示例与原版相同；说明略译）

**为何错：** 污染 production API；若误调用有危险；违反 YAGNI；混淆生命周期。

**修法：** 把清理逻辑放到 `test-utils`，production class 不暴露 `destroy()` 这类仅测试用的方法。

### 门禁

```
给 production class 加方法前：
  问：「是否仅测试在用？」

  若是 → 停，放到 test utilities

  再问：「这个类是否拥有该资源的 lifecycle？」

  若否 → 停，换正确的类承载该方法
```

## Anti-Pattern 3：不理解就 Mock

mock 挡住测试依赖的 side effect（例如写配置）会导致「该抛不抛」「该红不红」。

**修法：** mock 较慢或外部的**更底层**，保留测试仍需的行为；若不清晰，先用真实实现跑通再最小化 mock。

### 门禁

```
Mock 任一方法前：
  先停——别急着 mock

  1. 真实方法有哪些 side effect？
  2. 本测试是否依赖其中任意一种？
  3. 我是否完全理解测试需要什么？

  若依赖 side effect：在更低层 mock，或保留必要行为的 test double
  若不确定：先用真实实现跑，观察再决定最小 mock 点
```

## Anti-Pattern 4：不完整的 Mock

局部 mock 缺字段 → 下游访问时 silent fail；测绿但 integration 挂。

**铁律：** mock 的数据结构应贴近真实 API / schema，而不是只填你眼前两行会用到的字段。

### 门禁

创建 mock 响应前：对照真实 API 文档或样例，包含下游可能消费的全部字段；不确定就按文档全量字段造。

## Anti-Pattern 5：Integration tests 成事后想法

实现标完成却没有测 —— 测试是实现的一部分，不是可选项。TDD 本可避免。

## Mock 过于复杂时

征兆：setup 比正文长、为绿而 mock 一切、mock 缺真实组件方法…

**问：**「这里真的需要 mock 吗？」—— 往往真实组件的 integration test 更简单。

## TDD 如何防这些坑

1. 先写测 → 逼你想清在测什么  
2. 看它失败 → 确认测的是真实路径  
3. 最少实现 → test-only API 难混进来  
4. 先见真实依赖再决定 mock 边界  

**若在测 mock 行为，你已经偏离了 TDD。**

## 速查

| Anti-Pattern | 修法 |
|--------------|-----|
| 对 mock DOM 断言 | 测真实组件或 unmock |
| Production test-only 方法 | 移到 test utilities |
| 不懂就 mock | 先理解依赖，再最小 mock |
| 残缺 mock | 对齐真实 API 结构 |
| 测是后话 | TDD：测先行 |
| Mock 过度复杂 | 考虑 integration test |

## 危险信号

- 断言 `*-mock` 的 test id  
- 某方法仅 test 文件调用  
- mock setup 占测试大半篇幅  
- 去掉 mock 测试就挂  
- 说不清为何需要 mock  
- 「先 mock 保平安」

## 底线

**Mocks 是隔离工具，不是被测对象。**

若 TDD 让你发现自己其实在测 mock，路线已错：改测真实行为，或质疑 mock 是否必要。
