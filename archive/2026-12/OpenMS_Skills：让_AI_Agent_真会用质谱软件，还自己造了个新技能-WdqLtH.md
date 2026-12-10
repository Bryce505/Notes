# OpenMS Skills：让 AI Agent 真会用质谱软件，还自己造了个新技能

- 原文链接：https://mp.weixin.qq.com/s/WdqLtHY2n3gDmQdTJga1kQ
- 公众号：质谱人mzlab
- 发布时间：2026-12-10
- 剪藏时间：2026-12-10 10:30

---

论文题目（英文）：OpenMS Skills enables agentic AI for mass spectrometry data analysis

作者：Jiayi Li、Jiaqing Li、Joshua Charkow；通讯作者：Hannes Röst（多伦多大学 Donnelly 细胞与生物分子研究中心）

期刊名称：bioRxiv（预印本，未经过同行评审）

DOI：10.64898/2026.12.07.772098

发表时间：2026 年 12 月 9 日发布

OpenMS Skills：让 AI Agent 真的会用质谱软件，而不是只会写脚本

这篇文章解决了什么问题

大语言模型 Agent 在生物医学领域的应用已经有很多展示——Biomni、CellVoyager、Voyager 都能规划分析、写代码、执行、看结果再调整。但把这种能力落到质谱数据处理上，有一个非常具体的障碍： 质谱软件的工具链太多、参数太杂、依赖太绕。

一个真实的 LC-MS/MS 分析流程可能是这样的：RAW 转 mzML、搜库鉴定、特征检测、保留时间对齐、跨运行特征连接、蛋白定量。每一步背后都有一批工具可选，每个工具都有几十个参数，参数选错了不报错但结果不对。即便是一个有经验的博士生，配一套新流程也要花几天。

Röst 组（多伦多大学，OpenMS 与 OpenSWATH 的核心开发者团队）提出的 OpenMS Skills 想解决的就是这件事：把 OpenMS 的使用知识打包成 158 个可复用的"技能"，让 AI Agent 能在自然语言指令下正确配置和运行这些工具。

三个层次的能力，对应三个层级的评估：

第一层，执行已有方法 ：在 OpenMS 的 151 个 TOPP 工具上测试。有工具级 skill 时， 总耗时降低 45.6%、token 消耗降低 53.8% ，且工具级成功率保持 100%（451/453 vs 452/453，几乎无差别）。

第二层，解释实验信号 ：用 OpenLipid 技能跑一个多步脂质组学流程， 100 次独立运行全部通过验证 ，且结果与原研究的数据准备阶段一致。中位耗时 14.74 分钟/次。

第三层，开发新方法 ：Agent 自己开发了 ChatMRM ——一个针对 MRM 靶向蛋白质组的峰选择技能。在 5% 经验 FDR 下， 正确识别了 230 个手工注释肽段中的 224 个（97.4%） ，对照组 DeepMRM 是 223 个（97.0%）。

一句话贡献： OpenMS Skills 证明了"agent-native 接口"比"让 Agent 从零写脚本"高效得多——把领域知识显式打包成技能，既省时间省 token，又能让 Agent 开发出可复用的新方法。

引言逻辑：为什么需要 agent-native 接口

先描述现状：工具齐备，但串联成本高

作者先肯定现有生态：ProteoWizard MSConvert 做格式转换、Spectronaut/DIA-NN/OpenSWATH 做 DIA 蛋白组、MS-DIAL 做代谢组和脂质组的 DDA/DIA、Skyline 做色谱图可视化和人工检查、OpenMS 提供现成工作流 + 模块化 TOPP 工具 + 核心库。

但紧接着指出： 每个实验，研究者仍然需要自己选方法、配参数、连接相邻分析步骤、评估结果可靠性。 而为新的实验设计或采集策略调整现有方法、开发新方法，需要相当的时间和计算专业能力。这是典型的"工具都有了，但组装成本高"的局面。

再引入可能：Agent + 技能

作者回顾了 agent 的发展：Biomni、CellVoyager 展示了 AI agent 能规划分析、写执行代码、用结果指导后续步骤；agent harness 提供执行环境；可复用技能让 agent 获得特定任务的可执行程序。Voyager 更进一步展示了 agent 能开发自己的技能并在后续任务中复用。

