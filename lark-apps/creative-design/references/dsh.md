# DeepSeek Harness (DSH) 工具参考

本文档列出 [`../creative-design.md`](../creative-design.md) 所依赖的 harness 专属工具，供你在 **DeepSeek Harness（DSH）** 中运行时使用。主提示词只命名能力（"向用户提问"、"展示文件"等）；本文档给出 DSH 的调用方式。通用工具（`pwsh`、`read`/`write`/`edit`/`glob`/`grep`、`gh`）在任何环境都相同，不在此覆盖。

## Web 工具 → DSH 工具对照表

上游提示词引用了一些在 DSH 中并不存在的 Claude.ai web 工具。无论出现在行文还是代码里，一律按下表替换：

| Web 工具 | DSH 对应项 |
|---|---|
| `ask_user_question` | DSH 原生 `ask_user_question` 工具（问题带稳定 id，选项可选；回答内联返回） |
| `done`、`fork_verifier_agent` | 在最终回复中给出交付物的文件路径；需要独立校验时用 `subagent` / `subagent_fork` 工具分派 |
| `write_file`（及其 `asset:` 参数） | `write` 工具——完全舍弃 "asset review pane" 这一概念 |
| `copy_files` | `pwsh` 里的 `Copy-Item` |
| `read_file`、`list_files`、`view_image` | `read`（也能读图）、`glob` / `grep` 搜索、`read_image`（视觉查看图片） |
| `show_to_user` | 在回复中提供**绝对本地文件路径**（DSH Web GUI 会把文件路径渲染成可点击链接）；图片可用 Markdown 以绝对路径嵌入 |
| `eval_js`、`eval_js_user_view`、`run_script` | `pwsh`（PowerShell）执行脚本 |
| `web_fetch`、`web_search` | DSH `web_search` 工具；抓取公开静态网页用 `curl.exe`（经 `pwsh`）或加载 `web-access` / `defuddle` skill |
| `generate_image` | 无内置对应。会话中若接入了图像生成工具则使用；否则跳过 AI 生图，用内联 SVG / CSS 图形兜底，并在交付说明中注明。 |
| `search_images` | 无专用对应。用 DSH `web_search` 检索图片 URL，再用 `curl.exe` 下载；用于需要真实图片的素材与确立方向的参考图，直接引用需注意来源与版权。 |
| `copy_starter_component` | `pwsh` 里的 `Copy-Item`：`Copy-Item "<本 skill 所在目录>\starter-components\<file>" .`（cwd 通常是应用项目目录而非 skill 目录，需用 skill 目录实际路径；或 `read` 后改编） |
| 文档解析（docx / pdf） | 加载 DSH `minimax-docx` / `minimax-pdf` skill，或用 `pwsh` 转出文本后读取（`pandoc`、python 脚本 `pypdf`、`python-docx`） |
| `invoke_skill("X")` / `invoke the "X" skill` | DSH `skill` 工具（按名称加载已注册 skill），或 `read` 对应的 `references/<file>.md`（媒介技能与本文件同在 `references/` 目录） |

## ask_user_question（澄清性提问）

DSH 原生提供 `ask_user_question` 工具。用它来提出聚焦的结构化问题，而不是在回复里用文字列点罗列选项。每次调用可携带一个或多个问题（每个带稳定 id，回答会回显 id）。最适合高影响力的设计决策，如范围、保真度、设计上下文、参考应用、变体数量。

- 记忆中的偏好可以作为问题里的*建议*默认值给出，但仍须由用户确认。
- 一轮提问保持简明、可执行。不要虚构假的工具名。

## 交付与发布

- 在最终回复中给出交付物的**绝对本地文件路径**（DSH Web GUI 渲染为可点击链接）。
- 产物完成并提交后，按 [`../creative-design.md`](../creative-design.md)「发布」一节发布到妙搭——交付给用户的可分享链接是 `+release-get` 返回的 `online_url`。
