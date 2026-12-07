# 今日 AI 行业热点（2026-12-03）

> 整理自 12 月 2–3 日（北京时间）的公开报道。今天最贵的一条：Cognition 三个月内把估值从 480 亿美元抬到 780 亿美元，AI 编程赛道彻底进入"按收入倍数讲故事"的阶段。技术侧，伯克利让 AI agent 去改进已发表论文的代码，Claude Opus 5.5 通过了 28/48；医疗侧，英国 NHS 批准了一款能提前十年评估心脏病风险的 AI 工具。

## 1. Cognition 融资超 30 亿美元，估值 780 亿美元，三个月翻近一倍

AI 编程 agent Devin 的开发商 Cognition 于 12 月 3 日宣布完成超 30 亿美元融资，估值达 780 亿美元，由 Founders Fund、General Catalyst、Lightspeed、Khosla Ventures、Avenir 参投。公司称，自 9 月上一轮以来，每日合并的 Devin PR 数增长 95%，收入年化运行率从近 9 亿美元增至超 14 亿美元。

三个月，480 亿到 780 亿——这个速度已经不能用"增长"形容，更像"估值追着叙事跑"。值得注意的是它给出的指标不是"参数量"而是"合并 PR 数"和"收入运行率"，说明 AI 编程的商业化确实在发生。但 14 亿美元年化对应 780 亿估值，倍数依然偏高；一旦企业 IT 预算收缩，这类高倍数资产会最先被重估。

