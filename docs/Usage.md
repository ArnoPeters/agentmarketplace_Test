# Usage

## Prerequisites

Installing any of the plugins clones this repository with git, so git needs access to it first.

If no credentials have been cached that allow access, use the method below.

1. Run the command below. It lists the repository's refs without cloning, and triggers the Git Credential Manager when git has no credentials yet.

   ```text
   git ls-remote https://dev.azure.com/__Organisation__/__ProjectNameUrlEscaped__/_git/__RepoNameUrlEscaped__
   ```

2. Sign in when the credential manager asks for it.
3. Check that the command prints a list of refs. Git can now clone the repository, and the credentials are stored for the plugin install.

### Node.js for the MCP servers

The Azure MCP server in `.mcp.json` is started with `npx`, so Node.js (which includes `npx`) has to be installed.

1. Check whether Node.js is already installed. If this prints a version, skip step 2.

   ```powershell
   node --version
   ```

2. Install the LTS version with winget.

   ```powershell
   winget install --exact --id OpenJS.NodeJS.LTS --source winget
   ```

3. Open a new terminal, so that the updated `PATH` is picked up, and check that `node --version` and `npx --version` both print a version.

### Optional: Azure DevOps MCP server

The plugin does not ship the Azure DevOps MCP server. The Azure MCP server is universal, so it is shipped as is. The Azure DevOps MCP server has to point to one specific organisation, so that choice is left to the developer, once they have used this template to create a marketplace within their organisation.

- It needs the same Node.js prerequisite.
- `.mcp.json` holds an example for it, using the organisation `contoso`, under `_example_disabled`. That key is not read, so the example stays inactive.
- How to add it for yourself is in the MCP servers chapter of the page of your tool, below.

## Setting up the plugins

Pick the plugin you wish to use.

- [Claude Code](Usage/Claude-Code.md)
- [GitHub Copilot](Usage/GitHub-Copilot.md)

## Delivery to the tools

What the tools receive from the plugin.

- The repository is also the deliverable: the plugin is the repository itself, so the structure seen in the repository is what a tool receives.
- The MCP servers the plugin ships are configured in `.mcp.json`. How each tool loads it is in the MCP servers chapter on its tool page. This is re-used when you open the repo for edit as its own MCP server config file.
- Which tools read `.agents/skills` directly, and which only get the skills through the installed plugin: see [Agent skills discovery](Context/Agent-skills-discovery.md).
