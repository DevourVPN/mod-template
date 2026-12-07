# Devour mod template

English · [Русский](README.ru.md)

Create your repository with **Use this template → Create a new repository**.
Choose a name and set the repository to **Public** so Devour can install it
by URL.

1. Set your mod's name and version in the root `devour-mod.json`.
2. Map your tool names to operations under `tools`. The starter manifest adds
   a route check to the active MCP mod.
3. Save your changes on the default branch. In Devour, open **Settings → Mods**,
   paste your repository URL, and select **Install or update mod**.
4. To check how an agent sees your tool, enable an MCP mod, configure your MCP
   client to run `devour-cli mcp`, and request its tool list.

To make a mod that provides the MCP server itself, add `"provides": "mcp"`
and declare the tools you want to expose. The specification documents the
manifest fields and supported operations.
[Mod specification](https://github.com/DevourVPN/mod-spec) · [JSON Schema](https://github.com/DevourVPN/mod-spec/blob/main/contracts/devour-mod.schema.json) · [MCP server example](https://github.com/DevourVPN/mod-spec/blob/main/examples/mcp-server/devour-mod.json)
