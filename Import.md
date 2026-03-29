<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Importing .mu Files</h1>
<p>The <code>.mu</code> format is KSP's native binary model format. The addon lets you load these files directly into Blender.</p>
<hr>
<h2>Accessing the Importer</h2>
<p><strong>File → Import → Mu (.mu)</strong></p>
<hr>
<h2>Import Options</h2>
<p>A file browser dialog opens with the following options:</p>

Option | Description
-- | --
Create Colliders | Also imports the physics colliders from the model. Disable to import only visual elements and the object hierarchy. Enabled by default.
Force Armature | Forces the use of an armature to represent the model hierarchy, even if the file doesn't contain one.
Force Invisible Mesh | Forces the creation of mesh objects for sub-objects that have no renderer (normally skipped).


<hr>
<h2>What Gets Imported</h2>
<p>The addon attempts to import:</p>
<ul>
<li><strong>Meshes</strong> with UV maps and vertex groups</li>
<li><strong>Textures</strong> and <strong>materials</strong> (converted to Blender shader nodes)</li>
<li><strong>Armatures</strong> and <strong>skinning</strong> (bone-based deformation)</li>
<li><strong>Animations</strong> (converted to Blender actions)</li>
<li><strong>Cameras</strong> and <strong>lights</strong></li>
<li><strong>Colliders</strong> (if the option is enabled)</li>
<li><strong>Particles</strong> (converted to Blender particle systems)</li>
<li>KSP <strong>tags and layers</strong> (stored in each object's <code>muproperties</code>)</li>
<li><strong>Attach nodes</strong> (<code>node_*</code> objects) — represented as empties with a single arrow display type, oriented along the Z axis</li>
</ul>
<hr>
<h2>Behavior After Import</h2>
<ul>
<li>The imported object is placed at the <strong>3D cursor</strong> position.</li>
<li>The object is <strong>selected and active</strong> after import.</li>
<li>Objects are imported into the <strong>currently active collection</strong>.</li>
<li>Object names ending with <code>∧</code> are an internal naming convention to prevent Blender's duplicate name extension — this is expected behavior.</li>
</ul>
<hr>
<h2>Known Limitations</h2>
<ul>
<li><strong>Normals and tangents</strong> may be missing or incorrect.</li>
<li><strong>UV mismatches</strong> can occur on complex models.</li>
<li>Some animations are imported incompletely (see [[Known Issues|Known-Issues]]).</li>
<li>Import is considered <strong>reliable for static meshes</strong>, but remains experimental for complex animated models.</li>
</ul>
<hr>
<h2>Video Tutorials</h2>
<p>These tutorials (made for the original addon) are still largely applicable:</p>
<ul>
<li><a href="https://www.youtube.com/watch?v=VJy5cXd04uk">Tutorial 1</a></li>
<li><a href="https://www.youtube.com/watch?v=HvMD0rxTifo">Tutorial 2</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Importing .mu Files

The `.mu` format is KSP's native binary model format. The addon lets you load these files directly into Blender.

---

## Accessing the Importer

**File → Import → Mu (.mu)**

---

## Import Options

A file browser dialog opens with the following options:

| Option | Description |
|--------|-------------|
| **Create Colliders** | Also imports the physics colliders from the model. Disable to import only visual elements and the object hierarchy. Enabled by default. |
| **Force Armature** | Forces the use of an armature to represent the model hierarchy, even if the file doesn't contain one. |
| **Force Invisible Mesh** | Forces the creation of mesh objects for sub-objects that have no renderer (normally skipped). |

---

## What Gets Imported

The addon attempts to import:

- **Meshes** with UV maps and vertex groups
- **Textures** and **materials** (converted to Blender shader nodes)
- **Armatures** and **skinning** (bone-based deformation)
- **Animations** (converted to Blender actions)
- **Cameras** and **lights**
- **Colliders** (if the option is enabled)
- **Particles** (converted to Blender particle systems)
- KSP **tags and layers** (stored in each object's `muproperties`)
- **Attach nodes** (`node_*` objects) — represented as empties with a single arrow display type, oriented along the Z axis

---

## Behavior After Import

- The imported object is placed at the **3D cursor** position.
- The object is **selected and active** after import.
- Objects are imported into the **currently active collection**.
- Object names ending with `∧` are an internal naming convention to prevent Blender's duplicate name extension — this is expected behavior.

---

## Known Limitations

- **Normals and tangents** may be missing or incorrect.
- **UV mismatches** can occur on complex models.
- Some animations are imported incompletely (see [[Known Issues|Known-Issues]]).
- Import is considered **reliable for static meshes**, but remains experimental for complex animated models.

---

## Video Tutorials

These tutorials (made for the original addon) are still largely applicable:

- [[Tutorial 1](https://www.youtube.com/watch?v=VJy5cXd04uk)](https://www.youtube.com/watch?v=VJy5cXd04uk)
- [[Tutorial 2](https://www.youtube.com/watch?v=HvMD0rxTifo)](https://www.youtube.com/watch?v=HvMD0rxTifo)