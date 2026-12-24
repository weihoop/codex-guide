# Skills 安装指南

## 用户级安装

```bash
mkdir -p ~/.agents/skills
test -e ~/.agents/skills/my-skill || cp -R my-skill ~/.agents/skills/
```

## 项目内共享

将团队 Skill 放在 `.agents/skills/<名称>/SKILL.md`。Codex 从当前目录向上扫描到仓库根的各级 `.agents/skills`。同名技能不会合并。安装前先审查来源、脚本和权限。参阅 [官方 Skills 指南](https://developers.openai.com/codex/skills)。

## 验证

启动 Codex 后，用一个明确触发语句测试：

```text
请使用 $my-skill 执行一个符合其描述的只读示例。
```
