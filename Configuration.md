# Configuration (TOML)

Global mod behavior is controlled via two TOML files located in the `/config` directory. These can also be managed via the in-game config editor (v4.x.x+).

## Common Config (`historystages-common.toml`)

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

## Client Config (`historystages-client.toml`)

These settings control client-side display and feedback for individual players:

*   **`hideInJei`:** If `true`, locked items are completely hidden in JEI/EMI. If `false`, they are shown with a lock overlay.
*   **`showTooltips`:** Controls whether information tooltips are displayed on locked items.
*   **`showLockIcons`:** Displays a padlock icon overlay on locked items in inventories and JEI (auto-disabled with EMI).
*   **`jadeShowInfo`:** Controls the display of History Stages information within Jade tooltips.
*   **Feedback:** Configurable actionbar and chat messages for when players attempt to access locked content.

## Loot Replacement

You can configure the mod to replace locked items in chests with alternatives rather than just deleting them. This is managed via the `useReplacements` toggle and the `replacementItems` list in the common config.
