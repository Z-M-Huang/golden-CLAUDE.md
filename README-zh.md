# Golden CLAUDE.md

[English](README.md) | 中文

一份供 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 使用的行为规则模板，帮助 Claude 判断何时可以继续、何时需要向你提问，以及如何验证结果。

例如，工单要求按时间从新到旧显示数据，但代码注释说明导出时应从旧到新排序。Claude 应先核实以往的决定。如果仍不明确，就向你确认这次改动是否也适用于导出。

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
| **判断何时提问** | 核对最新决定。仍有疑问时，即使是小事也要问。用同一场景比较可行方案，现有做法有效时也把它列为选项。 |
| **控制改动范围** | 区分已经出现的问题和可能发生的问题。评估影响和恢复难度，单独报告无关问题，扩大范围前先征得用户同意。 |
| **验证结果** | 检验实际行为，报告失败情况。修复无效或引入回归时，暂停相关工作，等用户决定。 |
| **遵守授权范围** | 在用户授权范围内行动，保护敏感信息。 |
| **清晰沟通** | 恢复工作时先交代背景。对比同一请求在改动前后的结果，说明改变结果的规则和主要取舍。用表格、聚焦改动的 diff 片段和 Mermaid 图展示。 |

## 不包含的内容

这个模板**只管行为**，不包含：

- 代码风格或格式规则 — 用 linter（`eslint`、`prettier`、`ruff`）
- 语言或框架专属规则 — 作为项目专属规则单独添加
- 人设指令（"扮演资深工程师"）— 浪费注意力预算
- 任务流程 — 用 [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) 代替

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

欢迎提 Issue 或 PR。每条新增规则都必须论证其注意力预算成本 — 多加一行，就意味着其他每条规则的遵循压力都会增加。

## 许可证

[MIT](LICENSE)
