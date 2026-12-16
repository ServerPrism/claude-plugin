---
description: List or create backups of a ServerPrism game server or AI agent box
argument-hint: "[server name or ID] [list | create <label>]"
---

Help me with backups of my ServerPrism server. $ARGUMENTS

Use list_servers to find the server I named (ask if I have several and did not say which). Then:

- To list (the default): call list_backups and show each backup's name, date, size and status, plus how many of the account's backup slots are used. Slots are shared by all servers on the account.
- To create: call create_backup with the label I gave, or a short dated label if I gave none. It runs in the background: check list_backups until the backup is completed and tell me when it is. If all slots are used, say so and let me choose in the dashboard which backup to delete. Do not delete anything yourself.

Restores are done in the ServerPrism dashboard under Backups; tell me where if I ask.