在质谱领域，他们自己此前的工作 ChatDIA 和 OpenLipid 已经证明 LLM 能解释蛋白组和脂质组的实验信号。这些进展共同指向一个方向： 为质谱分析做一个 agent-native 接口，让 agent 能用已有软件、能解释实验信号、能开发可复用方法。

最后立论：三个层级，四个验证

OpenMS Skills 由 5 个顶层技能和 153 个工具级子技能构成（摘要口径为 158 个可复用技能），打包成 OpenAI Codex 这类 agent harness 的插件。四个验证任务分别是：TOPP 工具基准、OpenLipid 100 次重复运行、ChatMRM 开发与评估、非标定量蛋白组流程构建。

技术方案：五个顶层技能撑起三个层级

五个顶层技能的分工

openms-install ：OpenMS 的安装、验证与维护。

openms-topp ：指导 agent 选择、配置、运行 OpenMS TOPP 命令行工具。 它包含 153 个工具级子技能，对应 OpenMS 源码中声明的每个 TOPP 命令行工具，一一对应。

ChatDIA ：靶向 DIA 蛋白组。

OpenLipid ：靶向 DIA 脂质组。

ChatMRM ：MRM/SRM 数据分析（这个是 agent 自己后来开发的）。

这个设计里最关键的是 openms-topp 的 153 个子技能。 它不是把 OpenMS 文档整体丢给 agent 检索，而是每个工具一份专用说明。 从后面的基准测试看，这个"细粒度打包"正是效率提升的来源。

三个层级的能力边界

第一层（执行已有方法）依赖 openms-topp：agent 在技能指引下查阅文档和源码、理解算法原理、通过 OpenMS 库访问、把 TOPP 命令行工具组合成工作流。

第二层（解释信号）依赖 ChatDIA/OpenLipid/ChatMRM：agent 用 LLM 解释实测信号并做出基于数据的分析判断。

第三层（开发新方法）依赖 agent 的自主设计能力：根据分析问题，在现有 OpenMS 组件上构建或从零实现新算法，然后打包成可复用技能。

这个三层划分是本文的核心概念框架 ，也是评估设计的组织逻辑——每一层配一个专门的实验来验证。

第一层评估：TOPP 基准——技能带来了什么

实验设计

用 OpenMS v3.6.0 的官方测试，覆盖 153 个 TOPP 工具中的 151 个（FeatureLinkerWNet 在安装包中不可用，OpenMSInfo 没有对应的官方测试）。测试计划在执行前根据各环境可用依赖确定。

Agent 配置是 GPT-6 Luna、high reasoning effort、通过 OpenAI Codex SDK v0.163.0。每个工具用同一份 prompt：定位资源、运行指定测试、保存 CTest 报告。 每个工具在每种条件下做三次独立重复 （有/无 openms-topp 技能），每次重复允许最多三次尝试（每次在新会话中），首次通过即停止。

判定标准很严格：一次尝试通过，要求 CTest 报告覆盖全部指定测试且记录零失败零错误。一个工具在该条件下至少一次重复通过，才算成功。

结果：成功率不变，效率大幅提升

成功率的对比几乎没差别： 有技能时 451/453 次重复通过；无技能时 452/453 次通过。 在工具层面，两种条件下都是每个工具至少有一次重复通过。

效率和消耗才是差别所在：

这个结果的含义值得细想。 成功率没有变化说明 agent 本来就能把工具跑起来 ——它不缺执行能力。缺的是"怎么配"的知识：参数该给什么、依赖顺序是什么、常见坑在哪。技能补的正是这一块，所以省下的是反复试错的时间和来回查阅文档的 token。

45.6% 的时间节省和 53.8% 的 token 节省，对批量处理场景意义明显。如果一个实验室需要跑几十个工具的测试或配置，这个差距会累积成可观的实际成本。

第二层评估：OpenLipid 100 次重复——可重复性

这是 agent 落地最容易被质疑的一点

