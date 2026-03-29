<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Shaders &amp; Materials</h1>
<p>KSP uses its own Unity-based shaders. The addon lets you configure them directly in Blender through a dedicated panel, and converts them into Blender shader nodes for viewport preview.</p>
<hr>
<h2>The Mu Shader Panel</h2>
<p>The <strong>"Mu Shader"</strong> panel is available in the material properties (<strong>Material Properties</strong> tab, sphere icon).</p>
<p>It is visible whenever a material is assigned to the active object.</p>
<hr>
<h2>Panel Interface</h2>
<h3>Header</h3>
<ul>
<li><strong>Preset menu</strong> — select a pre-configured KSP shader from the list.</li>
<li><strong>+/− buttons</strong> — save or delete custom presets.</li>
</ul>
<h3>Main Properties</h3>

Field | Description
-- | --
Name | Material name as it will be written into the .mu file.
Shader Name | KSP shader name (e.g. KSP/Bumped Specular). Edit this field then click the 🔄 button to rebuild the corresponding node tree.


<hr>
<h2>How It Works Internally</h2>
<p>When you select a shader or click the 🔄 button:</p>
<ol>
<li>The addon reads the <code>.cfg</code> file corresponding to the shader.</li>
<li>It builds a Blender <strong>node tree</strong> that visually approximates the KSP render.</li>
<li>The properties (textures, colors…) configured in the panel are applied to the nodes.</li>
</ol>
<blockquote>
<p>⚠️ The Blender viewport render is an approximation. The final result in-game may differ depending on KSP's rendering engine.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>