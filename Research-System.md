# The Research System

Progression in History Stages is a tangible, in-world ritual rather than just a menu interaction.

## The Research Pedestal

The Research Pedestal is the focal point of your progression.
*   **Activation:** Requires a Research Scroll to begin.
*   **Visual Feedback:** Emits light (level 13) and shows progress in the GUI.
*   **Persistence:** Research progress is saved to the scroll's NBT, allowing players to pause and resume research.

## Research Scrolls

| Scroll Type | Description |
| :--- | :--- |
| **Stage Scroll** | Tied to a specific stage ID. Unlocks that stage upon completion. |
| **Individual Scroll** | UUID-bound to a specific player. Only the owner can research it. |
| **Creative Scroll** | A special scroll that unlocks all available stages. |

## Obtaining Scrolls

Creators can distribute scrolls through various means:
*   **FTB Quests:** As rewards for completing questlines.
*   **Loot Tables:** As rare finds in dungeons or mob drops.
*   **Commands:** `/give @s historystages:research_scroll{StageResearch:"stage_id"}`


