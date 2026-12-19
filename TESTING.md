# DEADHOLD v0.50 — Immerse

## Local acceptance tests · December 18, 2026

**60 browser checks passed.** The count includes generated save fixtures and benchmark cases. It excludes six storage cleanup steps, the manual Chrome walkthrough and the separate frame timing comparison. Tests ran locally in Windows Chrome with isolated storage. No tests depended on an existing player's save.

| Group | Passed | Coverage |
| --- | ---: | --- |
| Previous stages | 49 | Startup, legacy worlds, menus, crafting, storage, production, construction, combat, progression, camera, artwork, lighting, clock and performance |
| Audio and migration | 6 | Stage 6 boss fixture and reload, controls, all 54 effects, mixer routing and in-game events |
| Final gameplay checks | 4 | Original v0.49.1 loot fixture, mixed loot persistence, weapon aim and fire, approved backlog |
| Canvas keyboard input | 1 | WASD, inventory, lantern, hotbar, pause, crafting and construction |

### Saves and loot

- Loaded generated v0.48.3, v0.49 and v0.49.1 saves. Checked an active Day 13 boss with 500 wave members, technology, inventory and progression. Checked earlier development saves and v0.50 save and reload. The clock test covered 11,520 legacy timestamps, both dawn transitions and 100 horde dates.
- Generated a mixed boss crate, a common supply crate and additional plans in the verified v0.49.1 build. Loaded them in v0.50. Checked the instant before and after six game hours, an exact-boundary restore, six simulated days, a full pack and partial pickup. Both component types, rare and legendary equipment, generic blueprints and all three named plans survived. Empty crates were removed. Collected contents stayed collected after reload.
- Same-tile drops with different timestamps expired independently. A seeded shotgun comparison initially differed because two kills 0.84 seconds apart now leave separate timers. Comparing the original per-tile totals confirmed unchanged items, damage, kills, cooldowns, fuel, health and gameplay random state. Separate tests verified the new timing.
- Four million Special death rolls across Runner, Tank, Brute and Climber produced 40,250 component drops, 20,014 core drops and 208 simultaneous successes. The tests covered quantities, duplicate deaths, excluded classes and boss plans.

### Gameplay and presentation

- Confirmed scattered Day 1 regular spawns, placement within the outer five tiles after Day 1 and protection by the Town Center, watchtowers and four defense tower types. Checked pursuit and disengagement for 14 regular and horde cases, gates, emergency wall behavior, climbing, boss targeting and light effects.
- Checked all eight playable weapons at ranks 1 and 5 against targets behind, ahead and outside range. Holding aim without a valid target no longer triggers gun recoil. Reentry and turning restore firing. Unarmed attacks, melee misses, armored impacts, flame fuel, action timing and upgrades also received coverage.
- Verified water crossings and blocking defenses with live turret fire. Tested construction rotation and dragging, power networks, radar, repair, shields, Endurance, manual food transfer, Deposit All, miner progress and partial and full storage for all four automated producers at five tiers.
- Checked six zoom levels, eight viewport layouts, 512 movement and aim combinations, 880 structure states, 84 vehicle views, 28 weather and season combinations, 48 game days, lantern tiers, occlusion, lightning and combat flashes. Reviewed representative rendered scenes. This is not an exhaustive art comparison.
- Verified independent channel levels, mutes, settings persistence, signal attenuation and panning. All 54 effects produced distinct buffers. Master mute preserved the other levels. The Music test uses a mechanical click. No soundtrack is installed.
- In the unmodified local HTML, verified the title and changelog, mixer, new Normal world at 07:00, zoom, inventory, lantern toggle, Save & Exit, page reload and Continue at 07:40 with the lantern still off. Chrome's address bar retained focus for some automated keyboard input, so the separate keyboard check dispatched events directly to the canvas.
- A startup error in an intermediate build was corrected by initializing the persistent loot keys after the plan key list. The final automated runs reported no critical errors. A capture endpoint and old version and expiry expectations in the test harness were updated separately.

## Performance

The left value in each pair is the verified v0.49.1 baseline. The right value is v0.50. Each sample includes 100 foreground frame intervals after warmup in Chrome at 1280 × 720 and device pixel ratio 1. Both builds used the same dispersed class mix, player equipment and local time of day. The v0.50 run also exercised its live audio graph with periodic effect calls. The benchmark muted its own output after measurement.

| Zombies | Mean FPS | p95 frame interval, ms | Mean drawing submission, ms | JS heap sample, MiB |
| --- | ---: | ---: | ---: | ---: |
| 100 night | 59.94 / 59.94 | 16.8 / 16.9 | 2.46 / 2.04 | 86.21 / 72.06 |
| 500 night | 59.93 / 59.93 | 16.9 / 16.9 | 2.32 / 2.41 | 77.73 / 93.64 |
| 1,000 night | 59.94 / 59.94 | 16.9 / 16.9 | 2.68 / 2.31 | 81.12 / 90.07 |
| 2,500 night | 59.93 / 59.94 | 16.9 / 16.8 | 3.13 / 2.35 | 78.11 / 89.37 |
| 5,000 night | 59.94 / 59.94 | 16.8 / 16.8 | 3.08 / 2.15 | 81.93 / 84.34 |
| 5,000 noon | 59.94 / 59.94 | 16.8 / 16.8 | 2.87 / 2.29 | 91.95 / 92.61 |

First frame completion after navigation took 51.8 / 96.4 ms. Initial drawing took 4.3 / 41.0 ms. The richer artwork has a higher startup cost. Heap samples vary with garbage collection and exclude GPU memory.

A separate CPU stress test with 5,000 nearby moving zombies measured update plus drawing submission. Audio was unarmed for that test. Baseline ranges cover two runs, compared with one final candidate run.

| Dense crowd | Baseline mean / p95, ms | v0.50 mean / p95, ms |
| --- | ---: | ---: |
| Standard mix | 18.51–22.85 / 54.60–68.70 | 11.26 / 12.40 |
| Equal mix | 40.12–49.84 / 73.90–121.80 | 15.43 / 18.80 |

The dense equal mix can still exceed a 16.7 ms frame budget. These CPU times are not displayed FPS. The v0.50 5,000-enemy save and reload took 24.4 ms.

Main-thread audio scheduling in the foreground test averaged 0.053 ms, with p95 of 0.20 ms and a maximum of 3.5 ms. The worker finished, and 14 simultaneous one-shot voices were observed. Generating a cold effect synchronously took up to 31.7 ms in a separate test. See [AUDIO.md](AUDIO.md) for fallback behavior. Audio thread CPU use, speaker latency, long campaigns, extended memory growth, other browsers and other devices remain unverified.
