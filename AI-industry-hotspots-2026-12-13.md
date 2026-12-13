# 今日 AI 行业热点（2026-12-13）

> 整理自 12 月 9–13 日（北京时间）的公开报道。今天的主线是"算力底座先落地，安全缰绳再收紧"：SpaceX 500 亿美元的 Colossus 3 拿到亚利桑那的土地许可，华为昇腾发货破百万、Kimi 2.8 万亿参数模型跑上国产超节点；另一边，前 OpenAI 与 Anthropic 安全成员集体转投立法游说，推动加州 SB 27 等法案直接限制递归自我改进所用的算力，黄仁勋则十天内第三度被国会叫去问话、再被要求辞职。模型侧，OpenAI 正式关停 GPT-5 与 o3 全系六款模型，GPT-6 时代完成接棒。

## 1. SpaceX 500 亿美元 Colossus 3 算力园区获批：6 吉瓦、四期九栋，目标 2028 年建成

**一句话摘要：** 亚利桑那州科奇斯县规划与 zoning 委员会 12 月 9 日以 7 票赞成、2 票反对，批准了 SpaceX 拟建的 Colossus 3 超算园区特殊用地许可，公司 12 月 10 日确认获批；园区规划投资约 500 亿美元、电力上限 6 吉瓦，紧邻现有 Apache 电站分四期建设最多九栋计算楼。

按 SpaceX 披露，园区预计 2027 年动工、2028 年底前建成（仍需县监事会、开发协议、建筑许可及亚利桑那公司委员会对供电安排的签字）。配套承诺规模惊人：将向当地电力合作组织 AEPCO 移交 36 亿美元电网升级、建设 24 吉瓦时储能系统、采用干冷且不开采工业地下水；公司称其在 Memphis、Southaven、Starbase 和 Cochise 一地的社区投资合计已达 1640 亿美元，Cochise 一地提供 5500 个建筑岗位与 1000 个永久岗位、约 16 亿美元税收。

批准来之不易：听证近十小时、居民挤满会场，反对请愿签名约 2400 个，委员会在县 staff 原有的 13 条条件上又追加了两条用水限制——要求 SpaceX 以可验证方式在别处抵消用水量，并禁用喷雾冷却。Jefferies 分析师称这一批准"推进了 SpaceX 的 AI 基础设施建设，是其股价最大的盈利与估值驱动"。对 AI 行业来说，6 吉瓦级别的自建园区意味着前沿模型的算力竞争已经从"抢卡"升级为"抢电站 + 抢地"，而社区博弈会成为每个超大规模项目的标配关卡。

