# DEADHOLD v0.50.2 — Immerse

**Pre-Alpha Playtest 1**

[Play DEADHOLD v0.50.2](https://zombiepoet126.github.io/DEADHOLD/) · [Patch notes](PATCH-NOTES.md) · [Report a bug](https://github.com/ZombiePoet126/DEADHOLD/issues/new)

Defend the Town Center and explore a world of ruined settlements and abandoned machines. Start with a desktop browser and a keyboard and mouse. To play offline, download index.html and open it locally.

**Save compatibility.** v0.50, v0.50.1 and v0.50.2 saves are supported. Export your current world before switching devices or moving between the online and offline versions.

## New in v0.50.2

Hold Mouse1 to sweep a seven-tile arc with the player flamethrower. You can fire into empty space and ignite every exposed zombie in the arc. Release Mouse1 to stop.

## Clockwork Core

Choose Skills or press K. Compare bonuses on the right and use Upgrade to spend one point. Learned ranks are green and available ranks are purple. The game pauses until you leave the menu. Your existing ranks carry over.

[Testing and compatibility](TESTING.md)

## Changes in v0.50.1

- Open Crafting → Weapons for all eight families. At an armor bench, open Crafting → Armor to check the combined Repair All Armor price.
- Click a building on the map for its upgrade requirements and time. Close the panel to resume play. Current-tier benefits stay active until the upgrade finishes. See [all upgrade times](UPGRADE-TIMES.md).
- Leave room for both ore and stone. Manual metal deposits average two ore per stone. [Exact yield comparisons](RESOURCE-YIELDS.csv) cover every eligible tool and Gathering level.
- Online and offline copies may use separate browser storage. Use Export and Import to transfer a world.

## Explore Immerse

Use **+**, **−** and the reset button below the minimap to zoom. The wheel still rotates rectangular buildings. Patricius now wears equipped armor, carries his lantern and turns as you aim. Trees and taller buildings can cover the player as you pass behind them.

- New worlds start at 07:00. Sunlight lasts ten minutes and night lasts ten minutes of active play. Dusk comes at 19:00. Seasons last twelve game days.
- Watch for shadows, changing weather, lit doorways and combat flashes. Ruins retain their existing movement boundaries.
- **Settings → Audio** adjusts Master, Music, environmental ambience, combat and effects, and interface levels. Click or press a key to enable browser audio. The Music control has a test click only. No soundtrack is bundled. See the [sound register](AUDIO.md).
- Common ground loot lasts six game hours, equivalent to five minutes of active play. Components, cores, rare and legendary gear and blueprints stay until picked up, even when other items in the crate expire.

## Zombie encounters

Nearby zombies now turn away from buildings to pursue you. A Normal zombie spots you at eight tiles and gives up only once you are more than twelve tiles away. Other variants can spot you farther out. Check the [pursuit table](PATCH-NOTES.md#zombie-pursuit) before leaving your base.

Special zombies, including Climbers, can drop 1–3 electronic components (1%) and 1–3 power cores (0.5%). Each resource gets its own roll. Press Space near the drop to collect it.

## The Challenge update

The first siege begins on Day 5 at 19:00. Watch for a warning one in-game day in advance. Waves arrive every two days. Gates can fall, Climbers can scale walls and the first boss hunts you on Day 13. Clear the whole wave for a crate at your feet. Loot the boss where it fell.

Open **Construction → Technology** to check station requirements. A lightning warning means a building has dropped to 25% efficiency. Add capacity or bring it inside a distribution circle.

| Structure | Town Center required | Plan source |
|---|---|---|
| Power Station | Diamond | No plan required |
| Radar Station | Gold or better | The Revenant |
| Automatic Repair Station | Diamond | The Stalker |
| Shield Generator | Diamond | The Behemoth |

See [patch notes](PATCH-NOTES.md) for mechanics and [local testing](TESTING.md) for migration, performance and design choices.

## Your first day

1. Choose New world and pick a difficulty. Keep the seed if you want to replay the same map.
2. Walk near trees and rocks and hold Space. Return to the Town Center and press R. Construction and crafting draw from deposited materials.
3. Open Crafting to make a toolkit. Build a workbench to unlock more structures. Click a placed building to see its next upgrade.
4. Watch for brass markers on wrecks. Hold Space to salvage. Empty your pack often. Collect common drops within six game hours.
5. Protect the Town Center. Losing it ends the run.

## Default controls

| Action | Key |
| --- | --- |
| Move | WASD |
| Harvest, salvage or collect | Space |
| Attack, place or inspect | Left click |
| Rotate a rectangular structure | Mouse wheel |
| Build a line of walls, sandbags or wire | Hold left click and drag along one axis. Release to place up to 100 segments. Escape cancels the drag. |
| Cancel placement | Right click or Q |
| Toggle lantern | L |
| Inventory and hotbar setup | I |
| Use a hotbar slot | 1–9 |
| Deposit near Town Center | R |
| Eat or drink | F or G |
| Craft, build or spend skill points | C, B or K |
| Pause or close a menu | Esc |
| Save and return to title | Shift + M |

## Hotfix v0.48.3

Deposit All keeps bread and berry pies in your backpack. Use Store and Take at the Town Center to move them manually. Each drill yields one stone every ten completed cycles. Scrap and metal rates are unchanged. Aim with the cursor to attack zombies in that direction. Each drill saves its cycle progress. Full storage stops the affected output without diverting it to the backpack.

## Saves and feedback

Progress stays in your browser. Export a save before changing devices, opening a new version or switching from offline to online. Use Import save on the title screen to bring a copy of your v0.50.2, v0.50.1, v0.50, v0.49.1, v0.49 or v0.48.3 world into the playtest. Keep the original copy for rollback. v0.50 worlds load directly. For older saves, the game converts the world clock once, preserving the calendar and loot ages. Do not load converted saves into earlier versions. v0.49 worlds retain their active hordes and bosses. Older v0.48.3 worlds start with the next scheduled horde without catch-up spawns. Check your day and power capacity before continuing.

Please include the seed, difficulty, day, build version and steps to reproduce any issue. GitHub issues are public. Keep personal details out of reports.
