"""# Commands & Permissions

All administrative commands require **Permission Level 2 (OP)** and begin with `/history`.

## Global Stage Commands (Server-Wide)

| Command | Action |
| :--- | :--- |
| `/history global unlock <stage_id>` | Unlocks a specific global stage. Use `*` to unlock all global stages. |
| `/history global lock <stage_id>` | Relocks a specific global stage. Use `*` to relock all global stages. |
| `/history global list` | Displays a list of all registered global stages. |
| `/history global info <stage_id>` | Shows detailed configuration for a specific global stage. |

## Individual Stage Commands (Per-Player)

| Command | Action |
| :--- | :--- |
| `/history individual unlock <player> <stage_id>` | Unlocks a stage for a specific player (supports `@a`, `@p`, etc.). |
| `/history individual lock <player> <stage_id>` | Relocks a stage for a specific player. |
| `/history individual list <player>` | Lists all stages currently unlocked by a specific player. |

## Utility Commands

*   `/history reload`: This command is **mandatory** after making manual changes to JSON stage files or TOML configuration files. It reloads all configurations and synchronizes them with all connected clients.
"""
