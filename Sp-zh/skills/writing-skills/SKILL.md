---
name: writing-skills
description: 创建新 skill、修改现有 skill，或在部署前验证 skill 生效时使用
---

# Writing Skills

## 概述

**编写 skills ≈ 把 TDD 用在流程文档上。**

**个人 skills 存放在各 agent 的目录（Claude Code：`~/.claude/skills`，Codex：`~/.agents/skills/`）。**

你先写测试用例（subagent + pressure scenario），看它失败（无 skill 的 baseline），再写 skill（文档），再看它通过（有 skill 时 agent 遵从），最后 refactor（堵 loophole）。

**核心原则：** 若你没观察到「没有该 skill 时 agent 会如何失败」，就无法确定这份 skill 是否教对了东西。

**必备背景：** 必须先理解 `superpowers:test-driven-development`。该 skill 定义 RED-GREEN-REFACTOR；本 skill 把它适配到文档。

**官方补充：** Anthropic 的 authoring 实务见 `anthropic-best-practices.md`（英文原文）；本 skill 仍以 TDD 流程为主轴。

## 什么是 Skill？

**Skill** 是已验证手法、pattern 或工具的参考说明，帮助后续的 Claude（或其它 agent）找到并套用有效路径。

**是：** 可复用技术、patterns、工具、参考手册  
**不是：** 你只解决过一次的问题的叙事

## 与 TDD 的对应

| TDD | Skill |
|-----|--------|
| Test case | 带 subagent 的 pressure scenario |
| Production code | `SKILL.md` |
| RED | 无 skill 时 agent 犯规（baseline） |
| GREEN | 有 skill 时遵从 |
| Refactor | 堵 loophole，仍保持遵从 |
| 先写测 | **先**跑 baseline，再写 skill |
| 观察失败 | 逐字记录 rationalization |
| 最少实现 | 只针对观察到的犯规写 skill |
| 观察通过 | 再跑同一 scenario |
| 再循环 | 新借口 → 补洞 → 再验 |

全流程遵循 RED-GREEN-REFACTOR。

## 何时新建 Skill

**该建：** 对你来说不直观；会跨项目复用；适用范围广（非单一项目）；他人也受益  

**不该建：** 一次性解法；别处已有标准文档；仅项目惯例（写 CLAUDE.md）；可用 regex/校验自动强制执行的事（留给工具，不写长篇 judgment 文档）

## Skill 类型

- **Technique**：有步骤的手法（如 condition-based-waiting）  
- **Pattern**：怎么想问题（mental model）  
- **Reference**：API/命令参考书  

## 目录结构

```
skills/
  skill-name/
    SKILL.md
    supporting-file.*
```

扁平 namespace。**另起文件：** 超重参考（100+ 行）、可执行工具。**内联：** 原则、短篇代码（少于约 50 行）。

## SKILL.md 结构

YAML frontmatter 必填 `name`、`description`（总长 ≤1024 字符，参见 [agentskills.io/specification](https://agentskills.io/specification)）。

- `name`：字母数字连字符  
- **`description`：第三人称，只写「何时该读」不写流程**——建议以「Use when …」句式起头（可中英混合以利检索）、写触发条件与症状；**不要**概括 workflow（见下 CSO）。总长尽量控制在约 500 字符以内。

正文建议含：Overview、When to Use、（非显然决策可配小流程图）、Core Pattern、Quick Reference、Implementation、Common Mistakes。

## Claude Search Optimization（CSO）

未来实例靠 `description` 决定是否加载。**description = 触发条件，不是说明书。**

测试中曾发现：`description` 若概括 workflow（例如只说「task 间 code review」），模型会照着简介走捷径，跳过正文里的双阶段 flowchart。**简介越像流程摘要，越容易误用。**

- 用具体问题、症状、场景词（与技术无关时避免只写 `setTimeout` 等实现细节）  
- 技术专用 skill 要在 trigger 写明技术上下文  
- **永远不要在 description 里写完整流程**

**关键词：** 报错片段、symptom 同义词、相关命令名。

**Token：** 常被加载的 getting-started / 高频 skill 要特别短（目标：单段 workflow 少于约 150 英文词；整体高频 skill 少于约 200 词——用 `wc -w` 自查）。细节移到 `--help`、独立 `.md`，或用 **REQUIRED SUB-SKILL:** 指到别的 skill。

**引用其它 skill：** 写 `superpowers:foo`，并标 **REQUIRED SUB-SKILL:** / **REQUIRED BACKGROUND:**。不要用 `@path` force-load（会烧上下文）。

## 流程图（Graphviz）

仅用于：非显然分支、易早停的循环、A vs B。参考 material 用表格；线性步骤用编号列表。样式见 `graphviz-conventions.dot`。可用 `render-graphs.js` 导出 SVG。

## 代码示例

一个**高质量**示例胜过五个平庸的多语言副本。选最贴近场景的语言；示例需可运行、说明 WHY、来自真实场景。

## 文件组织形态

- 全能放 `SKILL.md` → 单行本  
- 可复用代码 → `example.ts` 等  
- 巨型 API → `SKILL.md` + `heavy-ref.md`

## 铁律（与 TDD 相同）

```
NO SKILL WITHOUT A FAILING TEST FIRST
```

新 skill 或大改都要有 baseline 施压。**无例外：** 不写「这只是小增补」就开 merge。

详见 `superpowers:test-driven-development` 的理由；文档与代码同理。

## 按类型测试

- **纪律型**（TDD、verification-before-completion）：学术题 + pressure + 组合压力（时间、沉没成本、疲惫），成功标准：高压下仍守规则  
- **Technique**：应用题 + 变种 + 信息缺失  
- **Pattern**：识别何时适用 / 不适用  
- **Reference**：检索 + 正确应用  

跳过测试的常见借口——见英文版 rationalization 表：**全部 ⇒ 上线前必先测。** 堵 loophole：`Violating the letter... spirit`、Rationalization 表、Red Flags 列表、对每个 workaround 明示禁止——见 `persuasion-principles.md`（研究背景，可保留英文阅读）。

## RED-GREEN-REFACTOR（Skills）

1. **RED：** 无 skill 跑 pressure scenario，记录行为与 verbatim 借口  
2. **GREEN：** 写**最小** skill 针对这些犯规；再跑应遵从  
3. **REFACTOR：** 新 loophole → 显式封堵 → 再测  

完整方法论：`testing-skills-with-subagents.md`（英文原文，含压力类型与 meta-testing）。

## 反模式

叙事化的一次性会话、多语言灌水、flowchart 里塞不可复制的代码、`helper1/step3` 无语义标签...

## STOP：换下一个 Skill 之前

写完**任何** skill 都必须走完测试与 checklist；**禁止**不打测就批量堆 skills。

## 创建 Checklist（摘要）

用 TodoWrite 逐项勾选：**RED：** ≥3 组合压力 scenario、baseline  verbatim；**GREEN：** `name`/`description` 合规、正文针对 baseline、跑一次通过；**REFACTOR：** 新借口入表、red flags、`wc -w`、无叙事废话；**发布：** commit（及 fork PR 若适用）。

## 发现路径

遇到问题 → description 命中 → 扫 Overview → Quick Reference → 需要时才读长篇 example/API。

## 底线

**写 skill = 对流程文档做 TDD。** 同一铁律：先见失败测试，再写「实现」（文档）；再 refactor 堵漏。你用 TDD 写代码，就用同一纪律写 skill。
