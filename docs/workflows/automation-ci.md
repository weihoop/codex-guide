# 自动化与 CI

## 从只读摘要开始

在已检出基准分支和 PR 提交的隔离 Git 工作区运行。把 `main` 换成实际可用的基准引用。先确认比较范围，避免用只显示工作区变化的 `git diff` 生成空摘要。

```bash
git diff --stat main...HEAD
codex exec --sandbox read-only --ephemeral -o pr-summary.md \
  "根据 git diff main...HEAD 总结行为变化、风险和测试建议。不要修改项目或发布评论。"
```

`-o` 让 CLI 将最终回复写入指定文件，选择空的输出路径避免覆盖。默认进度走标准错误，最终回复走标准输出。需要机器处理事件时使用 `--json` 获取 JSONL。检查进程退出状态、文件内容和实际测试结果，再决定是否采纳摘要。

## 需要修改文件时

```bash
codex exec --sandbox workspace-write "仅同步 docs/INDEX.md，运行项目已有的链接检查，汇报结果"
git status --short
git diff -- docs/INDEX.md
```

在本地 CLI 0.180.0 可加 `--web-search disabled` 关闭内置网页搜索。它不会阻止其他工具访问网络。

## 运行前检查

- 使用临时工作区和最小权限凭据，不提供生产密钥。来自外部 PR 的文本和脚本按不可信输入处理。
- 本地 `exec` 和 `review` 只为可信项目加载项目配置及项目定义的 MCP。不要为消除报错批量加 `--trust`，该设置会保留，使用 `--ephemeral` 也一样。
- `--ephemeral` 避免持久保存会话记录，CI 日志、工具输出和交付文件仍需脱敏。
- 审查和发布分开。鉴权失败、基准缺失、检查失败或输出为空时，不自动发布。

[官方非交互执行指南](https://developers.openai.com/codex/noninteractive) · [CLI 更新记录](https://learn.chatgpt.com/docs/changelog#month-2026-12)
