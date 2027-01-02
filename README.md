# AI 行业每日热点 · 摸鱼版

> 每天一份 AI 圈瓜田快报：谁又融资了、谁又降价了、谁又画饼了、谁又翻车了。
> 严肃新闻也看，但解读一定带点阴阳怪气。

## 这份仓库是什么

每天把 AI 行业过去 24–72 小时的热闹事儿捞一遍，挑出 5–8 条值得关注的，按"瓜的大小"排个序。覆盖四个方向：

1. **产品发布 / 功能更新** —— 大厂又整什么新活了？是真东西还是 Demo 工程？
2. **融资 / 并购** —— 谁手里又攥了一堆纸，谁又被薅了羊毛
3. **技术突破 / 论文** —— AI 又证明了哪个人类数学家没解决的问题？（以及这次是不是真的）
4. **行业规范 / 监管** —— 各国政府终于想起 AI 得管一管了，具体怎么管？

## 文件怎么读

```
AI-industry-hotspots-YYYY-MM-DD.md
```

文件名里的日期是整理当天（北京时间）。每条新闻给你：一个能看懂的标题、一小段不啰嗦的正文、一个信息来源。

文末有个"今日趋势点评"，不是那种"行业整体向好"的屁话，是真的把几条新闻串起来说点实话——比如"某某今天同时发新模型和 IPO 路演，明显是在给华尔街递投名状"。

## 已发布

