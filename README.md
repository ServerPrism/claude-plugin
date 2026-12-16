# ServerPrism plugin

Start a free 3-hour Minecraft or modpack server in one prompt, no card, and keep it and its world if you like it. Then find, price and order game servers and always-on AI agent servers at [ServerPrism](https://serverprism.com) from Claude, and manage, back up and troubleshoot them.

The plugin connects Claude to the ServerPrism MCP server (`https://serverprism.com/api/mcp`) and adds four skills and five commands:

| Part | What it does |
|---|---|
| Skill `order-game-server` | Matches what you want to play (including modpacks such as ATM11 or GTNH) to a server, offers the free 3-hour trial first, sizes it, quotes the exact price and prepares an order you confirm and pay in your browser. Also keeps a trial server and its world. |
| Skill `manage-game-servers` | Status, start, stop, restart, console commands and output, backups and support tickets, with a checklist for servers that do not start, lag, or that players can not join. |
| Skill `troubleshoot-game-server` | Reads the console of a crashed server, recognises the common causes (client-only mods on a server, wrong Java version, out of memory, a damaged level.dat, missing dependency mods), explains them in plain words and suggests a backup before any fix. |
| Skill `manage-agent-boxes` | AI agent boxes: always-on Linux boxes running Claude Code, Codex, OpenClaw or Hermes. Suggests a box and links the browser checkout, shows the agent's status and logs, runs the box's built-in commands, restarts the agent after you confirm, and shows the AI agent balance and runway. |
| `/serverprism:trial` | Start a free trial server: `/serverprism:trial ATM10 in Europe` |
| `/serverprism:order` | Start an order: `/serverprism:order ATM11 for 4 friends in Europe` |
| `/serverprism:status` | Show your servers and whether they are up. |
| `/serverprism:backup` | List backups or make a new one: `/serverprism:backup my survival server create before-update` |
| `/serverprism:agent` | Status of your AI agent boxes and the AI agent balance. |

## Install

**Claude (web, desktop and Cowork):** open the [ServerPrism plugin in Claude's directory](https://claude.ai/plugins/id/07347258-363d-4249-a12b-0b8956011236%40anthropic-plugin-directory) and add it. Claude Code signed in to the same Claude account loads it too, as `serverprism@synced`.

**Claude Code from this repository:** in a session run

```
/plugin install serverprism --marketplace ServerPrism/claude-plugin
```

or from your shell

```
claude plugin marketplace add ServerPrism/claude-plugin
claude plugin install serverprism@serverprism
```

Commands are namespaced, for example `/serverprism:trial`.

## Sign-in and data

When you first use a ServerPrism tool, Claude opens a ServerPrism sign-in window (OAuth 2.1). You approve what the connection may do; you can disconnect it at any time under Account, API credentials, Connected AI apps. New customers can create an account in the same window.

The plugin itself runs nothing on your computer and sends nothing anywhere: it only contains instructions and the address of the ServerPrism MCP server. Requests go to serverprism.com only, under your account, and are handled as described in the [privacy policy](https://serverprism.com/privacy-policy).

## Money

Claude can quote and prepare an order, but it can not pay or accept the terms for you. Every order is confirmed and paid by you on a ServerPrism page in your browser, and a prepared order you do not confirm expires after 24 hours. Prices are the same as on the website, VAT included.

The free trial needs no card and costs nothing: one per person every 7 days, and the trial server is deleted 8 hours after it ends unless you keep it. AI agent boxes are ordered on the ServerPrism website and run on a prepaid AI agent balance; Claude can show the balance and runway but can not top it up.

## Links

- Setup for other AI apps and the full tool list: https://serverprism.com/mcp
- Terms: https://serverprism.com/terms-of-service
- Support: https://serverprism.com/contact
