# Research System

History Stages moves progression beyond simple menus, offering a tangible in-world research experience.

## The Research Pedestal

The Research Pedestal is the central block for stage progression:

*   **Activation:** Requires a **Research Scroll** to initiate the research process.
*   **Visual Feedback:** Emits light (level 13) while actively researching, providing a clear visual cue.
*   **Progress Persistence:** Research progress is saved directly to the scroll item's NBT data, allowing players to pause and resume research at any time.

## Research Scrolls

| Scroll Type | Description |
| :--- | :--- |
| **Stage Scroll** | Tied to a specific stage ID (e.g., "bronze_age"). Unlocks that stage upon completion of research. |
| **Individual Scroll** | UUID-bound to a specific player. Only the owner can research it, enabling personal progression paths. | 
| **Creative Scroll** | A special scroll that, when researched, instantly unlocks all available stages. | 

## Obtaining Scrolls

History Stages intentionally ships **without default crafting recipes** for the Research Pedestal or Scrolls. Modpack creators are expected to define how players acquire these items, integrating them into their pack's unique progression:

*   **FTB Quests:** Distribute scrolls as rewards for completing questlines.
*   **Loot Tables:** Add scrolls as rare drops from mobs or as treasure in dungeon chests.
*   **Custom Recipes:** Utilize KubeJS, CraftTweaker, or datapacks to create custom crafting recipes.
*   **Admin Commands:** `/give @s historystages:research_scroll{StageResearch:"your_stage_id"}`
