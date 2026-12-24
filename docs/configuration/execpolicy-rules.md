# Execpolicy 权限规则

Codex CLI 除了 `sandbox_mode` 和 `approval_policy`，还可以用 execpolicy rules 对具体命令做前缀匹配决策。

## 三种决策

| decision | 含义 | 适合命令 |
| --- | --- | --- |
| `allow` | 允许执行，不再反复确认 | 只读查询、本地测试、lint、build |
| `prompt` | 发起审批，审核方取决于配置与策略 | 删除、移动、安装依赖、推送、远程访问 |
| `forbidden` | 直接阻止 | 系统级破坏、磁盘格式化、不可逆删除 |

> 注意：本机 `codex execpolicy check` 验证到有效值是 `allow`、`prompt`、`forbidden`，不是其他工具常见的 `deny`。

## 规则格式

```python
prefix_rule(pattern=["git", "status"], decision="allow")
prefix_rule(pattern=["rm"], decision="prompt")
prefix_rule(pattern=["dd"], decision="forbidden")
```

规则按命令 token 前缀匹配。比如 `pattern=["git", "status"]` 会匹配 `git status --short`。

## 推荐策略

- `allow` 大部分低风险本地操作：`rg`、`sed`、`cat`、`git diff`、`npm run test`。
- `prompt` 可恢复但有副作用的操作：`rm`、`git push`、`npm install`、`curl`、`docker`。
- `forbidden` 明显危险或系统级破坏操作：`dd`、`mkfs`、`rm -rf /`、`terraform destroy`。

先核对 [审核方设置](permissions-and-sandbox.md)。脚本和宽泛的命令前缀可能允许意外写入，在不熟悉的仓库里要先审查实际执行内容。

如果你明确希望减少确认，可以把对应命令改成 `allow`，或直接使用本仓库提供的宽松规则：

```bash
cp config-templates/rules/relaxed.rules ~/.codex/rules/default.rules
chmod 600 ~/.codex/rules/default.rules
```

`relaxed.rules` 会放行 `git push`、依赖安装、`curl`、`wget`、`docker`、`kubectl`、`terraform`、`ssh` 等命令；`terraform destroy`、`kubectl delete`、`docker system prune` 和关机/重启类命令会降为询问；`dd`、`mkfs`、`rm -rf /` 等不可逆机器级破坏操作仍会阻止。

## 验证规则

```bash
codex execpolicy check --rules config-templates/rules/default.rules --pretty git status
codex execpolicy check --rules config-templates/rules/default.rules --pretty rm file.txt
codex execpolicy check --rules config-templates/rules/default.rules --pretty dd if=/dev/zero of=/dev/disk0
```

本仓库提供批量检查：

```bash
python3 scripts/check_execpolicy.py
```

该脚本会同时验证 `default.rules` 和 `relaxed.rules`。

## 和 sandbox / approval 的关系

- `sandbox_mode` 决定文件系统和环境边界。
- `approval_policy` 决定什么时候需要用户批准。
- execpolicy rules 对具体 shell 命令再做 allow/prompt/forbidden 分类。

推荐日常组合：

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"
```

再配合 `config-templates/rules/default.rules` 减少低风险命令确认。
