# Australis class · v1.5.2 R4 Setup 4

**Windows x64 performance trial · 12 December 2026**

[Stable release v1.4.0](https://github.com/gobertron/RAN-Carrier/releases/tag/v1.4.0) · [Version history](../../docs/AUSTRALIS_VERSION_HISTORY.md)

This trial targets the frame drop reported when a carrier enters the mission, even before flight operations begin. The starting build was v1.5.1 R4 Setup 3. No live Windows or Sea Power performance result is available yet.

These notes cover the local test build. The stable launcher and public release remain at v1.4.0. No v1.5.2 installer or source download is included in this entry.

## What to compare

| Per carrier | Setup 3 | Setup 4 |
|---|---:|---:|
| Visible mesh groups | 601 | 343 |
| Model triangles | 386,465 | 386,465 |
| Projected night spots with all lenses available | 90 | 43 |
| Idle daytime controller time per simulated update | 23.619 µs | 6.108 µs |
| Managed memory allocated per simulated idle update | 46,238 bytes | 994 bytes |

The controller avoids repeated writes to stationary parts. Windows and lamps with the same material share mesh groups. At night, 47 edge lamps normally retain their glow with less light spilling onto the deck. Check brightness and visibility from a fixed viewpoint.

The timing figures are the medians of ten batch averages per build in a synthetic scene. A full frame also includes rendering and game simulation. The benchmark does not measure the FPS gain or identify the cause of a particular stall.

## Check performance in Sea Power

This trial targets Sea Power **0.9.3-261116**, official **Keel 0.9.0** and **BepInEx 5.4.23.2**. Keep a single active Australis class. Check the loader after restarting and look for one RAN Australis Flight Deck 1.5.2 entry.

1. Place only HMAS Australis (91) in a new 2030 mission in calm daylight. Keep the air group, weather, graphics settings and camera identical for each build.
2. Unpause at normal speed and leave the deck idle for 60 seconds. Note any slowdown on entry. The first 15 seconds include a one-off visual preview. Compare later intervals for steady performance.
3. Close Sea Power and save a report before starting another session. Review the local ZIP before sharing it. Where Unity counters are available, `controller.performance` contains up to 12 recent windows. The 95th percentile and worst frame time cover sampled frames only.
4. Repeat at night and with the carrier out of view. Test a single aircraft and helicopter separately before increasing traffic. Check the other three variants individually.

The offline tests covered the model, lighting, flight routing, modded rosters, upgrade, recovery and diagnostic output. Live FPS, night appearance, actual launches, recovery and C3/C4 exclusion still need in-game checks.
