# Integrations & API

History Stages is built to be the backbone of a modpack's progression, offering deep integration with other popular tools.

## Mod Integrations

| Mod | Integration Details |
| :--- | :--- |
| **JEI / EMI** | Locked items are marked with a padlock icon. Locked recipes show a "Locked" overlay instead of being hidden, allowing players to see what's coming. |
| **FTB Quests** | Adds native "History Stage" task and reward types directly into the FTB Quests editor. Tasks are event-driven and auto-complete when the stage is unlocked. Rewards can unlock or lock stages. |
| **Jade** | Displays required stage information as a tooltip when looking at blocks, entities, armor stands, or item frames. |
| **Lootr** | **Required** for correct handling of locked loot in multiplayer chests, ensuring consistency and preventing exploits. |

## Developer API

For developers using KubeJS or CraftTweaker, History Stages fires custom Forge events on the Forge event bus, allowing other mods or scripting frameworks to react to stage changes.

*   **`StageEvent.Unlocked`:** Fired after a stage is successfully unlocked. This event is triggered regardless of the unlock method (command, Research Pedestal, or FTB Quests reward).
*   **`StageEvent.Locked`:** Fired after a stage is relocked (via command or FTB Quests reward).

Both events provide `getStageId()` and `getDisplayName()` methods to retrieve information about the affected stage.

### KubeJS Example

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
