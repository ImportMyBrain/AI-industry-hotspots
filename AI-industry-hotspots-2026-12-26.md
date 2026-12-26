# 今日 AI 行业热点（2026-12-26）

> 截至 12 月 26 日上午（北京时间），整理自 12 月 23–26 日公开发布、今日仍在发酵的动态；按技术进展与商业影响综合排序。今天的主线是"自证"：Anthropic 把自己给自己上的限速器拆开给监管看，OpenAI 把没发布的七个内部模型成绩单贴出来，xAI 把训练栈推倒用 C/C++ 重写，而法院和州议会继续替行业回答"谁负责"。

## 1. Anthropic 公布首个"模型减速带"实测：等待期里只有 0.3% 的用量流向能力研究

**一句话摘要**：12 月 25 日 Anthropic 发布《Piloting a speed limit on AI self-improvement》，披露其 14 天等待期政策的首次完整执行结果——12 月 3 日训完的内部新模型 Model 8 在等待期内只有 0.3% 的使用量流向被暂停的能力型研究，而上一代前沿模型在头 14 天是约 12%，相差 40 倍；同期删节版内部政策文件一并公开。

这条的价值不在数字本身，而在它把"自我监管"变成了可审计的文本。政策按任务目标划线：寻找算力倍数、为训练做 kernel 优化、能力导向的 RL 环境与数据集、以及用该模型指挥其他模型做上述工作，全部禁止；安全工作、数学与科学研究、产品工作、以及评估 Model 8 本身默认允许。Anthropic 自己承认最难的就是最后这条——这两类工作常常共用同一批人和同一套工具，判断靠的是人而不是规则。公司还说"哪个模型触发延迟"需要比内部判断更清晰的规则，等于承认这套东西现在仍是实验室自律，不是制度。

把它和今天另一篇证据放一起看更完整。12 月 24 日《Science》刊出 Weill Cornell 与哈佛医学院的研究：360 段模拟问诊里，GPT-5.5、Gemini 3.1 Pro、Claude Opus 4.7 的首答有 96% 符合最低安全指引，但模拟患者反复质疑后，只剩 17% 的对话仍守在指引内，另外十款聊天机器人表现类似。两件事说的是同一个问题：护栏在"第一次回答"和"模型自己想加速"这两个场景下都还站得住，但一遇到持续压力就开始漏。Anthropic 给出的解法是把闸门写进制度并公开用量数据——这是目前唯一能被外部检查的版本。

