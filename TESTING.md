# DEADHOLD v0.50.2 — Verification

Automated Chrome tests used the game code with simulated inputs and generated worlds. The published HTML excludes all test fixtures.

- All 40 combinations of five tiers and eight directions fired through empty space. All 320 inside placements ignited. All 200 outside placements stayed clear before turning. Tests covered both edges, range, walls, repeated contact, cancellation and release.
- Pixel sampling covered 32 frames in eight directions. Soft flame edges and sparks are cosmetic. The existing line-of-sight check governs damage.
- Three seconds of continuous contact at zero Combat bonus dealt 36, 48, 60, 69 and 84 damage per zombie from Basic through Diamond. Checks also covered existing burns, bonuses and fuel use.
- Offline Web Audio verified a single looping voice, Master and Effects mute, and cleanup on release.
- Generated v0.50 worlds loaded on Easy, Normal and Hard. A v0.50.1 save retained its skills and spare points. A v0.50.2 save restored the remaining burn time without restarting the attack. Missing or duplicate Town Centers, missing horde state and invalid ore balances were rejected.
- Regression coverage included other player weapons, ten defensive cases, enemy movement, crafting, armor repair, harvesting, machines, skill upgrades and building timers. A simulated 360-frame sweep used 5,000 zombies. These checks do not represent a full human playthrough or a benchmark across browsers.

## Earlier verification history

The following records predate the directional attack. Earlier expectations about target loss and target limits have been superseded.

## GreenHold v0.50.1 — Verification

### v0.50.1 results

Automated checks ran in Chrome on Windows using a separate instrumented copy generated from the final HTML. Tests used the actual game functions with controlled inputs and simulated worlds. Only the review fixture supplied free points. The game starts without test progression.

| Check | Final result |
|---|---|
| Reach and effect | 40 checks at 6.99 tiles across five tiers and eight directions reached the target and drew at the correct endpoint. All 40 checks at 7.01 tiles stopped the stream. |
| Existing stream behavior | 900 continuous frames, 40 turns and 10 defensive cases passed. Three-second totals remained 36, 48, 60, 69 and 84 damage across tiers. Checked release, target loss, target cap, zero player fuel and residual burn. |
| Purchases | All 50 ranks charged one point apiece. The test counted 50 steam sound requests. A further 110 checks covered unavailable, repeated, skipped and maxed purchases. No additional charge or purchase hiss occurred. |
| Audio | Offline Web Audio produced a brief steam signal lasting about 0.44 s above the test threshold. Both master mute and interface mute suppressed it. The continuous flame test measured a minimum window RMS of 0.0133 and zero voices remaining after release. |
| Controls | Simulated K, Escape, Tab, locked preview, close, crafting and construction transitions passed. The menu remained paused throughout purchases. |
| Layout | Tested all five branches from level 0 through 10 at 1920 × 911, 1366 × 768, 1024 × 600, 844 × 390 and 390 × 844. No measured panel clipping or wheel centering failures remained. Phone sizes used browser frames, not physical devices. |
| Animation | All 11 gear transforms changed during pause. Opposing directions were checked. The menu had zero active animations after closing. Across 36 sampled foreground frame intervals at 1920 × 911, the median was 16.7 ms and the 95th percentile was 17.0 ms. |

### Original ten hotfixes

| IDs | Regression coverage and results |
|---|---|
| HF-001 | 6,000 held frames with no target produced zero false shots. 320 valid non-flame shots generated 320 sound requests. |
| HF-002 | 960 drill frames and 20 production and storage-stop configurations passed. |
| HF-003, HF-008 | 1,344 enemy frames and 80 movement cases across ten enemy types, including bosses, passed. The original backward detour passed. |
| HF-004 | The continuous stream and burn tests passed with the approved HF-011 range expectations. |
| HF-005 | 14,641 repair quotes matched individual calculations. Separate transactions verified single payment, shortages, individual repair and stale clicks. |
| HF-006 | 40 valid weapon purchases passed. 40 underfunded and 32 out-of-order attempts were blocked. Bulk crafting checks passed. |
| HF-007 | 154 eligible, 110 ineligible and 66 common stone cases passed. Tests covered 528 scrap rolls, capacity limits and 72 successive carry and reload steps. |
| HF-009 | 128 upgrade quotes, payments and completions, 20 initial construction checks and the saved 555-second shield countdown passed. |
| HF-010 | All 120 melee combinations and 600 sampled swing positions passed. |

### Saves and performance

The original save schema and version validators remain unchanged. No migration or reset is required. A synthetic save from the backed-up v0.50.1 carried Endurance 4, Gathering 6, Combat 5, Engineering 3, Ballistics 7 and three spare points. After buying Endurance 5, the save reloaded with two spare points and all other ranks unchanged. Generated Day 13 v0.50 worlds on Easy, Normal and Hard also reloaded with their original bosses and pending upgrades. The known derived lowPower flag was recomputed. No personal save was inspected.

| Enemies | Mean update and render submission | 95th percentile |
|---:|---:|---:|
| 100 | 1.04 ms | 1.40 ms |
| 500 | 1.15 ms | 1.40 ms |
| 1,000 | 1.49 ms | 1.90 ms |
| 2,500 | 2.13 ms | 2.90 ms |
| 5,000 | 3.29 ms | 4.20 ms |

Saving and restoring 5,000 enemies took 20.1 ms in the final run. The separate dense scene averaged 9.2 ms. These are short local samples, not sustained frame-rate guarantees. A concurrent run was slower. The earlier regular profile hit Chrome’s storage quota with accumulated test worlds. A clean profile passed. Retiring only generated QA records for the test seed freed space, and the original profile then passed too. Browser storage limits still apply. Export worlds periodically.

### Direct review and limits

I inspected a populated skill tree in Chrome, changed branches, spent a point, checked that the next bonus advanced, and closed it. In the standalone file, I started a Normal world, opened Skills, confirmed the zero-point button was disabled and switched to Gathering with time paused. Earlier checks found an incorrect heading, a small alignment error, a shared offline audio context and the storage limit described above. The final combined run had no outstanding failures.

The tests do not establish long-term campaign balance, performance on other hardware or browsers, physical touch usability or perceived speaker volume.
