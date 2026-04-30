---
name: subagent-driven-development
description: 在当前会话中执行彼此独立的 implementation plan tasks 时使用
---

# Subagent-Driven Development

每个 task 派发全新 subagent，task 完成后做**两阶段 review**：先做 spec compliance，再做 code quality。

**为何用 subagents：** 把任务交给上下文隔离的专业 agent。通过精确编写指令与上下文，让他们聚焦并成功完成。他们**不应**继承你会话的上下文或历史——你只给需要的部分。这也为你留出上下文做协调。

**核心原则：** 每 task 新 subagent + 两阶段 review（先 spec、后 quality）= 高质量、快速迭代

## 何时使用

```dot
digraph when_to_use {
    "有 implementation plan？" [shape=diamond];
    "tasks 大体独立？" [shape=diamond];
    "留在本会话？" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "手写执行或先做 brainstorming" [shape=box];

    "有 implementation plan？" -> "tasks 大体独立？" [label="是"];
    "有 implementation plan？" -> "手写执行或先做 brainstorming" [label="否"];
    "tasks 大体独立？" -> "留在本会话？" [label="是"];
    "tasks 大体独立？" -> "手写执行或先做 brainstorming" [label="否，强耦合"];
    "留在本会话？" -> "subagent-driven-development" [label="是"];
    "留在本会话？" -> "executing-plans" [label="否，并行会话"];
}
```

**相对 Executing Plans（并行会话）：**
- 同一会话（无上下文切换）
- 每 task 新 subagent（避免上下文污染）
- 每 task 后两阶段 review：先做 spec compliance，再做 code quality
- 迭代更快（task 之间无需 human-in-loop）

## 流程

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_per_task {
        label="每个 Task";
        "派发 implementer subagent（./implementer-prompt.md）" [shape=box];
        "Implementer 提问？" [shape=diamond];
        "回答问题、补充上下文" [shape=box];
        "Implementer 实现、测试、commit、自检" [shape=box];
        "派发 spec reviewer（./spec-reviewer-prompt.md）" [shape=box];
        "Spec reviewer：代码符合 spec？" [shape=diamond];
        "Implementer 修 spec 缺口" [shape=box];
        "派发 code quality reviewer（./code-quality-reviewer-prompt.md）" [shape=box];
        "Code quality reviewer 通过？" [shape=diamond];
        "Implementer 修质量问题" [shape=box];
        "在 TodoWrite 标记 task 完成" [shape=box];
    }

    "读 plan，抽出全部 tasks 全文与上下文，建 TodoWrite" [shape=box];
    "还有 tasks？" [shape=diamond];
    "派发对整个实现的 final code reviewer" [shape=box];
    "使用 superpowers:finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "读 plan，抽出全部 tasks 全文与上下文，建 TodoWrite" -> "派发 implementer subagent（./implementer-prompt.md）";
    "派发 implementer subagent（./implementer-prompt.md）" -> "Implementer 提问？";
    "Implementer 提问？" -> "回答问题、补充上下文" [label="是"];
    "回答问题、补充上下文" -> "派发 implementer subagent（./implementer-prompt.md）";
    "Implementer 提问？" -> "Implementer 实现、测试、commit、自检" [label="否"];
    "Implementer 实现、测试、commit、自检" -> "派发 spec reviewer（./spec-reviewer-prompt.md）";
    "派发 spec reviewer（./spec-reviewer-prompt.md）" -> "Spec reviewer：代码符合 spec？";
    "Spec reviewer：代码符合 spec？" -> "Implementer 修 spec 缺口" [label="否"];
    "Implementer 修 spec 缺口" -> "派发 spec reviewer（./spec-reviewer-prompt.md）" [label="re-review"];
    "Spec reviewer：代码符合 spec？" -> "派发 code quality reviewer（./code-quality-reviewer-prompt.md）" [label="是"];
    "派发 code quality reviewer（./code-quality-reviewer-prompt.md）" -> "Code quality reviewer 通过？";
    "Code quality reviewer 通过？" -> "Implementer 修质量问题" [label="否"];
    "Implementer 修质量问题" -> "派发 code quality reviewer（./code-quality-reviewer-prompt.md）" [label="re-review"];
    "Code quality reviewer 通过？" -> "在 TodoWrite 标记 task 完成" [label="是"];
    "在 TodoWrite 标记 task 完成" -> "还有 tasks？";
    "还有 tasks？" -> "派发 implementer subagent（./implementer-prompt.md）" [label="是"];
    "还有 tasks？" -> "派发对整个实现的 final code reviewer" [label="否"];
    "派发对整个实现的 final code reviewer" -> "使用 superpowers:finishing-a-development-branch";
}
```

## 模型选择

为省钱提速，对每个角色用最弱但够用的模型。

**机械实现**（孤立函数、spec 清晰、1–2 文件）：fast/cheap model。plan 写得好时多数实现都属于此类。

**整合与判断**（多文件、模式匹配、debugging）：standard model。

**架构、设计、review**：能力最强的可用 model。

**复杂度信号：**
- 触及 1–2 文件且 spec 完备 → cheap
- 多文件、integration 顾虑 → standard
- 需设计判断或广域理解 codebase → strongest

## 处理 Implementer 状态

Implementer 回报四种状态之一：

**DONE：** 进入 spec compliance review。

**DONE_WITH_CONCERNS：** 完成但有疑虑。先读疑虑。若是正确性或范围问题，review 前先处理；若只是观察（如「文件变大了」），记下再 review。

**NEEDS_CONTEXT：** 缺信息。补上下文后重新派发。

**BLOCKED：** 无法完成。评估阻塞：
1. 若是上下文——补全后同模型重派
2. 若需要更强推理——换更强 model 重派
3. 若 task 过大——拆分
4. 若 plan 本身错误——升级给 human

**绝不**无视 escalation，或既不改变输入又让同模型瞎重试。说卡住了就要改一些东西。

## Prompt 模板

- `./implementer-prompt.md` — implementer  
- `./spec-reviewer-prompt.md` — spec reviewer  
- `./code-quality-reviewer-prompt.md` — code quality reviewer  

## 示例流程（节选）

```
你：我正用 Subagent-Driven Development 执行本 plan。

