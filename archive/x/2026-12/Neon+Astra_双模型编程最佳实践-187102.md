# Neon+Astra 双模型编程最佳实践

- 原文链接：https://x.com/fankaishuoai/status/2132725679171187102?a=3vuiqvdqffNYb5hfq_c&s=19
- 作者：范凯说AI @fankaishuoai
- 发布时间：2026-12-15
- 剪藏时间：2026-12-17 08:19

---

Neon + Astra 双模型协作的编程最佳实践来了。

我最近用 Gemini 4 Neon + GPT-6.3 Astra 的组合，密集开发，总共提交了400多次commits，摸索出来的最佳实践：

一，功能和架构设计阶段

 Neon(high) 初稿 -> Astra(high) 审核 -> Neon(high) 定稿

1. Neon 初稿：Neon 非常积极主动而且大局观非常好(超过了 Opus5.5 )，特别适合写初稿。

另外千万别用 Astra 写初稿，非常扣细节，写出来的设计稿又臭又长，没有重点，能把你看吐了。

2. Astra(high) 审核：Neon 会漏很多关键细节，而Astra 较真扣细节，所以让 Astra 审核非常关键，可以堵住绝大多数漏洞。

3. Neon(high) 定稿：Neon 拿到 Astra 的审稿意见自己整合即可。

二，开发和验收阶段

Astra(high) 编码 -> Neon(high) / Astra(xhigh) 两路验收

1. Astra(high) 编码，这里有好几个注意点：

1）Astra 写代码的好处是bug极少，很多时候一遍过，最多返工一两次。Neon 写代码漏洞很多，往往要返工很多次，所以 Astra 写后端代码明显更好。

2）你不能让 Astra 自由发挥，否则写的代码又臭又长，极度膨胀，所以前面 Neon为主的定稿起了关键的约束作用。

3）不要用 Codex，写的代码防御性极强极其臃肿。改用 Pi Agent + Astra，又快又省token，防御性极大改善，相信我，你会感激我的。

4）Astra 写代码没必要 上 xhigh / max，速度太慢，而且会让你代码写的极其臃肿。

2. Neon(high) / Astra(xhigh/max) 两路验收

1）前面 Astra 的代码已经很好，Neon 大多数情况下验收不出什么问题，但是关键的功能和代码重构不能放心 Neon 的验收，要加一路 Astra(xhigh) 验收，还能抓出不少bug。

2）同模型验收你不放心的话，也可以改成 Opus 5.5 验收。不过我实战证明，Astra(high) 写的代码，其实 Opus 5.5 也很少能抓出bug。

3）Astra(xhigh/max) 验收的时候，你切记告诉它：无阻塞bug即放行。不然会没完没了给你抓各种各种无关紧要的边界条件。

如果你想从头到尾一波流，中间不需要人工介入，可以预先设定好角色，例如我在Paseo中设定：

1. 架构师：agy/neon + high
2. 程序员：pi/astra-6.3 astra + high
3. 老法师：pi/astra-6.3 astra + xhigh

先和架构师经过几轮讨论确定feature之后，写这样的提示词如下：

架构师确定设计文档后，拉起程序员只读审核，汇总程序员意见形成设计定稿；
然后开worktree，拉起程序员分阶段开发，每开发完一个阶段，架构师验收一个阶段，如验收失败让程序员改到验收通过为止；
开发阶段全部完成后，架构师全局验收，拉起老法师并行全局验收(验收标准为无阻塞bug即可)，如验收失败让程序员修改，直至全部验收通过。
最后架构师合并，提交、推送、打tag、写release notes，并本地部署发布新版本，清理分支和其他临时产物。
