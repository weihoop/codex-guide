# Codex 快速开始

## 三步上手

1. [安装与登录](installation.md)。
2. 启动只读会话，确认项目入口和测试命令。
3. 按需补充项目级 `AGENTS.md` 和个人配置。

## 第一个任务

```bash
codex --sandbox read-only
```

输入：

```text
请只读分析当前项目，说明技术栈、入口文件、测试命令和风险点。
```

## 第二个任务

先检查目标项目是否已有 `AGENTS.md`。已有文件按需合并。仅在目标项目根目录且尚无该文件时，从本指南复制模板，替换示例目录。

```bash
test -e AGENTS.md || cp /path/to/codex-guide/config-templates/AGENTS.template.md AGENTS.md
```

改写项目名称、命令和规则后，再启动：

```bash
codex --sandbox workspace-write --ask-for-approval on-request
```
