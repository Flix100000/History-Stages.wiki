# Commands & Permissions

History Stages provides a set of administrative commands to manage stages, configurations, and player progression directly within the game. These commands are available across all supported Minecraft versions (1.19.2 - 1.21.1) and are primarily intended for server operators and modpack developers.

All administrative commands require **Permission Level 2 (OP)** and begin with the `/history` prefix.

## Global Stage Commands (Server-Wide)

These commands affect global stages, which apply to all players on the server.

| Command | Action | Details |
| :--- | :--- | :--- |
| `/history global unlock <stage_id>` | Unlocks a specific global stage. | Replace `<stage_id>` with the ID of the stage to unlock (e.g., `bronze_age`). Use `*` to unlock all currently defined global stages. |
| `/history global lock <stage_id>` | Relocks a specific global stage. | Replace `<stage_id>` with the ID of the stage to relock. Use `*` to relock all global stages, effectively resetting server-wide progression. |
| `/history global list` | Displays a list of all registered global stages. | Shows the `stage_id` and `display_name` for each global stage, useful for quick reference. |
| `/history global info <stage_id>` | Shows detailed configuration for a specific global stage. | Provides a comprehensive overview of the locked items, recipes, dimensions, entities, and other settings for the specified stage. |

## Individual Stage Commands (Per-Player)

These commands manage individual (per-player) stages, allowing for personalized progression paths.

| Command | Action | Details |
| :--- | :--- | :--- |
| `/history individual unlock <player> <stage_id>` | Unlocks a stage for a specific player. | Replace `<player>` with the target player's username or a selector (e.g., `@a`, `@p`). Replace `<stage_id>` with the ID of the stage to unlock for that player. |
| `/history individual lock <player> <stage_id>` | Relocks a stage for a specific player. | Replace `<player>` and `<stage_id>` as above. This can be used to reset a player's individual progression for a specific stage. |
| `/history individual list <player>` | Lists all stages currently unlocked by a specific player. | Replace `<player>` with the target player's username. Provides an overview of their personal progression. |

## Utility Commands

| Command | Action | Details |
| :--- | :--- | :--- |
| `/history reload` | Reloads all configurations and synchronizes data. | This command is **mandatory** after making any manual changes to JSON stage files (in `config/historystages/global/` or `individual/`) or TOML configuration files (e.g., `historystages-common.toml`). It ensures that all connected clients receive the updated configurations. |
