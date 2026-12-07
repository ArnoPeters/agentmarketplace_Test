[[_TOC_]]

# GitHub Copilot

How to install, update and use this plugin in GitHub Copilot CLI. The Claude Code equivalent is [Claude Code](Claude-Code.md); the chapters are in the same order on that page.

## Prerequisites

- Git needs access to this repository before the plugin can be installed, see [Prerequisites](../Usage.md#prerequisites).

## Install

Add the marketplace:

```text
copilot plugin marketplace add https://dev.azure.com/__Organisation__/__ProjectNameUrlEscaped__/_git/__RepoNameUrlEscaped__
```

Then install the plugin:

```text
copilot plugin install __OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name@__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name
```

- Installed skills run as `/<plugin>:<skill>` (for example `/__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name:<name>`), or just `/<plugin>` when the skill has the plugin's name.
- `/skills list` shows them.
- `/plugin install` inside a session loads the skills right away; a plugin installed with `copilot plugin` in a shell loads in sessions you start after that.

## Uninstall

Only the plugin:

```text
copilot plugin uninstall __OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name@__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name
```

Also, to remove the marketplace once the plugin is uninstalled:

```text
copilot plugin marketplace remove __OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name
```

- Uninstalling removes the plugin and its skills; removing the marketplace is optional.
- If the plugin is still installed, `marketplace remove` needs `--force`, which also uninstalls its plugins.

1. If you enabled autoupdate, also remove the `__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name` entries from `~/.copilot/settings.json`.

## Update

```text
copilot plugin marketplace update __OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name
copilot plugin update __OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name@__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name
```

- The first command refreshes the marketplace catalog; the second updates the installed plugin.

1. Restart the Copilot session to load newly discovered skills.

## Autoupdate

Updating the plugin automatically.

- Copilot can update plugins from a marketplace when a new CLI session starts.
- It is a conscious trust decision: only enable it for marketplaces whose source and plugin contents you trust.
- **Where to set it:** merge the entries below into your user-level `~/.copilot/settings.json`. A repository's settings cannot opt a marketplace in; only user or managed settings count. Do not replace existing settings blindly.
- **Toggle:** the per-marketplace `autoUpdate` flag is set in the settings file. The global `autoUpdate` setting (`/settings autoUpdate on|off`, or `COPILOT_AUTO_UPDATE=false`) switches CLI and plugin auto-updates on or off together; it is on by default, except in CI.

```json
{
  "extraKnownMarketplaces": {
    "__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name": {
      "source": {
        "source": "git",
        "url": "https://dev.azure.com/__Organisation__/__ProjectNameUrlEscaped__/_git/__RepoNameUrlEscaped__"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name@__OrganisationSlug__-__ProjectNameSlug__-todo-marketplace-name": true
  }
}
```

- Autoupdate refreshes and updates the plugin at session startup.
- Autoupdate does not monitor for changes or reload skills in an already-running session.

## Versioning

- No manifest sets a `version`.
- Copilot then uses the git commit hash, so every push to `main` is a new version.

## Local Development

- Copilot reads `.agents/skills` directly, from the current folder and each parent up to the repository root (per the Copilot CLI documentation), so inside this repository it finds the skills without the plugin.
- See [Agent skills discovery](../Context/Agent-skills-discovery.md).

## MCP servers

- Copilot picks up the root `.mcp.json` as the plugin's MCP config.
- See `.mcp.json` for what the servers are and how they run.
- When the repository is opened as a project, Copilot asks for approval of the project-scoped servers in `.mcp.json` before it starts them.

### Optional: Azure DevOps MCP server

- The plugin does not ship it, because it points to one specific organisation.
- It needs Node.js, see [Prerequisites](../Usage.md#prerequisites).
- The first start asks you to sign in with your Microsoft account.
- Add it for yourself: replace `__Organisation__` with the name of your Azure DevOps organisation and run:

  ```text
  copilot mcp add azure-devops -- npx -y @azure-devops/mcp __Organisation__
  ```

- The local server has no read-only option. For read-only access, use the [remote Azure DevOps MCP server](https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server#read-only-tools) instead, with the `X-MCP-Readonly` header. This needs no Node.js:

  ```text
  copilot mcp add --transport http --header "X-MCP-Readonly: true" azure-devops-readonly https://mcp.dev.azure.com/__Organisation__
  ```
