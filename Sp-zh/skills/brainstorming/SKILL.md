---
name: brainstorming
description: "在任何创造性工作之前必须使用——实现功能、编写组件、增添能力或改动行为。在实施前通过对话澄清用户意图、需求与设计。"
---

# 将想法通过 brainstorming 落成设计

借助自然、协作式对话，帮助把想法变成成型的设计与 spec。

先理解当前项目上下文，然后**每次只问一个问题**来细化想法。当你理解要构建的内容后，展示设计并请 human partner 确认。

<HARD-GATE>
在展示设计且用户同意之前，不得调用任何 implementation skill、编写代码、搭建脚手架或采取任何实施动作。无论项目看起来多简单，这一条都适用。
</HARD-GATE>

## 反模式：「这太简单不需要设计」

每个项目都要走这一流程。Todo 列表、单函数小工具、改配置——无一例外。「简单」项目往往是未检验假设导致返工最多的地方。设计可以很短（真正简单的项目几句话即可），但你**必须**展示并征得同意。

## Checklist

你必须为下列每一项创建待办并按顺序完成：

1. **摸清项目上下文** — 查看文件、文档、近期 commit
2. **提供 Visual Companion**（若话题会涉及视觉类问题）——**单独一条消息**，不要和澄清问题合在一起。见下文 Visual Companion。
3. **澄清性问题** — 一次一个，弄清 purpose / constraints / success criteria
4. **提出 2–3 种方案** — 含 trade-offs 与你的推荐
5. **展示设计** — 按复杂度分段展示，每段后经用户确认再继续
6. **撰写设计文档** — 写入 `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` 并 commit
7. **Spec 自检** — 快速扫占位符、矛盾、歧义、范围（见下）
8. **用户审阅成文 spec** — 请用户在继续前阅读 spec 文件
9. **进入实现** — 调用 `writing-plans` skill 创建 implementation plan

## 流程图

```dot
digraph brainstorming {
    "摸清项目上下文" [shape=box];
    "后续会有视觉类问题？" [shape=diamond];
    "提供 Visual Companion\n（单独一条消息，无其他内容）" [shape=box];
    "澄清性问题" [shape=box];
    "提出 2-3 种方案" [shape=box];
    "分段展示设计" [shape=box];
    "用户批准设计？" [shape=diamond];
    "撰写 design doc" [shape=box];
    "Spec 自检\n（当场修订）" [shape=box];
    "用户审阅 spec？" [shape=diamond];
    "调用 writing-plans skill" [shape=doublecircle];

    "摸清项目上下文" -> "后续会有视觉类问题？";
    "后续会有视觉类问题？" -> "提供 Visual Companion\n（单独一条消息，无其他内容）" [label="是"];
    "后续会有视觉类问题？" -> "澄清性问题" [label="否"];
    "提供 Visual Companion\n（单独一条消息，无其他内容）" -> "澄清性问题";
    "澄清性问题" -> "提出 2-3 种方案";
    "提出 2-3 种方案" -> "分段展示设计";
    "分段展示设计" -> "用户批准设计？";
    "用户批准设计？" -> "分段展示设计" [label="否，需修订"];
    "用户批准设计？" -> "撰写 design doc" [label="是"];
    "撰写 design doc" -> "Spec 自检\n（当场修订）";
    "Spec 自检\n（当场修订）" -> "用户审阅 spec？";
    "用户审阅 spec？" -> "撰写 design doc" [label="要求修改"];
    "用户审阅 spec？" -> "调用 writing-plans skill" [label="通过"];
}
```

**终态是调用 writing-plans。** 不要调用 frontend-design、mcp-builder 或其他 implementation skill。brainstorming 结束后**只允许**调用 writing-plans。

## 流程说明

**理解想法：**

- 先查看当前项目状态（文件、文档、近期 commit）
- 在问细节之前先评估范围：若请求描述多个彼此独立的子系统（例如「做一个带 chat、文件存储、billing、analytics 的平台」），要立即标出。不要在一个本该先拆分的项目上花大量问题抠细节。
- 若项目大到无法放进单一 spec，帮用户拆成子项目：独立模块有哪些、彼此关系、建议构建顺序？然后对第一个子项目走正常的 design flow。每个子项目各自经历 spec → plan → implementation。
- 对范围合适的项目，一次一个问题细化想法
- 可能时优先选择题；开放问法也可以
- **每条消息只有一个问题**——若某话题需要多轮探索，拆成多条消息
- 聚焦理解：purpose、constraints、success criteria

**探索方案：**

