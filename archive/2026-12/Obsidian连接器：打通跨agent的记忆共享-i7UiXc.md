# Obsidian连接器：打通跨agent的记忆共享

- 原文链接：https://mp.weixin.qq.com/s/i7UiXc1fFd2ku1Q8cFBdHQ
- 公众号：aron厚玉
- 发布时间：2026-12-17
- 剪藏时间：2026-12-20 13:39

---

[图片]

DEEP ARTICLE

Obsidian连接器：打通跨agent的记忆共享

导读引言

Claude不知道你跟ChatGPT说过什么，项目总要讲两遍。用Obsidian连接器，4步建好归你所有的跨AI共享记忆。

很多重度AI用户每天都在做同一件低效的事：上午在Claude里写产品落地页文案、抠业务逻辑，下午切到ChatGPT里出品牌方案、算定价结构。

两边聊得都很顺，唯独有一个硬伤—— Claude压根不知道你刚跟ChatGPT说过什么 。每换一个App，你就得把项目背景、做到哪一步、接下来要干什么，从头再交底一遍。

现在 Obsidian Connectors（官方连接器） 正式上线，彻底把这个断层补上了：直接把一篇本地Obsidian笔记当成公共记事本，同时接进Claude和ChatGPT， 你只需改一次进度，所有连上的AI瞬间同步看到最新上下文 。

多AI协作的痛点：记忆被锁在各自平台里

拿我们日常推进一个独立站或SaaS产品项目举例，实际工作流往往天然拆在两个工具里：

在Claude里，对话记录存着产品功能逻辑、页面文案初稿和代码实现。

切到ChatGPT，对话记录存着竞品调研、定价拆解和上线推广节奏。

两个工具各有所长，拆开用效率最高。但平台自带的Memory（记忆功能）各自画地为牢，Claude的记忆留在Anthropic服务器，ChatGPT的记忆留在OpenAI服务器，两家不可能帮你互通（说白了，就像找了两个助手分别记自己的小本本，你每次交代新任务都得挨个同步一遍）。

Obsidian官方推出的Connectors，直接把这本公共记事本放回你自己的电脑本地—— 记忆文件以纯本地Markdown形式存在你的Obsidian库里 ，Claude、ChatGPT、Cursor、Antigravity、Grok Bot这些Agent统一连过来读同一份笔记，数据所有权完全归你自己。

下面按「 连接器地址→安装配置→实操使用指南→实战提示词 」完整走一遍我们的落地流程。

官方连接器地址汇总

Obsidian官方把连接器文档和开源Skills仓库都公开了，遵循通用的Agent Skills规范。以下是目前已经核验的官方入口地址（建议直接收藏对应客户端的直达页）：

平台或入口

官方直达地址

适用范围

Obsidian官方总文档

所有客户端安装入口与能力说明

开源Skills代码库

查看7个Skill源码或手动部署

Obsidian CLI官方文档

开启桌面端命令行接口参考

Claude官方插件目录

Claude网页端与桌面端

ChatGPT官方插件目录

ChatGPT、Codex、Dots通用

Antigravity市场

Antigravity插件市场安装

Cursor市场

Cursor客户端一键接入

Grok Bot插件页

Grok Bot官方接入

OpenClaw插件页

ClawHub安装入口

Hermes市场

Hermes Agent安装入口

如果找不到插件入口，官方还给了一个省事办法：直接把 https://obsidian.md/help/connectors 这个页面链接发给你的AI Agent，让它按文档指引自检安装。

安装与环境配置

完整跑通分为两段：先打开本地Obsidian CLI（让支持本地命令的Agent能直接检索和操作运行中的笔记库），再把连接器装进你正在用的AI客户端。

前置准备：开启Obsidian CLI

根据Obsidian官方CLI文档，开启命令行接口要求 Obsidian桌面端安装包版本达到1.12.7及以上 。升级安装包后按下面3步打开：

打开Obsidian桌面端，进入 Settings → General 。

打开 Command line interface 开关。

按界面弹出的指引完成Obsidian CLI注册。

注册完后，打开系统终端输入下面这句测试，能正常打印帮助信息就说明本地通道已经打通（注意平时使用时需保持Obsidian桌面端处于运行状态；如果没开，首次跑命令会自动拉起桌面端）：

