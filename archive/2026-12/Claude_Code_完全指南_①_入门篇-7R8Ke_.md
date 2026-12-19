# Claude Code 完全指南 ① 入门篇

- 原文链接：https://mp.weixin.qq.com/s/7R8Ke_3Jvk9OO0GCBApTKg
- 公众号：AI制高点
- 发布时间：2026-11-28
- 剪藏时间：2026-12-19 12:07

---

Claude Code 完全指南 ① 入门篇

系列第 1 篇 / 共 5 篇 · 目标：装好并跑通

本篇内容：写在前面 · 认识 Claude Code · 三平台安装

系列目录： ① 入门篇 · ② 基础篇 · ③ CLI 篇 · ④ 高级篇 · ⑤ 实战篇

第 0 章　写在前面

Claude Code 不是又一个"代码补全插件"。它是一个 住在你终端里的 AI 程序员 ：能读你的整个代码库、跨文件改代码、跑命令、看报错、提交 Git，甚至调用外部工具。你用自然语言说需求，它自己拆解任务、动手执行、再回来汇报。

这份教程的目标：让你从"听说过大名"到"能把它用进日常开发"。我们按下面的路径走：

——它到底是什么，适合干什么；

——三大平台逐步安装与排错；

——第一次对话、交互界面、核心工作流；

——CLI 参数、斜杠命令、快捷键；

——MCP、Skills、Hooks、Subagents；

——用一个真实项目走完整流程；

——遇到问题怎么办。

说明：本文基于 Claude Code 官方英文/中文文档（code.claude.com/docs）整理，命令与参数以官方文档为准。Claude Code 迭代很快，个别细节可能随版本变化，遇到不一致时以 claude --help 和官方文档为准。

第 1 章　认识 Claude Code

1.1 它是什么

官方定义：Claude Code 是一个 agentic coding tool（智能体编程工具） ——它能读取代码库、编辑文件、运行命令，并与你的开发工具集成。它可以在终端、IDE、桌面应用和浏览器里使用。

如果说传统 AI 助手是"你问一句、它答一句"，那 Claude Code 是"你给它一个目标，它自己想办法完成"。这就是 Agent（智能体） 的含义：它有一个循环——观察、思考、调用工具、看结果、继续，直到任务完成。

1.2 核心能力

：不是只看当前文件，而是能跨目录搜索、阅读、建立对项目的整体认知。

：一次需求可能改五六个文件，它能协调着改。

：跑测试、装依赖、看 Git 状态、启动服务，直接在你的环境里操作。

：通过 Model Context Protocol 连接数据库、Slack、Jira、浏览器等外部系统。

：用 CLAUDE.md 定规矩，用 Skills 封装流程，用 Hooks 自动化，用 Subagents 并行处理。

：终端 CLI、VS Code / JetBrains 插件、桌面应用、网页版，以及 GitHub Actions / GitLab CI。

1.3 工作原理：Agentic Loop

理解这个循环，你就理解了后面所有功能的关系：

你输入需求 │ ▼ Claude 观察上下文（CLAUDE.md + 代码库 + 对话历史 + 工具结果） │ ▼ 思考并规划 → 调用工具（读文件 / 改代码 / 跑命令 / 连 MCP） │ ▼ 拿到工具结果 → 再思考 → 再行动……直到完成 │ ▼ 向你汇报结果，等待下一步指令

高级篇要讲的 MCP、Skills、Subagents、Hooks，本质上都是往这个循环的不同位置"插东西"：

扩展方式

解决的问题

类比

常驻的规则与背景

员工手册

Skills

按需加载的知识与工作流

可查阅的操作手册

MCP

连接外部服务与数据

外接的双手

Subagents

隔离上下文、并行干活

分身/助理

Hooks

特定事件自动触发

自动化脚本

1.4 适用场景与局限

擅长：

加功能、改 Bug、重构、写测试

理解陌生代码库（"这个项目的数据流是怎样的？"）