LLM 有随机性，agent 的执行路径更不确定。所以"agent 能不能稳定地做同一件事"是绕不过去的问题。作者用一个 100 次重复的实验正面回答。

实验设置

数据是 NIST SRM 1950 人血浆的公开脂质组数据，来自 RIKEN DROPMet 仓库（DM0050），SCIEX ZenoTOF 7600 采集。正负离子模式各用 5 个 SWATH-DIA 文件，每个文件覆盖不同的前体 m/z 范围。输入数据还包括 MS-DIAL v5.1.230414 对六个血浆 DDA 运行的比对结果中的脂质鉴定。

100 次独立运行，每次都在全新的 agent 会话中 ，同样的输入数据和任务 prompt，同样用 GPT-6 Luna + high reasoning + Codex SDK v0.163.0。每次运行里，agent 用 OpenLipid 技能构建 assay library、从 DIA 数据提取 XIC、为每个脂质目标准备三个独立的 LLM 请求做峰选择。

验证覆盖五个方面：输入覆盖度（对照预期 DIA 文件清单）、assay library、XIC、LLM-ready 输入、LLM 请求结构与设置。比对基准是原 OpenLipid 研究数据准备阶段的对应产物，允许浮点精度和舍入带来的微小数值差异。

结果：全部通过

100 次运行全部通过五个方面的验证。 每次运行产生 1,038 个 LLM 请求，对应 346 个脂质目标。

资源消耗的中位数：墙钟时间 14.74 分钟 （四分位距 12.73–19.27 分钟）；每次运行输入 token 423 万 、输出 token 32,468 、推理 token 18,241 （推理 token 计入输出）。

值得注意的两点

第一， 100% 的通过率是"数据准备阶段"的通过率，不是最终峰选择准确率的通过率。 作者表述很准确："agent 可靠地执行了多步脂质组学工作流，并 可重复地准备了用于下游峰选择的输入 "。峰选择本身是 LLM 的判断，不在这个验证范围内。这个区分很重要——它说明技能的确定性来自流程编排，而不是来自 LLM 判断的确定性。

第二， 423 万输入 token/次运行是个不小的开销。 100 次运行就是 4.23 亿输入 token。这个量级在评估可重复性时合理，但如果要日常使用，需要考虑是否每一步都需要 agent 参与——有些步骤（比如 XIC 提取）可能是纯确定性代码，用不着 agent 反复推理。

第三层评估：ChatMRM——Agent 自己开发了一个技能

这是全文最有意思的部分

前两个评估都是"用现成技能"。第三个评估是让 agent 自己造一个新技能出来。

任务：为 SRM/MRM 靶向蛋白质组数据开发一个技能。数据是公开的上皮性卵巢癌生物标志物研究（MassIVE MSV000084048），聚焦样品元数据中标记为 Dataset 2 的运行。随附的 transition list 指定了 78 个肽段靶标的轻标和重标 transition。

Agent 参考 OpenLipid、ChatDIA 和 OpenMS Skills，检查了该数据集的一个 MRM 运行，然后开发出 ChatMRM： 用 transition list 准备 XIC，用 LLM 选择并给候选峰组打分。

评估在三个随机选取的运行上进行，都与开发用的运行不同。每个轻标或重标肽段靶标在三个独立 LLM 重复中分别分析，预测用 OpenLipid 里那套多数投票集成合并。

人工注释了 234 个轻标和 234 个重标肽段靶标的峰存在性与保留时间边界。 判定标准：候选与人工注释的保留时间区间交并比（IoU）至少 0.50 才算匹配。

结果：与 DeepMRM 打平

在 5% 或更低经验 FDR 下：

（230 是 234 个轻标靶标中有手工注释峰的数量。）

两种方法都为全部 234 个靶标接受了候选，达到完全覆盖时的经验 FDR 分别是 4.27% （ChatMRM）和 4.70% （DeepMRM）。

702 个 ChatMRM 的 LLM 请求（轻标肽段 XIC 分析）中，中位输入/输出/推理 token 分别是 5,324 / 1,439 / 972 。

这个结果的分量在哪

97.4% vs 97.0% —— 从数字上看只是打平，甚至不能说是"超越"。但这件事的意义不在数字：

