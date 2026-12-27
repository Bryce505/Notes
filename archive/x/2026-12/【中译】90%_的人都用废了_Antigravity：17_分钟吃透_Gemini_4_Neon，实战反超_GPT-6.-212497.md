# 【中译】90% 的人都用废了 Antigravity：17 分钟吃透 Gemini 4 Neon，实战反超 GPT-6.3 Astra 与 Opus 5.6

- 原文链接：https://x.com/sky_circle1216/status/2136687256350212497?9W=EjadMeTY6Dc-NCKtmgk&s=19
- 作者：啸天的AILab @sky_circle1216
- 发布时间：2026-12-26
- 剪藏时间：2026-12-27 11:47

---

导读：很多人评测模型只停留在网页对话框里的默认表现，结果白白浪费了 Google 这套工具链 90% 的真实威力。Machina 力推的这支 17 分钟实战视频，用一套自动扫街获客、重做官网并生成图文短片的完整系统，把 Google Antigravity 与 Gemini 4 Neon 的进阶打法讲透了：涵盖 T3 Code 接入、模型路由、50 行精简 AGENTS.md 与模块化 Skill、0 输出成本的 gemini-decision-1、/swarm 并行生产，以及防误发硬锁。本文已根据原视频完整口播与官方配套指南中译整理。

本文编译转载自 @EXM7777 原文《Master 95% of Google Antigravity In 17min》，仅作中文深度分享与观点交流，版权归原作者所有。

[图片]

[图片]

注：原推正文仅附视频链接，本文基于原视频 Master 95% of Google Antigravity In 17min（频道 Machina | AI Ops）完整口播内容，并结合视频官方配套指南 guides.weeklyaiops.com/antigravity 整理编译，确保所有工具名称、命令与核心思路完整可复现。

Machina 在原推里只说了一句很直接的话：真的求你们花 17 分钟把这个视频看完，只要把 Gemini 4 Neon 的潜力彻底发挥出来，它在很多场景下的表现都比 GPT-6.3 Astra 和 Opus 5.6 强得多。

以下为这支 17 分钟实战课的完整中文梳理。

一、为什么 90% 的人都在浪费 Antigravity 和 Gemini 4 Neon

近期 Google 连续更新了 Antigravity、Gemini 4 Neon、Nano Banana 3，以及自研的决策模型（Decision Model）。但大多数人只是随手写几句 prompt 浅尝辄止，转头又回到 Claude 或 ChatGPT 里继续干活——这等于白白浪费了整套技术栈 90% 的能力。

真正把这些工具串起来之后，你会发现没有任何其他 AI 实验室能提供同等体量的全套生态：一个 API 生态里同时握着代码模型、生图模型、视频模型、极速筛选模型，外加 Google Maps、Google Docs 等全套 Google 服务。

这支视频没有讲空洞概念，而是直接从零搭了一套完整可落地的自动化获客系统（官方配套指南里叫 ATLAS）：

自动扫描整个城市区域（例如纽约市），找出有潜力的餐厅、酒吧和精品酒店

自动打开每家商户的线上官网，检查移动端排版、菜单和预订链路是否存在明显短板

用极低成本的决策模型批量筛掉不合格线索，只保留高转化目标

调用 Nano Banana 3 和 Veo 3.1，配合 Gemini 4 Neon 和 Claude Opus 5.5，自动为目标商户生成高质感配图、8 秒宣传短片和重做后的定制官网

自动生成多渠道冷启动外联草稿，并加上底层硬锁，确保未经人工审核绝不私自外发

为什么这套流程必须跑在 Antigravity 里，而不是直接在浏览器打开 Gemini 网页版？

核心就差一个词：Harness（执行底座/运行环境）。

用做菜打个比方：Gemini 是你的主厨，在网页聊天框里用它，就像把主厨关在一间只有一台微波炉的空房间里；而放进 Antigravity，等于给同一位主厨配齐了一整间专业餐厅后厨——它能读你的本地文件夹、自己开浏览器检查页面、跑终端命令、验收自己的产出、发现报错自己修，底层用的明明是同一个模型，实战产出却天差地别。

二、别用笨重的官方桌面端：接进 T3 Code，顺带讲透模型路由

运行 Antigravity 有两条路：一条是直接装 Google 官方桌面客户端，但作者坦言这个官方应用体验很笨重、响应慢、设计糟糕；他更推荐第二条路——用开源客户端 T3 Code。

