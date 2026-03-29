# Known Issues

This addon is in **pre-alpha** status. Bugs are expected. Below is a list of known issues. Always **back up your work** before importing or exporting.

---

## Active Known Bugs

### Missing Normals and Tangents on Import

Normals and tangents may not be correctly imported from `.mu` files. This can cause shading issues on imported meshes in Blender. Tangent calculation is on the TODO list.

**Workaround:** Recalculate normals in Blender after import (`Edit Mode > Mesh > Normals > Recalculate Outside`).

### Import Errors

Some `.mu` files trigger errors during import. If this happens, check the **System Console** (`Window > Toggle System Console`) for the full error message.

**Workaround:** None at this time. Report the issue with the specific `.mu` file if possible.

---

## Bugged Export — Animated Parts

The following stock parts have known animation export issues and may only work partially:

**Engines:**
- `HeatShield.mu`
- `turboJet.mu`
- `turboRamJet.mu`
- `AeroSpike.mu`
- `Ant.mu`
- `Spider.mu`
- `TerrierV2.mu`
- `liquidEngineLV-N.mu`
- `liquidEngineLV-T45.mu`
- `LqdEnginePoodle_v2.mu`
- `skipper_v2.mu`
- `SSME.mu`

**Solid Boosters:**
- `solidBoosterS2-17.mu`
- `solidBoosterS2-33.mu`
- `SolidBoosterF3S0.mu`
- `SolidBoosterFM1.mu`

**Other:**
- `MiniDrill.mu`
- `commDish88-88.mu`
- `mediumDishAntenna.mu`
- `GrapplingArm.mu`
- `launchClamp1.mu`
- `light_08.mu`
- `light_12.mu`
- `TriBitDrillInt.mu`

**Squad Expansion:**
- `GoExOb.mu`
- `IonExperiment.mu`
- `seismicSensor.mu`
- `WeatherStation.mu`
- `ROCArm_01.mu`
- `ROCArm_02.mu`
- `ROCArm_03.mu`

---

## General Warnings

- The plugin is a **heavily modified port** — expect unexpected behavior beyond the listed bugs.
- Bugs will be addressed as they are discovered.
- If you encounter a bug not listed here, please open an issue on the [[repository](https://github.com/Orion777777777/io_object_mu_continued/issues)](https://github.com/Orion777777777/io_object_mu_continued/issues).