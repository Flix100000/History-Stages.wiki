# Global vs Individual Stages

History Stages has two progression models: **Global** (server-wide) and **Individual** (per-player). Both can run side by side in the same modpack, but they lock different things and behave differently for the player. This page is about that behaviour.

## What can each one lock?

Not every lock type works in both modes. Pick the wrong stage type and your lock is silently ignored. You will only see it in the debug log.

| Lock type | Global | Individual |
|---|:---:|:---:|
| Items / Blocks (use, attack, equip, pickup, place, break, gui) | yes | yes |
| Fluids (what a bucket or tank is carrying) | yes | yes |
| Tags | yes | yes |
| Mods (incl. `mod_exceptions`) | yes | yes |
| NBT items | yes | yes |
| Dimensions | yes | yes |
| Structures | yes | yes |
| Structure generation caps (`block_generation`) | yes | no |
| Biomes | yes | yes |
| Zones (areas you draw yourself) | yes | yes, except "no mob spawns" |
| Entities, `attacklock` (player cannot attack the mob) | yes | yes |
| Entities, `interactionlock` (breed/mount/trade/leash/etc.) | yes | yes |
| Entities, `spawnlock` (mob does not spawn at all) | yes | no |
| Merchant offers (`trades` → `offers`) | yes | yes |
| Merchant professions and levels (`trades` → `professions`, `levels`) | yes | yes |
| Recipes (lock specific recipe IDs) | yes | yes, at four stations |
| Loot tables (replace/remove in chests and drops) | yes | yes |
| Enchantments | yes | yes |
| `lose_on_death` | no | yes |

`spawnlock` is missing from the Individual column because it is a world-global mechanic: a mob spawn does not know who it is appearing for, and an individual lock needs a concrete player ("this player just tried to use this item"). A zone's **no mob spawns** switch is the same question in a different place, and is likewise global-only; everything else a zone does has a player standing in it and works in both.

Fluids work in both, because a fluid is only ever asked about with a player at hand. The one place that breaks down is the recipe side of a fluid lock on an individual stage: it only reaches the stations that know who is crafting, exactly as `recipes` does — see below. Furnaces, hoppers, autocrafters and most modded machines answer globally or not at all, and the mod writes a warning into the log when an individual stage asks for something they cannot answer.

