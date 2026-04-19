# History Stages: Comprehensive Documentation

**History Stages** is a powerful progression and gatekeeping mod for Minecraft 1.20.1 (Forge), designed to empower modpack creators with unparalleled control over player progression. It enables the implementation of a global "Era" system and highly customizable per-player progression by locking various game elements behind custom research stages.

## Key Features

History Stages offers a robust set of features to build immersive and challenging progression systems:

| Feature | Description | Target Audience |
| :--- | :--- | :--- |
| **Dual Progression Modes** | Supports both **Global Stages** (server-wide unlocks for all players) and **Individual Stages** (UUID-based per-player progression). This allows for collaborative and personal quest lines within the same modpack. | Modpack Developers |
| **Deep Content Gating** | Lock a wide array of game content including items, recipes, item tags, entire mod IDs, dimensions, mob spawning/attacking, loot tables, block GUIs, enchantments, and armor stands/item frames. | Modpack Developers |
| **In-Game Editor** | A comprehensive graphical user interface for creating, editing, duplicating, and deleting stages directly within Minecraft, eliminating the need for manual JSON file editing. | Modpack Developers |
| **Immersive Research System** | Players unlock stages by physically interacting with **Research Pedestals** using **Research Scrolls**, providing a tangible, in-world progression ritual. | Modpack Developers |
| **Extensive Mod Integrations** | Seamlessly integrates with popular mods like JEI/EMI (recipe overlays), Jade (in-game tooltips), and FTB Quests (custom task and reward types). | Modpack Developers |
| **NBT-Specific Locking** | Granular control over item locking by specifying exact NBT (Named Binary Tag) criteria, useful for enchanted books or complex mod items. | Modpack Developers |
| **Developer API & Events** | Provides Forge events for KubeJS, CraftTweaker, and other mod integrations, allowing for custom scripting and advanced mod interactions. | Mod Developers |

---

## For Modpack Developers

This section provides detailed information for modpack creators looking to integrate and configure History Stages into their packs.

### 1. Getting Started

History Stages is built to be the backbone of a modpack's progression. To begin, ensure you have the necessary dependencies:

