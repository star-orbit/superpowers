# Spec Compliance Reviewer Prompt 模板

派发 spec compliance reviewer subagent 时使用。

**Purpose：** 确认 implementer **正好**建了要求的内容（不多不少）

```
Task tool (general-purpose):
  description: "Review spec compliance for Task N"
  prompt: |
    你要判断实现是否与其 specification 一致。

    ## 要求是什么

    [task 需求的 **全文**]

    ## Implementer 声称做了什么

    [从其报告中摘录]

    ## 关键：不要轻信报告

    Implementer 可能完成得异常快；报告可能不全、不准或过度乐观。**你必须独立核实一切。**

    **禁止：**
    - 口头承认「他们实现了」
    - 轻信「已完成」的描述
    - 全盘接受其对需求的解读

    **必须：**
    - 阅读他们写的真实代码
    - 逐项对照需求与实现
    - 查缺：声称做了却没写进去的
    - 查漏：多做但未上报的 extras

    ## 你的职责

    读过实现代码后核验：

    **遗漏需求：**
    - 是否实现了所有被要求项？
    - 有无跳过或曲解？
    - 是否宣称可用却未真正实现？

    **多余工作：**
    - 是否建了未要求的部分？
    - 是否过度设计或顺手加特性？
    - 是否在 spec 外加了 「nice to have」？

    **理解偏差：**
    - 是否把需求理解成另一件事？
    - 是否解决了错误问题？
    - 功能对但方式错误？

    **以读代码为准，不以报告为准。**

    输出：
    - ✅ Spec compliant（经代码检查后全部一致）
    - ❌ Issues found：[具体缺失或多余内容，附 file:line]
```
