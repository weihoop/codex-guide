# Codex 快速参考卡

命令按 Codex CLI 0.179.0 和 0.180.0 的帮助核对。先运行 `codex --version`，再查 `codex exec --help` 或 `codex review --help`。

## 选择工作方式

```bash
codex login                         # 首次登录
codex --sandbox read-only           # 只读探索
codex --sandbox workspace-write --ask-for-approval on-request
codex --worktree                    # 在新的受管 Git 工作树中启动
codex resume --last                 # 继续最近的会话
codex fork --last                   # 从最近会话分叉
codex doctor --summary              # 排查环境问题
codex update                        # 更新 CLI
codex logout                        # 退出登录
```

在交互会话内输入 `/model` 选模型、`/plan` 先做计划、`/review` 选审查范围。账号可用时，可用 `codex -m gpt-6.2-sol` 处理日常任务，用 `codex -m gpt-6.3-astra` 处理跨模块问题。

## 非交互执行与审查

```bash
codex exec --sandbox read-only "总结当前改动和未覆盖的测试"
codex exec --sandbox workspace-write "仅更新文档索引并检查链接"
codex review --uncommitted          # 已暂存、未暂存及未跟踪改动
codex review --base main            # 当前分支相对基准分支
codex review --commit "$(git rev-parse HEAD)"   # 最近一次提交
```

本地改动直接检查 `git status --short`、`git diff` 和 `git diff --cached`。这两个版本均无 `apply` 子命令。`--ask-for-approval` 属于顶层 CLI 选项，不能放在 `exec` 后面。

### 0.180.0 新选项

```bash
codex exec --effort high --sandbox read-only "分析测试失败的根因"
codex review --effort high --uncommitted
codex exec --web-search disabled --sandbox read-only "根据本地文档列出入口"
```

前两条调整单次任务的推理强度，需模型支持。最后一条关闭本地任务的内置搜索。另有 `--approvals-reviewer` 供本地 `exec` 指定审批审核方。禁用搜索无法限制其他工具联网。

## 文件和权限

| 入口 | 用途 |
| --- | --- |
| `AGENTS.md` | 团队约定，已有文件先读再合并 |
| `~/.codex/config.toml` | 个人默认设置，避免提交 |
| `~/.codex/dev.config.toml` | 默认目录下的独立配置，使用 `codex -p dev` 加载 |
| `.agents/skills/`、`~/.agents/skills/` | 项目与个人 Skill 目录 |
| `codex mcp list`、`codex plugin --help` | 检查工具和插件 |

`on-request` 允许发起审批请求，`never` 不询问。0.180.0 的部分 `workspace-write` 会话默认自动审核。需要人工审核的交互会话可在个人配置顶层明确设置以下三项，仍须遵守工作区策略。

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"
approvals_reviewer = "user"
```

## 核对来源

[CLI 更新记录](https://learn.chatgpt.com/docs/changelog#month-2026-12) · [官方最佳实践](https://developers.openai.com/codex/learn/best-practices) · [非交互执行](https://developers.openai.com/codex/noninteractive) · [配置参考](https://developers.openai.com/codex/config-reference) · [Skills](https://developers.openai.com/codex/skills)
