# Commands & Permissions

All administrative actions require **Permission Level 2 (OP)**.

## Global Commands (Server-Wide)

| Command | Action |
| :--- | :--- |
| `/history global unlock <id>` | Unlocks a stage for everyone. Use `*` for all. |
| `/history global lock <id>` | Relocks a stage for everyone. |
| `/history global list` | Displays all registered global stages. |
| `/history global info <id>` | Shows detailed configuration for a stage. |

## Individual Commands (Per-Player)

| Command | Action |
| :--- | :--- |
| `/history individual unlock <player> <id>` | Unlocks a stage for a specific player. |
| `/history individual lock <player> <id>` | Relocks a stage for a specific player. |
| `/history individual list <player>` | Lists all stages unlocked by a player. |

## Utility Commands

*   `/history reload`: Essential after manual JSON edits. It reloads all configurations and synchronizes them with all connected clients.