*   **Required:** [Lootr](https://modrinth.com/mod/lootr) (Essential for correct handling of chest contents in multiplayer environments).
*   **Recommended:** [JEI](https://www.curseforge.com/minecraft/mc-mods/jei) or [EMI](https://modrinth.com/mod/emi) for visual recipe overlays, and [Jade](https://modrinth.com/mod/jade) for enhanced in-game tooltips on locked content.

#### Creating Your First Stage

Stages can be defined in two primary ways:

1.  **In-Game Editor (Recommended):** This is the most user-friendly method. Access the editor via the pause menu or by using the `/history reload` command. The editor provides searchable lists for items, recipes, entities, and dimensions, and includes a visual NBT editor for advanced item locking.
2.  **Manual JSON Configuration:** For those who prefer file-based management, create `.json` files in the following directories after running the game once:
    *   **Global Stages:** `config/historystages/global/` (unlocks for all players).
    *   **Individual Stages:** `config/historystages/individual/` (per-player progression).

#### Example Stage Configuration (JSON)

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

### 2. Stage Configuration Fields

Each stage is defined by a JSON file with various fields to control its behavior and locked content:

| Field | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `display_name` | String | Human-readable name shown in messages, tooltips, and toasts. | `"Stone Age"` |
| `research_time` | Integer | Duration in seconds for research at the pedestal. If omitted or `0`, falls back to the global default. | `120` |
| `items` | List of Strings/Objects | Item IDs or objects with `id` and `nbt` criteria to lock. | `["minecraft:iron_ingot"]` |
| `tags` | List of Strings | Item tags (e.g., `forge:ores/iron`) to lock. | `["forge:ores/iron"]` |
| `mods` | List of Strings | Mod IDs to lock all items from. | `["mekanism"]` |
| `mod_exceptions` | List of Strings/Objects | Specific items (with full NBT support) to exclude from mod-level locking. | `["mekanism:configurator"]` |
| `recipes` | List of Strings | Recipe IDs to show with a "Locked" overlay in JEI/EMI. | `["minecraft:iron_pickaxe"]` |
| `dimensions` | List of Strings | Dimension IDs (e.g., `minecraft:the_nether`) to block access to. | `["minecraft:the_nether"]` |
| `entities` | Object | Contains two optional sub-lists: `attacklock` and `spawnlock`. | (see below) |

#### NBT-Specific Item Locking

Achieve granular control by locking items based on their NBT data. This is particularly useful for enchanted books, potions, or custom mod items.

```json
{
  "items": [
    {
      "id": "minecraft:enchanted_book",
      "nbt": {
        "StoredEnchantments": [
          {"id": "minecraft:sharpness", "lvl": "1-4"}
        ]
      }
    }
  ]
}
```

#### Entity Control

Entities can be restricted in two ways:

*   **`attacklock`:** Prevents players from damaging specific mobs. Example: `"attacklock": ["minecraft:zombie"]`
*   **`spawnlock`:** Prevents entities from spawning entirely (includes spawners and commands). Spawnlocked mobs are automatically attacklocked. Example: `"spawnlock": ["minecraft:skeleton"]`

### 3. In-Game Editor

Introduced in version 3.x.x and significantly enhanced in 4.x.x, the in-game editor is the recommended tool for managing your stages.

*   **Features:** Create, edit, duplicate, and delete stages. Searchable lists for items, recipes, entities, dimensions, tags, and mods. Visual NBT editor with autocompletion and validation warnings. Dedicated Exceptions tab for mod-level item exclusions.
*   **Accessibility:** Accessible via a button in the pause menu (requires OP) or through the `/history reload` command.
*   **Multiplayer Support:** Changes are saved immediately and synchronized across admins in a multiplayer environment, ensuring consistent configurations.

### 4. Research System

History Stages moves progression beyond simple menus, offering a tangible in-world research experience.

#### The Research Pedestal

The Research Pedestal is the central block for stage progression:

*   **Activation:** Requires a **Research Scroll** to initiate the research process.
*   **Visual Feedback:** Emits light (level 13) while actively researching, providing a clear visual cue.
*   **Progress Persistence:** Research progress is saved directly to the scroll item's NBT data, allowing players to pause and resume research at any time.

#### Research Scrolls

| Scroll Type | Description |
| :--- | :--- |
| **Stage Scroll** | Tied to a specific stage ID (e.g., "bronze_age"). Unlocks that stage upon completion of research. |
| **Individual Scroll** | UUID-bound to a specific player. Only the owner can research it, enabling personal progression paths. | 
| **Creative Scroll** | A special scroll that, when researched, instantly unlocks all available stages. | 

#### Obtaining Scrolls

History Stages intentionally ships **without default crafting recipes** for the Research Pedestal or Scrolls. Modpack creators are expected to define how players acquire these items, integrating them into their pack's unique progression:

*   **FTB Quests:** Distribute scrolls as rewards for completing questlines.
*   **Loot Tables:** Add scrolls as rare drops from mobs or as treasure in dungeon chests.
*   **Custom Recipes:** Utilize KubeJS, CraftTweaker, or datapacks to create custom crafting recipes.
*   **Admin Commands:** `/give @s historystages:research_scroll{StageResearch:"your_stage_id"}`

### 5. Configuration (TOML)

Beyond the JSON stage definitions, global mod behavior is controlled via two TOML configuration files located in the `/config` directory. These can also be managed via the in-game config editor (v4.x.x+).

#### `historystages-common.toml` (Server-Side)

These settings govern server-side game logic and global behaviors:

| Setting | Default | Description |
| :--- | :--- | :--- |
| `lockMobLoot` | `true` | Removes locked items from mob drops. |
| `lockBlockBreaking` | `true` | Makes locked blocks significantly harder to break. |
| `lockedBlockBreakSpeedMultiplier` | `0.05` | Multiplier for locked block break speed (e.g., `0.05` makes it 20x slower). |
| `lockItemUsage` | `true` | Prevents players from using (eating, equipping, attacking with) locked items. |
| `lockBlockGUI` | `true` | Prevents opening GUIs (chests, furnaces, etc.) of locked blocks. |
| `researchTimeInSeconds` | `20` | Default research duration in seconds for stages, if not specified in their JSON. |
| `useToasts` | `true` | Enables advancement-style popup notifications when stages are unlocked. |
| `useReplacements` | `false` | If `true`, locked items in chests are replaced instead of removed. |
| `replacementItems` | `[]` | List of item IDs to use as replacements for locked loot. |

#### `historystages-client.toml` (Per-Player)

These settings control client-side display and feedback for individual players:

*   **`hideInJei`:** If `true`, locked items are completely hidden in JEI/EMI. If `false`, they are shown with a lock overlay.
*   **`showTooltips`:** Controls whether information tooltips are displayed on locked items.
*   **`showLockIcons`:** Displays a padlock icon overlay on locked items in inventories and JEI (auto-disabled with EMI).
*   **`jadeShowInfo`:** Controls the display of History Stages information within Jade tooltips.
*   **Feedback:** Configurable actionbar and chat messages for when players attempt to access locked content.

### 6. Admin Commands

All administrative commands require **Permission Level 2 (OP)** and begin with `/history`.

#### Global Stage Commands (Server-Wide)

| Command | Action |
| :--- | :--- |
| `/history global unlock <stage_id>` | Unlocks a specific global stage. Use `*` to unlock all global stages. |
| `/history global lock <stage_id>` | Relocks a specific global stage. Use `*` to relock all global stages. |
| `/history global list` | Displays a list of all registered global stages. |
| `/history global info <stage_id>` | Shows detailed configuration for a specific global stage. |

#### Individual Stage Commands (Per-Player)

| Command | Action |
| :--- | :--- |
| `/history individual unlock <player> <stage_id>` | Unlocks a stage for a specific player (supports `@a`, `@p`, etc.). |
| `/history individual lock <player> <stage_id>` | Relocks a stage for a specific player. |
| `/history individual list <player>` | Lists all stages currently unlocked by a specific player. |

#### Utility Commands

*   `/history reload`: This command is **mandatory** after making manual changes to JSON stage files or TOML configuration files. It reloads all configurations and synchronizes them with all connected clients.

### 7. Mod Integrations

History Stages is designed to work seamlessly with other popular Minecraft mods:

| Mod | Integration Details |
| :--- | :--- |
| **JEI / EMI** | Locked items are marked with a padlock icon. Locked recipes display a "Locked" overlay instead of being hidden, allowing players to see what's coming. |
| **FTB Quests** | Adds native "History Stage" task and reward types directly into the FTB Quests editor. Tasks are event-driven and auto-complete when the stage is unlocked. Rewards can unlock or lock stages. |
| **Jade** | Displays required stage information as a tooltip when looking at blocks, entities, armor stands, or item frames. |
| **Lootr** | **Required** for correct handling of locked loot in multiplayer chests, ensuring consistency and preventing exploits. |

---

## For Mod Developers

This section is for mod developers who wish to extend or interact with History Stages programmatically.

### 1. Developer API & Events

History Stages fires custom Forge events on the Forge event bus, allowing other mods or scripting frameworks (like KubeJS or CraftTweaker) to react to stage changes.

*   **`StageEvent.Unlocked`:** Fired after a stage is successfully unlocked. This event is triggered regardless of the unlock method (command, Research Pedestal, or FTB Quests reward).
*   **`StageEvent.Locked`:** Fired after a stage is relocked (via command or FTB Quests reward).

Both events provide `getStageId()` and `getDisplayName()` methods to retrieve information about the affected stage.

#### KubeJS Example

To listen for a stage unlock event in KubeJS:

```javascript
ForgeEvents.onEvent(
  'net.bananemdnsa.historystages.events.StageEvent$Unlocked',
  event => {
    console.log('History Stages: Stage Unlocked: ' + event.getStageId());
    // Add custom logic here, e.g., trigger other events, send messages, etc.
  }
);
```

---

## License & Authors

*   **License:** GNU General Public License version 3 (GPLv3)
*   **Authors:** Flix100000, PixlStudios

---

*This documentation compiles information from the project's GitHub repository, Issue #35, CurseForge, and Modrinth pages, providing a centralized and comprehensive resource for History Stages.*
