# Engineering Skills

从 AI 智能体平台的建设经验中提炼个人研发技能。每项技能对应一项可独立交付的任务。项目事实与接口文档保存在项目及 Vault 中，技能记录如何查证、如何判断、用什么结果验收。

## 五类研发任务

1. **需求挖掘** · [澄清需求](skills/clarify-requirement/SKILL.md) 已可使用。产出带验收条件的需求草案。
2. **底座与架构建设** · 待提炼。候选任务包括技术选型和判断哪些平台组件可以复用。
3. **开发建设** · 待提炼。候选任务包括新项目跑通首条业务流程、在 fork 项目中定位二开范围。
4. **测试验证** · 待提炼。候选任务包括验证跨模块流程以及租户数据隔离。
5. **交付部署** · 待提炼。候选任务包括核对部署版本、线上验收与回滚验证。

## 使用需求澄清技能

在本仓库的对话中直接说“请按 skills/clarify-requirement/SKILL.md，帮我澄清这项需求”。要跨项目使用，可在仓库根目录运行以下命令，给 Codex 和 Claude Code 建立指向同一份技能的个人链接。

```sh
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s "$PWD/skills/clarify-requirement" ~/.agents/skills/clarify-requirement
ln -s "$PWD/skills/clarify-requirement" ~/.claude/skills/clarify-requirement
```

在新对话中点名使用 `clarify-requirement`。维护时，在技能文件中修改判断规则，用[两条需求回放](docs/requirement-replay.md)检查新行为，再将规则和案例一起提交。
