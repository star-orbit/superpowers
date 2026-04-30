---
name: finishing-a-development-branch
description: 实现完成、测试已通过，需要决定如何合入时使用——通过结构化选项引导 merge、PR 或清理
---

# 收尾 Development Branch

## 概述

用清晰选项引导开发收尾，并按用户选择执行对应 workflow。

**核心原则：** 验证测试 → 呈现选项 → 执行选择 → 清理。

**开始时声明：**「我正在使用 finishing-a-development-branch skill 来完成本次工作。」

## 流程

### Step 1：验证测试

**展示选项前先确认测试通过：**

```bash
npm test / cargo test / pytest / go test ./...
```

**若失败：**
```
测试未通过（<N> failures）。必须先修复再继续：

[展示失败摘要]

测试未绿前无法进行 merge/PR。
```

停下，不要进入 Step 2。

**若通过：** 进入 Step 2。

### Step 2：确定 base branch

```bash
git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null
```

或询问：「当前分支是从 main 分出来的吗？」

### Step 3：呈现选项

只呈现这 **4** 项：

```
实现已完成。接下来希望怎么做？

1. 本地 merge 回 <base-branch>
2. Push 并创建 Pull Request
3. 保留分支（稍后我自己处理）
4. 丢弃本次工作

请选择编号。
```

不要额外长篇解释——保持选项简短。

### Step 4：执行选择

#### 选项 1：本地 Merge

```bash
git checkout <base-branch>
git pull
git merge <feature-branch>
<test command>
git branch -d <feature-branch>   # 若测试仍通过
```

然后：清理 worktree（Step 5）

#### 选项 2：Push 并创建 PR

```bash
git push -u origin <feature-branch>
gh pr create --title "<title>" --body "$(cat <<'EOF'
## Summary
<2-3 bullets>

## Test Plan
- [ ] <verification steps>
EOF
)"
```

然后：清理 worktree（Step 5）

#### 选项 3：保持现状

汇报：「保留分支 <name>。Worktree 仍在 <path>。」

**不要**清理 worktree。

#### 选项 4：丢弃

**先确认：**
```
将永久删除：
- 分支 <name>
- 提交：<commit-list 摘要>
- Worktree：<path>

输入 discard 确认。
```

等到用户**一字不差**输入 `discard`。

确认后：
```bash
git checkout <base-branch>
git branch -D <feature-branch>
```

然后：清理 worktree（Step 5）

### Step 5：清理 Worktree

**对选项 1、2、4：**

```bash
git worktree list | grep $(git branch --show-current)
```

若在 worktree 中：
```bash
git worktree remove <worktree-path>
```

**选项 3：** 保留 worktree。

## 速查

| 选项 | Merge | Push | 保留 Worktree | 清理分支 |
|--------|-------|------|---------------|----------------|
| 1. 本地 merge | ✓ | - | - | ✓ |
| 2. 创建 PR | - | ✓ | ✓ | - |
| 3. 保持 | - | - | ✓ | - |
| 4. 丢弃 | - | - | - | ✓（强删） |

## 常见错误

**跳过测试验证**
- **问题：** merge 烂代码、开失败 PR  
- **修复：** 提供选项前必须验证

**开放式提问**
- **问题：**「接下来干啥？」含糊  
- **修复：** 只给上述 4 项

**错误的 worktree 清理时机**
- **问题：** 在选项 2、3 仍需要目录时就删掉 worktree  
- **修复：** 仅对选项 1、4 以及原版流程中选项 2 在完成 push/PR 后按 Step 5 清理；选项 3 不清理（与原版一致时请严格按原版 Step 5 说明）

**丢弃无二次确认**
- **问题：** 误删工作  
- **修复：** 选项 4 必须键入 `discard`

## 危险信号

**绝不：**
- 测试失败仍推进收尾
- merge 后不跑测试验证
- 无确认即删除工作
- 未经明确要求 force-push

**务必：**
- 提供选项前测试通过
- 恰好 4 个选项
- 选项 4 要打字确认
- worktree：按 Step 5，对选项 1、2、4 在完成后清理；选项 3 保留

## 集成

**会调用：**
- **subagent-driven-development**（全部 task 完成后）
- **executing-plans**（全部 batch 完成后）

**常配对：**
- **using-git-worktrees** —— 清理由其创建的 worktree
