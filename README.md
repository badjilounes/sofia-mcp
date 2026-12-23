# Sofia MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-badjilounes-sofia-mcp-6bf5ee9e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-badjilounes-sofia-mcp-6bf5ee9e)

Connect an AI assistant to [Sofia](https://www.sofia-post.com/en/ai-agents) to draft social posts, choose media, schedule publication and check how posts performed.

Sofia hosts the server at **https://mcp.sofia-post.com** using Streamable HTTP. This repository contains the public registry manifest and client configuration. The service runs on Sofia's infrastructure. There is no local server package to install.

## Connect

1. Create or sign in to a [Sofia account](https://app.sofia-post.com). See [plans and trial](https://www.sofia-post.com/en/pricing).
2. In an MCP client supporting browser OAuth, add a remote HTTP server called `sofia`. Enter `https://mcp.sofia-post.com` without any headers or API keys. For Kiro IDE, merge the entry in [mcp.json](mcp.json) into your workspace's `.kiro/settings/mcp.json` under `mcpServers`. Preserve existing entries.
3. Choose Connect. In your browser, check the requesting application and the requested permissions before authorizing access. Never paste passwords or tokens into chat.
4. Ask “Use Sofia to list my businesses and return only the count.” The read-only tool is `list_establishments`. A new account may have no businesses yet. Choose the business you intend to use before requesting changes.

## Using Sofia

- **Preview** — “Draft a caption for our Friday special in this chat. Do not save or publish it.”
- **Check results** — “Which of our recent posts performed best?”
- **Publish** — First link a social account in Sofia. Confirm the business, networks, media and timing before asking your assistant to schedule a real post. YouTube videos require owner approval in Sofia.

Depending on the permissions granted, the assistant can upload media, change campaigns and publish or delete posts. Disconnect it from Connected apps in Sofia settings when you no longer need it.

## Troubleshooting

An unauthenticated request returns HTTP 401 with [protected resource metadata](https://mcp.sofia-post.com/.well-known/oauth-protected-resource). This starts OAuth discovery. If no sign-in page opens, check that your client supports remote OAuth and try reconnecting.

[Setup guide](https://docs.sofia-post.com/en/developers/mcp) · [Official registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.sofia-post%2Fsofia/versions/latest) · [Privacy](https://www.sofia-post.com/en/privacy-policy) · [Terms of use](https://www.sofia-post.com/en/terms-of-use)

The [MIT license](LICENSE) covers the files in this repository. Sofia's terms govern the hosted service.
