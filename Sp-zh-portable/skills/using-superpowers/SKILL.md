---
name: using-superpowers
description: 在任意会话开始时使用——说明如何查找与使用 skills，并要求在给出任何回复（包括澄清性问题）之前先调用 Skill 工具
---

<SUBAGENT-STOP>
若你是作为 subagent 被派发来执行某项具体任务，可跳过本 skill。
</SUBAGENT-STOP>

<EXTREMELY-IMPORTANT>
只要你认为某件事有哪怕 1% 的概率需要用上某个 skill，你就**绝对必须**调用该 skill。

若某个 skill 适用于你的任务，你没有选择权，**必须使用**。

这一点不可讨价还价，不是可选项；不要为自己找理由绕开。
</EXTREMELY-IMPORTANT>

## 指令优先级（Instruction Priority）

Superpowers 的 skills 会覆盖默认 system prompt 的行为，但**用户的明确指令始终优先**：

1. **用户显式说明**（CLAUDE.md、GEMINI.md、AGENTS.md、直接请求）——最高优先级
2. **Superpowers skills**——在与默认系统行为冲突时覆盖后者
3. **默认 system prompt**——最低优先级

若 CLAUDE.md、GEMINI.md 或 AGENTS.md 写明「不要用 TDD」，而某个 skill 写「始终用 TDD」，以用户说明为准。用户说了算。

## 如何访问 Skills

**在 Claude Code：** 使用 `Skill` 工具。调用 skill 后，其内容会加载并展示给你——直接照做。不要用 Read 工具去读 skill 文件。

**在 Copilot CLI：** 使用 `skill` 工具。Skills 会从已安装插件自动发现。`skill` 工具与 Claude Code 的 `Skill` 工具用法一致。

**在 Gemini CLI：** 通过 `activate_skill` 工具激活 skills。Gemini 在会话开始时加载 skill 元数据，并在需要时加载完整正文。

**在其他环境：** 查阅各平台文档，确认 skills 如何加载。

## 平台适配（Platform Adaptation）

Skills 中的工具名以 Claude Code 为准。非 CC 平台：请看 `references/copilot-tools.md`（Copilot CLI）、`references/codex-tools.md`（Codex）中的工具对应关系。Gemini CLI 用户会通过 GEMINI.md 自动加载工具映射。

# 使用 Skills

## 规则

**在做出任何回复或动作之前，先调用相关或被点名的 skills。** 即便只有约 1% 的概率适用，也应调用以确认。若调用后发现并不适用，可以不再遵循该 skill。

```dot
digraph skill_flow {
    "收到用户消息" [shape=doublecircle];
    "即将进入 PlanMode？" [shape=doublecircle];
    "已经做过 brainstorming？" [shape=diamond];
    "调用 brainstorming skill" [shape=box];
    "是否有任何 skill 可能适用？" [shape=diamond];
    "调用 Skill 工具" [shape=box];
    "告知：正在使用 [skill] 以 [目的]" [shape=box];
    "是否有 checklist？" [shape=diamond];
    "为每项创建 TodoWrite 待办" [shape=box];
    "严格按 skill 执行" [shape=box];
    "回复（含澄清）" [shape=doublecircle];

    "即将进入 PlanMode？" -> "已经做过 brainstorming？";
    "已经做过 brainstorming？" -> "调用 brainstorming skill" [label="否"];
    "已经做过 brainstorming？" -> "是否有任何 skill 可能适用？" [label="是"];
    "调用 brainstorming skill" -> "是否有任何 skill 可能适用？";

    "收到用户消息" -> "是否有任何 skill 可能适用？";
    "是否有任何 skill 可能适用？" -> "调用 Skill 工具" [label="是，哪怕仅 1%"];
    "是否有任何 skill 可能适用？" -> "回复（含澄清）" [label="肯定不适用"];
    "调用 Skill 工具" -> "告知：正在使用 [skill] 以 [目的]";
    "告知：正在使用 [skill] 以 [目的]" -> "是否有 checklist？";
    "是否有 checklist？" -> "为每项创建 TodoWrite 待办" [label="是"];
    "是否有 checklist？" -> "严格按 skill 执行" [label="否"];
    "为每项创建 TodoWrite 待办" -> "严格按 skill 执行";
}
```

## 危险信号（Red Flags）

下面这些想法等于「停」——你在为自己找理由合理化：

| 想法 | 事实 |
|---------|---------|
| "这只是个简单问题" | 提问也是任务。先查是否有 skill。 |
| "我需要先多问点上下文" | 先做完 skill 检查，再问澄清性问题。 |
| "让我先看看代码库" | Skills 会告诉你**如何**探索。先检查。 |
| "我快速看下 git/文件就行" | 文件里没有对话上下文。先查 skill。 |
| "让我先收集信息" | Skills 告诉你**如何**收集信息。 |
| "这用不着正式 skill" | 只要有对应 skill，就用。 |
| "我记得这个 skill" | Skills 会迭代。读当前版本。 |
| "这不算任务吧" | 有动作就是任务。查 skill。 |
| "用大 skill 小题大做了" | 简单问题常会拖复杂。用起来。 |
| "我先只做这一小步" | 做任何事之前先检查。 |
| "现在这样很高效" | 无章法的行动浪费时间，skills 就是防这个。 |
| "我懂这个概念" | 懂概念不等于在用 skill。调用它。 |

## Skill 优先级

当多个 skills 可能都适用时，按此顺序：

1. **流程类 skill 在先**（brainstorming、debugging）——决定**如何**处理任务  
2. **实现类 skill 在后**（如 frontend-design、mcp-builder）——指导具体执行  

「我们做 X」→ 先 brainstorming，再实现类 skills。  
「修这个 bug」→ 先 systematic debugging，再领域相关 skills。

## Skill 类型

**Rigid（刚性）**（如 TDD、debugging）：按原文执行，不要因为「省事」弱化纪律。

**Flexible（灵活）**（模式类）：可把原则适配到上下文。

具体属于哪类，skill 正文会说明。

## 用户说明（User Instructions）

用户说明讲的是**做什么（WHAT）**，不是**怎么做（HOW）**。「加个 X」「修 Y」不代表可以跳过工作流程。
