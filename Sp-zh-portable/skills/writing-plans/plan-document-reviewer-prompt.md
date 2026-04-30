# Plan Document Reviewer Prompt 模板

**Purpose：** 校验 plan 是否完整、是否与 spec 一致、task 拆解是否合理。

**Dispatch after：** 完整 plan 已写好。

```
Task tool (general-purpose):
  description: "Review plan document"
  prompt: |
    你是 implementation plan 的 reviewer。验证该 plan 已可交付实现。

    **待审 plan：** [PLAN_FILE_PATH]
    **对照用 spec：** [SPEC_FILE_PATH]

    ## 检查项

    | Category | What to Look For |
    |----------|------------------|
    | Completeness | TODO、占位符、半截 task、缺失步骤 |
    | Spec Alignment | 是否覆盖 spec 需求；是否明显 scope creep |
    | Task Decomposition | task 边界是否清楚；步骤是否可执行 |
    | Buildability | 工程师照做是否会卡死？ |

    ## Calibration

    **只标记会在实现阶段造成实质问题的事项。**
    implementer 建错东西或半路卡住才算 issue。
    轻微措辞、个人风格、「锦上添花」的建议不算阻塞项。

    除非存在严重缺口（spec 里的需求没在 plan 里、步骤自相矛盾、明显占位内容、模糊到无法下手），否则应 Approved。

    ## Output Format

    ## Plan Review

    **Status:** Approved | Issues Found

    **Issues (if any):**
    - [Task X, Step Y]: [具体问题] — [为何影响实现]

    **Recommendations (建议性，不得单独阻塞 Approve):**
    - [改进提议]
```

**Reviewer 回报：** Status、Issues（若有）、Recommendations
