---
description: Start a free 3-hour ServerPrism Minecraft or modpack server, no card, and keep it and its world if you like it
argument-hint: "[what to play, e.g. ATM10 or Paper, and region]"
---

Start a free ServerPrism trial server for me. What I want: $ARGUMENTS

1. If I did not say what to play, ask (vanilla, Paper, Fabric, a modpack such as ATM10 or Cobbleverse, Bedrock or Java + Bedrock crossplay). Match it with find_server_type; if ask_user is true, let me pick. Use list_locations for the location nearest to me if I named a region.
2. Tell me what the trial is before starting it: free for 3 hours, no card, one per person every 7 days, the server is deleted 8 hours after the trial ends unless I keep it. Then call start_trial with the server_type.
3. Pass on any warning it returns in plain words, for example that the pack needs more memory than the trial has. If it answers trial_blocked, tell me the reason and when I can try again.
4. Follow the setup with get_trial_status and give me the address to join when it is ready.
5. Tell me once, without pushing, that I can keep the server and its world: quote_order with the trial_service_id shows the price, and after my yes, create_order with the trial_service_id gives me a link where I confirm and pay in my browser.
