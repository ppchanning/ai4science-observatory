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

UCLA 实体软件定义无线电台架。 预约时段内可通过 Python 操作获授权的设备，部署者可以单独配置设备组访问。 论文展示实体无线电样本用于微调译码器，未报告可复核的逐轮自主仪器决策。 每个预约时段 30 分钟。论文的历史排队观察仅覆盖当时已有预约；当前可预约性、费用和个人资格待核。

[UCLA 站点](https://remoterf.net/deployments/ucla/) · [论文 v2](https://arxiv.org/html/2606.22161v2)
