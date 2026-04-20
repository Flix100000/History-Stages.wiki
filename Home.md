# History Stages Wiki

**History Stages** is a progression and gatekeeping mod for Minecraft, supporting versions **1.19.2 through 1.21.1** on both Forge and NeoForge. It provides a framework for modpack creators to implement custom progression systems by locking game content behind research stages.

## Core Mechanics

The mod operates on two primary progression models:

*   **Global Stages:** Progression is shared across the entire server. When a stage is unlocked, its content becomes available to all players simultaneously.
*   **Individual Stages:** Progression is tracked per player using UUIDs. Each player must unlock stages independently.
*   **Dual-Phase Stages:** Items, tags, or mods that appear in both a global and an individual stage are automatically dual-phase locked. Phase 1 (global): the item is locked for everyone until all paired global stages are unlocked. Phase 2 (individual): once the global phase is complete, the item is locked per-player until that player unlocks their individual stage. Dual-phase entries are marked with `[Dual]` in the editor and shown with a dedicated lock icon in inventories.

These modes can be used simultaneously within the same modpack.

## Content Locking Capabilities

History Stages allows for the restriction of various game elements until specific stages are unlocked:

*   **Items & Blocks:** Prevent usage, equipping, or interaction.
*   **Recipes:** Display a "Locked" overlay in recipe viewers (JEI/EMI) instead of hiding them.
*   **Tags & Mods:** Lock entire item tags or all items from specific mod IDs.
*   **NBT Data:** Lock items based on specific NBT criteria (e.g., specific enchantments).
*   **Dimensions:** Restrict access to specific dimensions.
*   **Structures:** Prevent players from entering specific structures until the required stage is unlocked. Supports plain structure IDs (e.g. `minecraft:stronghold`) and structure tags via a `#` prefix (e.g. `#minecraft:village`). Optionally deals damage while inside a locked structure and blocks container/spawner interactions.
*   **Entities:** Prevent players from attacking specific mobs (`attacklock`) or prevent mobs from spawning entirely (`spawnlock`).
*   **Loot:** Remove or replace locked items in chest loot and mob drops.
*   **Block Interactions:** Prevent opening GUIs of locked blocks (e.g., chests, furnaces) and significantly reduce mining speed.

## Configuration and Management

Modpack creators can define stages and manage configurations through two methods:

1.  **In-Game Editor:** A graphical interface accessible via the pause menu (requires OP permissions) for creating and modifying stages without editing files directly.
2.  **JSON Configuration:** Manual editing of `.json` files located in the `config/historystages/global/` and `config/historystages/individual/` directories.

## License & Authors

*   **License:** GNU General Public License version 3 (GPLv3)
*   **Authors:** Flix100000, PixlStudios
