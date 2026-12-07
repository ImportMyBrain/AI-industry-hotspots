# 今日 AI 行业热点（2026-12-02）

> 整理自 12 月 1–2 日（北京时间）的公开报道。今天的关键词是"往天上和往口袋里塞算力"：英伟达联手 SpaceX 发布轨道数据中心硬件，Google 被曝要把搜索做成会替你打电话、发邮件的个人 agent，而欧盟 AI Act 新增的第 9 项禁令也在今天正式生效。国内这边，微信开源了端侧多模态小模型，智谱 GLM-5.4 上架了百度模型市场。

## 1. 英伟达 × SpaceX 发布轨道 AI 计算系统 Kyber Galaxy，计划 2027 年首发

英伟达推出空间级 AI 计算系统 Kyber Galaxy，与 SpaceX 合作开发：在紧凑封装内集成 72 颗 Rubin GPU 与 36 颗 Vera CPU，算力密度与地面同类系统相当，但体积约为三分之一，采用抗辐射组件、液冷回路和可展开散热器。双方计划 2027 年进行首次发射。

把数据中心送上天，卖点是太阳能供电、就地处理遥感数据、少传回地面站。但真空里没有空气对流散热，坏了也没法"去机房换块卡"。所以 2027 年那次发射更像一次工程验证，而不是"太空算力商业化元年"。不过，当陆地上的电力、土地、审批都开始卡脖子时，有人认真算"上天"这笔账，本身就是信号。

