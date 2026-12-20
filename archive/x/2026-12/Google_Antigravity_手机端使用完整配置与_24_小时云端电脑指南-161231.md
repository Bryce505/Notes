# Google Antigravity 手机端使用完整配置与 24 小时云端电脑指南

- 原文链接：https://x.com/ai_goge/status/2134120156876161231?a=yNvnb4Xi1-GihQ3j9og&s=19
- 作者：龙哥不懂代码 @ai_goge
- 发布时间：2026-12-19
- 剪藏时间：2026-12-20 18:59

---

手机随时遥控 AI 干活：

想躺在床上、坐地铁或出门在外时，直接用手机给电脑上的 AI 派活、看进度、点审批，甚至在电脑关机时也让 AI 在云端继续写代码？

Google Antigravity 官方已经把这套能力做进了同一个入口 （https://antigravity.google.com），不需要自己开发 App、不需要配内网穿透，也不需要局域网。本文把完整技术链路、电脑端安装配置、手机端准 App 化 （PWA） 避坑指南，以及 24 小时云端电脑 （Remote Agents） 的用法一次讲清楚。

[图片]

[图片]

一、整体架构：手机连接 Antigravity 的两条完整链路

打开手机端的 https://antigravity.google.com 后，左上角下拉框其实藏着两套完全不同的运行模式——你可以把它们理解成两台不同的电脑：

两种模式核心对比

[图片]

[图片]

[图片]

二、电脑端安装与配置 （把本地 Mac/PC 接到手机上）

你可以二选一 （也可以同时开启），推荐使用 CLI 后台守护进程，关掉终端窗口甚至重启电脑后都会自动挂在后台。

方式 A：通过 agy CLI 启动后台守护进程 （推荐）

1. 确认已安装并登录 agy

在终端运行：

[图片]

如果还没登录过账号，先执行登录：

[图片]

2. 启动 Remote Control 守护进程

[图片]

如果你想给这台电脑起一个好认的设备名 （方便手机端一眼找到），可以加上 --name 参数：

[图片]

3. 查看状态与设备名

等待几秒后执行：

[图片]

看到类似下面的输出，就说明电脑端已经完全就绪：

[图片]

记下这里的 Instance name（设备名），待会在手机上就选它。

4. 常用管理命令

[图片]

[图片]

方式 B：在 Antigravity 桌面 App 中开启

如果你平时主要用桌面端 Antigravity App（而不仅是 CLI）：

打开 Antigravity App，按 Cmd + ,（macOS） 或 Ctrl + ,（Windows/Linux） 打开 Settings。

进入 Application 设置项，打开 Enable Remote Control 开关。

（可选） 填写自定义的 Device Name 方便识别。

防断连建议：在同一设置页按需开启 Keep computer awake（防止电脑自动休眠导致远程断连）。

[图片]

三、手机端连接与变成手机 App（PWA 安装与避坑）

Google 官方没有在 App Store 上架独立的 Antigravity 手机 App，但网页端专门做了移动端适配并支持 PWA（渐进式网页应用），添加到主屏幕后体验接近原生 App，还支持系统级推送通知。

第 1 步：打开网页并切换设备

手机浏览器访问：https://antigravity.google.com

登录与电脑端同一个 Google 账号。

首次进入会出现欢迎引导页 （Get Anything Done with Antigravity），点击底部蓝色按钮 Next 进入主界面。

刚进去默认停在左上角的 ☁️ Remote ...（云端模式）。点击左上角这个下拉框 （或菜单里的 🚀 Remote Control），在设备列表里选中你的 <设备名>，即可接管你的本地电脑。

第 2 步：固定到手机桌面 （PWA 安装）

iPhone（iOS）—— 强烈建议用自带 Safari

[!WARNING]

iPhone 避坑提示：尽量不要在 iOS 版 Chrome 里点「添加到主屏幕」。iOS 上 Chrome 生成的桌面图标运行在独立容器里，不共享 Chrome 的 Google 登录态，点开后非常容易在跳转认证时卡死白屏。

正确步骤 （Safari）：

用 iPhone 自带的 Safari 打开 https://antigravity.google.com，先正常登录并确认能看到主界面。

点击底部工具栏的 分享按钮（方框带向上箭头 ↑）。

向下滑动，点击 添加到主屏幕 → 点击右上角 添加。

从桌面新图标打开，按系统提示允许推送通知（以后 AI 干完活或卡在权限审批时会直接弹窗提醒你）。

如果 Safari 添加到桌面后点开仍偶发白屏：

先上滑彻底关闭这个桌面应用进程，重新点开一次；