DeepMRM 是一个专门为这个任务设计、由人开发的深度学习方法。ChatMRM 是一个 agent 看了数据和几个已有技能之后，自己搭出来的流程，而且用的是通用 LLM 做峰选择。 两者在同一个基准上打平，说明 agent 具备为新分析问题快速构建可用方法的能力。

而且 ChatMRM 有一个 DeepMRM 没有的优势： LLM 的判断可以用自然语言追问。 作者明确指出这一点——研究者可以直接问"哪些色谱特征支持你选这个峰"，从而审查证据。DeepMRM 给出一个分数，你说不清它为什么这么打。这对需要人工复核的靶向定量流程是实实在在的价值。

第四层评估：非标定量蛋白组——Agent 能不能从原始数据走到生物学结论

实验设计：三种引导程度

数据是 PRIDE PXD001385 的公开 DDA 蛋白组数据（Q Exactive Plus 采集），12 个运行，四个大肠杆菌酶解物掺入水平（3、7.5、10、15 ng）各三个技术重复，背景是恒定 200 ng HeLa 酶解物。

这里的设计很巧妙：同一个数据集，三种不同引导程度，看 agent 的自主决策能力到什么程度。

"Paper provided" ：agent 用原论文和方法补充材料指导分析。

"No paper" ：agent 根据实验设计和分析目标自己选工具、组装工作流。

"Specified tool" ：给 agent 和 "No paper" 一样的研究信息，但指定使用 OpenMS ProteomicsLFQ 工具。

作为对照，先让 agent 从该研究发表的蛋白丰度表（用 Genedata Expressionist v8.2.4 处理）复现已发表结果。Agent 重算出的 5 倍、2 倍、1.5 倍对比的中位倍数变化分别是 5.38、1.99、1.62 ，四个技术重复的中位变异系数也与发表值在报告精度内一致。

三条路线的具体选择

三条路线在起点上一致：都用 ThermoRawFileParser v1.4.5 把 RAW 转 mzML，都用 Comet v2026.01.1 通过 OpenMS CometAdapter 做肽段鉴定。

分歧在特征检测和后续处理：

"Paper provided" ：按发表方法选了 FeatureFinderMultiplex 做 MS1 特征检测。

"No paper" ：agent 自己做了一次预实验分析后，选了 FeatureFinderMetabo 的肽段模式 。

"Specified tool" ：直接跑 OpenMS 集成的 ProteomicsLFQ 工作流，一次搞定特征检测、保留时间对齐、跨运行特征连接、蛋白定量。

前两条路线都用 MapRTTransformer 做保留时间变换、FeatureLinkerUnlabeledQT 做跨运行特征连接；"No paper" 那条还多用了 MapAlignerIdentification 找对齐锚点。

结果：倍数变化恢复得不错，但覆盖度有代价

对照预期的 5、2、1.5 倍掺入比例：

两个较小的对比（2 倍、1.5 倍）上，三条 agent 路线和发表分析的中位估计都接近预期。

但 "No paper" 的准确是有代价的 ：它的覆盖度更低——每个掺入水平上三个技术重复都能定量的 E. coli 蛋白组数量，比其他 agent 工作流少。当限制在相同蛋白组和技术重复上比较时，各工作流的倍数变化估计更接近。

差异丰度分析检测到了预期的 E. coli 蛋白丰度上升，人蛋白的倍数变化集中在 1 附近。

这组结果的真实含义

"Specified tool" 那条给出 2.98 而不是 5，是最值得注意的失败。 这不是 agent 的错——它忠实地跑了被指定的 ProteomicsLFQ，问题在于这个集成工作流在这个特定数据集上的表现不如手工组装的流程。 这说明"用现成的一体化工作流"和"针对数据特点组装工具链"之间存在实质差异，而 agent 在 "No paper" 条件下恰恰找到了更适合的组装方式。

反过来，"Paper provided" 给出 6.20（高估），说明严格照论文方法做也不一定最优——论文方法是为原研究的分析目标优化的，未必适配这里的评估口径。

