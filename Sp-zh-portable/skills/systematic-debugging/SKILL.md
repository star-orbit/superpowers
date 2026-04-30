---
name: systematic-debugging
description: 遇到任何 bug、测试失败或非预期行为，在提议修复方案之前使用
---

# Systematic Debugging

## 概述

随机改代码浪费时间还会制造新 bug；快速补丁往往掩盖深层问题。

**核心原则：** 先找 root cause，再谈修复。**只治标不治本 = 失败。**

**违反流程的字面步骤，就是违反 debugging 的精神。**

## 铁律

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

未完成 Phase 1，不得提议修复。

## 何时使用

适用于**任意**技术问题：
- 测试失败
- 线上 bug
- 非预期行为
- Performance 问题
- Build 失败
- Integration issues

**尤其要在下列情况使用：**
- Time pressure（紧急时更容易瞎猜）
- 「先 quick fix 一下很明显」
- 已经试了多种修法仍不行
- 上次修复没用
- 你并未完全理解问题

**不要因为下列理由跳过：**
- 看起来像 simple issue（简单 bug 也有 root cause）
- 赶时间（乱试比系统化更慢）
- Manager 要「立刻修好」（系统化比来回 thrash 更快）

## 四个阶段

必须顺序完成每一阶段后才能进入下一阶段。

### Phase 1：Root Cause Investigation

**在尝试任何修复之前：**

1. **认真阅读错误信息**
   - 别跳过 error/warning
   - 常含直接解法
   - 读完整个 stack trace
   - 记下行号、路径、错误码

2. **稳定复现**
   - 能否可靠触发？
   - 确切步骤？
   - 是否每次？
   - 不稳定 → 多收集数据，不要猜

3. **核对近期变更**
   - 什么改动可能触发？
   - `git diff`、recent commits
   - 新依赖、配置变更
   - 环境差异

4. **多组件系统里收集证据**

   **若系统有多层链路（CI → build → signing，API → service → database）：**

   **提议修复前先加 diagnostic instrumentation：**
   ```
   对每个组件边界：
     - 记录进入组件的数据
     - 记录离开组件的数据
     - 校验 environment/config 是否层层传递
     - 检查每层状态

   跑一遍收集「断在哪一层」的证据
   再分析证据锁定失败组件
   再针对该组件深入
   ```

5. **追踪 data flow**

   **若错误深埋在 call stack：**

   见同目录 `root-cause-tracing.md` 的完整 backward tracing。

   **速记：**
   - 坏值从哪来？
   - 谁用坏值调了这里？
   - 一路向上追到源头
   - 在**源头**修，不在症状处贴膏药

### Phase 2：Pattern Analysis

**先找模式再改：**

1. **找能工作的对照**
   - 同仓库里相似的、正常工作的代码
   - 「像坏掉的那坨但工作正常的」是什么？

2. **对照参考实现**
   - 若在实现某种 pattern，完整读完 reference implementation，**勿略读**

3. **列出差异**
   - 工作 vs 损坏，每一项不同都记下来
   - 别想当然「这应该没关系」

4. **弄清依赖**
   - 还需要哪些组件？
   - 哪些 settings、config、environment？
   - 隐含假设有哪些？

### Phase 3：Hypothesis and Testing

**科学方法：**

1. **单一假设**
   - 明文写出：「我认为 root cause 是 X，因为 Y」
   - 要具体

2. **最小化验证**
   - 最小改动验证假设
   - 一次只动一个变量
   - 不要一次改一堆

3. **验证后再继续**
   - 奏效 → Phase 4
   - 不奏效 → 新假设
   - **别把更多修复摞上去**

4. **真不懂就说**
   - 「我不懂 X」
   - 别装懂
   - 求助或再调研

### Phase 4：Implementation

**修 root cause，不是症状：**

1. **先造失败用例**
   - 最简单复现路径
   - 能自动化就写测试；没有框架则 one-off script
   - **修之前必须有**
   - 写正规失败测试时用 `superpowers:test-driven-development`

2. **单一修复**
   - 对准已确认的 root cause
   - **一次一个改动**
   - 不搞「顺手重构」大礼包

3. **验证修复**
   - 原问题测过了吗？
   - 别的测试还好吗？
   - 现象真的消失了吗？

