# Skim Web Reader: directory notes

Version **1.0.2** of the Claude directory plugin lives in **plugins/skim** and is named `skim-web-reader`, displayed as **Skim Web Reader**. Submit that folder, not the repository root. The repository root still contains the separate npm client.

## What this version contains

The folder is a remote-only plugin. Claude Code connects to Skim's public Streamable HTTP server at https://skim402.com/mcp. The MCP entry uses `"type": "http"`, which is the transport name in Claude Code's plugin docs for that remote endpoint. There is no local MCP server, command, agent, hook, setting file, or script.

The previous local server, its tests, and its build checker were removed from this folder. Nothing else in the repository imported them. The published npm package stays outside `plugins/skim`.

Manifests that duplicated `.claude-plugin/plugin.json` and `.mcp.json` were removed. Claude Code reads the manifest from `.claude-plugin/plugin.json` and the server from `.mcp.json` at the plugin root. The logo remains `skim-logo-400.png` and is referenced by the `icon` field, which the directory listing docs read from `plugin.json`.

## Authentication

`userConfig.skim_api_key` is a string, optional (`required: false`), and `sensitive: true`. `.mcp.json` refers to it only as `${user_config.skim_api_key}` in the header `Authorization: Bearer ${user_config.skim_api_key}`. Documentation examples use the placeholder YOUR_API_KEY. The plugin does not read a key from the machine.

`skim_read` needs no key. A blank optional value does not stop the connection: the public server still returns Markdown for `skim_read` when the Bearer token is empty. `skim_extract` and `skim_signals` then return a tool error until a real `sk402_` key is saved. A `headersHelper` is not used, because that field runs a local command and cannot reference `userConfig`.

## Name

The plugin name is `skim-web-reader` so the listing is not matched to other short or similar plugin names.
