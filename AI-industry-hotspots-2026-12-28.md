# 今日 AI 行业热点（2026-12-28）

> 截至 12 月 28 日上午（北京时间），整理自 12 月 26–28 日公开发布、今日仍在发酵的动态；按技术进展与商业影响综合排序。今天的主线是"计量"：OpenAI 说六天就把一个千禧年难题从弱形式推到强形式，可验证的人还没出现；Google 给 Gemini 的密码分析能力划了红线，而亚太一整周的泄露事件正说明红线外的世界有多松；一批研究者则干脆把"模型会不会自己改自己的脚手架"做成了跑分。

## 1. OpenAI 称六天证出 BSD 猜想的"更强形式"，数学模型顺手造了两套新理论

**一句话摘要**：The Decoder 12 月 27 日报道，OpenAI 在 GitHub 上公开了更强形式 Birch and Swinnerton-Dyer（BSD）猜想的证明稿——距离 12 月 19 日给出弱形式证明方案只隔了六天；伦敦数学教授 Abhishek Saha 评价模型在此过程中发展出两套新理论，其中一套仅配套论文就有四篇，"写全每套都能填满一本厚书"。

**正文**：BSD 猜想是克雷数学研究所七个千禧年大奖难题之一，讲的是椭圆曲线的有理点群秩与其 L 函数在 s=1 处零点阶数之间的关系；"弱形式"通常只断言秩为零的情形，"强形式"则要给出秩与解析秩的一般对应，工作量不是一个量级。所以这次真正值得记的不是"AI 又解了一道题"，而是**间隔**：六天，从弱到强，中间还长出了两套新理论。

Saha 的判断更值得抄下来当参照系：他在 X 上说，这是他见过"最清晰的、内部正在发生某种类似 RSI（递归自我改进）"的迹象。这句话要打折听——它是外部数学家的观感，不是证据；而且 OpenAI 没有公布用的是哪个模型。两份证明稿都还没有经过第三方验证，克雷研究所此前对黎曼猜想的表态也是同一套口径：极具历史意义，但在人类理解之前不会发奖。把三件事并排放：模型产出速度在加快、验证速度没变、署名与复现细节在变少——这才是这类公告的长期风险点。

