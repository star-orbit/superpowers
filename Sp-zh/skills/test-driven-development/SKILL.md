---
name: test-driven-development
description: 在实现任意 feature 或 bugfix、且尚未写实现代码时使用
---

# Test-Driven Development（TDD）

## 概述

先写测试。看它失败。再写最少实现让它通过。

**核心原则：** 若你没亲眼看到测试失败，就无法确定它在测正确的东西。

**违反字面规则就是违反精神规则。**

## 何时使用

**始终：**
- 新 feature
- Bug 修复
- 重构
- 行为变更

**例外（须经 human partner 同意）：**
- 用完即扔的原型
- 生成代码
- 配置文件

心想「这次跳过 TDD」？停。那是在自我合理化。

## 铁律

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

先写了实现代码？删掉。重来。

**无例外：**
- 不要留作「参考」
- 不要一边写测试一边「改编」那段代码
- 不要看它
- 删就是删

从测试重新开始实现。

## Red-Green-Refactor

```dot
digraph tdd_cycle {
    rankdir=LR;
    red [label="RED\n写失败测试", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="确认失败方式正确", shape=diamond];
    green [label="GREEN\n最少实现", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="确认通过\n全绿", shape=diamond];
    refactor [label="REFACTOR\n整理", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="下一项", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="是"];
    verify_red -> red [label="失败方式不对"];
    green -> verify_green;
    verify_green -> refactor [label="是"];
    verify_green -> green [label="否"];
    refactor -> verify_green [label="保持\n全绿"];
    verify_green -> next;
    next -> red;
}
```

### RED —— 写失败测试

写一条最小测试，展示期望行为。

<Good>
```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```
命名清楚、测真实行为、单一关注点
</Good>

<Bad>
```typescript
test('retry works', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```
命名含糊、其实在测 mock 而不是实现
</Bad>

**要求：**
- 单一行为
- 名称可读
- 真实代码路径（除非不可避免否则不用 mock）

### Verify RED —— 观察失败

**强制步骤，禁止跳过。**

```bash
npm test path/to/test.test.ts
```

确认：
- 是 fail（不是 throw/compile error）
- 失败信息与预期一致
- 失败是因为特性缺失（不是 typo）

**一跑就 green？** 你在测已有行为。修测试。

**报错？** 先修 error，再到「正确的」红。

### GREEN —— 最少代码

用最简单代码让测试通过。

<Good>
```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```
刚好够用
</Good>

<Bad>
```typescript
async function retryOperation<T>(
  fn: () => Promise<T>,
  options?: {
    maxRetries?: number;
    backoff?: 'linear' | 'exponential';
    onRetry?: (attempt: number) => void;
  }
): Promise<T> {
  // YAGNI
}
```
过度设计
</Bad>

不要为了通过测试而外加特性、顺带重构别处，或「顺便改进」超出测试所需。

### Verify GREEN —— 观察通过

**强制步骤。**

```bash
npm test path/to/test.test.ts
```

确认：
- 该测通过
- 其他测试仍通过
- 输出干净（无意外 error/warning）

**仍失败？** 修实现，别改测试（除非测试本身错了）。

**其它测挂了？** 立刻处理。

### REFACTOR —— 仅在全绿之后

- 消重复  
- 改好名字  
- 抽 helper  

保持全绿。**不要加新行为**。

### 重复

下一个 feature → 下一个失败测试。

## 何为好测试

| 质量 | Good | Bad |
|---------|------|-----|
| **最小** | 一事一测；名字里出现「且」就该拆 | `test('validates email and domain and whitespace')` |
| **清晰** | 名称描述行为 | `test('test1')` |
| **表意** | 展示期望 API | 掩盖代码应如何做 |

## 为何顺序重要

**「我写完后补测试验证就行」**

后补的测试一上来就 green。**立刻 green 什么都证明不了：**
- 可能测错对象
- 可能测实现而非行为
- 可能漏掉你已忘的 edge cases
- 你没看到它抓 bug

测试先行逼你看到失败，证明测试真在断言某物。

**「我已经手工测遍 edge cases」**

手工随意、不可复现：
- 没记录测了什么
- 代码一改无法同样重跑
- 压力下易漏
- 「我当时试没问题」≠ 系统覆盖

自动化测试是可重复的系统流程。

**「删掉 X 小时工作是浪费」**

