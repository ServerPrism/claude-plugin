---
description: Show the status of your ServerPrism AI agent boxes and the AI agent balance
argument-hint: "[box name or ID]"
---

Show me how my ServerPrism AI agent boxes are doing. $ARGUMENTS

Follow the manage-agent-boxes skill. Use list_servers and keep the servers with kind agent_box (or only the box I named). For each box: get_server for whether it is running, its template, web addresses and this month's usage, and, when it is running, run_agent_command with "agent status" for whether the agent runs and auto-restart is on. Then call get_agent_balance and show the balance, the cost per hour right now and the runway in plain words, with the top-up link.

If a box or agent is down, read get_console_output and say why in plain words. Do not start, stop or restart anything until I say yes.
