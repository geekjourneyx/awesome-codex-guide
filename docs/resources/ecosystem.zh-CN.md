# Codex 扩展资源

## 资源表

| 类型 | 解决什么 | 代表资源 |
| --- | --- | --- |
| Skills | 可复用任务能力 | [awesome-codex-skills](https://github.com/ComposioHQ/awesome-codex-skills) |
| Subagents | 多角色任务分工 | [awesome-codex-subagents](https://github.com/VoltAgent/awesome-codex-subagents) |
| Plugins | 外部系统能力 | [awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins) |
| MCP | 工具和上下文协议 | [Codex MCP docs](https://developers.openai.com/codex/mcp) |
| CLI tools | 终端工作流增强 | [awesome-codex-cli](https://github.com/RoggeOhta/awesome-codex-cli) |
| 内存排查 | 查看重复的 MCP 工具及其内存占用 | [Codex Memory Guard](https://github.com/DZRWorks/codex-memory-guard) |
| 中文指南 | 中文学习材料 | [Codex 橙皮书](https://github.com/bozhouDev/codex-orange-book), [CodexGuide](https://github.com/freestylefly/CodexGuide), [CodexGuide.ai](https://codexguide.ai/) |

## 使用顺序

不要一开始就装很多扩展。可以按这个顺序来：

1. 先跑通 Codex CLI。
2. 写好 `AGENTS.md`。
3. 确认权限和审批边界。
4. 再按任务引入 MCP、Skills、Plugins、Subagents。
5. 需要中文长教程时，再看 Codex 橙皮书和 CodexGuide。功能、价格、认证、安全策略还是回到官方资料确认。

## 先看一眼权限

看到需要 token、浏览器、数据库、云账号、本地文件写入的工具，先看源码、权限范围和数据流。

使用 Codex Memory Guard 时，可先在插件目录运行 `python scripts/codex_memory_guard.py audit --share` 查看本机汇总数据。Windows 自动整理会缩减空闲工具的工作集，首次复用可能变慢。注册随应用启动的任务可能需要管理员确认，手动结束进程可能中断会话。参见[权限和使用说明](https://github.com/DZRWorks/codex-memory-guard/blob/main/docs/zh-CN.md)。

## 中文资源

- [bozhouDev/codex-orange-book](https://github.com/bozhouDev/codex-orange-book) - Codex 橙皮书，可以按长文顺序读。
- [freestylefly/CodexGuide](https://github.com/freestylefly/CodexGuide) - CodexGuide 开源仓库，可以看教程站背后的内容结构。
- [CodexGuide.ai](https://codexguide.ai/) - 教程网站，包含 Codex 桌面 App、CLI、IDE、Cloud、AGENTS.md、沙盒审批、排障和实战案例。

可用性、订阅、认证、权限和安全策略，先回到 OpenAI 官方资料确认。