T3 Code 是一个开源的 AI Agent 统一桌面界面，你可以把 Claude Code、Codex 和 Google Antigravity 同时接进同一个工作台里，像用 Claude Code 一样调用任何模型，还自带多模型协同和云端环境调度能力。

接入方式非常简单，且完全合规：

安装 T3 Code 与 Google 官方 Antigravity CLI（agy）

打开 T3 Code，进入 Settings -> Providers -> Add Provider -> Antigravity

登录 Google 账号即可

因为 T3 Code 底层调用的是 Google 官方 agy CLI，不走灰色反代，所以完全符合 Google 服务条款（ToS）。作者特别提醒，虽然现在不少第三方工具也支持接入 Google 订阅，但授权边界和额度策略还不清晰，在 T3 Code 里直连官方 agy 是目前最稳、最高效的方案。

1. 订阅套餐怎么选

Google AI Pro（19.99 美元/月）：入门完全够用，Gemini 4 Neon 的额度效率很高，不会像某些模型一样一条长对话就把额度烧穿

Google AI Ultra（99.99 美元/月）：作者实测几乎等于无限额度，重度使用者基本用不完

2. Gemini 4 Neon 与 Orchestrator（Neon）有什么区别

连上之后，你会看到 Gemini 4 Neon、Carbon、Hydrogen 以及 Orchestrator (Neon) 几个选项。很多人容易搞混 Gemini 4 Neon 和 Orchestrator (Neon)：

Gemini 4 Neon（基础直连模式）：从头到尾全部由 Gemini 4 Neon 亲自干活，可以派生子 Agent，也可以调用 Claude Code 或 Codex 等外部工具

Orchestrator (Neon)（编排路由模式）：用 Neon 负责做规划和关键决策，把读文件、查目录、做小修改这类轻活自动分派给 Hydrogen，从而省额度

作者当前的日常策略很明确：现阶段优先直接用 Gemini 4 Neon，并按任务复杂度切换思考档位——做架构规划、拆解复杂问题、头脑风暴时开 High；日常 99% 的写代码、改文档、执行任务直接用 Medium 就绰绰有余。至于 Orchestrator 模式，等到未来 Gemini 5 Neon 更贵、同时 Carbon 和 Hydrogen 进一步增强时，会成为省额度的利器。

3. 什么时候该把活外包给其他模型

单一模型再强，也比不上「各取所长」的组合拳。作者在三个特定环节会明确切出 Antigravity：

[图片]

三、让 Agent 变聪明的关键：50 行精简 AGENTS.md 与模块化 Skill

作者认为，用 AI Agent 最常见、也最致命的错误，就是把几百行 prompt、规范和教程全塞进一个巨型 AGENTS.md 文件里。

后果很直接：每次对话都要把这坨巨型指令塞进上下文，不仅更贵、更慢，还会严重干扰模型注意力，让 Agent 越用越蠢。

1. AGENTS.md 严格控制在 50–60 行以内

真正该教模型理解业务的，是你结构清晰、文档规范的代码本身，而不是一份动辄几百行的说明书。AGENTS.md 里只保留四类全局硬信息就够了：

目录地图：核心代码、UI、数据分别放在哪

验收命令：怎么跑构建、怎么跑安全检查、怎么截图验收

模型与工具分工：哪类活交给哪个模型，默认浏览器用哪个

不可逾越的安全红线：比如只出草稿不自动发邮件、禁止瞎编邮箱、完工前必须真机尺寸截图检查

其余所有按步骤执行的详细手册，全部拆成一个个独立的 SKILL.md 放进 .agents/skills/ 目录里，让模型在真正干那一步活时按需加载。

2. 把整套获客系统拆成 5 个阶段 Skill

以这套餐饮/酒店获客重做系统（ATLAS）为例，作者为五个环节各写了一个轻量 Skill：

scout-venues（线索侦察）：通过 Apify Maps MCP 或 Google Places API 拉取本地商户，并用浏览器打开官网做移动端与桌面端体检

decision-triage（智能初筛）：调用 gemini-decision-1 按 6 个加权维度给所有商户打分，直接淘汰低潜力目标

venue-assets（视觉物料）：用 Nano Banana 3 生成 1280×720 商业静帧图，再首帧锁定送进 Veo 3.1 生成 8 秒宣传短片

website-redesign（官网重做）：通过 T3 Code 把定制网站开发委派给 Claude Opus 5.5，嵌入短片、真实菜单和预订弹窗，并做多轮视觉验收

outreach-pack（多渠道外联）：生成经过核验的冷邮件、Instagram DM、语音脚本与短视频话术草稿，全程受 .agents/hooks.json 硬锁保护

