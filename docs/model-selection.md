# Codex 模型与推理强度选择

截至 2026-12-24，日常编码可从客户端推荐设置或 GPT-6.2 Sol 起步。遇到跨服务排障、跨包变更或复杂界面还原，再试 GPT-6.3 Astra。共享配置建议省略 `model` 项，让每位同事从实际可用的模型中选择。

## 旧配置为什么会失效

| 日期 | 官方变化 | 需要检查的地方 |
| --- | --- | --- |
| 2026-08-31、10-14 | 使用 ChatGPT 登录时，Codex 在 8 月退役 GPT-5.4 和 GPT-5.4 mini，10 月退役 GPT-5.5 | 检查个人配置、项目配置、定时任务和 CI 中写死的模型。上述退役范围不含 API 密钥登录 |
| 2026-12-02、12-23 | 多数用户的 GPT-5.6 Sol / Terra 从选择器移除。23 日起受影响会话在下次发消息时分别切换到 GPT-6.2 Sol / GPT-6.1 Terra | 在旧线程里继续工作前核对模型，部分工作区有例外 |
| 2026-12-11 | GPT-6.3 Astra 开始在 Codex、ChatGPT 和 API 推出，增加原生音视频理解和持续推理能力 | 核对当前客户端支持的输入类型和模式，API 能力不能直接当作 CLI 参数 |

## 先试一次，再决定是否固定

CLI 会话内输入 `/model` 查看当前账号可选的模型和推理档位。桌面端在输入框下方切换，有 Power 滑杆时打开 Advanced。工作区策略、登录方式和客户端会影响列表。

```bash
# 日常开发
codex -m gpt-6.2-sol

# 跨服务排障，先只读
codex -m gpt-6.3-astra --sandbox read-only
```

| 任务 | 起点 | 何时调整 |
| --- | --- | --- |
| 小修、摘要、定点测试 | 客户端默认档。Astra 快速初查可试 Light / CLI Low | 结果遗漏约束时，先补失败样例和验收条件 |
| 多模块修改、复杂调试 | 按可用档位试 Medium 或 High | 有多个相互冲突的假设时，要求用测试逐个排除 |
| 多阶段迁移 | 先列阶段、停止条件和每阶段验证方式 | 桌面端可用时考虑 Persistent mode，预计会消耗更多额度 |

在 ChatGPT 桌面端的「设置 → 通用」打开 Persistent mode，再选择 GPT-6.3 Astra 和推理滑杆旁的 ∞。启用时推理强度固定，原有权限和审批仍然有效。仅在支持的环境中使用 `/persistent` 或 `/goal`，不支持时可将阶段目标直接写进提示词。

CLI 0.180.0 为 `exec` 和 `review` 新增 `--effort`。使用 0.179.0 时去掉此参数和它的值。

```bash
codex exec -m gpt-6.3-astra --effort high --sandbox read-only "追踪订单超时的调用链，标出证据与未知项"
codex review --effort high --base main
```

## 团队迁移建议

1. 从项目里找三个可重复的任务，例如一个已知缺陷、一次跨包改动和一次只读审查。保留原始输入、测试、权限和已有结果。
2. 先只换模型，尽量保持相同的推理设置和提示词。再逐条精简重复指令。每轮记录通过的用例、误改、耗时和实际用量。
3. 一旦出现越权、漏测或输出格式不兼容，恢复上一轮可用设置。旧模型已退役时，使用保存的测试结果作对照。

高影响操作仍需单独授权。排障可从以下请求起步。

```text
只分析脱敏日志和配置样例。按证据列出最可能的原因和反例。
给出最小变更、验证命令、回滚条件和影响范围。不要连接生产或修改资源。
```

## 官方依据

- [Codex 模型、推理档位与退役说明](https://learn.chatgpt.com/docs/models)
- [GPT-6.3 Astra 发布说明](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra) · [长任务指南](https://learn.chatgpt.com/codex/long-running-work)
- [Codex 最佳实践](https://developers.openai.com/codex/learn/best-practices) · [GPT-6.3 提示词与迁移建议](https://developers.openai.com/api/docs/guides/latest-model)
- [CLI 更新记录](https://learn.chatgpt.com/docs/changelog#month-2026-12) · [推理参数变更](https://github.com/openai/codex/pull/68370)
