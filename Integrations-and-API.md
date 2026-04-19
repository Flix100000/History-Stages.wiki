# Integrations & API

History Stages is built to be the backbone of a modpack's progression, offering deep integration with other popular tools and providing a robust API for mod developers. This section covers compatibility and extensibility across all supported Minecraft versions (1.19.2 - 1.21.1).

## Mod Integrations (For Modpack Developers)

History Stages works seamlessly with several widely used Minecraft mods, enhancing the player experience and simplifying modpack creation.

| Mod | Integration Details |
| :--- | :--- |
| **JEI (Just Enough Items) / EMI (Everything Modded Items)** | History Stages integrates with these popular recipe viewers to provide clear visual feedback on locked content. Locked items are marked with a padlock icon in inventories and recipe displays. Crucially, locked recipes display a "Locked" overlay instead of being hidden entirely, allowing players to see what content awaits them. |
| **FTB Quests** | History Stages adds native "History Stage" task and reward types directly into the FTB Quests editor. This allows modpack creators to build progression directly into their questlines. Tasks are event-driven and auto-complete when the corresponding stage is unlocked. Rewards can be configured to either unlock or relock stages, offering dynamic quest progression. |
| **Jade** | This integration provides enhanced in-game tooltips. When players look at blocks, entities, armor stands, or item frames that are affected by History Stages, Jade will display information about the required stage, guiding players on how to unlock the content. |
| **Lootr** | **Lootr is a required dependency** for History Stages. It ensures the correct handling of locked loot in multiplayer chests. This prevents potential exploits and maintains the integrity of progression by ensuring that locked items are properly removed or replaced in loot containers. |

---

## Developer API (For Mod Developers)

For mod developers looking to extend or interact with History Stages programmatically, the mod fires custom Forge events on the Forge event bus. This allows other mods or scripting frameworks (such as KubeJS or CraftTweaker) to react to stage changes and implement custom logic.

### Forge Events

History Stages dispatches the following events:

*   **`StageEvent.Unlocked`:** This event is fired immediately after a stage is successfully unlocked. It is triggered regardless of the unlock method used (e.g., via admin command, Research Pedestal, or FTB Quests reward). Mod developers can listen for this event to trigger custom actions, such as sending messages, spawning effects, or enabling other mod features.
*   **`StageEvent.Locked`:** This event is fired after a stage is relocked. This typically occurs via admin commands or specific FTB Quests rewards. It allows for custom reactions when progression is reversed.

Both `StageEvent.Unlocked` and `StageEvent.Locked` provide convenient methods to retrieve information about the affected stage:
*   `getStageId()`: Returns the unique string ID of the stage.
*   `getDisplayName()`: Returns the human-readable display name of the stage.

### KubeJS Example

Here's an example of how a mod developer could listen for a stage unlock event using KubeJS:

```javascript
ForgeEvents.onEvent(
  'net.bananemdnsa.historystages.events.StageEvent$Unlocked',
  event => {
    console.log('History Stages: Stage Unlocked: ' + event.getStageId());
    // Example: Trigger a custom advancement, send a server-wide message, or activate another mod's feature.
    // let unlockedStageId = event.getStageId();
    // server.tell('A new era has begun: ' + event.getDisplayName());
  }
);
```

This example demonstrates how to log the unlocked stage's ID to the console. Mod developers can replace the `console.log` with any custom JavaScript logic to integrate History Stages events into their modpack's unique narrative or mechanics.
