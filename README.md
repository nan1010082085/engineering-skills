# Engineering Skills

适用于 Codex 和 Claude Code 的五项研发技能。每项都可以单独调用，也可以沿同一项需求逐步推进。

- **需求挖掘** · 逐轮澄清影响决策的问题，确定使用场景、范围和验收条件。 [clarify-requirement](skills/clarify-requirement/SKILL.md)
- **架构与工具选型** · 比较已有底座、工具与自建方案，明确模块边界和选型依据。 [design-architecture](skills/design-architecture/SKILL.md)
- **开发建设** · 从零开发、扩展现有项目或在 fork 上二开，交付可运行的功能。 [implement-feature](skills/implement-feature/SKILL.md)
- **测试验证** · 沿用户路径执行验收，记录预期、实际结果和待验证项。 [verify-feature](skills/verify-feature/SKILL.md)
- **交付部署** · 交付指定版本，核对目标环境或应用分发渠道的实际结果。 [deliver-release](skills/deliver-release/SKILL.md)

## 使用方法

在本仓库的对话中可以直接说“按 skills/clarify-requirement/SKILL.md，帮我澄清工作流监控的需求”。要跨项目使用，在仓库根目录运行以下命令。

```sh
mkdir -p ~/.agents/skills ~/.claude/skills
for skill in "$PWD"/skills/*; do
  for target in ~/.agents/skills ~/.claude/skills; do
    dest="$target/${skill##*/}"
    if [ ! -e "$dest" ] && [ ! -L "$dest" ]; then
      ln -s "$skill" "$dest"
    fi
  done
done
```

在项目的新对话中点名使用技能。例如，“用 verify-feature 验收刚实现的失败详情页，核对节点名和错误原因”。[需求澄清示例](docs/requirement-replay.md)
