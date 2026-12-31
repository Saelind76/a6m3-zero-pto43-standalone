# PTO'43 A6M3 M32 Hamp (EFM beta 1.3)

Mitsubishi A6M3 Model 32 "Hamp" for DCS World, flyable, with its own external flight model and clickable cockpit. By Team PTO '43.

## Beta: please test it

The flight model is still being tested. Please try the aircraft and report any bug in the Issues tab. Thank you very much!

### Known, work in progress

- Flight model in testing.
- The ground crew order to crank the starter does not always work.
- AI aircraft do not show bullet holes or lose parts.

## What's new in beta 1.3

- **Custom Sakae 21 engine sound**: custom-built radial engine sound set (exterior and cockpit, starter cranking, clutch, and cough).
- **Cockpit night lighting**: emissive Japanese instrument faces and cockpit night illumination.
- **Updated EFM (`Zero_EFM.dll`)**: refined Sakae 21 propulsion, supercharger blower profiles, thermal/cooling, fuel, ground handling, and flight dynamics.
- **Optional TAIC High Blower package**: separate optional download (`PTO43_A6M3_M32_TAIC_High_Blower_optional.zip`) providing the TAIC high-altitude supercharger curve (default install uses the RAAF blower profile).
- **Pilot guide included**: `Doc/A6M3_M32_Hamp_EFM_Mod_Guide_EN.pdf` (and HTML).
- **Updated credits and licences**: CC BY-NC-ND 4.0 for Team PTO '43 original work, CC BY 4.0 for the airframe base, GNU GPL v2 for the FlightGear cockpit base.

## Credits

- The airframe 3D model is derived from **"A6m3" by manilov.ap** (https://skfb.ly/YKWP), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
- The first version of the cockpit comes from FlightGear models (A6M2 cockpit and Aichi M6A seat by Emmanuel Baranger, GNU GPL v2), rebuilt by Team PTO '43.
- Team PTO '43 (Hawkeye60 & Saelind76) made the flight model, systems, cockpit scripts, damage model, new cockpit parts, instrument faces, night lighting, engine sound, textures, liveries, and DCS integration.

See [credits.md](credits.md) for the full credits.

## Requirements

- DCS World (update to the current version before installing).

## Installation

1. Download `PTO43_A6M3_M32_Hamp_EFM_BETA_1.3.zip` from the Releases page.
2. Copy its `mods` folder into your DCS Saved Games folder, usually `%USERPROFILE%\Saved Games\DCS\`, and merge it with the one there. Do not overwrite other mods. It also works as an OvGME package.
3. *(Optional)* To use the TAIC High Blower supercharger profile instead of the default RAAF profile, download `PTO43_A6M3_M32_TAIC_High_Blower_optional.zip` and install/activate it on top of the main mod.
4. Start DCS. The aircraft is called "A6M3 Model 32 Hamp (EFM WIP)".

To uninstall, delete `mods/aircraft/A6M3-Hamp`.

## License

Each part keeps its own license. See [LICENSE](LICENSE) and [COPYING](COPYING).
