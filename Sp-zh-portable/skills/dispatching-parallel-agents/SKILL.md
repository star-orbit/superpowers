---
name: dispatching-parallel-agents
description: 当你面对 2 个或以上彼此独立、无共享状态或顺序依赖的任务时使用
---

# 并行派发 agents（Parallel dispatch）

你把任务委派给上下文隔离的专业 agent。通过精确编写他们的指令与上下文，让他们保持专注并完成工作。他们**不应**继承你会话的上下文或历史——你只构造他们所需的内容。这也为你自己的协调工作腾出上下文。

当出现多个互不相关的失败（不同测试文件、不同子系统、不同 bug）时，逐个调查很浪费时间。每项调查彼此独立，可以并行进行。

**核心原则：** 每个独立的问题域派一个 agent。让他们并发工作。

## 何时使用

```dot
digraph when_to_use {
    "是否多个失败？" [shape=diamond];
    "彼此独立吗？" [shape=diamond];
    "单 agent 全盘调查" [shape=box];
    "每问题域一个 agent" [shape=box];
    "能并行吗？" [shape=diamond];
    "顺序执行 agents" [shape=box];
    "并行派发" [shape=box];

    "是否多个失败？" -> "彼此独立吗？" [label="是"];
    "彼此独立吗？" -> "单 agent 全盘调查" [label="否，相关"];
    "彼此独立吗？" -> "能并行吗？" [label="是"];
    "能并行吗？" -> "并行派发" [label="是"];
    "能并行吗？" -> "顺序执行 agents" [label="否，共享状态"];
}
```

**适用于：**
- 3+ 个测试文件失败且根因不同
- 多个子系统彼此独立地坏掉
- 每个问题无需其他问题的上下文即可理解
- 调查之间无共享状态

**不适用于：**
- 失败彼此相关（修一个可能修好别的）
- 需要理解整个系统状态
- agents 会互相干扰

## 模式

### 1. 划分独立域

按「什么坏了」归类失败：
- 文件 A 的测试：tool approval 流程
- 文件 B 的测试：batch completion 行为
- 文件 C 的测试：abort 功能

各域独立——修 tool approval 不应影响 abort 测试。

### 2. 编写聚焦的 agent 任务

每个 agent 得到：
- **明确范围：** 一个测试文件或子系统
- **清晰目标：** 让这些测试通过
- **约束：** 不要随意改无关代码
- **期望输出：** 你发现了什么、修了什么 的摘要

### 3. 并行派发

```typescript
// Claude Code / AI 环境示例
Task("Fix agent-tool-abort.test.ts failures")
Task("Fix batch-completion-behavior.test.ts failures")
Task("Fix tool-approval-race-conditions.test.ts failures")
// 三者并发执行
```

### 4. 审阅与合并

agents 返回后：
- 阅读每份摘要
- 确认改动不冲突
- 跑完整测试套件
- 合并所有变更

## Agent prompt 结构

好的 agent prompt：
1. **聚焦** —— 单一清晰的问题域
2. **自完备** —— 理解问题所需的上下文都在
3. **输出明确** —— agent 应返回什么？

```markdown
修复 src/agents/agent-tool-abort.test.ts 中 3 个失败用例：

1. "should abort tool with partial output capture" —— 期望 message 中含 'interrupted at'
2. "should handle mixed completed and aborted tools" —— 本应完成的 fast tool 却被 abort
3. "should properly track pendingToolCount" —— 期望 3 条结果实为 0

多为 timing/race。你的任务：

1. 阅读测试文件，理解每条测什么
2. 判断根因 —— timing 还是真 bug？
3. 修复方式：
   - 用基于事件的等待替换随意 sleep/timeout
   - 若在 abort 实现里发现 bug 则修复
   - 若测试的是已变更行为则调整期望值

不要只靠加大 timeout——找到真正原因。

返回：根因摘要 + 你做了哪些修改。
```

## 常见错误

**❌ 过宽：**「修掉所有测试」—— agent 会迷失  
**✅ 具体：**「修 agent-tool-abort.test.ts」—— 范围清晰  

**❌ 缺上下文：**「修 race condition」—— 不知道在哪  
**✅ 有上下文：** 贴上错误信息与测试名  

**❌ 无约束：** agent 可能大重构  
**✅ 有约束：**「不要改 production 代码」或「只改测试」  

**❌ 输出含糊：**「修好了」—— 你不知道改了啥  
**✅ 输出明确：**「返回根因与变更摘要」  

## 何时不要用

**相关失败：** 修一个可能治好别的——先一起查  
**需要全局上下文：** 必须看到整个系统才懂  
**探索式 debugging：** 还不清楚哪坏了  
**共享状态：** agents 会打架（同一文件、同一资源）

## 会话中的实例

**场景：** 大重构后 3 个文件共 6 个测试失败  

**失败：**
- agent-tool-abort.test.ts：3（timing）
- batch-completion-behavior.test.ts：2（tools 未执行）
- tool-approval-race-conditions.test.ts：1（execution count = 0）

**判断：** abort 逻辑、batch completion、race 各自独立  

**派发：**
```
Agent 1 → agent-tool-abort.test.ts
Agent 2 → batch-completion-behavior.test.ts
Agent 3 → tool-approval-race-conditions.test.ts
```

**结果：**
- Agent 1：timeout 换为基于事件的等待
- Agent 2：修正 event 结构 bug（threadId 位置）
- Agent 3：增加等待异步 tool 执行完成

**合并：** 改动互不冲突，全绿  

**节省时间：** 三个问题并行解决 vs 串行  

## 主要收益

1. **并行** —— 多项调查同时进行  
2. **聚焦** —— 每个 agent 范围窄、上下文更少  
3. **隔离** —— agents 互不干扰  
4. **速度** —— 三件活大约一件的时间  

## 验证

agents 返回后：
1. **读每份摘要** —— 弄清改了什么  
2. **检查冲突** —— 是否动到同一处代码  
3. **跑全量测试** —— 合在一起是否仍通过  
4. **抽查** —— agents 也可能犯系统性错误  

## 现实效果（节选）

来自某次 debugging 会话（2025-10-03）：
- 3 个文件 6 个失败
- 3 个 agent 并行
- 调查并发完成，改动成功合并，无冲突
