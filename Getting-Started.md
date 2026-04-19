# Getting Started with History Stages

History Stages is designed to give modpack creators full control over game progression. It bridges the gap between simple item locking and complex story-driven progression systems.

## Installation

To use History Stages, ensure you have the following dependencies:
*   **Required:** [Lootr](https://modrinth.com/mod/lootr) (Essential for multiplayer chest content handling).
*   **Recommended:** [JEI](https://www.curseforge.com/minecraft/mc-mods/jei) or [EMI](https://modrinth.com/mod/emi) for recipe overlays, and [Jade](https://modrinth.com/mod/jade) for in-game tooltips.

## Creating Your First Stage

There are two primary ways to define stages:

1.  **In-Game Editor (Recommended):** Accessible via the pause menu or `/history reload`. This tool allows you to pick items and entities directly from the game world or registries.
2.  **Manual JSON Configuration:** Create `.json` files in the following directories:
    *   Global Stages: `config/historystages/global/`
    *   Individual Stages: `config/historystages/individual/`

### Example Configuration

A basic "Bronze Age" stage that locks iron-related content:

```json
{
  "display_name": "Bronze Age",
  "research_time": 60,
  "items": ["minecraft:iron_ingot"],
  "tags": ["forge:ores/iron"],
  "recipes": ["minecraft:iron_pickaxe"]
}
```

## Important Note on Recipes
The mod intentionally ships **without default crafting recipes** for the Research Pedestal or Scrolls. Modpack creators must add these via KubeJS, CraftTweaker, or Datapacks to integrate them into their specific progression flow.


