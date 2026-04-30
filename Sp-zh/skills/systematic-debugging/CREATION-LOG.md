# 创作记录：Systematic Debugging Skill

一份「如何从材料抽取、结构化并 bulletproof 关键 skill」的参考示例。

## 来源

从 `CLAUDE.md` 中抽取的 debugging 框架要点：
- 四阶段流程（Investigation → Pattern Analysis → Hypothesis → Implementation）
- 核心律令：始终找 root cause，禁止只治 symptom
- 针对 time pressure 与自我合理化的措辞

## 取舍

**纳入：**
- 完整四阶段与规则
- 反捷径（「勿只修 symptom」「停并再分析」）
- 抗压措辞（「即便更快」「即便看似赶时间」）
- 每阶段可执行步骤

**排除：**
- 项目专属上下文
- 同义反复
- 叙事性解释（压成原则句）

## 结构（对齐 skill 创作规范）

1. **丰富的 when-to-use** —— 含症状与反模式  
2. **类型：technique** —— 有步骤的手法  
3. **关键词** —— root cause、symptom、workaround、debugging、investigation  
4. **流程图** —— 「修复失败」→ 再分析 vs 乱加修复  
5. **分阶段 checklist**  
6. **Anti-patterns** —— 对本 skill 尤为关键  

## Bulletproof 手段

### 用语
- 「ALWAYS」/「NEVER」而非「应该」「尽量」
- 「即便更快」「即便我很赶」
- 「STOP and re-analyze」
- 「勿略过」——对准真实毛病行为

### 结构
- **Phase 1 必填** —— 不可直接 implementation  
- **单一 hypothesis** —— 防 shotgun fix  
- **显式失败路径** —— 首修失败必须如何  
- **Anti-patterns** —— 列出「当下觉得合理」的捷径长什么样  

### 冗余
- Root cause 律令在 overview、when_to_use、Phase 1、implementation 多处呼应  
- 「NEVER fix symptom」在不同语境重复  
- 每阶段都有「勿跳过」提示  

## 测试方法

按 `writing-skills/testing-skills-with-subagents` 思路设计验证：

- **Test 1：** 学术情境（无压）→ 高遵从  
- **Test 2：** Time pressure + 显眼 quick fix → 抵抗捷径、走满流程  
- **Test 3：** 复杂系统 + 不确定 → 分层取证、追到源头  
- **Test 4：** 首假设失败 → 停、再分析、换新假设（无 shotgun）  

（历史记录称全部通过；本文件为 meta 说明，非运行时提示。）

## 迭代摘要

- 初版：四阶段 + anti-patterns + 失败决策图  
- 增强：链到 `test-driven-development`，区分「最简实现」与「root cause」  

## 关键结论

**最有效的 bulletproof：** 把「我就再 quick fix 一下」这类念头逐条写进 anti-patterns——与当下冲动逐条对撞，产生认知摩擦。

## 使用示例

遇 bug 时：加载 `skills/systematic-debugging/SKILL.md` → 扫 Overview → Phase 1 checklist → 想跳步时看 anti-pattern → 跑完阶段找到 root cause。

---

*Created: 2025-10-03*  
*Purpose: skill 抽取与加固流程的参考示例*
