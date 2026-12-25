# 项目与工作记录

本目录收录 24 个独立项目。每个项目都可以单独下载、运行示例和测试。选题按工作领域分组，时间标注用于定位主要工作阶段。月份为 2026 年 11 月和 12 月。

[英文总览](README.md) · [时间线](HISTORY.md) · [复现记录](REPRODUCE.md)

## 阅读方式

项目记录区分原始研究、公开实现和验证范围。需要真实账户、私人档案、机构授权、在线模型或云端服务的步骤，用虚构输入和本地接口演示。示例结果不用于推断真实用户的行为或线上准确率。

## 消息与提醒

### [多平台接入与账号隔离](https://github.com/ethanShen1017/channel-onboarding)

`channel-onboarding`　11/02–11/24　[已验证版本](https://github.com/ethanShen1017/channel-onboarding/tree/70c05772d428ab9b13acba990ade031bd3c3ed20)

把初始微信接入、WhatsApp 最小可用版本、Telegram 文件路线和第二个测试账号的配置整理成一套演练。原始研究还比较过官方接入与桌面操作的适用范围。

先核对账号和工作区归属，再恢复同步。故障时回到最后完成的分页，重复消息不应触发第二次处理。演练只读取本地事件，真实平台授权要单独验证。

示例命令为 `python onboarding.py rehearsal.json`。本次通过 6 项测试。

### [语音、附件与表格回传](https://github.com/ethanShen1017/chat-attachments)

`chat-attachments`　11/16–11/24　[已验证版本](https://github.com/ethanShen1017/chat-attachments/tree/276bf5aecf491b4b11cbb0f6d4eb684f3ddee51f)

从微信文件接收问题扩展到三类通道，梳理了附件落地、后续消息引用、工作表修改、返回目标及重复处理。

验证文件归属、摘要与回传路由。示例对简单工作表中的数字做修改，并校验本地 WAV 文件。真实语音识别交给转写项目，复杂工作簿仍需另做兼容测试。

示例命令为 `python demo.py`。本次通过 8 项测试。

### [群聊归档与双语检索](https://github.com/ethanShen1017/chat-recall)

`chat-recall`　11/30–12/07　[已验证版本](https://github.com/ethanShen1017/chat-recall/tree/e05ce4560e871ac6f5f0c6aa18036a5296bbca29)

按群和消息编号建立 SQLite 归档。加入历史回填思路、写锁恢复、中英文日期条件和私聊中的跨群查找。

查询前验证当前会话和成员身份，关注同名群、成员退出与不可用的名单。演示只写入临时虚构消息，生产留存、加密和删除规则由部署者配置。

示例命令为 `node demo.mjs`。本次通过 19 项测试。

### [对话内定时提醒](https://github.com/ethanShen1017/chat-reminders)

`chat-reminders`　12/07　[已验证版本](https://github.com/ethanShen1017/chat-reminders/tree/4d1bff087d329fe4b6864e3fabc0bcc26efb3500)

把单次提醒、周期任务、暂停、恢复、取消和指定日期跳过统一到对话范围内。每个提醒与发起账号、会话、原始请求绑定。

重复创建应得到同一条记录。修改前重新检查归属和版本。跳过日期由执行端解释，示例只演示调度接口，不启动后台定时器。

示例命令为 `node demo.mjs`。本次通过 5 项测试。

### [紧急消息与电话提醒](https://github.com/ethanShen1017/response-escalation)

`response-escalation`　12/16–12/21　[已验证版本](https://github.com/ethanShen1017/response-escalation/tree/683a5b8cf5630bf1614fc10a797a1ea5a76c4c68)

研究私聊、群内提及、紧急事件和已回复状态如何共同决定提醒。分别记录通知请求、拨号请求、实际响铃、接听和播报。

示例按两分钟等待、日间窗口、全天紧急事件与每日次数限制回放。已回复则取消，重复事件不重置计时。程序只生成拨号意图，真实通话不在本次验证范围内。

示例命令为 `python demo.py`。本次通过 10 项测试。

## 文档与音视频

### [网页与文档正文整理](https://github.com/ethanShen1017/article-reader)

`article-reader`　12/07　[已验证版本](https://github.com/ethanShen1017/article-reader/tree/7ba172db6fe356b002f020cb1165dc631d1acc3f)

将文章输入从音视频任务中分离，保留文本清理、页面噪声过滤、链接类型统计和可选 PDF 提取。

只使用本地示例。若没有可用正文，应保留明确原因。HTML 演示已运行，PDF 适配器使用替身进行测试，真实 PDF 的抽取质量未复核。

示例命令为 `python reader.py examples/article.html --json`。本次通过 5 项测试。

### [语音、播客与视频英文转写](https://github.com/ethanShen1017/transcript-pipeline)

`transcript-pipeline`　12/07–12/15　[已验证版本](https://github.com/ethanShen1017/transcript-pipeline/tree/40f273e21b0cd34409355950e5aced2528d898d6)

将语音、播客、视频字幕等输入拆成原文转写、英文转换和输出整理。源稿与译稿分别记录状态，使单条失败可恢复。

演示中连续执行两次，同一批输入复用已验证的中间结果。重点检查翻译失败、原始输入离线和并发写入。外部模型、媒体下载和实际识别准确度没有在本次验证。

示例命令为 `python examples/make_demo.py`。本次通过 11 项测试。

完整准备步骤与后续命令见仓库内的快速开始。

### [文档交付与备份回读](https://github.com/ethanShen1017/document-handoff)

`document-handoff`　11/05–12/01　[已验证版本](https://github.com/ethanShen1017/document-handoff/tree/b7a457a8c5cf90badbcce62dfc01397e4d31bbf1)

把指定文件夹交付试验与后续研究资料归档连接起来。交付内容包括可阅读索引、附件清单、批次信息和可校验的备份。

同一附件被多篇文档引用时分别统计引用数和文件数。修改副本或归档后重新验证，检查能否发现漂移。演练使用本地目录，云端权限另行核验。

示例命令为 `python handoff.py publish examples runs sample`。本次通过 8 项测试。

完整准备步骤与后续命令见仓库内的快速开始。

## 研究与预测

### [研究摘录与证据整理](https://github.com/ethanShen1017/research-curation)

`research-curation`　11/30–12/01　[已验证版本](https://github.com/ethanShen1017/research-curation/tree/fce0d4f3a88a47dd0c03eae687ff8700da4f3254)

把历史压缩包与增量研究记录归一为可复查的消息、来源和引用关系。区分直接回复、文本推断和证据缺失。

检查漏采、时间异常、摘录偏移和原文关联。质量报告和人工复核队列分别输出，推断关系不能直接成为训练标签。

示例命令为 `python curate.py examples/events.jsonl`。本次通过 14 项测试。

### [个性化研报高亮回放](https://github.com/ethanShen1017/highlight-replay)

`highlight-replay`　11/22–12/15　[已验证版本](https://github.com/ethanShen1017/highlight-replay/tree/3fe61e1048b12b1cbb0b7ffc1979bf00c4fcc155)

从历史复现与多模型对照开始，分别考察近期样例、相似样例、投票一致性、可变主题清单和主动弃选。每位编辑只使用预测时已经可见的记录。

区分七天静默观察和离线回测。对早于人工选择、满 48 小时且可核实的样本计分，兼看命中数和覆盖。公开版用可重复的文本规则代替在线模型调用。

示例命令为 `python -m highlight_replay predict examples/trial.json --case s01 --editor e01`。本次通过 19 项测试。

### [反馈审核与自适应权重验证](https://github.com/ethanShen1017/feedback-gates)

`feedback-gates`　12/03–12/15　[已验证版本](https://github.com/ethanShen1017/feedback-gates/tree/a279c2f7e4bc85c3a25743ba90038ffa460f560c)

整理基础预测、个性化融合、评审意见和后续反馈学习。单独核对反馈是否成熟、候选顺序是否一致和投票是否完整。

先在训练集产生受约束的候选权重，再在独立时段与基线比较。输出建议和原因，任何结果都不会自动切换线上策略。

示例命令为 `python feedback_gates.py examples/round.json`。本次通过 13 项测试。

### [信息流采集与分享归因](https://github.com/ethanShen1017/digest-ingest)

`digest-ingest`　11/22–12/24　[已验证版本](https://github.com/ethanShen1017/digest-ingest/tree/aca03b7a5e8d276c617b19ee805fba75bd8e073c)

从分页读取、断点续传和重复过滤出发，关联摘要曝光记录与后续分享。补充按需回查原文、引用与附件发送前的证据检查。

同一内容可能经过多次曝光。分别核对首次、后续曝光和无法唯一归因的反馈，证据不足时留给人工检查。示例不抓取平台内容。

示例命令为 `python digest_ingest.py examples/feed.json`。本次通过 10 项测试。

### [摘要候选排序与上限分析](https://github.com/ethanShen1017/digest-ranker)

`digest-ranker`　11/23–12/24　[已验证版本](https://github.com/ethanShen1017/digest-ranker/tree/7f327e52e26a42524fbfaac51804b1860dcd4468)

研究原始展示顺序、文本特征、来源偏好和词项历史对候选排序的影响。后续版本还比较过特征消融、时间分折、冷启动和仅观察的候选策略。

公开实现提供 17 项特征、批次内成对学习、反馈延迟与滚动回放。先计算固定名额下可达到的理论上限，再与前几项基线比较。私人历史和训练权重均未发布。

示例命令为 `python demo.py`。本次通过 8 项测试。

## 购物与会话

### [购物选品、地址与模拟结账](https://github.com/ethanShen1017/shopping-workflows)

`shopping-workflows`　12/22–12/24　[已验证版本](https://github.com/ethanShen1017/shopping-workflows/tree/ba504ffecb67fc8c5a915bf36b0fe7644958d560)

从五类零售网站的可操作性比较逐步缩小到单站点试验。购物指令拆成用户范围、商品规格、件数、地址别名、预算、运费和最终总额。

确认只对当前报价有效。变价后重新核对，结果不明时先查回执。公开版保留解析和交易状态测试，使用虚构商品与收据，不包含真实商店操作或付款。

示例命令为 `node examples/compare.mjs`。本次通过 32 项测试。

### [隔离登录与凭据权限边界](https://github.com/ethanShen1017/session-policy)

`session-policy`　12/22–12/24　[已验证版本](https://github.com/ethanShen1017/session-policy/tree/ea6ccedcdb5e185f1c5102d1ab9235d308044525)

把对话请求、隔离浏览器执行、敏感资料保管拆成独立职责。明确按需开关机后必须重新观察当前身份，旧判断不能沿用。

仅接受预定义状态事件。遇到账号不一致、访问限制或本人验证时交回本人处理。公开版只实现决策，不接收密码、验证码或卡信息，也不模拟解除商户限制。

示例命令为 `python demo.py --json`。本次通过 12 项测试。

### [会话失效与超时报警](https://github.com/ethanShen1017/session-alerts)

`session-alerts`　12/24　[已验证版本](https://github.com/ethanShen1017/session-alerts/tree/94164c6ca35c76e3aa0484e071b1223e257d3b54)

将持续监测与可关机的执行端分开。恢复成功时保持静默，验证挑战、确认登出、身份异常与失联分别处理。

模拟验证提醒、十分钟后跟进和恢复。发送失败前持久化退避状态，避免连续轰炸。示例输出固定提示语，不连接真实私聊。

示例命令为 `python demo.py`。本次通过 16 项测试。

## 系统运维

### [多模型路由、上下文与余额告警](https://github.com/ethanShen1017/model-ops)

`model-ops`　12/17–12/24　[已验证版本](https://github.com/ethanShen1017/model-ops/tree/bde034b2f15df124013fea5cbc836e79b6849a12)

整理日常对话、辅助任务、语音、图片和定时任务的能力需求。保留两种主备组合，区分上下文预留、提前压缩、压缩失败和服务故障。

使用虚构提供商状态验证主备顺序、余额未知、故障聚合和只读查询。策略示例不代表当前线上配置，也不会读取密钥、实时余额或群聊原文。

示例命令为 `python -m model_ops status examples/snapshot.json`。本次通过 16 项测试。

### [多通道运维看板](https://github.com/ethanShen1017/operations-dashboard)

`operations-dashboard`　11/25　[已验证版本](https://github.com/ethanShen1017/operations-dashboard/tree/ae6c136a124aa9452424c79a9a4791cf860a3d0e)

把主机、通道连接、监听器、最近消息和检查时间分别展示。看板可输出 JSON 或可离线打开的 HTML。

在示例中模拟监测中断和恢复。过期数据要标为待核实，避免把未知状态算作正常或零故障。公开版没有真实监控地址。

示例命令为 `python dashboard.py`。本次通过 8 项测试。

### [云实例生命周期管理](https://github.com/ethanShen1017/instance-control)

`instance-control`　11/26–12/10　[已验证版本](https://github.com/ethanShen1017/instance-control/tree/197c1f158f830d1921bd2f781749c5b6aa73f730)

从 CPU 实例部署与恢复手册扩展到中英文私聊控制。把状态查询、启动、停止、权限与执行结果核实分开。

通过模拟后端检查发件人和目标范围、重复请求以及超时后重新读取状态。公开示例不能开关真实机器，也不包含任何云凭据。

示例命令为 `python control.py`。本次通过 7 项测试。

### [云服务器迁移与验收](https://github.com/ethanShen1017/migration-audit)

`migration-audit`　12/20–12/21　[已验证版本](https://github.com/ethanShen1017/migration-audit/tree/2a5ed052956029262c0350a6017d14a77c3d856e)

把 4 GB 到 8 GB 的实例替换和独立计算节点的数据整合分成两条验收路径。记录快照、静态地址交接、服务恢复、定时任务和回滚顺序。

先冻结副本再核对文件摘要和数据库。将新增、变更与缺失单独记录。仅有索引的历史资料不能视为原件已恢复。示例在本地构造差异，不操作云资源。

示例命令为 `python demo.py`。本次通过 7 项测试。

## 专题研究

### [融资事件与证据核对](https://github.com/ethanShen1017/deal-evidence)

`deal-evidence`　11/03　[已验证版本](https://github.com/ethanShen1017/deal-evidence/tree/42bf9f79397c4fb360f175bc05614c770f5c921c)

融资资料分为核心记录和扩展记录。逐一核对事件主体、日期、信息来源和交易阶段，区分正式披露与媒体报道。

先运行核心模式，再对照扩展模式。观察重复事件和不同交易阶段如何影响统计，避免将意向金额当成已交割金额。公开版只演示研究方法。

示例命令为 `python deals.py`。本次通过 7 项测试。

### [招聘岗位变化与覆盖核查](https://github.com/ethanShen1017/hiring-signals)

`hiring-signals`　12/14　[已验证版本](https://github.com/ethanShen1017/hiring-signals/tree/1d8a95886093686ac96fd04f158d1fb99ed27c49)

研究招聘页面在不同采集日的变化，区分真实新增、岗位编号变更、暂时缺页与岗位关闭，并记录哪些判断需要进一步复核。

把来源端声明的岗位总数与本地完整正文数量分开。设置延迟确认与异常下降保护，避免把采集不完整误判为招聘收缩。公开资料中没有真实公司或个人名单。

示例命令为 `python review.py`。本次通过 12 项测试。

### [模型用量与开发成本评估](https://github.com/ethanShen1017/usage-benchmark)

`usage-benchmark`　11/10　[已验证版本](https://github.com/ethanShen1017/usage-benchmark/tree/e286bc6255a6406ac57bc10d85a9a2b4d7fe74a2)

以相同的小型游戏开发任务作为比较单位，拆分接入、规划、编码、验证和汇报阶段。另行记录等待时间、失败重试和不可见用量。

先筛选通过功能和反例检查的运行，再比较耗时和用量。缓存命中不能重复计入输入，估算费用与账单金额分栏。没有对任何真实服务商给出成本排名。

示例命令为 `python benchmark.py`。本次通过 7 项测试。

### [二维轨迹预测与三维迁移](https://github.com/ethanShen1017/trajectory-prediction)

`trajectory-prediction`　11/17　[已验证版本](https://github.com/ethanShen1017/trajectory-prediction/tree/c4612d3b0969529d50a9409876c3e81ddbf5cbcb)

两份算法说明区分候选排序、连续位移回归和后续研究构想。三维扩展涉及坐标统一、特征、输出维度和评估指标。

用合成运动轨迹比较速度先验与不同残差权重，并观察平均和末端位移误差。保留二维方法与三维设想的区别。没有原始模型权重或三维实测结论。

示例命令为 `python motion.py`。本次通过 7 项测试。
