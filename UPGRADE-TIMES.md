# Stage 4 • Approved building upgrades

All times are seconds of active simulation. Each cell gives v0.50 → approved v0.50.1. The first column of numbers is the unchanged time to construct a Basic building. Zero means immediate. The Town Center starts in place.

| Structure | Initial | Bronze | Silver | Gold | Diamond |
|---|---:|---:|---:|---:|---:|
| Town Center | In place | 0 → 30 | 0 → 60 | 0 → 90 | 0 → 120 |
| Campfire | 0 | 0 → 5 | 0 → 10 | 0 → 15 | 0 → 20 |
| Shelter | 0 | 0 → 5 | 0 → 10 | 0 → 15 | 0 → 20 |
| Pit Cooker | 0 | 0 → 5 | 0 → 10 | 0 → 15 | 0 → 20 |
| Water pump | 0 | 0 → 5 | 0 → 10 | 0 → 15 | 0 → 20 |
| Warehouse | 0 | 0 → 10 | 0 → 20 | 0 → 30 | 0 → 45 |
| Workbench | 0 | 0 → 10 | 0 → 20 | 0 → 30 | 0 → 45 |
| Weapons bench | 0 | 0 → 10 | 0 → 20 | 0 → 30 | 0 → 45 |
| Armor bench | 0 | 0 → 10 | 0 → 20 | 0 → 30 | 0 → 45 |
| Cooking bench | 0 | 0 → 10 | 0 → 20 | 0 → 30 | 0 → 45 |
| Fuel workbench | 0 | 0 → 10 | 0 → 20 | 0 → 30 | 0 → 45 |
| Farm | 0 | 0 → 15 | 0 → 30 | 0 → 45 | 0 → 60 |
| Mining drill | 0 | 0 → 15 | 0 → 30 | 0 → 45 | 0 → 60 |
| Sawmill | 0 | 0 → 15 | 0 → 30 | 0 → 45 | 0 → 60 |
| Loom | 0 | 0 → 15 | 0 → 30 | 0 → 45 | 0 → 60 |
| Wall | 0 | 0 → 3 | 0 → 5 | 0 → 8 | 0 → 10 |
| Gate | 0 | 0 → 5 | 0 → 10 | 0 → 15 | 0 → 20 |
| Barricade | 0 | 0 → 3 | 0 → 5 | 0 → 8 | 0 → 10 |
| Barbed wire | 0 | 0 → 3 | 0 → 5 | 0 → 8 | 0 → 10 |
| Sandbags | 0 | 0 → 3 | 0 → 5 | 0 → 8 | 0 → 10 |
| Standard turret | 0 | 0 → 15 | 0 → 30 | 0 → 45 | 0 → 60 |
| Rapid-fire turret | 0 | 0 → 15 | 0 → 30 | 0 → 45 | 0 → 60 |
| Flame turret | 0 | 0 → 15 | 0 → 30 | 0 → 45 | 0 → 60 |
| Watchtower | 0 | 0 → 10 | 0 → 20 | 0 → 30 | 0 → 45 |
| Ballistic tower | 0 | 0 → 20 | 0 → 40 | 0 → 60 | 0 → 90 |
| Explosive tower | 0 | 0 → 20 | 0 → 40 | 0 → 60 | 0 → 90 |
| Electric tower | 0 | 0 → 20 | 0 → 40 | 0 → 60 | 0 → 90 |
| Flame tower | 0 | 0 → 20 | 0 → 40 | 0 → 60 | 0 → 90 |
| Power Station | 30 | 60 → 60 | 90 → 90 | 120 → 120 | 150 → 150 |
| Radar Station | 60 | 120 → 120 | 180 → 180 | 240 → 240 | 300 → 300 |
| Automatic Repair Station | 180 | 360 → 180 | 540 → 270 | 720 → 360 | 900 → 450 |
| Shield Generator | 300 | 600 → 300 | 900 → 450 | 1200 → 600 | 1500 → 750 |

## What changed

Of 128 transitions, 112 acquired a timer and eight became shorter. The eight Power Station and Radar Station values stayed the same.

In v0.50, 28 ordinary structures upgraded immediately. Only the four technology buildings had timers. Their individual base durations multiplied by the destination tier number also governed construction. The original save validator accepted timed sites only for these four buildings. The new upgrade table separates upgrade durations from initial construction and extends countdown storage to ordinary buildings.

Both purchase paths charge once at the start and block a second purchase. Menus pause the clock. The existing tier keeps running while the upgrade counts down, including its existing production, power demand and storage contribution. Low power affects output without slowing the upgrade clock. Ordinary buildings restore full health and reset the production clock on completion. Technology buildings preserve their health percentage. An in-progress v0.50 site retains its own duration and remaining time.

## Why these times

Short delays keep barrier lines practical. Workstations and industrial machinery take longer. Major defenses and the Town Center require more planning. The original Diamond Shield Generator upgrade lasted 25 minutes, longer than the 20-minute day and night cycle. Halving the two longest technology schedules keeps the shield the slowest upgrade at 12 minutes 30 seconds. Costs and prerequisites stay unchanged.
