---
name: manage-game-servers
description: Check, control and troubleshoot the user's ServerPrism game servers (status, start, stop, restart, console, backups, support tickets) with the ServerPrism tools. Use when the user asks whether their server is up, wants to restart it, run a console command, make or list backups, or fix a server that does not start or that players can not join.
---

# Manage and troubleshoot ServerPrism servers

## Find the server

Call `list_servers` to get the server IDs; `kind` says `game_server` or `agent_box` (for agent boxes, use the manage-agent-boxes skill). If the user has several servers and did not say which one, ask. `get_server` shows whether it is running, its address, memory and setup progress.

## Before changing anything

- Stop, restart and kill disconnect every player. Check `get_server` first, tell the user how many players are online if that is shown, and only send `send_power_signal` after the user confirms.
- Suggest `create_backup` before risky changes (new mods, version changes, world edits).
- Console commands run as typed. Repeat back what you will send for anything that changes the world or kicks players.

## Troubleshooting checklist

1. **Server will not start, crashes or keeps stopping:** read `get_console_output`. Look for the last error lines: out of memory, a mod or plugin that fails to load, a wrong Java version, an unaccepted EULA. Explain the cause in plain words and suggest the fix; the troubleshoot-game-server skill has the common crashes and how to fix them safely.
2. **Players can not join:** check with `get_server` that it is running and note the address and port. Ask for the exact error the player sees. Version mismatches (client newer or older than the server) and modded clients missing mods are the most common causes.
3. **Lag:** check memory use in `get_server` and the console for "Can't keep up" warnings. A pack running at its memory limit needs a bigger plan; say so rather than guessing.
4. **Lost world or files:** use `list_backups` to see what can be restored and when it was made. Do not delete anything.

If the fix needs our team (billing, a move, anything the tools can not do), offer to open a ticket with `open_ticket`, include the server ID and a short summary, and only do it when the user agrees. `list_tickets`, `get_ticket` and `reply_to_ticket` follow up on existing tickets.
