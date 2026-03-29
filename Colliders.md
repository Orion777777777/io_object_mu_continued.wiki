# Colliders

Colliders define the **physical shape** of a KSP part — the volume used for collision detection, ground interaction, part connections, and so on.  

The addon provides a dedicated panel to create and configure colliders directly in Blender.

---

## Accessing the Collider Tools

In the **Tool** side panel (press `N` in the 3D viewport), section **"Add Mu Collider"**.  
For more details on Blender panels, see [Tools](Tools.md).

---

## Collider Types

### Single Colliders (Object and Edit mode)

| Type   | Button | Description |
|--------|--------|------------|
| Mesh   | Mesh   | Uses the mesh geometry as the collider. Can be convex or concave. |
| Sphere | Sphere | Sphere defined by a radius and a center. |
| Capsule| Capsule| Capsule (cylinder + two hemispheres) defined by a radius, height, and axis. |
| Box    | Box    | Axis-aligned box defined by a size and a center. |

> For creating colliders from existing meshes, see [Import](Import.md) for importing objects first.

---

## Visualization

Sphere, capsule, box, and wheel colliders are displayed in the 3D viewport as a **wireframe gizmo** (stored in the `collider_gizmos` collection).  
This gizmo updates automatically when you change the collider properties.  

Mesh-type colliders use the object's geometry directly.

---

## QuickHull Algorithm

When using **"From Mesh"**, the addon computes the convex hull of the selected vertices using a Python implementation of the QuickHull algorithm.  
This generates an optimized convex collider from complex geometry.

> For advanced collider operations and batch tools, see [Tools](Tools.md).