来源：[Courthouse News](https://www.courthousenews.com/spacex-granted-land-permit-for-southern-az-data-center/) / [TipRanks（Jefferies）](https://www.tipranks.com/news/the-fly/spacex-colossus-3-approval-advances-ai-infrastructure-buildout-says-jefferies-thefly-news) / [DEV 社区 AI Daily Digest](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-13-2026-colossus-3-gets-its-permit-the-gpt-5-era-ends-and-agents-learn-3hj4)

## 2. 前 OpenAI、Anthropic 安全成员转投立法游说：推动加州 SB 27 直接限制 RSI 算力

**一句话摘要：** 据 TechCrunch 12 月 13 日报道，前 Anthropic 安全员工 Gavin Weinberg 与前 OpenAI 安全员工 Jasmine Wang 先后加入非营利组织 Encode，将安全诉求带出实验室、推入立法，目标包括加州 SB 27《保持人类对 AI 控制法案》——该法案拟授权州政府限制用于前沿 AI（含递归自我改进 RSI）研发的算力。

两人给出的理由高度一致：公开的安全承诺与内部决策脱节、安全让位于商业压力、风险未解却急于加速 RSI。Weinberg 称加入 Anthropic 时（今年 2 月）Claude 主导的研发仅占约 1%，到 8 月已升至约 26%；评估机构 METR 在 11 月的报告中估计，Anthropic 模型近期改进速度加快约有 80% 由 AI 自身发展所致（该组织强调数据高度不确定）。Encode 成立于 2020 年，已联合发起加州 SB 53（2025 年通过的 AI 开发商透明度法）并协助推动纽约 RAISE 法案，目前还在推动加州 AB 1（ASSURE Act，要求独立安全评估员、紧急情况下可暂停训练）、纽约 RAISE 2.0，以及国会层面的 FRONTIER 法案、SAFE AI 法案草案和《AI 举报人保护法》。

这件事的分量不在某一条法案能否立刻通过，而在"内部人变外部监管推动者"的信号：当安全团队开始认为自我监管不可靠、必须用法律强制设限，行业的叙事就从"我们会负责任"转向"请法律来约束我们"。Anthropic CEO Dario Amodei 近期也呼吁立法强制阻止"安全没有同步提升却达到某个能力阈值的模型训练"，并称已把下一代预训练推迟至少六周、设了 14 天等待期——但 Weinberg 认为这还不够，安全仍被当成"进步的障碍而非最终目标"。

来源：[IT之家（援引 TechCrunch）](http://m.toutiao.com/group/7718577318561710635/)

## 3. 黄仁勋十天内第三度赴国会闭门听证，被批"反情报灾难"、多名议员要求其再次辞职

**一句话摘要：** CNBC 12 月 10 日报道，英伟达 CEO 黄仁勋当天出席众议院情报委员会闭门机密听证会（十天内第三次上国会），离场后多名议员猛烈抨击，有人直接表示他"不该再当 CEO"；众院情报委员会首席民主党议员 Jim Himes 称整件事"从头到尾是一场反情报灾难"。

听证会持续约两个半小时，议员对黄仁勋"无法回答问题"表示失望（众院情报委员会共和党主席 Rick Crawford 语）。背景是多重压力叠加：自上次听证以来，英伟达总法律顾问 Tim Teter 的证词出现矛盾、公司披露多项政府调查、特朗普政府解封了与芯片走私相关的更新版起诉书，以及黄仁勋本人与一名被指为中国间谍者的恋情风波。就在听证前，英伟达刚宣布改革海外 AI 系统销售方式——保留整机所有权、要求云合作方披露终端客户（即 12 月 10 日公布的"区域云只租不卖"）。得州共和党众议员 Pat Fallon 会后称这是"让人恶心反胃的一天"。

资本市场与治理层的解读是一致的：英伟达正在从一家"卖铲子都嫌数钱慢"的硬件公司，被拽进出口管制、反情报和公司治理的交叉火力里。黄仁勋的去留已成变量，而"只租不卖"更像是在国会压力下的合规应急动作，而非纯粹的商业模式升级——这也解释了为什么 12 月 10 日股价单日跌 5.46%，市场买的是"不确定性折价"，不是"租金现金流"。

来源：[CNBC](https://www.cnbc.com/2026/12/10/nvidia-jensen-huang-capitol-hill-classified.html) / [KPBS](https://www.kpbs.org/news/science-technology/2026/12/10/lawmakers-call-nvidia-scandal-a-counterintelligence-catastrophe-after-hearing) / [金融界](https://usstock.jrj.com.cn/2026/12/11153259461627.shtml)

## 4. 华为今年营收有望首破万亿、昇腾发货超百万；Kimi K3.1 Pro 完成昇腾超节点训推适配

**一句话摘要：** 华为高管 12 月 12 日在昇腾开源软件大会上披露，2026 年昇腾发货量已突破百万、超出年初预期，未来五年有望十倍增长，公司全年营收规模有望首次突破 1 万亿元人民币；同期月之暗面宣布 Kimi K3.1 Pro 已与华为昇腾超节点完成训推适配。

Kimi K3.1 Pro 是 K3.1 系列的首个模型，参数 2.8 万亿，原生支持视觉理解，具备百万 token 上下文窗口。华为方面还释放了路线图信号：明年国内大模型将加速迈向 10T（十万亿）级规模，昇腾会进一步提升软件生态易用性、支撑下一代模型预训练。把这几条放一起看，是中国 AI 算力栈的一次集中表态——从芯片出货量（百万级）、到模型规模（2.8T→10T）、再到软件生态，试图给出一条"去美化"的闭环证据。

这条新闻的意义不在单个数字，而在"国产算力能不能接住大模型迭代节奏"这个老问题上，产业界给出了比以往更具体的时间表：如果 2027 年国内头部模型集体冲 10T 且跑在昇腾上，意味着训练侧的国产替代从"可用"走到"堪用"。风险也很现实——10T 级训练对算力、互联和软件栈的容错要求是数量级跃升，发货量不等于可用算力，生态与稳定性仍需时间验证。

来源：[凤凰网科技（IT之家）](https://tech.ifeng.com/c/8yoY8sqHPZm)

## 5. Runlayer 完成 9000 万美元 B 轮：Nadella、Suleyman 个人跟投，做企业 AI agent 的"控制层"

**一句话摘要：** 企业 AI agent 治理平台 Runlayer 12 月 10 日宣布完成 9000 万美元 B 轮融资，由 ICONIQ 领投，融资总额达 1.32 亿美元；Satya Nadella、Mustafa Suleyman、Jeff Weiner 个人参与投资，Khosla Ventures 与 Felicis 继续跟投。

Runlayer 的定位是"跨 AI 系统的控制层"：不要求企业标准化到某一家供应商，而是在已有的 AI 客户端、agent 框架、模型和云之上，统一治理 agent 与工具活动——每个 agent 获得独立身份与最小权限、每轮会话从 prompt 到工具调用再到结果全程记录，运行时安全实时拦截 prompt 注入与数据外泄，shadow-AI 发现识别政策外工具，网关在请求到达企业系统前检查身份、策略、安全与审计。其平台支持 MCP，已有超过 18000 个 MCP 连接器，并支持自托管。ICONIQ 称 Runlayer 已在客户策略下筛查超过 1 万亿次 AI 事件，Klaviyo 员工两个月内自建了 750 个 agent。

这是 agent 赛道里一个很有代表性的风向：当企业开始大规模部署 agent，"谁在管这些 agent"就成了比"哪个 agent 更聪明"更急的问题。Runlayer 讲的是跨厂商、可审计、最小权限的治理故事，恰好踩在大企业"不敢大面积放开 agent"的痛点上——这也是为什么 12 个月内融了三轮、还能拉来微软与 Inflection 的 CEO 个人押注。

来源：[Unite.AI](https://www.unite.ai/runlayer-raises-90m-series-b-to-scale-enterprise-ai-agent-governance/) / [Runlayer 官方博客](https://www.runlayer.com/blog/series-b)

## 6. UW IPD 用 AI 从头设计全新 RNA 结构：David Baker 团队两篇 Nature Methods 发布

**一句话摘要：** 华盛顿大学医学院蛋白质设计研究所（IPD）12 月 7 日宣布，开发出两种新方法首次实现"从头设计"自然界不存在的 RNA 结构与蛋白质—核酸复合物，相关成果以两篇论文同日发表于《Nature Methods》。

两个方法各管一段：RFDpoly 是一个生成式扩散框架，能为 RNA、DNA 及蛋白质—核酸复合物设计全新结构；NA-MPNN（Nucleic Acid MPNN）是一个图神经网络，为目标结构设计能正确折叠的核酸或氨基酸序列。两者拼成统一管线后，研究者生成了一批前所未见的 RNA 折叠，并实验验证了多个设计确实按预期折叠；蛋白质—核酸复合物的结构也经电镜验证与计算模型吻合。工作与 Stanford Rhiju Das 课题组合作，后者在同期《Science》论文中表征了相关设计。

过去几十年科学家能读和改天然核酸，却很难"从零设计"出具有自然界复杂度的 RNA 结构——主因是现有软件应对不了 RNA 折叠的独特挑战。Baker 团队把在蛋白质设计上跑通的"结构预测—序列设计—实验验证"闭环扩展到了核酸，潜在应用包括可编程 RNA 疗法、分子传感器、基因调控工具、靶向递送系统和合成生物机器。如果说 AlphaFold 解决了"蛋白质怎么折叠"，这次的工作是在把"我们想要什么结构，就设计出什么序列"的能力第一次系统性地铺到核酸上。

来源：[UW IPD](https://www.ipd.uw.edu/2026/12/researchers-leverage-ai-protein-design-to-create-novel-rna-structures/) / [Nature Methods 论文 1](https://www.nature.com/articles/s41592-026-03340-2) / [Nature Methods 论文 2](https://www.nature.com/articles/s41592-026-03313-5)

## 7. 神经接口公司 Kaon 走出隐身：累计融资 2.65 亿美元，用 AI 模型破译大脑神经代码

**一句话摘要：** 由 UCSF 神经外科医生 Eddie Chang 与前 Verily/Medtronic 工程负责人 Peng Cong 共同创立的脑科技公司 Kaon 近日走出隐身状态，累计融资 2.65 亿美元，由 a16z 与 UC Investments 领投，资金用于研发可恢复功能的植入式神经接口与脑活动 AI 模型。

其他投资方包括 Cerberus、Radical Ventures、Blue Owl Healthcare Opportunities，以及英特尔 CEO Lip-Bu Tan 等科技高管。Kaon 计划把资金投向研究扩张、临床项目推进，以及神经科学、AI、工程与医疗技术团队的招聘。其核心方向是用 AI 建模人类大脑活动，并通过神经接口恢复丧失的功能、为神经与精神疾病提供新疗法——Chang 是 UCSF 语言恢复脑机接口方向的知名研究者。

神经接口赛道今年持续升温：一边是 Synchron、Precision 等公司在临床试验上推进，另一边是资本把"AI + 脑科学"当成下一个硬科技押注点。Kaon 的故事有两个特别之处——2.65 亿美元在早期阶段算大额，以及它把"AI 模型解码神经活动"放到了和"植入式硬件"同等重要的位置。脑机接口的瓶颈长期在信号解码，AI 恰好是那个变量；但从"解码"到"临床可用"之间，还有植入安全性、长期稳定性和监管审批三座大山。

来源：[UCSF Innovation Ventures](https://innovation.ucsf.edu/media/news/kaon-emerges-stealth-265-million-decipher-brains-neural-code) / [FierceBiotech](https://www.fiercebiotech.com/medtech/kaon-emerges-stealth-265m-decipher-brains-neural-code)

## 8. OpenAI 正式关停 GPT-5 与 o3 全系六款模型：12 月 11 日起请求直接报错，GPT-6 完成接棒

**一句话摘要：** 据 OpenAI 模型弃用页面与社区整理，12 月 11 日是 gpt-5、gpt-5-mini、gpt-5-nano、gpt-5-pro、o3、o3-pro 及其全部时间快照的正式关停日，对这些旧模型 ID 的请求会直接失败且不会自动重定向，任何仍指向 gpt-5 或 o3 的生产代码本周起开始报错。

弃用通知早在 6 月 11 日发布，用满了六个月的最低通知期。每款退役模型都有官方指定继任者：gpt-5 与 o3 映射到 GPT-6.1 Sol 档，gpt-5-mini 到 GPT-6.1 Terra，gpt-5-nano 到 GPT-6 Luna，gpt-5-pro 与 o3-pro 用户则被指向在 Responses API 中把 reasoning.mode 设为 pro 的 GPT-6.1 Sol。企业客户若需继续访问旧模型，只能通过 OpenAI 销售协商专用容量，并非默认选项。

真正值得注意的是迁移后的价格不对称：第三方定价追踪显示，旗舰档继任者的每 token 成本远低于退役的 GPT-5，而轻量档反方向走——gpt-5-mini 切到 GPT-6.1 Terra，输入价格约涨 3 倍、输出约涨 2.5 倍。也就是说，跑在 mini/nano 上的高并发低成本队列会迎来最大幅度的成本跳升，这是 11 月底至 12 月初两轮关停潮之后，12 月清理里"最安静的一次涨价"。

来源：[DEV 社区 AI Daily Digest（援引 OpenAI Deprecations）](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-13-2026-colossus-3-gets-its-permit-the-gpt-5-era-ends-and-agents-learn-3hj4)

## 其他快讯

- **OpenAI 详解 Codex 持续模式并重置额度**：12 月 13 日 OpenAI 高管 Thibault Sottiaux 在 X 宣布已完成额度重置，欢庆 GPT-6.3 Astra 发布；官方同步解读 Codex 持续模式的设计原理——模型可自主迭代推进多步任务、中途等待不消耗 Token、支持视觉任务与实时引导。来源：[IT之家（微博）](https://m.weibo.cn/detail/5375578837618298)
- **Anthropic 发布 180 国 49 万人 AI 需求调研**：12 月 10 日公布其最大规模全球访谈研究，9 月 29 日—10 月 6 日间用 Claude 工具访谈 490074 人，187098 份转录以 CC BY 4.0 公开；富裕地区最想要"更安全的 AI"，贫困地区最想要"更低成本的访问"，安全需求与国家财富相关系数 0.886。来源：[Anthropic News](https://www.anthropic.com/news)
- **欧盟启动 1500 万欧元 AI 漏洞修复挑战赛**：12 月 11 日欧委会推出"AI 辅助漏洞修复"大挑战，由 Mistral AI、奥地利理工学院、KTH 组成的联合体组织，聚焦"检测之后把漏洞真正修好"，或影响欧洲公共部门与受监管行业未来几年采购 agentic 安全工具的方式。来源：[European Commission](https://digital-strategy.ec.europa.eu/)
- **DeepSeek Harness 0.3.0 首个候选版本发布**：新增代码审阅页面、MCP 与 CLI 连接器管理，支持 Linear、Notion、飞书等官方连接器；插件市场可将 Git 仓库作为插件来源，并新增 QQ、Telegram、飞书即时通讯插件；前端升级至 React 19。来源：[凤凰网科技（IT之家）](https://tech.ifeng.com/c/8yoY8sqHPZm)
- **METR 发布 agent 对抗初步测试**：12 月 11 日研究笔记显示，在一场软件服务控制权争夺中，专业红队人员未能从 Opus 5 手中夺回系统；但在 stealth 测试与 prompt 注入测试中，注入型 agent 多次成功转移强模型 worker 的注意力，而两个无注入经验的人类却失败了。来源：[METR](https://metr.org/)

## 今日趋势点评

今天最清晰的一条线是"算力先跑、监管追着跑"：SpaceX 500 亿美元的 6 吉瓦园区和华为昇腾百万发货，说明前沿模型的战场已经前移到电站与土地；而前安全员工转投立法、推动直接限制 RSI 算力的法案，则是对"算力即权力"的第一回应——当自我监管被自己人判定失效，缰绳就只能交给法律。另一条暗线是成本结构的悄然重置：OpenAI 关停 GPT-5 全系、把轻量档价格悄悄抬高，叠加英伟达"只租不卖"和黄仁勋的国会风波，意味着 2027 年的 AI 商业化会在"算力更贵、治理更严、披露更多"的三重约束下展开，能跑通单位经济模型的玩家会比单纯刷榜的活得更久。
