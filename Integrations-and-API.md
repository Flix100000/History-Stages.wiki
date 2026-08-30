# Integrations & API

History Stages is designed to integrate with other popular Minecraft mods and provides an API for mod developers. This section covers compatibility and extensibility.

## Mod Integrations (For Modpack Developers)

History Stages integrates with several widely used Minecraft mods, enhancing the player experience and simplifying modpack creation.

| Mod | Integration Details |
| :--- | :--- |
| **JEI (Just Enough Items) / EMI (Everything Modded Items)** | History Stages integrates with these recipe viewers to provide visual feedback on locked content. Locked items are marked with a padlock icon in inventories and recipe displays. Locked recipes display a "Locked" overlay instead of being hidden, indicating content that is not yet accessible. Two optional common-config toggles, `hideLockedItemsInJei` and `hideLockedRecipesInJei`, fully remove locked items from the JEI ingredient panel and hide recipes whose output is locked, respectively. Research Booster blocks are registered as their own JEI/EMI recipe category so players can see which blocks accelerate research and by how much. The JEI and EMI integrations are at feature parity with one another. |
| **FTB Quests** | History Stages adds native "History Stage" task and reward types directly into the FTB Quests editor. Tasks and rewards select their target stage through a searchable stage picker screen, making it easy to find the right stage in large modpacks without knowing the exact ID. The quest book displays each stage's configured display name and per-stage icon. Tasks are event-driven and auto-complete when the corresponding stage is unlocked; a `negate` flag inverts the condition so the task completes when the stage is *locked* instead. Task progress resets automatically if the stage is relocked. Rewards can be configured to either unlock or relock stages. |
| **Jade** | This integration provides enhanced in-game tooltips. When players look at blocks, entities, armor stands, or item frames affected by History Stages, Jade displays information about the required stage. |
| **Lootr** | **Lootr is a required dependency** for History Stages. It ensures the correct handling of locked loot in multiplayer chests, preventing exploits and maintaining progression integrity. |
| **Spell Engine / Better Combat** | When either of these combat mods is present, items that are locked for a player are treated as inert — they deal no spell damage and cannot be used to initiate Better Combat attacks. This prevents players from gaining combat benefits from locked items through mod interactions that bypass the normal use-lock. |
| **Curios API** | When Curios is present, History Stages extends its item-locking checks to Curio slots, preventing players from equipping locked items into trinket, ring, belt, or other Curios-managed slots. *Forge / NeoForge only — Curios does not exist for Fabric.* |
| **Accessories** | When the Accessories mod is present, History Stages registers a `CanEquipCallback` analogous to the Curios integration. Locked items are refused at equip time in accessory slots, with the same actionbar feedback used elsewhere. Vanilla armor slots rendered through Accessories' wrapping container UI are also covered. |

## Developer API (For Mod Developers)

For mod developers seeking to extend or interact with History Stages programmatically, the mod exposes stage-change hooks. The exact entry point depends on the loader you target: Forge / NeoForge fire bus events, Fabric exposes Fabric `Event<>` listeners. Both surfaces emit the same set of changes and can be consumed by other mods or by any scripting framework that can register listeners.

> **Writing KubeJS or CraftTweaker scripts?** Since 6.0.0 both have a proper integration of their own — named events, stage queries, unlocking from a script — and you do not need the raw bus events on this page. Go to **→ [Scripting (KubeJS & CraftTweaker)](Scripting-with-KubeJS-and-CraftTweaker)**.

> **Since 6.0.0 there is much more than this.** On NeoForge, an addon can register new kinds of gated content, new requirements, new auto-triggers, its own per-stage settings and its own config section — each with a native tab in the in-game editor. The events below remain the right tool for simply *reacting* to a stage change. For everything else, start at **→ [Addon Development](Addon-Development)**.

### Forge Events

**The class moved in 6.0.0.** Use the path that matches the version you target:

| Version | Class |
| :--- | :--- |
| **6.0.0+ (NeoForge)** | `net.bananemdnsa.historystages.api.stage.StageEvent` |
| **5.6.x and Forge 1.20** | `net.bananemdnsa.historystages.events.StageEvent` |

Nothing else changed: the same four variants and the same accessors exist on both.

History Stages dispatches four events:

*   **`StageEvent.Unlocked`:** fired after a global stage is unlocked, regardless of how it happened (admin command, Research Pedestal, FTB Quests reward, or another mod's API call).
*   **`StageEvent.Locked`:** fired after a global stage is relocked.
*   **`StageEvent.IndividualUnlocked`:** fired after a stage is unlocked for one player.
*   **`StageEvent.IndividualLocked`:** fired after a stage is relocked for one player.

All four provide:
*   `getStageId()`: the unique string ID of the stage.
*   `getDisplayName()`: the human-readable display name of the stage.

The two individual variants additionally provide:
*   `getPlayerUUID()`: the player the change applies to.

Every way a stage can change posts the matching event — the editor, the Research Pedestal, admin commands, FTB Quests rewards, auto-triggers, and another mod calling the API. The posting itself happens at several call sites rather than one, so a listener should treat the event as the contract and not assume a single code path behind it.

> **Note:** One exception, and it only exists in creative. The Research Pedestal's creative scroll unlocks every stage at once by writing them directly, and fires no events at all. A listener that mirrors stage state will not see it. No player reaches that path in a normal pack.

### Fabric Events

On Fabric, the same set of changes is exposed via Fabric `Event<>` listeners under `net.bananemdnsa.historystages.api.StageEvents`. Register a listener in your mod initializer:

```java
import net.bananemdnsa.historystages.api.StageEvents;

StageEvents.UNLOCKED.register((stageId, displayName) ->
        System.out.println("History Stages: Stage Unlocked: " + stageId));

StageEvents.LOCKED.register((stageId, displayName) -> { /* ... */ });

StageEvents.INDIVIDUAL_UNLOCKED.register((stageId, displayName, playerUuid) -> { /* ... */ });
StageEvents.INDIVIDUAL_LOCKED.register((stageId, displayName, playerUuid) -> { /* ... */ });
```

All four events fire from a single central code path, so listeners run regardless of how the change was triggered (admin command, Research Pedestal, FTB Quests reward, or another mod's API call).

### KubeJS Example (before 6.0.0)

**This is the old way.** From 6.0.0 on, use `HistoryStagesEvents.unlocked(event => …)` — see [Scripting (KubeJS & CraftTweaker)](Scripting-with-KubeJS-and-CraftTweaker). It is kept here because packs written this way keep working, and because it is still the only option on 5.6.x and Forge 1.20.

The event class is named as a string, so nothing warns you when it is wrong — pick the line that matches your version.

On **6.0.0+ (NeoForge)**:

```javascript
ForgeEvents.onEvent(
  'net.bananemdnsa.historystages.api.stage.StageEvent$Unlocked',
  event => {
    console.log('History Stages: Stage Unlocked: ' + event.getStageId());
    // Custom logic can be added here, e.g., trigger other events or send messages.
  }
);
```

On **5.6.x and Forge 1.20**:

```javascript
ForgeEvents.onEvent(
  'net.bananemdnsa.historystages.events.StageEvent$Unlocked',
  event => {
    console.log('History Stages: Stage Unlocked: ' + event.getStageId());
  }
);
```
