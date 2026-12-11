# 参数、创建与身份记录

## 参数契约

从用户指令和当前只读配置获取，未知的必要项一次询问；不要让用户填写已有配置中的真实 ID。下列是 skill 输入概念，不是 Orca CLI flags 或托管配置 schema。

| 输入 | 规则 |
| --- | --- |
| mode | `User` 或 `Complete`，无默认值，创建前必选 |
| instance / host | 目标电脑、Orca 实例及项目执行 host；本地/配对身份分别核实 |
| project | 用户指定的 project ID 或唯一名称；读回精确 ID、host setup 与路径 |
| repo / base | project 对应仓库、默认 base ref；多仓库时明确各角色可操作范围 |
| prefix | 唯一 Bot 名称前缀，如 `api-rdc`；Bot 名为 `<prefix>-<role-suffix>` |
| groupName | 显式名称优先；默认 `R&D-center-<prefix>`，检查大小写不敏感冲突 |
| agent / model / effort | provider 对应 Orca 的 Agent（如 codex、antigravity）；保留用户明确指定的全局及角色覆盖，未指定项按下文角色选型自动匹配；无法读回记 unknown，不能宣称已配置 |
| workspaceRoot | 目标 host 上的工作区根目录，代码放在 Bot Home 外 |
| runDir | 本次独立运行目录，位于 Home 外；默认可提议 `<workspaceRoot>/.orca-setup/<prefix>/<UTC-run-id>` |
| sources / permissions | 精确账号、仓库、team/project/filter 与读写范围；Complete 必须有候选发现和分诊范围 |
| automation | 时区、计划或事件、预检、结果位置；User 的 PM 自动跟进是否采用，未选不创建；Complete 三类规则均规划为禁用 |
| recoverySource | 仅恢复运行工具时需要的可信源码/包路径，校验见 verification.md |
| cleanup / manifest / scope / dryRun | 清理入口与参数见 [cleanup.md](cleanup.md)；cleanup 默认 false，不作为 Orca CLI flag。清理直接读取原 manifest，无需重选团队模式 |

支持一次创建多个团队时，逐个独立解析和验证，不在团队之间共享 ID 或业务状态。用户只给 project 与前缀时，可以推导新名称，并按现场能力自动选型；不能推导账号权限、任务来源或启用授权。模式或创建范围缺失不影响只读发现。

## 按角色自动选择 provider、model 和 effort

先确定 provider，再匹配其实际可用 model 和 effort；三者作为一组记录，不能把另一个 provider 的模型 ID 或 effort 值照搬过来。优先级为用户角色覆盖 → 用户全局配置 → 用户要求沿用的项目配置 → 按角色自动选择。用户只指定 provider 时，自动补齐 model 和 effort；明确要求自动重选时，仅重选其授权范围。不把本机默认 Agent 或当前实施者的模型当作全角色的必选值。

通过目标 host 的 `agent installed` 和当前帮助支持的模型/设置查询，或受支持的原生 UI，发现已安装 provider、可用模型、effort 枚举及持久化设置方式。已安装不等于已登录或模型可用。只读发现不触发付费试跑、登录、安装或业务任务；需要这些动作时说明具体缺项。模型目录与能力会变化，不在 skill 中固定具体模型名；能力依据优先使用当前平台元数据，必要时查询该 provider 官方文档，并记录来源与日期。

| 角色 | provider / model 选择重点 | effort 选择重点 |
| --- | --- | --- |
| PM | 长上下文、多步骤规划、可靠工具调用与交接跟进 | 常规排期与跟进用中档；复杂依赖或交付冲突用高档 |
| Backlog | 需求归纳、验收标准提取、结构化输出与来源追踪 | 常规整理用低至中档；需求歧义用高一档 |
| Developer | 仓库理解、代码编辑、调试与工具执行能力 | 默认高档；复杂架构问题才考虑最高档 |
| Reviewer | 独立推理、跨文件审查和缺陷辨识能力 | 高档；关键方案或高风险改动才考虑最高档 |
| QA | 从原验收标准独立取证、运行测试、分析失败 | 高档，保证独立验收质量 |
| Tester | 测试设计、回归执行；体验任务还需浏览器或视觉能力 | 常规执行用中档；探索性测试与复杂失败分析用高档 |
| Issue Monitor | 精确来源读取、候选过滤、结构化证据与低延迟 | 低档；先用可信预检过滤无候选情形 |
| Triage | 分类、优先级判断、证据引用与结构化建议 | 中档；复杂或矛盾证据用高一档 |

表中的低/中/高是选择意图，不是可直接写入 CLI 的枚举。按所选模型支持的实际档位映射；不支持 effort 时记为不适用，不能伪造值。模型没有独立档位控制时，选择能力合适的模型即可，不把默认行为宣称为某个 effort。优先满足任务能力，再在能力足够的候选中考虑延迟和已知成本；没有价格或性能证据就不声称最便宜或最强。Reviewer/QA 的独立性靠独立上下文、工件与工作区保障，不强制为了多样性切换 provider。

