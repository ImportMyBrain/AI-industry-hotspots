# 今日 AI 行业热点（2026-12-11）

> 整理自 12 月 10–11 日（北京时间）的公开报道。今天的主线是"钱和能力的曲线同时变陡"：DeepSeek 传出 2500 亿美元估值的科创板 IPO 计划，Anthropic 则把自己"自动化 AI 研发"的风险评级从"低"上调到"不确定"。产品侧，Claude Duet 全球开放并直接接上 Stripe 支付，Google 补上专用转录模型；科研侧，OpenAI 和 DeepMind 同日把 cryo-EM 与激酶预测做成了可调用的工具。

## 1. DeepSeek 拟以 2500 亿美元估值冲刺科创板，明年 2 月前递表

**一句话摘要：** 路透社 12 月 10 日独家报道，DeepSeek 计划在 2027 年 2 月 6 日前向上交所递交科创板上市申请，目标估值约 2500 亿美元（约 1.67 万亿元人民币），较 10 月的 900 亿美元涨近三倍。

两名知情人士称，这一估值较今年 6 月首轮融资时的 520 亿美元已翻了近五倍；按当时汇率折算，公司估值规模已接近甚至超过部分老牌互联网巨头。DeepSeek 未对报道置评。

如果成行，这会是全球 AI 行业规模最大的 IPO 之一，也意味着中国大模型公司的估值锚从"一级市场融资"切换到"公开市场定价"。对行业的影响有两层：一是给国内其他模型公司提供了可参照的估值坐标，二是把"开源权重 + 低成本训练"这条路线放到了二级市场的审视之下——投资人会开始追问毛利率、算力采购和客户留存，而不只是榜单分数。

