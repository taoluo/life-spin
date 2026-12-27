# Foam / LifeLoop capability matrix

[产品设计总览](README.md) · [用户指南](USER-GUIDE.md) · [原版兼容范围](RETAINED-SB-SCOPE.md)

下列记录对应各次构建，部分测试、操作指南和演练材料只在当时的工作区中存在。文中保留当时的名称与路径。

同一天的安装包可能版本号相同。核对交付时，请按包名末尾的摘要和对应记录中的 SHA-256 区分构建。各轮测试有重叠，数量不能相加。

| 要核实的行为 | 验收记录 |
| --- | --- |
| Apple Sync 最近检查结果、失败提示与 iCloud 送达边界 | [Mac 同步状态](#2026-12-27-mac-同步状态) |
| 资料转任务、来源、私有链接与手机提醒往返 | [资料转行动与提醒核对](#2026-12-26-资料转行动与提醒核对) |
| 扩展列表、活动栏和独立视图的新版图标 | [新芽绿图标](#2026-12-26-新芽绿图标) |
| Mac 选中邮件、任务关联、原信定位与 AI 摘录边界 | [Apple Mail 单封捕获](#2026-12-26-apple-mail-单封捕获) |
| 分享文字、网页和地点，选记任务或存资料 | [统一分享入口](#2026-12-26-分享到-lifeloop) · [早期地图和网页分享](#2026-12-26-地图和网页分享) |
| 连续安排、计划折叠、AI 选节、会前准备与承诺草稿 | [日常整理与回顾](#2026-12-26-日常整理与回顾) |
| 日历和提醒事项退出后的默认自动同步、收件箱与议程 | [退出后的双向同步](#2026-12-26-日历和提醒事项退出后的双向同步) |
| 提醒事项退出后核对单次完成、部分同步状态 | [退出后的完成回传](#2026-12-26-退出提醒事项后的完成回传) |
| iPhone 提醒完成、备忘录和日历改名回传、EventKit 手动对照 | [提醒只读核对与手机三端回传](#2026-12-26-提醒只读核对与手机三端回传) |
| 旧计划、接续工作、晚间整理与 iPhone 提醒完成回传 | [接续工作与手机回传](#2026-12-26-接续工作与手机回传) |
| 备忘录恢复、捕获日、原生应用退出与手机可见性 | [备忘录恢复检查与原生验证](#2026-12-26-备忘录恢复检查与原生验证) |
| 白天捕获、晚间整理、批量发送与 EventKit | [手机与 Mac](#2026-12-26-白天捕获与晚间整理) |
| 最近成功时间、来源字段、原生中断和宿主稳定性 | [同步状态与异常验证](#2026-12-26-同步状态与异常验证) |
| 多应用共享标题、手机修改和停用 | [同步保护](#2026-12-26-同步保护) |
| 同步中断、复查及旧库对比 | [同步中断](#2026-12-26-同步中断) |
| 真实 iCloud 冲突与回写 | [冲突实测](#2026-12-25-冲突实测) |
| 手动合并与重复绑定 | [同步冲突](#2026-12-16-同步冲突) |
| iCloud 空间选择与账户核验 | [iCloud 空间](#2026-12-16-icloud-空间) |
| 原生应用双向验证与 Notes 修复 | [本机同步](#2026-12-16-本机同步) |
| Calendar 设置报错与身份校验 | [日历标识](#2026-12-16-日历标识) |
| 自动识别与手动停用 | [识别笔记库](#2026-12-16-识别笔记库) |
| 扩展图标、独立面板与任务树归位 | [图标与停靠位置](#2026-12-16-图标与停靠位置) |
| 任务侧栏、目录式滚动、折叠与键盘定位 | [任务侧栏](#2026-12-16-任务侧栏) |
| 从日计划开始、从中断处继续、同页回看与跟进、手机入口 | [精简日常操作](#2026-12-16-精简日常操作) |
| 事情太多、拖延、承诺与跟进 | [从一件事开始](#2026-12-16-从一件事开始) |
| 只收工、取舍、事件复盘、重选目标和间隔对练 | [收工与复盘](#2026-12-16-收工与复盘) |
| 兴趣、压力与习惯预演 | [休闲与行为改变](#2026-12-16-休闲与行为改变) |
| 跨场景回看、倾诉、精力不足时减负 | [长期培养与自我照顾](#2026-12-16-长期培养与自我照顾) |
| 养成好习惯、减少坏习惯 | [习惯回顾](#2026-12-16-习惯回顾) |
| 阶段目标、取舍、试验结果、日记小节和过去的目标日 | [目标、决策与反馈](#2026-12-16-目标决策与反馈) |
| 编辑时刷新、收件箱直接排期、会后取消和周回顾入口 | [日常操作与索引刷新](#2026-12-16-日常操作与索引刷新) |
| 外部表格、毕业季里程碑、求职与租房、Foam 章节聚合和候选想法 | [外部成果与跟进](#2026-12-16-外部成果与跟进) |
| Foam 长期日志、调研归档、Agent 工作流与运行边界 | [长期日志与只读工作流](#2026-12-16-长期日志与只读工作流) |
| 页面回看、期限、长期概览和提前准备 | [长期规划](#2026-12-15-长期规划) |
| 新提醒导入、单次事件关联、启动与切回窗口、旧连接升级 | [手机捕获与同步](#2026-12-15-手机捕获日历关联和窗口检查) |
| 选周、任务取消、只读议程 | [计划与回顾](#2026-12-15-指定周任务取消与只读议程) |
| 来源校验、备忘录交接、重复绑定、日期和写入失败 | [十项修复](#2026-12-15-十项修复与回归验证) |

下方按能力列出的表格也保留了早期宿主和手动测试记录。确认某个安装包的覆盖范围时，以对应构建的记录为准。

## 2026-12-27 Mac 同步状态

[同步状态的显示范围](plans/2026-12-26-apple-status-design.md)

- **版本**　0.1.35，安装包 SHA-256 为 `d74603ab472a78df3c36b7b3eb4442573f2933e183c044eb6d00d674d666ba90`。
- **显示范围**　状态栏、悬停、Apple Sync 菜单和报告区分最近的 Mac 检查和上次成功时间。隔离用例覆盖未连接、空文件夹、未应用更新、关闭、读取失败后恢复、未确认写入和冲突优先级。查看报告无需拉取 Apple 条目，菜单只检查应用是否运行。未增加云端轮询或权限。
- **真机边界**　单独按原账号和回执只读复查，Mac 上查不到上一轮隔离备忘录文件夹和三条笔记的原 ID。用户反馈手机仍显示该文件夹。尚未确认 iCloud 和手机端是否已删除，未重复操作。本次改动不改变同步行为。
- **回归**　`npm run verify` 通过 1,871 项，跳过 3 项 SilverBullet 在线对照。Light Modern 下，VS Code 1.136.1 开发版和解包版各通过独立任务 57 项、Foam 0.53.0 组合 70 项。独立配置跳过的 13 项在组合配置执行。解包版另通过 Apple 模拟子集 9 项和本机 VS Code 1.151.0 的 Foam 组合 70 项。生成的 Demo 通过 4 类查询、11 个工作流的 JSON 与文本预览检查。普通测试禁用真实 Apple 调用。

## 2026-12-26 资料转行动与提醒核对

[设计取舍](plans/2026-12-26-source-handoff.md) · [来源与原件](USER-GUIDE.md)

- **版本**　0.1.34，安装包 SHA-256 为 `9f760c8b30d83399dbcc156ca37cfaa660b63d690070e0325cb47c661c4f73c4`。
- **真实提醒事项**　从隔离的 iCloud 备忘录导入，经核心写入接口在合成 Markdown 生成独立行动及项目链接，创建已绑定提醒。使用 iPhone 镜像在专属清单修改标题，Mac 拉取后再在 Markdown 改名并推送，手机显示同一条新标题，未夹带项目名。再次同步没有改名或新增记录。使用真实桥接和隔离库脚本，未经过日常库或手机分享指令。
- **边界**　备忘录在 Mac 端首次即时核对未通过，随后按原 ID 读回并确认正文。手机搜索未找到本轮备忘录，未确认跨设备送达。两处临时空间及条目已核对后清理，并用 ID 和名称确认空间不存在。本轮日历改名、提醒时间调整入口和邮件操作使用隔离模拟。真实 Mail 未获电脑操作权限。第三方手机分享未通过端到端验收，后续使用隔离设备。
- **回归**　`npm run verify` 通过 1,867 项，跳过 3 项 SilverBullet 在线对照。Light Modern 下，VS Code 1.136.1 开发与解包版各通过任务模式 57 项、Foam 0.53.0 模式 70 项。任务模式中的 13 项 Foam 用例在组合模式执行。解包版另跑 Apple 模拟子集 9 项，本机 VS Code 1.151.0 与 Foam 组合 70 项。生成 Demo 核对了 4 类查询和 11 个工作流的 JSON 与文本预览。普通测试禁用 Apple，未调用外部模型。

## 2026-12-26 新芽绿图标

安装包 `lifeloop-vscode-0.1.33-b95ecba7.vsix` 的 SHA-256 为 `b95ecba75127a9ca2f02c5bbc9abfdf94914d3e9e02611a0d1749af83e82548a`。[Demo 步骤](../examples/demo-vault/START-HERE.md#8-编辑器与高级练习)

- **图标**　扩展列表使用 256 像素的 C8-B 彩色图标，活动栏和独立视图分别使用 24 和 16 像素的单色版。三个尺寸的渲染结果均与对应原稿一致。与 0.1.32 的 `23ab2d23` 包相比，只有这三个图标和两份清单中的版本号变化。已核对本机安装的三个图标与测试包逐字节一致。
- **验证范围**　`npm run verify` 通过 1,818 项，跳过 3 项在线 SilverBullet 对照。在 VS Code 1.136.1 的 Light Modern 主题下，开发版和解包版各通过独立配置 56 项、搭配稳定版 Foam 0.53.0 的 69 项。独立配置跳过的 13 项在 Foam 配置执行。宿主测试核对图标引用、尺寸和主题色。另用打包版在隔离 Demo 中核对 29 条离线预览、4 类查询、11 个工作流和搬家样表的单次回看。

## 2026-12-26 方形晨径图标

安装包 `lifeloop-vscode-0.1.32-23ab2d23.vsix` 的 SHA-256 为 `23ab2d23be3309c8f82af049d80de844f7338c1a455205d65636c4a92bdf9438`。[Demo 步骤](../examples/demo-vault/START-HERE.md#8-编辑器与高级练习)

- **图标**　与 0.1.31 的 `98e3a38c` 包逐文件比较，只有版本清单和三个图标变化。核对 256 像素透明彩色图、24 像素活动栏图和 16 像素独立视图图标的渲染结果。安装后逐一核对图标与包内文件一致。
- **验证范围**　`npm run verify` 通过 1,818 项，跳过 3 项在线 SilverBullet 对照。VS Code 1.136.1 在 Light Modern 下，开发版和解包版各通过独立任务 56 项、搭配稳定版 Foam 0.53.0 的 69 项。独立配置跳过的 13 项在 Foam 配置执行。宿主测试核对资源引用、尺寸和主题色。另在生成的 Demo 上核对打包版的 29 条离线预览、4 类查询、11 个工作流和搬家样表的单次回看。

## 2026-12-26 Apple Mail 单封捕获

安装包 `lifeloop-vscode-0.1.31-98e3a38c.vsix` 的 SHA-256 为 `98e3a38cfba3a2bfe68579ef2dcfb4538ecd17fc725cd2c81af4d3b66b0c8454`。全量测试 1,818 项通过，3 项 SilverBullet 实机对照跳过。一次 CLI 超时测试没能在 800 毫秒内记录启动，单项与限制并发后的全量重跑通过，未修改超时时限。源码与安装包在 Light Modern 下分别通过独立 56 项、Foam 0.53.0 共 69 项。安装包另在日常 VS Code 的隔离环境通过 Foam 69 项。Demo 29 条离线工作流预览通过。

[键盘操作与授权](USER-GUIDE.md) · 邮件接口（`packages/apple-bridge/src/mail.test.ts`） · 任务写入（`packages/semantic-core/src/mutations/mail.test.ts`） · [菜单](../packages/vscode/test/commands.test.ts) · 工作流输入（`packages/cli/src/agent.test.ts`）

- **隔离样例**　模拟单封邮件与无权限、多选、无效标识等响应，核对只取主题和 Message-ID、只向 Mail 发出一次指定原信的打开请求。用含重名和嵌套任务的 Markdown 核对关联归属、同一任务查重、移动与排期后保留子项、原有提醒和日历字段不变。按 Message-ID 查重只覆盖当前库能识别的来源子项。
- **信息范围**　结构化日常简报保留任务标题，省略邮件来源子项。检查选节、全文、手动粘贴到标题的链接、教练和定时输入遇到可识别的邮件标识时停止分享。Markdown 原文仍含标识。
- **未实测**　未在真实邮箱验证系统授权、原信定位、移动或删除后的表现。合成响应无法证明 Mac 或 iPhone 已显示对应邮件。手机提醒到达也不能证明第三方可以取得 Mail 回链。

## 2026-12-26 分享到 LifeLoop

[使用与配置](USER-GUIDE.md) · [设计边界](plans/2026-12-26-mobile-handoff-design.md#链接和邮件如何回到原处)

- **iPhone 实机**　在 Safari 分享示例网页，预览显示完整网址。选「记任务」出现独立的标题输入框，选「存资料 / 想法」出现预填网址的可编辑正文。从系统搜索直接运行时出现空输入框，手动输入的说明和链接都保留到备忘录确认页。均在保存前取消。关闭旧指令的共享表单开关后，复查 Safari 只显示统一入口。保留旧指令和两条快速记录指令。
- **Mac 与离线导入**　命令行运行测试副本超时，改在快捷指令编辑器运行去掉写入动作的副本。合成输入保留中文、表情、查询参数与网址片段，空白输入和含 HTTPS 地址的行动标题被拒绝。测试副本已移除。模拟两种提醒读取方式，在内存库确认只有标题和绑定进入任务。模拟备忘录可见网址进入 Inbox 并保存为想法，隐藏链接只留下显示文字。
- **验证范围**　本次修改的是 Apple 快捷指令、使用说明和 Demo，沿用现有扩展。未从新版指令实际提交到日常库，未验证手机保存到 Markdown 的完整链路、微信、小红书、Google Maps 的原生分享或附件。下方旧版测试单独记录。

## 2026-12-26 地图和网页分享

[使用与配置](USER-GUIDE.md) · [分工与取舍](plans/2026-12-26-mobile-handoff-design.md#链接和邮件如何回到原处)

- **地图链接**　Mac 快捷指令测试版使用合成地图网址和固定标题，在隔离的 iCloud 提醒清单中创建记录，EventKit 完整回读备注和查询参数。另一次交互式标题测试使用原生 URL 字段，该字段在 EventKit 中为空，因此正式版改用备注。用扩展的原生发现接口和语义写入分别核对两条记录，在内存 Inbox 形成两个独立绑定，原网址未进入 Markdown。已按 ID 核对并清理新建的测试项与清单。
- **网页链接**　正式版已在 iPhone 的 Safari 分享表单中出现。选择后正确预览公开示例网址，在输入标题时取消。未向日常库写入。Mac 命令行的独立网页测试未返回，取消后复查清单未发现该条目，另一次纯文本探针也超时。未验证 iPhone 提交后整条链路或第三方 App 提供的具体输入格式。

## 2026-12-26 日常整理与回顾

安装包 `lifeloop-vscode-0.1.30-38e69bd1.vsix` 的 SHA-256 为 `38e69bd1c3239e623f8c197a41bece9f09217efd7ab376b99c14c27fd61b8b9d`。[Demo 步骤](../examples/demo-vault/START-HERE.md) · [AI 选节范围](plans/2026-12-16-goals-and-feedback-design.md#按问题组织)

- **日常操作**　模拟两条已绑定的手机任务连排，核对日期、子项与绑定。覆盖日期选择取消、原文变化、重复排期字段、不可执行任务、旧计划折叠与搜索、次日截止风险、接续线索和新提醒候选数。未改动 Apple 同步协议。
- **回顾与材料**　核对单节预览、取消和复制前校验、同页回看计数、上次判断与证据、会前跟进标题和状态。四种承诺草稿分别匹配，旧稿用途不推断。用解包后的 CLI 核对 4 类查询、11 个工作流及 29 条 Demo 预览，另核对会前单节与习惯加日记两节的边界。外部监测只提供手动引用示例。
- **验收范围**　`npm run verify` 通过 1,784 项，跳过 3 项在线 SilverBullet 对照。VS Code 1.136.1 开发版与解包版在 Light Modern 下分别通过独立任务 55 项，与 Marketplace 稳定版 Foam 0.53.0 组合 68 项。独立配置跳过的 13 项由 Foam 配置覆盖。本机 1.151.0 解包版与 Foam 0.53.0 组合通过 68 项。宿主用隔离样例和脚本驱动选择器，未检查像素布局。禁用真实 Apple 访问，未发送模型请求或测试真实手机投递。

## 2026-12-26 日历和提醒事项退出后的双向同步

安装包 `lifeloop-vscode-0.1.29-55e8d9bc.vsix` 的 SHA-256 为 `55e8d9bcfb986292090a043fb43b0d5550ac9c38970d4de1261ac09c7562608b`。[自动同步与权限](USER-GUIDE.md) · [设计取舍](plans/2026-12-26-mobile-handoff-design.md#第三阶段--应用退出后的同步)

- **真实 iCloud 隔离验收**　建立新清单和日历，对照原接口与 EventKit 的条目 ID、标题及提醒创建时间。经授权退出 Mac 日历和提醒事项。用 Mac 测试程序完成一条提醒、修改一条提醒和一条事件的标题、新增一条提醒。启动自动同步后，Markdown 收到完成日期、两处标题和一条 Inbox 任务。另一次启动把 Markdown 改名写回两类条目。第三次无变化，议程读取正常，两应用始终保持退出。恢复应用后用原接口复查，通知时间保留，未重复导入。逐项核对后按回执清理本轮三条提醒、一个事件和两个专属空间，确认均已移除。
- **实测边界**　同步运行生产处理函数、真实外部接口和本地写入保护，模拟 VS Code 配置及编辑器。另在真实 VS Code 1.151.0 浅色开发窗口只读核对了三条提醒和一个事件。没有在日常库试写，也未使用手机复测或测量 iCloud 到达时延。实测后又收紧了修订校验、重复保护和日历邀请限制，修正故障隔离、部分进度和复核逻辑，这些变更以模拟回归验证。EventKit 不支持跨设备原子比较写入。
- **模拟边界**　覆盖默认设置、旧版显式关闭、切换接口、无权限、过期及不完整响应、旧日历标识、重复规则、重开、撤权、共享任务、仅关联、双方改名、预写拒绝、回执丢失及已确认写入的只读复核。另用合成对象执行原生脚本的 22 种分支，包括保存后移出空间或权限丢失，未连接 Apple 服务。
- **离线与宿主**　`npm run verify` 通过 1,767 项，跳过 3 项在线 SilverBullet 测试。Light Modern 下，VS Code 1.136.1 开发版与解包版各通过独立任务 54 项、Foam 0.53.0 组合 67 项。独立任务配置跳过的 13 项在 Foam 配置执行。本机 1.151.0 解包版与 Foam 组合通过 67 项。另核对 4 类查询、11 个离线工作流、29 条 Demo 命令及模拟 Agent。普通测试禁用 Apple。

## 2026-12-26 退出提醒事项后的完成回传

安装包 `lifeloop-vscode-0.1.28-3db70318.vsix` 的 SHA-256 为 `3db7031880a98560e842b0338526186a6abf5d928094ef7d31b5087a9e3d48d8`。[启用方式](USER-GUIDE.md) · [设计边界](plans/2026-12-26-mobile-handoff-design.md#第二阶段接入完成回传)

- **实机**　在新建的专属 iCloud 清单通过 Prepare for iPhone 创建并绑定两条一次性提醒，一条无通知，一条次日 09:00。经用户本轮授权正常退出 Mac 提醒事项。独立 EventKit 测试程序只完成第一条，重新读取确认。两次独立启动扩展后台同步处理函数，分别回写一条和零条。应用始终保持退出。重新打开后，完整同步无变化、无冲突。按回执复查归属、条目、日期和通知，清理本轮两条合成记录及专属清单，核对均已移除。
- **范围**　上述实测使用真实 iCloud、EventKit、AppleScript、同步锁与隔离 Markdown。VS Code 输入、用户配置及编辑器接口由脚本模拟。完成操作由 Mac 测试程序发起。本轮没有用 iPhone 勾选、验证跨设备时延、在个人库启用新设置或把原生写入接入生产。实测之后完善了部分同步计数、提示和重复标记的批量保存，这些调整通过模拟回归。上轮手机实测见下方记录。
- **回归**　模拟覆盖同页同名任务、暂停及重复绑定、取消、缺授权、工作区越权、旧调度、原文或任务状态变化、重复规则、缺失及未来日期、重开、下一轮标题处理和写后回执丢失。部分核对不会推进最近完整成功时间。
- **离线与宿主**　`npm run verify` 通过 1,736 项，跳过 3 项在线 SilverBullet 测试。Light Modern 下，VS Code 1.136.1 开发版与解包版各通过独立任务 54 项、Foam 0.53.0 组合 67 项。独立任务配置跳过的 13 项在 Foam 配置执行。本机 1.151.0 解包版与 Foam 组合通过 67 项。另核对 4 类查询、11 个离线工作流、29 条 Demo 命令及模拟 Agent。普通测试禁用 Apple。

## 2026-12-26 提醒只读核对与手机三端回传

安装包 `lifeloop-vscode-0.1.27-e361c5e9.vsix` 的 SHA-256 为 `e361c5e97b8d5ff8916d0bb5229256ece7c9da1b5a043eb2b4028a604a9a900e`。[核对通知](USER-GUIDE.md) · [设计边界](plans/2026-12-26-mobile-handoff-design.md#第一阶段接入原生读取)

- **真实手机与 iCloud**　在独立合成库和三个新建的 iCloud 空间中，使用扩展处理函数发送两条提醒，一条只进清单，一条设次日 09:00。另导入一条备忘录，将一条日历事件关联到 Inbox。用 iPhone 镜像完成第一条提醒，分别修改备忘录和日历事件的标题。Mac 收到修改，执行同步后，三处 Markdown 原位更新，四个绑定各出现一次，零冲突。VS Code 的选择和确认输入由脚本模拟。按创建回执复查归属、内容和清单后，清理本轮四条记录及三个空间，复核已移除。
- **原生读取**　两条真实提醒的完成状态、完成时间、到期和通知与 AppleScript 一致。独立 VS Code 1.151.0 浅色开发窗口直接调用同一只读模块，结果也一致。模拟选择 Sync Review 后显示 EventKit、0 项待检查、第二条通知 09:00，两个 Markdown 文件未变。未在安装版中连接个人库。未测实际响铃、手机改期或删除、个人快捷指令、断网恢复或 iCloud 到达时延。
- **模拟回归**　500 条合成结果正常返回。中途重复一个 ID 时拒绝整批。另覆盖无权限、超时、条目移动、撤权、并发编辑、全天日期、重复提醒及不确定通知。原生接入仅限手动提醒核对，日历、自动同步、历史补录和写入沿用原路径。
- **离线和宿主**　`npm run verify` 通过 1,709 项，跳过 3 项在线 SilverBullet 测试。Light Modern 下，VS Code 1.136.1 开发版与解包版各通过独立任务 54 项和 Foam 0.53.0 组合 67 项。独立任务配置不加载 Foam 的 13 项测试。本机 VS Code 1.151.0 解包版与 Foam 组合通过 67 项。离线验证 4 类查询、11 个工作流、29 条 Demo 命令及模拟 Agent。普通测试全程禁用真实 Apple 访问。

## 2026-12-26 接续工作与手机回传

安装包 `lifeloop-vscode-0.1.26-6e63e0e6.vsix` 的 SHA-256 为 `6e63e0e64ebae5d07a21d91773de80cb97300ea3c8f294146f527205961b9913`。[日常操作](USER-GUIDE.md) · [Demo 练习](../examples/demo-vault/START-HERE.md)

- Today 用 1、3、4、28、100 条旧计划测试展开边界、等待期限优先和明天截止的旧任务。模拟菜单覆盖取消回到原项、选中后原文变化、搜索恢复和改期提示。真实 VS Code 测试用脚本选择菜单，验证窗口失焦时不重开、从 Close Today 打开 Inbox 原文后停在对应行，以及没有 Now 时建立接续查找。
- 在独立 iCloud 清单和合成库运行扩展的 Prepare for iPhone 和同步处理函数。VS Code 输入使用模拟接口，AppleScript 与 iPhone 为真实设备。两次各选一条，手机镜像确认一条无日期、一条明早 9 点。手机勾选前者，Mac 先返回旧状态，随后 EventKit 和 AppleScript 均确认完成。扩展在 Markdown 写入完成日期并保留两个绑定，另一条仍开放。按回执 ID 复核后清理两条及空清单，Mac 复查通过，手机清单也已移除。
- 旧的 30 秒上限曾导致读取两条提醒超时。只延长按 ID 读取多条提醒及日期对照的上限至 60 秒，无自动重放，单条和写入时限不变。不能据此推断大清单性能或通知实际响铃。本轮没有重新验证日历、备忘录和快捷指令的手机端行为。生产桥接仍为 AppleScript。
- `npm run verify` 通过 1,686 项，跳过 3 项在线 SilverBullet 对照。Light Modern 下 VS Code 1.136.1 开发与解包扩展分别通过独立模式 54 项、Foam 0.53.0 模式 67 项。日常版隔离宿主加载同包通过 Foam 模式 67 项。离线验证 4 个查询、11 个工作流和 29 条 Demo 示例，未调用真实模型。

## 2026-12-26 备忘录恢复检查与原生验证

安装包 `lifeloop-vscode-0.1.25-aa38fcc2.vsix` 的 SHA-256 为 `aa38fcc249e049d09fea4f94d15806850aef78c47e570b310f34afdaf4462735`。[晚间整理](USER-GUIDE.md) · [设计与边界](plans/2026-12-26-mobile-handoff-design.md)

在用户授权退出 Mac 日历和提醒事项后，独立 EventKit 原型在隔离 iCloud 空间创建并读回单次事件和提醒，验证事件改期、提醒完成与重开、收到变化通知后按 ID 复查、改期提交后专用进程退出再读回。用户确认两条样例在 iPhone 可见。生产同步仍使用 AppleScript。本轮未验证手机反向编辑、快捷指令或批量送达。

真实 iCloud 备忘录验证创建日、导入内存中的 Markdown、两轮同步之间编辑本地内容并回写同一原件、复查无重复推送。备忘录进程保持运行。退出后跳过、切回窗口合并检查、停用撤销及提醒日期差异使用模拟接口验证。三类临时条目和空间均核对归属、清理并复查。

`npm run verify` 通过 1,671 项，跳过 3 项在线 SilverBullet 对照。Light Modern 下的 VS Code 1.136.1 开发宿主和解包扩展各通过独立模式 53 项、Foam 0.53.0 模式 66 项。日常版 VS Code 隔离加载同一包，Foam 模式通过 66 项。离线验证 4 个查询、11 个工作流和 29 个 Demo 示例，使用模拟 Agent，未发送真实请求。

## 2026-12-26 白天捕获与晚间整理

安装包 `lifeloop-vscode-0.1.24-38bcfb0c.vsix` 的 SHA-256 为 `38bcfb0c7f9b6e611d318bcae7e1347e54315669abe0429217399f212daa2809`。[使用方法](USER-GUIDE.md) · [设计和 EventKit 边界](plans/2026-12-26-mobile-handoff-design.md)

`npm run verify` 通过 1,653 项，跳过 3 项在线 SilverBullet 对照。Light Modern 的 VS Code 1.136.1 开发宿主和解包后的扩展各通过独立模式 53 项、Foam 0.53.0 模式 66 项。日常版 VS Code 的独立测试配置加载同一安装包，Foam 模式 66 项通过。真实编辑器验证连续处理 Inbox 和生成想法页。离线 CLI 检查 4 个查询、11 个工作流及 28 个 Demo 示例。

模拟 Apple 接口验证首次已完成、移动、日期缺失、并发绑定、改期和取消对照、归档后修改、明日多选、9 点通知与回执丢失时停止。独立 iCloud 合成样例验证 EventKit 读取、单次提醒完成与重开、改期提交后测试进程退出及重新读取。三组临时空间及条目已核对清理。未切换生产桥接，未退出用户应用，未实测手机端快捷指令或批量送达。

## 2026-12-26 同步状态与异常验证

安装包 `lifeloop-vscode-0.1.23-5ac3e216.vsix` 的 SHA-256 为 `5ac3e216239bf7fe15349541aa72b39c7490425f228264ce96fa97de7cebfe19`。[设计取舍](plans/2026-12-26-apple-status-design.md) · [同步报告](USER-GUIDE.md)

独立 iCloud 空间使用原生桥接和单独的测试进程。三款应用均按原 ID 读回新标题。Calendar 和 Reminders 在原生更新返回、本地回执写入前退出，重新打开后拒绝下一次写入。Notes 在回执保存后、回读前退出，重开时需比对。均未重发写入。临时空间已清理并核对。日历脚本删除返回错误，重新核对单个日历及其事件后用原生界面清理，按日历 ID 枚举及名称确认消失。旧 Mock 保持暂停，原有样例保留。本轮未切断整机网络、终止 Apple 应用或复测手机。离线错误使用模拟接口。

三个独立进程验证了成功时间、应用关闭和未确认结果的区分。覆盖切换绑定、缓存损坏、延迟提交、悬停与预览。旧版在窗口聚焦触发自动同步、模拟接口延迟时可复现日历关联、Notes 合并及解绑失败。初次失败缺少完整日志，无法确认唯一原因。隔离手动测试停用自动同步，单独验证默认值和调度，产品默认值保持开启。

自动化 1627 项通过，3 项在线 SilverBullet 测试跳过。Light Modern 下源码和安装包各通过独立 53 项、Foam 0.53.0 共 66 项，本机 VS Code 的隔离宿主通过 66 项。同一安装包在 20 个全新 Foam 宿主中各通过 9 项针对性测试。离线 Demo 通过 4 类查询、11 个工作流和 28 个示例，自动同步关闭，无真实绑定。

## 2026-12-26 同步保护

安装包 `lifeloop-vscode-0.1.22-3f1147c2.vsix` 的 SHA-256 为 `3f1147c20c26f7a449ba4068e0282bfaa29e78b0cde5f68daa264281a0853171`。[设计取舍](plans/2026-12-26-apple-sync-guards-design.md) · [操作指南](USER-GUIDE.md)

在授权的独立 iCloud 空间使用 0.1.22 首个候选构建验证原生应用与 VS Code 双向修改。用户在 iPhone 为三条样例改名，Mac 逐条读取确认，手动同步后原绑定和 Notes 正文保留。最终构建在第二个隔离 VS Code 宿主重复同步，三端报告已是最新，两个 Markdown 文件摘要未变，每类一个原 ID，零冲突、无暂停。保留三条样例，不涉及旧库。并发编辑、撤权、故障注入和子进程中断恢复使用隔离数据和模拟 Apple 接口。

自动化 1619 项通过，3 项在线 SilverBullet 测试跳过。Light Modern 下源码和安装包各通过独立 53 项、Foam 0.53.0 共 66 项，本机 VS Code 加载打包入口通过 66 项。安装包首次 Foam 测试中日历转换、Notes 合并稿、解绑失败，未确定原因。同包重新运行全部通过。Demo 通过 4 类查询、11 个工作流和 28 个示例。200 页、10 个无变更双绑定任务的桥接回归限制为最多 1000 次页面读取。

## 2026-12-26 同步中断

安装包 `lifeloop-vscode-0.1.21-bb2fb6e4.vsix` 的 SHA-256 为 `bb2fb6e4e01dabf6a1b2f7083a1956ddf8bf887f8d9e505500004fa4a912604c`。

[中断与重新比对设计](plans/2026-12-26-apple-sync-interruption-design.md) · [操作指南](USER-GUIDE.md#同步不确定或失败)

实际子进程退出和 SQLite 跨进程竞争测试覆盖读取、写入、阶段确认、更新成功后中断与另一窗口抢先完成。模拟 Apple 数据检验三类绑定的重新比对和旧库只读 Diff。另只读确认旧 Mock 库的四个已保存绑定可定位到本地 Markdown。没有解除旧库暂停或重新测试真实 iCloud 写入。

自动化 1598 项通过，3 项在线 SilverBullet 测试跳过。Light Modern 下源码和安装包各通过独立 53 项与 Foam 0.53.0 共 66 项。本机 VS Code 隔离宿主加载安装包通过 66 项。离线 Demo 通过 4 类查询、11 个工作流和 28 个示例。

## 2026-12-25 手机标题和同步收尾

安装包 `lifeloop-vscode-0.1.20-3c12fe6e.vsix` 的 SHA-256 为 `3c12fe6ed2cac07545317c7394ae74ebc2ae667275925881cd446f8ab46dbc85`。

隔离测试覆盖 Reminders 和 Calendar 已绑定任务的短标签替换、链接和字段保护，以及 SQLite 最后释放失败时的取消、确认、过期回执和重复提交。未确认写入及旧版无回执的占用保持暂停。本轮使用模拟 Apple 数据，未在 iCloud 重跑。

自动化 1574 项通过，3 项在线 SilverBullet 测试跳过。Light Modern 下源码和安装包各通过独立 53 项与 Foam 0.53.0 共 66 项。本机 VS Code 隔离宿主加载安装包通过 66 项。离线 Demo 通过 4 类查询、11 个工作流和 28 个示例。

## 2026-12-25 冲突实测

安装包 `lifeloop-vscode-0.1.19-d5faaa60.vsix` 的 SHA-256 为 `d5faaa60d118fbac414d0a7b421f616460ee7151a88f69033115e59648d54153`。

[回读和暂停策略](plans/2026-12-25-apple-readback-design.md) · [用户指南](USER-GUIDE.md#同步不确定或失败)

获准在独立 iCloud 文件夹和清单中使用合成条目。隔离 VS Code 开发宿主加载与安装包一致的扩展代码，脚本代选菜单和确认，检查原生 Diff 两侧文档、草稿、Markdown、同步记录和 Apple 原件。Notes 验证多行导入、回写及三轮双方编辑，依次保留冲突后采用 Apple、采用 Markdown、手动合并。Reminders 验证带方括号前缀导入，双方改名后采用 Apple。全量复查后原 ID 各一条、冲突为零、没有待确认操作。临时空间已按 ID 核验清理。后续在独立 iCloud 日历中实测三轮标题冲突，分别采用 Apple、采用 Markdown、手动合并。重复同步后原 UID、条数和时间不变，已按 ID 清理临时测试空间。保留的三类 Mock 均观察到手机改动抵达 Mac，旧库仍暂停，未更新 Markdown。

自动化 1550 项通过、3 项跳过。Light Modern 下源码和安装包分别通过独立 53 项、Foam 0.53.0 共 66 项，本机版隔离宿主通过 66 项。Foam 嵌入和查询测试等待异步加载。离线 Demo 覆盖 28 个示例。

## 2026-12-16 同步冲突

安装包 `lifeloop-vscode-0.1.18-7da0cd62.vsix` 的 SHA-256 为 `7da0cd62de9ee9825b37ae6358b376f72937e88a065813391db1ae0996bd382e`。

Light Modern 下源码和安装包分别通过独立 53 项、Foam 0.51.0 共 66 项，本机版隔离宿主通过 66 项。真实编辑器验证原生差异对比、保留双方、纯文本 Notes 多行草稿和确认应用。自动化 1520 项通过、3 项跳过。Demo 离线检查覆盖 28 个工作流示例。

Apple 使用模拟接口。未验证真实 iCloud 合并或手机往返。Sync Review 不接管未知写入或无回执的旧设置，也不按同名合并任务。见[操作说明](USER-GUIDE.md)。

## 2026-12-16 iCloud 空间

安装包 `lifeloop-vscode-0.1.17-9e15c9c2.vsix` 的 SHA-256 为 `9e15c9c2addbc24b30cf2485835e5fca5481e60b24c1e1cda06139e4cf7170e2`。

[账户选择设计](plans/2026-12-16-icloud-spaces-design.md) · [设置步骤](USER-GUIDE.md)

用户授权的 Mac 隔离实测使用同步模块、合成 Markdown 和内存 Vault。Notes 和 Reminders 在名为 iCloud 的唯一账户内创建专属空间，核对父账户 ID，确认错误 ID 被拒绝，纯文本和标题双向读写通过。Calendar 在原生 iCloud 分组创建，核对空日历、UUID 和可写状态，事件创建、议程、标题推拉与重复执行通过。已清理三组测试空间。未验收 iPhone 到达、跨设备往返、旧库迁移或真实 VS Code 到 Apple 的整条链路。

自动化 1494 项通过、3 项跳过。Light Modern 下源码和安装包分别通过独立 52 项、Foam 0.51.0 共 65 项，本机版隔离宿主通过 65 项。宿主使用模拟 Apple 接口。

## 2026-12-16 本机同步

安装包 `lifeloop-vscode-0.1.16-240abe5e.vsix` 的 SHA-256 为 `240abe5e56eee24222be03b263fb37aa15434736f98fa4e363739947f0946825`。

经用户授权，在本机使用独立合成空间、真实 Apple 应用与同步模块、隔离 Markdown 和内存 Vault，验证 Calendar 创建、议程、标题推拉与重复同步，Reminders 创建和标题推拉，Notes 纯文本导入、推送与回读。已清理测试空间。Calendar 本机创建在 On My Mac。未验证手机、iCloud、真实个人库或 VS Code 点击到外部写入的完整路径。VS Code 宿主使用模拟 Apple 接口。

全量 1490 通过、3 跳过，Light Modern 下源码和包分别通过独立 52 项、Foam 0.51.0 共 65 项。本机版隔离宿主 65 项通过。

## 2026-12-16 日历标识

安装包 `lifeloop-vscode-0.1.15-5ccb90ce.vsix` 的 SHA-256 为 `5ccb90ce4f6aedc59953f3e57490b75385c03c90aefdc1936e44af5a11230876`。

本机只读复现 Calendar 读取标识属性时报 `-10000`，验证对象引用 UUID 可回查，错误 ID 和名称大小写不一致被拒绝。真实创建和事件写入未执行。隔离测试覆盖创建、回执异常与阻止重试。全量 1489 通过、3 跳过，Light Modern 下源码和安装包分别通过独立 52 项、Foam 0.51.0 共 65 项，本机版隔离宿主通过 65 项。

## 2026-12-16 识别笔记库

安装包 `lifeloop-vscode-0.1.14-6724cb14.vsix` 的 SHA-256 为 `6724cb140a112bdaa11a2611657dd41d87f9d1f7c15f88daa92dab1ec331c679`。

自动识别、暂缓、停止提示、旧通知失效与停用通过模拟测试。真实宿主验证手动取消、启用、索引、生成标识和定位 Today。Light Modern 下源码和包分别通过独立 52 项、Foam 0.51.0 共 65 项。本机版隔离宿主首轮 Life Overview 多出确认，原包复测 65 项通过，原因待查。未实测 Apple 服务。

## 2026-12-16 图标与停靠位置

[布局与找回方法](USER-GUIDE.md) · [Demo 练习](../examples/demo-vault/START-HERE.md#8-编辑器与高级练习)

安装包 `lifeloop-vscode-0.1.13-2c7c91e5.vsix` 的 SHA-256 为 `2c7c91e5207259157a9d10a2448f9ce05f5ebe5b6d529b00d1001128071f1af5`。

- 在 VS Code 1.136.1 的 Light Modern 隔离窗口中安装该包，查看扩展列表彩色图标和活动栏单色图标。用 **View: Move View → New Panel Entry** 看到底部独立入口，核对图标和文字两种模式，再用 **New Side Bar Entry** 将任务树移回主侧栏。Today 仍选中，Terminal 留在底部。未改动扩展启动时的布局行为。
- `npm run verify` 通过 1,478 项，跳过 3 项需在线 SilverBullet 客户端的对照。VS Code 1.136.1 的开发版和解包版各通过 52 项无 Foam 测试，另 13 项在 Foam 环境运行。搭配 Marketplace 稳定版 Foam 0.51.0 各通过 65 项。VS Code 1.145.2 搭配同版 Foam 的解包版也通过 65 项，均使用 Light Modern。
- 核对本地安装入口、三份图标及清单引用。新 Demo 关闭自动同步，检查了 4 个查询、11 个工作流和 28 条示例。未访问真实 Apple 条目或调用在线模型。

## 2026-12-16 任务侧栏

[使用说明](USER-GUIDE.md) · [设计取舍](plans/2026-12-14-keyboard-design.md#sidebar-navigation) · [滚动练习](../examples/demo-vault/START-HERE.md)

安装包 `lifeloop-vscode-0.1.12-528c3a8c.vsix` 的 SHA-256 为 `528c3a8caf0f77939f60dd50d98efc67991edd276bfa8933fa0de9756d74b0bb`。

- 六个独立视图合并为一棵原生树。原 Today 视图 ID 保留。原来单独挪动或隐藏的其余五个面板改为树内分组。Explorer 和 Foam 仍各自管理视图。
- `npm run verify` 通过 76 个文件的 1,478 项测试。跳过 3 项需要在线 SilverBullet 客户端的对照。[侧栏测试](../packages/vscode/test/views.test.ts)覆盖同一任务在五处出现、来源定位、旧行拒写、分组数量变化、身份与页面切换、空状态和延迟读取。
- VS Code 1.136.1 的开发版与解包版均用 Light Modern。无 Foam 各通过 51 项，13 项留到 Foam 环境运行。Marketplace 稳定版 Foam 0.51.0 下各通过 64 项。另用 VS Code 1.145.2、Light Modern 和同版 Foam 复测解包版，64 项通过。[真实宿主测试](../packages/vscode/test/suite/extension.test.ts)观察显式启用、同时展开 Inbox 和 Projects、全部折叠、重新聚焦 Today 和定位 Mentions。
- 核对打包入口、CLI、工作流和模板。生成的 Demo 关闭自动同步，4 个查询、11 个工作流、28 条示例及离线代理检查通过。未测试真实 Apple 读写或真实模型。
- 安装后在浅色主题的新 Demo 里，VS Code 将旧 Today 的停靠位置保留在 Explorer 内。[升级说明](USER-GUIDE.md)补充了单独恢复位置的操作。通过界面自动化，从 Today 的逾期任务滚到 Inbox，展开后从收件箱条目滚到 Projects，再从 Projects → Paused → Projects/Paused Project → Revisit this scope later 滚回 Today。滚动目标始终在内容行上。未测实体鼠标或触控板手感。

## 2026-12-16 精简日常操作

[首屏练习](../examples/demo-vault/START-HERE.md) · [两组菜单](plans/2026-12-14-keyboard-design.md) · [回看与跟进](USER-GUIDE.md) · [按问题选择 AI 工作流](plans/2026-12-16-goals-and-feedback-design.md#按问题组织)

安装包 `lifeloop-vscode-0.1.11-73bd4560.vsix` 的 SHA-256 为 `73bd4560645b4eb2f7a40af5805d2367c490a2e74555bf43be760c6a462ed507`。已核对开发版和解包版的入口、CLI、工作流及 Foam 模板。

- `npm run verify` 通过 76 个文件的 1,475 项测试，跳过 3 项需在线 SilverBullet 客户端的对照。供应商源码和 schema 检查通过。
- [命令](../packages/vscode/test/commands.test.ts)覆盖预览、只排期、设为 Now 并打开，找回直接 `Next:` 子项，按承诺内容搜索后定位第六项回看，读完建议后继续或因原文变化停止，以及冲刺期末的改期选择。[Apple 模拟](../packages/vscode/test/apple.test.ts)验证连接变化时停止同步，从议程按原日期重新选择同名事件，取消后没有新增任务。
- VS Code 1.136.1 的开发版和解包版都用 Light Modern。无 Foam 各通过 51 项，另 13 项需要 Foam。核对 Marketplace 最新稳定版 Foam 0.51.0 后，含 Foam 各通过 64 项。另用 VS Code 1.145.2、Light Modern、同版 Foam 的隔离环境复测解包版，64 项通过。[真实编辑器场景](../packages/vscode/test/suite/extension.test.ts)覆盖就地捕获拒绝时提供复制、三步安排项目任务、从计划打开原文后留接续提示、回应承诺后保留回看、模拟手机事件转换。
- Demo（`packages/vscode/test/demo-vault.test.ts`） 的 76 个入口页链接及锚点可解析，Excel 文件与原件一致。解包 CLI 验证 4 个查询、11 个工作流、28 条示例及 JSON。Claude、Codex、OpenCode 离线替身各核对 10 次输入与预览一致，并检查私有草稿和换承诺后跳过旧配置。
- 菜单由脚本选择，未测实体键盘、系统输入法或连续使用耗时。未验证真实 Apple 读写、iCloud 传输或真实模型效果，未加载定时任务，未操作个人笔记库。

## 2026-12-16 从一件事开始

[日常用法](USER-GUIDE.md) · [单项简报和权限](plans/2026-12-16-goals-and-feedback-design.md#按问题组织) · [设计取舍](plans/2026-12-16-goals-and-feedback-design.md#从拖延到一次可核对的行动)

安装包 `lifeloop-vscode-0.1.10-cc2cc680.vsix` 的 SHA-256 为 `cc2cc6800f355479ed4275c4c49f7d29ff23c30c5099e6909e40a0cc1ec558b9`。扩展入口、CLI、工作流和模板与开发版逐文件相同。

- `npm run verify` 通过，76 个文件，1,452 项通过，跳过 3 项 SilverBullet 实机对照。规划语义（`packages/semantic-core/src/plans.test.ts`）和[命令测试](../packages/vscode/test/commands.test.ts)覆盖四种强度、同日多次回应、延期、过期、暂停、同名页面、取消、保存前来源变化、匿名提示和当天去重。
- VS Code 1.136.1 与 Light Modern，开发版和解包版无 Foam 各通过 51 项，13 项需 Foam。核对 Marketplace 最新稳定版 Foam 0.51.0 后，两种构建各通过 64 项。另用 VS Code 1.145.2 在隔离配置复测解包版与同版 Foam，通过 64 项。验证三个规划字段的真实悬停和通过概览记录交付，确认编辑器和磁盘一致，任务和目标不变。菜单选择使用脚本，未测物理按键、通知的视觉效果或多个窗口同时提示。
- CLI 测试（`packages/cli/src/agent.test.ts`）覆盖单文件范围、近期三次回应、既有工作流的隔离、承诺变化、草稿权限和五分钟启动。解包 CLI 验证 4 个查询、11 个工作流、Demo 28 个预览及 JSON，未发现断链，工作簿原件未变。使用 Claude、Codex、OpenCode 离线替身分别比对 9 个普通预览和 1 个单项简报与实际标准输入。核对定时配置格式、私有草稿和旧配置跳过，未加载定时任务。
- 未调用真实模型、钥匙串或外部 Apple 服务，未操作个人笔记库。没有验证长期行为改变或模型回复质量。时间和健康工具仍仅做选型。

## 2026-12-16 收工与复盘

[收工操作](USER-GUIDE.md) · [取舍和重选](plans/2026-12-16-goals-and-feedback-design.md#按问题组织) · [工具选型和待办](plans/2026-12-16-external-tools-design.md#时间与健康工具选型)

安装包 `lifeloop-vscode-0.1.9-f3128763.vsix` 的 SHA-256 为 `f312876310cee46c02afd2265261a1c0fe264085455267eb06143976e1532040`。开发版和解包版入口、CLI、工作流与模板逐文件比对一致。

- `npm run verify` 通过，76 个测试文件，1,425 项通过，跳过 3 项 SilverBullet 实机对照。[命令用例](../packages/vscode/test/commands.test.ts)覆盖截至明天的有效期限、停放和继承、计划去重、默认退出、取消提示和两次 Now 变化。旧的明日规划继续可用。
- VS Code 1.136.1，隔离的 Light Modern 配置。开发版与解包版无 Foam 各通过 50 项，另有 13 项需要 Foam。按 Marketplace 核对最新稳定版 Foam 0.51.0 后，两种构建各通过 63 项。另用本机 VS Code 1.145.2 可执行文件与独立配置复测解包版及同一版 Foam，63 项通过。收工用脚本选择菜单项，验证真实宿主写入和不写入，未测物理按键、屏幕布局或读屏效果。
- 手动选段（`packages/cli/src/agent.test.ts`）覆盖无事实页的对练、同页其他任务和规划、相邻私密小节、空选择及错误路径。无范围的维护工作流继续拒绝执行。解包 CLI 验证 4 个只读查询、11 个工作流、Demo 25 个本地预览及 JSON。用离线替身比较 Claude、Codex、OpenCode 三个入口收到的 27 份输入与预览一致。
- 未调用真实模型，未连接 Apple 服务或时间与健康应用。提示词、输入范围及操作可测，模型回复质量和长期行为变化仍需实际使用验证。时间与健康工具仅完成公开资料选型。

## 2026-12-16 休闲与行为改变

[研究与取舍](plans/2026-12-16-goals-and-feedback-design.md#科学证据与功能取舍) · [操作](plans/2026-12-16-goals-and-feedback-design.md#按问题组织)

安装包 `lifeloop-vscode-0.1.8-45e70ebb.vsix` 的 SHA-256 为 `45e70ebbc84564bd9e5450a803f660aeacba31eb3c7367d18d8fef5ace52ee7a`。开发版与包内入口、CLI、工作流和模板相同。

**后续复验**　按最新稳定版策略，核对 [Marketplace](https://marketplace.visualstudio.com/items?itemName=foam.foam-vscode) 和本机正式版均为 0.51.0。将此前单独运行的文件夹改名检查纳入[默认 Foam 测试](FOAM.md#reproduce-coexistence-checks)。同一安装包与开发版各通过 62 项，无跳过。任务独立环境各通过 49 项，13 项依赖 Foam。确认单个子文件随目录移动、普通链接与标题链接的定义都指向新路径，未保存内容保留且保存后与磁盘相同。多级批量移动、重名和 SB 特殊引用不在此结论内。下列双版本结果保留作调整策略前的记录。

- `npm run verify` 通过，1,417 项测试通过，3 项 SilverBullet 实机对照跳过。CLI 测试（`packages/cli/src/agent.test.ts`）覆盖同日日记里的工作、精力与休闲分开选入，普通兴趣页不产生排期或工作提案。预演提示保留先回答、再反馈的顺序。
- VS Code 1.136.1 和 Light Modern，开发版与解包版分别运行。无 Foam 各通过 49 项，13 项需 Foam。Foam 0.44.6 与 0.51.0 各通过 61 项，跳过文件夹改名。两版均验证 Habit 建页、Joy 表格顺序、同级小节分隔及保存日记后重新渲染。
- 首次开发版 Foam 0.51.0 的历史周回顾测试读到原始占位符。预览会在索引未就绪时保留原文。调整测试，仅当整段仍为原文时限时等待。任何错误替换立即失败，仍校验源文件、周次和 CRLF，只执行一次冻结。没有修改产品的索引或写入逻辑，首次事件的具体触发原因未确定。
- 包内 CLI 核对 4 个查询、11 个工作流、20 条 Demo 示例及 JSON 对照，初始库无断链，模拟工作簿未变。用离线替身核对 Claude、Codex、OpenCode 接收的休闲、预演、长期培养和倾诉输入与预览相符。未连接真实模型、Apple 服务或个人库。没有验证实际回答质量或长期行为效果。

## 2026-12-16 长期培养与自我照顾

[使用方法](plans/2026-12-16-goals-and-feedback-design.md#按问题组织) · [设计取舍](plans/2026-12-16-goals-and-feedback-design.md#长期培养与自我照顾)

安装包 `lifeloop-vscode-0.1.7-33875755.vsix` 的 SHA-256 为 `338757558180cab554b4b4dbc9a6d9827d14bde388e9802e08f3349021e8f41d`。扩展入口、CLI、工作流和模板与开发版逐字节一致。

- `npm run verify` 通过，1,415 项测试通过，跳过 3 项 SilverBullet 实机对照。覆盖成长页不产生任务或回看、跨三个月的选段、个人和工作资料分开、相邻段落不进入预览、减负时保留正式期限和等待风险。
- VS Code 1.136.1 使用 Light Modern。开发版和解包版分别运行，无 Foam 时各通过 49 项，12 项需 Foam。Foam 0.44.6 和 0.51.0 各通过 60 项，均跳过文件夹改名。两版均实际创建 Growth、Reflection 和更新后的 Goal 笔记。
- 从安装包运行 4 种查询、11 个工作流的预览和 JSON 对照、Demo 的 17 条工作流示例。无断链，模拟工作簿不变，自动同步关闭。用离线替身核对 Claude、Codex、OpenCode 在成长回看和倾诉两种场景的标准输入，均与预览正文一致。
- 验证覆盖输入、提示词、模板和隔离样例。没有请求真实模型，没有访问 Apple 服务或个人库。未验证模型回应质量、长期培养效果或临床用途。

## 2026-12-16 习惯回顾

[用法](plans/2026-12-16-goals-and-feedback-design.md#按问题组织)

安装包 `lifeloop-vscode-0.1.6-082dfa25.vsix` 的 SHA-256 为 `082dfa25a3c9cb1c63706604382fbceede642034c5f525244e07241fed993a94`。与本机 0.1.5 对照，扩展和 CLI 入口逐字节相同。增加了可选的 Habit 模板，调整周回顾、策略复盘和 Agent 使用说明。

- `npm run verify` 通过 76 个文件的 1,412 项测试，跳过 3 项实时 SilverBullet 检查。隔离 Demo 两页各产生一次未来回看，没有开放任务。未选小节时不包含观察正文。4 个查询、11 个工作流预览与 JSON 对照、12 条示例命令通过。未测真实模型建议和长期行为效果。
- VS Code 1.136.1 浅色主题，开发版与解包版无 Foam 各通过 49 项，12 项需 Foam。Foam 0.44.6 各通过 60 项。Foam 0.51.0 开发版通过 60 项，解包版首次 59 项通过，历史周回顾写入前的预览仍是占位符。同包在两个新隔离库分别通过 60 项。索引未稳定时预览会保留占位符，此次原因未能确定。未改动该检查。两版 Foam 均验证 Habit 建页，文件夹改名仍跳过。

## 2026-12-16 目标、决策与反馈

[使用方法](plans/2026-12-16-goals-and-feedback-design.md#按问题组织) · [设计取舍](plans/2026-12-16-goals-and-feedback-design.md)

基于 `2d7b707` 和当日工作区。安装包 `lifeloop-vscode-0.1.5-9bad09ec.vsix` 的 SHA-256 为
`9bad09ec7499f88c51d63c3f2d9a337b6cf2bfd8b3de4f9375ca0687a22fad1c`。开发版与包内入口、CLI、工作流和 Foam 模板一致。

| 验证面 | 结果 |
| --- | --- |
| 仓库 | `npm run verify` 通过。76 个文件，1,411 项通过。未连接实时 SilverBullet 客户端，3 项跳过 |
| VS Code 1.136.1 与 Light Modern | 开发版和解包版分别运行。无 Foam 时各 49 项通过，12 项待 Foam。配 Foam 0.44.6 或 0.51.0 时各 60 项通过，均跳过未验收的文件夹改名。含已过目标日定位、Goal 和 Experiment 建页 |
| VS Code 1.145.2 与 Foam 0.51.0 | 解包版在完整隔离 Demo 的浅色主题中，经 Life Overview 选择晨间写作的目标，记录决定并约一周后回看。重读文件和周回顾，决定从一条增至两条，结果仍为两条。另核对日记、反链、聚合、附件链接和 Inbox 排期。菜单使用脚本选择 |
| CLI 与范围（`packages/cli/src/agent.test.ts`） | 4 个查询、11 个工作流预览及 JSON 对照通过。运行 Demo 的 10 条命令，初始库无断链。覆盖混合隐私页、CRLF、示例与注释、列表内的标题、重名、相邻小节、绑定字段、目录重叠、路径限制和输入上限。季度判断排除后来的达成记录 |
| 目标与复盘（`packages/semantic-core/src/plans.test.ts`） | 过去的目标日不计入逾期任务，到期回看在同一行提示。测试第六项之后的搜索和展开、结束与重开、未来历史、确认的决定与实际结果分别进入下次预览 |

Codex、Claude 和 OpenCode 用本地模拟程序核对收到的合成输入。未请求真实模型、注册定时任务、访问个人笔记或操作真实 Apple 条目。本轮只验证资料、操作和草稿传递，模型建议质量与长期生活效果尚无实测。

## 2026-12-16 日常操作与索引刷新

[收件箱](USER-GUIDE.md#13-处理-inbox) · [周回顾](USER-GUIDE.md#6-weekly-review) · [隔离演练](../examples/demo-vault/START-HERE.md#2-连续处理-inbox) · [宿主测试](../packages/vscode/test/suite/extension.test.ts)

基于 `2d7b707` 和当日工作区。安装包 `lifeloop-vscode-0.1.4-fd173105.vsix` 的 SHA-256 为
`fd173105b66beb5c0b066eb418187c023b400def28d960961da9a135d344e425`。核对了实际加载的入口，开发版与包内扩展、CLI、工作流和模板一致。

| 验证面 | 结果 |
| --- | --- |
| 仓库 | `npm run verify` 通过。76 个文件共 1,400 项通过。未连接实时 SilverBullet 客户端，3 项跳过 |
| VS Code 1.136.1 | Light Modern 下开发版和解包版独立运行各 48 项通过，跳过 12 项 Foam 检查。搭配 Foam 0.44.6 和 0.51.0 各 59 项通过，均跳过未验收的文件夹改名。测试通过实际扩展命令验证未保存草稿的读取、勾选和落盘 |
| VS Code 1.145.2 与 Foam 0.51.0 | 用解包版和完整 Demo 做浅色主题定向检查。通过 Quick Actions 把取快递排到明天，把送货确认关联到搬家项目并标 Waiting。另核对日记、反链、专题查询、双表和附件链接。4 个 CLI 查询、8 个工作流预览及 JSON 对照通过 |
| [普通单页编辑](../packages/vscode/test/language-features.test.ts) | 隔离模拟中，关闭 Lua、静态任务规则、一个未保存页面，包含诊断的单次刷新在 10、100、1,000 页样例分别从 20、200、2,000 次 `vault.read` 降到 1 次。只计该接口调用，不代表磁盘读取数或真实耗时 |
| [索引与写入](../packages/vscode/test/views.test.ts) | 多页、策略变化、草稿关闭、跨窗口变更不沿用单页结果。人物身份、互动关联和日期变化会更新跨页诊断。外部工具改写关闭的页面后，文件通知使下次刷新执行完整核对。回看改期前重查关联期限。模拟 Apple 取标题时新增声明页会阻止写入 |
| [键盘流程](../packages/vscode/test/commands.test.ts) | 取消选周恢复筛选和位置，打开可编辑周回顾不会自动冻结。会后选人、选类型、备注和子任务各步取消均停止，保留已保存内容。单人记录省去一次无输入变化的重复刷新，每个实际提示后仍重新核对 |

宿主测试用脚本选择菜单，未手工逐键验收。所有 Apple 场景使用模拟数据，未操作个人库或真实 Apple 条目。

## 2026-12-16 外部成果与跟进

[分工和取舍](plans/2026-12-16-external-tools-design.md) · [使用方法](FOAM.md) · 生成样例测试（`packages/vscode/test/demo-vault.test.ts`）

基于 `2d7b707` 和当日工作区。安装包 `lifeloop-vscode-0.1.3-379d5bdf.vsix` 的 SHA-256 为
`379d5bdf33f752c519b89ef85a9dd0a9011aec836d1d4e7e8774706773439aac`。开发版和包内的扩展、CLI、工作流与四份可选 Foam 模板逐字节一致。

| 验证面 | 结果 |
| --- | --- |
| 仓库 | `npm run verify` 通过。76 个文件共 1,373 项通过。未连接实时 SilverBullet 客户端，3 项跳过 |
| VS Code 1.136.1 | Light Modern 下开发版和解包版分别独立运行，各通过 47 项，跳过 12 项 Foam 相关检查。搭配 Foam 0.44.6 和 0.51.0 分别各通过 58 项，均跳过未验收的文件夹改名。核对了实际加载入口 |
| [真实宿主测试](../packages/vscode/test/suite/extension.test.ts) | 验证别名补全、三种模板的文件路径与正文、链接后才出现的聚合章节、同日不同主题、1:1 嵌入和双表隔离。修改阶段能让一行退出表格，原任务保留。0.51 另外核对了新日记到上一篇的定义跳转 |
| VS Code 1.145.2 与 Foam 0.51.0 | 用同一包、完整 Demo 和浅色隔离配置定向检查已有日记、职业时间线、周页两篇候选、搬家页与 Excel 原件链接。额外临时生成两组各 40 条记录，每组新增 32 条显示、8 条已结束不显示，未混入另一组和历史正文。这是功能检查，未测性能上限 |
| CLI（`packages/cli/src/agent.test.ts`） 与资料边界 | 4 个查询、8 个工作流的本地预览与 JSON 对照通过，初始 Demo 无断链。三条候选只来自选定的普通列表首行。Excel 按字节保留，附件不进入工作流，归档页只产生明确设置的回看。四个项目共用一个九十天目标，家庭来访只创建一条沟通任务 |

没有操作个人笔记库、真实 Apple 条目、在线表格或外部 Agent 服务。未验证 Excel 原生打开、跨应用实时同步、手工逐键体验或长期使用成本。表格接入采用原件链接或手动归档，无单元格同步功能。

## 2026-12-16 长期日志与只读工作流

[场景与取舍](FOAM.md) · [工作流说明](plans/2026-12-16-goals-and-feedback-design.md#按问题组织) · [隔离样例](../examples/demo-vault/START-HERE.md) · 测试（`packages/cli/src/agent.test.ts`）

基于 `2d7b707` 和当日工作区。安装包 `lifeloop-vscode-0.1.2-9d10e523.vsix` 的 SHA-256 为
`9d10e52362d9e201223ca771ab42774b3da85d7e5a2b19253bedbb97adbe6102`。

| 验证面 | 结果 |
| --- | --- |
| 仓库 | `npm run verify` 通过。76 个测试文件，1,370 项通过。未连接实时 SilverBullet 客户端，跳过 3 项。仓库根目录构建和安装包内扩展、CLI 及工作流文件逐字节一致 |
| VS Code 1.136.1 | 开发版与解包版均使用 Light Modern，独立运行各通过 47 项，跳过 10 项 Foam 专属测试。搭配 Foam 0.44.6 各通过 56 项，文件夹改名仍有 1 项未验收。核对了实际加载入口摘要 |
| 长日志与调研 | [真实宿主测试](../packages/vscode/test/suite/extension.test.ts)用生成的日记、职业和申请页核对三个日期的先后顺序、同日小节的展示范围及调研单独列出。验证主题反链可找回反馈与测量，周页按标签找日记与主题。开发版用迁移日记模板，解包版用 Demo 模板，并验证 LifeLoop 追加互动时保留已有段落 |
| VS Code 1.145.2 和 Foam 0.51.0 | 另在隔离浅色配置中对同一包和完整 Demo 做了定向测试。打开当天已有日记未改写，引用查询、测量嵌入、周页标签、跨月日记排序、专题分节和调研列表通过。此版本组合未重跑全套宿主测试 |
| CLI 与运行边界 | 安装包的 4 种只读查询、8 个工作流的本地预览与 JSON 对照通过。使用模拟进程验证三种 Agent 适配、原库读写限制、异常响应、超时与私有报告。三份配置通过 `plutil` 校验，未加载。没有使用真实模型、钥匙串密钥、个人库或 Apple 条目，未测模型回答质量与长期实际维护成本 |

## 2026-12-15 长期规划

[使用步骤](USER-GUIDE.md) · [取舍与格式](plans/2026-12-15-long-horizon.md)

以 `2d7b707` 和当前工作区构建。安装包 `lifeloop-vscode-0.1.0-47994c81.vsix` 的 SHA-256 为
`47994c81fd54ad625033784f9cedff6b664913da2600457693139aa476a9d1cc`。

| 验证面 | 结果 |
| --- | --- |
| 语义与保存 | 语义样例（`packages/semantic-core/src/plans.test.ts`）覆盖公历间隔、中断、跳过以外的实际写入、重建、失效引用、无效与冲突日期、冻结和围栏隔离。[命令样例](../packages/vscode/test/commands.test.ts)验证跳过、跨午夜、准备行动、切换来源、索引失败，以及编辑期间磁盘被替换后不再自动保存 |
| 仓库验证 | `npm run verify` 通过，74 个测试文件，1,341 项通过。未连接隔离 SilverBullet 客户端，3 项跳过 |
| 真实 VS Code 1.136.1 | 开发版和解包后的 VSIX 分别独立运行，各 46 项通过、8 项 Foam 相关跳过。搭配 Foam 0.44.6 各 53 项通过、1 项目录改名跳过。四次均确认 Light Modern、在 CRLF 页面约回看、重建索引后完成回看、保留原任务。包内入口与打包时构建逐字节一致 |
| 证据范围 | 真实宿主使用脚本选择菜单。未覆盖完整真人键盘、中文输入法、真实多窗口竞争、长期使用耗时与外部设备交接。新回看只在扩展内展示，没有系统推送。真实 Apple 桥接在测试中禁用 |

## 2026-12-15 手机捕获、日历关联和窗口检查

[设计取舍](plans/2026-12-15-mobile-capture-design.md) · [使用步骤](USER-GUIDE.md)

| 场景 | 本轮验证 |
| --- | --- |
| 专属清单的新提醒 | 模拟读取（`packages/apple-bridge/src/discovery.test.ts`）验证清单标识、时间、重复和截断。语义操作（`packages/semantic-core/src/mutations/external-task.test.ts`）覆盖普通标题、恶意结构、自定义任务状态和 Keep task。[命令](../packages/vscode/test/apple.test.ts)验证无绑定时首次导入、旧清单授权、迟到、解绑、重复归属和保存中变化 |
| 单次日历事件 | [同步](../packages/apple-bridge/src/calendar-sync.test.ts)验证仅关联时双方改名、同名和旧冲突均不授权同步标题。命令覆盖同名选择、全天变化、已有任务变化、取消和转任务后的普通标题同步 |
| 启动和切回窗口 | 模拟时钟和已连接的扩展实例验证启动首条导入、连续焦点、周期碰撞、读到一半关闭又开启、退出和无效间隔。按启用时刻和已处理的提醒 ID 筛选，未验证设备推送 |
| 升级与窗口共享 | 私有同步记录（`packages/apple-bridge/src/state.test.ts`）覆盖目录别名、启用边界、损坏记录和保留已确认的阶段。隔离运行旧版本读取器，确认未启用时可继续使用 v2，新增任一限制后旧读取器拒绝 v3 |

基于 `2d7b707` 和当日工作区。安装包 `lifeloop-vscode-0.1.0-2f5b2a2b.vsix` 的 SHA-256 为
`2f5b2a2b04ceb564001b9f29bbd089ab125cba19dda1d0886314b497f162f0cc`。

- `npm run verify` 的类型、上游文件和字段检查通过。73 个文件共 1,291 项通过，未连接实时 SilverBullet 客户端，跳过 3 项。
- [VS Code 1.136.1 宿主](../packages/vscode/test/suite/extension.test.ts)使用 Light Modern，开发版和解包版分别通过 45 项，各有 8 项留给 Foam 环境。搭配 Foam 0.44.6 各通过 52 项，文件夹重命名仍有 1 项未验收。四轮均核对加载入口摘要。使用脚本选择菜单，未逐键人工操作。同步时保持另一篇 Markdown 的焦点、光标、内容及保存状态。
- 另用同一扩展入口验证无活动编辑器的场景。写入和后续绑定核对通过，但 Foam 0.44.6 的 `onWillSaveTextDocument` 监听器会因活动编辑器为空报错。打开普通 Markdown 编辑器的四轮测试未再出现该错误。未修改 Foam。
- 20 个 AppleScript 脚本在禁止发送 Apple 事件的沙箱内编译通过。所有集成测试均用合成 Apple 条目和隔离笔记库。未测试真实账号、授权弹窗、iCloud 送达或手机、Siri、手表端到端操作。

## 2026-12-15 指定周、任务取消与只读议程

[设计取舍](plans/2026-12-15-week-cancellation-agenda-design.md) · [操作指南](USER-GUIDE.md) · [升级说明](../COMPATIBILITY.md#tier-3--ours)

| 场景 | 证据和边界 |
| --- | --- |
| 补做一周的回顾 | [选周与模板](../packages/vscode/test/commands.test.ts)覆盖跨年、无效日期、已有页面和取消返回。报告按所选周列出带日期的完成与明确互动，开放事项依然取当前数据 |
| 取消和重开 | 语义写入（`packages/semantic-core/src/mutations/cancellation.test.ts`）保留正文和子项。[查询](../packages/semantic-core/src/projections.test.ts)和 [CLI](../test/conformance/parity.test.ts)区分开放、取消和完成。契约 2.0.0 保留原始 done 语义 |
| Apple 绑定 | [提醒事项](../packages/apple-bridge/src/sync.test.ts)与[日历](../packages/apple-bridge/src/calendar-sync.test.ts)阻断取消项同步，保留重复绑定检查。取消需先显式解除本地绑定，外部原件仍在 |
| 计划时看日程 | 时间范围（`packages/apple-bridge/src/agenda.test.ts`）覆盖全天、跨日、夏令时和截断响应。[命令](../packages/vscode/test/apple.test.ts)覆盖权限、连接改变及退出。只读范围限本库专属日历的单次事件，实际 Apple 数据尚未验收 |

本次隔离验证基于 `2d7b707` 和当日工作区。安装包为 `lifeloop-vscode-0.1.0-b063bde3.vsix`，
SHA-256 为 `b063bde3cc00e7db60822dfb1f6a835850842b1bdf4a556c0572a20d9f202a2e`。

- `npm run verify` 的类型、上游文件和字段检查通过。71 个测试文件共 1,233 项通过。缺少运行中的 SilverBullet 客户端，跳过 3 项实时对照。
- [真实扩展宿主](../packages/vscode/test/suite/extension.test.ts)使用 VS Code 1.136.1，确认主题为 Light Modern。开发版与解包版各通过 44 项，各跳过 8 项 Foam 测试。搭配 Foam 0.44.6 时各通过 51 项，目录改名仍有 1 项未验收。两次解包测试均核对了实际加载的入口文件摘要。菜单选择由脚本驱动，未做逐键人工验收。
- Apple 测试使用合成条目，17 个 AppleScript 在禁止发送 Apple 事件的环境中编译通过。议程定向测试分别在洛杉矶与 UTC 时区执行。单独运行无应用访问的日期转换，核对春秋切换日的 23 和 25 小时区间。未验证实际授权、真实条目、通知或设备间传播。
- `npm run demo:vault` 成功生成[隔离样例](../examples/demo-vault/START-HERE.md)。样例关闭自动同步，议程练习停留在未连接提示。

<a id="2026-12-15-已复现的例外"></a>

## 2026-12-15 十项修复与回归验证

在 `2d7b707` 和当日未提交工作基础上修正以下十项。原复现输入保留在左列，右列链接到对应的回归测试。
测试用临时 Markdown、隔离配置和模拟 Apple 条目。

| 原复现输入 | 修正后的行为与证据 |
| --- | --- |
| 从任务 A 选到 B，Complete 取首行，Cycle 取光标行 | [正向、反向、多光标](../packages/vscode/test/language-features.test.ts)都不能隐式提交单任务操作。明确的列表行和多行摘录仍可用。[真实窗口](../packages/vscode/test/suite/extension.test.ts)验证了跨行拒绝和单行可用 |
| Notes 已导入 A，手机改 B，本地保留 A 或另改 C | [转任务、计划、关联、归档](../packages/vscode/test/apple.test.ts)均核对专属空间、同步记录及原件。未同步编辑和冲突保留在待处理区。写后不确定会暂停。[跨行标记和引用示例](../packages/apple-bridge/src/notes.test.ts)分开处理 |
| 直接在已完成任务上运行 Add to Calendar | [命令](../packages/vscode/test/apple.test.ts)和[创建接口](../packages/apple-bridge/src/calendar-sync.test.ts)按实际勾选标记及当前自定义状态判断。日历和提醒均要求任务未完成，弹窗期间变更也会复查 |
| 两页共享一个事件标识，或第二条任务还有另一个事件字段 | [会前简报](../packages/vscode/test/apple.test.ts)先固定目标，再核对库内唯一性。读取后复查，包含未保存文档。[查找绑定](../packages/apple-bridge/src/locate.test.ts)排除注释和示例，未通过核对时仍可单看 Person Context |
| 手动取消勾选，留下当天的安排日和完成日 | [日终、周回顾](../packages/semantic-core/src/projections.test.ts)只统计已完成且日期有效的任务。[跨周冻结](../packages/vscode/test/commands.test.ts)还覆盖自定义状态与未保存的原文 |
| 项目页只有未标日期的已勾选任务 | [Project Resumption](../packages/semantic-core/src/projections.test.ts)只列有日期的完成项。[Find Task](../packages/vscode/test/commands.test.ts)的 Completed 仍可找回未标日期的任务 |
| 开放任务写了 `[scheduled: 2026-02-30]` | [无效日期](../packages/semantic-core/src/projections.test.ts)不顺延到下月，错误安排不进入 Backlog，有效的截止日仍生效。修正或清除安排后重新计算 |
| 默认 Inbox 和自定义收件箱的待处理内容不同 | VS Code [回顾查询和预览](../packages/vscode/test/preview.test.ts)、[Lua](../packages/semantic-core/src/lua/host.test.ts)及[冻结](../packages/vscode/test/commands.test.ts)使用工作区收件箱。CLI 仍默认读取 Inbox |
| Meeting Wrap-up 已写入 Journal，刷新时出错 | [逐步注入刷新失败](../packages/vscode/test/commands.test.ts)覆盖互动、子任务和完成。最终提示列出已保存的步骤，剩余步骤停止，不重放 |
| 创建后任务已变动，无法绑定，重启后难以查找原件 | 共享记录（`packages/apple-bridge/src/state.test.ts`）先保存有效 ID，再尝试绑定。失败后可查看暂停的操作和已保存的 ID。[丢失响应或存储失败](../packages/vscode/test/apple.test.ts)时不猜测 ID，不重复创建 |

### 本轮检查

- 在隔离副本运行 `npm run verify`，类型检查、上游代码和字段校验通过。69 个测试文件中 1,164 项通过，3 项实时 SilverBullet 测试跳过。另按修正后的预期重跑最初十个复现样例，全部通过，未重复计数。
- VS Code 1.136.1 使用独立的 Light Modern 配置。开发版与解包的 VSIX 各通过 41 项，另 8 项属于 Foam 套件。搭配 Foam 0.44.6 时各通过 48 项，目录改名 1 项未验收。核对了打包入口文件的 SHA-256。
- 两个独立 Node 进程验证同库互斥和记录可见性。16 个 AppleScript 在禁止发送 Apple 事件的环境中编译通过。没有验证真实授权、通知投递、Apple 条目读写或设备间传播。
- 用 `npm run demo:vault` 生成样例，调用扩展命令演练[申请跟进](README.md#从申请到确认)。摘录和来源保留，项目查询找回跨页任务，原任务继续等待，独立跟进可执行。互动和 Next 提示写入原文，下周查询仍可见未结束的等待。另用 CLI 核对默认收件箱和勾选状态。这些演练没有计入测试总数，也未测量长期使用负担。

## General notes

| Capability | Owner | Evidence and boundary |
|---|---|---|
| Wiki links, completion, definitions | Foam | The latest stable Foam gate checks ordinary links and completions in VS Code. LifeLoop registers no competing provider. |
| Backlinks / outgoing links | Foam | Foam contributes the Connections views. LifeLoop's separate Linked Tasks view aggregates task-level inherited links. |
| Tags and page graph | Foam | Foam manifest and bundle contribute Tag Explorer/search and graph commands. These are browsing features; LifeLoop keeps object-level inherited tags for task queries. |
| Page queries | Foam | Real-host list and table queries return the expected page and compose with LifeLoop preview hooks in both extension orders. Bundle inspection confirms tag/link/path/property filters plus list/table/count output. |
| Smart Folders | Foam | Foam contributes `.foam/queries/*.yaml` discovery and Smart Folder commands. Saved-query UI behavior is owned by Foam; LifeLoop has no parallel folder engine. |
| Daily notes and ordinary templates | Foam | The converted LifeLoop daily template is exercised through `foam-vscode.open-daily-note`; Foam expands its date variables. All four converted templates have parsed YAML frontmatter and no SB cursor marker. |
| Page / heading embeds | Foam | Real host renders a Foam embed beside a LifeLoop query in either plugin order. Inner LifeLoop execution inside an embed is not promised. |
| File rename | Foam / VS Code | Ordinary file rename, reference update, heading suffix and dirty source preservation pass in the Foam gate. |
| Folder rename | Foam / VS Code | The 0.51.0 test moves one child and resolves both ordinary and heading links while preserving unsaved text. A previous 0.44.6 failure remains in the historical record. |
| Search, Explorer, Outline, Git | VS Code | Native host features; no LifeLoop duplicate. |

## Daily workflow update

The new Today and Inbox title actions use existing commands. The task menu groups local actions,
context, planning and Apple bindings. Find offers direct scope selection. Now shows the last
direct `Next:` child and retains a verified target through a date edit. Waiting can create
a separate actionable follow-up, while a child still inherits parking. The native Review preview and snapshot
use the page week for completions and the current configured Inbox for pending items.

Headless coverage includes selection provenance, changed subtrees, scope switching, skip versus
cancel, stale closure facts, invalid dates and example checkboxes. The host suite exercises
the command path for a separate follow-up, quick conversion, a prior-week freeze and edits to
two unsaved documents. Picker answers in these host cases are scripted. Earlier GUI evidence below
applies to the earlier build. Apple object operations use doubles.

Today and both planning dates separate parked deadline warnings from actionable work.
Plan tomorrow groups dates through today separately from tomorrow. Find and planning lists
show searchable heading and parent context for same-page duplicates. Review and Find
reuse Task Actions. Filtering removes Skip until the visible order is known. Task dates must be
real calendar dates. Query blocks reject unsupported scope arguments and display Upcoming rows per
task. The core Upcoming projection remains grouped by date. Project and relationship summaries
share reads within one render, and writes still check live sources.

In the pre-spaces build on 2026-12-14, two isolated VS Code 1.145.2 processes opened separate workspaces on one sample
vault. A manual overlap and a real one-minute timer admitted one sync at a time. Window B
pulled a remote undo after window A pushed a new title. Disabling the timer during the Calendar
stage prevented the Notes stage. The packaged extension retained bracketed Note titles and
both Reminder title choices preserved a subsequent completion. Apple rows were synthetic.
A separate no-prompt version check from VS Code opened through macOS Launch Services reached
Calendar, Notes and Reminders. This does not qualify live object reads or writes.

## LifeLoop task contract

| Capability | Status | Evidence and boundary |
|---|---|---|
| Task extraction and context | Verified | Headless tests cover nested context, inherited tags/links, comments and SB-compatible objects. Three live-SB checks explicitly skip when no RuntimeAPI client is available. |
| SourceHandle and mutation validation | Verified | Exact task line/state receipt, duplicate-anchor refusal, same-version body/JSON reads, dirty-buffer writes and CRLF source offsets have regression coverage. Delayed tree/prompt/bridge actions require a guarded handle; page creation records expected absence. |
| Multi-character states | Verified on core, VS Code, CLI and bridge | Full names are retained; explicit `done` policy controls extraction and mutation. Unknown states refuse. Configuration changes, Lua declaration deletion and dirty declarations pass real-host tests. CLI uses explicit `--task-states`; it does not implicitly read VS Code/Lua configuration. Failed or changing policy transitions cannot certify or publish a mixed index. |
| Capture / Process / Today / Waiting / Projects | Verified; current task-only GUI K0 | Filesystem integration composes capture → process → schedule → complete → review. Capture Here is a named guarded mutation; global Inbox processing advances only after a successful action. Today separates overdue deadlines, due dates, current schedules and unfinished earlier schedules. Add from Backlog and Create independent follow-up keep their user intents separate. In the current isolated task-only host, Capture and Capture Selection wrote to Inbox while retaining editor B, its cursor/selection and the explicit TreeView target; Escape from a populated Capture input wrote nothing. The earlier Waiting submenu created a guarded child. Use Add Subtask for that operation now. |
| Plan Today / close today and plan tomorrow | Implemented; automated and task-only/Foam GUI-host K0 | One continuous native picker combines existing Today, Backlog and guarded task actions. The evening mode shows factual completions and remaining work, then tomorrow's constraints and candidates. Both planning modes open the Focus note for the planning date's actual week without closing the picker; automated coverage verifies cross-week selection and restoration of the query and selected result. On 2026-09-14, isolated task-only and Foam 0.44.6 hosts both opened `Weekly/2026-09-14.md` and retained the planning picker, scope and long-title task selection; Problems remained 0. Earlier current-host passes also verified Escape without writing, explicit scheduling for tomorrow, refresh and return. macOS Simplified Pinyin composition produced `ming tian`, accepted `明天`, and rapid Return/Escape caused no mutation. No Start/Stop state, execution order or automatic rollover is stored. |
| Actionable multi-day Upcoming | Implemented; automated and current task-only/Foam GUI-host K0 | The shared projection covers tomorrow through `today + upcomingDays`, including the end date, rejects invalid dates, includes actionable tasks only and groups each task once by its earliest in-range scheduled/deadline date while every row displays both facts. `Review Upcoming` is available from the sidebar menu and Command Palette; Plan Today exposes a visible Upcoming row and scope. The continuous picker preserves its query and a still-valid row key across reschedule and explicit re-entry after Open Source; an item leaving the range selects an adjacent result. Preview preserves focus. `Set as Now and open` revalidates through the existing command path. On 2026-09-20, isolated task-only and Foam 0.44.6 hosts showed the inclusive range, excluded Waiting, displayed both dates, accepted keyboard action/cancel, and retained zero Problems. Task-only restored an `expense` query and exact selected task after Open Source. In Foam, moving scheduled outside the range kept the same selected task because its deadline still matched and accurately displayed both facts. No ordering, rollover, capacity or Calendar claim is added. |
| Now / Progress / Resume Cue | Implemented; automated and current task-only/Foam host verification | Now remains a session-only guarded source hint. Existing task actions append ordinary Markdown Progress or Resume Cue children. `Add Progress / Resume Cue to Now` resolves the session target before prompting and the shared mutation revalidates it after input; it never falls back to the active editor task. Prompt-time drift writes nothing and offers Copy Text. The command does not navigate or restore focus, so the user's current editor remains active. Current task-only and Foam integration hosts confirmed editor B stayed active and only session target A received the Progress child. |
| Task Actions / source peek | Verified in real VS Code | One Quick Pick dispatches existing named commands. Its candidate menu uses the signed current task snapshot and no longer waits for a full task-state refresh; every chosen mutation still performs fresh validation. A cold task-only host accepted the complete immediate input `Open Relat` in the picker without writing any prefix into editor B. Peek Source uses `editor.action.peekLocations`; no Webview or second editor is maintained. |
| Find / Explain / continuous preview | Implemented; Foam GUI-host K0 verified | Find Task supports Open/Completed/Waiting/Someday/Cancelled/All scopes, session-only query/selection return and an optional focus-preserving selection preview. Preview generation guards prevent a slower prior selection from replacing the latest preview; mutation still uses the selected guarded handle. Under Foam 0.44.6, keyboard preview followed the latest selection; cancel plus Return to Last Find restored the query and exact handle. A narrow-window long-title pass retained identification, preview and Task Actions access. Find itself has not repeated the planning picker's Simplified Pinyin run. |
| Project page-scoped gaps and actions | Verified automatically and in current task-only/Foam GUI hosts | Active Project signals distinguish no open task, all Waiting and no actionable task on that project page. Paused projects have no action-gap. Stable project nodes provide Preview/Open/Add Next Action/Pause/Leave Unchanged; Add and Pause revalidate a fresh page snapshot. Preview reuses the read-only resumption result instead of showing only the source page, and Live Review restores its scope, query and selected Project afterward. On 2026-09-14, isolated task-only and Foam 0.44.6 hosts displayed separate “Open tasks on this project page” and “Related open tasks from other pages” groups, the membership caveat, and returned to the Project source; Problems remained 0 and Foam added no provider error. Task-only Add Next Action updated only the selected Project. |
| Project resumption and closure facts | Implemented; automated and task-only GUI-host K0 | The read-only Project Preview / resumption result separates open tasks on the Project page from related tasks on other pages, completed tasks and known Reminder/Calendar bindings. Undated tasks can appear in the recent group. Task-only previously opened a paused-project brief through `lifeloop-result:` and the `completed` path displayed the narrow closure counts; Escape left the Project active. Choosing `completed` or `archived` still requires a fresh guarded Project status write; tasks and external objects remain unchanged. |
| Add / Open Related Page | Add is verified automatically and in the current task-only GUI host; Open is verified automatically and in current task-only/Foam GUI hosts, including full Enter/Escape and narrow-window K0 | A selected task can add one direct link to an existing Project, Person or Note after task and target-page validation. Task Actions conditionally opens directly linked Person or Note pages, showing type and full path when a choice is needed. Current task-only and Foam 0.44.6 hosts confirmed the explicit task remained A while the editor showed B, Project and B links were excluded, the exact Note opened, Go Back returned to B and Problems remained 0. The narrow-window pass retained long-path identification. A fresh task-only host used Return to enter the related-page picker and open the exact long-path Note, Escape to cancel without changing B, and `Ctrl+-` to return to B; the TreeView target remained A and B stayed at line 1, column 1. Project navigation remains the existing Open Project action. The feature does not infer inherited or similar links, create or move a page, change project ownership, Process Inbox or create an Interaction. |
| Linked Tasks | Verified | Uses task-level inherited links, carries a guarded SourceHandle, and explains direct versus inherited relations without replacing Foam backlinks. |
| Personal relationship loop | Verified headless and in real VS Code/Foam | `tags: person` pages stay ordinary Foam pages. Explicit dated Journal interactions derive last contact and reconnect signals; follow-ups are ordinary guarded tasks. Meeting Wrap-up is implemented for an exact Calendar-bound task with direct Person links and lets the user independently choose Log Interaction, Add subtask and Complete. Its new combined picker has automated verification; real-host K0 is pending. Mentions never count as contact, and no CRM database, score or dashboard is maintained. |
| Completion history / reopen | Verified | Completion dates are written or removed by named mutations; the bridge uses the reported completion date or the observation date if a completion change lacks a date. |
| Review / freeze / weekly focus | Implemented; automated and GUI-host verification | Review interpolation is retained and a frozen snapshot remains unchanged after later vault edits. A live Review marker opens one fresh-query session with Open tasks, Active projects, Waiting, Someday, Completed this week, Unscheduled and Paused scopes; supported actions refresh in place and preserve a reasonable selection. Foam 0.44.6 verified the existing continuous Review interactions. In the current task-only host, clearing one direct `#waiting` item removed it and its inherited child from the Waiting scope, kept the same Review picker open, preserved `Scope: Waiting`, selected the remaining adjacent Waiting item and left editor B unchanged. The direct tag command now also reports when removing a direct parked tag leaves the same effective tag inherited; this increment is automated only. Task-only previously opened the ordinary next-week focus note at `Weekly/2026-09-14.md` with Focus, Related Projects / Pages and Not This Week sections and no copied task checkboxes. Frozen Review text remains navigation-only. |
| Review period facts | Implemented; automated and task-only GUI-host K0 | A read-only weekly report includes completed tasks with completion dates in the selected Monday–Sunday range and explicit interactions on reliably dated Journal pages. Task-only opened the current-week `lifeloop-result:` report and showed the fixture's dated completion. It explicitly omits task creation and Inbox processing because those facts have no reliable timestamps. |
| Baking | Verified core | Bake/update/unbake tests cover dynamic results becoming Markdown. This is not a general publishing framework. |
| Per-vault Apple spaces | Synthetic providers only | Apple Sync creates an independent list, calendar and folder on explicit setup. Each item operation checks unique name and stored ID. Checks run after activation, on returning to the window and periodically. Background checks skip closed apps. A running app may still require permission. |
| Apple Notes full-body import | Verified with fakes; real Notes pending | A whole plain-text body is one pending Inbox item: first line plus indented continuation lines. Rich content is read without claiming a lossless Markdown round trip. |
| Apple Notes pending sync | Partial, synthetic providers | One-sided plain-text edits propagate. Concurrent changes can enter Resolve. Rich Notes are protected from overwrite. Processing rechecks the dedicated Note and the pending Markdown entry. Unresolved changes block the handoff. See the [regression cases](#2026-12-15-十项修复与回归验证). |
| Reminders / Calendar | Verified with fakes; real apps pending | New reminders can enter Inbox. A completion transition can complete a task. One-off event conversion shares the title. Linking an existing task keeps both titles independent. Calendar owns time, recurrence, attendees and location. Calendar writes check current fields and verify the result. Cancelled or repeating events stay separate. Uncertain creations are retained for review. Divergence keeps the binding and pauses for Resolve. |
| External binding display/actions | Verified in real VS Code before latest UX pass | Exact task attributes receive lightweight 🔔/📅 decorations and hover Show/Detach/Copy actions. Apple Sync covers connected spaces in this vault and offers a read-only conflict diff. A native Output Channel records failures and conflicts. External systems only surface divergence; LifeLoop's VS Code Resolve command is the sole resolution control plane. It offers Confirm binding for matching titles, Use Markdown or Use Apple for conflicts, and explicit Detach. It refuses a choice if either side changed after it was shown. Windows running this version under the same Mac account share writer admission and confirmed comparisons per physical vault. Other hosts and older versions remain outside that guarantee. |
| Read-only derived documents | Verified in task-only and Foam hosts | Query Result and Pre-meeting Brief use the `lifeloop-result:` provider, remain outside the vault/index and retain bounded source navigation. Project Resumption and Review Period Facts use the same provider and were opened in the current task-only host. Review and Resolve have not been automatically migrated. |
| X-Ray | Verified | Uses JSON to explain LifeLoop objects; it is not a general inspector. |

## SilverBullet script compatibility

Official examples are retained by default. Trial absence is not a deletion criterion.
The host remains bounded: arbitrary JavaScript import, shell, network and unnamed page writes
are not enabled merely for parity because they bypass LifeLoop's mutation and ownership contract.

| API | Current support | Current implementation boundary |
|---|---|---|
| Lua language, SLIQ, `index.*`, `tags.*`, read-only `space.*` | Implemented | Official docs execute through the host; supported query and rendering paths have focused tests. |
| `command.define` | Adapted | Implemented through VS Code Quick Pick. Callback and cancellation are tested; SB keybinding metadata is not reproduced. |
| `taskState.define` | Implemented | Full state names, ordering, done policy and live invalidation are wired through production paths. |
| `actionButton.define` | Adapted | Implemented as VS Code status-bar commands and used by repository fixtures. |
| `space-style` | Adapted | Implemented as filtered, scoped Markdown-preview CSS; unrestricted editor CSS is absent. |
| `widget.*` / `dom.*` | Partial adaptation | Inline Markdown and allowlisted widget content render in preview; arbitrary DOM access, docks and refresh orchestration are absent. |
| `event.listen` / `event.dispatch` | Declaration compatibility only | Listener declarations are preserved and unsupported names are reportable; listeners are not fired by a general event bus. |
| `mq.*` | In-memory primitives only | Send, batch send, depth and subscription declarations exist; persistent delivery and a generic consumer loop are absent. |
| `service.define` | Declaration compatibility only | Definitions remain available to parsing and inspection; no background service supervisor runs them. |
| `syntax.define` | Declaration and matcher only | Definitions and safe matching exist; editor rendering and highlighting are not implemented. |
| SB `$anchor` / `page@…` refs | Explicit navigation | `lifeloop.openSbRef` resolves exact anchors/positions and refuses ambiguous/missing targets without creating files. Foam ordinary clicks may still offer a `Page@anchor` note; special-ref rename is not transactional. |

## Earlier verification records

The counts and host limitations below belong to earlier builds. Within these records,
“current” and “latest” refer to the build under test at the time.

- `npm run verify`: typecheck, vendor guard and schema guard pass; 65 test files and 918 tests pass; 3 live-SB checks skip because no RuntimeAPI client answered.
- Focused current Upcoming/Now verification: typecheck and 3 files / 124 tests pass; current task-only/Foam keyboard K0 is complete. Exact Simplified Pinyin composition was not repeated in this picker; the same native QuickPick path has earlier planning evidence.
- Focused current-slice verification: 3 files and 143 tests pass for weekly Focus return, Project Preview, read-only focus preservation and inherited-state feedback.
- Live SilverBullet 2.10.0: current result is SKIP. The isolated fixture and checks remain available, but no live RuntimeAPI client answered this run.
- Latest VS Code 1.136.1 background integration runner still aborts before extension loading in AppKit `_RegisterApplication` with `SIGABRT`; the crash report contains no LifeLoop stack. A GUI-launched Extension Development Host bypassed that runner failure. In task-only it verified the three Project signal labels, Add Next Action targeting, direct Add Related Link with typed/full-path candidates and zero Problems. With Foam 0.44.6 it verified the same Project signals plus focus-preserving Preview/close with the Project row still selected and zero Problems.
- Current Foam GUI-host K0 verified Live Review mutation-and-refresh continuation, adjacent selection, rapid Return/Escape, Find keyboard preview, cancel/return restoration, narrow-window/long-title handling and the evening planning mutation/return path. Current task-only K0 verified Plan Today scope/cancel, the complete review-today → plan-tomorrow flow, an explicit saved schedule mutation, Project Resumption, Project closure-check cancellation and Review Period Facts. macOS Simplified Pinyin was switched on at the operating-system level; per-key input composed `ming tian`, Space accepted `明天`, and rapid Return/Escape returned without mutation. This IME evidence applies to the native planning QuickPick, not the managed-field suggestion widget.
- Current VS Code 1.136.1 integration gates pass with the newly built development extension: task-only has 28 passing and 8 Foam-only pending; Foam 0.44.6 has 35 passing and 1 known folder-rename pending. Both profiles include the new Now A/editor B target-isolation check. No extension was installed or published.
- Current isolated GUI-host K0 opened `Review Upcoming` from the Command Palette in task-only and Foam, exercised keyboard action/cancel and source return, and retained zero Problems. The task-only session restored the exact query and selection after Open Source. The Foam session refreshed in place after a guarded schedule mutation and preserved the selected task when its deadline still matched. Literal `ming tian` input was accepted without mutation, but this pass did not switch the operating-system input source; the earlier native planning QuickPick remains the actual Simplified Pinyin composition evidence.
- Real Apple Notes and Calendar: SKIP because AppleEvent calls timed out on this host. Fake bridges verify Notes full-body import, pending two-way sync, retained Calendar creations, all three conflict paths and stale-resolution refusal. Reminders uses the same fake-backed verification; no personal external data was changed.
- Original trial and official sample sources remain unchanged; inventories use durable isolated copies.
