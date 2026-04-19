# Research System

History Stages moves progression beyond simple menus, offering a tangible, in-world research experience that adds depth and immersion to your modpack. This system is fully functional across all supported Minecraft versions (1.19.2 - 1.21.1).

## The Research Pedestal

The Research Pedestal is the central block for stage progression. It serves as the player's interaction point for unlocking new eras and content.

*   **Activation:** Players initiate the research process by placing a **Research Scroll** into the pedestal.
*   **Visual Feedback:** While actively researching, the pedestal emits light (light level 13), providing a clear visual cue of ongoing progress. The progress is also visible in the pedestal's GUI.
*   **Progress Persistence:** Research progress is saved directly to the scroll item's NBT data. This allows players to pause research, remove the scroll, and resume later without losing any progress.

## Research Scrolls

Research Scrolls are the key to unlocking stages. History Stages offers different types of scrolls to cater to various progression designs:

| Scroll Type | Description |
| :--- | :--- |
| **Stage Scroll** | These scrolls are tied to a specific stage ID (e.g., `"bronze_age"`). Upon successful research, the corresponding stage is unlocked. |
| **Individual Scroll** | These scrolls are UUID-bound to a specific player. Only the owner of the scroll can research it in a pedestal, enabling personalized progression paths and story-driven experiences. |
| **Creative Scroll** | A special scroll that, when researched, instantly unlocks all available stages. This is primarily intended for testing or creative mode use. |

## Obtaining Scrolls

History Stages intentionally ships **without default crafting recipes** for the Research Pedestal or Research Scrolls. This design choice provides modpack creators with complete flexibility to integrate these crucial items into their pack's unique progression narrative. Modpack creators are expected to define how players acquire these items using various methods:

*   **FTB Quests:** Distribute scrolls as rewards for completing specific questlines, guiding players through your intended progression.
*   **Loot Tables:** Add scrolls as rare drops from mobs, or as valuable treasures found in dungeon chests or other structures, encouraging exploration.
*   **Custom Recipes:** Utilize scripting mods like [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs) or [CraftTweaker](https://www.curseforge.com/minecraft/mc-mods/crafttweaker), or even datapacks, to create custom crafting recipes that fit your modpack's theme.
*   **Admin Commands:** For administrative purposes or testing, scrolls can be given directly to players using the command:
    `/give @s historystages:research_scroll{StageResearch:"your_stage_id"}`
    (Replace `"your_stage_id"` with the actual ID of the stage you wish to link to the scroll, e.g., `"bronze_age"`).
