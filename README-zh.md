# Golden CLAUDE.md

[English](README.md) | 中文

一份供 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 使用的行为规则模板，帮助 Claude 判断何时可以继续、何时需要向你提问，以及如何验证结果。

假设你请 Claude 新增一个视图，把最新的订单排在前面，导出的 CSV 仍按从旧到新排序。如果先前已确定“最新”以创建时间为准，Claude 简述目标后就能继续。若查证后仍有歧义，就先展示两种理解会带来什么结果，再请你选择。

```mermaid
flowchart TD
  Orders["先收到订单 A，再收到订单 B，最后编辑了 A"]
  Orders --> Created["按创建时间，B 排在前面"]
  Orders --> Edited["按最后编辑时间，A 排在前面"]
```

> 编辑一笔旧订单后，它应该排到刚创建的订单前面吗？

## 快速开始

选择一个安装位置，在终端中运行对应的命令。

| 适用范围 | 命令 |
|---------|------|
| 个人所有项目（推荐） | `rules_dir="$HOME/.claude/rules"` |
| 单个团队仓库，在仓库根目录运行 | `rules_dir=".claude/rules"` |

在同一终端中运行以下命令，目标文件系统需支持硬链接。模板下载完整后才会创建 `golden.md`，如果文件已存在，安装会报错退出。要安装中文版，请将下载地址末尾的 `CLAUDE.md` 改为 `CLAUDE.zh.md`。

```bash
(
  set -eu
  mkdir -p "$rules_dir"
  download_dir=$(mktemp -d "$rules_dir/.golden.XXXXXXXX")
  trap 'rm -f "$download_dir/golden.md"; rmdir "$download_dir"' EXIT
  curl -fsSL -o "$download_dir/golden.md" https://raw.githubusercontent.com/Z-M-Huang/golden-CLAUDE.md/main/CLAUDE.md
  ln "$download_dir/golden.md" "$rules_dir/"
)
```

Claude Code 会同时加载 `golden.md` 和项目的 `CLAUDE.md`。团队安装后，可将 `.claude/rules/golden.md` 纳入版本控制。如果之前已经安装过规则文件，或把规则粘贴进了 `CLAUDE.md`，请对照新版在原处合并更新，以免重复加载。

## 模板内容

| 章节 | 用途 |
|------|------|
| **理解请求** | 推荐改动前，先核实工单、以往的决定、代码和测试。 |
| **判断何时提问** | 在授权范围内推进可撤销的工作，自行选择等效的局部实现。待定的选择可能影响结果、范围、风险或权限时提问。举例澄清歧义。 |
| **控制改动范围** | 编辑前，复述目标、计划改动和可验证的预期结果。评估影响和恢复难度，单独报告无关问题，扩大范围前先征得用户同意。 |
| **验证结果** | 用直接证据对比预期行为和实际行为，报告失败情况。修复无效或引入回归时，暂停相关工作，等用户决定。 |
| **遵守授权范围** | 在用户授权范围内行动，保护敏感信息。 |
| **清晰沟通** | 讨论时先用图展示结果，再请用户决定。按需选用示意图、图表、截图、预览或 diff 片段。用简表补充取舍细节。简单问题直接回答。 |

## 不包含的内容

这个模板**只管行为**，不包含：

- 代码风格或格式规则 — 用 linter（`eslint`、`prettier`、`ruff`）
- 语言或框架专属规则 — 作为项目专属规则单独添加
- 人设指令（"扮演资深工程师"）— 浪费注意力预算
- 特定任务的流程，例如按要求改写提示词 — 用 [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) 代替

## 局限性

CLAUDE.md 规则是**纵深防御，不是安全保证**。需要注意：

- 长对话中规则可能会衰减 — 保持会话聚焦
- Claude 可能承认了规则但仍然违反（[已知问题](https://github.com/anthropics/claude-code/issues/2544)）
- 内置的 Explore 和 Plan 子代理启动时会跳过用户级和项目级指令。委派任务时，在任务说明中写明相关约束。[子代理的上下文](https://code.claude.com/docs/en/sub-agents#what-loads-at-startup)
- 需要强制执行的工具限制，可通过 Claude Code 权限规则或钩子实施。Git 钩子和文件系统权限也可用于保护仓库和文件操作。[权限规则](https://code.claude.com/docs/en/permissions) · [Claude Code 钩子](https://code.claude.com/docs/en/hooks)

在依赖这些规则之前，先用自己项目中的实际任务检验效果。

## 了解更多

访问 [Wiki](https://github.com/Z-M-Huang/golden-CLAUDE.md/wiki/Home-zh) 深入了解：

- [为什么是这些规则](https://github.com/Z-M-Huang/golden-CLAUDE.md/wiki/Why-These-Rules-zh) — 设计思路和研究依据
- [逐条规则详解](https://github.com/Z-M-Huang/golden-CLAUDE.md/wiki/Rule-by-Rule-Explanation-zh) — 每条规则的来龙去脉
- [常见问题](https://github.com/Z-M-Huang/golden-CLAUDE.md/wiki/FAQ-zh) — 包括 AGENTS.md 兼容性等常见问题
- [反模式](https://github.com/Z-M-Huang/golden-CLAUDE.md/wiki/Anti-Patterns-zh) — 别往 CLAUDE.md 里放这些东西

## 贡献

欢迎提 Issue 或 PR。请说明这项改动为什么值得占用注意力。用相同的任务对比现有规则和建议的新写法，说明哪些决定有所改善，并检查是否出现了不必要的等待、该问却没问的情况或超出用户授权范围的操作。

## 许可证

[MIT](LICENSE)