批量、机械性的改动

Git 操作：写提交信息、建分支、开 PR

把重复流程固化成可复用工作流

局限：

需要登录、订阅或 API Key；默认配置下要能访问 claude.ai 和 Anthropic API， 中国大陆网络环境需注意连通性 （实战篇详述）。

它改完代码 需要你审查 ——不要盲目信任，尤其是删除、提交、部署等操作。

上下文窗口有限，超大项目要注意上下文管理（ /compact ）。

1.5 与其他工具的定位差异

工具

形态

定位

终端原生 Agent

自主完成多步骤任务，深度命令行集成

Cursor / Windsurf

AI IDE

编辑器内的补全与对话，图形化体验

GitHub Copilot

插件

以代码补全为主，逐渐加入 Agent 能力

Cline / Roo Code

IDE 插件 Agent

类 Claude Code 的 Agent 思路，在 IDE 内

一句话总结：Claude Code 的强项是 终端原生的自主代理能力 和 极强的可定制性 。

第 2 章　环境安装（macOS / Linux / Windows）

2.1 前置准备

账号与计费（二选一）：

Claude 订阅：Pro / Max / Ultra / Team / Enterprise；

Anthropic Console 账户（按 API 用量计费）或受支持的云提供商（Amazon Bedrock、Google Cloud、Microsoft Foundry 等）。

网络： 默认需要能访问 claude.ai 与 Anthropic API。企业代理或第三方提供商的网络要求见官方文档"网络配置"。

可选依赖：

Git（建议 2.31+； claude plugin eval 和某些云端功能需要）；

npm 安装方式需要 Node.js 22+；

Alpine 等 musl 系统需先装 bash 和 curl ： apk add bash curl 。

2.2 安装方式总览

官方推荐 原生安装 （下载独立二进制，不依赖 Node）。各平台方式如下：

平台

推荐方式

其他方式

macOS

原生脚本 / Homebrew

npm

Linux

原生脚本 / apt / dnf / apk

npm

WSL

原生脚本（在 WSL 终端内）

npm

Windows

原生安装脚本

WinGet / npm

原生安装的程序默认装在 ~/.local/bin/claude ，版本文件在 ~/.local/share/claude/versions/ 。

2.3 macOS 安装

方式一：原生安装（推荐）

curl -fsSL https://claude.ai/install.sh | bash

方式二：Homebrew

brew install --cask claude-code

Homebrew 提供两个 cask：

：稳定渠道，通常比最新版晚约一周，跳过有重大回归的版本；

：最新渠道，发布即更新。

Homebrew 安装 不会自动更新 ，需手动升级：

brew upgrade claude-code # 或 brew upgrade claude-code@latest

方式三：npm

npm install -g @anthropic-ai/claude-code@latest

不要用 sudo npm install -g 。npm 安装的其实也是原生二进制， claude 运行时不依赖 Node。

2.4 Linux 安装

方式一：原生安装（推荐，通用）

curl -fsSL https://claude.ai/install.sh | bash

方式二：apt（Debian / Ubuntu）

# 1. 安装前置依赖 sudo apt install curl gnupg # 2. 下载并验证签名密钥（指纹应为 31DDDE24DDFAB679F42D7BD2BAA929FF1A7ECACE） sudo install -d -m 0755 /etc/apt/keyrings sudo curl -fsSL https://downloads.claude.ai/keys/claude-code.asc \ -o /etc/apt/keyrings/claude-code.asc # 3. 注册 stable 仓库并安装 echo "deb [signed-by=/etc/apt/keyrings/claude-code.asc] https://downloads.claude.ai/claude-code/apt/stable stable main" \ | sudo tee /etc/apt/sources.list.d/claude-code.list sudo apt update sudo apt install claude-code

想切到最新渠道，把 stable 换成 latest 即可。升级：

sudo apt update && sudo apt upgrade claude-code

方式三：dnf（Fedora / RHEL）

