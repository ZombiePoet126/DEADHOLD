# DEADHOLD · Audio register

v0.50.2 Immerse. Acquisition cost is $0. The audio engine generates its effects from numerical noise, resonances, envelopes and filters in the browser. The game uses no downloaded assets, copied game sounds, sample libraries, speech recordings, external synthesis services or third-party audio code. It works offline.

## Source and attribution

The following applies to every entry in the table.

- **Creator** — DEADHOLD project, implemented with OpenAI Codex under Patrick's direction.
- **Original source and location** — `index.html`, in `effectBuffer`. The register lists the exact patch keys. Playback, spatial mixing and pitch variation are in `createSound`. The controls are in `setupAudio`.
- **License** — First-party project code. No external audio license applies. The register does not grant a separate public license to the game's source or recordings.
- **Attribution** — No third-party credit or royalty is required for a sourced asset because none is bundled. The game credits identify the procedural audio.
- **Modifications** — No source recordings were modified. The runtime creates mono buffers at 22,050 Hz. Sound position, attenuation, small rate changes, fades and dynamic range control are applied at playback.

## Effect inventory

| Group | Patch keys | Rendering and use |
| --- | --- | --- |
| Weather and surroundings | wind, leaves, rain, river, hollow, snow, blizzard | Overlapping noise bands with a continuous loop seam. Blended by weather, nearby trees, water and ruin tiles. |
| Wildlife and storms | bird, insect, thunder | Irregular daytime and nighttime calls. Lightning triggers delayed low rumbles. |
| Player firearms | pistol, rifle, shotgun, sniper, minigun | Pressure transients with different decays, mechanical action sounds and reflections. |
| Defenses | rapid, ballistic, turret, town | Variations of the firearm model. Thermal defenses share flame and electrical defenses use arc. |
| Special effects | blast, flame, steam, arc | Explosion, combustion, boiler release and discharge. |
| Melee | fist, sword, axe, bat | Unarmed, Katana, axe and bat swings. |
| Enemies and warnings | idle, snarl, hurt, detect, death, alarm | Filtered irregular pulses and breath noise. Seven enemy types and three bosses use separate playback profiles. Replaces the prior direct-output boss alarm with a mixer-controlled warning. |
| Movement and impacts | step, shuffle, flesh, thud, wood, rustle | Footfalls, enemy shuffling, impacts, gathering and consumable handling. |
| Production and power | drill, sawmill, generator, farm, loom | Repeating mechanical impacts, motor vibration, belt and piston noise. Nearby machines share bounded voices. |
| Interface and tools | select, open, close, error, note, build, craft, upgrade, metal, handle | Mechanical latches, impacts and steam. Also used for harvesting, equipment and armored hits. |

## Sustained effects

Holding attack with the player flamethrower starts one looping voice, even in empty space. Releasing attack, changing equipment or pausing stops the voice. Master and Effects control its volume. Ordinary shot sounds follow actual attack events.

## Mixer and limitations

Settings → Audio contains Master volume, Music, Environmental ambience, Combat and sound effects, and Interface audio. Preferences are stored under `deadhold.audio.v1` independently of player saves. New installations use 65%, 45%, 55%, 72% and 50% respectively. Reset audio affects only these preferences. A private or storage-restricted browser may keep changes only for the session.

There was no soundtrack in the baseline. Music is an independently routed and saved channel. Its Test button plays a mechanical click only. No music or third-party recordings are included. No reload or ammunition mechanic was added. There are no purchased or outstanding external sound dependencies.

Browser audio starts on interaction. Menus suspend world events while interface sounds remain available. The engine caps one-shot voices at 18 and blends at most seven ambient loops. Long buffers are prepared by a local worker when available. If workers are unavailable, synthesis falls back to the main thread and may briefly affect frame timing.


## Clockwork Core

Each successful purchase briefly plays the synthesized steam sound through Interface audio at an increased playback rate. It respects Master and Interface volume. Unavailable purchases produce no upgrade effect.
