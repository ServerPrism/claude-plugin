# ServerPrism plugin

Order and manage Minecraft, modpack and other game servers at [ServerPrism](https://serverprism.com) from Claude.

The plugin connects Claude to the ServerPrism MCP server (`https://serverprism.com/api/mcp`) and adds two skills and two commands:

| Part | What it does |
|---|---|
| Skill `order-game-server` | Matches what you want to play (including modpacks such as ATM11 or GTNH) to a server, offers the free 3-hour trial, sizes it, quotes the exact price and prepares an order you confirm and pay in your browser. |
| Skill `manage-game-servers` | Status, start, stop, restart, console commands and output, backups and support tickets, with a troubleshooting checklist for servers that do not start, lag, or that players can not join. |
| `/serverprism:order` | Start an order: `/serverprism:order ATM11 for 4 friends in Europe` |
| `/serverprism:status` | Show your servers and whether they are up. |

## Install

In Claude, open the plugin directory and add ServerPrism, or in Claude Code run:

```
/plugin install serverprism --marketplace OWNER/REPO
```

<!-- Replace OWNER/REPO with the public GitHub repository this folder is published from, then re-run `claude plugin validate . --strict --profile directory`. -->

## Sign-in and data

When you first use a ServerPrism tool, Claude opens a ServerPrism sign-in window (OAuth 2.1). You approve what the connection may do; you can disconnect it at any time under Account, API credentials, Connected AI apps. New customers can create an account in the same window.

The plugin itself runs nothing on your computer and sends nothing anywhere: it only contains instructions and the address of the ServerPrism MCP server. Requests go to serverprism.com only, under your account, and are handled as described in the [privacy policy](https://serverprism.com/privacy-policy).

## Money

Claude can quote and prepare an order, but it can not pay or accept the terms for you. Every order is confirmed and paid by you on a ServerPrism page in your browser, and a prepared order you do not confirm expires after 24 hours. Prices are the same as on the website, VAT included.

## Links

- Setup for other AI apps and the full tool list: https://serverprism.com/mcp
- Terms: https://serverprism.com/terms-of-service
- Support: https://serverprism.com/contact
