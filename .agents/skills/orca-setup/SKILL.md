---
name: orca-setup
description: 根据目标 project 和命名前缀新建 Orca R&D-center 团队，配置 User 六角色或 Complete 八角色及禁用自动化；支持 cleanup 按 manifest 清理本次创建的 bots、groups、automations 等对象。不用于恢复旧聊天、凭据或直接执行业务任务。
---

# Orca Setup

在目标 Orca 实例新建一个空状态的研发团队。支持显式指定工作的 project、仓库、host、group 名称和 Bot 前缀；每次运行使用独立身份清单，不复用其他团队的 ID、Home、规则或业务授权。

支持 `cleanup` 参数清理已创建的团队；修改 skill 或增加该参数不构成现场删除授权。

本 skill 根据 `R&D-center-rebuild.md`（1.0，2026-12-10）编写，包含角色与流程配置。固定版本运行工具不包含在 skill 内；未取得可信源码仍可配置团队与人工交付流程，不能声称恢复原状态机。

## 入口与参数

先解析 `cleanup`（默认 `false`）与 `manifest`。`cleanup=true`、`$orca-setup cleanup` 或明确要求清理本 skill 创建的团队时，直接进入 [cleanup.md](references/cleanup.md)，不进入下面的创建流程，不重新要求选择 User/Complete，也不发送新创建卡。`cleanup=false` 使用创建流程。`cleanup` 是 skill 输入概念，不是 Orca CLI flag。

清理示例：

> 使用 $orca-setup cleanup，manifest 为 `D:/work/api-rdc/.orca-setup/api-rdc/<run-id>/manifest.json`，删除该次创建的 bots、group 和 automations，保留代码及运行记录。

可接受自然语言，例如：

> 使用 $orca-setup，为 project `acme-api` 创建 Complete 团队，Bot 前缀 `api-rdc`，group 名 `R&D-center-api`，工作文件放到 `D:/work/api-rdc`。沿用该项目已指定的 Agent、模型和 effort，自动化保持禁用。

1. 从本轮指令和只读配置中解析参数，按 [setup.md](references/setup.md) 核实 project/host 的真实身份。目标 project 不是当前 skill 仓库的隐式别名，也不能从命名前缀推断。
2. 实际创建前必须确定 **User** 或 **Complete**；用户本轮已选则不重复问。未选时只读盘点，并集中询问模式及其他必要缺项。
3. 阅读 [team-workflow.md](references/team-workflow.md)，按 [setup.md](references/setup.md) 的角色选型规则，先选择 provider，再从其当前可用能力自动匹配 model 和 effort，生成六/八角色、group、目录、工作绑定和规则的简短创建计划。保留用户明确指定的配置，不要求用户逐角色填写模型。名称冲突或身份不明确时停止相应创建，不接管旧对象。
4. 按 [setup.md](references/setup.md) 提出创建卡，等用户真实接受，读回身份，建立 group，写入角色说明与协作路由，创建禁用规则。请求“创建 skill”仅编写本 skill，不在现场创建团队；请求搭建团队才执行这些操作。
5. 按 [verification.md](references/verification.md) 分层验收并记录结果。请求恢复幂等预约等工具能力时先读该文件的固定源码门禁。

## 不变量

- 使用目标实例当前的 Orca CLI guide 和帮助，不猜 API、配置字段或未支持的参数。CLI 的选择与只读发现见 setup.md；Bot Home、group 和规则以真实读回为准。
- **project 绑定必须落地**：所有角色说明、workflow、规则 prompt、运行目录及后续 worker 的精确 target 指向用户指定 project/host/repo。Bot Home 用于身份、记忆和说明，代码与运行状态放在 Home 外。
- **前缀覆盖所有新对象**：Bot、group（默认名）、规则、运行命名空间和交付记录标识统一命名；名称只用于发现，后续使用验证后的真实身份。显式 group 名优先。
- User 不创建、不借用 Monitor 或 Triage，也不创建其规则。Complete 为八角色，不额外增加 coordinator。
- 工作流首先是角色约定与真实路由；只有当前接口确有原生 workflow 对象时才创建并读回，否则记录“协作说明已配置，原生 workflow 对象不适用”。不得伪造 workflow ID。
- 创建授权不包含启用规则、修改工单、接管旧团队、迁移在途状态或运行验收业务。沿用已有明确授权；缺失时只询问确实需要的动作。commit、push、PR、merge、部署分别核对授权。
- 创建规则必须原子禁用；不允许先启用再禁用。当前接口无法保证时只保存提案并标记 BLOCKED。业务绑定也保持禁用，直到有对应启用授权。
- 不冒充用户接受创建卡、授权账号或在群内唤醒 Bot；不直接改托管的 `bot.json`、`AGENTS.md`、`CLAUDE.md` 或数据库。
- cleanup 仅处理经创建证据与现场真实身份共同核实、且在本次删除授权范围内的对象；不能仅凭前缀批量删除。代码、worktrees、共享账号/连接器及 runDir 默认保留，具体边界见 cleanup.md。

## 交付

给出模式、目标 project/host、前缀、实际创建对象与 manifest 路径、已验内容、未验/BLOCKED 和必要下一步。区分提案已送达、对象已创建、配置已核实、链路已测试；未做的测试写“未验”。不提交或推送本地改动，除非用户明确要求相应动作。

cleanup 交付逐对象删除/保留/BLOCKED 清单、删除后核验结果及更新后的 manifest；不能以请求已受理代替删除成功。