创建计划逐角色列出 provider、精确 model ID、effort（或不适用）、简短理由、能力来源和配置状态。自动匹配不增加确认关卡；仅在用户约束冲突、需要新账号/费用授权或没有可用候选时询问必要决策。若目录不可读取，保留有依据的选择意图与 unknown 项，不编造模型、不静默改用默认模型，也不称选型已完成。

通过当前受支持的接口/UI 落地，并逐角色回读实际 provider/model/effort；创建卡只支持 Agent 时不要虚构 flags。若只能创建 Agent，明确模型配置待办与当前实际默认值，不能把说明文件里的选型当作平台设置。自动化和后续 worker 的覆盖也必须与角色选择核对，避免继承实施者的配置；不能落地的项单独标记 BLOCKED，其他已授权配置可继续。

## 现场能力发现

先读取可用的 `orca-cli` skill，按其规则选一次可执行文件并始终复用：有 `ORCA_CLI_COMMAND` 用它；开发会话有 `ORCA_DEV_REPO_ROOT` 用 `orca-dev`；Linux 非 Orca 终端用 `orca-ide`，不能误启 GNOME `orca`；其余用 `orca`。下文 `ORCA` 只是替换占位符，不是实际命令。

```text
ORCA skills get orca-cli
ORCA skills get orca-cli --reference references/bots.md
ORCA skills get orca-cli --reference references/automations.md
ORCA bot --help
ORCA bot create --help
ORCA project --help
ORCA project list --json
ORCA repo list --json
ORCA worktree ps --since 7d --json
ORCA bot list --json
ORCA bot connectors
ORCA automations --help
```

根据当前帮助选择支持的 show/list 和 host 查询核对目标。只有帮助支持的命令才能执行；旧版本不存在 `project` 时从 repo/worktree 与支持的 UI 只读确认 project，不能猜 project flags。列表分页或 truncated 时继续完整检查后才能宣布无冲突。Bot 连接器结果依赖调用身份，不把实施者的连接器当成所有角色的连接器。

需要远程目标时按现场 guide 使用该命令支持的 server/host selector，先读回远程身份；`local` 是执行该命令的实例，不能将本机路径/ID 传给远端当作同一对象。命令不可用或未登录时报告具体错误，不索取令牌、不换实例重试、不绕过登录。

本 skill 编写时核对的 Orca 1.4.302 行为仅作能力线索：`bot create` 提供创建卡，没有直接 group 创建子命令；`automations create` 支持 `--disabled`。实际运行仍读取当前帮助。

## 计划与冲突

显示目标实例、project ID/host/path/repo/base、所有实际拟建名称、六/八角色、职责、Agent/model/effort、目录、协作路由、规则 owner 和禁用状态。用户已经授权搭建且参数齐全时继续执行，不另设泛化批准关卡。

对 Bot、group、规则及运行目录做大小写不敏感的完整冲突检查。发现重名、重复 ID、身份不明或已有活跃工作，停止相应对象创建并说明；不覆盖、接管、删除或自动加随机后缀。若用户明确要接管，另核身份、在途状态与备份，不能套用默认新建流程。命令回执不明时先只读查是否已生效，不盲目重试导致重复。

每次修改已有目标前（包括本轮刚创建的 Bot、group、说明文件、workflow、规则和业务绑定），重新核对目标名称、真实 ID、owner、所在实例及路径，并与本次 manifest 和授权范围对应。创建新对象前核对目标实例及所属上下文，创建后读回真实身份再做后续修改。接口不暴露的字段记录 unknown，不猜 owner；若缺失信息导致不能确定目标身份或修改范围，停止相应修改并标记 BLOCKED。

## 创建 Bot 与 group

当前支持的创建卡形式：

```text
ORCA bot create --offer --name <prefix>-pm --purpose <包含目标project及PM职责的一句话> --agent <已确认Agent> --json
```

逐角色替换名称、职责和 Agent，不使用示例值作为真实参数。`bot create` 当前没有 model/effort/project flags；不能虚构。卡片送达不等于创建成功，只有用户接受后才重新查询真实 Bot 名称、ID、owner、所在实例、Home、Agent/model/effort。该命令要求 Bot chat 上下文时，向用户指出具体所需上下文，不伪造执行身份。

`--worktree` 表示接管已有工作区，并非 project 绑定；除非用户明确交付该工作区，不用它来模拟项目选择。模型、effort、project 或工作目录设置仅通过现场支持的接口/UI 完成，并回读；缺少原生字段时把精确 target 写入新 Bot 的 `SOUL.md` 和 workflow，记录“说明约束”，不能称为平台强制绑定或安全隔离。后续创建 worker/worktree 必须显式携带已验证的 target，不能从 Bot Home 的 cwd 推断业务仓库。

通过受支持的 group 接口或原生 UI 创建 group，成员恰为本次六/八个 Bot。没有 group CLI 时使用可用的原生 UI 工具并先读其 skill；没有 UI 能力则完成其他可做工作，group 标记 BLOCKED，不直接改 Orca 内部数据文件。记录实际 group ID、名称、成员及 project 字段；未暴露的字段写 unknown。group 的 project 语义至少通过群协作约定和各 Bot 路由一致落地，不能臆造平台字段。