obsidian help

在Claude中安装

Claude网页端与桌面端 ：打开上方Claude官方插件目录链接，搜索或直接添加 Obsidian （界面卡片上会标注 Notes, Bases and Canvas ），完成授权后看到 Connected 即生效。

Claude Code命令行 ：在终端依次运行下面两条命令（后续拉取官方新Skill跑 claude plugin update obsidian@obsidian-skills ）：

claude plugin marketplace add obsidianmd/obsidian-skills claude plugin install obsidian@obsidian-skills

Claude Code会话内安装 ：如果已经在会话里，直接发斜杠命令即可：

/plugin marketplace add obsidianmd/obsidian-skills /plugin install obsidian@obsidian-skills

在ChatGPT中安装

ChatGPT网页端与桌面端 ：打开上方ChatGPT官方插件目录链接，点击添加 Obsidian 。这个官方插件一次装完， 会同时覆盖ChatGPT、Codex和Dots三个入口 。

通过Codex命令行添加仓库 ：

codex plugin marketplace add obsidianmd/obsidian-skills

跑完后在Codex或ChatGPT桌面端的插件目录里选中 Obsidian 完成启用。

在其他主流AI客户端安装

如果你平时同时在用其他编程或Agent工具，直接跑对应的一键命令即可把它们也拉进同一套Obsidian记忆库：

# Antigravity agy plugin install obsidian@antigravity-plugins-partners  # OpenClaw openclaw plugins install @obsidian/obsidian  # Hermes Agent hermes plugins install obsidian  # Kiro kiro-cli powers install obsidian  # GitHub Copilot、OpenCode及其他兼容Agent Skills的客户端（交互式选择安装目标） npx skills add https://github.com/obsidianmd/obsidian-skills

如果需要纯手工安装，直接把 obsidianmd/obsidian-skills 仓库里 plugins/obsidian/skills/ 下的文件夹复制到对应客户端的skills目录就行（比如GitHub Copilot是 ~/.copilot/skills/ ）。

实操使用指南

装好连接器后，很多人的第一反应是把整个Obsidian几千篇陈年笔记一股脑全塞给AI。++实际跑下来最稳的做法，千万别一上来就浪费那么多token，先用「单项目+单页Now.md」把双端日常接力跑通++。

1. 建一份极简项目状态页

挑一个你眼下正在Claude和ChatGPT里两边切换的真实项目

（比如正在搭的独立站、SaaS产品或内容专栏），在你的Vault里建一个专属目录，只保留3份最轻量的文件：

My Vault/ └── Project-Launch/     ├── Ideas.md     ├── Plan.md     └── Now.md

所有跨AI协作只认 Now.md 这一页核心状态账本，里面只记录当前推进事项、已完成项和唯一的下一步动作：

# Building next  - [x] 核心需求与页面结构定稿 - [x] 首屏文案与卖点拆解 - [ ] 定价页与结账流程联调  Next step: 完成定价页方案对比与按钮文案

这份文件刻意压在一屏以内， 既不会撑爆大模型上下文，又能让每次新开窗口一秒对齐真实进度 。

2. 把双端指向同一份笔记，改一次、全端实时同步

在Claude和ChatGPT里确认 Obsidian 连接器处于已连接状态，并在对话里把上下文锚点统一指向 Project-Launch/Now.md 。日常高频跑通两个动作就够了：

双端即时生效 ：在Obsidian里打开 Project-Launch/Now.md ，

在清单末尾新增一行 - [ ] 上线前SEO与隐私页检查 并保存。随后无论打开Claude还是ChatGPT，两边都会直接读取最新版本的 Now.md ，彻底告别手动导出和复制聊天记录。

改完下一步，切App无缝续写 ：把底部的 Next step 更新为你接下来要推进的具体任务并保存。打开ChatGPT，什么背景都不需要重复交代，直接让它读取 Now.md 输出下一步方案；紧接着切回Claude，同样读取同一份 Now.md ， 顺着上一轮的最新结论直接进入文案撰写或代码实现 。

3. 连接器自带的7个官方Skill怎么配合用

除了读写上面这种极简 Now.md ，官方 obsidianmd/obsidian-skills 一共打包了 7个标准Skill ，日常进阶可以直接调用：