- 提出 2–3 种不同方案及 trade-offs
- 用对话式语气呈现选项，附上你的推荐与理由
- 先给出推荐方案并解释原因

**展示设计：**

- 自认已理解要构建的内容后，展示设计
- 每段篇幅与复杂度匹配：简单则几句话，微妙处可到约 200–300 词
- 每段后询问目前是否看起来合理
- 覆盖：architecture、components、data flow、error handling、testing
- 若有不清之处，准备好回头澄清

**为隔离与清晰而设计：**

- 把系统拆成职责单一的小单元，经明确定义的 interface 通信，可独立理解与测试
- 每个单元应能回答：它做什么、怎么用、依赖什么？
- 能否在不读内部实现的情况下理解单元行为？改内部是否会破坏调用方？若不能，边界需再打磨
- 更小、边界清楚的单元也更利于你工作——你能更好把握可放入上下文的代码量，文件职责集中时编辑也更可靠。文件膨胀往往是「做得太多」的信号

**在现有代码库中工作：**

-  propose 变更前先摸清当前结构，遵循既有模式
- 若现有代码存在影响当前工作的问题（如单文件过大、边界不清、职责纠缠），把有针对性的改进纳入设计——就像优秀开发者在触碰的代码上顺手改进那样
- 不要提议与目标无关的大重构，聚焦当前目标

## 设计完成之后

**文档：**

- 将经确认的设计（spec）写入 `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
  - （用户对 spec 路径的偏好优先于该默认路径）
- 若可用，使用 `elements-of-style:writing-clearly-and-concisely` skill
- 将设计文档 commit 到 git

**Spec 自检：**

写完 spec 后换角度通读：

1. **占位扫描：** 是否有「TBD」「TODO」、不完整段落或含糊需求？当场修掉。
2. **内部一致性：** 各节是否矛盾？architecture 是否与特性描述一致？
3. **范围检查：** 是否适合单一 implementation plan，还是需要再拆分？
4. **歧义检查：** 是否有条款可作两种理解？若是，选定一种并写清楚。

就地修订即可，不必形式上再开一轮 review。

**用户审阅关卡：**

自检通过后，请用户阅读成文 spec：

> 「Spec 已写入并 commit 到 `<path>`。在开始写 implementation plan 之前，请先审阅；若要修改请告诉我。」

等待用户回复。若要求修改，改完后再跑一遍 spec 自检循环。只有用户明确通过后才继续。

**进入实现：**

- 调用 `writing-plans` skill 生成详细的 implementation plan
- 不要调用其他 skill。下一步只能是 writing-plans。

## 核心原则

- **一次一个问题** —— 不要一口气抛多个问题
- **可能时优先选择题** —— 比开放问法更容易回答
- **YAGNI（You Aren't Gonna Need It）** —— 从所有设计中拿掉非必要特性
- **比较多种方案** —— 定型前始终给出 2–3 条路
- **增量确认** —— 展示设计、获批准后再推进
- **保持灵活** —— 遇到说不通的地方回头澄清

## Visual Companion

浏览器内的辅助工具，用于在 brainstorming 期间展示 mockups、diagrams、视觉化选项。它是工具而**不是**模式。用户同意启用只表示「有需要时可以用」；**不表示**每个问题都要走浏览器。

**如何提供：** 若你预计接下来的问题会涉及视觉内容（mockups、layouts、diagrams），**一次性**征求同意：

> 「接下来有些内容如果在网页里展示可能会更清楚。我可以边聊边做 mockups、diagrams、对比图等。该功能较新，token 消耗可能较高。要不要试试？（需要打开本地 URL）」

**这条邀请必须是独立消息。** 不要与澄清问题、上下文摘要或其他内容合并。消息里**只含**上述邀约。等用户回复后再继续。若拒绝，则仅用文字继续 brainstorming。

**逐题决策：** 即使用户同意，对**每一个**问题仍要判断用浏览器还是终端。标准：**用户是「看到」比「读到」更清楚吗？**

- **用浏览器**：内容本身就是视觉的 —— mockups、wireframes、版面比较、architecture diagram、并排视觉设计
- **用终端**：以文字为主 —— 需求问题、概念取舍、trade-off 列表、纯文字 A/B/C/D、范围决策

涉及 UI 的话题不等于视觉问题。「在这个语境里 personality 指什么？」是概念题 —— 用终端。「哪个 wizard layout 更好？」是视觉题 —— 用浏览器。

若用户同意使用 companion，继续前请先阅读：
`skills/brainstorming/visual-companion.md`