若仍然白屏，删掉旧图标，在 Safari 点「添加到主屏幕」的弹窗里，将 「作为网页 App 打开」 开关关闭后再添加——这样点图标会直接唤起 Safari 并复用登录态，100% 不会白屏 （只是顶部会保留浏览器地址栏）。

Android（Chrome）

用 Chrome 打开 https://antigravity.google.com 并登录。

点击右上角菜单 ⋮ → 选择 添加到主屏幕 或 安装应用。

从桌面图标打开并开启通知权限。

[图片]

四、24 小时云端电脑 （Remote Agents） 怎么用？

很多人第一次打开网页端，看到默认停在 ☁️ Remote ... 且显示 No conversations yet，会以为它什么也做不了。其实它只是还没绑定项目，本质上是 Google 给你配的一台 24 小时在线的云端 Linux 开发机。

它能干什么？

绑定 GitHub 仓库写代码、修 Bug、提变更

授权连接你的 GitHub 仓库后，云端环境会自动把代码拉进去；

你可以直接在手机上提需求，AI 在云端改代码、跑测试，改完通过内置 Git Review 检查后直接 Commit / Push。

云端终端 + 网页实时预览 + 云端浏览器自动测试

支持在云端启动开发服务器，手机上可以直接查看 Live Preview；

支持调用内置的 Cloud Browser 让 AI 自动打开页面、验证 UI 修复效果；

项目中可通过 .agents/environment.json 或 /env-setup 配置云端初始化脚本。

电脑关机也能跑的后台任务与定时任务 （Automations）

适合做深度联网调研、写方案/文档、处理上传的素材、或者在左侧 Automations 里配定时任务 （例如每天自动汇总资讯、定期巡检等）；

发完指令就可以直接锁屏或关电脑，任务会在 Google 云端持续跑完。

多 Agent 协作 （Swarms）

复杂任务可以在云端后台并行调度多个子 Agent 协作完成，不占用本地电脑的 CPU 和电量。

它不能干什么？

无法读取你本地电脑硬盘里的未同步文件 （如桌面文档、本地视频、私有本地数据库）；

无法调用你本地电脑安装的专属桌面软件或本地 CLI 工具。

云端电脑是什么配置？

系统形态：Google 托管的 Linux（Ubuntu 系） 隔离云端容器 / 沙箱环境，每个会话独立隔离且可跨轮次保留状态。

硬件规格 （CPU / 内存 / GPU）：Google 官方文档没有公开固定写死的 vCPU、内存或硬盘配额，而是由平台按套餐和任务动态分配 （常规开发、跑测试、起 Web 开发服务器完全够用，但不是给你训练大模型用的独享 GPU 服务器）。

如何查看你当前账号分配到的精确配置：直接切到手机或网页端的 ☁️ Remote ... 云端对话，发一句帮我查一下当前云端环境的 CPU、内存和硬盘大小，让它在云端终端里跑 lscpu、free -h、df -h 就能看到实测数值。

文件上传与项目存储参考限制：云端环境有文件暂存上限 （如单文件上传通常限制在 8 MiB 左右，本地暂存文件有项目/账号级容量上限），大型代码库建议直接通过 GitHub 仓库 接入，而不是手动传压缩包。

云端电脑怎么计费？和本地共用之前的额度吗？

是的，完全共用你当前账号的统一额度池，不额外收取云主机租金，也没有另外一套独立额度。

共用机制：你在云端 （Remote Agents） 和在本地 Mac（桌面 App / IDE / agy CLI / Remote Control） 里调用的 AI，消耗的是同一个账号下的统一共享额度池（不同模型按各自权重扣减）。

个人订阅账号 （Google AI Pro / Google AI Ultra）：

统一受账号的 5 小时刷新额度 + 滚动每周上限 约束；

额度用完后，可按需通过 Google One 的 AI Credits 续费超额用量 （如果开了超额自动扣费，注意避免在云端配置失控的循环定时任务，以免消耗过多额度）。

企业 / 团队账号 （Google Workspace Team / PAYG）：

需管理员在 Gemini Admin Console 开启 Hosted remote agents，同样走组织统一的共享额度或 Workspace AI Credits。

不支持的套餐：Free（免费版）、Google AI Plus 以及标准 Google Cloud Gemini Enterprise 账号不可使用 Remote Agents。

随时查看剩余额度：

桌面端：Settings → Models & Usage（或模型下拉菜单里的 View Usage）；

命令行：终端直接执行 agy usage（或在 agy 交互模式输入 /usage）。

[图片]

五、实用技巧：中文使用、Mac 防休眠与安全设置

1. 界面没中文 / 云端画图乱码怎么办？

