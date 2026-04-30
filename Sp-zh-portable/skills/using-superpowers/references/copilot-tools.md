# Copilot CLI 工具映射

Skills 使用 Claude Code 的工具名。在 skill 中看到下列名称时，请改用你平台上的等价工具：

| Skill 中的写法 | Copilot CLI 等价 |
|-----------------|----------------------|
| `Read`（读文件） | `view` |
| `Write`（新建文件） | `create` |
| `Edit`（编辑文件） | `edit` |
| `Bash`（执行命令） | `bash` |
| `Grep`（搜索文件内容） | `grep` |
| `Glob`（按文件名查找） | `glob` |
| `Skill` 工具（调用 skill） | `skill` |
| `WebFetch` | `web_fetch` |
| `Task` 工具（派发 subagent） | `task`（见下方 [Agent 类型](#agent-类型)） |
| 多个 `Task` 调用（并行） | 多个 `task` 调用 |
| Task 的状态/输出 | `read_agent`、`list_agents` |
| `TodoWrite`（任务跟踪） | 使用内置 `todos` 表的 `sql` |
| `WebSearch` | 无直接等价——用搜索引擎 URL 配合 `web_fetch` |
| `EnterPlanMode` / `ExitPlanMode` | 无等价——留在主会话中处理 |

## Agent 类型

Copilot CLI 的 `task` 工具接受 `agent_type` 参数：

| Claude Code agent | Copilot CLI 等价 |
|-------------------|----------------------|
| `general-purpose` | `"general-purpose"` |
| `Explore` | `"explore"` |
| 具名插件 agent（如 `superpowers:code-reviewer`） | 从已安装插件自动发现 |

## 异步 shell 会话

Copilot CLI 支持持久化异步 shell 会话，Claude Code 无直接对应：

| 工具 | 用途 |
|------|---------|
| `async: true` 的 `bash` | 在后台启动长时间运行的命令 |
| `write_bash` | 向运行中的异步会话发送输入 |
| `read_bash` | 读取异步会话的输出 |
| `stop_bash` | 终止异步会话 |
| `list_bash` | 列出所有活跃的 shell 会话 |

## Copilot CLI 额外工具

| 工具 | 用途 |
|------|---------|
| `store_memory` | 持久保存关于代码库的事实，供后续会话使用 |
| `report_intent` | 用当前意图更新 UI 状态栏 |
| `sql` | 查询会话的 SQLite 数据库（todos、元数据等） |
| `fetch_copilot_cli_documentation` | 查阅 Copilot CLI 文档 |
| GitHub MCP 工具（`github-mcp-server-*`） | 原生 GitHub API（issues、PR、代码搜索等）
