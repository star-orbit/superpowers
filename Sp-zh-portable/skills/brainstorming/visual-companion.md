# Visual Companion 使用说明

基于浏览器的 visual brainstorming 辅助工具，用于展示 mockups、diagrams 与选项。

## 何时使用

**按问题决策，不是按会话。** 标准：**用户是「看见」比「读到」更清楚吗？**

**用浏览器**当内容本身是视觉的：

- **UI mockups** —— wireframes、layout、导航结构、组件设计  
- **Architecture diagrams** —— 系统组件、data flow、关系图  
- **并排视觉对比** —— 两套 layout、配色、设计方向  
- **视觉打磨** —— 观感、间距、visual hierarchy  
- **空间关系** —— 以图呈现的 state machine、flowchart、实体关系  

**用终端**当内容以文字或表格为主：

- **需求与范围** —— 「X 指什么？」「哪些在 scope 内？」  
- **概念性 A/B/C** —— 用文字描述的方案取舍  
- **Tradeoff 列表** —— pros/cons、对比表  
- **技术取舍** —— API design、data modeling、架构选型  
- **澄清问题** —— 答案是文字而非视觉偏好  

关于 UI 的话题**不等于**视觉问题。「想要哪种 wizard？」是概念题——用终端。「这几个 wizard layout 哪个顺手？」——用浏览器。

## 工作原理

Server 监听目录中的 HTML 文件，并在浏览器提供**最新修改**的那份。你把 HTML 写到 `screen_dir`，用户在浏览器查看并可点击选项。选择记入 `state_dir/events`（JSON lines），下一轮你在 agent 侧读取。

**片段 vs 整页：** 若 HTML 以 `<!DOCTYPE` 或 `<html` 开头，server 几乎原样提供（会注入 helper script）。否则自动包进 frame 模板（header、主题 CSS、选中指示等）。**默认写内容片段即可。** 只有需要完全控制整页时才写 full document。

## 启动会话

```bash
scripts/start-server.sh --project-dir /path/to/project
```

保存返回 JSON 里的 `screen_dir`、`state_dir`，让用户打开 URL。

**找连接信息：** 启动 JSON 写在 `$STATE_DIR/server-info`。若 server 在后台跑且没落 stdout，下轮读该文件取 URL/port。使用 `--project-dir` 时在 `<project>/.superpowers/brainstorm/` 找 session 目录。

**注意：** 传项目根作为 `--project-dir`，mockups 才会落在 `.superpowers/brainstorm/` 并在重启后保留；否则走 `/tmp` 易被清理。提醒用户把 `.superpowers/` 加进 `.gitignore`（若尚未）。

### 按平台启动

**Claude Code（macOS / Linux）：**
```bash
scripts/start-server.sh --project-dir /path/to/project
```

**Claude Code（Windows）：** 脚本可能 foreground 阻塞——Bash 工具调用设 `run_in_background: true`，下轮读 `$STATE_DIR/server-info`。

**Codex：** 背景进程会被回收；脚本会检测 `CODEX_CI` 等并切 foreground，一般直接运行即可。

**Gemini CLI：** `--foreground` + shell 工具 `is_background: true`，保证跨 turn 存活。

**其它环境：** 须能跨对话轮次保持 server；若 detached 进程被回收，用 `--foreground` 配合各平台的后台执行机制。

远程/容器里浏览器访问不到 `localhost` 时：

```bash
scripts/start-server.sh \
  --project-dir /path/to/project \
  --host 0.0.0.0 \
  --url-host localhost
```

`--url-host` 控制返回 JSON 里打印的 hostname。

## 循环

1. **确认 server 存活**，向 `screen_dir` **新文件**写 HTML：  
   - 每次写前确认 `$STATE_DIR/server-info` 存在；若不存在或有 `server-stopped`，先 `start-server.sh` 重启。无操作约 30 分钟 server 会退出。  
   - 语义化文件名：`platform.html`、`layout.html` 等  
   - **禁止复用文件名** —— 每屏新文件  
   - 用 Write 工具 —— **勿用 cat/heredoc**（污染终端）  
   - Server 按**修改时间**提供最新文件  

2. **告诉用户要看什么，并结束本轮：**  
   - 每步提醒 URL（不只第一步）  
   - 简短文字概括屏幕内容  
   - 请用户在**终端**回复：「请看一下，有想法在终端说；需要可点击选项。」  

3. **下一轮：** 读 `$STATE_DIR/events`（若存在）合并用户终端文字；终端为主，`events` 为结构化点击记录。  

4. **迭代或推进：** 反馈要求改当前屏则写新文件（如 `layout-v2.html`）。当前步骤未确认前不要跳到下一话题。  

5. **回到纯终端时卸掉旧画面：** 下一步不需要浏览器时，推 `waiting.html` 之类占位，避免用户盯着已过时选择：  

   ```html
   <div style="display:flex;align-items:center;justify-content:center;min-height:60vh">
     <p class="subtitle">Continuing in terminal...</p>
   </div>
   ```  

6. 重复直至结束。

## 写内容片段

只写放进页面的主体；frame 由 server 自动包。

**最小示例：**（与原版相同 —— `option`/`toggleSelect` 结构）

无须自带 `<html>`/CSS/`<script>`，基础设施由模板提供。

## 可用 CSS 类

模板提供：`options`/`option`、`cards`/`card`、`mockup`、`split`、`pros-cons`、`mock-nav`、`mock-button`、`mock-input`、`placeholder`、`h2`/`h3`、`.subtitle`、`.section`、`.label` 等。**多选：** 容器加 `data-multiselect`。细节同原版 Markdown。

## Browser Events

`$STATE_DIR/events`，每行一条 JSON（新屏会清空文件）。可看用户探索路径；通常最后一条 `choice` 接近最终决定。无文件则说明用户只在终端反馈。

## 设计提示

- 保真度与问题匹配——layout 用 wireframe，问 polish 再上细节  
- 每页写清在问什么（「哪个更 professional？」而非只写「选一个」）  
- 反馈要求改版就新开文件迭代  
- 每屏大约 **2–4** 个选项  
- 该用真实内容时别全用 Lorem——例如摄影站用真实图更利于判断  
- Mockup 保持简单：结构优先，不必 pixel-perfect  

## 文件命名

语义化；永不复用；迭代用 `layout-v2.html` 等后缀。Server 按 mtime 取最新。

## 清理

```bash
scripts/stop-server.sh $SESSION_DIR
```

`--project-dir` 的 mockup 会保留在 `.superpowers/brainstorm/`；仅 `/tmp` 会话 stop 时删。

## 参考

- `scripts/frame-template.html`  
- `scripts/helper.js`  