3. 两个强烈推荐的外部社区技能包

在自己写业务 Skill 之前，作者在每个新项目里都会先装两套经过实战验证的开源技能包：

Matt Pocock 的工程工作流技能包（github.com/mattpocock/skills）：从 /grill-me 深度访谈起步，先让模型反过来把你的需求、边界和想法拷问清楚，再自动产出规格文档（Spec），拆分成可执行任务单（Tickets），最后派子 Agent 逐个击破。不需要手动背指令，直接把仓库链接丢给 Antigravity 让它跑初始化安装，Gemini 自己就知道在什么阶段触发什么 Skill。

Emil Kowalski 的设计师与工程师 UI 技能包（github.com/emilkowalski/skills）：作者本身审美水准极高，装上之后能明显提升动效细节与界面质感，摆脱廉价的「AI 味模板感」。配套指南里还额外推荐了 impeccable 来强化排版与留白纪律。

四、第一层实操：扫街拿数据 + 后台无打扰网页体检

整套系统的第一层是一个定时任务（例如每周一早上 8:00 自动触发）。

1. 用 Apify Maps MCP 与 Google Places API 抓取本地商户

最快的冷启动方式是注册一个免费的 Apify 账号（自带免费起步额度），打开 mcp.apify.com 直接复制一键配置 prompt 丢给 Antigravity，连上 Google Maps 抓取器（compass/crawler-google-places），就能拿到指定区域的商户名、地址、评分、评论数、官网、公开邮箱和电话。

如果希望拿到官方去重后的 Place ID、周边搜索、地理编码、路线与实拍图，也可以直接接 Google 官方的 Google Maps Platform Places API (New)。

视频里的演示在纽约一次拉出了 36 家餐饮、酒吧与酒店商户。接下来，Agent 需要逐家点开官网，在手机端（390px 宽度）和桌面端（1440px 宽度）检查排版、404 死链、是不是还挂着难读的 PDF 扫描菜单、有没有直接在线预订入口。

2. 弃用 Chrome：推荐 Ardia 浏览器或 Firecrawl Local

作者坦言已经受够了 Chrome 和 AI Agent 配合时的卡顿与抢焦点问题，他目前主力在用一款专门为 AI Agent 优化的免费 Mac 浏览器——Ardia：

外观类似 Arc 和 Dia，但官方对比测试里待机 CPU 占用比 Dia 低 32%，冷启动快 6.5 倍

自带 ardia browse 命令行工具，在 macOS 辅助功能里授权一次就能用

最舒服的一点是后台无打扰：Agent 可以在后台标签页里悄悄打开网页、调手机尺寸、截长图，完全不会抢走你当前正在看的工作标签页，你想抽查时切过去还能实时围观

只要在全局 AGENTS.md 里写一句「默认统一用 ardia browse」，Antigravity 和 Gemini 就会一直记住你的偏好

如果不想走浏览器，另一条路是 Firecrawl Local。原本 Firecrawl 是付费云端抓取服务，现在推出了开源本地版（单条 cargo install firecrawl-local 即可装在自己电脑上），不用上传云端就能深度抓取网站结构和菜单信息，同样只要把 GitHub 链接发给 Agent 让它帮你配好就行。

五、被严重低估的「氮气加速」：gemini-decision-1

很多人在 X 和 Instagram 上问：Google 发布的 Gemini Decision 1（gemini-decision-1） 到底在日常工作流里有什么用？

核心区别一句话就能讲透：

普通大模型（Gemini 4 Neon、Claude、ChatGPT）是用来「生成内容」的，一个字一个字往外吐，拿去给成百上千条数据做分类筛选又慢又贵；而决策模型一个字都不写——0 输出 token，输出成本为 0 美元。它只负责读入网页、邮件、截图或数据行，然后针对你问的是非题或打分项，在不到 1 秒内返回校准后的 0%–100% 概率分。

在 ATLAS 这套演示里，36 家商户每家要检查 6 个加权维度（菜单是否过时 PDF、移动端排版是否拉胯、是否缺直接预订入口、官图质感是否配不上门店口碑、Google 评分与评论量是否证明需求够旺、是否有真实可触达的公开联系邮箱），一共 216 项判断。

gemini-decision-1 在不到 1 秒（约 619 毫秒）内全部判完，输出费用 0 美元，直接帮作者砍掉 28 家不值得花力气的低质线索，只把最精准的 8 家赢家交给昂贵的生成模型去精雕细琢。

