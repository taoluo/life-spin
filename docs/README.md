# LifeLoop 产品设计总览

**今天的行动服务于哪个目标？回头看，上次采用的办法真的有用吗？** 日常先把下一步和等待对象留在原文。每隔一段时间，用实际结果重新决定哪里值得投入，哪里可以少做。普通笔记可以只有正文，承诺从一个复选框开始。日期、项目、人物和外部提醒都按需补充。

[为什么迁移、保留了什么、还缺什么](SILVERBULLET-TO-VSCODE.md) · [场景与覆盖](#场景与覆盖) · [从申请到确认](#从申请到确认) · [关键行为](#关键行为) · [取舍与扩展](#取舍与扩展) · [验收标准](#验收标准) · [设计文档地图](#设计文档地图) · [Apple 同步沿革](#apple-同步沿革) · [历史评审](#追溯历史评审)

**最短用法**　记下来 → 今天选一件并打开 → 停下时留一句或直接收工。一次回看可以只约日期，需要主动跟进交付时再加承诺。日记、研究和表格保留一个原件。AI 按[当前问题](plans/2026-12-16-goals-and-feedback-design.md#按问题组织)协助，所有步骤都可以单独用。

**2026-12-27 设计与验收范围**　LifeLoop 管承诺、等待、回看以及与原文的关联。外部系统里的业务数据继续在那里维护。两个键盘入口和六组默认键保持不变。[手机资料转任务与来源关联](plans/2026-12-26-source-handoff.md)已完成部分真机验证，见[验收记录](CAPABILITY-MATRIX.md#2026-12-26-资料转行动与提醒核对)。本页涵盖基于 `2d7b707` 的后续工作区版本。部分功能只在特定构建中验证过，核对时请匹配版本号和安装包摘要。

| 想做什么 | 从这里开始 |
| --- | --- |
| 现在就用 | [十五分钟上手](USER-GUIDE.md#1-十五分钟上手) · [隔离样例](../examples/demo-vault/START-HERE.md) · [常用快捷键](plans/2026-12-14-keyboard-design.md) |
| 想回顾生活和长期目标 | [兴趣与休闲](plans/2026-12-16-goals-and-feedback-design.md#日常执行与长期培养) · [长期培养与自我照顾](plans/2026-12-16-goals-and-feedback-design.md#长期培养与自我照顾) · [规划与回看](plans/2026-12-15-long-horizon.md) |
| 在目标之间取舍或迟迟无法开始 | [比较目标](plans/2026-12-16-goals-and-feedback-design.md#不同目标挤在一起时) · [先跟进一件事](plans/2026-12-16-goals-and-feedback-design.md#从拖延到一次可核对的行动) |
| 了解表格、研究和健康数据的分工 | [一件事放在哪里](plans/2026-12-16-external-tools-design.md#一件事放在哪里) · [时间与健康工具](plans/2026-12-16-external-tools-design.md#时间与健康工具选型) |
| 从旧版升级或连接手机 | [迁移取舍](SILVERBULLET-TO-VSCODE.md) · [手机交接](plans/2026-12-26-mobile-handoff-design.md) · [同步沿革](#apple-同步沿革) |
| 判断一项需求是否已满足 | 下表按用户目的归类。[需求编号原文](plans/LifeLoop_Action_Loop_UX_Consolidated_Addendum_v2.md#sec-3)保留每项设计的细节 |
| 核实某一版本的实际表现 | [能力与证据](CAPABILITY-MATRIX.md) · [手机捕获验收](CAPABILITY-MATRIX.md#2026-12-15-手机捕获日历关联和窗口检查) · [扩展命令与默认配置](../packages/vscode/package.json) |

## 场景与覆盖

**直接支持** 表示扩展已有对应流程。**组合支持** 需要原生编辑器、Foam、普通页面或外部应用共同完成。**部分支持** 表示还有具体步骤或使用条件没覆盖。三者都要另看验证范围。表中的字母和数字对应原设计编号。

| 我想做的事 | 现在怎么完成 | 边界与未满足的部分 |
| --- | --- | --- |
| 培养表达和倾听，或想休息一下 | **组合支持**　[成长与自我照顾](plans/2026-12-16-goals-and-feedback-design.md#长期培养与自我照顾)用普通笔记保留不同场景的经历，按本人意愿回看、对练或减负 | 没有自动评分、诊断或私密日记采集。只在本人愿意时才建立回看或任务 |
| 不打断手头工作，先记一句或一段原文 | **直接支持**　Capture 写入 Inbox，Capture Here 就地补充，选区捕获保留摘录和出处 | 来源是当时的快照。只有普通 Capture 可恢复最近一次失败的输入。A2、B3、E4 |
| 逐条决定做什么，暂时拿不准就跳过 | **直接支持**　Process Inbox 可转任务、加项目链接、归档、跳过或打开原文 | Processed 表示已整理，其中的任务仍可未完成。重新进入会重读待处理项，不保存跨会话游标。A2、B1 |
| 只记得关键词，忘了文件放在哪里 | **组合支持**　VS Code 全文搜索与 Quick Open 找资料，Foam 查反链和标签，Find Task 按状态找任务 | 同名任务看路径、上级标题和行号。没有单独的精确项目或联系人筛选。Why here? 只解释 Today 与 Actionable。B6、C2、E6 |
| 从项目或会议记录找下一步 | **直接支持**　Project Preview 分列项目页任务与跨页相关任务。可加行动、暂停、恢复，关闭前核对未完事项 | 项目页以 `tags: project` 标识。链接不改变归属，页面缺行动也不能证明整个项目停滞。B1、B8、C3–C4 |
| 选今天要做的事，计划变了就调整 | **直接支持**　Plan Today 分开到期、安排、旧计划和等待中的期限。可从 Backlog 选一件，用 Quick Reschedule 改期 | 改安排不动期限或日历。Upcoming 只看未来可执行任务，双日期按范围内较早的一天列一次。A1、B4、E1 |
| 不知道怎么开始，或临时被打断 | **直接支持**　改写任务、拆一个子项、选 Now、记 Progress 或一句 Next 提示 | 回到编辑位置用 Go Back，回到搜索用 Return to Last Find，回到选定任务用 Return to Now。重启后靠原文和提示恢复。A3–A4、B5、C7、E2–E5 |
| 已发出请求，等回复时还想主动跟进 | **直接支持**　原件标 Waiting，另建独立跟进并排期，收到结果后再决定完成或继续 | 子任务会继承等待。Someday 仍是开放事项。B2、B9、E7 |
| 决定不再做，保留原文备查 | **直接支持**　Task Actions 里搜 `cancel`。从 Find Task 的 Cancelled 找回并 Reopen | 只取消本项，不计成果。已有 Apple 绑定先明确解除，保留外部原件。Inbox 仍需整理。见[取消与重新打开](plans/2026-12-15-week-cancellation-agenda-design.md#放弃一项任务) |
| 会前找上次谈话，会后兑现承诺 | **部分支持**　Person Context、生日与重联提示可单用。带日历绑定和直接人物链接的任务可做简报，未完成时可分步收尾 | 只有可靠日期的明确 Interaction 才计入联系。无记录只说明未知。日历不可用时单独看人物页，会后命令按记录当天写日记。C1、C5 |
| 晚上收尾，几天没维护也能重来 | **直接支持**　Close Today and Plan Tomorrow 先看截至明天的正式期限，直接回车收工，或给 Now 留一句提示。周回顾可原地处理 Waiting、Someday 和暂停项目 | 不自动顺延旧计划。Weekly Focus 用普通文字或链接表达重点，不复制任务或维护执行顺序。B7、B9、E8 |
| 补做上周回顾，核对当周成果 | **直接支持**　Weekly Review 和 Review Period Facts 可选本周、上周、指定日期或页面所在周。后者汇总有日期的完成和明确互动 | Freeze 按页面周次取完成项，开放任务、项目和 Inbox 是冻结时的现状。提醒未返回完成日期时可能记入观察日。也缺少可靠的创建与整理时间，无法还原完整历史。C2、C6 |
| 半年后想起一件事，找回当时的判断 | **直接支持**　[Review This Page Later 和 Life Overview](plans/2026-12-15-long-horizon.md) 允许普通页约一次或周期回看，汇总正式期限和目标，保留实际判断和结果 | 不打卡，不统计等待时长，不推断进展。回看仅在插件内显示。任务的 Plan Ahead 可用于提早准备 |
| 请 AI 从短期任务和长期目标中帮忙取舍 | **组合支持**　[只读工作流](plans/2026-12-16-goals-and-feedback-design.md#按问题组织)按所选资料准备阶段目标、方案比较、试验复盘、日常简报、回顾或提案。可以给已有 Agent，也可以明确选择命令行工具生成草稿 | 默认仅本地预览。提案包含所选全文。没有自动改期、写回、外发提案或默认加载的定时任务 |
| 排计划时核对日程 | **部分支持**　Today 和命令面板可看今天、明天或本周的[只读议程](plans/2026-12-15-week-cancellation-agenda-design.md#规划时看日程)。日计划按当前日期直接查看，Esc 返回 | 只查本库专属日历的单次事件。Calendar 退出时，已确认的 iCloud 连接和 EventKit 完整权限可用于只读议程。其他日历和重复系列仍在 Calendar 核对。D1 |
| 在手机上记下想法或待办 | **部分支持**　专属备忘录文件夹的笔记进入 Inbox，整理后停止同步。专属提醒清单可把新提醒导入为已绑定的任务 | [手机捕获](plans/2026-12-15-mobile-capture-design.md)依赖 Apple 先把内容送到 Mac。旧连接需明确启用提醒导入。普通任务的截止日期不会自动变成提醒时间。A6 |
| 把已有日程变成一个行动 | **部分支持**　[Link Calendar event…](plans/2026-12-15-mobile-capture-design.md#主动关联日历事件) 可把本库专属日历的单次事件转成 Inbox 任务，或关联已有开放任务 | 新建任务会同步标题，关联原任务保留独立标题。时段由日历管理，会议结束不会完成任务。其他日历和重复系列仍在范围外。D4 |

日常入口保持简单。在 Markdown 里用 **Quick Actions** 决定下一步，用 **Task Actions** 处理光标所在的单条任务。可直接输入动作名搜索。先看 Today、Inbox、Projects，按需展开 Linked Tasks、Person Context 和 Mentions。

**怎样衡量维护成本**　先看每次使用要做多少决定。日常排期可以直接选明天，回顾从 Quick Actions 进入，会后整理取消时保留已完成的步骤。规划字段、Foam 查询、模板和脚本属于低频配置，可以让 AI 起草并由本人核对。日常使用不要求记住这些语法。启用同步、确认期限和对外发送仍由本人决定。

编辑器里的补全、悬停、诊断、Quick Fix、预览、只读结果和冲突对比沿用原生控件。普通模板交给 Foam，上手用指南和 Demo。这样覆盖了 [V1–V10 的主要目的](plans/LifeLoop_Action_Loop_UX_Consolidated_Addendum_v2.md#sec-7)，独立 Context 面板、通用向导等仍需单独证明价值。键盘、取消、焦点返回和失败后保留输入是贯穿所有入口的要求（K0、A5、E10）。

## 从申请到确认

在仓库运行 `npm run demo:vault`，只打开输出的副本。从 [Application](../examples/demo-vault/Projects/Application.md) 开始，演练时无需连接 Apple。

1. **收材料。** 打开[申请要求](../examples/demo-vault/Notes/Requirements.md)，选一段后用 Capture Selection with Source。在 Inbox 选中刚才的摘录，选 Make task with project…，命名“核对申请材料”，选 Projects/Application → Skip timing。回到项目预览，应在跨页相关任务里找到它。
2. **等反馈。** 在项目里的 `Ask Alex to review the draft` 上打开 Task Actions，输入 `follow`，选 Create independent follow-up，安排一次核对。原任务继续等待，跟进可单独执行。
3. **确认结果。** 模拟收到回复，明确记录与 [Alex](../examples/demo-vault/People/Alex.md) 的互动。用普通文字区分材料路径、提交版本、提交动作和回执。只拿到评语时，项目目标“收到确认”仍未实现。
4. **隔周继续。** 留下 Resume Cue，之后从 Find Task 或项目预览回到原文。Quick Actions → Review 处理遗留项，把下周重点写成引用。若第二周还要从头找材料，记下是哪个环节丢了出处。

同样的方法可以验证报销。把“提交申请”换成“交票据”，把“收到确认”换成“核对实际到账”。等待与跟进仍只需要原来的两条任务。

<a id="优先修正"></a>

## 关键行为

[十个隔离样例](CAPABILITY-MATRIX.md#2026-12-15-十项修复与回归验证)覆盖以下四类行为。

1. **操作对象必须唯一。** 跨行选区和多光标不能隐式指定单条任务。只有开放的任务可创建日历事件和提醒。两项共用同一事件时，先核对绑定再生成简报。
2. **整理不应消除未决差异。** 整理导入的 Notes 条目前后都要核对 Mac 已收到的最新版本。遇到冲突时保留待处理项，写入结果不确定时暂停同步。普通本地捕获继续独立处理。
3. **同一事实在不同视图里含义一致。** 按日期统计完成同时要求完成状态和有效日期。无日期完成仍能查找。VS Code 回顾查询、预览和冻结使用同一收件箱。[公开查询](../packages/semantic-core/src/contract.ts)在没有工作区配置时仍使用 Inbox。
4. **失败后能查清已完成的步骤。** 会后记录已保存但视图刷新失败时，最后一条消息会列出已保存的步骤。外部创建成功后，先把有效标识记入本机同步记录再绑定。绑定失败时用同步报告核对，避免重复创建。

Capture Here 写入被拒绝时已有 **Copy Text**，结果不明时应先核对原文。仍需改进的是会后记录的日期与同名人员确认，以及重联提示对缺失记录的表述。见[差距与改进顺序](SILVERBULLET-TO-VSCODE.md#先改什么)。

## 取舍与扩展

**优先复用现有入口。** 选周、取消、只读议程和主动关联日程都沿用原生菜单。新提醒可以直接进入 Inbox，会议由用户逐个决定是否转成任务。下一步先验证真实设备交接，再判断是否需要扩大授权范围。

| 候选 | 已有做法与收益 | 什么时候值得加，代价是什么 |
| --- | --- | --- |
| 跨日历查看和关联、重复会议 | 当前专属日历已支持查看和关联单次事件。其他日程可在 Calendar 查看 | 只有反复漏看其他日历或需要关联某一次重复会议时再扩展。D1、D4 需要明确读取哪些日历，并能可靠区分单次实例和整个系列 |
| 项目升级、局部清单与依赖 | 先用 Foam 项目模板、普通列表和明确的核实任务 | 经常搬运子树、清单污染任务视图或反复漏掉阻塞时再分别讨论。D3 涉及多处写入，局部清单与阻塞会改变解析和查询语义 |
| 撤销与跨工作区返回 | 先用编辑器撤销、Go Back、原文链接和打开正确的库 | D2 仅考虑可验证的局部反向操作。R1–R2 先支持只读定位，必须能确定笔记库与来源。外部副作用不能靠撤销文本恢复 |

**生活场景**（E9）先按[外部工具分工](plans/2026-12-16-external-tools-design.md)处理。Excel 或 Sheets 可以完整管理投递和房源状态，项目只链接一次原表。要重读往来时再按需用 [Foam 模板](FOAM.md)。只有确实需要跟进的承诺才写成复选框。

[只读 AI 工作流](plans/2026-12-16-goals-and-feedback-design.md#按问题组织)先覆盖 R3–R4 中反复整理上下文的需求。沿用 Markdown、语义查询和外部 Agent，不增加常驻面板。[其他探索](plans/LifeLoop_Action_Loop_UX_Consolidated_Addendum_v2.md#sec-12)如计时与辅助启动（X1–X2）、富视图与 Webview（W1）仍需先说明现有路径反复卡在哪里。暂不引入全局操作跟踪、通用事件库、自动排程、关系评分或专业领域账本。

## 验收标准

[LifeOS 的八项成功标准](../LifeOS%20for%20VS%20Code.md#38-v1-success-criteria)和[执行计划第 4 节](../LifeOS%20Execution%20Plan.md#4-the-38-success-criteria-sorted)把工程检查与日常使用分开。四项工程检查分别是 Markdown 脱离扩展仍可读、语义索引可重建、写入目标确定、普通笔记与任务无需额外字段。回归测试覆盖了跨行选择、明确传入的任务和多行摘录。

| 需要实际使用才能回答 | 怎么判断 | 当前证据的边界 |
| --- | --- | --- |
| 捕获够快吗 | 在原工作中几秒记下一句，取消时不写入，提交后能继续输入 | 路径有测试，缺日常耗时记录 |
| 忘了放在哪里还能找到吗 | 沿用原计划的两周观察，尝试找回放错目录、无标签、无链接的材料 | 有搜索工具与样例，缺持续找回记录 |
| 系统会不会变成额外的工作 | 连续三周跑完捕获、处理、执行、回顾，记录多少次需要重复整理或退回原工具 | 单次流程与宿主验收不能回答长期负担 |
| 手机与电脑能可靠交接吗 | 用专用账号和隔离库验证备忘录整理期间编辑、手机或手表新建及完成提醒、日历关联、切回窗口、应用关闭和授权失败 | 已验证合成提醒在手机与 Mac 间改名往返。手机分享、备忘录跨设备送达和删除仍需分别核实 |

只需在遇到阻碍时记一行「要做什么 → 在哪一步停住 → 如何绕过 → 是否再次发生」。真实键盘验收默认用 Light Modern，分别检查独立扩展与搭配 Foam、开发版与安装包，覆盖中文输入、取消、选区和返回。脚本代选菜单不能证明实际按键体验。详见[验收反例](plans/LifeLoop_Action_Loop_UX_Consolidated_Addendum_v2.md#sec-15)。

## 设计文档地图

先读[从 SilverBullet 到 VS Code](SILVERBULLET-TO-VSCODE.md)，了解迁移理由、保留范围和仍需验证的取舍。查操作看[用户指南](USER-GUIDE.md)，查版本和实测范围看[能力矩阵](CAPABILITY-MATRIX.md)。下表按问题串起原始提议、评议与后续决策。旧文里的“当前”、勾选和评分只适用于当时的版本。发生冲突时，以该主题的明确修订解释设计意图，按对应版本的代码和测试核对实际行为。

| 从哪个问题出发 | 依次阅读 | 仍适用的结论与变化 |
| --- | --- | --- |
| 为什么从 SilverBullet 转到 VS Code | [WHY](../WHY.md) → [LifeOS 愿景](../LifeOS%20for%20VS%20Code.md) → [早期评议](../review.md) → [执行计划](../LifeOS%20Execution%20Plan.md) | 保留可找回、低维护、逐步结构化的目标。评分、阶段勾选和远期设想只说明当时判断 |
| 哪些能力属于原版 | [SilverBullet 入口](../LifeLoop.md) → [原版路线图](../ROADMAP.md) → [库实现](../LifeLoop/) · [页面](../LifeLoop/Pages/) · [模板](../LifeLoop/Page%20Templates/) | 旧版 Inbox 页面提升、批量投递、项目分清单、Audit 页面等不能直接当作 VS Code 功能。两个客户端的阶段编号互相独立 |
| 谁管理笔记和任务 | [设计契约](../DESIGN.md) → [Foam 分工](plans/2026-09-08-foam-boundary.md) → [配置与迁移](FOAM.md) → [兼容契约](../COMPATIBILITY.md)与[保留范围](RETAINED-SB-SCOPE.md) | VS Code 管文件、搜索、编辑和 Git。Foam 可选，负责普通笔记。LifeLoop 管任务、关系与经核验的写入。保留解析语义和有限 Lua，批量移动和重名链接仍需复查 |
| 一天与一周如何衔接 | [基础用例 A–D](plans/2026-09-09-action-loop-ux-design.md) → [增补 v2](plans/LifeLoop_Action_Loop_UX_Consolidated_Addendum_v2.md) → [键盘设计](plans/2026-12-14-keyboard-design.md) → [选周、取消与只读议程](plans/2026-12-15-week-cancellation-agenda-design.md) | v2 延续基础反例并补足 E、V 和 K0。现行方案采用两个可搜索菜单与六组默认键，常用操作无需记数字位置 |
| 人物、互动和编辑器提示如何配合 | [关系数据](plans/2026-09-09-relationship-data-surfaces.md) → [关系语言功能](plans/2026-09-09-relationship-language-features.md) → [编辑器能力评估](plans/2026-09-12-language-feature.md) → [查询示例](../README.md#relationship-query-recipes) | 页面路径区分同名人物，直接链接提供候选，明确互动才计入联系。普通提及、继承链接及日历时间都不能证明参会 |
| 几个月后怎样接着做 | [长期规划评议](../review-long-term.md) → [长期规划与回看](plans/2026-12-15-long-horizon.md) → [目标与反馈](plans/2026-12-16-goals-and-feedback-design.md) | Life Overview 按需查看，Plan Ahead 提前准备。每页一个回看约定，季度重点手动引用。评议里的 YAML 方案和同页多项独立回看仍是建议 |
| 哪些资料留在外部工具 | [外部工具分工](plans/2026-12-16-external-tools-design.md) → [资料转行动](plans/2026-12-26-source-handoff.md) | 表格、报告和邮件留在原处。只有明确的下一步进入任务，来源链接用于回查。时间和健康数据仍属选型 |
| 手机与 Mac 怎样交接 | [Apple 同步沿革](#apple-同步沿革) → [同步故障核对](USER-GUIDE.md#同步不确定或失败) | 按账户与空间、读写确认、手机捕获分别查阅。Mac 的成功记录无法证明手机已经收到变化 |
| 哪些方向还值得讨论 | [跨领域取舍与场景](all-in-one-app-roadmap.md) → [早期体验试验](plans/ux-first.md) · [指南评议](plans/user-guide-review.md) | 候选、旧版状态和日历可行性试验各有适用范围。决定是否添加功能时，先查本页的场景和验收缺口 |
| 如何复核交付 | [仓库入口](../README.md) · [扩展说明](../packages/vscode/README.md) · [发布流程](../RELEASING.md) | 单元测试、真实宿主、安装包、真实外部服务分别记录，旧版本的通过不能替代当前版本的检查 |

### Apple 同步沿革

| 要判断什么 | 按修订顺序查阅 | 需要保留的区别 |
| --- | --- | --- |
| 会写到哪个账户和空间 | [交接决策](plans/LifeLoop_Integration_Architecture_Alternatives_and_Codex_Handoff.md) → [专属空间与单写保护](plans/2026-12-15-apple-sync-design.md) → [iCloud 账户核验](plans/2026-12-16-icloud-spaces-design.md) | 按已确认的账户与空间标识核对。名称只用于筛选，不能回退到默认账户或接管已有日历 |
| 同步中断后能否继续 | [保存后回读](plans/2026-12-25-apple-readback-design.md) → [中断后重新比对](plans/2026-12-26-apple-sync-interruption-design.md) → [保存与复查](plans/2026-12-26-apple-sync-guards-design.md) | 可核实的纯读取中断可以重查。已确认的绑定更新按原 ID 比对。写入结果不明时保留暂停，不自动重发 |
| 最近一次检查说明什么 | [状态显示与缓存](plans/2026-12-26-apple-status-design.md) → [Mac 同步状态验收](CAPABILITY-MATRIX.md#2026-12-27-mac-同步状态) | 最近检查和上次成功分别记录。显示缓存不能授权写入、解除暂停或证明 iCloud 送达 |
| 在手机捕获后怎样继续 | [提醒导入与日历关联](plans/2026-12-15-mobile-capture-design.md) → [白天捕获与晚间整理](plans/2026-12-26-mobile-handoff-design.md) → [从资料创建独立任务](plans/2026-12-26-source-handoff.md) | 待处理备忘录的纯文本可受限双向同步，整理后停止。关联已有任务保留双方标题。找不到外部条目时保留绑定 |

**应用退出后还能同步吗？** 0.1.27 先引入原生只读核对，0.1.28 需显式开启完成回传。[从 0.1.29 起](plans/2026-12-26-mobile-handoff-design.md#第三阶段--应用退出后的同步)，自动同步开启、已确认 iCloud 连接且有完整权限时，明确退出的提醒事项和日历可通过 EventKit 同步。旧设置中明确关闭的提醒同步仍会跳过。备忘录需要重新打开后补查。

**两个容易误读的边界**

- 项目、任务、进展和明确互动存放在 Markdown。`.lifeloop/index.sqlite` 和只读预览可以重建。Apple 的专属空间标识、已处理提醒、日历关联方式、上次比较内容、冲突和暂停记录独立保存在本机，**不能删掉后靠重建索引恢复**。当前版本的单写保护限同一 Mac 用户、同一物理笔记库，不覆盖其他设备。
- 列表、悬停和预览只帮助定位。写入必须通过共享语义操作，重新验证原文与 `SourceHandle`。目标不明确就停下，外部结果未知时先核实，不能猜测或重复创建。见[写入与同步边界 G1–G3](plans/LifeLoop_Action_Loop_UX_Consolidated_Addendum_v2.md#sec-2)。

### 追溯历史评审

[Foam 评审](REVIEW-foam.md)与[交接记录](HANDOFF-foam.md)说明普通笔记功能如何移交给 Foam。关系语言功能的[评审目录](plans/reviews/)按轮次保留权限与并发、数据与接口、范围与证据三份评议和一份裁决。

| 评审对象 | 裁决与结论 | 当时的文件清单 |
| --- | --- | --- |
| 关系语言设计 | [第一轮](plans/reviews/relationship-language-design-r1-adjudication.md)和[第二轮](plans/reviews/relationship-language-design-r2-adjudication.md)要求整改。[第三轮](plans/reviews/relationship-language-design-r3-adjudication.md)通过了范围内的设计，日历问题另列 | [第三轮设计及评审摘要](plans/2026-09-09-relationship-language-features.review.json) |
| 关系语言实现 | [实现第一轮](plans/reviews/relationship-language-implementation-r1-adjudication.md)要求整改。后续版本的验证范围另查[能力矩阵](CAPABILITY-MATRIX.md) | [第一轮实现基线](plans/2026-09-09-relationship-language-implementation.review.json) |

冻结评审里的本机路径指向当时的工作目录。查当前版本请从[任务与关系语义](../packages/semantic-core/src/)、[扩展交互](../packages/vscode/src/)、[Apple 桥接](../packages/apple-bridge/src/)和[扩展测试](../packages/vscode/test/)进入，按文件名和函数核对。旧行号可能已经变化。