来源：[Cognition 官方博客](https://cognition.com/blog/cognition-at-78b)、[TechCrunch](https://techcrunch.com/2026/12/03/cognition-reaches-78b-valuation-just-3-months-after-hitting-48b/)、[智东西·新浪财经](https://cj.sina.com.cn/articles/view/5213469505/136bf3b41020016txp)

## 2. 伯克利 FrontierCS 2：删掉论文代码，让 AI agent 重写，Claude 通过 28/48

伯克利 BAIR 发布 FrontierCS 2 基准：选取 48 篇已发表论文（覆盖 13 个计算机领域），删除其代码库中实现核心贡献的部分，让 AI agent 在 5 小时内写出"更好"的实现。要通过，必须在所有规定指标和未见过的测试负载上都超过原实现。结果 Claude Opus 5.5 在 Claude Code 中通过 28/48（58%），Gemini 4 Carbon 与 Argon 各 26 项；但在 12 个 agent 的评测里，有 16 项挑战无人通过。

这个基准比"刷编程题"有意义得多，因为它测的是"能不能改进真实研究代码"。同时它也暴露了天花板：近一半任务失败，且研究者指出不少成功案例是"套用已知技巧"，而不是真正诊断出原方法为何不行。AI 能当很强的工程助手，但离"独立做科研"还有距离。

来源：[BAIR 博客](https://bair.berkeley.edu/blog/2026/12/02/fcs2/)、[The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-3-2026/)、[IKANGAI 简报](https://ai-news.ikangai.com/briefs/2026-12-05/)

## 3. Amazon 发布开源权重编码模型 Ergo，Claude 登陆 Apple Watch

Amazon 推出 Ergo——一个开放权重的 AI 模型，专攻编码与多步 agent 任务，在 Bedrock 上输出速度超过 400 token/秒，定价为每百万输入 token 1 美元、每百万输出 token 3 美元；实验性 turbo 模式可达 2,200 token/秒，但仍在限量预览。同日，Anthropic 的 Claude 上线 Apple Watch，可发起或恢复语音对话、在手腕上批准工具调用。

一个值得注意的细节是"开放权重"：Amazon 和英伟达最近都在用开源模型抢开发者，而中国模型正在这个市场快速起量。另一边，Claude 上手表说明 agent 的交互入口正在从"打开网页"变成"随时在身上的按钮"——这既是便利，也是新的权限风险面。

来源：[Amazon 官方](https://www.aboutamazon.com/amazon-ergo)、[Claude 帮助中心](https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch)、[The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-3-2026/)

## 4. 英国 NHS 批准 CaRi-Heart：用 AI 评估未来十年心脏病风险

英国 NICE 发布新指南，推荐在因胸痛接受心脏 CT 的合适患者中使用牛津大学衍生公司 Caristo Diagnostics 的 CaRi-Heart。该技术分析冠状动脉周围脂肪的炎症信号，可评估未来长达十年的心脏病发作风险；对于有阻塞性冠心病的患者，NICE 表示还将用三年时间收集更多证据。

医疗 AI 落地最难的从来不是模型，而是"谁付钱、谁担责、证据够不够"。NICE 的推荐意味着进入公费医疗路径，这比任何融资新闻都更能说明问题。不过"推荐使用"和"替代现有检查"是两回事，指南里留的三年观察期，本身就是一种谨慎。

来源：[BBC](https://www.bbc.com/news/articles/cmpw4k8ve8z8o)、[The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-3-2026/)

## 5. OpenAI 向全球开放 Dots：常驻型个人 AI 助手

OpenAI 宣布 Dots 面向 ChatGPT Plus、Pro、Business 与 Enterprise 用户全球开放，此前为限量测试。改版后的移动端 App 让 Dots 更易触达，并支持固定常用功能；公司还计划为每个 Dots 分配专用邮箱地址来接收任务。

Dots 的定位不是"问答"，而是"常驻、主动、能持续推进任务"。这类产品一旦普及，会带来两个新问题：一是它在你没提问时该不该行动（主动性边界），二是一个长期记住你所有事的助手，隐私边界怎么划。这两条，目前行业都还没有标准答案。

来源：[The Deep View](https://www.thedeepview.com/articles/dots-opens-up-with-app-redesign-and-new-users)、[The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-3-2026/)

## 6. 微软 AI 负责人：聊天机器人没有意识，别把 AI 当人

微软 AI 业务负责人穆斯塔法·苏莱曼公开表示，当前的 AI 聊天机器人并不具备意识，也没有真实的感受或痛苦体验，Copilot、ChatGPT 等产品都不应被当作有情感的主体。相关表态由 Windows Latest 于 12 月 2 日报道。

这话本身不新鲜，但在"AI 陪伴"产品大量涌现、用户情感依附被当作增长指标的当下，由大厂 AI 负责人说出来，更像一次行业自律喊话。问题是：产品设计在拼命让人产生情感连接，高管在台上说"它没有意识"——这两件事同时成立，才是真正需要被讨论的伦理张力。

来源：[Windows Latest 报道汇总](https://news.cnblogs.com/)、[The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-3-2026/)

## 其他快讯

- **伯恩斯坦：DeepSeek + 华为击穿 CUDA 在中国推理市场的护城河**：报告认为中国 AI 产业正从"把模型跑在英伟达上"转向"模型 + 国产芯片"协同优化。
- **Novo Nordisk 启用 AI 实验室**：在其 2.5 亿美元的马萨诸塞州研发设施内，用机器人 + AI 做 7×24 小时实验，并启动全球孵化器计划。
- **AI 在 5 万人的随机试验中检出被漏诊的肺结节**：约 2.5 万张胸片经 AI 辅助分析，提示 370 例疑似漏诊，最终确诊 121 例，含 1 例此前未发现的 1 期肺癌。
- **GovAI 融资 1800 万美元**：其中 1000 万美元 A 轮由 Inovia 领投，把 AI agent 卖给北美地方政府，用于起草议会报告、处理信息公开申请。

## 今日趋势点评

今天两条线特别清楚：资本侧，AI 编程的估值已经跑在收入前面很远，市场在为"agent 替代程序员"这个远期故事付溢价；技术侧，伯克利的基准却在提醒，agent 改进真实研究代码的成功率刚过一半，且不少靠的是"套用已知技巧"。一边是估值讲未来，一边是评测讲现实——这两者的差距，就是接下来一两个季度最可能出问题的地方。医疗 AI 的稳步落地（NHS 批准）反而是最不喧哗、却最扎实的进展。
