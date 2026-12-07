# Introduction

- _TODO: Short description of this marketplace: which skills it holds and who uses them. Search the repository for `todo`, ignoring case, to find everything that needs filling in, and remove this line when done._
- Skills are written once in `.agents/skills/<name>/SKILL.md`, and the plugin manifests point there.
- _TODO: Replace the placeholder skill `marketplace-hello-world` with the first real skill._
- _TODO: Rename the marketplace and plugin: replace `todo-marketplace-name` in their name, in the manifests and on the Usage pages. The deploy puts the organisation and the project in front of it, so marketplaces of different projects do not collide._
- The plugin's MCP configuration is in `.mcp.json`.
- Repositories seeded from the agent marketplace template are owned by their team. Later changes to the template do not reach them.

----
[[_TOC_]]

# Repo Guidelines

- The [/docs](/docs) folder is intended for use as an [Azure DevOps Code wiki](https://learn.microsoft.com/en-us/azure/devops/project/wiki/publish-repo-to-wiki?view=azure-devops&tabs=browser). A code wiki can be used to edit the documentation during a pull request as well. See [/docs/README.md](/docs/README.md) for more details.
- New users of the repository should start out by checking the instructions in [Getting Started](/docs/Getting-Started.md)
- To install and use the plugin of this marketplace, follow the instructions in [Usage](/docs/Usage.md).
- Documentation specific to this repo should be kept in [Markdown](https://www.markdownguide.org/getting-started/)-textfiles in the [/docs](/docs) folder.
- A log of architectural decisions is kept in the [docs/Architectural Decision Records](docs/ADRs-%252D-Architectural-Decision-Records.md) folder.