sudo tee /etc/yum.repos.d/claude-code.repo <<'EOF' [claude-code] name=Claude Code baseurl=https://downloads.claude.ai/claude-code/rpm/stable enabled=1 gpgcheck=1 gpgkey=https://downloads.claude.ai/keys/claude-code.asc EOF sudo dnf install claude-code

首次安装会提示确认指纹，应为 31DD DE24 DDFA B679 F42D 7BD2 BAA9 29FF 1A7E CACE 。

方式四：apk（Alpine）

wget -O /etc/apk/keys/claude-code.rsa.pub \ https://downloads.claude.ai/keys/claude-code.rsa.pub echo "https://downloads.claude.ai/claude-code/apk/stable" >> /etc/apk/repositories apk add bash claude-code

2.5 Windows 安装

提示：判断你在哪个终端——提示符显示 PS C:\> 是 PowerShell，显示 C:\> 是 CMD。命令用错终端会报 irm is not recognized 或 The token '&&' is not a valid statement separator 。

方式一：原生安装（推荐）

PowerShell：

irm https://claude.ai/install.ps1 | iex

CMD：

curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd

方式二：WinGet

winget install Anthropic.ClaudeCode

WinGet 安装不会自动更新，用 winget upgrade Anthropic.ClaudeCode 升级。

方式三：WSL（很多开发者偏爱）

在 WSL 发行版终端内部 （不是 PowerShell / CMD）执行 Linux 的原生安装命令：

curl -fsSL https://claude.ai/install.sh | bash

之后也在 WSL 里运行 claude 。装了 Git for Windows 时，Claude Code 会用 Git Bash 执行 Bash 命令；找不到 Git Bash 时可在 settings.json 里指定：

{ "env": { "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe" } }

2.6 验证安装与首次登录

安装完 打开一个新终端窗口 ，验证：

claude --version # 正常输出类似：2.1.211 (Claude Code)

如果提示 command not found / 无法识别，说明安装目录不在 PATH 中（见实战篇）。

诊断安装健康：

claude doctor

启动并登录：

claude

首次运行会引导登录，选：

（Pro/Max 等）——浏览器授权；

或 /login ，按提示操作；

API 用量计费用 claude auth login --console 。

常用账户命令：

claude auth login      # 登录（--email 预填邮箱，--sso 强制 SSO，--console 用 API 计费） claude auth logout     # 登出 claude auth status     # 查看登录状态（JSON，--text 人类可读）

2.7 更新、指定版本与卸载

更新

claude update

也可在设置里配置发布渠道：

{ "autoUpdatesChannel": "stable", "minimumVersion": "2.1.323" }

stable 更保守（跳过有回归的版本）， latest 是默认（新功能即时可用）。

安装指定版本

# macOS / Linux / WSL curl -fsSL https://claude.ai/install.sh | bash -s 2.1.89 curl -fsSL https://claude.ai/install.sh | bash -s stable # PowerShell & ([scriptblock]::Create((irm https://claude.ai/install.ps1))) 2.1.89

卸载

# 原生安装（macOS / Linux / WSL） rm -f ~/.local/bin/claude rm -rf ~/.local/share/claude # Homebrew brew uninstall --cask claude-code # npm npm uninstall -g @anthropic-ai/claude-code

# Windows 原生安装 Remove-Item -Path "$env:USERPROFILE\.local\bin\claude.exe" -Force Remove-Item -Path "$env:USERPROFILE\.local\share\claude" -Recurse -Force # WinGet winget uninstall Anthropic.ClaudeCode

删除 ~/.claude 和 ~/.claude.json 会清掉所有设置、MCP 配置与会话历史，操作前务必确认（实战篇有专门的清理命令）。

本篇小结

· Claude Code 是终端原生的智能体编程工具，能读代码、改文件、跑命令。

· 三平台安装以原生脚本为主；Homebrew / WinGet / apt / npm 均可。

· 装完用 claude --version 验证，/login 登录，即可开始第一次对话。