## 写入角色与 workflow

只编辑本次已授权新 Bot 的说明文件（如 `SOUL.md`），写前备份，保留已有托管段。将 team-workflow.md 的公共约定、对应角色职责及所选模式的完整流程写入每个角色说明：包括交付链、Reviewer 适用判断、Tester 与 QA 分工、Git 责任与 ready 条件、Complete 的额外入口（仅 Complete），以及按模式适用的规则、owner 和禁用约定。协作对象替换为本次真实名称/ID；包含 project/host/repo/base、允许的来源范围、代码目录与 runDir、群路由及授权边界。

在 runDir 保存 `workflow.md`，列出原任务 → Backlog → PM → Developer → 适用 Reviewer → 独立 QA → 授权后的 Git/PR/CI/merge → 结案，以及 Tester、Complete 入口与失败退回路径。每个 Bot 的说明引用可在其 host 上访问的真实文件位置，并保留足够的本地协作说明，不依赖跨 host 无法访问的路径。写后回读，检查无旧团队名、旧 ID 或未替换占位符。原生 workflow 对象若可用，同步配置并核对 ID；否则不伪造对象。

## 创建 automation

每条规则由真实 owner 角色在自己的 Home 上下文创建。实施者只能准备 prompt/提案；若无法切到该身份，通过支持的 Bot `handoff` 请求该角色执行用户授权的新建配置并返回回执，不冒充 owner。需要行动的消息按当前 guide 用 `question`/`handoff`；正文用文件传递，保留原请求 ID 与真实回复。

每次创建或任何更改自动化前，都重新读取 `trigger-options --bot <actual-name>` 及当前自动化命令说明；更改包括事件、计划、时区、prompt、预检、运行/结果位置、模型和启用/禁用状态，不限于修改事件。读取当前 create/edit/show 帮助，确认连接器精确身份、来源、过滤范围和禁用方式：

```text
ORCA automations trigger-options --bot <actual-name> --json
ORCA automations create --help
ORCA automations edit --help
ORCA automations show --help
```

仅在当前接口确认支持原子禁用时，用 `create ... --disabled` 新建。创建后 `show` 回读 ID、owner、Home/工作区、事件或计划、时区、预检、prompt、目标 project 与 enabled=false，保存回执。失败或状态不明先只读核查，不以“先创建再关掉”补救。当前不支持则保留禁用提案并标记 BLOCKED。

Bot 自动化用 `--bot`，在 Home 运行；当前帮助明确 `--provider` 与 project flags 不适用，不能混用 `--bot` 和 `--project` 来声称绑定。其 prompt 和运行工具必须固定目标 project/host/repo 与来源边界。项目型自动化可用现场支持的 `--project`/host setup，但它不替代 Bot owner 规则。

规则名：`<prefix>-pm-pr-followup`、`<prefix>-issue-monitor-discovery`、`<prefix>-triage`。User 仅在选择自动跟进时创建 PM 规则；Complete 在参数、owner 上下文及原子禁用能力满足后必须创建三条禁用规则，不能只规划就报告规则配置完成。根据真实来源与用户指定计划选现场支持的 schedule/event；文档未指定时间，不填造 cron、时区、sourceContext 或任意宽范围事件。来源或计划不全时保留提案，报告缺项与未创建状态。不要在 setup 时调用 `watch-pr` 或 `automations run` 代替禁用配置；手动 run 会绕过 scheduled precheck。

预检必须在无候选时阻止模型交付链，仅可采用可信运行工具或已验证的项目实现；没有实现就标记未配置/BLOCKED，不宣称 prose 提示词提供去重、锁或幂等。

## 可续办的 manifest

运行目录内保存 `manifest.json` 及必要回执、备份、workflow。以下为记录契约，**不是可导入 Orca 的配置格式**：

- run ID、UTC、mode、phase、选定 CLI/版本、instance/host；
- project 的输入、真实 ID、host setup、路径、repo/base 和来源/权限；
- prefix、group 的真实 name/ID/owner/所在实例、成员与绑定方式；
- 每角色的实际 name/ID/owner/所在实例/Home、Agent/model/effort 的计划值与回读值、选择理由、能力来源/日期、配置状态、工作目录、说明文件与备份、创建回执；
- 每规则的真实 ID、owner、Home、scope、trigger/timezone/precheck、enabled、回读回执；
- 原生 workflow ID（不适用时 null）、workflow 文件、业务绑定状态；
- pending 创建卡、unknown/BLOCKED 原因、验收证据路径和下一步。
- 执行 cleanup 时追加计划、逐对象删除/保留状态、身份/依赖快照、回执及删除后核验；字段与完成条件见 [cleanup.md](cleanup.md)，保留原始创建历史。

未创建对象用 null 和状态，不能给占位 ID。记录证据不含凭据、令牌或完整账号秘密。每步完成更新 manifest；续办时重新读回所有已记录身份和状态，处理真实 pending 卡，不重复创建、不默认接管与本次运行无关的同名对象。manifest 只是记录，不提供技术锁或 CAS。
