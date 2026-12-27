# Remote Labs · Evidence Notes

真实硬件、数字仿真与桌面软件分别标记；未证实的接入费用、等待时长、个人资格和自动化权限均为未知。

## LabsLand Electronics Hive

- **verified_at**: 2026-09-28T11:28:47.803630+08:00
- **source_urls**: ["https://labsland.com/en/labs/electronics-hive/", "https://labsland.com/pub/docs/experiments/hive/user/en/using_instruments.html", "https://labsland.com/pub/docs/experiments/hive/user/en/taking_measurements.html", "https://labsland.com/pub/docs/experiments/hive/hive-node-reference-documentation.pdf"]
- **hardware**: 继电器连接真实元件并测量；不是纯模拟
- **interface**: 浏览器仪器界面；Perform Measurement执行物理测量；示波器CSV导出已核（参考文档§4.1.7）
- **feedback**: 用户可依据测量修改电路再次提交；无已核自主agent闭环成绩
- **timing_evidence**: §4.2区分用户取得结果UPRT与包含清理的节点处理HPRT；繁忙时增加排队。表4.1/4.2为2023年5月测试，不外推当前延迟。

## Model Hardware Standard：有限研究预览

[Anthropic原始公告](https://www.anthropic.com/news/model-hardware-standard-research-preview)发表于2026-08-27，本次2026-10-23补充核验，不是当日新发布。该方向提供设备元数据、标准读写和安全限制接口，可经MCP、CLI或代码接入，但依赖可编程硬件与驱动。它是协议和集成方向，不是公开可预约的远程实验设施。

原页描述有限研究预览、首批伙伴及等候名单；未来开源不等于已经开放。设备控制案例不证明通用自主科研闭环。官方集成缩时说法缺少匹配样本和对照，不能视为性能保证。费用、许可、访问资格及排队时间均保持未知，不能解释为免费或允许自动化访问。


## Allen Telescope Array：现场部署报道

[NVIDIA原始报道](https://blogs.nvidia.com/blog/ai-joins-the-search-for-extraterrestrial-signals/)发表于2026-10-30；上游证据核查为2026-11-03，本目录于2026-11-04补入。公司报道描述真实望远镜现场部署：Nexus共享仪器、计算资源与管线状态，Holoscan提供实时数据通路。其自然语言协调与专用集成不等同于截图GUI控制，也不是数字仿真实验。

报道包含校准、数据纠错与实时脉冲星检测，但没有给出新检测触发下一次观测的完整闭环轨迹或条件完整的自主性、迁移及性能对照。因此不采用“数周或数年缩至数小时”的效率主张，不据此宣称通用自主科研闭环或独立复现。读者可先看原文的仪器状态协调与实时处理两节，分别核对控制机制和科学反馈证据。

这是公司现场报道，不是原始对照论文。公开预约、个人资格、自动化权限、费用、排队及实验时长均未知；现场部署不能作为开放接入证明。本说明由AI辅助整理，推荐不代表维护者已读完或完成复现。

## Computational Discovery MCP

[Google 官方更新](https://research.google/blog/empirical-research-assistance-era-from-nature-publication-to-catalyzing-computational-discovery/)：2026-11-03新增获准用户的 MCP 接入，网页仍可用；2026-11-11核查。计算科研工具，不是远程实物控制证据。资格需批准，费用、排队、实验/分析时长与集成人时未知。

## NSLS-II HXN：真实成像驱动的后续测量

[Brookhaven官方新闻](https://www.bnl.gov/newsroom/news.php?a=223173&btw=1)发表于2026-11-04，2026-11-12核查。SYNAPS-I在HXN用新取得的真实图像选择兴趣区域，再进行高分辨率物理测量；报道描述该段无人介入。另一芯片重建演示的吞吐率不能当作此集成流程的端到端时延。

证据是设施官方演示报道，不是独立复现。设施专用集成不等于公众可用的通用API或GUI；个人资格、自动化许可、排队、实验时长、费用和集成人时均未知。

## ATA / Stelline 证据补充（2026-11-13）

[官方项目页](https://stelline.space/)补充已有ATA案例：现场数据进入CyberEther处理与可视化，Nexus负责专用集群编排。这不是新论文或新开放服务；不证明截图GUI控制或检测后改变观测的闭环。个人资格、费用、排队时间和接入工时未知。

## TART：射电测量与成像接口

[论文](https://arxiv.org/abs/2611.02313)与[项目站](https://tart.elec.ac.nz/)记录浏览器与 REST API 共享后端，以及加纳台站真实历史数据的成像示例。专用算法持续校准，论文未给出由代理依据新测量改变后续观测的实证。公开数据读取与认证配置分别说明；访问资格、排队和费用未知。证据核查日期为 2026-11-20。

## ESO VISTA / 4MOST

ESO 公告确认五年光谱巡天开始。运行计划描述如何根据新光谱的信噪比或红移调整后续曝光。公开资料支持区分实机巡天、设计反馈与已测的自主代理闭环。个人接入资格、费用和当前等待时间未知。

[巡天公告](https://www.eso.org/sci/publications/announcements/sciann17825.html) · [运行计划](https://www.eso.org/sci/observing/PublicSurveys/docs/4MOST/VIS-PLA-4MOST-47110-9220-0002_4_00_4MOST_SMP_Front-endOperations_signed.pdf#page=18) · [访问政策](https://www.eso.org/sci/observing/PublicSurveys/4MOST_Policies.html)

## Qibocal MCP

[公开接口草案](https://github.com/qiboteam/qibocal-mcp)依赖已有主机、设备驱动和操作者设置。公开示例支持模拟接口验证。[Qibocal 论文](https://arxiv.org/abs/2410.00101)中的真实装置反馈使用专用流程，未核到 MCP 代理自主标定的真机测量。使用资格、排队时间及费用未知。证据核查日期为 2026-11-29。

## UCLA RemoteRF

UCLA 实体软件定义无线电台架。 UCLA 的公开流程列出账号、预约、访问权限与校内网络或 VPN。跨站目录的设备组默认不公开，部署者可自行开放特定组。预约时段内可通过 Python 操作获授权的设备。 论文展示实体无线电样本用于微调译码器，未报告可复核的逐轮自主仪器决策。 预约单位 30 分钟。架构论文图 5 的同一跨太平洋 USRP 查询中，直连和中继的中位数分别为 204.2 和 307.3 毫秒；给定配置的采样时间约 64 毫秒。当前资格、排队、费用、部署工时和完整实验用时未知。 证据核查日期为 2026-12-14。

[UCLA 站点](https://remoterf.net/deployments/ucla/) · [站点接入](https://wireless.ee.ucla.edu/remoterf/) · [全球目录](https://remoterf.net/deployments/) · [架构论文](https://arxiv.org/html/2612.12615v1) · [概览论文](https://arxiv.org/html/2606.22161v2)

## GOATS × Gemini Program Platform / AEON

Gemini、LCO 与 SOAR 望远镜。 文档说明获批计划可读取 Gemini 的预定义观测。GOATS 经 TOM Toolkit 支持提交 LCO 与 SOAR 观测。该版本的 Gemini 直接和自动触发仍依赖 GPP 支持。 观测状态与文件可返回，研究者可交互分析。作者示例未核验代理自主调整后续曝光。 论文触发至文件可取包含多个环节，不能拆成当前排队、曝光或分析时间。

[原始来源 1](https://goats.readthedocs.io/en/26.10.0/trigger_gemini.html) · [原始来源 2](https://goats.readthedocs.io/en/26.10.0/appendices/trigger_aeon.html) · [原始来源 3](https://arxiv.org/html/2606.28645)

## Argonne APS/CNM 26-ID SYNAPS-I

26-ID 硬 X 射线纳米探针。 Argonne 报道自然语言前端通过设施专用集成调度显微测量。 人员装样并划定目标，现场图像经重建分割后决定下一扫描区域，较高风险步骤需人工批准。 机构描述重建达秒级。分项延迟、接入资格及排队未知。

[原始来源 1](https://www.anl.gov/article/a-new-kind-of-microscope-agentic-ai-turns-simple-language-into-selfguided-experimentation) · [原始来源 2](https://www.alcf.anl.gov/news/argonne-puts-genesis-mission-work-its-first-year)

## SAO RAS Astro-M

由两台 10Micron 与三台 Astrosib 组成的五镜阵列。 作者报告两台 10Micron 已例行运行。三台 Astrosib 仍需组网与调试，统一调度尚待实现。 焦点由新取星像估计，天气可中止观测。夜间运行由人员启动。 两至三小时是报告所述的重对焦间隔。单次操作时间和公众接入条件未知。

[原始来源 1](https://arxiv.org/html/2612.08299v1) · [原始来源 2](https://arxiv.org/html/2612.08312v1)

## KLA iMicro / Tango Controls

商用 KLA iMicro 实体纳米压痕仪。 独立工作站经实验室局域网连接仪器工作站，后者执行原厂软件操作并导出结果。 论文报告远端薄膜测试的 10 组共 40 个压痕均取得有效导出值。主实验另有初始人工批准和按实测结果选点。 论文所述主实验前八轮各 19.8–22.7 分钟为决策到登记的综合时间。远端测试的独立时延、公开接入与费用未知。

[原始来源 1](https://arxiv.org/abs/2612.11787v1)

## Osprey / LCLS, FACET-II and ALS

LCLS、FACET-II 和 ALS 实体加速器。 作者使用共享的 EPICS 与 Xopt，分别结合 Badger、定制 Python 和 APEX。 现场测量用于判断重试、推进或调参。人员批准并可回退。 FACET-II 五次完整启动各 16–24 分钟。设施排队、分项分析时间、公开接入和费用未知。

[原始论文](https://arxiv.org/html/2612.12438v1)

## NCU TOM and the Lulin One-meter Telescope

- **verified_at**: 2026-12-12
- **source_urls**: ["https://tom.astro.ncu.edu.tw/about", "https://arxiv.org/pdf/2612.16274v1"]
- **hardware**: 鹿林一米望远镜为真实设备。NCU TOM 页面将跨太平洋两米望远镜列为后续设备。
- **interface**: 官方 TOM 页面列出目标管理、观测排程、测光和实时告警。论文记录的是程序向 Slack 转发告警与人员操作望远镜的流程。
- **feedback**: 研究人员依据图像和光度分析审核通报。论文未证实由 TOM 自动执行观测或依据结果自动重排任务。
- **timing_evidence**: EP250421a 从告警到首次光学观测为 27 分钟。作者报告多数通报在观测结束后一小时内提交，包含分析与审核。当前排队、费用和自动化权限未知。

## NEOfixer

为真实天文观测站提供候选目标优先级。站点自身决定排程和观测。

依据小行星中心新发布的测量更新轨道解和观测优先级。参与站点可以通过网页或 API 反馈计划与结果。

站点提交测量后，新数据可进入后续的轨道拟合。排序考虑可见性、紧迫性及观测对改善轨道解的预期贡献。

官方说明所称通常数分钟适用于新数据到优先级更新。站点排队、曝光、分析和接入费用暂无可核数字。

[亚利桑那大学 NEOfixer FAQ](https://neofixer.arizona.edu/faq)

## Rubin Prompt Products

告警基于 LSSTCam 的真实巡天曝光和差分检测。官方状态页仍将完整曝光、差分图及模板图列为未开放。

社区 broker 可公开获取告警包，含候选附近的小图。2026-11-30 开放的 PPDB 目录内容可公开使用，查询经受限的 Rubin Science Platform。

用户可将候选告警用作复核或后续观测的输入。资料未确认此入口可操控望远镜或自动触发曝光。

官方访问说明规定 PPDB 在告警分发后 24 小时内更新。后续观测的排队、曝光及分析用时，以及费用和接入工时均未知。

[产品状态](https://prompt-products.lsst.io/) · [访问政策](https://prompt-products.lsst.io/access/index.html) · [官方 broker 清单](https://rubinobs.org/for-scientists/data-products/alerts-and-brokers)

## CTAO Observation and Data Access

官网介绍 CTAO 阵列。晨读论文的大气标定演示使用独立的拉曼激光雷达原型。

机构资料区分观测提案、阵列排程和数据产品。外部用户直接控制激光雷达或取得原始剖面的条件未知。

官网将实时告警描述为排程调整的输入。该设计在常规观测中的自动执行情况待核。

当前资格、费用、排队、曝光、分析及集成工时未知。

[计算与数据说明](https://www.ctao.org/emission-to-discovery/data-and-computing/) · [科研人员入口](https://www.ctao.org/for-scientists/)

## SuperBIT Flight 728NT

2023 年 SuperBIT 气球望远镜。

CSBF 任务页提供历史轨迹和最后定位。论文记录飞行期间的文件回传及失效后的备用通信。

已报告历史回传和链路切换。公开资料未确认外部用户可控制设备，也未确认回传触发了观测计划变更。

作者报告平均文件下传速率为 16 Mbps。任务已经结束，外部接入条件和历史追测周转用时未知。

[任务轨迹](https://www.csbf.nasa.gov/map/balloon10/flight728NT.htm) · [作者的通信报告](https://arxiv.org/html/2612.24798v1)

## Rubin Target-of-Opportunity Follow-up

Simonyi Survey Telescope 与 LSSTCam 的真实观测。

设施技术记录描述外部告警接收和台内专用排程，并列出真实与模拟告警的测试。

S251112cm 追测经台方批准。外部人员能否自行接入排程，以及资格、工时和费用均未知。

初次曝光后按候选筛选条件分析。候选公开周转无法拆分为计算与人工审核用时。

本案触发至首轮观测约 2.5 天，单次曝光 30 秒，初批候选约 45 天后公开。数字只描述本案。

[设施技术说明](https://rtn-098.lsst.io/RTN-098.pdf) · [台方追测记录](https://www.rubin.community/t/update-rubin-too-observations-of-gw-candidate-s251112cm/11419) · [观测论文](https://arxiv.org/html/2612.27087v1)

## Roman Commissioning Data in MAST

Roman 太空望远镜广域仪器的真实调试观测。

MAST 提供网页和编程查询。复查时显式指定调试数据范围，并记录产品版本。

官方手册称 2026-12-08 起，调试及科学数据在处理入库后公开。观测申请、远控权限和排队条件未由本案例验证。

公开档案用于重新分析历史曝光；早期 Prompt 产品可能由后续处理版本替换。

RomanXYZ II 在该试验区使用 78 次 G150 光栅曝光，总曝光约 5.8 小时。观测排队及数据入库周转时长未知。

[MAST 档案手册](https://outerspace.stsci.edu/spaces/Roman/pages/473858394/Quick%2BStart%2BGuide) · [观测论文 §II.1](https://arxiv.org/html/2612.27363v1)

## CAL-Pathfinder

伯克利研究组在建的集总元件轴子探测器。

作者技术案例记载 Python、GUI 和 MCP 接口用于电磁仿真。实体仪器的外部远程接入权限未知。

作者报告使用仿真辅助磁场抵消线圈设计。仪器首测在案例发表时计划于 2027 年初进行。

排队、实测、分析周转、接入工时及运行费用未知。

[伯克利研究组](https://physics.berkeley.edu/research-faculty/salemi-group/research/lumped-element-axion-detection) · [作者技术案例](https://www.anthropic.com/research/will-claude-discover-dark-matter)

## PANOSETI 帕洛马原型

论文 §2 记录帕洛马山当时运行四台真实原型望远镜。

论文记载可远程控制防护外壳。全自动观测列为后续目标，外部研究者提交、运行和结果导出权限未知。

校准论文公开了夜间背景触发率和相机读出模式的差异。

纳秒量级是相机采样参数。排队、单次观测与分析周转、接入工时及费用未知。

[UC San Diego 项目页](https://panoseti.ucsd.edu/) · [仪器论文 §2](https://arxiv.org/html/2612.37050v1#S2)

## Hat Creek ALPACA 与 Allen Telescope Array

ALPACA 是已独立运行的 138 单元宽场 L 波段阵列。台方展示了 2026 年 5 月调试期间用实际观测数据生成的银河盘中性氢图。

设施使用射电信号处理硬件和 GPU 成像。外部命令、数据导出及使用资格未知。

由 ALPACA 检出短暂事件后交 ATA 缩小定位范围的联动仍在开发，台方未公布端到端触发实测结果。

排队、单次追测、分析周转、接入工时及费用未知。

[SETI Institute 公告（2026-12-22）](https://www.seti.org/news/new-radio-instrument-at-hcro-expands-the-search-for-brief-signals-from-space/)

## Argonne APS 12-ID-B 远程操作

APS 12-ID-B 实体 X 射线束线支持远程 SAXS/WAXS 与掠入射几何测量。外部团队需申请通用用户机时、准备并寄送样品。

设施文档记载 SPEC 和 specGUI 控制、实验日远程指导及 Globus 或 APS FTP 数据获取。

设施提供实时一维与二维数据查看。自动代理权限和接口覆盖范围未知。

安全评估表须在实验日期前 7–10 天提交。排队、运行、分析、接入工时及费用未知。

[远程流程](https://12idb.xray.aps.anl.gov/RemoteOp.html) · [实时查看器](https://12idb.xray.aps.anl.gov/RTDataViewer.html) · [束线配置](https://12idb.xray.aps.anl.gov/BLSetup.html)
