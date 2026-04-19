# In-Game Editor

History Stages features a comprehensive in-game suite for modpack creators, significantly enhancing the workflow for managing progression. This editor was introduced in version 3.x.x and received substantial enhancements in version 4.x.x, offering a robust and user-friendly experience across all supported Minecraft versions (1.19.2 - 1.21.1).

## Key Capabilities

The in-game editor provides a powerful set of tools to streamline stage management:

*   **Visual Management:** Create new stages, edit existing ones, duplicate stages for quick iteration, and delete unwanted stages—all directly within Minecraft, eliminating the need for manual JSON file editing.
*   **Searchable Registries:** Efficiently find and select items, recipes, entities, dimensions, tags, and mods using built-in search bars and filterable lists. This includes both registry browsing and direct player inventory selection.
*   **NBT Editor:** A dedicated visual editor for defining complex NBT (Named Binary Tag) criteria for item locking. This feature includes autocompletion and validation warnings to prevent errors.
*   **Validation & Overlap Warnings:** The editor actively warns you about potential overlaps between global and individual stages, helping to maintain logical consistency in your modpack's progression.
*   **Config Editor:** Access and modify all mod settings (from `historystages-common.toml` and `historystages-client.toml`) directly within the game, organized by categories with a reset-to-defaults option.

## How to Access

1.  Ensure you have **Permission Level 2 (OP)** on the server or in single-player.
2.  Open the editor via a dedicated button in the **Pause Menu** (available in v3.x.x+).
3.  Alternatively, use the `/history reload` command, which also reloads all configurations.

### New in v4.x.x

Version 4.x.x introduced several key improvements to the editor:

*   **Searchable Filter Bar:** Quickly find stages by name or ID.
*   **NBT Editor:** Enhanced visual NBT editor for item locking.
*   **Dedicated Exceptions Tab:** For managing mod-level item exclusions.
*   **Scrollable Tab Bar:** Improved navigation within the editor.
*   **Per-Stage Granular Toggles:** Fine-tune block breaking, item usage, and notification settings for individual stages.

## Multiplayer Synchronization

In multiplayer environments, changes made through the in-game editor are saved immediately and synchronized across all connected admins, ensuring that everyone is working with the latest and most consistent configuration.
