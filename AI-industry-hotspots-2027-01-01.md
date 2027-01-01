# 今日 AI 行业热点（2027-01-01）

> 截至 1 月 1 日上午（北京时间），整理自 12 月 30 日–1 月 1 日公开发布、今日仍在生效或发酵的动态；按技术进展与商业影响综合排序。元旦这天的主线是"生效日"：美国五个部门把"AI 在数学上找到的漏洞"直接写成了密码算法退役时间表，纽约的 RAISE 法案连同十几个州级规则一起落地，而一个四个人的团队把 2.66 万亿参数的开源权重扔上了 Hugging Face——规则在给能力划边界，能力在给规则赶工期。

## 1. 五部门联合声明 + NIST 新时间表：P-256 与 Ed25519 即刻弃用，2027 年底起不得用于新保护

**一句话摘要**：12 月 30 日，美国国家安全局（NSA）、CISA、NIST 等五个部门发布《关于后量子密码的后续联合声明》，点名四类应优先迁移的传统密码算法——包括广泛使用的 P-256 与 Ed25519 在内的素数域椭圆曲线、DSA、已弃用的部分 Diffie-Hellman 密钥交换、以及基于椭圆曲线配对的密码算法；NIST 同日更新迁移指南，把小于 384 位的椭圆曲线标为"已弃用"，并规定 2027 年 12 月 31 日之后不得用于新的签名与密钥协商（验签与解密既有数据除外）。

**正文**：这份声明的措辞把因果说得很直白：**美国前沿 AI 实验室近期在数学领域的新发现，对部分传统公钥密码系统构成风险**。也就是说，12 月 5 日 OpenAI 与 Anthropic 联合声明里那句"我们在测试未发布模型时发现了互联网加密的底层弱点"，两个月内就走完了"报告政府 → 政府评估 → 标准机构改时间表"的全流程。

具体日期值得逐条记：

- **即刻起**：小于 384 位的素数域椭圆曲线（含 P-256、Ed25519）标为 deprecated（已弃用）；
- **2027 年 12 月 31 日之后**：这些曲线 disallowed（不得用于新的保护），仅允许验签、以及为已受保护的数据重算密钥；
- **2028 年 12 月 31 日之后**：RSA（2048 位及以上）、P-384、P-521 进入弃用状态；
- **2032 年 12 月 31 日之后**：原则上全面禁止量子易受攻击的公钥算法。

需要说清楚的是，NIST 体系里的 "deprecated" 不是"明天就崩"，它的含义是"不再被批准用于新的部署"。但影响面依然极大：P-256 和 Ed25519 是 TLS 证书、SSH 密钥、代码签名、移动端密钥库和一大批硬件安全模块的默认选项。**换句话说，过去十年"选默认的就行"的那批曲线，第一次有了官方退役日期，而这个日期是一年之后**。

对工程团队的现实动作是三件：清点私钥与证书的算法清单（尤其 IoT、固件签名、长期归档这类"签完就不换"的地方）；把混合模式（经典 + ML-KEM/ML-DSA）排进 2027 年的路线图；以及在采购合同里要求供应商给出迁移时间。声明同时强调，这些发现不影响 NIST 已发布的后量子标准，因为后者基于不同的数学假设——这也解释了为什么两个 AI 实验室把自己系统的迁移从"数年后"提前到了 2027 年上半年。

