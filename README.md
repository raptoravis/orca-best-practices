# orca-best-practices

可复用的 Orca 实践与 skills。

- [orca-setup](skills/orca-setup/SKILL.md)：根据目标 project 和命名前缀，搭建 User 六角色或 Complete 八角色的 R&D-center group、bots、交付 workflow 与默认禁用的 automations。

调用示例：

```text
使用 $orca-setup，为 project acme-api 创建 Complete 团队，
Bot 前缀 api-rdc，group 名 R&D-center-api，工作目录 D:/work/api-rdc。
沿用项目已指定的 Agent、模型和 effort，自动化保持禁用。
```

入口位于 `skills/orca-setup/SKILL.md`。实际搭建时会核实目标 project/host、身份与权限；Bot 创建卡需要用户接受。固定版本恢复源码未包含在本项目中，缺失源码不影响角色与人工流程配置，但不能恢复或启用对应运行工具。
