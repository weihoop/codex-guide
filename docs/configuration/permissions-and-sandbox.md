# 权限与沙箱

## 分开核对三个设置

| 设置 | 影响 | 团队起点 |
| --- | --- | --- |
| `sandbox_mode` | 命令的文件、网络等访问边界 | 探索用 `read-only`，开发用 `workspace-write` |
| `approval_policy` | 是否发起审批 | 交互用 `on-request`。`never` 不询问，受限操作可能失败 |
| `approvals_reviewer` | 谁审核符合条件的请求 | `user` 为人工审核，`auto_review` 为自动审核 |

CLI 0.179.0 和 0.180.0 的 `--ask-for-approval` 只列出 `on-request` 和 `never`。旧的 `untrusted` 审批策略已退役，项目的信任设置单独管理。

## 0.180.0 的变化

部分使用 OpenAI 服务、启用自动审核能力且策略兼容的 `workspace-write` 会话，未指定审核方时会默认自动审核。已有显式选择和组织限制仍然生效。需要自己接收审批请求时，在个人 `config.toml` 顶层核对以下设置。

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"
approvals_reviewer = "user"
```

沙箱内已获允许的命令可以直接运行。需要逐次人工批准的发布、推送或生产写入，应另设权限和审批流程。MCP 服务可能在沙箱外执行命令，请独立检查服务端权限。

## 常用命令

```bash
# 首次了解项目
codex --sandbox read-only --ask-for-approval on-request

# 允许工作区写入
codex --sandbox workspace-write --ask-for-approval on-request

# 隔离的 CI 任务
codex exec --sandbox read-only "列出当前分支相对 main 的风险"
```

`--ask-for-approval` 是顶层选项。非交互任务用 `exec --sandbox` 明确读写范围。需要本地自动执行时，`codex --sandbox workspace-write --ask-for-approval never` 仍保留沙箱，但可改工作区文件。不要把 `danger-full-access` 或跳过审批与沙箱的参数写入团队默认配置。

## 高风险操作

删除或覆盖数据、重写 Git 历史、安装未知依赖、访问生产系统以及发布部署前，先列目标、影响、验证和回滚方案。授权范围不明确时停在只读检查。

## 官方依据

[权限与审批](https://developers.openai.com/codex/agent-approvals-security) · [配置参考](https://developers.openai.com/codex/config-reference) · [CLI 版本记录](https://learn.chatgpt.com/docs/changelog#month-2026-12) · [默认审核方变更条件](https://github.com/openai/codex/pull/68884)