4. **若还没好**
   - **停**
   - 数一下已尝试几次修复？
   - **少于 3 次：** 带着新情报回到 Phase 1
   - **≥ 3 次：** **停**，质疑 architecture（见下 Step 5）
   - 未经架构讨论勿试 Fix #4

5. **3+ 次失败：质疑 Architecture**

   **预示架构问题的模式：**
   - 每次修完又在别处冒出 shared state / coupling
   - 修复需要「大重构」才做得动
   - 修了 A，B 又坏

   **停下来问根本：**
   - 这套 pattern 是否成立？
   - 我们是不是「惯性硬撑」？
   - 该重构架构还是继续贴症状补丁？

   **与 human partner 讨论后再动手**

   这不是「假设错了」——而是 **architecture 本身不对**。

## 危险信号 —— 停下按流程重来

若你闪过这些念头：
- 「先 quick fix，以后再查」
- 「改下 X 看看行不行」
- 「多改几处再跑测试」
- 「先跳过测试手工验」
- 「八成是 X，我直接修」
- 「没完全懂但没准能 work」
- 「pattern 说要 X，我稍微改一改」
- 「主要问题是这些：[列修复清单但无 investigation]」
- 在 tracing data flow 之前就抛方案
- **「再试最后一次」而你已试过 2+**
- **每修一处新地方又坏**

**全部 ⇒ 停。回 Phase 1。**

**3+ 次修复失败：** 质疑 architecture（见 Phase 4 第 5 步）

## human partner 在说你方式不对的信号

**注意这些纠错：**
- 「是不是其实没那样发生？」—— 你没验证就假设了
- 「加的东西能帮我们看到……吗？」—— 你该先取证
- 「别猜」—— 没理解就上方案
- 「Ultrathink」—— 要质疑根基而不只是表面症状
- 「我们是不是卡住了？」（语气沮丧）—— 你走偏了

**看到这些：** 停。回 Phase 1。

## 常见自我合理化

| 借口 | 事实 |
|--------|---------|
| 「问题简单不用流程」 | 简单 bug 也有根因；流程对它们也很快 |
| 「紧急没时间」 | 系统化比瞎试更快 |
| 「先试一把再 investigate」 | 第一次修法会定习惯，开头就要做对 |
| 「确认有效后再补测试」 | 无测试的修复站不住 |
| 「一次改多处省时间」 | 分不清谁起效，还会引入新 bug |
| 「参考太长我抓重点」 | 半懂 pattern 必定埋雷——通读 |
| 「我看到问题了这就修」 | 看到症状 ≠ 理解 root cause |
| 「再试一次」（已失败 2+） | 3+ ≈ architecture 有问题 |

## 速查表

| Phase | 要点 | 完成标准 |
|-------|---------------|------------------|
| **1. Root Cause** | 读报错、复现、查变更、取证 | 理解 WHAT 与 WHY |
| **2. Pattern** | 找正常对照、逐项对比 | 列出差异 |
| **3. Hypothesis** | 立论、最小验证 | 证实或换新假设 |
| **4. Implementation** | 失败用例 → 单一修复 → 验证 | Bug 消失、测试绿 |

## 若流程走到「似乎没有 root cause」

若系统化调查表明问题确属 environmental、timing、或外部：
1. 你已完成流程职责
2. 记录查了哪些
3. 做恰当处理（retry、timeout、更清晰的报错）
4. 加 monitoring/logging

**但是：** 宣称「找不到根因」的案例里大约 95% 是调查不彻底。

## 配套材料

本目录：
- **`root-cause-tracing.md`** — 沿 call stack 反向追溯触发点  
- **`defense-in-depth.md`** — root cause 明确后在多层加校验  
- **`condition-based-waiting.md`** — 用条件轮询替换随意 timeout  

**相关 skills：**  
- **superpowers:test-driven-development** — Phase 4 写失败测试  
- **superpowers:verification-before-completion** — 声称成功前先验证  

## 实际效果（节选）

- 系统化：约 15–30 分钟闭环  
- 乱试：常 2–3 小时 thrash  
- 一次修对率对比约 95% vs 40%  
- 新引入 bug：接近零 vs 很常见  
