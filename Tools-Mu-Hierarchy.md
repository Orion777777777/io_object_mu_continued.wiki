# Mu Hierarchy Tools

> ## DISCLAIMER
> ⚠️ This plugin is **pre-alpha and unstable**. Always back up your work before use.

---

## Access

These tools are available in the 3D View, **Tool** tab (N sidebar) → **Mu Hierarchy**.

They are only available in **Object Mode**.

---

## Apply Scale

**Button: Apply Scale**

Applies the scale of the active object (and its hierarchy) in a way compatible with KSP. KSP and Unity use different axis conventions than Blender; this tool properly handles the conversion to avoid deformation during export.

> Use this if your model has non-unit scale values (different from 1.0) that you want to "bake" into the geometry before export.

---

## Clear Inverse

**Button: Clear Inverse**

Clears parent inverse transformations on selected objects. Useful when objects have inverse parent transforms that could create inconsistencies in the hierarchy during export.

---

## Measure Wing

**Button: Measure Wing**

Calculates and displays the **aerodynamic properties** of a selected wing (surface area, wingspan, aspect ratio, etc.) in Blender’s Info panel. These values can then be used to fill in wing parameters in a KSP `.cfg` file (module `FARControllableSurface` or stock wing module).

---

## Recommended Tutorials

- [YouTube — KSP Blender Part Modelling](https://www.youtube.com/watch?v=VJy5cXd04uk)
- [YouTube — KSP Mu Addon Overview](https://www.youtube.com/watch?v=HvMD0rxTifo)