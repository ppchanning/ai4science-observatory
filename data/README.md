# Data Guide

UTF-8 JSON / CSV。空值表示未知，不能解释为零、免费或已获许可。

| 文件 | 内容 |
| --- | --- |
| [news.json](news.json) | 去重新闻摘要、来源链接、日期 |
| [papers.json](papers.json) | 科学软件操作与远程实验书目 |
| [sources.json](sources.json) | 信源与历史核验 |
| [datasets.json](datasets.json) | CSV 清单、字段、记录数、快照日期 |
| [remote-labs.json](remote-labs.json) | 平台证据及未知条件 |
| [catalogs/cited-papers.csv](catalogs/cited-papers.csv) | 被引文献库，1290 条 |
| [catalogs/core-papers.csv](catalogs/core-papers.csv) | 全部核心论文，282 条 |
| [catalogs/surveys.csv](catalogs/surveys.csv) | 综述论文库，25 条 |
| [catalogs/published-papers.csv](catalogs/published-papers.csv) | 严格纳入，1243 条 |
| [catalogs/conference-candidates.csv](catalogs/conference-candidates.csv) | AI4Sci主会候选，902 条 |
| [catalogs/reading-candidates.csv](catalogs/reading-candidates.csv) | 可follow论文库，1197 条 |
| [industry/jobs.csv](industry/jobs.csv) | 岗位归档，60 条 |
| [industry/startups.csv](industry/startups.csv) | 公司主表，57 条 |
| [industry/funding-events.csv](industry/funding-events.csv) | 融资事件，74 条 |
| [industry/research-programs.csv](industry/research-programs.csv) | 机构项目总表，18 条 |
| [industry/public-company-initiatives.csv](industry/public-company-initiatives.csv) | 核心20家公司，20 条 |

书目保留匹配状态，候选集并非全部确认纳入。招聘与融资是历史快照；职位可能关闭，披露金额性质须分别理解。被引数仅对统计日期有效。不重分发原始 Excel、第三方全文或摘要。

## Stable schema

新闻字段：id/title/url/published_at/summary[]/appearances[]/provenance；可选学科和历史核验。书目字段：id/title/DOI/arXiv/URL/作者/日期版本/evidence/limitations/read_first/appearances[]/provenance。appearances 是相对归档路径；可选字段未知时省略，证据可能为字符串或对象。

## Core-guide data (schema 1.0)

| 文件 | 顶层结构 | 内容 |
| --- | --- | --- |
| [guide-resources.json](guide-resources.json) | object → `items[]` | 核心指南的小型案例目录；与既有完整书目分开计数 |
| [guide-sources.json](guide-sources.json) | object → `sources[]` | 原始来源、证据类型、核查日期和定位提示 |
| [../agent-index.json](../agent-index.json) | object → `guides[]`, `endpoints[]` | 指南、语言、任务别名与公开数据入口 |

用 `source_ids[]` 关联 `sources[].id`。`checked_at` 只表示支持限定描述的来源核查；`independently_reproduced: false` 明确未独立复现。`execution_setting` 区分文献、计算、物理实验与仿真。缺字段或 null 仍表示未知。

完整英文与中文读取、引用流程见 [Agent index](../agent-index.md) / [Agent 索引](../agent-index.zh-CN.md)。原始评论和整理采用 CC BY 4.0，第三方材料权利不变。