"No paper" 的 5.23 最接近真值，但覆盖度最低 ，这提醒我们：单一指标（倍数变化准确度）不足以评价工作流质量，覆盖度和准确度之间存在权衡。作者的处理很诚实，把这个权衡明确写出来了。

讨论：agent-native 接口的真正价值

技能补的是"程序性知识"

作者对 TOPP 基准的效率提升给了一个解释： 工具级指令为配置和运行工具提供了起点 。这是"程序性知识"（procedural knowledge）——不是"这个工具能做什么"的陈述性知识，而是"这个工具该怎么配、按什么顺序跑、哪里容易出错"的操作知识。

这个区分很有解释力。LLM 读过 OpenMS 文档，知道每个工具的功能；但它不知道在特定版本、特定依赖环境下，某个工具的实际调用序列和参数陷阱。技能把后者显式化了，所以省下的是试错成本。

控制权的粒度是设计要点

作者强调 agent-native 接口让研究者能控制"指定多少"。可以在需要跨研究一致性的环节规定方法，把其他决策（比如针对特定数据集怎么组合工具）交给 agent。合适的引导程度取决于目标——从应用既定流程，到探索现有方法如何回答新问题。

非标蛋白组那个基准正是这个观点的实证：同一个数据集，三种引导程度产生了三个不同的工作流，都对同一个定量参照做了评估。 这提供了一个评估"不同引导程度"的通用范式。

可复用技能形成正反馈

最后作者提出了一个我认为最有长期价值的点： 在一个研究里开发的方法，打包成技能后可以被别人评估、修改、复用。 ChatMRM 就是例子——它基于 OpenLipid 和 ChatDIA 开发，开发完又成为可复用的起点。

如果这个模式成立，质谱方法学的传播方式会变化：以前是发论文 + 放代码（代码往往跑不起来），以后可能是发论文 + 放技能（agent 能直接调用）。这个差别在工程上是实质性的。

该谨慎看待的地方

这篇是预印本，而且有几个点需要留意。

第一，模型版本是"GPT-6 Luna"和"GPT-6.2 Sol"，通过 OpenAI Codex SDK 调用。 这意味着结果高度依赖特定模型和特定 harness 版本。换模型、换 harness，45.6% 和 53.8% 这两个数字很可能变化。技能的收益本质上取决于"模型自身知识缺多少"——如果未来模型对 OpenMS 的了解更充分，技能的相对收益会下降；反之如果工具链更复杂，收益会上升。

第二，TOPP 基准的成功率在两种条件下几乎一样（451/453 vs 452/453）。 这个结果说明 agent 的执行能力本来就不是瓶颈，但也意味着"技能提升了可靠性"这个说法不成立——技能提升的是效率，不是正确性。作者自己也没过度声称，表述是"maintaining tool-level running success rate of 100%"，措辞准确。

第三，OpenLipid 那 100 次重复验证的是"数据准备产物一致"，不是"最终生物学结论一致"。 峰选择的准确率、脂质定量的准确性都不在验证范围内。这个边界要说清楚，否则容易误读为"agent 做脂质组学结果可重复"。

第四，ChatMRM 与 DeepMRM 的对比只有 230 个靶标，且只在一个数据集上。 97.4% vs 97.0% 的差距在统计上不显著（差 1 个靶标）。更准确的表述是"性能相当"，作者用的正是 "performing comparably"，这个措辞是对的。

第五，token 开销要算清楚。 OpenLipid 单次 423 万输入 token、100 次就是 4.23 亿；ChatMRM 702 个请求每个约 5,324 输入 token。如果按商用 API 计价，日常使用的成本需要评估。省下的 45.6% 时间和 53.8% token 是相对于"无技能"的基线，但基线本身的开销并不小。

第六，非标蛋白组只有 12 个运行、4 个掺入水平、1 个数据集。 三条工作流的表现差异（5.23 / 6.20 / 2.98）虽然方向明确，但样本量小，不宜过度推广"agent 自主组装优于指定工具"这个结论。更稳妥的理解是：在这个特定数据集上，agent 的自主选择碰巧更合适，这个现象值得在更多数据集上验证。

对质谱科服的实际意义

几点可以直接借鉴的判断。

