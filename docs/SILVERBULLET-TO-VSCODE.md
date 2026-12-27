# 从 SilverBullet 到 VS Code，迁移换来了什么

[设计文档地图](README.md#设计文档地图) · [兼容范围](RETAINED-SB-SCOPE.md) · [按版本核对验收](CAPABILITY-MATRIX.md) · [先改什么](#先改什么)

**迁移想换来两件事。** 写笔记时少花精力分类，以后仍能找回来。处理任务时，无论从哪个列表出发，都能核实并修改同一处原文。前一件事借助 VS Code 和 Foam，后一件事由 LifeLoop 掌握。

截至 2026-12-27，第二件事已有相当多的工程证据。第一件事能不能让日常生活更轻松，仓库还缺连续使用的记录。这是判断迁移是否值得的最大空白。

本文比较原版 SilverBullet 库、LifeOS 方案、历史评议，以及以 `2d7b707` 为基础的 12 月工作区和已记录构建（截至 0.1.35）。后续构建包含当时尚未提交的实现。单独检出上述提交无法复现全部功能。下文的改进建议尚未排期。

## 为什么换宿主

[迁移理由](../WHY.md)列出了两个长期成本。

1. **找回内容的成本。** 例如两个月前写了一条面试反馈，没加标签，也忘了放在哪个目录。先在 VS Code 搜正文、模糊打开文件、看 Git 历史，再用 Foam 顺着链接与反链找上下文。只有在找“我还答应做什么”时才需要 LifeLoop 的任务索引。这样可以继续写普通 Markdown，也省下维护第二套编辑器和插件生态的成本。
2. **保证写对原文的成本。** [原版实测](../ROADMAP.md#phase-4--execution-surfaces)记录了一次典型失败。2026-09-06，在查询结果里勾选任务，原文变成了 `[x]`，完成日期却没写进去。宿主发出了 `ref`，Space Lua 监听器只收到 `newState`。模拟完整事件的测试一直通过。上游可以修这一个问题，但任务定位和事件传递变动时，插件仍要等宿主发布并重新验证。现在可以固定上游版本，自己决定何时升级、验证和写回。

继续给 SilverBullet 打补丁，能保留手机网页端、开箱即用的同步和边渲染边编辑的体验。完全重写解析器又要承担任务含义漂移的风险。[最终分工](plans/2026-09-08-foam-boundary.md#feature-ownership)选了中间路线。换宿主，沿用上游解析代码，自己维护兼容测试。Foam 可选，单独安装 LifeLoop 也能处理任务。手机端改用外部应用交接，无法替代完整的移动笔记库。

## 哪些能力留下了

要分清两层。SilverBullet 决定 Markdown 里的任务、层级和链接怎么读。原版 [LifeLoop 库](../LifeLoop.md)在这些对象上定义了 Today、等待、周回顾等工作方式。

| 原来依赖什么 | 现在由谁提供 | 实际差别 |
| --- | --- | --- |
| Markdown 解析和对象提取 | [固定版本的 SilverBullet](../vendor/silverbullet/MANIFEST.json) + [LifeLoop 适配](../packages/semantic-core/src/extract.ts) | 直接调用上游 `indexMarkdown`，保留任务与列表、嵌套上下文、直接及继承的标签与链接、注释排除、页头属性和锚点。页面对象由适配层补齐，SQLite 索引可以重建 |
| 自定义任务状态 | [兼容契约](../COMPATIBILITY.md) | 保留 `TO DO`、`IN PROGRESS`、`DONE` 等已声明状态的完成规则。12 月的查询契约 2.0 另将精确小写 `[cancelled]` 保留为取消，既不待办也不计成果。旧库若自定义了同名状态，升级前先核对 |
| 定位与修改 | [特殊引用与写入校验](CAPABILITY-MATRIX.md#lifeloop-task-contract) | `page@pos`、`page@anchor` 和 `$anchor` 仍可显式定位。列表动作通过 `SourceHandle` 回到原文，检查内容和状态。重名或来源已变时停止。普通 Foam 点击和改名不会替你维护所有特殊引用 |
| 查询、脚本、模板 | [脚本兼容表](CAPABILITY-MATRIX.md#silverbullet-script-compatibility) | 保留对象查询、SLIQ、回顾插值、冻结和部分静态生成。Space Lua 默认关闭，启用后限时、只读，支持部分命令、动作按钮和预览。能识别事件或服务声明不代表会运行。通用模板、日记与嵌入交给 Foam |
| 每天与每周的行动 | [LifeLoop 工作流](README.md#场景与覆盖) | Capture、Inbox、Today、Upcoming、Waiting、Someday、项目和周回顾延续下来。增加 Now、进展、下次提示、独立跟进、指定周回顾和取消。Now 只在当前会话有效，写回原文的提示能跨会话保留 |
| 旧库特有的界面与批量操作 | [原版路线图](../ROADMAP.md)与[后续交接设计](plans/2026-12-26-mobile-handoff-design.md) | Audit 改用诊断。Inbox 条目提升为页面、按项目分提醒清单、任意选区批量投递都不能照搬。新版可多选符合条件的明日行动发送到专属清单，范围更窄 |

**一个容易误判的例子。** 在 Inbox 把摘录变成任务并链接项目，任务仍在 Inbox 的 Processed 下。项目预览能找到它，因为它和项目有关。只统计项目页本身时，不会把它算进去。Processed 说明整理已结束，任务可以还没做。这正是[指南评审](plans/user-guide-review.md)要求区分的三件事。

## 旧方案和评审改变了什么

| 对照依据 | 已采用或修订 | 还要注意什么 |
| --- | --- | --- |
| [LifeOS 愿景第 38 节](../LifeOS%20for%20VS%20Code.md#38-v1-success-criteria)与[早期评议](../review.md) | 普通笔记和单个复选框就能开始。按需增加锚点和外部绑定，沿用统一的写入接口。兼容验证从设想的双解析器对照改为固定上游代码、原测试和有限的在线对照 | [在线套件](../test/conformance/live.test.ts)核对开放任务、反链、过期来源拒写三例。近期记录中三例跳过，不能据此声称与运行中的 SilverBullet 全面一致 |
| [早期同步假设](../LifeOS%20for%20VS%20Code.md#41-修订记录)与[交接决策](plans/LifeLoop_Integration_Architecture_Alternatives_and_Codex_Handoff.md) | Notes 从单向捕获演变为待处理纯文本的有限双向同步，整理后停止。冲突保留两份，写入结果不明时暂停 | **重建索引只能恢复从 Markdown 派生的内容。** 专属空间、已处理 ID、上次比较结果和暂停状态须保留本机记录。换 Mac 或丢失记录后，不能凭同名清单恢复写入 |
| [行动循环 v2](plans/LifeLoop_Action_Loop_UX_Consolidated_Addendum_v2.md#sec-3)与[键盘方案](plans/2026-12-14-keyboard-design.md) | 两个可搜索菜单已覆盖常用动作。Find Task 可切状态和返回，Today 与 Actionable 能解释入选及未入选。Capture Here 被拒绝后可复制输入。原先候选的只读议程和主动关联事件已有受限实现 | 精确项目或人物筛选仍缺。日历限本库专属日历的单次事件。脚本选择菜单不能代替中文输入法、取消、焦点返回的真人走查 |
| [长期规划评议](../review-long-term.md)与[后续设计](plans/2026-12-15-long-horizon.md) | Life Overview 默认 90 天，可切 30 或 365 天。Plan Ahead 可提前准备，页面可约周期回看。[目标与反馈](plans/2026-12-16-goals-and-feedback-design.md)让 AI 辅助比较和复盘，由本人决定 | 每页一个回看约定。没有计划或期限的普通领域页不会自动浮现。季度重点仍靠手动引用。YAML、多主题回看和自动评分各有维护成本 |
| [关系设计第三轮](plans/reviews/relationship-language-design-r3-adjudication.md)与[实现第一轮](plans/reviews/relationship-language-implementation-r1-adjudication.md) | 设计在当轮范围内通过，日历问题另列。实现首轮要求整改，并明确指出交付证据不足 | 这两项结论各自绑定当时的文件。不能据此推断今天仍有全部旧缺陷，也不能用后续测试总数替代逐项核对。见[评审记录与清单](README.md#追溯历史评审) |

## 先改什么

**先减少会让人做错判断的提示，再看哪些操作反复费力。** 以下是建议的顺序和可以推翻建议的实际观察。

1. **让回顾说清日期依据。** [提醒比对](../packages/apple-bridge/src/reconcile.ts)区分 Apple 报告的完成日和本机观察日，[同步写回](../packages/apple-bridge/src/sync.ts)只传日期。若周日完成、周一才同步且 Apple 没给日期，事项可能落入新一周。先在同步结果中提示采用了观察日，在周回顾解释统计口径，用跨周样例验证。历史记录缺少依据时不倒推真实完成日。
2. **减少会后记录误写。** [C1 原方案](plans/2026-09-09-action-loop-ux-design.md#c1-meeting-wrap-up)要求确认参与人和日期。[输入框](../packages/vscode/src/commands.ts)只显示短名，输入结束后才取当天日期。建议同名时显示路径，保存前显示日记日期，跨午夜重新确认。把[重联提示](../packages/vscode/src/views.ts)的 “never contacted” 改为“暂无已记录的互动”。用两个同名联系人、跨日取消和空记录验证。
3. **验证迁移到底省了多少事。** 按[执行计划第 4 节](../LifeOS%20Execution%20Plan.md#4-the-38-success-criteria-sorted)，先用两周找回放错目录、无标签或无链接的资料，再看连续三周能否完成捕获、整理、执行和周回顾而无需退回旧工具。两段观察可以重叠。遇到困难只记一行“想找什么、卡在哪里、怎样绕过”。若反复找错同名项目或人物，优先在 Find Task 加精确范围。若反复漏掉无期限的责任，先试一页季度清单和一个回看约定。
4. **把手机交接按结果分开验收。** [0.1.27](CAPABILITY-MATRIX.md#2026-12-26-提醒只读核对与手机三端回传)有合成提醒完成、备忘录和日历改名回传，[0.1.34](CAPABILITY-MATRIX.md#2026-12-26-资料转行动与提醒核对)有提醒改名往返。[0.1.35](CAPABILITY-MATRIX.md#2026-12-27-mac-同步状态)记录 Mac 已查不到测试文件夹，手机仍显示，云端删除未确认。优先验证分享是否入库、手机是否收到通知和双方最终是否一致。遇到结果不明，先按原 ID 核对，避免重复创建或删除。

**暂缓扩张。** 只有在跨周复盘、重复会议或多日历安排反复造成遗漏时，再考虑自选日期范围、单次实例或按需读取其他日历。完整 Lua 宿主、另一套移动客户端、通用看板和自动排程会显著增加维护或授权成本，现有记录还没有证明它们能解决最初的找回与低维护问题。