来源：[CNBC](https://www.cnbc.com/2026/12/01/nvidia-kyber-galaxy-spacex-space.html)、[NVIDIA 新闻稿](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)、[The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-2-2026/)

## 2. Google 被曝计划把搜索变成"个人 AI agent"：替你发邮件、购物、打电话

据 The Decoder 援引的内部战略文件，Google 计划从 2027 年起把搜索升级为个人 AI agent，可代用户发邮件、购物、致电商家。该计划需要 Search、Gemini、Chrome 与 Workspace 更深度地打通，随之而来的是隐私与广告模式的冲突。

搜索广告是 Google 的现金牛，而"agent 替你做决定"恰恰会绕开广告位——你不再"浏览结果"，而是直接拿结论。这就是为什么这类产品最难的不是技术，是商业模式。另外，"AI 替你打电话"还牵扯身份披露、录音合规和商家侧的反欺诈，落地远比 demo 复杂。

来源：[The Decoder](https://the-decoder.com/google-reportedly-plans-to-turn-search-into-a-personal-ai-agent-that-emails-shops-and-calls-businesses/)、[Business Insider 报道汇总](https://www.businessinsider.com/)

## 3. 苹果修改诉状：称 OpenAI 窃取至少 481 项商业秘密

苹果在针对 OpenAI 的诉讼中提交修改后的诉状，具体指称 OpenAI 在挖角过程中窃取至少 481 项商业秘密。此前 OpenAI 已对苹果提起反诉，双方围绕 AI 硬件的供应链与人才流动进入互诉阶段。相关指控尚未经法院认定。

这场官司的实质是 AI 硬件供应链的排他性争夺。数字从"若干"变成"481 项"，说明双方都在把诉状当成谈判筹码和舆论工具。对行业的影响是：AI 硬件创业公司在挖人、共享供应商时会更加谨慎，法务成本会提前计入产品节奏。

来源：[Business Insider](https://www.businessinsider.com/apple-says-openai-stole-481-trade-secrets-in-recruiting-war-2026-12)、[The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-2-2026/)

## 4. OpenAI 称矩阵乘法的指数恰为 2.25，但离"更快的算法"还很远

OpenAI 发布研究，声称证明了决定矩阵乘法效率的数学指数恰好为 2.25。矩阵乘法是 AI 计算的地基，但公司同时说明：这是一个理论下界结果，不是今天就能在现有硬件上跑得更快的算法，仍需更广泛的数学界审视。

这类消息最容易被标题写成"AI 让计算快了一倍"。实际含义是：我们对"矩阵乘法最快能多快"的理论认知被推进了一步，而工程收益要等很多年、且依赖算法与硬件的配合。值得肯定的地方在于，前沿实验室开始产出真正属于理论计算机科学的成果，而不只是刷榜。

来源：[Scientific American](https://www.scientificamerican.com/article/openais-new-math-breakthrough-might-yield-better-ai-someday/)、[The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-2-2026/)

## 5. 欧盟 AI Act 第 9 项禁令今日生效：禁止未经同意的亲密深度伪造

欧盟委员会确认，由 AI Omnibus 引入的"非自愿亲密深度伪造内容"禁令自 12 月 2 日起适用。与此同时，AI Act 的透明度义务——聊天机器人须披露 AI 身份、深度伪造内容须标注、AI 生成内容须带机器可读水印——已于 2026 年 8 月 2 日起执行；而高风险 AI 的核心义务则被 AI Omnibus 推迟到 2027–2028 年。

欧盟这套监管的路径很清晰：先拿"最没争议的恶"（儿童性化深度伪造）开刀，再把透明度义务铺开，最难的合规评估往后放。对企业来说，这意味着"标注和水印"已经是硬要求，"高风险系统合规"还有缓冲期。做生成式产品的团队，别只盯禁令，透明度条款才是日常成本。

来源：[欧盟委员会·AI Act 页面](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)、[透明度规则速览](https://digital-strategy.ec.europa.eu/en/factpages/quick-facts-transparency-rules-ai-systems)、[Lenz & Staehelin 解读](https://www.lenzstaehelin.com/news-and-insights/browse-thought-leadership-insights/insights-detail/the-eu-ai-act-new-prohibitions-and-transparency-take-effect-and-what-is-yet-to-come/)

## 6. 微信开源端侧模型 WePM：一套权重兼顾识图、检索与决策

微信 AI 模式识别中心开源 WePocketModel（WePM），提供 2B 和 4B 两个规格，让图片检索、视觉问答和任务决策共用一套视觉语言骨干，同一模型内即可调用多种能力。团队在搭载 M5 芯片的 Mac 上做了本地演示，并给出了 4B 版常驻内存等对比数据。

国内大厂最近在端侧小模型上明显加码：既是为了绕开云端推理成本，也是为了在"数据不出设备"上做文章。微信这种超级 App 做端侧模型，天然带着场景优势——但它开源到什么程度、能不能被外部开发者真正用起来，还要看许可证和工具链。

来源：[博客园科技新闻](https://news.cnblogs.com/n/page/6/)

## 其他快讯

- **智谱 GLM-5.4 上架百度词元所**：GLM-5.4 是智谱首款采用 Loop Transformer 架构的旗舰模型，新增视觉理解能力，开发者在百度智能云可直接调用原厂资源。
- **Google 发布 CellGemma**：基于 Gemma 4 E4B 的开源细胞模型，可预测细胞对药物与基因变化的反应，单张工作站 GPU 即可运行；研究属临床前阶段。
- **Ai2 开源 DR Tulu 2**：4B 参数的深度研究 agent，用模拟搜索环境训练以降低成本，号称在 10 项基准中的 9 项领先开源同类。
- **Meta 与奔驰合作智能眼镜集成**：改善 Meta 眼镜与搭载 MB.OS 的奔驰车机之间的音频路由，属规划中功能。

## 今日趋势点评

同一天里，算力被同时推向两个极端——轨道上的数据中心，和口袋里的端侧模型。这不是矛盾，而是同一件事的两面：云端要更大更集中，端侧要更小更就近，中间的传输和调度才是真正的生意。而欧盟选择在今天把"深度伪造"这类最没争议的红线正式生效，也提醒所有做生成式产品的人：监管不会等你把产品打磨好，它按自己的日历走。