[读 plan：docs/superpowers/plans/feature-plan.md]
[抽出 5 个 tasks 全文与上下文]
[建 TodoWrite]

Task 1: Hook 安装脚本
[派发 implementation subagent，附 Task 1 全文 + 上下文]

Implementer: 「开始前——hook 装 user 还是 system 级？」
你：「User：~/.config/superpowers/hooks/」
…
[Spec reviewer ✅ → Code reviewer ✅ → TodoWrite 勾选 Task 1]

Task 2: …（类似；若有 spec 问题则修到 ✅ 再继续）

全部 tasks 完成后 → final code reviewer → finishing-a-development-branch
```

## 优势

**相对手写执行：**
- Subagents 更自然遵循 TDD
- 每 task 新上下文
- 并行安全（互不踩文件）
- 可在开工前与过程中提问

**相对 Executing Plans：**
- 同会话无须交接
- 持续推进无须等待
- Review checkpoint 自动插入

## 危险信号

**绝不：**
- 未经用户明确同意在 main/master 开工
- 跳过任一 review（spec 或 quality）
- 有问题未修就往下走
- **并行**派发多个 implementation subagent（易冲突）
- 让 subagent 自己读 plan 文件（应提供全文）
- 缺少场景上下文（须知 task 在整个图景中的位置）
- 无视 subagent 的问题
- Spec review 没过就算「差不多」
- 跳过 reviewer 提出的问题迭代
- Implementer **自检不能替代真实 review**（两段都要）
- **Spec ✅ 之前就开 code quality review**（顺序错）
- 任一 review 未闭环就进下一 task

**若 reviewer 发现问题：** 同一 Implementer（或按其流程）修 → 再审 → 重复至通过。

**若 subagent 搞砸 task：** 可派专门的 fix subagent 并给精确指令——不要自己来补（会污染上下文）。

## 集成

**必需 workflows：**
- **superpowers:using-git-worktrees** —— 开工前 isolation  
- **superpowers:writing-plans** —— 产出被执行的 plan  
- **superpowers:requesting-code-review** —— reviewer subagent 模板  
- **superpowers:finishing-a-development-branch** —— 全部完成后收尾  

**Subagents 宜用：**
- **superpowers:test-driven-development**

**备选：**
- **superpowers:executing-plans** —— 要用并行会话时
