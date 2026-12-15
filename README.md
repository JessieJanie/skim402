# Skim

Skim gives agents clean Markdown from public web pages and PDFs, structured extraction, site crawls, page watches and on-demand Signals.

## Claude directory plugin

The directory plugin is **plugins/skim**, named `skim-web-reader` and displayed as **Skim Web Reader**. Select that folder, not the repository root, for the existing Claude directory entry. The plugin connects only to the public remote MCP server at https://skim402.com/mcp. It does not run a local server.

- [Plugin installation and working examples](plugins/skim/README.md)
- [Authentication and reviewer notes](plugins/skim/CLAUDE-PLUGIN.md)

An optional API key is entered in the plugin settings. `skim_read` works with that setting left blank.

## Separate npm client

The general-purpose skim-mcp client remains in src/ and dist/, outside the Claude plugin folder, and is not launched by the plugin. Its implementation, package entrypoint, wallet support, and Glama/Smithery launch configuration are unchanged. See the [published npm package](https://www.npmjs.com/package/skim-mcp) for that separate client.

[Documentation](https://skim402.com/docs) · [Support](https://skim402.com/contact) · [Privacy](https://skim402.com/privacy) · [Terms](https://skim402.com/terms)

MIT License.