第一，"把工具知识打包成技能"这件事的门槛比想象中低，收益比想象中大。 不需要训练模型、不需要改算法，只要把每个工具的正确用法、参数建议、常见坑写成结构化文档，agent 的执行效率就能提升近一半。我们自己实验室如果有一套固定的分析流程（比如 DIA-NN + 自建脚本的定量流程），完全可以照这个思路打包成内部技能。

第二，技能的粒度很重要。 OpenMS Skills 是"每个 TOPP 工具一个子技能"（153 个），而不是"整个 OpenMS 一个大技能"。这个粒度让 agent 在需要时精确加载对应知识，而不是被海量无关信息淹没。设计自己的技能库时应该学这一点。

第三，agent 自主组装工作流可能优于强制指定一体化工具。 那个 "Specified tool" 给出 2.98 而 "No paper" 给出 5.23 的结果虽然只有一个数据集支撑，但提示了一个真实风险： 一体化工作流为了通用性做了妥协，针对具体数据集可能不如定制组装。 如果我们的流程里大量依赖某个一体化工具，值得在关键数据集上做一次对照。

第四，"准确但覆盖低"这个权衡要盯住。 "No paper" 的倍数变化最准，但覆盖的蛋白组最少。在实际交付里，覆盖度往往比倍数变化的精度更影响客户满意度——少定量几百个蛋白，比倍数变化从 5.2 偏到 5.4 严重得多。用 agent 自主设计流程时，必须显式约束覆盖度下限。

第五，ChatMRM 那个"可追问"的特性值得关注。 靶向定量流程里，人工复核是不可省略的一步。传统工具给一个分数，agent 方案能给出"哪些色谱特征支持这个判断"的解释。这个能力对客户沟通和内部质控都有直接价值——不是替代人工复核，而是让复核更高效。

第六，这是预印本，且强依赖特定模型和 harness 版本。 方法和评估设计写得算扎实（重复次数、判定标准、验证维度都交代了），但结论的时效性受模型迭代影响大。作为方向性判断可以采信，作为固定技术选型还需要等正式发表和更多独立验证。

参考文献要点

Pfeuffer, J. et al. OpenMS 3 enables reproducible analysis of large-scale mass spectrometry data. *Nat. Methods* 21, 365–367 (2024). —— OpenMS 当前版本

Kohlbacher, O. et al. TOPP—the OpenMS proteomics pipeline. *Bioinformatics* 23, e191–e197 (2007). —— TOPP 工具集

Li, J., Charkow, J., Gao, M., Li, J. & Röst, H. ChatDIA: A zero-shot large language model workflow for targeted analysis of data-independent acquisition mass spectrometry data. *bioRxiv* (2026). —— 同一组的 DIA 蛋白组 LLM 工作流

Li, J. & Röst, H. OpenLipid: a large language model workflow for targeted analysis of DIA mass spectrometry data in lipidomics. *bioRxiv* (2026). —— 同一组的脂质组 LLM 工作流

Park, J. et al. Targeted proteomics data interpretation with DeepMRM. *Cell Rep. Methods* 3, 100521 (2023). —— 主要对比方法

Huang, K. et al. Autonomous biomedical research with an artificial intelligence agent. *Science* eadz4351 (2026). —— Biomni

Alber, S. et al. CellVoyager: AI CompBio agent generates new insights by autonomously analyzing biological data. *Nat. Methods* 23, 749–759 (2026). —— CellVoyager

Wang, G. et al. Voyager: An open-ended embodied agent with large language models. *arXiv* 2305.16291 (2023). —— agent 自主开发并复用技能的先行工作

Ning, X. et al. Code as agent harness. *arXiv* 2605.18747 (2026). —— agent harness 概念

Shalit, T. et al. MS1-based label-free proteomics using a quadrupole orbitrap mass spectrometer. *J. Proteome Res.* 14, 1979–1986 (2015). —— 非标定量基准数据集来源（PXD001385）

Hüttenhain, R. et al. A targeted mass spectrometry strategy for developing proteomic biomarkers: A case study of epithelial ovarian cancer. *Mol. Cell. Proteomics* 18, 1836–1850 (2019). —— MRM 数据来源
