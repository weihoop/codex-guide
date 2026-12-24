# Codex 配置总览

Codex 的用户配置通常位于：

```text
~/.codex/config.toml
```

全局长期指令可写在：

```text
~/.codex/AGENTS.md
```

项目级长期指令通常写在：

```text
AGENTS.md
```

## 推荐配置层次

1. 用户级 `config.toml`：模型、provider、sandbox、approval、profiles、MCP。
2. 全局 `~/.codex/AGENTS.md`：个人长期偏好、通用安全边界和工作习惯。
3. 项目级 `AGENTS.md`：项目命令、风格、测试、安全边界。
4. 本次 prompt：当前任务目标和验收标准。

当前已验证的公开用法是：全局长期偏好写入 `~/.codex/AGENTS.md`，项目长期约定写入仓库内 `AGENTS.md`。更具体的项目级指令和本次用户 prompt 应覆盖全局偏好。

## 模板

- [简单模板](../../config-templates/config.simple.toml)
- [完整模板](../../config-templates/config.full.toml)
- [全局 AGENTS 模板](../../config-templates/AGENTS.global.md)
- [项目 AGENTS 模板](../../config-templates/AGENTS.template.md)

## 独立配置文件

个人默认设置放在 `~/.codex/config.toml`。可信项目可以在 `.codex/config.toml` 中设置项目级选项，先确认外部工具、权限和团队提交规则。组织管理要求可能限制可选值。

在 CLI 0.179.0 和 0.180.0 中，`-p dev` 在基础配置上叠加 `$CODEX_HOME/dev.config.toml`。迁移旧的 `[profiles.dev]` 时，把该节的键值单独写入此文件，去掉节名。例如在默认目录创建 `~/.codex/dev.config.toml`，内容如下。

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"
approvals_reviewer = "user"
```

```bash
codex -p dev
# 只在本次会话指定模型，需账号支持
codex -m gpt-6.3-astra
```

这两个版本将 `-c` 标记为弃用，优先使用专门参数或配置文件。参阅 [官方最佳实践](https://developers.openai.com/codex/learn/best-practices) 和 [配置参考](https://developers.openai.com/codex/config-reference)。
