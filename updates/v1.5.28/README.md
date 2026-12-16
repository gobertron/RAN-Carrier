# Australis class · Setup 32

**v1.5.28 · Private Windows x64 trial · 16 December 2026**

[Carrier profile](https://seapower.gobertron.com/australis.html) · [Stable release v1.4.0](https://github.com/gobertron/RAN-Carrier/releases/tag/v1.4.0) · [Version history](../../docs/AUSTRALIS_VERSION_HISTORY.md)

Setup 32 installs only the Australis class. It no longer looks up aircraft mods during installation, so missing Petrel or Shearwater folders cannot block the install. It leaves other mods, the aircraft catalogue, load order and game settings alone. The public launcher still installs **v1.4.0**.

## One class, two series

HMAS Australis (91), HMAS Southern Cross (92), HMAS Federation (93) and HMAS Commonwealth (94) share `ran_cvn_australis_2030`. Setup includes both series. The mission year determines which one to use.

| Mission year | Series |
|---|---|
| 2020–2029 | Early |
| 2030–2055 | Mid |

Setup 32 keeps the models and ship configuration from Setup 31. Both series retain the Haze Grey finish, intact and damaged hulls, decks and islands, and simplified models for distant views. The four lifts, sliding hangar doors, deck crew, tow tractor and five sound cues remain. Maximum speed is set to 37 knots. The configured capacity is 99 aircraft. No air group comes preselected.

## If you have the trial

You need Sea Power **0.9.3-261116**, official R.A.T.S. Keel **0.9.0** and BepInEx 5. Install and enable the loaders separately. Setup checks the game scripts and stops before making changes if they do not match.

1. Close Sea Power and Mod Manager. In Setup 32, choose the game folder, select **Check**, then **Install Australis**.
2. Enable one copy of Australis in Mod Manager. Select the ship and choose aircraft in the Mission Editor.
3. Compare missions in 2029 and 2030. Check the asset list, map icon and model first. If the ship is missing, save the first game log before restarting.

The only mod folder is `Sea Power_Data\StreamingAssets\RAN-HMAS-Australis`. Before replacing it, Setup saves the previous carrier in `%LOCALAPPDATA%\RAN-Australis\Backups`. Use **Restore backup** with the matching Setup 32 backup.

For the manual ZIP, back up the old carrier and move it out of StreamingAssets first. Extract the single `RAN-HMAS-Australis` folder directly into StreamingAssets. Keep the original backup for manual recovery.

## Checks and limits

The EXE embeds the same 178 files as the ZIP. In an isolated folder under Mono, the installer passed fresh installation, repeat installation, backup and restore checks. File monitoring confirmed that Setup left other mods and settings untouched. Native Windows installation, in-game visibility, flight operations and FPS still need testing.

### SHA-256 for private test copies

```text
233872f1664fdea8b55a88f83edb8f69fa983bd7b427ce4b598b6eea96f41735  Australis-Setup-32-Ship-Only.exe
2e90fe30e41da2931b8590a08e31e2674f53ebf23cf02b5f0daab15705618a80  Australis-Setup-32-Ship-Only.zip
```
