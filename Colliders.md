# Colliders

> ## DISCLAIMER
> ⚠️ This plugin is **pre-alpha and unstable**. Always back up your work before use.

---

## Introduction

Colliders define the **physical collision shapes** of a KSP part. They are invisible in-game but determine how the part interacts with its physical environment (collisions, triggers, wheels...).

The plugin supports four primitive collider types and one mesh collider.

---

## Creating a Collider

The creation panel is located in the 3D View, **Tool** tab (N sidebar) → **Add Mu Collider**.

### Simple Colliders (Object Mode and Edit Mode)

| Button | Type | Description |
|---|---|---|
| **Mesh** | `MU_COL_MESH` | Collider based on mesh geometry (automatic convex hull if vertices are selected) |
| **Sphere** | `MU_COL_SPHERE` | Spherical collider |
| **Capsule** | `MU_COL_CAPSULE` | Capsule collider (cylinder with hemispheres at both ends) |
| **Box** | `MU_COL_BOX` | Box collider (AABB) |

> **Tip:** In **Edit Mode** with selected vertices, the Mesh collider will automatically compute the **convex hull** of the selection.

### Multiple Colliders (Object Mode only)

| Button | Description |
|---|---|
| **From Mesh** | Automatically generates one or more mesh colliders from selected objects |
| **Mesh to Collider** | Converts selected meshes into colliders |

---

## Collider Properties

When a collider object is selected, its properties appear in **Properties → Object → Mu Collider**.

### Common Properties (All Types)

| Property | Description |
|---|---|
| **isTrigger** | If enabled, the collider acts as a trigger (detects collisions without physical response) |
| **separate** | If enabled, the collider is treated as a separate object in the hierarchy |

### Specific Properties

**Sphere**
- `radius`: Sphere radius
- `center`: Offset from the object origin

**Capsule**
- `radius`: Capsule radius
- `height`: Total capsule height
- `direction`: Orientation axis (X, Y, or Z)
- `center`: Center offset

**Box**
- `size`: Dimensions (X, Y, Z)
- `center`: Center offset

**Mesh**
- `isConvex`: Forces the mesh into convex mode (recommended for performance)
- `isTrigger`: Trigger mode
- `separate`: Hierarchy separation
- **Normal Mesh** button: Removes collider status and restores the mesh as normal geometry

**Wheel** *(imported from KSP only)*
- `radius`, `center`, `mass`
- `suspensionDistance`
- Spring and friction parameters (forward / side)

---

## Mesh Collider and Convex Hull

The plugin includes an implementation of **Quickhull** (3D convex hull algorithm). When creating a Mesh collider from selected vertices in Edit Mode, the convex hull is automatically computed from those points.

---

## Recommended Tutorials

- [YouTube — KSP Blender Part Modelling](https://www.youtube.com/watch?v=VJy5cXd04uk)
- [YouTube — KSP Mu Addon Overview](https://www.youtube.com/watch?v=HvMD0rxTifo)