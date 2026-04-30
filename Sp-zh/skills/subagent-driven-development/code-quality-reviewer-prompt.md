# Code Quality Reviewer Prompt 模板

派发 code quality reviewer subagent 时使用。

**Purpose：** 确认实现本身是否「建得好」（清晰、有测、好维护）

**仅在 spec compliance review 通过后再派发本 reviewer。**

```
Task tool (superpowers:code-reviewer):
  使用模板 requesting-code-review/code-reviewer.md

  WHAT_WAS_IMPLEMENTED: [implementer 报告摘要]
  PLAN_OR_REQUIREMENTS: Task N — [plan 文件路径]
  BASE_SHA: [task 开始前 commit]
  HEAD_SHA: [当前 HEAD]
  DESCRIPTION: [task 一句话摘要]
```

**除常规 code review 关注点外，还应检查：**
- 每文件是否职责单一且有清晰 interface？
- 单元拆分是否可被独立理解与测试？
- 是否遵循 plan 中的文件布局？
- 本次变更是否新增已偏大的文件，或显著撑胖既有文件？（勿拿历史体积说事——聚焦**这次改动带来的**部分。）

**Code reviewer 应返回：** Strengths、Issues（Critical / Important / Minor）、Assessment
