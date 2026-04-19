# Configuration (TOML)

Global mod behavior is controlled via two TOML files located in the `/config` directory.

## Common Config (`historystages-common.toml`)

| Setting | Default | Description |
| :--- | :--- | :--- |
| `lockMobLoot` | `true` | Removes locked items from mob drops. |
| `lockBlockBreaking` | `true` | Makes locked blocks harder to break. |
| `breakSpeedMultiplier` | `0.05` | Speed multiplier for locked blocks (20x slower). |
| `lockItemUsage` | `true` | Prevents using/eating/equipping locked items. |
| `researchTimeDefault` | `20` | Fallback research time in seconds. |
| `useToasts` | `true` | Enables advancement-style unlock notifications. |

## Client Config (`historystages-client.toml`)

*   **Visuals:** Toggle lock icons in inventories and JEI/EMI.
*   **Tooltips:** Control whether required stage names are shown on locked items.
*   **Feedback:** Configure actionbar and chat message alerts for blocked actions.

## Loot Replacement

You can configure the mod to replace locked items in chests with alternatives rather than just deleting them. This is managed via the `useReplacements` toggle and the `replacementItems` list in the common config.


