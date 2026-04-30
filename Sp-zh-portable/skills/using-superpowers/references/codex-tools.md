# Codex 工具映射

Skills 使用 Claude Code 的工具名。在 skill 中遇到这些名称时，请改用你平台上的等价工具：

| Skill 中的写法 | Codex 等价 |
|-----------------|------------------|
| `Task` 工具（派发 subagent） | `spawn_agent`（见 [具名 agent 派发](#具名-agent-派发)） |
| 多个 `Task` 调用（并行） | 多个 `spawn_agent` 调用 |
| Task 返回结果 | `wait` |
| Task 自动完成 | `close_agent` 释放槽位 |
| `TodoWrite`（任务跟踪） | `update_plan` |
| `Skill` 工具（调用 skill） | Skills 原生加载——直接按说明执行 |
| `Read`、`Write`、`Edit`（文件） | 使用你环境中的原生文件工具 |
| `Bash`（运行命令） | 使用你环境中的原生 shell 工具 |

## Subagent 派发需要 multi-agent 支持

在 Codex 配置（`~/.codex/config.toml`）中加入：

```toml
[features]
multi_agent = true
```

这样会启用 `spawn_agent`、`wait`、`close_agent`，供 `dispatching-parallel-agents`、`subagent-driven-development` 等 skills 使用。

## 具名 agent 派发

Claude Code 的 skills 会引用具名 agent 类型，例如 `superpowers:code-reviewer`。
Codex 没有具名 agent 注册表——`spawn_agent` 用内置角色（`default`、`explorer`、`worker`）创建通用 agent。

当 skill 要求派发具名 agent 类型时：

1. 找到该 agent 的 prompt 文件（例如 `agents/code-reviewer.md`，或 skill 自带的 `code-quality-reviewer-prompt.md`）
2. 读取 prompt 内容
3. 填写模板占位符（`{BASE_SHA}`、`{WHAT_WAS_IMPLEMENTED}` 等）
4. 用填好的内容作为 `message`，`spawn_agent(agent_type="worker", ...)`

| Skill 中的说法 | Codex 等价 |
|-------------------|------------------|
| `Task tool (superpowers:code-reviewer)` | `spawn_agent(agent_type="worker", message=...)`，message 为 `code-reviewer.md` 内容 |
| `Task tool (general-purpose)` 且内联 prompt | `spawn_agent(message=...)`，message 与 prompt 相同 |

### Message 结构

`message` 参数是用户层输入，不是 system prompt。为尽量让模型遵守指令，建议这样组织：

```
Your task is to perform the following. Follow the instructions below exactly.

<agent-instructions>
[来自 agent 的 .md 文件的已填写 prompt]
</agent-instructions>

Execute this now. Output ONLY the structured response following the format
specified in the instructions above.
```

- 用任务委派式 framing（"Your task is..."），而不是人设式（"You are..."）
- 用 XML 标签包裹指令——模型通常把带标签块视为权威
- 结尾给出明确执行指令，避免模型只复述说明而不干活

### 何时可以不再需要此变通

该方法是因为 Codex 插件系统尚未在 `plugin.json` 中支持 `agents` 字段。当 `RawPluginManifest` 增加 `agents` 字段后，插件可 symlink 到 `agents/`（类似现有 `skills/` symlink），skills 便可直接派发具名 agent 类型。

## 环境检测

会创建 worktree 或结束分支的 skills，在继续之前应用只读 git 命令检测环境：

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

- `GIT_DIR != GIT_COMMON` → 已在链接的 worktree 中（跳过创建）
- `BRANCH` 为空 → detached HEAD（无法在 sandbox 中 branch/push/PR）

详见 `using-git-worktrees` 的步骤 0 与 `finishing-a-development-branch` 的步骤 1。

## Codex App 收尾

当 sandbox 阻止 branch/push（在外部管理的 worktree 中处于 detached HEAD）时，agent 应提交全部工作，并告知用户使用 App 原生操作：

- **"Create branch"** — 命名分支，再通过 App UI 完成 commit/push/PR
- **"Hand off to local"** — 将工作交回用户本地 checkout

Agent 仍可运行测试、暂存文件，并输出建议的分支名、commit message、PR 描述供用户复制。
