# Bartender4 Agent Instructions

Target environment: **WoW Forever (`1.60.1` build `71619`, TOC `16001`)**, Midnight-compatible secret-values / secure action-bar APIs.

## Constraints
- **Sync to client**: After editing files in `Bartender4/`, always run `/mnt/ssd_2/projects/wowPitBull/sync_bartender4.sh` (validates Lua syntax via `luajit -bl` and syncs to WoW `_forever_/Interface/AddOns/Bartender4`).
- **SavedVariables**: Never modify WoW `SavedVariables` while `Wow.exe` is running.
- **External libs**: `Bartender4/libs/` external libraries (Ace3, LibActionButton-1.0, etc.) are `.gitignore`d; only `LibDataBroker-1.1.lua` and `SimpleSticky.lua` are tracked in git.
- **Standards**: Follow Blizzard Midnight Secret Values & Combat Lockdown / Taint rules (see shared reference in `../PitBull4/Docs/STANDARDS.md`).
