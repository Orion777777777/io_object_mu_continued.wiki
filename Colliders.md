<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Colliders</h1>
<p>Colliders define the <strong>physical shape</strong> of a KSP part — the volume used for collision detection, ground interaction, part connections, and so on.</p>
<p>The addon provides a dedicated panel to create and configure colliders directly in Blender.</p>
<hr>
<h2>Accessing the Collider Tools</h2>
<p>In the <strong>Tool</strong> side panel (press <code>N</code> in the 3D viewport), section <strong>"Add Mu Collider"</strong>.</p>
<hr>
<h2>Collider Types</h2>
<h3>Single Colliders (Object and Edit mode)</h3>

Type | Button | Description
-- | -- | --
Mesh | Mesh | Uses the mesh geometry as the collider. Can be convex or concave.
Sphere | Sphere | Sphere defined by a radius and a center.
Capsule | Capsule | Capsule (cylinder + two hemispheres) defined by a radius, height and axis.
Box | Box | Axis-aligned box defined by a size and a center.


<hr>
<h2>Visualization</h2>
<p>Sphere, capsule, box and wheel colliders are displayed in the 3D viewport as a <strong>wireframe gizmo</strong> (stored in the <code>collider_gizmos</code> collection). This gizmo updates automatically when you change the collider properties.</p>
<p>Mesh-type colliders use the object's geometry directly.</p>
<hr>
<h2>QuickHull Algorithm</h2>
<p>When using <strong>"From Mesh"</strong>, the addon computes the convex hull of the selected vertices using a Python implementation of the QuickHull algorithm. This generates an optimized convex collider from complex geometry.</p></body></html><!--EndFragment-->
</body>
</html>