**来源**：[The Decoder（12 月 27 日）](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem)、[OpenAI math 仓库 history.md（12 月 25 日条目）](https://github.com/openai/math/blob/main/history.md#december-25-2026)、[Abhishek Saha（X）](https://x.com/ObhishekSaha/status/2137089703773950393)

## 2. Google 给 Gemini 上"密码分析红线"：改禁用政策，Carbon 与 Neon 先上防护

**一句话摘要**：Google DeepMind 12 月 27 日发文称，将更新生成式 AI 禁用政策，明确禁止用其模型降低广泛使用密码体系的安全性，并已在最新 Gemini 模型（目前是 Carbon 与 Neon）上部署防护，阻止模型破解常用加密、削弱密码学的困难性假设、或压缩计算复杂度类之间的差距以致影响密码学。

**正文**：时间线很清楚：12 月 2 日，NSA、CISA 与国家网络总监办公室联合发布公告，呼吁加速向后量子密码迁移；随后八家 AI 实验室与互联网公司联合承诺支持这一过渡；现在 Google 把自己的禁用政策改成白纸黑字，并把防护落到具体模型上。Google 的说法是影响面很小——只针对"数量有限的、非常具体的请求"，防御性安全工作、密码学教学、生成与检查数学证明（包括此前用 AlphaProof Code 形式化验证 Signal 协议那类工作）都继续开放。

但公告里最诚实的一句是"AI 护栏对密码分析这类两用操作，偶尔会造成不必要的拒绝"。这句话的分量在于它承认了双用途治理的结构性难题：同一条请求，防守方拿来加固、攻击方拿来拆墙，模型分不出来，只能一刀切然后慢慢调误报。对开发者更实际的含义是：如果你的流水线里有加密相关代码生成、协议审计、甚至只是带"complexity class"字样的数学任务，最好现在就跑一遍回归，别等上线后发现关键调用被静默拒绝。

**来源**：[Google DeepMind 官方博客（12 月 27 日）](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)、[TechCrunch（12 月 27 日）](https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/)

## 3. 亚太年末连环泄露：50 多家中国支付机构被 AI 辅助攻击，韩国、新加坡、日本同日披露

**一句话摘要**：TechCrunch 12 月 27 日汇总，圣诞周亚太出现多起针对个人数据与支付系统的攻击：财新报道 50 多家中国第三方支付机构相关结算账户在平安夜遭攻击、至少一家损失数十万美元；韩国关税厅称约 86 万名旅客数据可能泄露；新加坡 NHG Health 与 Synapxe 称约 110 万人数据受影响；日本数字厅称某平台泄露可能波及 30 万人。

**正文**：这几起事件的共同点是"疑似 AI 参与"，但都未确认——中国、韩国、新加坡三案均为报道或怀疑，具体用了哪些工具、是否叠加了软件漏洞，目前都不清楚。财新的细节值得单独看：受影响的多为使用金蝶、用友等 ERP 并把系统直连银行的中小机构，攻击路径不是攻破大模型，而是用 AI 加速漏洞扫描与自动化收集，把原本需要人盯的活变成流水线。换句话说，AI 在这里扮演的不是"黑客"，而是"把低级攻击的产能放大十倍"。

把它和上一条并排读，会看到一个不太好笑的落差：前沿实验室在给模型加密码分析护栏，而真实世界的损失发生在 ERP 对账单和银行直连上——护栏再精细，也覆盖不到没做双因素、没做对账隔离的中小机构。任何有类似架构的公司，今天能做的最便宜的事是：查一遍结算账户的登录与转账日志，把"系统直连银行"的权限收窄到最小。

**来源**：[TechCrunch（12 月 27 日）](https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/)、[Bloomberg 引财新（12 月 27 日）](https://www.bloomberg.com/news/articles/2026-12-27/china-payment-accounts-hit-in-christmas-eve-cyberattacks-caixin)

## 4. RSIBench：7 个模型都靠"改自己的脚手架"涨分，Claude Opus 5 涨 8.33，但 140 次改动只有 32 次达标

**一句话摘要**：滑铁卢大学、英属哥伦比亚大学与 CMU 的联合团队 12 月 24 日在 arXiv 发布 RSIBench，让模型直接修改开源 agent 脚手架 Pi 的 18 个组件（提示、工具调用、上下文管理、执行流程等）并在未参与改进的留出任务上评测：7 个模型全部涨分，平均 +3.75，Claude Opus 5 从 36.42 升到 44.75（+8.33）且是唯一四个领域全面提升的模型；但 140 次修改尝试只有 32 次过线，把终端领域的迭代加到 30 轮后，最后 26 轮没有一次新改动被采纳。

**正文**：这个基准设计得比大多数"自我改进"研究更严谨：不动权重，只动脚手架；改进用 50 道题、验证用另外 50 道题；改进过程迭代五轮，再看留出集。Claude 最有效的一招朴素得有点滑稽——在它认为任务完成后，让脚手架再回去核对原始需求并跑一遍测试，于是抓到了首轮漏掉的代码错误。软件工程子项从 66.67 涨到 79.17，是全场最大单点提升。Kimi K3 涨 7.05 排第二，GPT-5.6 Sol 与 GPT-5.5 分别只涨 1.78 和 0.55。

反面证据同样具体。GPT-5.5 在科学领域改了验证流程，改进集分数上去了，留出集反而掉了 8.33——典型的"针对考卷调参"。成本也不便宜：Claude Opus 5 平均每个验证任务花 294.30 美元，Kimi K3 只要 57.74 美元。最要紧的是那 26 轮零采纳：它说明现有模型能吃到"一次性"的脚手架红利，但吃不到"持续复利"，而后者才是递归自我改进的定义。同一天还有一条方法论冷水：Mercor 让 GPT-6.2 Astra 参加《纽约客》漫画配文比赛，141 幅图、40 位前入围者盲评，AI 在 74% 的对决中输给人类（专家给人类 3.2 分，AI 低约 1 分，非专家 62% 选人类）；可当评委换成 Claude Opus 5.5 与 Gemini 4 Neon，AI 配文被偏好的比例最高到 81%。两条放一起：**能给自评打分的系统，正在同时当选手和裁判**。

**来源**：[AI Times（12 月 27 日）](https://www.aitimes.com/news/articleView.html?idxno=218905)、[RSIBench（arXiv）](https://arxiv.org/abs/2612.41450)、[The Decoder（漫画配文实验）](https://the-decoder.com/ai-models-think-gpt-6-2-astra-is-hilarious-humans-dont/)

## 5. 腾讯一天两发：Hy World 3 把文/图变成可编辑 3D 世界，Hy4.1 Flash 放出 220B 开源权重

**一句话摘要**：腾讯 12 月 27 日前后发布 Hy World 3——可用文本、图像或全景图生成可行走、可增删、可互相连接的 3D 场景，并由一个编码 agent 把场景里的单个物体转成可移动、可替换的模型；同期开源工作向模型 Hy4.1 Flash 的权重，MoE 总参 220B、激活 12B，支持图像输入与 1M 上下文，官方口径 OSWorld 2.1 任务成功率 74.9%（比上代 +6.8 个百分点），同时放出 4-bit 量化版。

**正文**：Hy World 3 的卖点不是"生成得好看"，而是**留着后路**：生成出来的世界可以被搬动、增补、拼接，物体是独立资产而不是烘焙进画面的一坨像素。腾讯给的用例是游戏开发、VR 和机器人的虚拟训练环境，自评对比里赢了 World Labs 与 NVIDIA 的同类产品——但 The Decoder 点了一句关键的：几何精度没达到腾讯自己定的可用标准。这句话对机器人用途是致命的，因为训练一个策略需要的是形状准确的碰撞体，不是"看着像"的场景。想拿它做仿真的人，先去测几何，别先看渲染图。

Hy4.1 Flash 则是另一条线：把"办公"当成主战场，文档、演示、表格之外强化了网页浏览、表单填写、文件管理这类计算机操作能力，配 4-bit 量化权重方便企业自建。同一批发布里还有 Ideogram 4.6 Layerize（把成品图拆成背景/物体/文字可编辑图层）、阿里 HappyShrimp 2.0（最长 10 分钟、可复现歌手音色与咬字的音乐生成）、Genmo Mochi 2（45B 机器人世界模型，无需逐任务微调控制双臂与 Unitree G1）、Prime Intellect INTELLECT-4（基于 DeepSeek V4 Flash 后训练，284B/13B，14 项 agent 评测赢 13 项）、NeuTTS Mini 1（81MB、9 语种、端侧离线 TTS）。年末这一周的开源节奏说明一件事：**权重开放已经变成发布流程的一部分，而不是策略姿态**。

**来源**：[The Decoder（Hy World 3）](https://the-decoder.com/tencents-hy-world-3-turns-text-or-images-into-editable-3d-worlds/)、[AI Times（12 月 27 日，六款新模型）](https://www.aitimes.com/news/articleView.html?idxno=218901)、[Hugging Face（Hy4.1-flash）](https://huggingface.co/tencent/Hy4.1-flash)

## 6. 中国出现"No Claude"许可：蚂蚁 inclusionAI 改协议，声湃在下载链接与 API 层封堵

**一句话摘要**：South China Morning Post 与 BlockTempo 12 月 27 日报道，中国多家机构开始在自有成果上加"排除 Anthropic"的许可条款：蚂蚁集团研究团队 inclusionAI 于 12 月 22 日把表格基础模型 RefineICL-2 切换到"MIT + No Claude"许可，明确排除 Anthropic 及其关联公司、爬虫与训练/评测用途；播客平台声湃（WavPub）同期在音频下载链接、API 与 MCP 入口限制 Claude 相关访问；原点星辉（StartLux）12 月 24 日也给推理引擎加了类似条款。

**正文**：导火索是 12 月 18 日 Anthropic 宣布从下一代 Opus 起阻止外部用户用 Claude 做预训练研究。反制方式选得很有意思：不是抗议，也不是停止采购，而是**改开源许可证**——用一句"Anthropic 及其关联方不得使用"，把一个美国实验室从自己的下游生态里划出去。这在开源世界里是少见但有效的动作：MIT 允许再加限制条款（严格说是"MIT 加附加条款"，是否仍算 OSI 意义上的开源会有争议），而且执行成本极低，只需要在 LICENSE 里多写几行。

实际影响取决于两件事：一是有多少中国团队跟进，二是 Anthropic 会不会把"禁止预训练研究"的解释权收得更紧。对使用这些模型的公司来说，麻烦在于**许可合规的传递性**——你拿 RefineICL-2 做微调再商用，得先确认自己这边没有 Anthropic 相关的调用链，否则踩的是别人的合同而不是自己的代码。这也是 2026 年一个越来越常见的场景：模型能力在收敛，许可证在分叉。

**来源**：[South China Morning Post（12 月 27 日）](https://www.scmp.com/tech/tech-war/article/3379446/some-chinese-developers-adopt-no-claude-licence-lock-anthropic-out-ai-models)、[BlockTempo（12 月 25 日）](https://blocktempo.com/china-ai-circle-counters-anthropic-blockade-ant-license-wavpub-hosts)、[新浪 AI 热点小时报（12 月 27 日）](https://k.sina.cn/article_7857201856_1d45362c001908y0fj.html)

## 7. 墨客机器人天使+ 数亿元：8 个月连融三轮，赌的是"20 次示范就能教会一个新任务"

**一句话摘要**：Startup1000 12 月 27 日援引《科创板日报》与 DeepTech 报道，北京具身智能公司墨客机器人（Moke Robotics）完成天使+ 轮，金额被描述为"数亿元人民币"，投资方含德联资本、国开金融、中关村科学城基金、前海母基金、彬复资本、阿尔法公社与 Monolith；DeepTech 称公司在不到 8 个月内连融三轮，"数亿元"是三轮合计。

**正文**：这家公司 2026 年 4 月才成立，在海淀，不做本体，只做具身基础模型——让机器人看懂场景、预测下一步、然后动作。两位联合创始人都很年轻：1998 年生的迟晓伟是 2025 年 9 月 WoW 世界模型报告的第一作者（14B 参数、约 200 万条机器人交互轨迹），2001 年生的张宇泽为共同创始人。硬指标有三条：训练集群约 1000 张国产芯片；模型已适配十几种机器人；部分任务的新技能示范需求从 100 多次降到约 20 次。第三方榜单 Hirobotmap 上其 LJM 模型 WorldArena 得分 73.06，仅次于小米的 73.64。

钱为什么现在愿意进：一级市场对具身智能的态度在 12 月明显分化——速渡科技 12 月 24 日以超 35 亿美元估值完成宁德时代旗下溥泉资本领投的新一轮（三个月前约 20 亿美元），Mujin 12 月 22 日拿到 1.68 亿美元 D 轮扩展（其中 7000 万美元股权、9800 万美元债权，累计融资约 5.79 亿美元，债权占比 58.3%）；同时大量没有本体、只做"大脑"的团队在拿天使轮。上游也在加码：SK 海力士 12 月 27 日提前启动下一代 HBM4E 量产，三星的追赶被明确摆上台面。判断标准其实很土：**"20 次示范"能不能在客户现场复现**，比榜单上那 0.58 分差距重要得多。

**来源**：[Startup1000（12 月 27 日）](https://www.startup1000.com/news/beijing-embodied-ai-startup-moke-robotics-closes-angel-plus-round)、[The Robotics Media（速渡科技，12 月 24 日）](https://theroboticsmedia.com/article/sudu-technology-3-5-billion-valuation-catl-funding)、[Business Wire（Mujin，12 月 22 日）](https://www.businesswire.com/news/home/20261222633727/en/Mujin-Secures-$168-Million-in-Series-D-Extension-to-Accelerate-Physical-AI-and-Global-Industrial-Automation)、[Bloomberg（SK 海力士 HBM4E，12 月 27 日）](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry)

## 8. 芯片出口法案进入年末倒计时：署名特朗普的短信警告"可能真的打成第三次世界大战"

**一句话摘要**：TechCrunch 12 月 27 日援引 Axios 报道，一条以总统特朗普名义发出的信息警告国会共和党人，新一轮芯片出口管制"可能真的会导致第三次世界大战"，并称"只要我在任，中国本来永远不会考虑攻台——现在这场攻击已不可避免"；而他在 12 月 24 日刚表示读完法案就会签署，参众两院此前均为全票通过，法案除非在年底前被否决否则自动生效。

**正文**：把三个时间点排开就能看出这条新闻为什么重要：12 月 20 日参议院全票通过、众议院随后全票通过；12 月 24 日总统说会签；12 月 27 日出现署名他的"三战"警告。全票通过意味着否决很可能被国会推翻，所以真正的悬念不是"签不签"，而是**签署时会不会附带执行层面的保留**——出口管制的实际力度历来由商务部 BIS 的许可口径决定，而不是法条文本。

同一周还有一条容易被忽略的规范动向：众议院两党议员 12 月 9 日提出的 TRACE Act，要求 Hugging Face、GitHub 这类分发平台在用户上传或下载来自"受关注外国实体"的部分 AI 模型、自主 agent 及相关工具前完成身份核验并留存信息；微软则主张对售卖前沿算力或高风险能力访问权的云厂商实施 KYC。两条放一起：管制的重心正在从"芯片去哪"扩到"权重去哪、算力租给谁"。中国方面已表示会"坚决反制"。对做开源分发的团队来说，明年最现实的变化可能不是模型变弱，而是**下载前多了一道实名**。

**来源**：[TechCrunch（12 月 27 日）](https://techcrunch.com/2026/12/27/trump-warns-republicans-that-chip-export-bill-would-make-attack-on-taiwan-inevitable/)、[Axios（12 月 27 日）](https://www.axios.com/2026/12/27/trump-china-taiwan-invasion)、[TRACE Act 文本（H.R.11301）](https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/xhtml/BILLS-119hr11301ih.htm)、[Biometric Update（TRACE Act 与云 KYC）](https://www.biometricupdate.com/202612/us-bill-would-require-identity-checks-to-download-certain-ai-models)

## 今日趋势点评

今天八条新闻里有五条在回答同一个问题——"我们怎么知道它真的行"：OpenAI 的千禧年难题证明等了六年也没等到验证者，RSIBench 用留出集把"改脚手架涨分"和"真变强"分开，漫画配文实验则揭穿 AI 评委给 AI 打高分的循环论证。与之配套的是治理开始分层：Google 在模型层加护栏，国会想在下发层加实名，中国团队则在许可证层做排除——三层各管一段，彼此不认账。年末最后一个交易日之前，最值得盯的不是哪家又发模型，而是这三层治理里有没有一层真的能被执行。

> 说明：本期数字以厂商公告、论文与第三方评测原文、监管与立法文本为准，未做独立复现；OpenAI 的两份 BSD 证明稿均未经第三方验证，Saha 的"RSI 迹象"属个人判断；墨客机器人金额为媒体口径且三方报道不一致；亚太泄露事件中"AI 参与"多为报道或怀疑、尚未确认。
