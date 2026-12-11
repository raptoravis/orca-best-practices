# cleanup：清理本次创建的团队

## 输入与授权

| 输入 | 规则 |
| --- | --- |
| cleanup | 默认 `false`；`true` 或明确的 cleanup 请求进入本流程 |
| manifest | 本次 setup 的 `manifest.json`；可从本会话已确认的 runDir 取得。多个运行不能唯一确定时集中询问，不挑最新一次代替 |
| scope | 默认包含该次创建的 bots、group、automations，以及确有创建记录的原生 workflow 和团队专用业务绑定；用户指定更窄范围时遵从 |
| dryRun | 默认 `false`；`true` 或“只预览”只做盘点、影响分析和计划，不修改平台对象 |

以上是 skill 参数，不是可直接传入 Orca 的 flags。只有“增加 cleanup 功能”等编辑请求时，仅修改 skill。执行 cleanup 须有针对该次团队的明确删除请求；用户已明确要求删除且目标与影响可核实，则展示具体范围后继续执行，不另设泛化确认关卡。“看看能清理什么”只预览。

不把 scope 中的“等”扩展到仓库、worktrees、worker、账号、连接器、凭据或外部工单。Bot 删除可能连带其 Home、聊天、记忆、条目、规则或工作区；先从当前帮助/原生 UI 查明实际级联范围并展示。若额外影响超出已授权范围，或不可逆影响无法确定，只暂停对应删除并就具体影响请求决定。保留 runDir、manifest、回执、workflow 文件和备份；删除这些文件或任何代码/工作区需要单独明确范围。

## 只读盘点与清理计划

1. 按 [setup.md](setup.md) 选择并复用 CLI，加载目标实例当前 guide 和帮助；通过支持的 list/show、host/project 查询核对 instance、host、project/repo、Bot ID/Home、group ID/成员、automation ID/owner 及创建回执。manifest 是记录，不是权限或身份的唯一依据。前缀只用于发现；同名不同 ID、共享对象、owner/实例不明或缺创建证据的对象不删除，标记 BLOCKED。
2. 仅使用当前帮助列出的删除、暂停或取消接口。先读 `bot --help`、`automations --help` 及实际支持的子命令帮助；group、workflow、绑定也先发现其受支持接口。无删除 CLI 时按可用的原生 UI skill 操作，不猜 `bot delete`/`group rm` 等命令，不直接删 Home、托管文件或数据库来模拟删除。接口要求 owner 上下文时使用真实 owner 的受支持交接；禁止伪造身份。执行者自身也在待删名单时，先交给名单外且有权限的执行者，不能删除后仍声称能完成核验。
3. 完整查询本次对象的自动化、业务绑定、活跃 runs、workers、group 成员及 pending 创建卡；分页/truncated 必须查完。仅接收卡片但未创建的对象不算 Bot。manifest 不完整时可结合原始创建回执恢复真实 ID；无法证明归属就留下缺项，不按名称补猜 ID。
4. 输出简短计划：精确实例/project/run ID、逐对象类型/名称/真实 ID、删除依据、依赖和级联影响、保留目录与阻塞项。保存为 runDir 内 `cleanup-plan.md`，更新 manifest 的 cleanup 记录，不覆盖原始创建历史。dryRun 到此结束，记录 `planned`，不报告已清理。

## 执行与续办

- 先阻止新业务进入，再清依赖，最后删 Bot：通常是本次专用自动化/业务绑定 → 专用原生 workflow/group → bots。根据当前平台的实际依赖调整顺序，避免删除 owner 后留下无法操作的规则。停用也是修改，按 setup.md 的身份校验与自动化能力发现要求执行；每次改自动化前重新读 `trigger-options --bot <actual-name>` 和当前 edit/show/删除帮助。
- 发现活跃任务、worker、run、跨团队成员或共享依赖时暂停受影响对象。删除团队不自动授权终止任务、丢弃未提交代码或删除共享资源；只有既有授权覆盖具体动作才继续，否则列出精确影响及需要的决定。无依赖的已授权对象可以继续处理。
- 对 pending 创建卡，通过支持接口取消/撤回并核实；只能由主人关闭时说明准确位置，不冒充用户接受或拒绝。未撤回的卡仍可能创建 Bot，必须记录为残留，不能报告完整清理。
- 每次删除前重新读回身份并与 manifest、创建证据和授权范围核对。保存操作回执，再在同一实例完整 list/show 核实该真实 ID 已不存在；not found 必须来自成功连通且有足够读取权限的查询，访问拒绝、离线、列表不全不能算删除成功。
- 删除回执不明或命令超时，先只读检查效果；若接口提供 request ID，按其重试契约续办，不盲目再次删除，更不删除后来出现的同名不同 ID 对象。失败不通过重建已删 Bot 或回滚数据库补偿。
- 每完成一步更新 cleanup 进度。续办先重新核实已记录对象：有本次删除及核验回执则保留 `deleted_verified`；已不存在但无删除证据记 `already_absent`，不归功本轮。`id=null` 且无已创建证据记 `not_created`；pending 卡另行处理。

## manifest 与验收

追加 `cleanup` 记录（记录契约，不是平台 schema）：

- 请求范围/授权来源、dryRun、目标实例/project/run ID、开始与更新 UTC、plan 路径；
- 每对象 type/name/真实 ID/owner/实例、创建证据、删除前身份及依赖快照、级联范围、动作/请求 ID、回执与核验路径、状态和原因；
- 状态使用 `planned`、`deleted_verified`、`already_absent`、`not_created`、`retained`、`BLOCKED` 或 `unknown`，不抹掉原对象 ID/Home 与创建历史；
- pending 创建卡处理结果、明确保留的资源、错误/残留及下一步，整体 phase 为 `cleanup_planned`、`cleanup_in_progress`、`cleanup_partial` 或 `cleanup_complete`。

仅当授权 scope 内对象均已核实删除或不存在、相关创建卡已不可继续创建，且没有未处理的专用触发器/绑定/依赖时，记录 `cleanup_complete`。平台级联删除的对象也须逐一核验，不假设必然生效。最终报告删除数、原已不存在数、未创建数、保留及 BLOCKED/unknown 数和 manifest 路径；实际查询未覆盖的链路写“未验”。不要为了验收唤醒待删 Bot、触发规则或运行业务。