官方Skill

核心作用

按Obsidian原生Markdown语法读写笔记，支持双链、嵌入、Callout和属性字段

创建和编辑Bases数据库视图、筛选条件、公式和汇总

按JSON Canvas格式创建和编辑白板文件

通过Obsidian CLI在运行中的桌面端里检索、读取和管理笔记，支持插件与主题开发

不开桌面端，通过命令行同步和发布知识库

调用Defuddle把网页内容提取成干净的Markdown

调用Knap把JSON或CSV数据按模板渲染成Markdown

4. 几个小tips：

本地命令与云端环境有区别 ： obsidian-cli 要求电脑本地正运行着Obsidian桌面端且AI客户端有执行本地命令的权限；像Muse这类纯云端Agent无法调用本地CLI，需要改用 obsidian-headless 在云端登录同步。纯格式类Skill（Markdown、Bases、Canvas）只要Agent能读写本地文件就能直接跑。

独立工具按需安装 ：官方文档注明， defuddle 、 knap 和 obsidian-headless 没有打包进Skill本体，首次用到时Skill会先征求确认，再从npm安装。

注意敏感笔记的隐私边界 ：Obsidian Connectors本身不会偷偷上传文件，但 只要AI读取了某篇笔记，里面的内容就会进入当次对话上下文并交由对应模型服务商处理 。放了财务数据、密钥或客户隐私的库别直接整库开放，更稳妥的做法是先为协作项目单独建目录做隔离。

直接可用的4组实战提示词

为了让你装完就能直接把这套工作流跑起来，下面整理了4组紧扣 Now.md 共享笔记机制的实战提示词，复制后把方括号里的项目路径替换成你自己的即可。

提示词1：首次建档与绑定共享记忆

刚启动一个新项目，或者想把散落在聊天记录里的进度收拢进Obsidian时，直接发给Claude或ChatGPT：

请使用Obsidian连接器，在我的Vault中检查是否存在「[项目名]/Now.md」。 - 如果不存在，请按以下精简结构创建该文件，不要添加多余废话：   # Building next   - [x] 已完成事项   - [ ] 待完成事项   Next step: 当前最优先的下一步动作 - 如果已存在，请先完整读取「[项目名]/Now.md」，用3句话确认你看到的当前进度和Next step，确认无误后我们再开始工作。

提示词2：跨AI无缝续写（切换App直接开工）

当你在Obsidian改完 Next step ，或者刚从另一个AI切过来时，不用重新解释任何背景，直接发这句：

我下一步该做什么？ 先通过Obsidian连接器读取「[项目名]/Now.md」，不要让我重复项目背景。直接根据文件里的Building next清单和Next step，给出马上可执行的具体动作并开始输出第一版结果。

提示词3：每轮收尾自动回写进度

在ChatGPT聊完方案与定价，或在Claude写完文案与代码准备收工前，发这句把成果落盘，确保切到另一个AI时能零成本接上：

这一轮工作先到这里。请通过Obsidian连接器更新「[项目名]/Now.md」： 1. 把本轮已经完成的事项勾选为 [x]； 2. 如有新增待办，追加为 [ ]； 3. 把底部的 Next step 更新为下一轮最具体的起手动作； 4. 把本轮敲定的关键结论精简成3条以内，追加到同目录的「[项目名]/Plan.md」（如无此文件则新建）。 更新完成后，把最终改动的行告诉我核对。

提示词4：双端分工交接（ChatGPT定方案→Claude直接落地）

用ChatGPT做完调研或方案拆解，切到Claude准备直接落地页面、文案或代码时，发这句实现无缝交接：

请用Obsidian连接器同时读取「[项目名]/Now.md」和「[项目名]/Plan.md」。 我刚在ChatGPT里更新了最新的方案结论和下一步目标，请直接顺着Next step继续推进： 1. 先用1句话复述你读到的最新Next step； 2. 不重做已完成项，直接输出下一步可直接使用的完整方案、文案或代码。

最后

现在ai的更新迭代实在是太快了

但是每一次模型更新，咱们换了不同的厂商，或者其他的内容，都有个前提，就是需要不断的迁移

这种迁移成本其实很高，而且很麻烦

倒不如干脆不迁移（我是懒人）
