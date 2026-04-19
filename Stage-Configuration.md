# Stage Configuration

Each stage in History Stages is defined by a JSON file, allowing for granular control over progression elements. These files are typically located in `config/historystages/global/` for global stages and `config/historystages/individual/` for per-player stages.

## Configuration Fields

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

## Advanced Locking Features

### NBT-Specific Item Locking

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

### Entity Control

Entities can be restricted in two ways:

*   **`attacklock`:** Prevents players from damaging specific mobs. Example: `"attacklock": ["minecraft:zombie"]`
*   **`spawnlock`:** Prevents entities from spawning entirely (includes spawners and commands). Spawnlocked mobs are automatically attacklocked. Example: `"spawnlock": ["minecraft:skeleton"]`

Files starting with an underscore (`_`) are ignored and can be used as templates or for temporary storage.
