# Getting Started

History Stages is designed to give modpack creators full control over game progression. It bridges the gap between simple item locking and complex story-driven progression systems.

## Installation

To use History Stages, ensure you have the necessary dependencies:

*   **Required:** [Lootr](https://modrinth.com/mod/lootr) (Essential for correct handling of chest contents in multiplayer environments).
*   **Recommended:** [JEI](https://www.curseforge.com/minecraft/mc-mods/jei) or [EMI](https://modrinth.com/mod/emi) for visual recipe overlays, and [Jade](https://modrinth.com/mod/jade) for enhanced in-game tooltips on locked content.

## Creating Your First Stage

Stages can be defined in two primary ways:

1.  **In-Game Editor (Recommended):** This is the most user-friendly method. Access the editor via the pause menu or by using the `/history reload` command. The editor provides searchable lists for items, recipes, entities, and dimensions, and includes a visual NBT editor for advanced item locking.
2.  **Manual JSON Configuration:** For those who prefer file-based management, create `.json` files in the following directories after running the game once:
    *   **Global Stages:** `config/historystages/global/` (unlocks for all players).
    *   **Individual Stages:** `config/historystages/individual/` (per-player progression).

### Example Stage Configuration (JSON)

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
The mod intentionally ships **without default crafting recipes** for the Research Pedestal or Scrolls. Modpack creators are expected to define how players acquire these items, integrating them into their pack's unique progression.