`recipes` used to sit next to it for the same reason, and since 6.0 it no longer does — but only halfway. The recipe lookup itself still carries no player; what changed is that four stations tell it who is standing at them. See [Per-player recipe locks](#per-player-recipe-locks-and-where-they-stop) for exactly where that reaches and where it stops.

`block_generation` is missing from the Individual column for the same class of reason: world generation happens once, permanently, for the whole world — there is no per-player chunk to gate. `lose_on_death` is the mirror case: it only makes sense for individual stages, since there is no single player whose death should relock a stage shared by the whole server.

## How the player experiences it

### Global and Individual lock at different layers

This is the part that trips most people up. Listing the same item in a global stage and in an individual stage does very different things.

**Global stage: the recipe goes away.**

While the stage is locked, every recipe whose output is the locked item is filtered out of the `RecipeManager`. That covers every recipe type the game has:

- Crafting table and crafter
- Furnace, smoker, blast furnace, campfire
- Stonecutter, smithing table
- Brewing stand
- Custom recipe types from KubeJS, CraftTweaker, and other mods

The item cannot be produced. No one on the server can craft it. JEI and EMI show a lock overlay, or hide the recipe entirely if `hideLockedItemsInJei` or `hideLockedRecipesInJei` is on. The `recipes` field works as a more surgical tool on top of this, removing specific recipe IDs by hand when you only want one of several variants gone.

One exception: if the item entry has a `lockActions` field that leaves out `"recipe"` (say `["use"]`), the recipe stays active. The default, with no `lockActions` field, locks everything including the recipe.

**Individual stage: the item refuses to land in the inventory.**

The recipe stays in the registry. Any unlocked player can craft it like normal. For a locked player, a few different mechanics work together so that the item never actually ends up in their inventory:

- Picking it up off the ground is blocked (`EntityItemPickupEvent` is cancelled).
- Clicking it in any slot of any container (chest, crafting table output, anywhere) is cancelled as soon as the locked player tries to grab it.
- On login, the server scans the player's inventory and drops any stack whose `pickup` action is now locked for them. This is how the system catches items that became locked while the player was offline.
- The regular action locks (use, equip, place, etc.) still apply if the item somehow lands in their hand anyway, for example through `/give` from an op.

So the recipe still exists, but a locked player cannot have the item. They cannot craft it into their inventory, cannot pick it up, cannot pull it out of a chest. An unlocked player can stand at the same crafting table and produce it without anything stopping them. Only the locked player is shut out.

### Per-player recipe locks, and where they stop

Since 6.0 the `recipes` field also works inside an individual stage, and so does an item lock whose `lockActions` includes `"recipe"`. Both are gated per player at the stations that know who is standing at them:

- Crafting table
- The 2×2 grid in the player's own inventory
- Stonecutter
- Smithing table

At those four, an individual stage does exactly what a global one does: the result slot stays empty, and for the stonecutter the locked recipe is not even offered as a button. Two players can stand at the same crafting table and get different results.

**Everywhere else it stays global-only**, because there is no player to ask:

- Furnace, blast furnace, smoker, campfire
- Brewing stand
- The crafter block, hopper feeds, and mod autocrafters
- Any mod station with its own menu that does not go through one of the four above

**This means a recipe locked by an individual stage can still be produced in an autocrafter.** That is acceptable for progression design — a professions system, a research tree — and it is not cheat protection. If you need something to be truly unobtainable, use a global stage.

Anvil, loom and cartography table are absent from both lists: they are not recipe-driven in the first place. Vanilla has exactly seven recipe types, and those three stations use none of them, so there is no recipe id to write into a stage.

The switch for all of this is `lockRecipes` in `[individual_stages]`, on by default.

#### The recipe type is a stand-in, not a promise

Whether a recipe can be gated per player is decided by its **type** — `minecraft:crafting`, `minecraft:stonecutting`, `minecraft:smithing`. That is a stand-in for the real rule, which is about the menu: a mod machine with its own screen that uses `minecraft:crafting` internally does not go through our hooks and stays global-only. Treat the type list as "supported as far as we know" rather than a guarantee.

The editor's recipe picker offers only these three types on an individual stage, and says so under the item grid. A recipe of any other type written into an individual stage by hand is left exactly as you wrote it and reported as a warning in `debug-*.log` — it simply never gates anything.

A note on the relevant config flags: the pickup block can be turned off via `lockItemPickup` in `historystages/settings/gameplay.toml` (default `true`). When it is off, the player can pick the item up, but the action locks still apply. The container click block is a separate toggle, `lockContainerInteraction`.

### Mob spawns (Global only)

`entities.spawnlock` stops a mob from appearing in the world at all. That is a world-global decision, so per-player does not make sense for it. It only exists for global stages.

`attacklock` is the individual-friendly version. The mob spawns normally and unlocked players can attack it, but for a locked player every attack is cancelled.

### Items, blocks, dimensions, structures

The lock mechanism is the same in both modes. What changes is who the lock applies to.

- Global: once unlocked, the content is free for every player on the server. New joiners walk into the already-unlocked state.
- Individual: every player has to unlock the stage themselves. New joiners start with nothing, regardless of what other players have done.

This is why player A can be wandering through the End while player B is still scraping by in the Stone Age. Normal for individual stages, impossible for global ones.

### Stage dependencies

A stage can require a list of conditions before it can be researched. The in-game editor shows a different set of dependency types depending on the stage type.

**Global stages** can only depend on three things:

- Items deposited at the pedestal
- Other global stages being unlocked
- An individual stage being unlocked (collective check, see below)

**Individual stages** support those three plus five per-player conditions:

- Advancements the player has finished
- XP level, with an option to consume the levels at deposit time
- Entity kill counts
- Custom stats
- Scoreboard objective values (compared against the player's own score or a named score holder)

The split exists because per-player conditions need a clearly defined "researcher". An individual scroll has a fixed owner from the moment research starts, so the check always knows which player to look at. A global scroll has no owner, so there is no single player to check those conditions against.

If you edit JSON files by hand, the runtime checker will still evaluate per-player conditions on a global stage. It just falls back on whoever last opened the pedestal menu, which is exactly why the editor leaves them out.

**The `individual_stages` dependency is collective**

It does not target a specific player. The `mode` field picks the scope:

- `all_online`: every currently online player must have the individual stage unlocked.
- `all_ever`: every player the server has ever tracked must have it.

It is the only dependency type that gates progression on the whole player base instead of a single researcher. Useful for "no one moves on until everyone is ready" style mechanics.

## Dual-Phase: when both lists target the same content

If the same item, tag, mod, dimension, structure, `attacklock` or `recipes` entry appears in a global stage and in an individual stage, History Stages turns on the **Dual-Phase Lock** for it automatically.

1. Phase 1 (Global): locked for everyone until the global stage is unlocked server-wide. The recipe is also blocked during this phase, see above.
2. Phase 2 (Individual): once the global unlock happens, the recipe becomes craftable again, but each player still cannot use or pick up the item until they unlock their individual stage themselves.

Dual-phase entries get a `[Dual]` badge in the in-game editor and their own lock icon in the player's inventory.

## Pitfalls

- Same stage ID in both folders → the individual one is dropped. Global always wins on an ID collision. The debug log shows an error, and the individual stage simply does not load.
- Recipe locks in an individual stage reach four stations only. A furnace or an autocrafter ignores them — see [Per-player recipe locks](#per-player-recipe-locks-and-where-they-stop). Before 6.0 they were stripped out at load time entirely; they are now kept.
- An individual item lock does not touch the recipe. Other players can craft the item right next to a locked player without anything happening. The lock only kicks in when the locked player tries to obtain or use the item.
- Individual unlocks do not apply retroactively. `/history individual unlock @a stage_x` only reaches players who are online at that moment. Anyone joining later has to be unlocked separately, or has to clear a dependency chain on their own.
- `/history reload` does not change any unlock state. It only re-reads stage definitions. If you rename a stage, every unlock on the old ID is gone.
