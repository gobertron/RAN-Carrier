# Australis class · Seadragon Setup 22

**v1.5.20 R5 · Local Windows x64 trial · 13 December 2026**

[Seadragon on Sea Power](https://seapower.gobertron.com/seadragon.html) · [Stable release v1.4.0](https://github.com/gobertron/RAN-Carrier/releases/tag/v1.4.0) · [Version history](../../docs/AUSTRALIS_VERSION_HISTORY.md)

Setup 22 lets you switch between **2020s Block I** and **2030s Block II**. It reduces the amount of data loaded for each carrier and keeps the close-up geometry from Setup 21. Both fits retain the paired optics and the retractable bow station.

The public launcher installs **v1.4.0**. This page documents a separate local trial. There is no public Setup 22 download.

## What changed since Setup 21

| Measure | Setup 21 | Setup 22 |
|---|---:|---:|
| Block I model and textures | 104.1 MB | 55.3 MB |
| Block II model and textures | 104.1 MB | 55.2 MB |
| Distant carrier triangles, either fit | 146,113 | 85,968 |
| Pixels across all 102 texture maps | 123.5 million | 50.3 million |
| Idle daylight controller update | 14.27 µs | 3.83 µs |
| Busy daylight controller update | 25.31 µs | 13.92 µs |

The carrier switches to the simpler model at 1 nautical mile. The deck paint, hull numbers and Seadragon textures retain their original resolution. File sizes use decimal MB. Graphics memory use depends on the game.

The offline benchmark ran 38,760 simulated controller updates per build. Timings are medians of ten batch averages per scenario. **In-game FPS and mission load times still need a live comparison.**

## If you have the trial build

1. Close Sea Power and Mod Manager. Open Setup 22 and check the detected game folder. Press **A** for Block I, **B** for Block II or **Enter** for the displayed fit. A fresh installation defaults to Block II.
2. Type `INSTALL` to confirm. Keep the backup path. **3** restores a matching backup. **5** opens the offline 3D review on demand.
3. In external view, select your Australis and press **Ctrl+Shift+F9**. **Fast** is the default camera feed at 384 × 216 with up to six updates per second. **Crisp** restores 512 × 288 with up to eight updates per second.

Setup 22 targets Sea Power 0.9.3-261116, Keel 0.9.0 and BepInEx 5.4.23.2. The installer, upgrades, switching fits and rollback passed offline checks. Native Windows installation remains unverified.

## Compare your results

Use the same save, weather, camera position and graphics settings for each build. Compare idle and busy flight decks with the observer closed, then repeat with Fast and Crisp. Move across the 1 nautical mile transition and check that the carrier remains visible. After closing the game, choose **4** in Setup to save the local diagnostics report. Review it before sharing.
