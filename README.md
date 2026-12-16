# Yirla MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sschnaars-yirla-mcp-f86bced6/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sschnaars-yirla-mcp-f86bced6)

Yirla is an AI paid media analyst. See which of your competitors' ads are working, then ask what to run next.

Yirla tracks ads from over 20 million advertisers on LinkedIn, Google, and Meta. Connect your own ad accounts (LinkedIn Ads, Google and YouTube Ads, Meta, Reddit, TikTok, and OpenAI Ads, plus GA4 and HubSpot) and ask Claude, ChatGPT, Grok, or Cursor what to fix, what to pause, and where to move budget.

This repository holds the connection details for Yirla's hosted remote MCP server. There is no local code to run.

## Connect

- Endpoint: `https://mcp.yirla.com/mcp` (Streamable HTTP)
- Auth: OAuth 2.0 with PKCE and dynamic client registration. No API key. Sign in with your Yirla account.
- Setup guides: https://www.yirla.com/claude/ and https://www.yirla.com/grok/
- Yirla is listed in Claude's connector directory. In other clients, add it as a custom connector.

## Tools

Read: search_competitors, get_watchlist, analyze_competitor, compare_competitors, get_weekly_signals, list_campaigns, analyze_campaign, get_connected_accounts, list_workspaces.
Write (inside Yirla only, never to your ad accounts): add_to_watchlist, switch_workspace.

## Access and data

Read-only OAuth to ad platforms. Yirla never edits, publishes, or buys ads. Data is kept for 90 days by default. SOC 2-aligned, Type I report planned.

## Pricing

$25 per month per seat, 14-day free trial. Start at https://yirla.com

## Support

support@yirla.com, https://docs.yirla.com/

## Glama

Find Yirla on Glama: https://glama.ai/mcp/connectors/com.yirla/yirla