2026-10-13 新增的百趣生物 B 轮记录对应[投资界公开报道](https://news.pedaily.cn/202610/570017.shtml)；近亿元为披露量级，非精确金额或估值。

2026-10-14 新增的利太智药种子轮记录对应[36氪公开报道](https://eu.36kr.com/zh/p/4019481828628101)；披露日期为2026-10-10，近5000万元为近似金额，不作为精确金额或估值。

2026-10-15 新增[高维医药 Pre-A 轮](https://news.pedaily.cn/202610/570228.shtml)与[天序智能 Pre-A+ 轮](https://news.pedaily.cn/202610/570192.shtml)，共2家公司、2条融资记录。高维年内累计数亿元不等于本轮金额；天序数千万元为近似量级，原文币种未明确，披露日期为2026-10-13。

2026-10-17 修订百奥几何2026-06-26融资记录的投资方角色：[公司原始披露](https://www.biogeom.com/zh/2026/06/26/百奥几何完成新一轮数亿元战略融资，以微观世/)列明联合领投、跟投与财务顾问。此次为历史记录补全，不是新增融资事件；金额与其他字段不变。

2026-10-18 根据[科创板日报10月17日采访回顾](https://api3.cls.cn/share/article/2507464?app=stib&os=ios&sv=202)，补充天鹜科技2026-07-13 A++轮的投资方角色：上海国投先导与国投创新联合领投、上海国投孚腾资本跟投。仅修订1条历史记录；金额、日期与公司数量不变，不新增融资事件。

### 2026-10-19 论文元数据修订

依照 [Nature 原始论文](https://www.nature.com/articles/s41586-023-06735-9)的署名与在线发表日期，修订 CP00230（Scaling deep learning for materials discovery）的作者拆分、机构、发表日期与验证状态。该记录同时存在于 cited-papers.csv 与 core-papers.csv：修订1条既有论文记录、2份CSV，没有新增论文；行数仍为1290与282。在线发表为2023-11-29，与2023年12月卷期分别保留。

### 2026-10-20 产业资料

根据[科创板日报原始报道](https://api3.cls.cn/share/article/2508541?app=stib&os=ios&sv=241)，新增元材新界1家公司、1条种子轮融资记录（数千万人民币，君联资本领投、小苗朗程跟投）。金额为近似披露，交割日与资金用途未知；归属矛盾的应用案例未采用。

根据[DOIT的AI4S论坛报道](https://www.doit.com.cn/computing/861318107402309.html)，修订中科曙光1条既有业务记录，补充机器学习力场与科学平台进展。模拟规模按企业介绍归属，不新增融资金额、估值或公司。

### 2026-10-21 递送研发合作

根据[新浪科技报道](https://finance.sina.com.cn/roll/2026-10-20/doc-inivvsvv6608915.shtml)，修订剂泰1条既有业务记录，保留公司10月19日公告与媒体10月20日报道的区别。首付款与最高11亿美元附条件里程碑分开；合作不计股权融资、已确认投入或疗效证据，不新增公司或融资行。

### 2026-10-22 科学工具研发更新

据[启明创投10月21日周报](https://www.qimingvc.com/cn/node/7698)，修订英矽智能1条既有公司记录，补充Pharma.AI科学工具与MCP连接的研发动态。该信息与原有CVC基金分别说明；周报日期不作为产品首发日，性能为企业表述，未独立复验，不新增公司或融资行。

### 2026-10-26 海外研发能力展示

根据[动脉网10月25日回顾](https://www.vbdata.cn/1519100998)，修订晶泰控股/XtalPi的1条既有业务记录，补充9月利雅得峰会上的计算药物设计能力展示。报道机构同时参与展馆组织，未披露新增签约或金额，不新增融资、合同或公司；历史交易金额的附条件性质保持不变。

### 2026-10-27 细胞疗法融资

据[动脉网](https://www.vbdata.cn/1519101324)与[投资界](https://news.pedaily.cn/202610/570819.shtml)10月26日对公司披露的报道，新增锋寻生物1家公司、1条Pre-A融资事件。亿元人民币为本轮约数，成立以来累计近2亿元不是本轮金额；新老投资方分别保留。上海法人地址与报道卡片江苏存在口径差异，不推定迁址。交割日和估值未知，IIT不等于获批上市，融资不证明疗效。

### 2026-11-02 补录与目录修订

补录既有公开资料：新增1家公司、2条融资事件，修订百奥几何1条公司记录。系列累计超1亿美元不等于A+本轮金额；本轮未披露时保持未知。论文活动与技术范式修订涉及1条既有文献的2份CSV投影，不新增论文。被引数零/空值沿用公开历史口径，不因工作簿序列化变化批量改写。

### 2026-11-10 融资记录

根据[融中财经](https://www.thecapital.com.cn/news/detail/125591)11月9日报道，新增清析智研1条天使轮融资事件并修订1条既有公司记录。近亿元为本轮披露约数；7月记录保留，两次金额关系未披露，不相加推算累计融资。披露日不等于交割日。

### 2026-11-11 融资记录

新增物原科技1家公司、1条天使及天使+两轮合并披露记录。[企业供稿报道](https://www.qbitai.com/2026/11/508991.html)提供交叉入口；超过1亿美元为两轮合计，不是单轮金额。实际完成日期及地点待核，不从融资推断物理仿真保真度。

### 2026-11-15 融资历史资料

根据[36氪硬氪11月13日采访](https://www.36kr.com/p/4067548192576389)，新增青葵智造1家公司、1条A轮融资记录。亿元是披露约数，非精确一亿元；总部、交割日和领投方未核实。AI设计、化学自动实验和数据回流按企业访谈归属，不作为独立性能证据。

### 2026-11-20 融资资料

据[元示科技报道](https://news.pedaily.cn/202611/572084.shtml)与[镁伽科技报道](https://news.pedaily.cn/202611/572077.shtml)，新增1家公司、2条融资事件，修订元示科技1条既有公司记录。近3亿元人民币及近2亿美元均为本轮约数；累计约6亿美元不是镁伽本轮金额，交割日期未知。融资不能作为模型或实验性能证据。

### 2026-11-25 综述资料

新增1条[地球系统科学映射综述](https://doi.org/10.3389/feart.2026.1940857)；4276条文献的题摘主题建模不代表逐篇全文核读或复现。原有20行保持不变。

### 2026-11-27 综述资料

补录[短至中期 AI 天气预报综述](https://www.nature.com/articles/s43017-026-00849-0)，核对公开元数据及摘要。该综述发表于 11 月 25 日，讨论同化、后处理、物理参数化及完整模型，并指出极端天气和物理一致性的评估难题。

### 2026-11-28 融资资料

据[华源智因融资公开报道](https://m.bjnews.com.cn/detail/1795658189129289.html)，补录 1 条天使轮融资，并更新 1 条现有公司记录。超亿元为本轮披露量级，实际交割日未知。保留 7 月种子轮；融资数字不用于推断研发效果。

### 2026-11-30 融资资料

补录 2 家公司、3 条融资记录，更新无界进化的最新披露，保留 6 月天使轮。[无界进化 Pre-A](https://shangdaovc.m.icoc.me/cn/h-nd-14889.html)为超亿元约数，[素源矩阵天使轮](https://api3.cls.cn/share/article/2547207?app=stib&os=android&sv=241)为数千万元约数。[律动造物披露](https://www.thepaper.cn/newsDetail_forward_34562985)按两轮合并记录，单轮金额未知。披露日期与交割日期分别理解。

### 2026-12-02 融资资料

补录天序智能 4 月 3 日披露的 [Pre-A 轮](https://www.thecapital.com.cn/news/detail/121914)，与 10 月披露的 Pre-A+ 轮分别记录。数千万元人民币是披露约数，交割日期未知。[投中网](https://www.chinaventure.com.cn/news/113-20261127-394223.html)另报律动造物种子轮，现有两轮合并披露的金额保留，单轮与合并口径之间的对应关系待核。共新增 1 条融资事件、修订 1 条融资事件及 2 条公司记录。

### 2026-12-05 研发合作

更新英矽智能 1 条公司记录，收录与 Hansa Biopharma 的研发合作公告。交易金额、进度和验证结果未披露。[合作方公告](https://www.hansabiopharma.com/media/press-releases/2026/hansa-biopharma-and-insilico-medicine-to-create-novel-ai-designed-enzymes/)

### 2026-12-07 目录更新

补录 1 家公司和 1 条融资事件。英集动力融资由[云岫资本供稿](https://www.36kr.com/p/4092065712667272)称为 C 轮，[投资界](https://vc.pedaily.cn/invest/466610.html)条目标题和字段称 C+ 轮。保留轮次差异，人民币亿元级为披露量级，交割日未知。

修订被引文献库 1 条既有记录 CP00627。[OpenReview 会议记录](https://openreview.net/forum?id=c8P9NQVtmnO)支持该论文发表于 ICLR 2021，[arXiv 预印本](https://arxiv.org/abs/2010.08895)首发于 2020 年。被引数保持原快照口径。

### 2026-12-08 融资资料

按[中国证券报披露](https://finance.eastmoney.com/a/202612073949227088.html)与[第一财经报道](https://www.yicai.com/brief/103470652.html)，补录开物纪 1 条 Pre-A 轮融资记录，更新其既有公司记录并保留 3 月天使+轮。近 1 亿美元为本轮披露的约数，交割日未知。公司披露的资金用途涉及研发装备及材料产业化，研究与工艺效果仍待验证。

### 2026-12-10 融资资料

新增愚公生物公司记录及 2026-12-09 披露的 A+ 轮。数千万元人民币是报道量级，交割日未知。国金鼎兴领投，毅达资本参投，长海资本担任财务顾问。 [动脉网](https://www.vbdata.cn/1519108587) · [投中网](https://www.chinaventure.com.cn/news/111-20261209-394399.html)

### 2026-12-12 多组学方法资料

新增 [多组学机器学习方法观点文](https://doi.org/10.1038/s42003-026-11413-3)。文中讨论数据整合、对照与外部验证。它与同日新闻解读指向同一来源。

### 2026-12-15 融资资料

根据[雷峰网报道](https://m.leiphone.com/category/industrynews/MF1JsriRmRwVBtm9.html)及[证券之星报道](https://wap.stockstar.com/detail/RB2026121400030229)，补录元材新界种子+轮融资，并更新 1 条既有公司记录。原种子轮保留。近亿元为本轮人民币披露约数，两轮累计超亿元，实际交割日未知。同日新闻整理的是同一融资事件。

### 2026-12-17 融资资料

据[上海证券报的公开报道](https://finance.eastmoney.com/a/202612143954684289.html)，百曜科技于 12 月 14 日披露完成连续两轮融资。按一次合并披露收录 1 条记录，保留历史轮次。该报道未给出两轮合计金额、各投资方对应轮次或具体交割日。

### 2026-12-18 融资资料

补录复创智源 1 家公司与 1 条种子轮融资记录。12 月 16 日为公开报道日期，金额及交割日未披露。投资方角色据简讯核对。[科创板日报报道](https://api3.cls.cn/share/article/2564200?app=stib&os=web&sv=849) · [融资简讯](https://finance.eastmoney.com/a/202612163956978870.html)

### 2026-12-20 综述目录

收录 1 条[材料发现观点文章](https://www.nature.com/articles/s43588-026-01077-8)。文章提出检查泛化、不确定性与实验验证的框架。来源类型为 Perspective，文中框架不等于已经通过独立验证。

### 2026-12-20 融资资料

据[动脉网](https://www.vbdata.cn/1519109909)与[投资界](https://news.pedaily.cn/202612/573385.shtml) 12 月 18 日报道，收录生鹜医药 1 家公司及 1 条种子轮记录。超亿元人民币为公开披露的下限，交割日期未知。

### 2026-12-22 综述目录

收录 1 条[二氧化碳电催化剂设计综述](https://doi.org/10.16516/j.ceec.2026-271)。期刊页面标注为接受稿，2026-12-21 优先公开。文章回顾机器学习、高通量筛选和密度泛函理论在催化剂设计中的应用，所述方法的实验验证需查各原始研究。

### 2026-12-23 综述目录

为[可信材料发现综述](https://doi.org/10.1038/s43588-026-01077-8) 补上 [arXiv 首版](https://arxiv.org/abs/2512.01080)及首次公开日期（2025-11-30），保留正式发表日期。

## 2026-12-25 书目元数据

依据 [Nature 论文作者署名](https://doi.org/10.1038/s41586-023-06185-3)，补全 CP00249 的华为云机构信息。该论文同时出现在[被引文献库](catalogs/cited-papers.csv)和[核心被引文献库](catalogs/core-papers.csv)，为同一条书目修订。

### 2026-12-29 融资资料

收录 [原子流融资](https://news.pedaily.cn/202612/573754.shtml) 和 [淇嘉科技 Pre-A 轮](https://www.vbdata.cn/1519111017)，共 2 家公司、2 笔融资披露。超千万元人民币为原子流披露的下限，字母轮次未知；数千万元人民币为淇嘉科技披露的约数。两笔实际交割日均未知。这两笔披露也收录于同日科学日报。

### 2026-12-30 融资资料

收录 [麦麦科技 A 轮](https://finance.eastmoney.com/a/202612293966605280.html) 和 [格物智研种子轮与天使轮](https://m.chinaventure.com.cn/news/113-20261228-394653.html)，共 2 家公司、3 笔融资。麦麦科技公开披露本轮人民币 2.4 亿元，同一事件进入当日科学日报。格物智研两轮同次披露，各为人民币数千万元。三笔实际交割日均未知。
