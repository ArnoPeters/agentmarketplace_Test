# Agent skills discovery

- _Researched 2026-12-03._
- _This changes quickly; re-check before relying on it._
- _Claude Code support in particular is an open upstream request._

- `.agents/skills/` is a de facto cross-tool location for skills.
- It follows the open Agent Skills format: a folder with a `SKILL.md` that has `name` and `description` frontmatter.
- Whether a tool reads that folder directly differs per tool.

| Tool | Reads `.agents/skills` directly | Notes |
|---|---|---|
| GitHub Copilot | Yes (per Copilot CLI docs) | Project skills from `.github/skills`, `.claude/skills` and `.agents/skills`; personal skills from `~/.copilot/skills` or `~/.agents/skills`. VS Code also reads `~/.claude/skills` and `~/.agents/skills`. |
| Claude Code | **No** (tested here) | Reads only `.claude/skills` and `~/.claude/skills`, plus plugin skills. |
| Codex, Cursor, Gemini CLI | Yes (third-party sources, not verified here) | Cited as readers of `.agents/skills`. |

- A headless Claude session in this repo with only project settings (so without the plugin) found none of the skills.

## What this means for this repo

How each tool finds the skills in this repository, and what that changes for working here.

- **Marketplace route (works across tools):** Each plugin manifest has a `skills` path, and that path does not have to be `.agents/skills`. Installing the plugin is how Claude gets the skills.
- **Copilot:** reads `.agents/skills` directly (per Copilot CLI docs). So inside this repository, Copilot finds the skills without the plugin. The plugin manifest `.github/plugin/plugin.json` points at `.agents/skills`, and the marketplace `source` is `.`.
- **Claude Code:** does not read `.agents/skills` directly, so a session in this repository without the plugin does not see the skills. Install the plugin to get them. The plugin manifest `.claude-plugin/plugin.json` points at `./.agents/skills`.
- **No symlink workaround:** The common advice is to symlink `.claude/skills` to `.agents/skills`. This repo does not do that: symlinks need developer mode on Windows and do not carry through every clone.
- **Copilot extra:** `.github/copilot/settings.json` accepts a `skillDirectories` list for additional skill folders.

## Upstream status of Claude Code support

- Open feature requests ask Claude Code to read `.agents/skills`: [#16345](https://github.com/anthropics/claude-code/issues/16345), [#31005](https://github.com/anthropics/claude-code/issues/31005) (open since August 2025) and [#66352](https://github.com/anthropics/claude-code/issues/66352) for user-level discovery.
- One blog post claims Claude Code already reads the folder; its own table contradicts that, and the test above agrees with the other sources.
- This was not confirmed from Anthropic's official docs.

## Sources

- [Claude Code issue #16345: support the standard .agents/skills directory](https://github.com/anthropics/claude-code/issues/16345)
- [Claude Code issue #31005: AGENTS.md and .agents/skills](https://github.com/anthropics/claude-code/issues/31005)
- [Claude Code issue #66352: user-level .agents/skills discovery](https://github.com/anthropics/claude-code/issues/66352)
- [SSW: symlink AGENTS to Claude](https://www.ssw.com.au/rules/symlink-agents-to-claude)
- [AGENTS.md vs skills: what goes where](https://agentfriendlycode.com/guide/agents-md-vs-skills)
- [Cross-Agent Skills: Why They're the New npm](https://www.termdock.com/blog/cross-agent-skills-new-npm)
- [GitHub Docs: add skills for Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- [VS Code: Agent Skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)

