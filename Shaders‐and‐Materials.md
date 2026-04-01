# Shaders and Materials

> ## DISCLAIMER
> ⚠️ This plugin is **pre-alpha and unstable**. Always back up your work before use.

---

## Introduction

KSP uses its own Unity shaders. The plugin implements a **Mu material** system that allows you to define and configure these shaders directly in Blender, then export them correctly into the `.mu` file.

---

## Mu Shader Panel

Select an object with a material, then go to **Properties → Material → Mu Shader**.

### Main Fields

| Field | Description |
|---|---|
| **Name** | Internal material name in the `.mu` file |
| **Shader Name** | Name of the KSP Unity shader to use (e.g., `KSP/Bumped Specular`) |
| Button | Rebuilds the Blender node tree to match the selected shader |

### Shader Presets

A **presets** menu allows you to quickly load a standard KSP shader configuration. You can also save your own presets using the `+` / `-` buttons next to the menu.

---

## Available KSP Shaders

The plugin includes `.cfg` configuration files for the following KSP shaders:

| Shader | File |
|---|---|
| `KSP/Diffuse` | `diffuse.cfg` |
| `KSP/Specular` | `specular.cfg` |
| `KSP/Bumped` | `bumped.cfg` |
| `KSP/Bumped Specular` | `bumped_specular.cfg` |
| `KSP/Bumped Specular (Mapped)` | `bumped_specular_mapped.cfg` |
| `KSP/Emissive/Bumped Specular` | `emissive_bumped_specular.cfg` |
| `KSP/Emissive/Bumped Specular (Mapped)` | `emissive_bumped_specular_mapped.cfg` |
| `KSP/Emissive/Diffuse` | `emissive_diffuse.cfg` |
| `KSP/Emissive/Specular` | `emissive_specular.cfg` |
| `KSP/Alpha/Cutoff` | `alpha_cutoff.cfg` |
| `KSP/Alpha/Translucent` | `alpha_translucent.cfg` |
| `KSP/Alpha/Translucent Additive` | `alpha_translucent_additive.cfg` |
| `KSP/Alpha/Translucent Specular` | `alpha_translucent_specular.cfg` |
| `KSP/Specular Transparent` | `specular_transparent.cfg` |
| `KSP/Unlit/Texture` | `unlit.cfg` |
| `KSP/Unlit/Color` | `unlit_color.cfg` |
| `KSP/InternalSpace` | `internal_space.cfg` |

---

## Shader Properties

Each shader may expose several categories of properties, displayed as lists in the panel:

| Category | Description |
|---|---|
| **Texture** | Assigned textures (e.g., `_MainTex`, `_BumpMap`, `_Emissive`) with UV `scale` and `offset` |
| **Color** | RGBA color properties (e.g., `_Color`, `_SpecColor`) |
| **Vector** | Vector properties |
| **Float2** | 2-value float properties |
| **Float3** | 3-value float properties |

Each list can be **expanded/collapsed** using the arrow on the left of the title.

---

## Exporting Material to .cfg

The **Export Material to .cfg** button (at the bottom of the Mu Shader panel) exports the active material configuration to a KSP `.cfg` file.

---

## Recommended Tutorials

- [YouTube — KSP Blender Part Modelling](https://www.youtube.com/watch?v=VJy5cXd04uk)
- [YouTube — KSP Mu Addon Overview](https://www.youtube.com/watch?v=HvMD0rxTifo)