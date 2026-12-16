# DEADHOLD v0.49 — Challenge | Local verification

Baseline [f2119f2](https://github.com/ZombiePoet126/DEADHOLD/commit/f2119f20fd86bca1da9619888508e95a1cfc4a65). Windows Chrome, December 16, 2026. Local review candidate. No deployment was performed.

## Checks that passed

- Loaded the game in Chrome using a separate local origin and storage keys. Generated a fixture with the v0.48.3 code. Checked import through the restore routine, saved state, fresh Normal start, 60 update/render calls and browser-storage round trips. Checked Day 152 migration and overlapping waves 75 and 76 with 4,025 combined members. No personal saves were used.
- Verified manual bread and pie transfers, Deposit All exclusions, hotbar, resource caps, multiple drill counters, production through reload, output rates, warehouse capacity, bulk fuel crafting, upgrades, lantern light and obstruction, scrap harvesting, salvage, pickups, automatic kills and Endurance. Checked eight existing weapon families across five upgrade tiers, directional hits, misses, spread and held input. No playable minigun exists in the baseline. Its input test uses a stand-in only.
- Checked 297 generated wave plans across the three difficulties for exact totals, mix rounding and permitted directions. Checked the day-four warning, day-five launch, outer-edge eligibility, day-thirteen boss, skipped boss appearance, persistence, one-time reward, expiration, full boss rotation, armor, HP progression, projectile generation, aura resistance, plan assignments, collecting plans and duplicate prevention. Sampled 4,000 loot rolls for rare, legendary and core rates and checked probability caps.
- Checked all five tiers of generation and demand, overlapping generation, loss and restoration, out-of-coverage production, shield absorption and overflow, depletion, destruction, recharge delay, upgrade continuity, construction through a save, single-target repair cost and exclusion, radar weather and power intervals, snapshots and horde intelligence.
- Tested blocking gates, emergency wall timing, breach routing, long-range approach into melee, Climber traversal, cliff restriction, turret fallback aiming, elevated line of sight, group thresholds, placement previews, horizontal placement cost and obstacle skipping, vertical segment generation, length limit and Escape cancellation. Inspected the technology panel and HUD in Chrome.

## Performance measurements

Local 1280 × 720 test frame. Each dispersed test used active normal infected on open tiles, 10 warm-up calls and 60 measured update plus render calls at a simulated 1/60 second step. The measurements include JavaScript and canvas command submission. Browser composition, GPU completion and monitor refresh are outside this timing. These are not FPS guarantees.

| Active zombies | Mean ms | 95th percentile ms |
|---:|---:|---:|
| 100 | 1.15 | 1.60 |
| 500 | 1.25 | 1.60 |
| 1,000 | 1.33 | 1.70 |
| 2,500 | 1.68 | 2.00 |
| 5,000 | 2.19 | 2.50 |

The final 5,000-zombie browser save and restore took 24.6 ms for 937,479 characters. A separate 30-step stress case clustered all 5,000 around the player and averaged 10.0 ms. Earlier runs varied with desktop load and one clustered run reached 25.1 ms. Timing will vary with the scene, population mix and hardware.

## Implementation decisions

- Preserved the actual 160 × 110 map and 120-second day. A new run starts at 08:00. The first wave arrives 535 gameplay seconds later, then every 240 seconds. Supply and boss crates last 30 gameplay seconds. Future wave numbering follows the calendar, including on migrated saves. A Day 152 world will encounter wave 75 on Day 153. No past defeats or rewards are assumed.
- Wave reward units equal (wave number + 4) × difficulty factor 1, 2 or 3. Award 5 XP, 2 wood, 1 stone, 3 scrap and 1 fiber per unit. Supply crates appear at the survivor. Each boss grants 250 base XP. Standard XP bonuses apply. Boss HP and probability growth use prior victories only.
- Rare and legendary gear use the existing Gold and Diamond equipment tiers. Pickups improve an eligible weapon first, then armor. Surplus gear can restore damaged armor from Inventory. Generic salvage blueprints remain resources and cannot unlock boss technologies.
- Radar uses a deterministic seven-weather cycle based on seed and day, since the baseline had no weather simulation. Initial population estimates vary by up to 25% and Bronze by up to 10%. Silver adds named edges, Gold gives an accurate count and Diamond adds composition. The fastest operating scanner drives updates and the highest tier determines warning detail.
- Each contiguous coverage network shares its supply. Low power slows heavy tower firing cadence and light radius to a quarter. Per-hit damage stays unchanged. Electric towers count as heavy and rapid-fire turrets count as standard. Looms have no specified demand and remain unpowered. Repair stations prepay one scrap for ten HP and keep unused credit. Overlapping shields select the highest active tier, then the fullest pool.
- Power Station construction takes 30, 60, 90, 120 and 150 seconds. Other advanced construction follows the specified table. Ordinary segments retain instant placement. The drag starts within normal build range and may extend to 100 tiles with edge panning. All gates retain the baseline behavior of allowing the survivor through while blocking zombies.
- Shared paths use reverse distance fields and nearby same-target groups with staggered route caches. Individual actors retain movement and combat state. Bosses and Climbers use separate routes. Boss shots travel at six tiles per second toward a fixed aim point.
- The 125-tile first shield already covers almost the entire map from the center. No radius or world-size adjustments were made. Electrical capacity and route caches are derived again on load.

## Limits

The checks used accelerated scenarios and generated saves. Full-length campaign balance, real player saves, different browsers, prolonged extreme-population play and audible playback quality need playtesting. No uncaught critical errors were observed in the exercised scenarios. Browser storage quotas still apply to very large worlds. Export a backup before trying a new build.
