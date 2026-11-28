# Engineering Skills

适用于 Codex 和 Claude Code 的研发技能包。当前提供需求澄清技能 `clarify-requirement`，帮助你把一个功能想法整理成可验收的需求草案。

## 需求澄清

提出想法后，如果涉及现有功能，技能会先查看相关文档和代码。遇到会影响本期范围或验收方式的问题时，每次问一个。信息足够后，它会整理出谁在什么场景下使用这项功能、本期要做什么，以及如何判断需求已经满足。

例如，你说“给工作流加个监控”，它可能会问“工作流失败时，你最需要谁做什么？是让值班人员及时发现失败，还是让工作流作者定位出错节点？”如果你已经给出使用场景和验收条件，它会直接整理草案。[查看技能](skills/clarify-requirement/SKILL.md) · [查看示例](docs/requirement-replay.md)

## 使用方法

在本仓库的对话中输入“请按 skills/clarify-requirement/SKILL.md 帮我澄清这个需求”，然后描述你的想法。

要在其他项目中使用，可在本仓库根目录运行以下命令，然后在新对话中点名使用 `clarify-requirement`。

```sh
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s "$PWD/skills/clarify-requirement" ~/.agents/skills/clarify-requirement
ln -s "$PWD/skills/clarify-requirement" ~/.claude/skills/clarify-requirement
```
