# In-Game Editor

History Stages features a comprehensive in-game suite for modpack creators, streamlining the management of progression. This editor was introduced in version 3.x.x and received substantial enhancements in version 4.x.x, offering functionality across all supported Minecraft versions (1.19.2 - 1.21.1).

## Key Capabilities

The in-game editor provides a powerful set of tools for stage management:

*   **Stage Management:** Create new stages, edit existing ones, duplicate stages for quick iteration, and delete stages directly within Minecraft.
*   **Searchable Registries:** Efficiently find and select items, recipes, entities, dimensions, and structures using built-in search bars and filterable lists. This includes both registry browsing and direct player inventory selection.
*   **Dependency Editor:** A visual editor for configuring stage prerequisites (Entity Kills, XP Levels, Statistics, Individual Stages) and grouping them.
*   **NBT Editor:** A dedicated visual editor for defining complex NBT (Named Binary Tag) criteria for item locking. This feature includes autocompletion and validation warnings.
*   **Validation & Overlap Warnings:** The editor identifies and warns about potential overlaps between global and individual stages, contributing to logical consistency in modpack progression. Dual-phase entries are marked with `[Dual]`.
*   **Config Editor:** Access and modify all mod settings (from `historystages-common.toml` and `historystages-client.toml`) directly within the game. Settings are organized by categories and include a reset-to-defaults option.

## Accessing the Editor

1.  Access to the editor requires **Permission Level 2 (OP)** on the server or in single-player.
2.  The editor is opened via a dedicated button in the **Pause Menu**.

### Version 4.x.x Enhancements

Version 4.x.x introduced several key improvements to the editor:

*   **Searchable Filter Bar:** Facilitates quick location of specific stages by name or ID.
*   **NBT Editor:** Enhanced visual NBT editor for item locking.
*   **Dedicated Exceptions Tab:** For managing mod-level item exclusions.
*   **Scrollable Tab Bar:** Improves navigation within the editor interface.
*   **Per-Stage Granular Toggles:** Allows fine-tuning of block breaking, item usage, and notification settings for individual stages.

## Multiplayer Synchronization

In multiplayer environments, changes made through the in-game editor are saved immediately and synchronized across all connected administrators, ensuring consistent configurations.
