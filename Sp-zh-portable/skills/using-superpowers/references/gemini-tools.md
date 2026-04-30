# Gemini CLI 工具映射

Skills 使用 Claude Code 的工具名。在 skill 中遇到这些名称时，请改用你平台上的等价工具：

| Skill 中的写法 | Gemini CLI 等价 |
|-----------------|----------------------|
| `Read`（读文件） | `read_file` |
| `Write`（新建文件） | `write_file` |
| `Edit`（编辑文件） | `replace` |
| `Bash`（运行命令） | `run_shell_command` |
| `Grep`（搜索文件内容） | `grep_search` |
| `Glob`（按文件名查找） | `glob` |
| `TodoWrite`（任务跟踪） | `write_todos` |
| `Skill` 工具（调用 skill） | `activate_skill` |
| `WebSearch` | `google_web_search` |
| `WebFetch` | `web_fetch` |
| `Task` 工具（派发 subagent） | 无等价——Gemini CLI 不支持 subagents |

## 无 subagent 支持

Gemini CLI 没有与 Claude Code `Task` 工具等价的机制。依赖 subagent 派发的 skills（如 `subagent-driven-development`、`dispatching-parallel-agents`）会退化为在同一会话内通过 `executing-plans` 执行。

## Gemini CLI 额外工具

下列工具在 Gemini CLI 中存在，Claude Code 无直接对应：

| 工具 | 用途 |
|------|---------|
| `list_directory` | 列出文件与子目录 |
| `save_memory` | 把事实持久化到跨会话的 GEMINI.md |
| `ask_user` | 向用户请求结构化输入 |
| `tracker_create_task` | 较丰富的任务管理（创建、更新、列表、可视化） |
| `enter_plan_mode` / `exit_plan_mode` | 在改动前切换到只读调研模式 |