沉没成本。**时间已经花掉了。**你现在只能选：
- 删掉按 TDD 重写（再累几小时，但可信）
- 留着后补测试（省半小时，信心低，易埋雷）

留着不可信代码才是浪费。无真实测试的运行代码是技术债。

**「TDD 教条， pragmatic 要懂得变通」**

TDD **就是** pragmatic：
- commit 前发现 bug（比在 prod debug 快）
- 防 regression（一断立刻知）
- 文档化行为（测试即用法示例）
- 敢重构（改随便改，测试兜底）

所谓「 pragmatic 捷径」= 线上 debug = 更慢。

**「后补测试spirit一样——仪式不重要」**

否。After 回答「代码现在做了什么」；before 回答「**应该**做什么」。

After 易被你的实现牵着走——你验证的是「你记得的边缘」，而不是「先于实现发现的边缘」。Before 逼你在写码前想清楚。

30 分钟后补的所谓测试 ≠ TDD：有覆盖率，**没有「测试会先红」的证明**。

## 常见借口

| 借口 | 现实 |
|--------|---------|
| 「太简单不用测」 | 简单代码也会坏；写测只要几十秒 |
| 「我之后再测」 | 后补立刻 green ≈ 没证明 |
| 「后补与先写目标一样」 | after = 做了什么；before = 该做什么 |
| 「已手工验证」 | 随意 ≠ 可复跑记录 |
| 「删小时工作是浪费」 | 沉没成本；留着未验证代码是债 |
| 「留着参考同时先写测试」 | 你会「改编」那段——等于 after；删干净 |
| 「要先摸索」 | 可以；扔掉探索产物，再从 TDD 开始 |
| 「难写说明设计不清」 | 听测试的信号；难测常等于难用 |
| 「TDD 拖慢」 | TDD 比事后 debug 快； pragmatic = 先手测试 |
| 「手工更快」 | 手工不覆盖每次变更的成本 |
| 「老代码没测试」 | 你在改进它——给它补测 |

## 危险信号 —— 停重来

- 先写实现再测试
- 测试写在实现后面
- 测试一写就 green
- 说不清测试为何刚才失败
- 「稍后再补」测试
- 「就这一次」自我合理化  
- 「已手工试过」因而跳过  
- 「后补目的一样」  
- 「spirit 重于仪式」  
- 「留参考 / 改编旧码」  
- 「已花了 X 小时删了可惜」  
- 「TDD 教条我 pragmatic」  
- 「但这次情况特别…」  

**这些都意味着：删掉实现代码，从 TDD 重来。**

## 示例：修 Bug

**Bug：** 空邮箱被接受

**RED**
```typescript
test('rejects empty email', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});
```

**Verify RED** — FAIL，与预期相符

**GREEN** — `submitForm` 增加空串校验  

**Verify GREEN** — PASS  

**REFACTOR** — 若多处校验再抽取

## 完成前自检

- [ ] 每个新函数/方法都有测试  
- [ ] **实现前**每条测试都亲眼见过失败  
- [ ] 每次失败原因符合预期（特性缺失，而非 typo）  
- [ ] 用最简代码拉 green  
- [ ] 全集测试通过  
- [ ] 输出干净  
- [ ] 尽量用真实路径（mock 仅必要时）  
- [ ] Edge case 与错误路径覆盖  

有一项打不了勾 ≈ 你跳过了 TDD。重来。

## 卡住时

| 问题 | 做法 |
|---------|----------|
| 不知怎么测 | 先写理想 API —— 先写断言 —— 问 human partner |
| 测试太啰嗦 | 设计可能过复杂——简化接口 |
| 到处是 mock | 耦合过高——dependency injection |
| setup 巨型 | 抽 helper——仍啰嗦则简化设计 |

## 与 Debugging 衔接

找到 bug → 写**失败**测试复现 → 按 TDD 闭环。测试既证明修复也防 regression。

无测试不修 bug。

## Testing Anti-Patterns

加 mock 或测试工具时请读 `@testing-anti-patterns.md`：
- 测 mock 行为而非真实行为
- 为测试往 production class 塞 test-only API
- 不理解依赖就 mock

## 最后一条

```
生产代码 ⇒ 先有失败过的测试  
否则 ⇒ 不叫 TDD
```

未经 human partner 特许，不设例外。
