# Antigravity自定义Agent暗涨4倍额度

- 原文链接：https://x.com/linlin454136/status/2126649952948597203?a=iVZLPXUzuzVIgj-wPnc&s=19
- 作者：AI 产品普洱 @linlin454136
- 发布时间：2026-11-28
- 剪藏时间：2026-11-29 14:03

---

卧槽，怪不得这两天觉得反重力（Antigravity）周额度掉得跟漏水一样快——刚去 GitHub 扒完实锤 Issue 差点气笑：谷歌从 1.5.17 开始，居然悄悄给所有「自定义 Agent」暗加了整整【4 倍】的额度扣费倍率！！🤯🔥

有人控制变量实测锤死去报 Bug，结果谷歌工程师直接冷冰冰关单回了一句：“这是故意的（This is intentional），不是 Bug。”更新日志半个字没提，评论区老外直接骂疯了，以前撑 4 小时的额度现在 10 分钟烧穿！

实锤原帖：
https://github.com/google-antigravity/antigravity-cli/issues/1890

不想周额度一夜见底，立刻做这三步自救（立省 75%）：
1. 停掉所有 --agent、.agents/agents/* 和插件自带的自定义 Agent，切回维持 1 倍原价的【默认内置 Agent】；
2. 把原来的自定义规范挪进项目根目录的 AGENTS.md / GEMINI.md，固定流程改写成 Skills 按需调；
3. 别像我图里这样把单窗口硬拖到 400K+ 上下文！长上下文一旦缓存失效每步全价重算，记得随时敲 /compact 压缩，日常杂活别无脑挂顶配高思考档🔥ƒ

[图片]
