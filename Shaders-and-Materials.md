# Shaders and Materials

<details>
<summary><strong>Overview</strong></summary>

KSP uses its own set of shaders that differ from standard Blender materials.  
The addon provides a **Mu Shader** panel in the **Material Properties** that lets you assign KSP shaders to your materials.

These shader assignments are what gets written into the `.mu` file on export.

</details>

---

## The Mu Shader Panel

<details>
<summary><strong>Show details</strong></summary>

Found in **Material Properties > Mu Shader** (visible when a material is selected).

| Field | Description |
|------|------------|
| Shader Presets menu | Apply a built-in KSP shader preset to quickly configure all properties |
| Name | Internal material name written to the .mu file |
| Shader Name | The KSP shader string (e.g. KSP/Bumped Specular) |
| Rebuild button | Reconstructs the Blender node tree to match the selected KSP shader |

</details>

---

## Workflow

<details>
<summary><strong>Show steps</strong></summary>

1. Select your mesh object and go to **Material Properties**
2. Create or select a material
3. Open the **Mu Shader** panel
4. Select a preset from the **Shader Presets** dropdown (requires [[Preferences#installing-presets\|preset installation]])
5. Adjust shader name, textures, and colors as needed
6. Export the part with [[Exporting\|Export Mu]]

> **Note:**  
> The Blender material node tree is rebuilt automatically when you apply a preset or click the **Rebuild** button.  
> The node tree is for preview only — what actually gets written to the `.mu` is the KSP shader configuration in the Mu Shader panel.

</details>