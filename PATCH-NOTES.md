# v0.50 — Immerse

## World and characters

- Six zoom levels from 75% to 200%, with world depth, tree occlusion and an independent HUD.
- New character layers for Patricius, visible equipment, eight-direction movement, weapon and gathering animations, distinct infected silhouettes and boss attack cues.
- Seasonal terrain, weather, machinery, damage states, industrial ruins and salvageable vehicles have new artwork and animation.
- Daylight moves from gold to amber. Night brings cool shadows, warm handheld and building lights, storm flashes and brief combat lighting.

## Sound and controls

- Open Settings for the audio mixer or keyboard and mouse bindings. The five volume settings persist separately from your world. Music is reserved for a future soundtrack.
- Environmental sounds change with location, weather and time. Machinery, weapons, zombies, bosses and menus have their own effects. Distant sounds fade and simultaneous effects are limited during hordes.

## Clock, loot and fixes

- A complete day now lasts 20 active minutes. Daylight and night each last ten minutes. New worlds begin at 07:00. Existing worlds retain their day and clock reading. Horde warnings, boss dates and seasons follow the converted clock.
- Six game hours after a drop, common items expire. Electronic components, power cores, rare and legendary gear and blueprints remain until collected. Mixed crates keep only the protected contents. Fresh drops on an occupied tile get a new timer.
- Holding attack without a valid ranged target keeps the player aiming without repeated firing effects. Existing cooldowns, damage, fuel costs and melee swings are preserved.
- Optimized full-health enemy labels, nearby light checks, target indexing and ground loot expiration. Spawn rates, horde sizes, drop odds and boss-exclusive technology plans are unchanged.

Earlier entries describe their original versions. The v0.50 clock and loot rules above supersede the old timing and expiration rules.

# v0.49.1 — Hotfix and Balance Update

## Zombie pursuit

Regular and horde zombies now break away from building attacks when they detect you. Distances are measured in tiles. Once you are being chased, you must move **beyond** the second distance to lose that zombie.

| Zombie | Detects you at | Gives up beyond |
|---|---:|---:|
| Normal | 8 | 12 |
| Advanced | 12 | 18 |
| Elite | 16 | 24 |
| Runner, Tank or Brute | 20 | 30 |
| Climber | 15 | 22.5 |
| Boss | Unlimited | Never |

- Pursuers leave their building groups immediately. After disengaging they return to settlement targeting and can rejoin a group.
- Open routes, gate attacks, emergency breaches and wall climbing remain available. If there is no route to you, zombies continue their siege while checking for an opening.
- Existing v0.49 saves load directly. Ongoing chases persist in new saves.

## Special zombie loot

Runners, Tanks, Brutes and Climbers each have two independent chances on death. Electronic components drop 1% of the time and power cores 0.5%. Each success gives 1–3 units. You can find both in the same drop. Collect the loot within six in-game hours.

Normal, Advanced and Elite zombies keep their old drops. Boss loot is unchanged and named technology blueprints remain exclusive to their respective bosses.

# v0.49 — Challenge

## Survive the siege

- The first horde arrives at nightfall on Day 5. The next arrives two days later, even if survivors of earlier waves are still alive. A countdown starts 24 in-game hours before each wave.
- Easy starts with 150 zombies and adds 25 each wave. Normal starts with 300 and adds 50. Hard starts with 450 and adds 75. Later waves can approach from up to four edges. Normal ambient spawns continue.
- Each wave is 70% Normal, 20% Advanced, 7% Elite and 3% Special on average. Climbers account for 0.5% of the whole wave within the Special share. They take three seconds to climb a wall and remain vulnerable while climbing.
- Clear every member of a wave to earn bonus XP and a supply crate. Each wave pays once. Retrieve drops within six in-game hours.
- Zombies seek the Town Center first, then blocking gates, defenses, infrastructure and other targets. Open routes take precedence. Wall breaches are a last resort after 30 seconds without an alternative. Shared routes and local targeting buckets reduce repeated work.

## Boss encounters

The first boss appears with wave five on Day 13. Another is scheduled every third wave. A living boss blocks the next appearance without stopping the horde. All three variants appear once per shuffled rotation. Each starts with 2,500 HP plus 250 for every previous boss defeat.

| Boss | Armor | Melee / ranged damage | Threat | Exclusive plan |
|---|---:|---:|---|---|
| The Behemoth | 1,500 | 150 / 25 | Armored close-range attacker | Shield Generator |
| The Stalker | 500 | 75 / 25 | Fast pursuit and short wind-up | Automatic Repair Station |
| The Revenant | 1,000 | 100 / 75 | Long-range fire and stronger aura | Radar Station |

Bosses hunt the survivor, mark their strikes before firing and can shoot over obstacles. Watch their minimap marker and dodge the target reticle. Nearby zombies move and attack faster, deal more damage and resist hits. Boss crates can contain equipment, cores and permanent unlocks. Collect a named plan to learn it. Learned technologies drop out of the blueprint pool.

