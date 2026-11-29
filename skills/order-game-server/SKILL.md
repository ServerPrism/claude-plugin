---
name: order-game-server
description: Pick, price and order a ServerPrism game server or Minecraft modpack server with the ServerPrism tools, trial first when the user is unsure. Use when the user wants a new Minecraft, modpack or other game server, asks what one would cost, or wants to keep a free trial server.
---

# Order a ServerPrism game server

The ServerPrism tools find the right server software or modpack, size it, price it exactly and prepare an order. The user always confirms and pays in their own browser: the tools can not pay, and nothing is ordered until the user does that.

## 1. Understand what they want

Ask only for what is missing:

- What to play: vanilla Minecraft, Paper with plugins, Fabric, a modpack (ATM11, GTNH, Cobbleverse...), Bedrock, Java + Bedrock (crossplay), or another game.
- How many people play at the same time.
- Where the players are (country or region).
- Billing period if they care (monthly, quarterly, semiannual, yearly; longer is cheaper per month).

## 2. Match the software or modpack

Call `find_server_type` with the user's own words (for example "atm 11" or "gtnh"). If `ask_user` is true or `confidence` is `ambiguous`, show the matches and let the user pick. Use `list_versions` when the user wants a specific pack or Minecraft version; otherwise the recommended version is used.

## 3. Offer a free trial when they are unsure

If the user is not sure yet and the match says a trial is possible, offer the free 3-hour trial (no card, Minecraft Java, Bedrock and Crossplay). Use `start_trial` only after the user says yes, and pass on any `warning` it returns (for example a pack that needs more memory than the trial has). Follow it with `get_trial_status`. To keep a trial and its world, price and order it with its `trial_service_id`.

## 4. Size and location

Call `recommend_size` with the type and player count, and `list_locations` for the nearest location. Modpacks have RAM advice: do not pick a smaller size than advised unless the user insists, and say what the risk is.

## 5. Quote exactly

Call `quote_order`. Tell the user, in their currency:

- the first payment (with any running offer),
- what it renews at and how often,
- that VAT is included.

Never invent or round prices; only use the figures the tool returns. Ask for a clear yes before going on.

## 6. Prepare the order

After a clear yes, call `create_order` with a new random `idempotency_key` (reuse the same key only when retrying the same order). Give the user the `confirm_url`. Tell them that on that page they check the price, accept the terms, choose whether the server starts right away, and pay. The link is valid for 24 hours.

Do not say the order is placed or paid until `get_order` says so. When the user says they paid, follow the setup with `get_order` and give them the server address when it is `active`.

## Things to keep in mind

- If the tools answer that ordering through AI apps is not open for this account, point the user to https://serverprism.com to order there.
- Company orders: the user adds company details and VAT number in the ServerPrism dashboard (Account, Company details) before confirming; the invoice uses them.
- To drop a prepared order the user no longer wants, use `cancel_order`.
