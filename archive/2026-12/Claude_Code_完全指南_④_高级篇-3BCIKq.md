# Claude Code 完全指南 ④ 高级篇

- 原文链接：https://mp.weixin.qq.com/s/3BCIKquyALKhYTIi4L8riQ
- 公众号：AI制高点
- 发布时间：2026-12-01
- 剪藏时间：2026-12-19 12:10

---

Claude Code 完全指南 ④ 高级篇

系列第 4 篇 / 共 5 篇 · 目标：定制工作流

系列目录：① 入门篇　·　② 基础篇　·　③ CLI 篇　· ④ 高级篇 ·　⑤ 实战篇

第 5 章　高级使用

这一章是"从会用到用好"的关键。五个扩展各有分工，建议按需逐步引入，不要一次全上——每多加一个都会占用上下文。

5.1 MCP：连接外部世界

MCP（Model Context Protocol） 是连接 AI 工具与外部数据源的开放标准。接上后，Claude Code 能读 Google Drive 文档、更新 Jira、从 Slack 拉数据、控制浏览器，或调用你自己的工具。

三种传输方式

# HTTP（推荐） claude mcp add --transport http <name> <url> [--header "Authorization: Bearer <token>"] # SSE（已弃用，兼容旧服务） claude mcp add --transport sse <name> <url> [--header "X-API-Key: <key>"] # stdio（本地进程，-- 后是命令与参数） claude mcp add --env KEY=value --transport stdio <name> -- <command> [args...]

作用域 --scope （简写 -s ）

取值

含义

存储位置

默认，仅当前项目、仅本人

当前项目共享，提交到版本控制

项目根 .mcp.json

当前用户所有项目

管理命令

claude mcp list claude mcp get <name> claude mcp remove <name> claude mcp login <name>    # 走 OAuth 授权流程 claude mcp logout <name>

项目共享配置 .mcp.json

{ "mcpServers": { "http-server": { "type": "http", "url": "https://example.com/mcp", "headers": { "Authorization": "Bearer token" } }, "stdio-server": { "type": "stdio", "command": "npx", "args": ["-y", "@example/mcp-server"], "env": { "API_KEY": "your-key" } } } }

有 url 的条目必须写 type （ http / sse ），否则会被当成 stdio 处理。

同名服务器按 local > project > user 的优先级覆盖。

5.2 Skills：把工作流打包复用

Skill 是一段 Markdown 指令，可以是参考资料，也可以是可调用的工作流。简单说：你反复输入的同一套提示词/流程，就该存成 Skill。

目录位置

类型

路径

范围

个人

所有项目

项目

当前仓库，可团队共享

子目录

在该子目录工作时加载

创建一个 Skill

mkdir -p ~/.claude/skills/summarize-changes

~/.claude/skills/summarize-changes/SKILL.md ：

--- description: Summarizes uncommitted changes and flags anything risky. Use when the user asks what changed or wants a commit message. --- ## 当前改动 !`git diff HEAD` ## 指令 用两三个要点总结上面的改动，然后列出风险点（缺少错误处理、硬编码值、需更新的测试等）。 如果没有改动，就说明没有未提交的更改。

测试 ：自动触发（问"我改了什么？"）或手动调用 /summarize-changes 。

常用 frontmatter 字段

字段

作用

命令名，默认取目录名

描述功能与使用场景，Claude 据此决定是否自动调用（ 强烈建议写 ）

调用时免提示可用的工具

参数补全提示，如 [issue-number]

在隔离的子代理上下文中运行

配合 context: fork 指定子代理类型

指定模型或推理强度

建议 ： SKILL.md 控制在 500 行以内，详细资料拆到 reference.md 、 examples.md 、 scripts/ 等支持文件。用 /skills 查看和管理， /reload-skills 重新扫描。

5.3 Hooks：让事情自动发生

Hooks 在 Claude Code 生命周期的特定事件自动执行脚本/HTTP 请求/MCP 工具调用等。典型用途：每次编辑后跑 ESLint、提交前跑测试、敏感命令拦截。

事件（常用的）

PreToolUse 、 PostToolUse 、 PermissionRequest 、 UserPromptSubmit 、 SessionStart 、 SessionEnd 、 SubagentStart 、 SubagentStop 、 Stop 、 PreCompact 、 PostCompact 、 ConfigChange 等。

配置结构 （写在 ~/.claude/settings.json 或项目 .claude/settings.json ）：三层——事件 → matcher 组 → handler 数组：