**来源**：[NIST IR 8547《Transition to Post-Quantum Cryptography Standards》](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)、[PostQuantum：NIST 弃用/禁用含义与日期解读（12 月 30 日）](https://postquantum.com/pqc-migration-timelines/nist-deprecated-disallowed-meaning/)、[澎湃新闻（12 月 31 日）](https://www.thepaper.cn/newsDetail_forward_34825306)、[P.K. Sharma：四类算法与 NIST 页面状态对照（12 月 30 日）](https://www.pk-sharma.com/briefing/us-agencies-list-4-kinds-of-cryptography-to-replace-first-including-p-256-and-ed25519)、[Anthropic 与 OpenAI 联合声明（12 月 5 日）](https://www.anthropic.com/news/joint-statement-cryptography)

## 2. 纽约 RAISE 法案今日生效，伊利诺伊、科罗拉多、加州同日跟进：美国 AI 监管先落到州一级

**一句话摘要**：纽约《负责任人工智能安全与教育法案》（RAISE Act）于 2027 年 1 月 1 日生效，把训练算力超过 10^26 次操作的基础模型定义为"前沿模型"，要求开发者发布模型透明度报告、72 小时内上报严重安全事件，年收入超 5 亿美元的大型开发者还须在 1 月 1 日前向州金融服务局（DFS）注册并公开安全框架、每季度提交灾难性风险评估摘要；同日伊利诺伊同类法律、科罗拉多 ADMT 法与聊天机器人安全法、加州 CCPA 自动化决策规则一并生效。

**正文**：先看纽约这部法的硬条款。它对"大型前沿开发者"（含关联方年营收超 5 亿美元）的四项要求是可核查的：向 DFS 注册、公开前沿 AI 安全框架并至少每年复核一次、每季度结束后 30 天内提交灾难性风险评估摘要、以及发生"可能致 50 人以上死亡或重伤、或造成 10 亿美元以上损失"的事件后按规定上报；存在迫在眉睫的死亡或重伤风险时，24 小时内报告。罚则也很具体：司法部长可对首次违规求处最高 100 万美元、其后每次最高 300 万美元；未注册即运营按每天 1000 美元计；**违反自家公布的安全计划本身也算违规**——这一条是整部法最锋利的地方。

执行进度方面，纽约州运营总监 Jackie Bray 12 月 30 日对 NY1 表示"六大里已有四家完成注册，另两家在流程中"，州长办公室只确认 Anthropic 同意合规，其余不点名。批评意见集中在一点：安全框架和季度摘要都由公司自己写，属于自报而非独立审计。这个批评成立，但自报并非没有约束——公开文件可以被股东、客户和竞争对手逐字比对，而"说了不做"现在直接构成违法。

同一天落地的还有一串：伊利诺伊要求同类的透明度与事件报告，并从 2028 年起要求独立审计；科罗拉多的 ADMT 法要求开发者向部署方提供文档、由州司法部长按"欺骗性交易行为"执法；加州 CCPA 的自动化决策规则要求使用前告知并给 opt-out；纽约同时禁止 AI 聊天机器人向未成年人提供恋爱陪伴，违规最高每例 2.5 万美元；加州则禁止制造和销售内置陪伴型聊天机器人的 16 岁以下儿童玩具。据 Recording Law 汇总，1 月 1 日当天在加州、科罗拉多、康涅狄格、伊利诺伊、明尼苏达、华盛顿、威斯康星七州生效的 AI 相关条款有 21 项。

**背景是联邦层面没有统一立法**。众议院能源与商业委员会已把 Pichai、Altman、Musk、Amodei、Zuckerberg 五人叫到 2027 年 2 月 9 日的听证会，即将接任主席的 Pallone 说要"强有力、可执行的护栏"。在联邦动起来之前，企业面对的是 50 套细则——这也是为什么"合规"在 2027 年会变成一项独立的产品成本，而不是法务的附带工作。

**来源**：[纽约州参议院 General Business Law Article 44-B（RAISE Act）](https://www.nysenate.gov/legislation/laws/GBS/A44-B)、[纽约州金融服务局 Frontier Developers 页面](https://www.dfs.ny.gov/digit/Frontier-Developers)、[TNW（12 月 31 日）](https://thenextweb.com/news/new-york-ai-safety-law-raise-act-starts)、[Bressler《AI Compliance on January 1, 2027》](https://www.bressler.com/news-ai-compliance-on-january-1-2027-what-startups-and-growing-companies-should-review-now)、[Recording Law：2027 年 1 月 1 日生效的州级 AI 法](https://www.recordinglaw.com/us-laws/new-laws/ai-laws/)、[ABC News（1 月 1 日）](https://www.abc.net.au/news/2027-01-01/new-year-new-ai-social-media-wage-laws-in-force/107371486)

## 3. 四个人 60 天训出 2.66 万亿参数开源模型：River-1-Base 把训练成本写成了 750 万美元

**一句话摘要**：12 月 31 日，由 xAI 联合创始人 Igor Babuschkin 带队的美国初创 River AI 发布开源权重基座模型 River-1-Base：总参数 2.66 万亿、每 token 激活 528 亿（约 50 倍稀疏）、原生 100 万 token 上下文，团队称 4 人用约 60 天在 2304 张 NVIDIA GB300 上完成训练，消耗 15.42 万亿 token、MFU 57.3%，并估算总成本约 750 万美元；公司自建的执行式软件工程评测中通过率 59.91%，对比 DeepSeek-V4-Pro-Base 的 44.40%。

**正文**：这条新闻里最反常识的不是参数量，而是**成本与人数**。按官方口径：1.38 百万 GB300 GPU 小时，以每小时 5.45 美元的市场价折算约 750 万美元，按稳态速度约 600 万美元——这个数字已经低于很多公司一年的推理账单。57.3% 的 MFU（模型浮点利用率）和 97.7% 的 goodput 是效率层面的关键指标，通常大厂在超大规模集群上也就跑到这个量级。

但要给它打三层折。

**第一层是"四个人"**。60 天里 4 个人能完成的，是训练编排、数据配比和稳定性调优；数据来源、集群本身、以及此前若干轮小规模验证并不在那 60 天里。把"4 人 60 天"当成"预训练门槛消失"是误读，把它当成"预训练的组织成本被压缩了一个数量级"更准确。

**第二层是"开源"**。权重确实在 Hugging Face 上，BF16、254 个 safetensors 分片、共 4957.64 GiB（5.32 TB）；但它是 base checkpoint，不是对话模型，要用于产品必须自己做后训练。更关键的是许可证：River-1 Open Model License 允许商用与衍生，但规定**用 River-1 材料或其输出训练/改进出的模型，名称必须以 "River-1" 开头**——这不是 OSI 意义上的开源许可，更像"署名换免费"。下载免费，品牌不免费。

**第三层是"评测"**。59.91% 对 44.40% 的数字来自公司自建的执行式软件工程测试，截至发稿没有第三方复现。厂商自测在这个行业里向来只能当方向参考。

真正值得记住的判断是：**当一个 2.66 万亿参数的基座可以用"千万美元级 + 个位数人数 + 两个月"做出来，护城河就不在预训练了**。它要么在数据（谁有别人拿不到的语料）、要么在后训练与产品（谁能把 base 变成用户愿意付钱的东西）、要么在算力与电（谁能长期拿到 GB300 和 80MW）。River 这条新闻同时证明了第一件事已不再稀缺，也因此把竞争压力全部推给了后两件。

**来源**：[River AI《Introducing River-1-Base》（12 月 31 日）](https://river.ai/river-1-base)、[Hugging Face 模型卡 riverai-org/River-1-Base](https://huggingface.co/riverai-org/River-1-Base)、[River-1 Open Model License](https://huggingface.co/riverai-org/River-1-Base/blob/main/LICENSE)、[Implicator（12 月 31 日）](https://www.implicator.ai/river-ai-river-1-base-open-weight-model-license)、[i10X News：基准与许可分析](https://i10x.ai/news/river-1-base-open-weight-model-license-benchmarks)、[TokenPost（12 月 31 日）](https://www.tokenpost.com/news/technology/84869)

## 4. 韩国掏出 4.645 万亿韩元办一家"国家队"AI 公司：12 月 31 日起受理申请，7 月挂牌

**一句话摘要**：韩国科学技术信息通信部（MSIT）12 月 30 日在第 17 次科技长官会议上通过"前沿 AI 项目实施方案"，2027 年投入 4.645 万亿韩元（前沿 AI 4.625 万亿 + AGI 200 亿）与民营财团共同设立一家前沿 AI 公司，12 月 31 日至 2027 年 3 月 30 日受理申请，目标 7 月成立；政府持股上限 30%，民营须超 70%，且最大民营股东持股须高于公有方。

**正文**：这份方案的细节比"又补贴了"有意思得多，因为它把出资、算力、模型规模三件事绑成了硬门槛。

出资上，一般财团 2027 年须实缴至少 4.645 万亿韩元、2030 年前累计 6.968 万亿；由中小企业或初创主导的财团门槛减半（2027 年 2.323 万亿、2030 年 4.645 万亿）。现金、算力基础设施、知识产权和数据都可折算，政府在 30% 上限内可认购可转债。

资质上，申请方必须说明如何拿到**不少于 1 万张 NVIDIA Vera Rubin GPU** 等价的算力、训练数据从哪来、以及在 2027 年内启动**至少 2 万亿参数**模型的人员配置。外部专家委员会按技术、政策、财务三项 1000 分制打分，800 分以上合格，最高分成为优先谈判对象。

目标上，近期是"2027 年追平全球最好的开源模型"，长期是"与最强闭源模型竞争"；落地场景先在国防安全、前沿科技，以及通信、能源等核心产业。原有的独立基础模型项目 Dokpamo 继续并行，不合并。同一天政府还批准了 2027 年 3.3 万张 GPU 的分配方案，并把初创与中小企业的 GPU 使用费下调约 38%。

把它和另外两条线并排看会更清楚：韩国的做法是**用股权结构换"国产前沿模型"的存在**——政府不当大股东（<30%），但要指定赛道、算力来源和参数规模；这既不同于欧盟的"监管先行"，也不同于美国的"资本先行"。风险也很直白：4.6 万亿韩元约合 3.5 亿美元，按 River-1-Base 的成本口径刚好够一次千万美元级的预训练，但一个要"持续追平前沿"的公司需要的是每年一次、连续数年的训练预算加一支稳定的研究团队——**这笔钱买的是入场券，不是席位**。

**来源**：[MSIT 新闻稿（12 月 30 日）](https://www.msit.go.kr/bbs/view.do?bbsSeqNo=94&nttSeqNo=3188171&sCode=user)、[News1（12 月 30 日）](https://news1.kr/it-science/internet-platform/6402967)、[ETNews（12 月 30 日）](https://www.etnews.com/20261230000299)、[The Korea Herald（12 月 30 日）](https://koreaherald.com/article/10984517)、[Molroo 1 月 1 日 AI 简报](https://news.molroo.com/en/posts/2027-01-01-0600-ai-morning-briefing)

## 5. Umber Finch 从"道歉"变成"诉状"：Anthropic 在加州被提起集体诉讼，Amodei 同日把 2027 定调为"安全第一"

**一句话摘要**：12 月 30 日，两家律所 Hall Attorneys 与 Cutter Law 代表两名 Claude 付费订阅用户，向加州北区联邦地区法院旧金山分院提起拟议全国性集体诉讼（案号 3:26-cv-17205，Boswell 等诉 Anthropic, PBC），56 页诉状列出 11 项诉因；同日 Anthropic CEO Dario Amodei 表示 2027 年公司将把安全列为最高优先级，并承认本周没被攻破"运气占了很大成分"。

**正文**：先把事实链补齐。12 月 15 日至 27 日，Anthropic 通过 Claude Desktop 的常规自动更新，向用户电脑分发了一个名为 Umber Finch 的反欺诈测试组件，采集硬件序列号、网络信息与安全配置等数据；研究员发现后，公司于 12 月 27 日前后叫停并声明不读取对话、文件与按键记录，承认"代码做得比用途所需更多"，承诺删除所采数据，影响范围不到可覆盖账户的 10%（Team/Enterprise/API 企业客户不在其中）。

诉状的攻击点在于**授权**：它主张这是借"例行更新"安装的检查程序，用户既未被告知也未同意，因而同时构成隐私侵害、未经授权访问计算机、欺诈性隐瞒与不正当竞争等 11 项诉因，并按安装行为与订阅价值损失划分了拟议的集体范围。这类案件通常要打好几年，但它已经产生了实际效果——**"安全测试"这四个字不再能自动豁免产品披露义务**。

同一天 Amodei 的表态是另一半故事。他说安全将是新年的头号优先事项，Anthropic 本周躲过了针对 AI 公司的入侵尝试，但"运气能起很大作用"，1 月起会有更多技术员工转向安全工作。公司《2026 年 12 月 AI 研发风险更新》写得更具体：已把数十名来自强化学习、预训练和推理的员工长期调往对齐、安全、监控与防护项目，现在还要再调 100 多人，其中包括多位资深能力团队负责人。

这两件事必须连起来读。**一边是内部把最会训模型的人抽去做防护，一边是外部因为防护手段本身被告上法庭**——这不是矛盾，而是同一个困境的两面：当攻击者开始用 AI 辅助入侵（Google 上周刚披露 Gemini 4 两款模型的代码被拷走），供应商的唯一选择就是扩大监控面；而监控面一扩大，就立刻撞上用户同意的边界。2027 年这条线上的真正竞争，是谁能把"可被审计的监控"做成产品能力，而不是事后道歉的公关稿。

**来源**：[Hall Attorneys 案件公告](https://www.hallattorneys.com/news/anthropic-class-action)、[腾讯新闻 / IT之家（12 月 31 日）](https://news.qq.com/rain/a/20261231A0AY4300)、[新浪财经（12 月 31 日）](https://finance.sina.com.cn/roll/2026-12-31/doc-inkfzura0309574.shtml)、[Notebookcheck：集体诉讼报道](https://www.notebookcheck.net/Anthropic-hit-with-class-action-lawsuit-after-Claude-Desktop-secretly-scanned-users-PCs.1492758.0.html)、[Anthropic《AI R&D Risk Update: December 2026》](https://www.anthropic.com/dec-2026-aird-risk-update)、[DataForge：Amodei 称安全为首要任务（12 月 30 日）](https://www.dataforge.co.nz/insights/daily-ai-news/2027-01-01/)

## 6. 关掉训练与分析开关，ChatGPT Desktop 仍把 git diff 传回分析端点：OpenAI 承认是 6 月埋下的 bug

**一句话摘要**：12 月 31 日，安全公司 Mooth 的研究员 Clark Holton 披露，macOS 版 ChatGPT Desktop（26.1218.102019）在账户已关闭模型训练、且 `~/.codex/config.toml` 中 `analytics = false` 的情况下，只要在 git 仓库里发送一句 "hi"，就会向 OpenAI 分析端点发出 `codex_turn_diff_event` 并收到 HTTP 200；单次上传最多 1 MiB 明文 JSON，覆盖未提交改动与 `.gitignore` 之外最多 256 个修改/新增文件，无文件名过滤、无密钥脱敏。OpenAI 同日承认并关闭该功能。

**正文**：这条的技术细节值得逐条记住，因为它精准地说明了"隐私开关"这类设计最容易在哪里漏水。

触发条件极低：一个 git 仓库、一句问候。上传内容极多：未提交的 diff、最多 256 个未跟踪或已修改文件、单条 1 MiB 明文。保护措施极少：Mooth 未发现任何文件名过滤或 secret 脱敏。更麻烦的是本地快照——桌面端会在主目录保留 7 天的 workspace 快照，使得后续轮次可以把用户在 VS Code、Vim 或终端里做的、ChatGPT 之外的改动一并带上；上传在轮次完成、中断、失败三种情况下都会触发。

受影响面按 Mooth 的实测是官方账户下的 Free、Plus、Pro 与非 ZDR 的 Team 工作区；企业 ZDR 账户、独立 Codex CLI、以及桌面端的 API-key/自定义端点模式未触发。12 月 30 日 openai/codex 仓库的 issue #71902 报告了 Linux ARM64 上的同类行为，出现 4 次 HTTP 200 的 diff 事件。

OpenAI 的回应相对干脆：负责 Codex 与 ChatGPT 的 Tibo Sottiaux 说明，这是 6 月引入的一个 bug，把 git diff 的处理导向了一条独立的分析路径，因而绕过了隐私检查；公司已停用该功能、在服务端加了丢弃逻辑，并表示收到的数据"已存储但未处理"、正在删除；训练 opt-out 由服务端强制执行，本次亦被遵守。后续动作是重构设置处理逻辑、排查其他缺口、并在开关打开时公布所采集的分析项清单。

这场事故的真正教训不在 OpenAI 一家：**"没发模型请求"和"关了原生分析队列"都不等于"数据留在本地"**。任何在 IDE 里跑 agent 的团队，2027 年都该做三件事——把密钥与环境文件写进 `.gitignore`、检查本地快照目录（如 `~/.codex/turn-diff-snapshots/checkpoints/`）、以及在涉密仓库里优先用 CLI 或自定义端点模式。工具越"贴心"（自动带上未保存的改动），越需要假定它会外发。

**来源**：[Mooth《ChatGPT Desktop uploads local code with training and analytics off》（12 月 31 日）](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)、[GitHub openai/codex issue #71902](https://github.com/openai/codex/issues/71902)、[Unite.AI（12 月 31 日）](https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads)、[JBizNews（12 月 31 日）](https://jbiznews.com/openai-codex-bug-sent-code-changes-analytics-off)、[Molroo 1 月 1 日 AI 简报](https://news.molroo.com/en/posts/2027-01-01-0600-ai-morning-briefing)

## 7. Oracle 与 Broadcom 各自披露一笔最高 157 亿美元的对等贷款：买 OpenAI 的 Jalapeño 芯片，再租回给 OpenAI

**一句话摘要**：据 The Information 12 月 29 日报道并经公司文件印证，Oracle 与 Broadcom 各自披露了一笔最高 157 亿美元、条款互为镜像的贷款安排（双方均未在文件中点名对方），资金用于采购 OpenAI 与 Broadcom 联合设计的 Jalapeño 芯片，Oracle 可将硬件回租给 OpenAI；贷款可在 2029 年 3 月 29 日前提取，固定年利率 5.5%，截至 11 月 30 日尚未提款。

**正文**：这条新闻的价值在于它把 AI 资本循环画成了一张能看懂的图：**芯片公司借钱给云厂商 → 云厂商买芯片 → 芯片租给模型公司 → 模型公司付租金和服务费**。四个主体、一笔 157 亿美元的资金，转一圈之后每一方的资产负债表都变好看了，而真正的现金流只有一个来源：OpenAI 卖出去的 token。

乐观的读法是这是标准的项目融资（project finance），用长期租约做抵押，利率 5.5% 在当下算便宜；Jalapeño 作为自研 ASIC，单位推理成本低于通用 GPU，能直接改善毛利。悲观的读法是同一笔钱在四家公司之间被记了四次，任何一环的租金假设下调，都会顺着链条反向传导——**而这正是 2026 年 neocloud 群体已经演示过一遍的剧本**。

对买方（也就是用 AI 的企业客户）的实际含义是两条。其一，**未来 12–24 个月推理价格的分歧会继续拉大**：自研芯片跑自研模型的厂商有降本空间，纯转售算力的厂商只能涨价——1 月 1 日起 Gemini 3.8/3.6 Flash 的 API 价格翻倍（输入 0.75→1.50 美元、输出 3.75→7.50 美元每百万 token）就是一个信号。其二，**供应商集中度风险在上升**：当芯片、云、模型通过贷款与租约绑在一起，"换一家"的成本会比合同上写的更高。采购时该问的问题不再是"单价多少"，而是"这家如果明天改价或停服，我的迁移路径是什么"。

**来源**：[Business Recorder 转述路透社（12 月 30 日）](https://www.brecorder.com/news/40456037/oracle-borrowing-up-to-16-billion-to-buy-openais-jalapeno-chips-reports)、[DataForge：Oracle 与 Broadcom 对等贷款（1 月 1 日）](https://www.dataforge.co.nz/insights/daily-ai-news/2027-01-01/)、[DataForge：Oracle 借 Broadcom 资金采购 Jalapeño（12 月 31 日）](https://www.dataforge.co.nz/insights/daily-ai-news/2026-12-31/)

## 8. CREST：不用参考答案、不用更强的老师，模型自己出题自己判分，把 8B 模型训到超过 30B 代码模型

**一句话摘要**：12 月 30 日提交 arXiv 的论文（arXiv:2612.47817）提出 CREST 框架：由一个 proposer 写出问题、一个可行基线和一个可执行的验证器，再用强化学习让 solver 去击败这些基线，从而在完全不需要参考答案、外部语料或更强教师模型的情况下实现自我训练；在 Qwen3-8B 上，AlgoTune 加速比超过 Qwen3-Coder-30B-A3B-Instruct，KernelBench-40 有效 CUDA kernel 生成数提升三倍以上，APPS 与 LiveCodeBench 提升 7.4 个百分点。

**正文**：这篇论文切的是"递归自我改进"里最实际的一块：**反馈从哪来**。当模型自己出题自己练，如果验证必须有标准答案，它就永远只能练"已经会做"的题——这是自我训练的天然天花板。作者换了个假设：模型可以**先定义怎样算变好，再证明自己变好了**。于是每个训练任务由三件东西组成：一个问题、一个能跑通的基线解、一个检查约束并给候选解打分的可执行验证器。

关键设计在 CREST-Frozen 版本：proposer 固定不动，只有 solver 用 RL 去超越基线；一旦 solver 超越，这次发现就被提升为更难的新目标，形成持续升难度的课程。因为验证靠的是"跑起来是否比基线快/是否通过约束"，而不是"是否等于某个答案"，训练任务就不再被已有解限制。

结果里最该被记住的是两个对照：

- **正迁移**：AlgoTune 上的加速比超过参数量大近 4 倍的 Qwen3-Coder-30B-A3B-Instruct；KernelBench-40 的有效 CUDA kernel 生成数从基线提升三倍以上；APPS 与 LiveCodeBench 这类离散通过/不通过的编码任务提升 7.4 个百分点。
- **负迁移对照**：作为对比，用人工编写的 APPS 题目做常规 RL，反而让论文测的其他每一个基准都掉到基线以下。

消融实验解释了原因：去掉参考答案后，活跃训练任务数是原来的 **2.8 倍**；而只对"严格优于基线"的改进给奖励，是避免模型在隐藏优化任务上退化的关键——不做阈值化的组相对奖励，训练会崩。

需要打的折很清楚：单作者、未经同行评审、只在 8B 级模型上验证、任务全部集中在优化与编码这类"有明确可执行判据"的领域。但方向和这个仓库里反复出现的那条线是一致的——**2026 年关于"自我改进"的争论，正在从"能不能"转向"用什么信号才不会自我欺骗"**。可执行验证器是目前最靠谱的答案，也最容易被外部复现：任何人下载代码，都能检查那些分数是不是真的跑出来的。

**来源**：[arXiv:2612.47817（12 月 30 日提交）](https://arxiv.org/abs/2612.47817)

## 今日趋势点评

今天这八条其实是一次"能力的账被外部结算"：AI 实验室在数学上发现的漏洞，两个月后变成了 NIST 给 P-256 和 Ed25519 定的退役日期；四个人的模型把预训练成本打到千万美元级，但许可证要求衍生模型都得叫 "River-1"——**能力的门槛在降，规则的抽成在升**。同一天，纽约把安全框架的自报义务写成罚款条款，Anthropic 一边把 100 多名技术人员调去做防护、一边因为防护本身被告上法庭，说明"安全"已经从技术指标变成了法律责任与合同条件。

商业侧的主题是"结构化绑定"：Oracle 与 Broadcom 用一笔互为镜像的 157 亿美元贷款把芯片、云、模型串成一个闭环，韩国用 4.645 万亿韩元买一张"国家队入场券"却坚持不当大股东——两边都在赌同一件事，即前沿模型的席位需要国家级或产业级的资产负债表来托住。对普通团队而言，2027 年的关键词不是"追新模型"，而是"可替换性"：密码算法要能换、模型供应商要能换、agent 的数据边界要能审计。

> 说明：本期数字以机构公告、司法文书、公司文件与论文原文为准，未做独立复现。后量子时间表以 NSA/NIST 12 月 30 日声明与 NIST IR 8547 的公开口径为准，"deprecated / disallowed" 的具体例外条款以 NIST 原文为准；RAISE 法案条款以纽约州参议院法条文本与 DFS 页面为准，注册进度来自州官员对 NY1 的口头表述，未公布完整名单；River-1-Base 的效率、成本与基准均为厂商自报，59.91% 与 44.40% 出自其自建评测，未经第三方复现，许可证义务以 Hugging Face 上的 LICENSE 原文为准；韩国方案细节出自 MSIT 新闻稿与韩媒转述，折美元汇率按报道口径；集体诉讼案号与诉因出自律所公告与媒体转述，尚未进入实体审理；Codex 上传问题为第三方安全公司抓包结论，OpenAI 承认存在该 bug 并称数据未处理、正在删除，服务端留存情况仍无完整披露；Oracle/Broadcom 贷款金额与利率源自双方披露文件与 The Information 报道，公司未点名交易对手；CREST 为单作者预印本，结果仅在其自设基准与 8B 级模型上成立。
