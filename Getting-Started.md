# Getting Started with History Stages

History Stages is a versatile progression and gatekeeping mod designed for Minecraft modpack creators. It offers a powerful framework to guide players through custom eras and progression paths, supporting various Minecraft versions from **1.19.2 to 1.21.1** on both **Forge** and **NeoForge** platforms.

## Installation

To integrate History Stages into your modpack, ensure you have the following dependencies:

*   **Required:** [Lootr](https://modrinth.com/mod/lootr) (CurseForge: [Lootr](https://www.curseforge.com/minecraft/mc-mods/lootr)). Lootr is essential for ensuring correct handling of locked chest contents in multiplayer environments, preventing exploits and maintaining progression integrity.
*   **Recommended:**
    *   [JEI (Just Enough Items)](https://www.curseforge.com/minecraft/mc-mods/jei) or [EMI (Everything Modded Items)](https://modrinth.com/mod/emi) for visual recipe overlays. These mods allow players to see locked recipes with a clear "Locked" indicator instead of them being hidden entirely.
    *   [Jade](https://modrinth.com/mod/jade) (CurseForge: [Jade](https://www.curseforge.com/minecraft/mc-mods/jade)) for enhanced in-game tooltips. Jade displays required stage information directly when players look at locked blocks, entities, armor stands, or item frames.

## Creating Your First Stage

History Stages provides two primary methods for defining and managing stages, catering to different workflows:

1.  **In-Game Editor (Recommended for Modpack Creators):** This is the most user-friendly and efficient method. The editor allows you to create, modify, duplicate, and delete stages directly within Minecraft. It features searchable lists for items, recipes, entities, and dimensions, and includes a visual NBT editor for advanced item locking. Access the editor via a dedicated button in the pause menu (requires OP) or by using the `/history reload` command.
2.  **Manual JSON Configuration:** For those who prefer direct file manipulation or version control, stages can be defined using `.json` files. After running the game once with History Stages installed, the necessary directories will be created:
    *   **Global Stages:** Place `.json` files in `config/historystages/global/`. These stages, once unlocked, apply to all players on the server.
    *   **Individual Stages:** Place `.json` files in `config/historystages/individual/`. These stages track progression on a per-player basis, with UUID-based persistence.

### Example Stage Configuration (JSON)

Below is an example of a basic "Bronze Age" stage that locks iron-related content. This demonstrates the structure and common fields used in a stage definition:

```json
{
  "display_name": "Bronze Age",
  "research_time": 60,
  "items": ["minecraft:iron_ingot"],
  "tags": ["forge:ores/iron"],
  "recipes": ["minecraft:iron_pickaxe"]
}
```

Once this stage is loaded and active, players will be prevented from using or seeing iron ingots and crafting iron pickaxes (depending on your configuration settings) until the "Bronze Age" stage has been successfully unlocked.

## Important Note on Recipes

History Stages intentionally ships **without default crafting recipes** for the **Research Pedestal** or **Research Scrolls**. This design choice gives modpack creators complete freedom to integrate these crucial items into their pack's unique progression narrative. You are expected to define how players acquire these items using tools such as:

*   **KubeJS**
*   **CraftTweaker**
*   **Datapacks**
*   **FTB Quests rewards**
