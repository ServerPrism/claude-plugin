---
name: manage-agent-boxes
description: Plan, check and run the user's ServerPrism AI agent boxes (always-on Linux boxes running Claude Code, Codex, OpenClaw or Hermes) with the ServerPrism tools: suggest a box, read the agent's logs, run the box's built-in agent commands or a shell line, restart the agent, and check the AI agent balance and runway. Use when the user wants an always-on AI agent, asks whether their agent is running, wants its logs, wants to restart it, or asks what it costs and how long the balance lasts.
---

# AI agent boxes on ServerPrism

An AI agent box is an always-on Linux box with one agent installed from a template: Claude Code, Codex, OpenClaw or Hermes. It runs while the user's computer is off. Boxes are paid from the prepaid AI agent balance: a running box costs a price per hour (with a monthly cap), and a stopped box only pays for its disk. Model usage (the user's own Claude, OpenAI or other AI account) is separate and not billed by ServerPrism.

## Plan a new box

1. Call `plan_server` with one short workload in the user's words, for example "Claude Code for my side project" or "OpenClaw for Discord". Leave out names, emails and API keys.
2. Tell the user what it suggests: the template, the size (memory and disk), the price per running hour, what a stopped box costs per month and the monthly cap, all in the currency the tool returns. Never invent or round prices. If `first_starter_offer` is set, mention it.
3. Agent boxes are ordered in the browser only. Give the user the `page_url` from `plan_server`: on that page they pick the box, top up the AI agent balance if needed and choose whether to deploy. Do not use `quote_order` or `create_order` for an agent box, and never say a box is ordered or paid. You can not pay for the user.
4. If `checkout_available` is false, say ordering this template is not open right now and point to https://serverprism.com/ai-agent-hosting.

## Find the box

Call `list_servers`; agent boxes have `kind` `agent_box`. If the user has several and did not say which, ask. `get_server` shows whether the box is running, its size, the installed template, its web addresses, whether auto-restart is on and this month's usage.

## Check on the agent

- `run_agent_command` with `agent status` says whether the agent is running and whether auto-restart is on. `template info` shows the setup notes of the installed agent (how to sign in, where its settings live), `template status` and `template list` show the template state. `help` lists the commands. The box must be running.
- `get_console_output` (up to 100 lines) is where the agent itself logs. Read it when the agent stopped, does not answer or keeps restarting, and explain the last errors in plain words.
- For a box that is offline, say so and offer to start it with `send_power_signal` `start`.

## Change things, with the user's yes first

- `agent restart` and `agent stop` (through `run_agent_command`) interrupt the agent and whatever it is doing. `send_power_signal` `stop`, `restart` or `kill` stop the whole box. Check `get_server` and `agent status` first, say what will be interrupted, and only send it after the user confirms. Never use `kill` unless a stop did not work.
- `send_console_command` runs one line as a shell command in the box's home folder (lines that are not built-ins). Show the user the exact line and wait for their yes before sending it. Then read what it printed with `get_console_output`. Avoid anything that deletes files, and suggest `create_backup` (it saves the home folder) before risky changes.
- Never put API keys, passwords or tokens in a shell line or the chat: they would end up in the box's console log. Let the user enter secrets themselves in the box's terminal in the ServerPrism dashboard, as the template notes describe.

## Balance and runway

`get_agent_balance` shows the balance per currency, what each box has cost this month against its cap, the cost per hour right now and how long the balance lasts at that rate. Give the runway in plain words ("about 12 days at the current rate") and the top-up link it returns. If the runway is short, say that stopping a box it does not need lowers the cost to disk only; do not stop anything without the user's yes.

## When to involve support

Only open a ticket with `open_ticket` when the user asks to contact ServerPrism support. Include the box's `server_id` and a short summary of what you found.
