# Sp-zh（便携式本地插件）

面向 **仅在本地使用** 的最小拷贝：简体中文 **skills**、**hooks**、**agents/**、**commands/**，以及 **Cursor / Codex / Claude Code** 三端的 `plugin.json`。**不包含** OpenCode、`GEMINI.md`、Gemini 扩展、`package.json`。

将整个 **`Sp-zh-portable`** 目录复制到你希望长期存放的位置（路径尽量短、少用空格），再在对应工具里把 **该文件夹根目录** 作为插件装入。

---

## Cursor

在 Cursor 的插件/marketplace 设置中，选择从 **本地文件夹** 加载开发插件。

- **插件根目录**：`Sp-zh-portable/`（内含 `.cursor-plugin/plugin.json`）
- 元数据中会引用：`./skills/`、`./hooks/hooks-cursor.json`、`./agents/`、`./commands/`

---

## Claude Code（`.claude-plugin`）

将整个 `Sp-zh-portable` 放在任意路径，按 Claude Code 官方方式 **从本地路径安装插件**（指向包含 `.claude-plugin/plugin.json` 的目录）。

- 会话开始后由 `hooks/session-start` 注入 `skills/using-superpowers/SKILL.md`
- 使用 `CLAUDE_PLUGIN_ROOT` 的环境见 `hooks/hooks.json`

---

## Codex（App / CLI）

在 Codex 插件设置中添加 **指向 `Sp-zh-portable/` 根目录** 的本地插件。

- 清单：`.codex-plugin/plugin.json`（含 `./skills/`、`./assets/` 等）
- 多 agent、`spawn_agent` 等仍以 Codex 自身配置为准

---

## 目录结构自检

在 `Sp-zh-portable/` 下应具备：

```
.claude-plugin/plugin.json
.cursor-plugin/plugin.json
.codex-plugin/plugin.json
skills/
hooks/
agents/
commands/
assets/
```

---

## 与完整 `Sp-zh/` 的区别

| 条目 | Sp-zh-portable | 完整 Sp-zh/ |
|------|----------------|-------------|
| skills / hooks / agents / commands / assets | ✓ | ✓ |
| Cursor / Claude / Codex plugin.json | ✓ | ✓ |
| OpenCode、`package.json`、`sp-zh.js` | ✗ | ✓ |
| `GEMINI.md`、`gemini-extension.json` | ✗ | ✓ |
| `.claude-plugin/marketplace.json` | ✗（本地单包不需要） | ✓（可选） |

升级时：**替换 `skills/`、`hooks/`** 等业务目录即可；不要与官方英文 `superpowers` 插件同时启用两套，以免重复注入。

---

## License

内容与 Superpowers 上游一致，遵循 MIT — 见本文件夹内的 [`LICENSE`](LICENSE)。