作者把它形容为 AI 工作流的「氮气加速」：假如你手里有一张一万行数据的表，就算用最快的 Flash 模型逐行写分析也会慢到崩溃，但把决策模型接进去做前置漏斗，速度和成本立刻降维打击。

记住一条经验法则就行：凡是要「创造东西」用生成模型；凡是要「海选、打分、质检」的地方，先问一句 Gemini 能不能接 gemini-decision-1。

六、并发生产、跨模型对打与防误发硬锁

筛出 Top 8 高潜力商户后，就进入真正的规模化交付阶段。

1. 用 /swarm 并行发散，而不是一家一家排队做

Antigravity 现在也支持 /swarm 并发能力，可以一键派生多个彼此隔离的 Worker 子 Agent，把 8 家商户同时并行跑完，效率直接拉满。

这里有个省时间又省额度的实用技巧：当你的 SOP、Skill 和参考样例已经打磨得非常稳时，可以把 /swarm 里的执行 Worker 换成比 Gemini 4 Neon 更轻量的模型，跑得更快、成本更低。

2. Nano Banana 3 + Veo 3.1：用同一把 Key 搞定多模态物料

先用 Nano Banana 3（gemini-nano-banana-3） 生成 1280×720 影棚级菜品、鸡尾酒或酒店套房静帧图，再把这张图锁定为首帧送进 Veo 3.1（veo-3.1-fast），生成 8 秒 16:9 宣传短片。首帧锁定的好处是画面质感统一、不会凭空变形。

3. 跨模型协作与互审：永远别只信一家实验室

通过 T3 Code 的跨环境调度，作者让 Gemini 4 Neon 负责总控，再直接拉起一个 Claude Code 会话，交给 Claude Opus 5.5（Medium 档位） 配合 Emil Kowalski 的 UI 技能包去把每家商户的定制官网真正写出来，最后再用 ardia browse 截 1440px 桌面端和 390px 移动端图、用 gemini-decision-1 打分、用 Claude Fable 挑毛病，一直迭代到超过 9 分。

作者反复强调了一条非常值得抄走的实战心法：不管你主力用哪家工具，重要任务一定要让不同厂商的模型互相「对打」和复核。 顶级模型的智商上限已经很接近，但思维习惯完全不同——把一个模型写的代码或架构丢给另一家模型（例如 Gemini vs Claude vs ChatGPT vs Muse）看一眼，它往往能一眼揪出原作者死活看不见的盲区。

4. 用 .agents/hooks.json 锁死安全红线，别只靠 prompt 祈祷

做外联系统最怕什么？怕 Agent 聊着聊着忘了提示词，把没检查的草稿邮件或私信直接发给了真实客户。

作者的做法是不信「嘴上叮嘱」，直接在项目里配一份确定性的 .agents/hooks.json 安全钩子：在 PreToolUse 阶段拦截所有命令执行，一旦检测到 gmail send、sendmail、smtp、twilio、send-dm、send-sms 这类外发动作，在模型大脑之外直接硬拦截并返回 exit 2。不管模型上下文有多长、有没有走神，都不可能越权发出一封未经确认的真实消息。

最后，再把这套流程挂进 Antigravity 的每周定时任务里（开启「每次复用同一会话」以便记住历史扫描过的 placeId、避免重复打扰），每周一早上 8 点自动把新筛选出的优质线索、配套短片、重做预览站和外联草稿全部备好，停下来等你人工一眼拍板。

七、总结与配套资料

整支 17 分钟视频里搭出来的虽然只是一套基础示范系统，但背后的工程骨架完全可以平移到任何业务，而且同样适用于 Claude Code、Codex 等其他 Agent 工具：

把模型放进完整后厨（T3 Code + 官方 agy），别在网页聊天框里测模型上限

按任务分流模型：规划/日常执行用 Gemini 4 Neon，海量筛选交给 0 输出成本的 gemini-decision-1，视觉审美与方案挑刺大胆跨厂调 Claude

控制上下文噪音：AGENTS.md 压在 50 行以内，详细流程全拆成按需加载的 Skill

安全红线写进确定性 Hook，不要只靠自然语言祈祷模型听话

视频原址与作者整理的完整免费配套文档（含 AGENTS.md、.agents/hooks.json、5 个 SKILL.md 打包下载与全部配置命令）：

原视频：Master 95% of Google Antigravity In 17min

官方配套完整指南：guides.weeklyaiops.com/antigravity

[图片]

原文出处：《Master 95% of Google Antigravity In 17min》