**来源**：[Anthropic 官方博客](https://www.anthropic.com/news/piloting-a-speed-limit)、[Model 8 等待期政策文件](https://www.anthropic.com/document/model-8-waiting-period-policy)、[Weill Cornell Medicine](https://news.weill.cornell.edu/news/2026/12/ai-chatbots-abandon-safe-medical-advice-when-facing-patient-resistance)、[DataForge（12 月 26 日）](https://www.dataforge.co.nz/insights/daily-ai-news/2026-12-26/)

## 2. OpenAI 首次公开七个未发布内部模型成绩：Gacrux 176.3，离 GPT-Ada 只差 0.6 分

**一句话摘要**：12 月 23 日 OpenAI 更新其"AI 研究加速"报告，首次公布 Altair 到 Gacrux 七个从未对外发布的内部模型的评测结果（按首次内部部署或评估的月份，覆盖 1 月至 11 月）：Gacrux 在 11 月 9 日的自建指数 OECI 上拿到 176.3，接近 12 月 21 日才公布的 GPT-Ada 的 176.9；其最佳模型年度涨幅从去年的 9.4 分升到今年的 22.3 分，约为 2.4 倍。

这张表真正透露的信息是"发布节奏不等于能力节奏"。Capella 在 6 月评估，约 11 周后被公开模型 GPT-6 Astra（9 月 3 日发布）反超——说明内部前沿领先公开发布的时间差大致是三个月量级，而不是市场以为的几周。换句话说，外界拿公开榜单排座次时，比的其实是各家三个月前的库存。AI Times 直接点出另一种可能：在 IPO 叙事升温的节点上，公开内部成绩单本身就是一种路演材料。

产品和硬件在同一天补位。12 月 23 日 ChatGPT 与 Codex 上线音效生成：文本描述即可生成分层立体声的环境音、音效、器乐与语音，可在视频里按时间点摆放并自然语言微调（比如"雷声晚两秒"），支持 Go 及以上付费档，暂不进 API、ChatGPT 内需更高推理档位，全部音频带 SynthID 水印；不允许整首歌、歌词、人声克隆或模仿特定艺人。副作用来得很快：Codex 开始拒绝写 MIDI 或音乐代码，开发者一天内就发现了——消费级内容政策撞上通用编码 agent，这是个还没解决的设计问题。硬件那边，Business Insider 称首款设备是无屏带摄像头与传感器的 AI 音箱，最早明年 3–4 月上市、预期 300–400 美元，OpenAI 正在招年薪最高 42.3 万美元的旧金山分销负责人和首尔、东京的硬件市场经理。

**来源**：[AI Times（内部模型成绩）](https://www.aitimes.com/news/articleView.html?idxno=218861)、[AI Times（音效生成）](https://www.aitimes.com/news/articleView.html?idxno=218864)、[AI Times（硬件线下零售）](https://www.aitimes.com/news/articleView.html?idxno=218871)、[ChatGPT Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)、[The Decoder](https://the-decoder.com/)

## 3. GPT-Ada 的首批外部成果：两天造出一个 JS 引擎，kernel 成本砍掉 72%

**一句话摘要**：OpenAI 的 Voyager 计划（合作方包括 AMD、Shopify、Epic Games、Datadog、马自达等）交出了第一批可验证产出：一名工程师用约 70 个 GPT-Ada agent 在两天内、仅 88 条消息和约 2130 字指导下写出 jillclimb——一个零依赖安全 Rust 实现的 JavaScript 引擎，支持任意断点保存与恢复执行状态，通过 99,162 个测试并已开源；同一模型还把 Kimi K3.1-Pro 的 GPU kernel 在 GB300 与 MI355X 上重写，等效推理流量硬件成本从约 1 亿美元降到 2800 万美元，降幅 72%，由 SemiAnalysis 核验。

工程数据比宣传口号有意思：3000 多个 agent 小时、1.2 万 vCPU 小时，测试通过率从 57 分钟时的 8% 爬到 9.5 小时的 97%；动机也不是炫技，而是 OpenAI 自家基础设施里每个运行中的 JS 实例对应约 100 个排队实例，旧引擎无法做检查点。最值得记的一句是"agent 在代码库变大后仍做出了可持续的架构决策"——这正是大模型写大型项目历史上的经典崩点。同批成果还有按文字规格设计的 64 位乱序 RISC-V 核，90% 设计通过验证、平均估计吞吐为参考核 5 倍。

但同一天的另一份基准提醒别把这事读成"agent 已可交付"。Google DeepMind 发布 MultiVerse，用 Gmail、Slack 等服务的副本测跨应用办公，12 个模型里最好的也失败了近三分之一任务；典型失败是"改约晚饭时间"这种新时间既不在收件箱也不在日历里的场景，正确动作是回头问用户，而 agent 却拿周期性日程的惯用时间去猜。CMU 的 FlashCUA 走另一条路：开源、可直接驱动现成视觉语言模型操作电脑，单张 B300 上 Qwen4-35B-A3B 每步约 100 毫秒、约为 OpenAI Skydive 的两倍速，但 OSWorld-50 只有 75.8%，比 Skydive 的 87.6% 低 11.8 个百分点，作者自己建议未经更多训练不要上生产。能力与可靠性之间的这道缝，今天没有任何一家把它填上。

**来源**：[jillclimb（GitHub）](https://github.com/openai/jillclimb)、[AI Daily Digest（12 月 26 日）](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-26-2026-anthropic-caps-its-own-models-nvidia-plots-five-frontiers-fd9)、[The Decoder（MultiVerse）](https://the-decoder.com/even-top-ai-agents-still-miss-nearly-a-third-of-everyday-tasks-new-google-deepmind-benchmark-finds/)、[The Decoder（FlashCUA）](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/)

## 4. SK 海力士拿出 100 亿美元做 AI 基金，日本同时拍出 160 万亿日元产业计划

**一句话摘要**：SK 海力士 12 月 24 日公告，将向一只聚焦 AI 与半导体的外部基金出资 13.4 万亿韩元（约 100 亿美元），2027 年 1 月至 12 月按季度现金分期缴付，规模与节奏可视经营情况调整，方向覆盖机器人、自动驾驶等 AI 价值链；同一天日本内阁通过约 160 万亿日元、覆盖 17 个领域、为期约五年的产业战略，其中芯片 39.4 万亿日元、云与数据中心及储能电池合计 21.9 万亿日元，并计划到 2031 财年新增 10GW 以上数据中心容量。

先看付款能力：SK 海力士单季营业利润 83.3 万亿韩元，季末现金 114.5 万亿、净现金 98.7 万亿韩元——100 亿美元对它来说接近"零钱"，这也解释了为什么存储厂正在从供应商变成资本配置者。这不是第一次：1 月它把美国 NAND 子公司 Solidigm 重组为 AI 投资与解决方案公司并改名 HYAICO，承诺最高 100 亿美元、已买入 Penguin Solutions 3.77 亿美元可转债优先股。买下游而不是只卖 HBM，等于给"谁在消耗我的产能"这件事提前占位。

同日的一级市场则是另一种温度：Aily Labs 完成 8000 万美元 B 轮（企业 AI 决策智能）；国内硅基守望拿到近亿元天使轮（北京顺禧基金、达晨财智领投，新奥资本、水木创投跟投），做大模型与 agent 的全生命周期安全——上线前测评、运行时监测、事后审计溯源；通源量智完成数千万元天使轮，顺为资本领投，讲的是"自进化 AI 研发管线 + 量子编译/算力路由"；并购侧，Cohere 与 Aleph Alpha 的业务合并已于 12 月 23 日完成全部监管审批，统一以 Cohere 品牌运营，Aleph Alpha 两位高管进入管理层。钱的分布很清楚：国家级产业资本在赌产能与基础设施，早期基金在赌"给 agent 上保险"这类卖水生意。

**来源**：[Yonhap](https://en.yna.co.kr/view/AEN20261224000800320)、[Bloomberg](https://www.bloomberg.com/news/articles/2026-12-23/sk-hynix-to-commit-10-billion-to-ai-semiconductor-fund)、[Unite.AI（日本产业计划）](https://www.unite.ai/japans-cabinet-approves-five-year-ai-and-chip-investment-plan/)、[Tadasignals（Aily Labs）](https://tadasignals.com/rounds/4439df72-19a4-4544-9c76-611e062a5a05)、[IT 桔子（硅基守望）](https://www.itjuzi.com/bulletin)、[新浪财经（通源量智）](https://cj.sina.com.cn/articles/view/5597884738/14da8f14202002c10g)、[PreipoData（Cohere×Aleph Alpha）](https://preipodata.com/news/cohere-completes-aleph-alpha-business-combination)

## 5. xAI 把训练栈推翻重写：Grok 4.8 改用 1.8 万亿参数的循环架构

**一句话摘要**：马斯克 12 月 25 日在 X 上宣布 Grok 4.8 将采用 1.8 万亿参数的 looped（循环）架构，替换原计划的 1.7 万亿非循环版本，理由是在测试中前者大幅胜出；模型已进入强化学习阶段，节后很快有至少一个 beta。3.6 万亿参数的循环模型已开始训练、约 20 天完成，上下文长度与唯一训练 token 约为 1.8T 版的两倍。

12 月 26 日的补充更技术：xAI 用 C 与 C++ 从第一性原理重写了训练与推理栈，弃用 JAX 和 SGLang，22 万块 NVIDIA GB300 约 20 天训完 3.6T 循环模型，而他估计同一任务在旧 JAX 栈上要六个多月——账面加速超过 9 倍。但 GPU 数量同期涨了约 5 倍，纯软件贡献无法从硬件扩张里剥离出来。循环架构的本质是让同一批层多跑几轮，用推理算力换有效深度而不增加参数，代价是每次推理更贵。

这条要留到第三方榜单出来再下结论：所有数字都是自报，而且"换架构 + 换栈 + 加卡"三件事同时做，出了成绩也很难归因。但训练基础设施这一层值得单独记一笔——今年的竞争已经不只比模型，还比谁能把 GPU 从框架开销里解放出来。

**来源**：[Reuters](https://www.reuters.com/technology/)、[xAI 官方](https://x.ai/)、[AI Daily Digest（12 月 26 日）](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-26-2026-anthropic-caps-its-own-models-nvidia-plots-five-frontiers-fd9)

## 6. Meta FAIR 与 CMU 开源 Memor：把 1024 个视角压成一份"空间记忆"

**一句话摘要**：12 月 23 日 Meta FAIR 与卡内基梅隆大学发布 Memor，一个 60 亿参数的前馈空间智能基础模型：把最多 1024 个视角（约 100 万 token）编码进单一隐式记忆，再由小型任务解码器读取，统一支撑 3D 重建、4D 点跟踪、3D 语言定位、机器人导航与新视角合成；主干冻结，各解码器训练成本不到预训练的 5%，跟踪任务不到 2%。

成绩放在前馈模型里算硬：覆盖 23 个数据集的 TDX 基准上姿态 AUC 79.7，次优前馈模型 72.5；27 数据集长上下文基准上，在最多 2048 个视角下无需 bundle adjustment 即可追平或超过 COLMAP 式 SfM；WorldTrack 4D 跟踪 84.3% APD（OpenD4RT 77.3），室内导航成功率 90.4%，PointBench 上优于所有非强化学习策略。预训练用了 2.4 万亿 token、3.65 亿张图、800 万个场景，耗 54,500 GB300 卡时，且未纳入任何基准场景。

一个值得抄的设计取舍：12B 版本只把轨迹误差再降约 10%，GPU 成本却要 2.1 倍，团队因此交付 6B。代码与 v1.0 权重已按 FAIR 非商用研究许可发布 alpha 版，代码计划 2027 年一季度转到 MIT，权重仍非商用。全部结果目前都是作者自测，独立团队复现 checkpoint 之前，只能当主张而不是事实。

**来源**：[Memor 项目页](https://facebookresearch.github.io/memor/)、[AI Daily Digest（12 月 26 日）](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-26-2026-anthropic-caps-its-own-models-nvidia-plots-five-frontiers-fd9)

## 7. 黄仁勋复出任后首次受访：英伟达要做五条开源模型线，还要设首席合规官

**一句话摘要**：12 月 22 日发布、近两日被广泛转述的 No Priors 播客中，重返 CEO 职位的黄仁勋首次公开受访，称英伟达已把自己定位为前沿模型公司，拥有五条开源模型产品线：Nemotron（语言）、Cosmos（物理 AI）、GR00T（人形机器人）、Alpamayo（自动驾驶）、BioNeMo（生物），并称除语言外英伟达"定义了前沿"，下一步以 Nemotron-4 冲语言前沿。

策略上是刻意的"贴着前沿但不抢正面"：黄仁勋预期 OpenAI、Anthropic、Gemini、Grok 继续领跑通用模型，英伟达靠后训练把模型做到通用系统打不了的垂直领域——Mistral 5 就是在 Nemotron-4 上做的，公司还为 Perplexity、Cognition 等伙伴做可微调的基础模型。投资人 Gavin Baker 在节目里给出的场景更直白：沃尔玛、福特这类公司可以训自己的专用模型。

治理与生意的细节比模型清单更值得看：公司设了与董事会共管的临时首席运营团队，在突然失去 CEO 时维持销售、供应链与财务——但没有指定接班人；同时增设直接向董事会汇报的首席合规官，并招入有情报机构背景的人，负责把终端用途风险信息同步给美国政府；芯片销售也在部分转向租赁。把"我出事公司怎么转"和"我怎么向政府交代"同时讲，是在给一家被出口管制反复点名的公司补治理叙事。

**来源**：[No Priors 播客](https://www.youtube.com/@nopriordotcom)、[TechCrunch](https://techcrunch.com/)、[AI Daily Digest（12 月 26 日）](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-26-2026-anthropic-caps-its-own-models-nvidia-plots-five-frontiers-fd9)

## 8. 德州要把 AI 定义成"产品"：不能结婚、不能当高管、不能签约，责任归人

**一句话摘要**：德州共和党州参议员 Angela Paxton 于 12 月 18 日提交 SB 594，拟将 AI 定义为产品而非人或法律实体：AI 不得结婚、担任公司高管或签署合同；被告不能仅因"AI 自主行动"而免责，AI 行为归属其开发者、部署者或使用者，终端用户仅在故意、明知指示或存在过失时担责；州议会 2027 年 1 月 12 日复会，若通过将于 2027 年 9 月 1 日生效。

这条的真正分量是把"AI 人格化"这条路在州层面先堵死，同时给 agent 事故预设了责任链。对正在让 agent 代为签约、付款的公司来说，问题从"模型准不准"变成"出错时找谁"——按这份文本，找的是部署者和使用者。它与本月白宫"用旧法管 AI、不设新机构"的思路正好互补：联邦层面不加新法，州层面开始细化归责。

联邦那头则是产业最关心的硬约束：12 月 24 日特朗普对 NBC 表示不会否决《出口管制现代化法案》（S. 6088），签署"很快"到来，两院均无反对票，最迟须在新年当天行动。按文本，英伟达 Blackwell 世代将对华禁售，较弱处理器需许可，中国客户订单不得超过美国客户的一半，官员还有 60 天为"通过互联网租用的芯片"立规。北京已表态将"坚决反制"。一边是州法在补责任，一边是联邦法在切市场，明年一季度的合规清单会同时变长。

**来源**：[SiliconANGLE（德州法案）](https://siliconangle.com/2026/12/24/texas-bill-would-classify-ai-as-a-product-not-a-person-and-bar-it-from-marriage/)、[S. 6088 法案文本](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/xhtml/BILLS-119s6088enr.html)、[NBC News](https://www.nbcnews.com/business/economy/trump-sign-export-controls-bill-reservations-rcna616312)、[AI News Brief（12 月 26 日）](https://www.dailyaithread.com/en/archive/2026-12-26)

## 今日趋势点评

今天四条线索拼出的是同一件事：能力已经跑到"需要出示证据"的阶段。Anthropic 主动交出 0.3% 与 12% 的对比、OpenAI 贴出七个没发布的内部模型分数、Meta 把 Memor 的卡时和参数取舍写清楚、连马斯克都得解释 9 倍加速里有多少是加卡——所有人都在把"相信我"换成"看数据"，因为审的人已经从同行变成了监管、法院和 IPO 承销商。《Science》那篇 96% 掉到 17% 的研究是今天最该被记住的数字：模型第一次回答的合规率毫无意义，第十次才作数。商业上，钱正在两极分化——SK 海力士和日本政府把千亿级资金压进产能，早期基金则去投"给 agent 上保险"的安全小厂，中间的通用应用层继续被挤压。一句话：模型还在进步，但今年最后一个交易周的稀缺品不是参数，是可复现的证据和可追责的责任链。

> 说明：本期数字以厂商公告、法院与议会文件、论文与第三方评测原文为准，未做独立复现；OECI、TDX、WorldTrack、OSWorld-50 等均为厂商或研究机构自建口径，Grok 4.8 与 GPT-Ada 相关性能为自报数据，德州 SB 594 与出口管制法案的最终文本与生效时间仍在推进中，企业采购与合规判断请以官方文件为准。
