# Stage Configuration

Stages are defined via JSON files. Each file represents a single era or progression milestone.

## Configuration Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `display_name` | String | The name shown in messages, tooltips, and toasts. |
| `research_time` | Integer | Duration in seconds for research at the pedestal. |
| `items` | List | Item IDs or NBT objects to lock. |
| `tags` | List | Item tags (e.g., `forge:ores/iron`) to lock. |
| `mods` | List | Mod IDs to lock entirely. |
| `mod_exceptions` | List | Specific items to exclude from mod-wide locking. |
| `recipes` | List | Recipe IDs to show with a "Locked" overlay. |
| `dimensions` | List | Dimension IDs to block access to. |
| `entities` | Object | Contains `attacklock` and `spawnlock` lists. |

## Advanced Locking Features

### NBT-Specific Locking
You can lock items based on exact NBT criteria, such as specific enchantments or potion effects.

```json
{
  "items": [
    {
      "id": "minecraft:enchanted_book",
      "nbt": {
        "StoredEnchantments": [{"id": "minecraft:sharpness", "lvl": "1-4"}]
      }
    }
  ]
}
```

### Entity Control
*   **Attacklock:** Prevents players from damaging specific mobs.
*   **Spawnlock:** Prevents entities from spawning entirely (includes spawners and commands). Spawnlocked mobs are automatically attacklocked.


