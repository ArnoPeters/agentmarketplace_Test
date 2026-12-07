[[_TOC_]]

# Getting Started

## Purpose

- _TODO: Short description of this marketplace: which skills it holds and who uses them. Search the repository for `todo`, ignoring case, to find everything that needs filling in, and remove this line when done._
- Skills are written once in `.agents/skills/<name>/SKILL.md`, and the plugin manifests point there.
- _TODO: Replace the placeholder skill `marketplace-hello-world` with the first real skill._
- _TODO: Rename the marketplace and plugin: replace `todo-marketplace-name` in their name, in the manifests and on the Usage pages. The deploy puts the organisation and the project in front of it, so marketplaces of different projects do not collide._
- The plugin's MCP configuration is in `.mcp.json`.
- Repositories seeded from the agent marketplace template are owned by their team. Later changes to the template do not reach them.

## Organisation of the documentation

Where to find what:

| Page | Contains |
|---|---|
| [Usage](Usage.md) | Prerequisites, and setting up the plugins |
| [Context](Context.md) | Further information on how this repository came to be shaped |
| [ADR section](ADRs-%2D-Architectural-Decision-Records.md) | Decisions taken for this repository |
| [README](README.md) | Conventions for the wiki folder |

## Repo Structure

```text
.
├── .agents/
│   └── skills/
│       └── <name>/
│           └── SKILL.md      # a skill, written once
├── .claude-plugin/
│   ├── marketplace.json      # Claude Code marketplace catalog
│   └── plugin.json           # Claude Code plugin manifest
├── .github/
│   └── plugin/
│       ├── marketplace.json  # Copilot marketplace catalog
│       └── plugin.json       # Copilot plugin manifest
├── docs/                     # this wiki
├── .mcp.json                 # MCP configuration
└── README.md                 # entry point
```

- The marketplace `source` is the repository root, so the repository itself is the plugin.
- `.mcp.json` configures the MCP servers the plugin ships.

## DEV - Development

Working on the skills and the plugin that ships them.

### Prerequisites

- Git access to the repository, see [Prerequisites](Usage.md#prerequisites).

### Tooling

- A coding agent to install and try the plugin. The supported ones are on [Usage](Usage.md).

### Adding a skill

1. Create `.agents/skills/<name>/SKILL.md` with `name` and `description` frontmatter.
2. The plugin manifests point at that folder, so no manifest needs editing.
3. Push to `main`, then update the plugin as described under [Usage](Usage.md).

### Build and run

Not Applicable.

- Skills are Markdown files, so there is nothing to build.
- The output is the repository itself: an install copies the whole repository, including `docs/`. Only the skills and `.mcp.json` are used.
- A plugin subfolder does not work, because Claude Code rejects a `skills` path outside the plugin (`../.agents/skills`: "must start with ./").
- No exclude setting is known.

### Test

- Install the plugin and try the skill, see [Usage](Usage.md).

## SEC - Security

- The repository holds no application and no credentials.
- Access is handled by the services the plugin talks to.

## OPS - Delivery

- This repository is a library: a marketplace of skills for coding agents, with the plugin that ships them.
- It requires no OPS activities: there is no pipeline and no environment.

### Release

- The marketplace is the repository itself, so a push to `main` is the release.
- **Trigger:** a push to `main`.
- **Approval:** none beyond the normal repository branch policies.
- **Pipelines:** none.
- **Release creation:** none.
- No manifest sets a `version`.
