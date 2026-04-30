---
name: requesting-code-review
description: 在完成任务、实现 major feature，或合并前用于确认工作符合需求时使用
---

# 请求 Code Review（Requesting Code Review）

派发 superpowers:code-reviewer subagent，在问题扩散前拦截。 reviewer 会得到精心裁剪的上下文——**绝不是**你会话的流水账。这让 reviewer 聚焦工作产物而非你的思路，也为你保留上下文继续干活。

**核心原则：** 早 review、常 review。

## 何时请求 review

**必须：**
- subagent-driven development 中**每个 task 之后**
- 完成 major feature 之后
- 合并进 main 之前

**可选但很有价值：**
- 卡住时（新视角）
- 重构前（基线检查）
- 修完复杂 bug 后

## 如何请求

**1. 取 git SHA：**
```bash
BASE_SHA=$(git rev-parse HEAD~1)  # 或 origin/main
HEAD_SHA=$(git rev-parse HEAD)
```

**2. 派发 code-reviewer subagent：**

使用 Task 工具，类型 superpowers:code-reviewer，按 `code-reviewer.md` 模板填写。

**占位符：**
- `{WHAT_WAS_IMPLEMENTED}` —— 你刚做了什么
- `{PLAN_OR_REQUIREMENTS}` —— 应该达成什么
- `{BASE_SHA}` —— 起始 commit
- `{HEAD_SHA}` —— 结束 commit
- `{DESCRIPTION}` —— 简短摘要

**3. 处理反馈：**
- Critical：立即修
- Important：继续前先修
- Minor：记下稍后
- reviewer 明显错了则 pushback（附理由）

## 示例

```
[刚完成 Task 2：添加校验函数]

你：继续前先 request code review。

BASE_SHA=$(git log --oneline | grep "Task 1" | head -1 | awk '{print $1}')
HEAD_SHA=$(git rev-parse HEAD)

[派发 superpowers:code-reviewer subagent]
  WHAT_WAS_IMPLEMENTED: 对话索引的校验与修复函数
  PLAN_OR_REQUIREMENTS: docs/superpowers/plans/deployment-plan.md 的 Task 2
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661
  DESCRIPTION: 新增 verifyIndex()、repairIndex()，覆盖 4 类问题

[Subagent 返回]:
  Strengths: 架构清晰，有真实测试
  Issues:
    Important: 缺 progress 指示
    Minor: 上报间隔魔数 100
  Assessment: 可继续

你: [修 progress 指示]
[进入 Task 3]
```

## 与工作流集成

**Subagent-Driven Development：**
- **每个 task 后** review
- 在问题叠加前抓住
- 进下一 task 前先修

**Executing Plans：**
- 每批（如 3 个 task）后 review
- 吸收反馈再继续

**Ad-Hoc Development：**
- 合并前 review
- 卡住时 review

## 危险信号

**绝不：**
- 因为「很简单」跳过 review
- 忽略 Critical
- Important 未修就推进
- 对有效技术反馈狡辩

**若 reviewer 错了：**
- 用技术 reasoning pushback
- 用代码/测试证明可行
- 请求澄清

模板见：`requesting-code-review/code-reviewer.md`