## Power and defense

- The Town Center supplies 10–30 power within 50 tiles. Dedicated stations add 100–300 power within 100–500 tiles. Overlapping networks combine capacity once per source. Hover over the lightning indicator for supply and demand.
- Drills, automated farms, sawmills, heavy towers, radar, repair and shields operate at 25% efficiency under a shortage or outside coverage. Lightning symbols flag affected buildings. There is no wiring, fuel cost or battery charge.
- Standard turrets require clear sight past other turrets, walls and trees. Elevated defense towers fire over them. Both can shoot across water. Defense towers deal twice the matching basic damage at 1.5× range, retain their distinctive effects and light 60% of a watchtower's radius.
- Radar periodically maps all infected and improves horde intelligence. Poor weather slows scans. The boss marker remains live without radar.
- Automatic repair targets the most damaged nearby structure by percentage, spending one scrap per ten HP. Stations cannot double up on the same structure.
- Shields share a finite pool across nearby structures and begin recharging after ten quiet seconds. Each hit uses one shield. The strongest applicable slow wins.
- Advanced construction is timed, vulnerable and saved. Upgrades keep the previous tier online while work proceeds. The construction menu shows material costs, requirements and times.
- Drag horizontal or vertical lines of walls, sandbags and wire. Green segments show affordable positions. Obstructions and unaffordable tiles are skipped. Release to build or cancel with right-click or Escape.
- New original pixel art covers advanced stations, bosses, Climbers and special resources. The HUD adds encounter warnings, radar timing and power status.

## Compatibility

v0.48.3 worlds resume at the first future scheduled nightfall. Past hordes are skipped. Existing resources, gear, buildings, drill cycles and progression carry over. See [testing and implementation notes](TESTING.md) for assumptions, measured costs and limits.

## Hotfix v0.48.3 — Inventory, miners and aiming

Deposit All keeps bread and berry pies in your backpack. Use Store and Take at the Town Center to move them manually. Each drill yields one stone every ten completed cycles. Scrap and metal rates are unchanged. Aim with the cursor to attack zombies in that direction. Each drill saves its cycle progress. Full outputs are skipped independently. Existing v0.48.2 saves remain supported.

# Hotfix v0.48.2 · Scrap storage

Harvesting, wreck salvage, ore bonuses, pickups and zombie kills now send scrap to main storage first. Other gathered materials still use the backpack. Production stops for each full resource independently. The last cycle fills only the remaining space. Excess scrap never spills into your backpack or onto the ground. Existing items are preserved.

# Hotfix v0.48.1 · Lantern

- Press L to switch the lantern on or off. New games start with it in slot 6. Existing hotbars keep their layout. Use Inventory > Hotbar to assign it.
- At night the lantern lights a circle around the survivor. Walls, gates, cliffs, ruins and wrecks cast shadows. Light does not prevent spawns.
- Crafting > Tools offers four upgrades once you have a workbench. Radius grows from 3 to 5 tiles. The night slow grows from 8% to 16%. Watchtower light takes priority and overlapping slows do not stack.
- Your lantern costs no fuel. Its tier and switch state persist in saves.

# DEADHOLD v0.48 · Pre-Alpha Playtest 1

## Survival and defense

- Day 1 begins with 3, 6 or 9 scattered infected on Easy, Normal or Hard. From Day 2 new spawns use the outer five tiles. Existing infected stay in the world.
- Towers and the Town Center suppress spawns inside their light radius. Turrets can fire over water.
- The Town Center lights a radius of 5, 7, 9, 11 or 13 tiles. It restores 0.5 to 2.5 health, hunger and hydration per second before upkeep. Outposts still work.
- Endurance now explicitly shows its reduction to both hunger and thirst drain. Loot on the ground expires after six in-game hours.

## Gathering and crafting

- Basic drills yield 2 stone and 3 scrap. Higher tiers add 1 scrap per cycle.
- Manual ore harvesting can award one extra scrap. Stone through Diamond roll 4%, 8%, 12%, 16% and 20%.
- Select 1×, 2×, 5×, 10× or 50× for repeatable consumables. Costs scale with quantity. Unique upgrades and repairs remain single actions.
- Platinum is now Diamond. The sword is now the Katana. Warehouse tiers, equipment and crafting stations have updated artwork. The Pit Cooker replaces the spit roast.

## Salvage

Explore for Steamcycles, Iron Rovers, Iron Crawlers, Iron Behemoths, Steam Wasps, Iron Hornets and Steam Titans. Wrecks block movement until fully salvaged. Their positions and remaining salvage persist in saves.

Loot includes scrap, fuel, metals, components, power cores and blueprints. Technology items can be stockpiled for future updates. They have no crafting uses in this build. Spawn counts, salvage values and regeneration rates are playtest settings.

Horde waves and bosses remain planned for a later patch.
