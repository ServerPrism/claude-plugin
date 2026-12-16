---
name: troubleshoot-game-server
description: Find out why a ServerPrism Minecraft or modpack server crashed or will not start by reading its console with the ServerPrism tools, recognise the common causes (client-only mods on a server, wrong Java version, out of memory, a broken level.dat, missing dependency mods), explain them in plain words and suggest a safe fix with a backup first. Use when the user says their server crashed, stopped, keeps restarting, is stuck starting, or shows an error.
---

# Troubleshoot a crashed ServerPrism server

Work from what the server printed, explain it in plain words, and make sure there is a backup before anything changes. Do not guess: if the log does not show the cause, say so.

## 1. Read the log

1. `list_servers` for the server ID (ask which server if there are several), then `get_server` for its state, game, version and memory use.
2. `get_console_output` with `lines` 100. The cause is usually in the last error block: look for `Exception`, `Error`, `Caused by`, `FATAL` and the mod or file named near it.
3. If the server is offline and the log is empty or old, offer to start it with `send_power_signal` `start` (after the user's yes), wait a minute, and read the console again.

## 2. Recognise the cause

| What the log shows | What it means | What to suggest |
|---|---|---|
| `Attempted to load class net/minecraft/client/...` or `for invalid dist DEDICATED_SERVER`, or a mod marked client-only / `environment: client` | A mod that only works in the game client (shaders, minimaps, menus, sound or zoom mods) is in the server's mods folder. | Move that mod's jar out of `mods/` with the Files tab in the ServerPrism dashboard. Players keep it in their own game. |
| `UnsupportedClassVersionError`, `class file version 65.0` (or 61.0, 69.0...), `requires Java 21`, `Unsupported Java Version` | The server runs on a different Java version than this Minecraft version or mod loader needs (Minecraft 1.20.5 and newer need Java 21, 1.18 to 1.20.4 need Java 17, older packs often need Java 8). | Pick the matching Java version under Startup in the ServerPrism dashboard. It is used from the next start. |
| `java.lang.OutOfMemoryError`, `Java heap space`, `GC overhead limit exceeded`, or the server stops with no error while memory in `get_server` was at its limit | The server ran out of memory. Big modpacks and large view distances need more. | Lower the view distance, remove heavy mods, or move to a bigger plan. Compare with the pack's RAM advice from `recommend_size`; say plainly when the plan is too small. |
| `Failed to load level.dat`, `Exception reading level.dat`, `EOFException` or `ZipException` near `level.dat` | The world's main file was damaged, often by a crash or a forced stop while saving. | Do not delete the world. `level.dat_old` in the world folder is the previous copy and can replace `level.dat`; or restore the newest backup from before the problem (`list_backups`). |
| `Missing or unsupported mandatory dependencies`, `requires mod X`, `Incompatible mods found`, `Mod X requires version Y of Z` | A mod needs another mod (a library such as Architectury, Cloth Config or Fabric API) that is missing or the wrong version. | Add the named dependency in the version the log asks for, or remove the mod that needs it. Match the loader and Minecraft version. |

Other causes you may see: the EULA not accepted, a port already in use, a plugin built for another server version, a world from a newer Minecraft version (never downgrade a world). Explain those the same way.

## 3. Back up before any fix

Before the user changes mods, Java, files or the world, suggest `create_backup` with a clear `name` (for example "before-removing-minimap"). It runs in the background: check `list_backups` until it is `completed`. A backup uses one of the account's backup slots; if they are full, say so and let the user choose which backup to delete in the dashboard.

## 4. Fix and check

- Tell the user exactly what to change and where. Most fixes (removing a jar, editing a file, picking a Java version) are done in the ServerPrism dashboard; the tools here can read, back up, send console lines and start or restart.
- Restarting disconnects everyone online. Check `get_server` first and get the user's yes before `send_power_signal` `restart`.
- After the change, start the server, read `get_console_output` again and confirm it reached `Done` (or the game's own "ready" line). If a new error appears, go back to step 2.

## 5. Support only when the user wants it

If the cause is unclear or the fix needs our team, offer to open a ticket. Only call `open_ticket` when the user says yes. Include the `server_id`, what the log showed (the key error lines, not the whole log) and what was already tried. Use `list_tickets` and `get_ticket` to follow up.
