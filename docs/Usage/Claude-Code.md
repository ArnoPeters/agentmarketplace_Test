[[_TOC_]]

# Claude Code

How to install, update and use this plugin in Claude Code. The Copilot equivalent is [GitHub Copilot](GitHub-Copilot.md); the chapters are in the same order on that page.

## Prerequisites

1. Make sure git can access this repository before the plugin can be installed, see [Prerequisites](../Usage.md#prerequisites).
2. Start Claude Code with `claude`. The `/plugin` commands on this page are typed in the session, not in a shell.

## Install

Add the marketplace:

```text
/plugin marketplace add https://dev.azure.com/__Organisation__/__ProjectNameUrlEscaped__/_git/__RepoNameUrlEscaped__
```

Then install the plugin:

```text
/plugin install __OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name@__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name
```

- Skills appear as `/__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name:<skill-name>`.

## Uninstall

Only the plugin:

```text
/plugin uninstall __OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name@__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name
```

Also, to remove the marketplace once the plugin is uninstalled:

```text
/plugin marketplace remove __OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name
```

1. Restart the session afterwards.

## Update

```text
/plugin marketplace update __OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name
/plugin update __OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name@__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name
```

- The first command refreshes the catalog, the second updates the installed plugin.

1. Restart the session afterwards.

## Autoupdate

Updating the plugin automatically.

- Autoupdate is a per-marketplace flag.
- When it is on, Claude Code refreshes the marketplace at startup and updates installed plugins whose version changed. If a repo uses no fixed versions, that becomes any new commit.
- It is a conscious trust decision: only enable it for marketplaces whose source and plugin contents you trust.
- **Default:** off for marketplaces you add yourself, as this one. Flags are stored in `~/.claude/plugins/known_marketplaces.json`; a marketplace with no `autoUpdate` entry uses the default.
- **Toggle it for yourself:** `/plugin`, then Marketplaces, select `__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name`, toggle auto-update.
- **Set it via settings:** merge the entries below into `.claude/settings.json` within a repo that explicitly requests this plugin (shared with the team) or add it globally to your personal `~/.claude/settings.json` (user). Do not replace existing settings blindly.

```json
{
  "extraKnownMarketplaces": {
    "__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name": {
      "source": {
        "source": "git",
        "url": "https://dev.azure.com/__Organisation__/__ProjectNameUrlEscaped__/_git/__RepoNameUrlEscaped__",
        "ref": "main"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name@__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name": true
  }
}
```

- Restarting Claude Code applies a changed flag.
- Updates are picked up at startup, and a running session needs a restart to load new skills.

## Versioning

- No manifest sets a `version`.
- Claude then uses the git commit hash, so every push to `main` is a new version.

## Local Development

- Claude Code does not read `.agents/skills` directly, so a session in this repository without the plugin does not see the skills. Installing the plugin provides them.
- See [Agent skills discovery](../Context/Agent-skills-discovery.md).

## MCP servers

- Claude Code picks up the root `.mcp.json` as the plugin's MCP config.
- See `.mcp.json` for what the servers are and how they run.
- When the repository is opened as a project, Claude Code asks for approval of the project-scoped servers in `.mcp.json` before it starts them.

### Optional: Azure DevOps MCP server

- The plugin does not ship it, because it points to one specific organisation.
- It needs Node.js, see [Prerequisites](../Usage.md#prerequisites).
- The first start asks you to sign in with your Microsoft account.
- Add it for yourself: replace `__Organisation__` with the name of your Azure DevOps organisation and run:

  ```text
  claude mcp add azure-devops -- npx -y @azure-devops/mcp __Organisation__
  ```

- The local server has no read-only option. For read-only access, use the [remote Azure DevOps MCP server](https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server#read-only-tools) instead, with the `X-MCP-Readonly` header. This needs no Node.js:

  ```text
  claude mcp add --transport http --header "X-MCP-Readonly: true" azure-devops-readonly https://mcp.dev.azure.com/__Organisation__
  ```