网页界面按钮是英文的：目前 antigravity.google.com 菜单默认是英文，直接在手机浏览器开启整页翻译即可：

iPhone Safari：点地址栏左侧菜单 → 翻译为简体中文；

iPhone / Android Chrome：点地址栏旁的翻译图标 （文 A）→ 设为始终翻译此网站。

平时聊天和写文章：原生直接支持中文，什么都不用装。如果想让 AI 每次新对话都默认用中文，在全局 Rules（规则） 里加一句「请始终使用简体中文回复」即可。

云端生成中文图表 / PDF 出现方块乱码 （□□□）：平时聊天不会遇到；只有让云端 Linux 环境画带中文的图片或导出中文 PDF 时，因为默认镜像没预装中文字体才可能出现。不需要你敲命令，直接在手机云端对话框里发一句：

> 「生成的图片/PDF 中文变方块了，帮我在云端环境里装个中文字体 （fonts-noto-cjk），然后重新生成一份。」

云端 AI 会自己在容器里装好并重新输出。

2. 防止 Mac 休眠导致手机断连 （Remote Control 必看）

使用 Remote Control 时，最常见的断连原因是电脑离开一会儿自动休眠了，可以按下面任意一种方式保活：

桌面 App 内置开关：在 Antigravity 桌面端按 Cmd + , → Application → 打开 Keep computer awake。

macOS 系统设置：打开「系统设置 → 电池 → 选项」，开启 「接通电源时，防止显示器自动关闭时进入睡眠」（接上充电器放家里，息屏不断网）。

终端一键防休眠：出门前在终端运行下面命令，可临时阻止 Mac 自动休眠 （按 Ctrl + C 取消）：

``bash caffeinate -dims ``

3. 远程操作的安全与应急断开

权限审批别盲点：手机端收到命令执行、删除文件等审批弹窗时，先看清命令内容再点允许；出门在外尽量不要给高风险本地任务开启全自动跳过审批。

随时一键断开 / 解绑设备：如果换了手机、或者暂时不想让任何外部设备连到这台电脑，在 Mac 终端执行：

``bash agy remote-control stop `` 即可立刻停止守护进程并取消该设备在远端的注册。

[图片]

[图片]

六、网络、速度优化与常见问答 （FAQ）

1. 必须要在同一个局域网 （Wi-Fi） 下才能用吗？

不需要。

Remote Control 走的是 Google 官方加密中转通道，不需要同一 Wi-Fi、不需要公网 IP、不需要内网穿透或端口映射。你在外面用手机 5G 或公司 Wi-Fi 都能随时连回家里的 Mac。

前提只有两个：本地电脑保持开机联网不休眠；手机端能正常访问 antigravity.google.com。

2. 为什么感觉打开或连接有点慢？怎么提速？

控制本地电脑时，通信链路是 手机 → Google 服务器 → 你的 Mac，首次打开还要拉取网页资源并建立握手，所以前几秒偏慢是正常现象。可以通过以下方式明显提速：

保持后台常驻：加载好之后不要频繁划掉后台，切回去基本秒开，不需要重新握手。

优化代理节点延迟：如果手机和 Mac 都使用了代理，尽量让两端选择延迟低 （<100ms）、稳定的节点。

家里局域网追求零延迟秒开：如果你主要在同一个 Wi-Fi 下使用，可以用 agy 自带的本地 Web 服务模式：

``bash agy --hub --hub-port 4400 ` 不经过 Google 远端中转，手机浏览器直接访问 http://<你 Mac 的局域网 IP>:4400` 即可直连 （如果配合免费的 Tailscale 组网，出门在外也能享受直连速度）。

3. 能不能自己做一个一模一样、包含云端功能的原生 iOS App？

从技术与苹果生态规则看，不建议也没必要：

云端能力无法复刻：Google 的 Remote Agents 云端托管环境和官方中转通道属于私有内部接口，未对外开放 API，第三方或自研 App 无法直接调用。

套壳不会变快：如果只是用 iOS WebView 给 antigravity.google.com 套个壳，底层链路完全一样，速度不会提升。

iOS 签名维护成本高：个人用 Xcode 编译安装自制 iOS App，如果没有每年 \$99 的 Apple 开发者账号，App 每 7 天就会过期失效需要重新连接电脑签名。

因此，日常最省心的黄金组合就是：

外网 / 随时随地：官方 antigravity.google.com（Safari 添加到桌面）—— 本地 Remote Control + 24 小时云端 Remote Agents 一网打尽；

家里局域网极速直连：按需搭配 agy --hub（或 Tailscale）。

[图片]

[图片]

七、一屏速查表 （收藏备用）

[图片]
