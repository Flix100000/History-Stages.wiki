# Integrations & API

History Stages is built to be the backbone of a modpack's progression, offering deep integration with other popular tools.

## Mod Integrations

| Mod | Integration Details |
| :--- | :--- |
| **JEI / EMI** | Locked items are marked with a padlock icon. Locked recipes show a "Locked" overlay instead of being hidden. |
| **FTB Quests** | Adds native "History Stage" task and reward types. Tasks are event-driven and auto-complete upon unlocking. |
| **Jade** | Displays required stage information as a tooltip when looking at blocks, entities, or items. |
| **Lootr** | Required for handling locked loot in multiplayer chests. |

## Developer API

For developers using KubeJS or CraftTweaker, History Stages fires events on the Forge event bus:

*   `StageEvent.Unlocked`: Triggered when a stage is unlocked via any method.
*   `StageEvent.Locked`: Triggered when a stage is relocked.

### KubeJS Example

```javascript
ForgeEvents.onEvent(
  'net.bananemdnsa.historystages.events.StageEvent$Unlocked',
  event => {
    console.log('Stage Unlocked: ' + event.getStageId());
  }
);
```


