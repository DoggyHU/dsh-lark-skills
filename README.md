# lark-cli skills — DeepSeek Harness (DSH) 适配版

本仓库是官方 **lark-cli**（飞书 / Lark CLI，`@larksuite/cli`）所附 **AI Agent Skills** 的 **DeepSeek Harness（DSH）适配版**。

让 DSH 中的 Agent 能直接通过 `lark-cli` 操作飞书：消息、日历、云文档、多维表格、电子表格、任务、邮件、审批、知识库、妙记、视频会议等。

## ⚠️ 来源与版权

- 这 27 个 skill 的**原始内容来自官方仓库 [rmaicthk/lark-cli](https://github.com/rmaicthk/lark-cli) 的 [`skills/`](https://github.com/rmaicthk/lark-cli/tree/main/skills) 目录**，原作者 **Lark Technologies Pte. Ltd.**，协议 **MIT License**（见 [LICENSE](LICENSE)）。
- 本仓库**不改动上游任何 Go 代码**，仅在官方 skill 文档基础上做 **DSH / Windows + PowerShell 运行时适配**。
- 上游的更新与同步请以官方仓库为准。如有 bug 或建议，也建议同步反馈到[官方仓库](https://github.com/rmaicthk/lark-cli/issues)。

## 为什么有本仓库（适配了什么）

官方 skill 面向 **Claude Code / Codex / Aily** 等环境编写，命令与工具名假设是 bash/zsh、macOS/Linux。DSH 在 **Windows + PowerShell（pwsh）** 上运行，因此做了以下适配：

| 文件 | 适配内容 |
|---|---|
| `lark-shared/SKILL.md` | 新增「**DSH（DeepSeek Harness）运行须知**」：bash/zsh → PowerShell 翻译表（`$'...'` → 双引号+反引号换行、`mkdir -p` → `New-Item -Force`、`curl` → `curl.exe`、`VAR=x cmd` → `$env:VAR` 等） |
| `lark-apps/creative-design/references/dsh.md` | 新增 **DSH harness 工具映射表**（对应官方已有的 `claude.md` / `codex.md` / `aily.md`）：`ask_user_question` → DSH 原生工具、`web_fetch`/`web_search` → `web_search` + `curl.exe`/`web-access`/`defuddle`、`copy_starter_component` → `Copy-Item` 等 |
| `lark-apps/creative-design/creative-design.md` | 在 harness 映射列表中加入 `dsh.md` |
| `lark-openapi-explorer/SKILL.md` | 把 `WebFetch` 抓取官方文档的步骤改为 DSH 可用的 `curl.exe`（公开静态 `.txt`/`.md` 文件直接下载） |
| `lark-workflow-meeting-summary/SKILL.md` | bash 的 `$'...'` 写法改为 PowerShell 双引号 + 反引号换行 |
| `lark-im/references/lark-im-messages-send.md`、`lark-im-messages-reply.md` | 在 `$'...'` 相关段落加 DSH/PowerShell 翻译提示 |
| `lark-sheets/references/lark-sheets-write-cells.md` | 在 `$'...'` 相关段落加 DSH/PowerShell 翻译提示 |
| `lark-slides/references/planning-layer.md` | `mkdir -p` 改为 `New-Item -ItemType Directory -Force` |

## 安装与使用

### 1. 安装 lark-cli 并授权

```powershell
npm install -g @larksuite/cli
lark-cli config init --new          # 浏览器完成应用配置
lark-cli auth login --recommend     # OAuth 授权（推荐权限域）
```

### 2. 安装 skills 到 DSH

把本仓库的 `lark-*` 目录放进 DSH 的全局 skill 目录：

```powershell
Copy-Item -Path .\lark-* -Destination "$HOME\.dsh\skills\" -Recurse -Force
```

DSH 会自动发现 `~/.dsh/skills/` 下的 skill。`lark-shared` 是所有 `lark-*` skill 的公共底座（认证/身份/输出契约），必须一起安装。

> DSH skill 发现优先级：`~/.dsh/skills/`（user-dsh）高于 `~/.agents/skills/`（user-agents）。若同时装有官方 skill 到 `.agents/skills/`，本适配版会正确覆盖同名 skill。

### 3. 使用

在 DSH 会话里直接说需求，Agent 自动加载对应 `lark-*` skill 并调用 `lark-cli`：

- 「帮我看下今天的日程」 → `lark-calendar`
- 「把这份文档发到群里」 → `lark-im`
- 「我有哪些多维表格」 → `lark-drive` / `lark-base`
- 「搜索并汇总最近一周的会议纪要」 → `lark-workflow-meeting-summary`

## Skill 清单（27 个）

`lark-shared`、`lark-calendar`、`lark-im`、`lark-doc`、`lark-drive`、`lark-markdown`、`lark-sheets`、`lark-slides`、`lark-base`、`lark-task`、`lark-mail`、`lark-contact`、`lark-wiki`、`lark-event`、`lark-vc`、`lark-vc-agent`、`lark-whiteboard`、`lark-minutes`、`lark-note`、`lark-openapi-explorer`、`lark-skill-maker`、`lark-attendance`、`lark-approval`、`lark-okr`、`lark-apps`、`lark-workflow-meeting-summary`、`lark-workflow-standup-report`

## License

[MIT](LICENSE) — 上游内容 © 2026 Lark Technologies Pte. Ltd.；DSH 适配内容 © 2026 本仓库贡献者。