{ "hooks": { "PreToolUse": [ { "matcher": "Bash", "hooks": [ { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh" } ] } ], "PostToolUse": [ { "matcher": "Edit|Write", "hooks": [ { "type": "command", "command": "/path/to/lint-check.sh" } ] } ] } }

matcher 规则

、 "" 或省略：匹配所有；

、 Edit|Write ：按工具名精确/多选匹配；

含特殊字符时按 JavaScript 正则： ^Notebook 、 mcp__memory__.* 、 Edit.* ；

MCP 工具： mcp__<server>__<tool> 。

handler type ： command / http / mcp_tool / prompt / agent 。

想强制阻止某个操作（无论 Claude 怎么想），用 PreToolUse hook—— CLAUDE.md 只是"建议"，hook 才是"硬规则"。用 /hooks 查看当前配置。

5.4 Subagents：分身干活，隔离上下文

Subagent（子代理） 是有独立上下文窗口、自定义系统提示、特定工具和权限的 AI 助手。当某个支线任务会用大量日志/搜索结果淹没主对话时，交给它——它只返回摘要。

内置子代理

类型

工具

用途

只读

文件发现、代码搜索、代码库探索

只读

在计划模式收集上下文、制定方案

全部

复杂研究、多步骤、需修改代码的任务

自定义子代理

放在 .claude/agents/<name>.md （项目级，可团队共享）或 ~/.claude/agents/<name>.md （个人全局）。文件是带 YAML frontmatter 的 Markdown，正文即系统提示词：

--- name: code-reviewer description: Reviews code for quality and best practices. Use proactively after changes. tools: Read, Glob, Grep model: sonnet --- You are a code reviewer. When invoked, analyze the code and provide specific, actionable feedback on quality, security, and best practices.

常用字段： name 、 description （必填），以及 tools 、 disallowedTools 、 model 、 permissionMode 、 maxTurns 、 skills 、 mcpServers 、 memory 、 isolation: worktree 等。

调用方式

Claude 根据任务与 description 自动决定；在描述里加 use proactively 鼓励主动使用；

用 code-reviewer 子代理看看我最近的改动 ；

@"code-reviewer (agent)" 看一下 auth 的改动 ；

claude --agent code-reviewer 。

子代理请求也计入与你的主对话相同的使用限额。要并行跑多个完整会话，用后台 Agent（ claude agents ）。

5.5 自定义命令与插件

把常用提示词写成 .claude/commands/<name>.md ，就能用 /<name> 调用（新版本更推荐用 Skill 实现）。

把 Skills、Hooks、Subagents、MCP 服务器打包成一个可安装单元，通过 marketplace 分发。命令如 claude plugin install code-review@claude-plugins-official 。插件里的 Skill 带命名空间，如 /myplugin:review ，避免冲突。

5.6 权限与安全配置

在 settings.json 里用 allow / ask / deny 规则精细控制：

{ "permissions": { "allow": ["Bash(npm test)", "Bash(git log *)", "Read"], "ask": ["Bash(git push *)"], "deny": ["Bash(rm -rf *)"] } }

预批准； ask ：强制询问； deny ：直接阻止（所有模式生效，包括 bypassPermissions ）；

受保护路径写入、关键路径删除等不会被普通 allow 放行；

企业可用 托管设置 （managed settings）统一下发策略。

用 /permissions 管理， /sandbox 切换沙箱模式。

5.7 CI/CD 集成要点

用 claude -p 非交互执行，靠退出码判断成败；

用 claude setup-token 生成长期 OAuth 令牌，或用 API Key / 第三方提供商凭据；

用 --allowedTools 限定可用工具， --output-format json 取结构化结果；

GitHub Actions / GitLab CI 有官方集成，可让 Claude 审查 PR、分类 issue。

5.8 最佳实践

复杂任务先让它给方案，你确认后再执行。

说清目标、约束、验收标准；把项目约定写进 CLAUDE.md 。

一次一个明确目标，改完就验证，别攒一大堆。

看 diff、看它跑的命令；删除/提交/部署要格外小心。

长会话及时 /compact ，无关任务开新会话。

规则错了两次才写进 CLAUDE.md ；重复三次的流程才做成 Skill。

MCP 提供连接 + Skill 教它怎么用；Skill 派生 Subagents 并行；Hook 在编辑后自动跑 lint。

CLAUDE.md 每次请求都加载，Skills 描述每次请求都加载——保持精简，详细资料按需加载。

本篇小结

· MCP 接外部数据，Skills 封装可复用流程，两者组合威力最大。

· Hooks 做事件自动化，Subagents 隔离上下文并行处理。

· 渐进式引入扩展：规则错两次写进 CLAUDE.md，流程重复三次做成 Skill。
