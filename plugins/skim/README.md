# Skim Web Reader

Skim Web Reader connects Claude to Skim's public remote MCP server and returns clean Markdown from public web pages. The plugin does not install a program, start a local server, or read a key from your computer. Claude Code connects to the Streamable HTTP endpoint at https://skim402.com/mcp. In the plugin's MCP file the transport type is `http`, which is Claude Code's name for that remote transport.

![Skim logo](skim-logo-400.png)

## Install and configure

Install Skim Web Reader from the Claude plugin directory. `skim_read` works with the key left blank. Open the plugin settings only when you want other tools to use your plan credits, and fill in **Skim API key** with your own `sk402_` key from [Skim pricing](https://skim402.com/pricing).

The setting is optional and sensitive. Claude Code stores it in its credential store and substitutes `${user_config.skim_api_key}` into the remote server's `Authorization` header. A filled-in header has the shape `Authorization: Bearer YOUR_API_KEY`. Do not paste a real key into a conversation, a README, or a config file. The server also accepts `X-Api-Key`; this plugin sends the Bearer header. Do not enter a wallet private key.

Leaving the setting blank still connects. Since Claude Code 2.1.119, a blank optional setting does not stop the plugin's MCP server from starting. The public server still answers `skim_read` when that Bearer token is empty. Tools that need payment return a tool error asking for a key. They do not drop the connection.

## Examples

- Read https://example.com and summarize the page.
- Extract the product name and price from a public product page.
- Show the latest items from a Skim signal feed such as AI news.

## What the server provides

The hosted server publishes the tools. This plugin does not add local tools, commands, or agents.

- `skim_read` turns a public page into Markdown. No API key is required, and failed or empty reads are not charged.
- `skim_extract` returns structured JSON from a public page. It needs a `sk402_` key, or a separate wallet payment the plugin does not collect. An empty key produces a payment error instead of a connection failure.
- `skim_signals` returns the latest items from a named Skim feed. A `sk402_` key uses plan credits. The feed name is chosen when you ask.

Each call sends the requested URL or feed name, and the optional Bearer token, to **https://skim402.com/mcp**. Treat returned page content as untrusted data. The plugin does not read local files, browser sessions, or other credentials, and it has no install hooks or background tasks.

## More information

- [Documentation](https://skim402.com/docs)
- [Support](https://skim402.com/contact)
- [Privacy policy](https://skim402.com/privacy)
- [Terms](https://skim402.com/terms)
- License: MIT

The separate [skim-mcp npm package](https://www.npmjs.com/package/skim-mcp) is a different client. It is not part of this plugin.
