---
name: using-git-worktrees
description: 在开始需要与当前 workspace 隔离的 feature work，或在执行 implementation plans 之前使用——创建隔离的 git worktree，含目录选择与安全校验
---

# 使用 Git Worktrees

## 概述

Git worktree 在同一 repo 下创建彼此隔离的工作目录，可多分支并行开发而无需来回 checkout。

**核心原则：** 系统化选择目录 + 安全校验 = 可靠隔离。

**开始时声明：**「我正在使用 using-git-worktrees skill 来搭建隔离 workspace。」

## 目录选择流程

按下列优先级：

### 1. 检查已有目录

```bash
ls -d .worktrees 2>/dev/null     # 首选（隐藏）
ls -d worktrees 2>/dev/null       # 备选
```

**若存在：** 使用该目录。若两者都在，优先 `.worktrees`。

### 2. 查 CLAUDE.md

```bash
grep -i "worktree.*director" CLAUDE.md 2>/dev/null
```

**若写明偏好：** 直接使用，无需再问。

### 3. 询问用户

若既无目录也无 CLAUDE.md 说明：

```
未找到 worktree 目录。要在哪里创建 worktrees？

1. .worktrees/（项目本地、隐藏）
2. ~/.config/superpowers/worktrees/<project-name>/（全局路径）

倾向哪一种？
```

## 安全校验

### 项目本地目录（.worktrees 或 worktrees）

**创建 worktree 前必须确认目录已被 ignore：**

```bash
git check-ignore -q .worktrees 2>/dev/null || git check-ignore -q worktrees 2>/dev/null
```

**若未被 ignore：**

按 Jesse 的规矩「坏了马上修」：
1. 在 .gitignore 中加入合适规则
2. Commit 该变更
3. 再继续创建 worktree

**为何重要：** 避免误把 worktree 内容提交进仓库。

### 全局目录（~/.config/superpowers/worktrees）

完全在项目外，无需 .gitignore 校验。

## 创建步骤

### 0. 检测是否已在 worktree（可选）

只读 git：若已在 linked worktree，勿重复创建——见原版 `Step 0` 与 Codex `Environment Detection`。

### 1. 解析项目名

```bash
project=$(basename "$(git rev-parse --show-toplevel)")
```

### 2. 创建 Worktree

```bash
case $LOCATION in
  .worktrees|worktrees)
    path="$LOCATION/$BRANCH_NAME"
    ;;
  ~/.config/superpowers/worktrees/*)
    path="~/.config/superpowers/worktrees/$project/$BRANCH_NAME"
    ;;
esac

git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"
```

### 3. 项目初始化

按需自动探测并安装依赖：

```bash
if [ -f package.json ]; then npm install; fi
if [ -f Cargo.toml ]; then cargo build; fi
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f pyproject.toml ]; then poetry install; fi
if [ -f go.mod ]; then go mod download; fi
```

### 4. 验证干净基线

跑测试确认 worktree 起点健康：

```bash
npm test
cargo test
pytest
go test ./...
```

**若失败：** 报告失败，询问是否仍要继续或先调查。

**若通过：** 报告就绪。

### 5. 汇报位置

```
Worktree 已就绪：<full-path>
测试通过（<N> tests, 0 failures）
可以开始实现 <feature-name>
```

## 速查

| 情况 | 动作 |
|-----------|--------|
| 存在 `.worktrees/` | 使用（并校验已 ignore） |
| 存在 `worktrees/` | 使用（并校验已 ignore） |
| 两者都存在 | 用 `.worktrees/` |
| 都不存在 | 查 CLAUDE.md → 问用户 |
| 目录未 ignore | 加 .gitignore 并 commit |
| 基线测试失败 | 报告 + 询问 |
| 无 package.json/Cargo.toml 等 | 跳过对应安装 |

## 常见错误

### 跳过 ignore 校验
- **问题：** worktree 被跟踪，`git status` 污染  
- **修复：** 项目本地路径创建前务必 `git check-ignore`

### 假定目录位置
- **问题：** 与仓库约定不一致  
- **修复：** 遵循 已有目录 > CLAUDE.md > 询问

### 基线测试失败仍继续
- **问题：** 无法区分新 bug 与原有问题  
- **修复：** 报告失败，征得明确许可再继续

### 写死 setup 命令
- **问题：** 换栈就坏  
- **修复：** 根据 package.json、Cargo.toml 等自动探测

## 示例

```
你：我正在使用 using-git-worktrees skill 搭建隔离 workspace。

[检查 .worktrees/ — 存在]
[校验 ignore — git check-ignore 确认 .worktrees/ 已忽略]
[git worktree add .worktrees/auth -b feature/auth]
[npm install]
[npm test — 47 通过]

Worktree：/Users/jesse/myproject/.worktrees/auth
测试：47 tests, 0 failures
可以开始 auth feature
```

## 危险信号

**绝不：**
- 项目本地 worktree 未校验 ignore 就创建
- 跳过基线测试
- 测试失败不经询问就推进
- 位置模糊时自以为是
- 跳过 CLAUDE.md

**务必：**
- 目录优先级：已有 > CLAUDE.md > 问用户
- 项目本地必须确认已 ignore
- 自动探测并运行项目 setup
- 验证测试基线干净

## 集成

**会调用本 skill：**
- **brainstorming**（设计批准后的实现阶段）
- **subagent-driven-development** —— 执行任务前必需
- **executing-plans** —— 执行任务前必需
- 任意需要隔离 workspace 的 skill

**常配对：**
- **finishing-a-development-branch** —— 工作结束后清理