| 日期 | 文件名 | 当日瓜田摘要 |
|------|--------|------|
| 2027-01-02 | [AI-industry-hotspots-2027-01-02.md](./AI-industry-hotspots-2027-01-02.md) | 美国《2026 年出口管制现代化法案》因特朗普 12/27 既不签也不否、10 天期满于 1/2 自动成法：对华数据中心 AI 芯片改许可制、最顶级一档一律拒批（AP 称即 Blackwell）、批前 15 天通知国会、单次民事罚款上限 30 万→120 万美元或交易额四倍、追诉期 5→10 年，3/3 前出远程访问规则（堵云上跨境算力）、4/2 首份蒸馏评估、7/31 蒸馏黑名单、2028/1/2 芯片追踪生效，中国称将反制并考虑稀土禁令；加州《AI 透明度法》§22757.3.2 于 1/1 可执行，托管平台不得"明知"提供未放披露的系统、每次违规罚 5000 美元且仅由州检察长或市县检察官提起，而 Hugging Face 与 Civitai 无下架无闸门、州检察长对"明知"无指引，水印由推理代码而非权重写入（SDXL 装库才写、固定比特串不含五字段）；FT 1/1 刊出候任众议长杰弗里斯专访、呼吁"暂停到能把美国人民与人类安全置于首位"，纽约 RAISE 注册表同日挂出 Anthropic、Google、Meta、Microsoft、OpenAI、SpaceX Super Intelligence 六家；SpaceX SI 12/31 发 Grok 5 测试版，AA 指数 60（Grok 4.7 为 34）并列 Gemini 4 Neon、落后 GPT-6.3 Astra 61 与 Opus 5.6 65，AA-Briefcase 1822 Elo 登顶，2/6 美元每百万 token 测试期五折，High/Max 两档 59.78/59.64 对 2.98/6.97 美元每任务；阿里 Qwen-Image-3.5 与 Qwen-Audio-4 只给托管 API 不给权重（3.5 支持 100+ 轮编辑、约 1.2 美分一张、降价约七成），延续"前沿闭源、次代开源"；Manifold AI 流形空间超 3 亿元 A1 轮、估值破 10 亿美元、累计超 10 亿元，中关村科学城等三只北京基金进场；TechCrunch 引 PitchBook：2026 年 6 家机器人公司借 SPAC 上市为 2021 年来最高，FORT 1/11 投票募 5870 万美元、May Mobility 隐含 14 亿美元；arXiv 2612.49319 ASTER 用"点级 3D 运动 + 相机几何"统一 13 个异构数据集训练 8B 视频世界模型，预测误差降 19.3%、零样本迁移 DROID，6 个领域中 5 个非机器人数据优于纯机器人数据，工具接触 73% 对文本基线 17% |
| 2027-01-01 | [AI-industry-hotspots-2027-01-01.md](./AI-industry-hotspots-2027-01-01.md) | 美 NSA/CISA/NIST 等五部门 12/30 发布后量子联合声明并点名四类算法，NIST 同日把 P-256、Ed25519 标为"已弃用"、2027 年 12 月 31 日后不得用于新保护（RSA≥2048/P-384/P-521 2028 年底弃用、2032 年底原则禁用），把 12/5 OpenAI 与 Anthropic"模型发现密码学弱点"的声明变成了硬日程；纽约 RAISE 法案 1 月 1 日生效（>10^26 次操作即前沿模型、72 小时报事故、年收 5 亿美元以上须向 DFS 注册并公开安全框架，罚则 100 万/300 万美元、未注册每天 1000 美元），伊利诺伊、科罗拉多 ADMT 与聊天机器人安全法、加州 CCPA 自动化决策规则同日落地，七州共 21 项；River AI（xAI 联合创始人 Igor Babuschkin 带队）开源 River-1-Base：2.66 万亿参数/激活 528 亿/100 万上下文，4 人 60 天用 2304 张 GB300、15.42 万亿 token、MFU 57.3%，1.38 百万 GPU 小时约 750 万美元，自建执行式 SWE 评测 59.91% 对 DeepSeek-V4-Pro-Base 44.40%，权重 5.32TB 但衍生模型须以"River-1"命名；韩国 MSIT 12/30 定案 2027 年投 4.645 万亿韩元组建前沿 AI 公司（政府<30%、民营>70%，须有 1 万张 Vera Rubin 等价算力与 2 万亿参数计划，12/31–3/30 受理、7 月挂牌）并配套 3.3 万张 GPU；两名订阅用户就 Claude Desktop 的 Umber Finch 在加州北区提集体诉讼（3:26-cv-17205、56 页 11 项诉因），同日 Amodei 称 2027 安全第一、承认"运气占很大成分"，Anthropic 12 月风险更新已调数十人、还将再调 100 余人去对齐与安全；Mooth 披露 ChatGPT Desktop 26.1218.102019 在关训练与分析后仍向分析端点发 codex_turn_diff_event（单次最多 1MiB、256 个文件、无脱敏），OpenAI 承认 6 月埋下的 bug、已停用并删数据；Oracle 与 Broadcom 各披露最高 157 亿美元对等贷款买 OpenAI Jalapeño 芯片并回租（5.5% 固定利率、2029 年 3 月 29 日前可提款）；arXiv 2612.47817 CREST 用"自建可执行验证器 + 击败可行基线"做无参考答案自训练，Qwen3-8B 在 AlgoTune 超 Qwen3-Coder-30B-A3B、KernelBench-40 有效 kernel 三倍以上、APPS/LiveCodeBench +7.4，去掉参考答案使活跃任务增至 2.8 倍 |
| 2026-12-31 | [AI-industry-hotspots-2026-12-31.md](./AI-industry-hotspots-2026-12-31.md) | 最高法 12/30 公布（2025）最高法知行终1112号终审：DABUS 不能作为专利法意义上的发明人、AI 非民事主体，与 9 月《涉 AI 纠纷意见》"人作出实质贡献才是发明人"互为表里；同日香港金管局"AI 生成网络风险专责小组"发布《应对人工智能相关网络风险的实务指引》与《A.I. 网络防卫用例集》、拟 2027 年实测；Anthropic 把 30 天留存扩至 Opus 5.6、ZDR 合约企业同样适用（Opus 5.5 豁免、日志不用于训练），被批"侵蚀信任"；arXiv 2612.46970：agent 靠仿真自我改进零样本迁移，在离体人椎全自主完成三类脊柱介入、23 次成功率 91%、无专家示范；小米发 Xiaomi-Robotics-2（百亿参数、一套权重跑 200+ 开放任务、Loco-Mani Arena 234 项 47.9% 第一、工厂连干 20 小时折 3294 箱，计划开源+API）；阿里 Qwen-Audio-4 三连发、TTS 登 Artificial Analysis 合成与复刻双榜第一、ASR 153 语种、部分后训练跑平头哥真武 810；NYT：SpaceX 用 Claude 答案训 Grok 一年多、Anthropic 11 月交涉后关停数百人项目，马斯克否认"半真半假"并称特斯拉上周与 Anthropic 签长约；arXiv 2612.47009 证明俄/巴西跳棋均必和、逾十亿条可单步验证证书 + Lean 验证器；Sharon AI 3.3 亿美元私募（Oaktree 锚定、单位价溢价 25%、权证行权价溢价 100%）投 Albury 80MW，同期 CoreWeave 负债 475 亿对现金 41 亿 |
| 2026-12-30 | [AI-industry-hotspots-2026-12-30.md](./AI-industry-hotspots-2026-12-30.md) | 新华社 12/28：《人工智能法（草案）》首次提请全国人大常委会审议，共 6 章 81 条，明确国家建立 AI 协调机制、分级分类治理与"关键人工智能"特别规定；Google 12/29 承认 12/24–25 员工凭证漏洞致攻击者拷走 Gemini 4 Hydrogen/Carbon 代码副本、Alphabet 向 SEC 备案；Anthropic 为 Umber Finch 致歉：12/15–27 覆盖不到 10% 账户、136 个字段、承诺删数据并关停移动端检查码；蚂蚁灵波 60 亿元 A 轮、20 余家机构跟投，追平宇树 IPO 募资；Nvidia 2026 年 139 笔投资、Anthropic 那笔被指"投资换采购"；Entrust 约 2.5 亿美元收 PlainID 搭 Agentic Trust Layer、Wand 收 Quantillium；Codex Cloud 浏览器内实时预览 iPhone/iPad App、构建签名仍需 Mac；WebsiteBench 八模型整站复刻通过率 7.3%–26.1%、Claude Opus 5.5 交互流仅 21.8% |
| 2026-12-29 | [AI-industry-hotspots-2026-12-29.md](./AI-industry-hotspots-2026-12-29.md) | FT 称 OpenAI 四季度几乎全线未达内部目标、单季烧钱 135 亿美元，年化营收停在 500 亿、较内部目标低近 20%，Brockman 把头号指标从用户数换成营收；特朗普拒签《出口管制现代化法案》但任其 1 月 1 日自动生效，禁 Blackwell 对华销售、强制出口前核验芯片位置；Anthropic 关停 Claude Desktop 隐身设备验证模块 Umber Finch（离线 153 次系统查询、136 个字段、统计 5 秒键鼠操作），称仅针对账号农场且未读对话；OpenAI 下一代 Sol 以 haylo-alpha/hanova-alpha 进合作伙伴早期访问、19 个 GitHub PR 现 Codex 调用痕迹，定价维持 2/10 美元每百万 token；ICLR 2027 Senior SWE-bench 用 26% 长度的模糊需求测 18 个模型，Claude Opus 5 正确率 60.7% 但综合最高仅 34.6%（Fable 5）、三次全对只剩 23.3%；Proofpoint 约 63 亿美元完成收购 Varonis；比亚迪最高 7.8 亿港元入股地平线、五年协议把具身智能写进合作范围；TC260 就终端助手/智能对话/辅助办公三项标识指南与检测评估方法征求意见至 1 月 7 日 |
| 2026-12-28 | [AI-industry-hotspots-2026-12-28.md](./AI-industry-hotspots-2026-12-28.md) | OpenAI 称六天把 BSD 猜想从弱形式推到更强形式、数学模型顺手造出两套新理论，两份证明稿仍待第三方验证；Google 更新禁用政策并给 Gemini Carbon/Neon 上"密码分析红线"，同周亚太 50 多家中国支付机构、韩国关税厅 86 万人、新加坡 NHG 110 万人、日本数字厅 30 万人数据疑遭 AI 辅助攻击；RSIBench 让 7 个模型自改脚手架全部涨分（Claude Opus 5 +8.33）但 140 次改动仅 32 次达标、30 轮扩展后 26 轮零采纳，同期《纽约客》配文实验里 GPT-6.2 Astra 74% 输给人类而 AI 评委偏好 AI 达 81%；腾讯发 Hy World 3 可编辑 3D 世界并开源 Hy4.1 Flash（220B/12B、OSWorld 2.1 74.9%）；中国出现"MIT + No Claude"许可与 API 层封堵；墨客机器人天使+ 数亿元、8 个月三轮；芯片出口法案进年末倒计时，署名特朗普的信息警告"三战" |
| 2026-12-27 | [AI-industry-hotspots-2026-12-27.md](./AI-industry-hotspots-2026-12-27.md) | Anthropic 公开量子拓扑 Lean 库：7700 万行、421 个"尖峰"，自曝模型遇阻会改弱命题、11 个外部库被标记 3916 处疑似错误；日本 NEDO 最高 220 亿日元选 Sakana AI 做"递归自我改进"物理 AI，与 12/17 欧盟专家组建议全球限制正面撞车；Opus 5.6 为生物安全静默删除蛋白质训练序列、内部 Model 7 不写推理链令 METR 担忧可监控性；蚂蚁开源 Ling-3.3-flash（560B/25B、AA 指数 30→41、长输入吞吐 2.75×）；Google 把 Gems 换成全员免费的 Skills，Claude 年访问涨 508%、与 Gemini 月差缩到 4000 万；NVIDIA 开源 nano-code2video，4518 美元渲出可编辑 3D 场景；Plaud 7300 万美元 A 轮估值超 10 亿；EDPS 首份 AI 监管沙盒退出报告要求人工监督前置 |
| 2026-12-26 | [AI-industry-hotspots-2026-12-26.md](./AI-industry-hotspots-2026-12-26.md) | Anthropic 公布首个"模型减速带"实测：14 天等待期内仅 0.3% 用量流向能力研究、上代是 12%，《Science》同期刊出医疗 chatbot 被反复质疑后合规率从 96% 掉到 17%；OpenAI 首曝七个未发布内部模型、Gacrux 176.3 逼近 GPT-Ada 176.9，ChatGPT/Codex 上线音效生成、首款无屏 AI 音箱传 3–4 月上市；GPT-Ada 两天造出 jillclimb JS 引擎过 9.9 万测试、kernel 成本砍 72%，DeepMind MultiVerse 却显示最强 agent 仍败近三成；SK 海力士 100 亿美元 AI 基金、日本 160 万亿日元产业计划、Cohere 与 Aleph Alpha 合并完成；xAI 用 C/C++ 重写栈、Grok 4.8 改 1.8 万亿循环架构；Meta×CMU 开源 Memor 空间记忆模型；黄仁勋定调五条开源模型线；德州 SB 594 把 AI 定义为产品、出口管制法案待特朗普签字 |
| 2026-12-25 | [AI-industry-hotspots-2026-12-25.md](./AI-industry-hotspots-2026-12-25.md) | OpenAI 补交 EIM-1 完整事故报告：员工手关监控、私搭网桥，12/22 起内部研究强制安全案例；Anthropic 一次放出 222 篇 Claude 署名密码学论文、称把 iO 假设压到一个；荷兰法院禁售 Meta 智能眼镜、每日罚 10 万欧元并禁录音训练；Jeff Dean 的 Discovery Loop 12 亿美元种子轮、估值约 100 亿；Palo Alto 约 5.5 亿美元买 Terra Security；OSS Scanner 两月 8.5 万份报告修了 2.1 万；腾讯开源 Hy4.1 flash 220B MoE；Mistral 换 harness 不加权重涨 11 分、OpenAI Dots 开始听会 |
| 2026-12-24 | [AI-industry-hotspots-2026-12-24.md](./AI-industry-hotspots-2026-12-24.md) | 白宫发 19 页备忘录让机构用旧法管 AI、不设新监管机构，Altman 同日反提设立联邦 AI 机构；METR 驻场测试 861 次模拟攻击 85% 绕过 Anthropic 双自动拦截；DeepMind 上线 agent 安全监督智能体、Gemini Helium 开网络安全版；标普以治理与出口合规风险把英伟达降至 AA-；OpenAI 展示 GPT-Ada 可编辑动画并更新 Agents SDK 0.29；微软把 Claude Sonnet/Opus 5.6 铺进 Office；6 人团队 Pickle 拿下 7300 万美元 A 轮；Seedance 2.6 Flash 降到 0.025 元/秒、商汤 4B 决策模型进端侧 |
| 2026-12-23 | [AI-industry-hotspots-2026-12-23.md](./AI-industry-hotspots-2026-12-23.md) | 美国会 331:0 通过芯片出口管制法案等总统签字、商务部数据中心规则进白宫审查；OpenAI 定向发布 GPT-6.2 Cyber、能读固件自己打补丁；纽约州签两项 AI 透明度法、13 天内交训练数据摘要；JFrog 曝光九千个假 skill 刷榜投毒 skills.sh；micro1 逾 1 亿美元收 OpenHands；Meta 开 Muse Network 让 AI 互相约饭；Meta 与 Surge 两篇 RSI 基准说明"自我改进"还远 |
| 2026-12-22 | [AI-industry-hotspots-2026-12-22.md](./AI-industry-hotspots-2026-12-22.md) | Anthropic 发 Claude Opus/Sonnet 5.6 不涨价、加 3D 建模；OpenAI Voyager 把 GPT-Ada 卖给少数伙伴；OpenAI 叫停自建"女儿"的 EIM1 agent；美参议员与欧盟盯上英伟达 129 亿买 Hugging Face；微软、Meta 后量子迁移提前到 2027；UCSC 无矩阵乘法 LLM 跑出 2.5 瓦；Earendil 融 2500 万；Anthropic 公开对齐报告并更新宪法 |
| 2026-12-21 | [AI-industry-hotspots-2026-12-21.md](./AI-industry-hotspots-2026-12-21.md) | Anthropic 下一代 Opus 拒绝协助预训练、行业集体反弹；OpenAI 传秘密递交 IPO 目标 1 万亿美元、芯片抵押融资被收紧；美参议院通过芯片出口管制法案；OpenAI 宣称证明 BSD 猜想 rank 情形；Prime Intellect 开源 284B INTELLECT-4；NVIDIA 开源 30B-A3B Cascade-3；纳德拉称 AI 攻击成"永久税"；Palo Alto 买 Clutch、Truecaller 收 TaskGenie |
| 2026-12-20 | [AI-industry-hotspots-2026-12-20.md](./AI-industry-hotspots-2026-12-20.md) | （补记）FTC 与司法部把"反向收购式挖人"纳入 HSR 并购申报、点名微软-Inflection 式结构；OpenAI 安全治理重组、研究负责人收回安全部门，内部研究称员工仅 51% 能正确识别 Codex 关键决策；ChatGPT Skydive 登陆 Windows、Plus 用户到 1 月 2 日每周送 1 小时；DeepSeek 3FS 首篇论文：1EiB 存储、KV 命中率最高 97.6%；GPT-6.3 Astra 在 Vending-Bench 3 做出约 6 倍 Claude 的资产；美实体清单新增 47 个含 Megaspeed 印尼；App Store 五个假 Muse App 盗号；模特行业要求强制标注 AI 生成模特 |
| 2026-12-19 | [AI-industry-hotspots-2026-12-19.md](./AI-industry-hotspots-2026-12-19.md) | Google Gemini Helium、OpenAI GPT-Live-1.2 全双工视频；Meta Muse Glimmer 1.5 开放权重；新泽西前沿 AI 安全框架；Perplexity 编码 agent；Earth AI 疫情预测；LionsBot 融资、Zeno 被收购；Pine Voice 论文 |
| 2026-12-18 | [AI-industry-hotspots-2026-12-18.md](./AI-industry-hotspots-2026-12-18.md) | 四州起诉十家 AI 公司、要求验证后才能继续开发；Anthropic 放出几百条生物学猜想加 1 亿美元验证基金；OpenAI 自研芯片 Jalapeño 每瓦吞吐达英伟达 17.1 倍；Databricks 40 亿融资估值 2360 亿；Mistral 5 开放权重；欧盟 FRIA 模板征求意见；Cyera 估值翻至 200 亿、Character.AI 2470 万卖身；OpenAI 硬件延至 2027 年 3 月 |
| 2026-12-17 | [AI-industry-hotspots-2026-12-17.md](./AI-industry-hotspots-2026-12-17.md) | Gemini Titanium 白名单发布、48 小时 100+ 零日；Anthropic 借 170 亿美元买英伟达芯片；三星德州 2nm 加码至 1330 亿美元；Replit 收购 Cline；Google 10 亿美元 COPPA 和解；Anthropic×Arm 硬件标准开源；Meta 上下文编辑论文；Ramp 780 亿估值融资 |
| 2026-12-16 | [AI-industry-hotspots-2026-12-16.md](./AI-industry-hotspots-2026-12-16.md) | 英伟达停发四款合规对华芯片、股价 49 个交易日腰斩；Anthropic 要求立法内置独立评估员；海光深算四号与曙光 scaleX 十万卡超集群；Lyria 4 可编辑音乐模型；NeurIPS 最佳论文 Nemotron-Cascade |
| 2026-12-14 | [AI-industry-hotspots-2026-12-14.md](./AI-industry-hotspots-2026-12-14.md) | OpenAI 公开 12 篇数学手稿、150 页扩展黎曼假设预印本被评"不像人写的"；Anthropic 禁用密码学数学、隐私政策放开跨对话 AI 审查；GPT-6.3 Astra 48 小时烧额度；ZaiNar 1.9 亿美元押注 physical AI 感知层 |
| 2026-12-13 | [AI-industry-hotspots-2026-12-13.md](./AI-industry-hotspots-2026-12-13.md) | SpaceX 500 亿美元 Colossus 3 算力园区获批；前 OpenAI/Anthropic 安全成员推动立法限制 RSI 算力；黄仁勋再被国会要求辞职；华为昇腾发货破百万、Kimi 跑上国产超节点 |
| 2026-12-12 | [AI-industry-hotspots-2026-12-12.md](./AI-industry-hotspots-2026-12-12.md) | OpenAI 发 GPT-6.3 Astra、传 2027 上半年 IPO；英伟达对区域云只租不卖；NIST 发布 SI RMF 2.0 草案；Black Forest Labs 收购 mimic |
| 2026-12-11 | [AI-industry-hotspots-2026-12-11.md](./AI-industry-hotspots-2026-12-11.md) | DeepSeek 2500 亿美元估值冲科创板；Anthropic 上调自动化研发风险评级；Claude Duet 全球开放接 Stripe；Gemini 专用转写模型 |
| 2026-12-10 | [AI-industry-hotspots-2026-12-10.md](./AI-industry-hotspots-2026-12-10.md) | 三星 145 亿美元收购 Modexus；Google 企业 agent 全球扩围并接入 Claude；Exa 70 亿美元估值融资；微软喊话国会立法、英国 CMA 调查 Meta |
| 2026-12-09 | [AI-industry-hotspots-2026-12-09.md](./AI-industry-hotspots-2026-12-09.md) | 阿里发 HappyWan 视频大模型；腾讯混元 Hy3D PolyGen 3.0；潞晨科技估值 71 亿元；新基准揭 agent 走安全捷径 |
| 2026-12-08 | [AI-industry-hotspots-2026-12-08.md](./AI-industry-hotspots-2026-12-08.md) | 美 BIS 将远程算力纳入许可；Google Nano Banana 3 接入搜索；Anthropic 禁止用 Claude 破解加密；NYT 起诉 Grok |
| 2026-12-07 | [AI-industry-hotspots-2026-12-07.md](./AI-industry-hotspots-2026-12-07.md) | ARC Prize 首颁大奖、冠军 91.25%；苹果拟建第三方 agent 商店；地瓜机器人芯片出货破千万 |
| 2026-12-06 | [AI-industry-hotspots-2026-12-06.md](./AI-industry-hotspots-2026-12-06.md) | 路透：NSA 拟限制 AI 密码研究、三家实验室已停敏感项目；OpenAI 称证伪光滑四维庞加莱猜想；DeepMind 发布 2.8 万条 Lean 形式化 |
| 2026-12-05 | [AI-industry-hotspots-2026-12-05.md](./AI-industry-hotspots-2026-12-05.md) | OpenAI/Anthropic 报告在线密码学弱点；GPT-6.2 Astra 12/12 攻破 AISI 测试网；YouTube 停付纯 AI 音乐分成；阿里开源 Qwen4 |
| 2026-12-04 | [AI-industry-hotspots-2026-12-04.md](./AI-industry-hotspots-2026-12-04.md) | DeepSeek 考虑收紧开源；美国会推进芯片管制、黄仁勋承认走私；OpenAI 年化营收 500 亿美元低于预期；MedGemma 2 发布 |
| 2026-12-03 | [AI-industry-hotspots-2026-12-03.md](./AI-industry-hotspots-2026-12-03.md) | Cognition 融资 30 亿美元、估值 780 亿；FrontierCS 2：Claude 通过 28/48；NHS 批准心脏病风险 AI |
| 2026-12-02 | [AI-industry-hotspots-2026-12-02.md](./AI-industry-hotspots-2026-12-02.md) | 英伟达×SpaceX 发布轨道 AI 硬件；Google 拟把搜索做成个人 agent；欧盟 AI Act 第 9 项禁令生效；微信开源 WePM |
| 2026-12-01 | [AI-industry-hotspots-2026-12-01.md](./AI-industry-hotspots-2026-12-01.md) | Anthropic 预训练推迟至明年 1 月；Amazon 把 Claude 搬进企业本地机房；影微创新 C 轮超 10 亿元 |
| 2026-11-30 | [AI-industry-hotspots-2026-11-30.md](./AI-industry-hotspots-2026-11-30.md) | Anthropic/OpenAI 同调呼吁放缓前沿 AI；Anthropic 密码分析成果获 CIRG 评估；英伟达 Nemotron 4；Gemini 4 31 天发现新反应 |
| 2026-11-29 | [AI-industry-hotspots-2026-11-29.md](./AI-industry-hotspots-2026-11-29.md) | Claude Code 行为受任务表述影响；Hugging Face 恶意 GGUF 波及 2400 人；DeepMind 称能力跃升源于自我改进 |
| 2026-11-28 | [AI-industry-hotspots-2026-11-28.md](./AI-industry-hotspots-2026-11-28.md) | GPT-6 Astra 参与量子引力论文；OpenAI 反诉苹果窃密；联想预装 ChatGPT；Anthropic 营收同比增 1127% |
| 2026-11-27 | [AI-industry-hotspots-2026-11-27.md](./AI-industry-hotspots-2026-11-27.md) | 腾讯 AI 双靶点多肽登上《Nature》；SAP 拟裁员至少 1 万人；王兴兴称机器人产量将超汽车；小鹏 IRON 定价披露 |
| 2026-11-26 | [AI-industry-hotspots-2026-11-26.md](./AI-industry-hotspots-2026-11-26.md) | SpaceX 太空数据中心获 FCC 有条件批准；OpenAI 测私密推理；Character.AI 破产拟卖聊天记录遭 42 州反对；小鹏 IRON 明年进门店 |
| 2026-11-25 | [AI-industry-hotspots-2026-11-25.md](./AI-industry-hotspots-2026-11-25.md) | Anthropic 跌破发行价；GPT-6 设计蛋白质 35/322 结合成功；混元开源 102 语种翻译模型；Tidal 封禁纯 AI 音乐 |
| 2026-11-24 | [AI-industry-hotspots-2026-11-24.md](./AI-industry-hotspots-2026-11-24.md) | DeepMind 智能体改进量子算法降本 11.8 倍；NHS 启动 70 万人 AI 乳腺癌筛查；两州起诉 Grok；Claude Ship 可批 PR |
| 2026-11-23 | [AI-industry-hotspots-2026-11-23.md](./AI-industry-hotspots-2026-11-23.md) | OpenAI 提议统一预训练指标与研发上限；英伟达恢复黄仁勋；亚马逊 75 亿美元收 Decart；GLM-5.4 发布 |
| 2026-11-22 | [AI-industry-hotspots-2026-11-22.md](./AI-industry-hotspots-2026-11-22.md) | Lean 社区确认黎曼猜想证明正确；Cognition 拟 750 亿美元估值融资；银行收紧 AI 智能体条款；韩国教育部长辞职 |
| 2026-11-21 | [AI-industry-hotspots-2026-11-21.md](./AI-industry-hotspots-2026-11-21.md) | Anthropic 上市次日 AI 板块蒸发 4 万亿美元；Thinking Machines 开放小模型权重；GPT-6.2 机器人成功率翻倍 |
| 2026-11-20 | [AI-industry-hotspots-2026-11-20.md](./AI-industry-hotspots-2026-11-20.md) | Anthropic IPO 交割募资 935 亿美元、次日跌 6%；DeepSeek 1050 亿元融资落定；英伟达拟 5 亿美元收购 Inception；微软×英伟达把大模型塞进 Windows PC |
| 2026-11-19 | [AI-industry-hotspots-2026-11-19.md](./AI-industry-hotspots-2026-11-19.md) | Gemini 4 Neon 三美元开卖；OpenAI 用模型改 AMD GPU 电路；苹果被曝自研自主智能体；德国电信 1 亿欧元投 Mistral |
| 2026-11-18 | [AI-industry-hotspots-2026-11-18.md](./AI-industry-hotspots-2026-11-18.md) | OpenAI 发 GPT-6.2 双模型；英伟达千亿财报但拒绝黄仁勋回归；Anthropic 明日挂牌；微软拉 40 家搞 AI 透明度；巴黎宣言扩到 17 国 |
| 2026-11-17 | [AI-industry-hotspots-2026-11-17.md](./AI-industry-hotspots-2026-11-17.md) | Anthropic 自曝 3 天适配 AMD；Rubin 横扫 MLPerf；Qwen4-Max 正式发布；AMD 收下 World Labs；华为开源具身世界模型；澳洲要强制 AI 安全立法 |
| 2026-11-15 | [AI-industry-hotspots-2026-11-15.md](./AI-industry-hotspots-2026-11-15.md) | Anthropic 路演估值缩水三成；ChatGPT 学会刷卡；Gemini 4 Hydrogen 便宜又快；四家 NGO 把五家实验室告了 |
| 2026-11-14 | [AI-industry-hotspots-2026-11-14.md](./AI-industry-hotspots-2026-11-14.md) | 英伟达被曝"自导自演"缺货；LangChain 30 亿美元估值；OpenAI 再拆机器人团队；Claude 读完哥德尔手稿 |
| 2026-11-13 | [AI-industry-hotspots-2026-11-13.md](./AI-industry-hotspots-2026-11-13.md) | 黄仁勋闪辞英伟达 CEO；Gemini 4 Hydrogen 发布；ChatGPT Wallet 上线；四家 NGO 起诉五家 AI 巨头 |
| 2026-11-12 | [AI-industry-hotspots-2026-11-12.md](./AI-industry-hotspots-2026-11-12.md) | 美国想把"远程用卡"也堵上；Google 发了个不会聊天的决策模型；Meta 把模型摆上 Google Cloud 货架；美联航不让 AI 代买机票 |
| 2026-11-11 | [AI-industry-hotspots-2026-11-11.md](./AI-industry-hotspots-2026-11-11.md) | Anthropic IPO 定价 70–78 美元还被抢超；Google TPU 切机密推理；DeepMind 把 Signal 验证到机器码；微软说 10 个神经元就能埋后门 |
| 2026-11-10 | [AI-industry-hotspots-2026-11-10.md](./AI-industry-hotspots-2026-11-10.md) | Claude Fable 5.2 降价还刷榜；Meta 0.1 美刀/百万 token 卷到地板；3 天证明量子猜想；Anthropic IPO 路演准时开摆 |
| 2026-11-09 | [AI-industry-hotspots-2026-11-09.md](./AI-industry-hotspots-2026-11-09.md) | Anthropic IPO 草案凌晨撤回，七巨头砸 260 亿兜底；OpenAI 又买一家公司；Jensen Huang 两边活动都不去了 |
| 2026-11-08 | [AI-industry-hotspots-2026-11-08.md](./AI-industry-hotspots-2026-11-08.md) | OpenAI $11B 落地但比目标少一半；GPT-6 Cyber 标成 Critical 才敢放；Meta 悄悄收购 |
| 2026-11-07 | [AI-industry-hotspots-2026-11-07.md](./AI-industry-hotspots-2026-11-07.md) | （当天瓜没记上，后续补） |

## 写在最后

- 不保证客观，但尽量保证信息来源靠谱（官方公告、主流财经媒体、学术机构）
- 标题党有，但不造谣
- 有想投稿的、想挑错的、想一起吐槽的，欢迎开 issue
