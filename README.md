# Golden CLAUDE.md

English | [中文](README-zh.md)

A behavioral template for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). It helps Claude decide when to proceed, when to ask you, and how to verify the result.

Suppose you ask for a newest-first Orders view and want CSV exports to stay oldest first. If prior decisions define “newest” by creation time, Claude can restate the goal and proceed. If the meaning is unclear, Claude shows the difference before asking you to choose.

```mermaid
flowchart TD
  Orders["A arrived before B. A was edited last."]
  Orders --> Created["By creation time, B comes first"]
  Orders --> Edited["By last edit, A comes first"]
```

> Should editing an older order move it above a newly created one?

## Quick Start

Choose one destination and run its command in your shell.

| Scope | Command |
|-------|---------|
| All your projects (recommended) | `rules_dir="$HOME/.claude/rules"` |
| One team repository, from its root | `rules_dir=".claude/rules"` |

Run the installer in the same shell on a filesystem that supports hard links. It downloads the complete template before creating `golden.md` and refuses to overwrite an existing file.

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

Claude Code loads `golden.md` alongside your project’s `CLAUDE.md`. For a team install, include `.claude/rules/golden.md` in version control. If an earlier version is already in a rules file or pasted into a `CLAUDE.md`, review and merge updates into that copy so Claude loads the rules once.

## What's Inside

| Section | Purpose |
|---------|---------|
| **Understand the request** | Check the ticket, prior decisions, code and tests before recommending a change. |
| **Decide when to ask** | Proceed with authorized, reversible work. Choose among equivalent local approaches independently. Ask when an unresolved choice could affect the outcome, scope, risk or permissions. Use one example to clarify ambiguity. |
| **Keep work proportional** | Before editing, restate the goal, planned change and a testable result. Assess impact and recovery, report unrelated issues separately and ask before expanding scope. |
| **Verify the outcome** | Compare expected and observed behavior with direct evidence. Report failures and pause for a decision when a fix fails or causes a regression. |
| **Respect authority** | Keep actions within the user’s permission and protect sensitive information. |
| **Communicate clearly** | Show the outcome visually during discussion, before asking for a decision. Use diagrams, charts, screenshots, previews or diffs. Add tables for detailed trade-offs. Answer simple questions directly. |

## What's NOT Inside

This template is **behavioral only**. It does not include:

- Code style or formatting rules — use linters (`eslint`, `prettier`, `ruff`)
- Language or framework-specific rules — add those as project-specific rules
- Personality instructions ("act as a senior engineer") — wastes attention budget
- Task-specific workflows such as rewriting a prompt on request — use [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) instead

## Limitations

CLAUDE.md rules are **defense-in-depth, not a security guarantee**. Be aware:

- Rules may degrade over long conversations — keep sessions focused
- Claude may acknowledge a rule and still violate it ([known issue](https://github.com/anthropics/claude-code/issues/2544))
- The built-in Explore and Plan agents skip user and project instructions at startup. Pass relevant constraints in the task prompt when delegating. [Subagent context](https://code.claude.com/docs/en/sub-agents#what-loads-at-startup)
- Enforce mandatory tool restrictions with Claude Code permission rules or hooks. Git hooks and filesystem permissions can also protect repository and file operations. [Permission rules](https://code.claude.com/docs/en/permissions) · [Claude Code hooks](https://code.claude.com/docs/en/hooks)

Check how the rules work on tasks from your own project before relying on them.

## Learn More

Visit the [wiki](https://github.com/Z-M-Huang/golden-CLAUDE.md/wiki) for deep dives:

- [Why These Rules](https://github.com/Z-M-Huang/golden-CLAUDE.md/wiki/Why-These-Rules) — philosophy and research backing
- [Rule-by-Rule Explanation](https://github.com/Z-M-Huang/golden-CLAUDE.md/wiki/Rule-by-Rule-Explanation) — rationale for every line
- [FAQ](https://github.com/Z-M-Huang/golden-CLAUDE.md/wiki/FAQ) — common questions including AGENTS.md compatibility
- [Anti-Patterns](https://github.com/Z-M-Huang/golden-CLAUDE.md/wiki/Anti-Patterns) — what NOT to put in CLAUDE.md

## Contributing

Open an issue or PR. Explain why the change is worth the attention it takes. Compare the current and proposed wording on the same tasks. Show which decisions improved and check for unnecessary pauses, missed questions and actions outside the user’s permission.

## License

[MIT](LICENSE)