来源：[36氪](https://36kr.com/p/4106428245317505) / [新浪财经](https://finance.sina.com.cn/wm/2026-12-10/doc-inkcsayh6336731.shtml)

## 2. Anthropic 将"自动化 AI 研发"风险评级从"低"上调至"不确定"

**一句话摘要：** Anthropic 更新 8 月风险报告，把 AI 失控的灾难性风险从"极低"上调至"低"，把"用 AI 训练下一代 AI"的风险从"低"上调至"不确定"，理由是模型已能端到端产出可直接上生产的改进方案，而全行业的安全防护挡不住高水平窃取。

公司解释，"不确定"的意思是：已经无法有把握地说风险是低的，但称之为"中等"或"高"又言过其实。措辞的变化背后有两个具体依据——最新的内部模型 Model 7 能力更强；以及没有任何一家前沿实验室的安全措施足以阻止资源充足的攻击者窃取模型权重。

这是头部实验室少见地公开下调自己的安全评级，对行业规范的意义大于技术意义：它把"能力评估"和"安全保障"拆开计量，等于承认现有自愿披露框架下，风险判断本身会随能力变化而漂移。后续如果监管要求企业做周期性风险重估，这份报告大概率会被当作模板引用。

来源：[Anthropic](https://www.anthropic.com/news/risk-report-updates)

## 3. Claude Duet 结束预览、向 150 多个国家开放，Stripe 首日接入支付

**一句话摘要：** Anthropic 把独立工作应用 Claude Duet 从研究预览转为正式可用，覆盖 150 多个国家的 Pro、Max、Ultra、Team 订阅用户，Stripe 同步接入 Link 智能体钱包与 Stripe MCP，让它在会话内直接完成采购和收款。

Claude Duet 支持 iOS、Android、Mac 和 Web，欧洲经济区、英国和瑞士暂未开放，企业版可申请私有测试。它的定位不是聊天窗口，而是一个持续跟踪待办、主动跟进委托事项的"工作搭子"。

真正值得注意的是支付那一步：agent 从"建议你买"变成"替你买"，意味着授权、限额、退款和对账必须由平台层兜住。Stripe 把钱包和 MCP 一起塞进来，实际上是在给 agent 商业铺设一套结算与风控的标准件——这类基础设施谁先占住，谁就掌握了 agent 经济的收费口。

来源：[Claude](https://claude.com/resources/articles/claude-duet-waitlist-lifted) / [Stripe Newsroom](https://stripe.com/newsroom/news/anthropic-and-stripe)

## 4. Google 发布 Gemini Transcribe 1 与 Transcribe Live 1 两款专用转写模型

**一句话摘要：** Google 推出面向语音转文字的 Gemini Transcribe 1 和流式版 Transcribe Live 1，前者单次可处理 8 小时录音、支持 93 种语言，后者覆盖 88 种语言并支持 8kHz 电话音质，非流式词错率从 2.6% 降到 2.2%。

Transcribe 1 提供词级时间戳，15 分钟以内的录音最多可分 8 个说话人，速度比 Gemini 3.5 Transcribe 快约 30%；Live 1 在 Artificial Analysis 的流式评测中词错率 2.6%，在 Voice Arena 的流式词错率与实体准确率两项均排第一。两者每次请求最多可带 1000 个领域词（药名、股票代码、法律条文），用于偏置识别。

这是把"通用大模型兼职做 ASR"改成"专用模型专职做 ASR"。对做客服、会议、面试类产品的团队来说，专用词表加时间戳比多模态炫技实用得多；Pipecat、Agora、LiveKit、Stream 已经在接 Live 1，实时语音链路的替换成本会明显下降。

来源：[Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)

## 5. OpenAI 发布 CryoAnalysisBench：GPT-6.2 Astra 不装专业软件也能解冷冻电镜结构

**一句话摘要：** OpenAI 与 Ligo Biosciences 共建 100 项任务的冷冻电镜基准，GPT-6.2 Astra 在标准 Codex 环境、无网络、无专业软件的条件下，三个标准样本的重建分辨率与已发布结果相差不超过 0.1 Å。

具体成绩是：去铁铁蛋白 1.50 Å、β-半乳糖苷酶 1.76 Å、20S 蛋白酶体 2.03 Å；原子模型构建中超过 80% 的复合物主链与已发布结构吻合（Cα lDDT ≥ 0.85）。Astra 自己写了 GPU 原生的运动校正、分类和精修代码，平均耗时约为使用专业工具的一半。失败案例主要来自早期判断失误，后面一路错下去。

这条新闻的重点不是"AI 又会做结构生物学"，而是"前沿模型能在专业领域自己造工具"。它把 agent 的能力边界从调用现成 API 推到重写工具链，同时也暴露了长任务的老问题——早期分叉点没人复核，后面全盘皆输。做长链路 agent 的团队，值得在关键节点加人工或自动检查点。

来源：[Unite.AI](https://www.unite.ai/openai-benchmarks-gpt-6-2-astra-on-molecular-reconstruction/)

## 6. DeepMind 发布 AlphaFold Kinome：1.5 亿条激酶信号预测免费开放

**一句话摘要：** Google DeepMind 与 EMBL-EBI 联合发布 AlphaFold Kinome，基于 AlphaFold 3 预测"哪个激酶磷酸化哪个蛋白位点"，覆盖人类及五种模式生物，共 1.5 亿余条预测进入 AlphaFold 数据库，非商业研究免费。

人类已知的蛋白磷酸化位点中，超过 95% 不知道由哪个激酶负责，确认一个通常要跑复杂且耗时的湿实验。AlphaFold Kinome 输出带置信度分数的激酶—底物关系预测，并同步提供一个面向 Google Antigravity 的 Science Skill。

值得注意的是交付形态：数据库 + 编码 agent 里的技能包，研究者不用读论文、写脚本，直接在开发环境里调用。和 OpenAI 今天的 cryo-EM 基准放在一起看，两家实验室都在把"AI for science"从论文变成可调用工具，垂直行业产品的机会可能先出现在"数据 + 技能"这一层。

来源：[Google DeepMind](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)

## 7. 英伟达公开 Nemotron 3/3.5 的全部训练数据清单：72 个数据集、33.8 万条 RL 提示

**一句话摘要：** 英伟达发布 Nemotron 3 与 3.5 系列七个模型背后的 72 个 Hugging Face 公开数据集索引，其中 3 Ultra 的 RL 混合数据包含约 33.8 万条提示，整套模型在 Artificial Analysis 开放度指数上拿到 83 分。

数据构成上，3 Nano 与 3 Super 各训练约 25 万亿 token，3 Ultra 约 20 万亿，其中 Nemotron-CC 英文网页语料占 9.1 万亿；SFT 覆盖对话、数学、科学、代码、agent 工具调用、安全和多语言，相当一部分为合成数据。英伟达计划五年投入 260 亿美元，主要用于开放模型研发。

"开放权重"已经不稀奇，"开放数据配方"才是差异点。对准备做领域微调的团队，公开数据能回答"基座见过什么、缺什么"，比单纯拿权重有用；但也要注意各数据集许可证并不统一，商用前得逐张卡片核对。

来源：[Unite.AI](https://www.unite.ai/nvidia-details-72-public-datasets-behind-nemotron-model-training/)

## 8. Nscale 终止 16.5 亿美元收购 Anyscale，转为战略合作

**一句话摘要：** 英国 AI 云公司 Nscale 与 Anyscale 双方同意终止 7 月 30 日宣布的 16.5 亿美元全股票收购，改为合作推出基于 Anyscale 推理栈、跑在 Nscale 基础设施上的服务，并通过 OpenRouter 提供。

据 Bloomberg 报道，交易签署 134 天后告吹，直接原因是英伟达的信用兜底迟迟未落地：Nscale 想借英伟达的信用支持拿到过桥贷款，谈判超期，公司同时推迟了 IPO 并暂停部分数据中心建设。双方强调现有客户合同与支持不受影响。

这笔交易的反转比交易本身更有信息量。过去一年"算力即估值"的逻辑推着数据中心公司大举并购，但一旦上游信用支持不到位、现金流吃紧，最先被砍的就是用股票支付的收购。对 AI 基础设施赛道来说，这是一次提醒：扩张速度最终要受融资结构约束，不是签了 GPU 订单就等于拿到了钱。

来源：[Nscale Press Release](https://www.nscale.com/press-releases/nscale-and-anyscale-end-acquisition-agreement)

## 其他快讯

- **黄仁勋出席美国众议院情报委员会闭门涉密听证会**：发言稿称英伟达将调整部分数据中心客户的合作模式，保留向区域云服务商所供芯片的所有权并定期检查，以回应芯片流向关切。来源：[腾讯新闻（援引路透社）](https://news.qq.com/rain/a/20261211A05JST00)
- **Cloudflare Artifacts 正式可用**：90 天内仓库数增长约 5 倍至 4000 万个，单日新建超 50 万；每个沙箱发放仅限单个仓库的短期令牌，每月签发数亿个。来源：[Cloudflare Blog](https://blog.cloudflare.com/ci-workflows/)
- **GitLab AI 助手被曝提示注入漏洞**：漏洞位于 AI 处理层，随自动更新下发到所有自建实例，攻击者可通过提交信息、合并请求描述注入指令，可能泄露仓库密钥或篡改 CI 配置；GitLab 已确认，建议先限制 AI 助手访问权限。来源：[Tech Bytes](https://blogs.techbytes.app/tech-pulse-daily/2026/december/11/)

## 今日趋势点评

资本和能力两条曲线今天同时在变陡：DeepSeek 传出 2500 亿美元 IPO，说明钱还在向极少数头部集中；Anthropic 把自动化研发风险调到"不确定"，说明头部自己也不敢再打包票。产品侧的落点越来越具体——Claude Duet 接上 Stripe 能替用户付钱，Gemini 把转录做成带词表的专用模型，agent 的商业化正从"能聊"转向"能结算、能接线"。科研侧两家实验室同日把 cryo-EM 和激酶预测包装成"数据库 + 技能"，而 Nscale 并购告吹则提醒，算力扩张的钱并没有想象中好拿。
