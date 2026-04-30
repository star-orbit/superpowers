---
name: writing-plans
description: 当你已有 spec 或多步骤需求、且尚未改动代码时使用
---

# 编写 Plans（Writing Plans）

## 概述

写一份完备的 implementation plan，假定执行者对代码库**零上下文**且品味可疑。他们需要知道的一切都要写清楚：每个 task 该动哪些文件、代码、测试、可能要看的文档、如何验证。把整个计划拆成一口大小的 task。遵循 DRY、YAGNI、TDD，并频繁 commit。

假定对方是称职开发，但对你们的工具栈与问题域几乎不了解，且不太懂如何做好测试设计。

**开始时声明：**「我正在使用 writing-plans skill 来编写 implementation plan。」

**上下文：** 应在独立 worktree 中执行（由 brainstorming skill 创建）。

**保存路径：** `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`
- （用户对 plan 路径的偏好覆盖此默认）

## 范围检查

若 spec 覆盖多个彼此独立的子系统，应在 brainstorming 阶段已拆成子项目 spec。若尚未拆分，建议拆成多份 plan——每个子系统一份。每份 plan 应能单独产出可运行、可测试的软件。

## 文件结构

在定义 task 之前，先列出将创建或修改哪些文件、各自职责。分解决策在这里定型。

- 设计边界清晰、interface 明确的单元。每个文件职责单一。
- 你能更好把握「一次能放进上下文的代码量」，文件职责集中时编辑更可靠。优先小而聚焦的文件，避免大而全。
- 经常一起变的文件应放在一起。按职责拆分，不要按技术层次硬分。
- 在现有代码库中遵循既有模式。若仓库习惯大文件，不要单方面大重构——但若你正在改的文件已经难以维护，在 plan 里包含拆分是合理的。

该结构指导 task 分解。每个 task 应产生相对自包含、单独看也说得通的变更。

## Task 粒度（一口大小）

**每一步是一个动作（约 2–5 分钟）：**
- 「写失败测试」——一步
- 「运行确认失败」——一步
- 「写最少实现让测试通过」——一步
- 「再跑测试确认全绿」——一步
- 「Commit」——一步

## Plan 文档页眉

**每份 plan 必须以该页眉开头：**

```markdown
# [Feature Name] Implementation Plan

> **对 agentic worker：** 必需子 skill：使用 superpowers:subagent-driven-development（推荐）或 superpowers:executing-plans，按 task 逐步实现本 plan。步骤使用 checkbox（`- [ ]`）语法跟踪。

**Goal：** [一句话说明在构建什么]

**Architecture：** [2–3 句说明思路]

**Tech Stack：** [关键技术/库]

---
```

## Task 结构

````markdown
### Task N: [组件名]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

- [ ] **Step 1: 写失败测试**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

- [ ] **Step 2: 运行测试确认失败**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: 写最小实现**

```python
def function(input):
    return expected
```

- [ ] **Step 4: 运行测试确认通过**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## 禁止占位

每一步都要包含工程师真正需要的内容。下列是 **plan 失败** —— 永远不要写：
- 「TBD」「TODO」「稍后实现」「补细节」
- 「加适当 error handling」/「加 validation」/「处理 edge cases」而无数值或接口
- 「为上面写测试」（却没有具体测试代码）
- 「与 Task N 类似」（请重复代码——读者可能乱序阅读）
- 只描述要做什么却不展示怎么做（涉及代码的步骤必须有 code block）
- 引用未在任何 task 中定义的类型、函数或方法

## 记住
- 始终给出精确文件路径
- 凡改代码的步骤都要有完整代码
- 命令与期望输出写清楚
- DRY、YAGNI、TDD、频繁 commit

## 自检

写完整个 plan 后，换角度对照 spec 检查。这是你自己跑的 checklist——不要派 subagent。

**1. Spec 覆盖：** 扫 spec 每一节/需求。能否指出实现它的 task？列出缺口。

**2. 占位扫描：** 在 plan 中搜索上一节「禁止占位」中的模式。修掉。

**3. 类型一致：** 后面 task 里的类型、方法签名、属性名是否与前面 task 定义一致？Task 3 叫 `clearLayers()`、Task 7 却叫 `clearFullLayers()` 就是 bug。

发现问题就地修。发现 spec 需求无 task 就补上。

## 交给执行

保存 plan 后，提供执行方式选择：

**「Plan 已完成并保存到 `docs/superpowers/plans/<filename>.md`。两种执行方式：**

**1. Subagent-Driven（推荐）** —— 每个 task 派新 subagent，task 之间 review，迭代快  

**2. Inline Execution** —— 本会话用 executing-plans 执行，分批 + checkpoint  

**选哪种？」**

**若选 Subagent-Driven：**
- **必需子 skill：** superpowers:subagent-driven-development
- 每 task 新 subagent + 两阶段 review

**若选 Inline Execution：**
- **必需子 skill：** superpowers:executing-plans
- 分批执行并设 review checkpoint
