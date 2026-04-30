---
name: executing-plans
description: 当你有一份书面的 implementation plan，并要在另一会话（或带 review checkpoint 的流程）中执行时使用
---

# 执行 Plans（Executing Plans）

## 概述

加载 plan、批判性审阅、执行全部 task、完成后汇报。

**开始时声明：**「我正在使用 executing-plans skill 来实现本 plan。」

**说明：** 告知 human partner，Superpowers 在能使用 subagents 的平台上效果好得多。若有 subagent 支持（如 Claude Code 或 Codex），工作质量会明显提升。若平台支持 subagents，应使用 superpowers:subagent-driven-development 而非本 skill。

## 流程

### Step 1：加载并审阅 plan
1. 读取 plan 文件
2. 批判性审阅——记录疑问或顾虑
3. 若有顾虑：开始前先与 human partner 沟通
4. 若无顾虑：创建 TodoWrite 并继续

### Step 2：执行 tasks

对每个 task：
1. 标为 in_progress
2. 严格按步骤执行（plan 已拆成一口大小）
3. 按 plan 要求运行验证
4. 标为 completed

### Step 3：完成开发

全部 task 完成并验证后：
- 声明：「我将使用 finishing-a-development-branch skill 来收尾。」
- **必需子 skill：** superpowers:finishing-a-development-branch
- 按该 skill 跑测试、呈现选项、执行用户选择

## 何时停止并求助

**遇到下列情况立即停止执行：**
- 遇到阻塞（缺依赖、测试失败、指令不清）
- plan 有关键缺口无法开工
- 不理解某条指令
- 验证反复失败

**宁可问清也不要猜。**

## 何时回到前面步骤

**回到 Step 1 审阅当：**
- Partner 根据你的反馈更新了 plan
- 基本做法需要重新考虑

**不要硬闯阻塞** —— 停下来问。

## 记住
- 先批判性审阅 plan
- 严格按步骤执行
- 不要跳过验证
- plan 要求引用其他 skills 时要照做
- 阻塞时停止，不要猜
- 未经用户明确同意不要在 main/master 上开始实现

## 集成

**相关 workflow skills：**
- **superpowers:using-git-worktrees** —— 必需：开工前搭建隔离 workspace
- **superpowers:writing-plans** —— 产出本 skill 所执行的 plan
- **superpowers:finishing-a-development-branch** —— 全部 task 完成后收尾
