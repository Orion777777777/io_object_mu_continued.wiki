<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Shaders and Materials</h1>
<p>KSP uses its own set of shaders that differ from standard Blender materials. The addon provides a <strong>Mu Shader</strong> panel in the <strong>Material Properties</strong> that lets you assign KSP shaders to your materials. These shader assignments are what gets written into the <code>.mu</code> file on export.</p>
<hr>
<h2>The Mu Shader Panel</h2>
<p>Found in <strong>Material Properties &gt; Mu Shader</strong> (visible when a material is selected).</p>

Field | Description
-- | --
Shader Presets menu | Apply a built-in KSP shader preset to quickly configure all properties
Name | Internal material name written to the .mu file
Shader Name | The KSP shader string (e.g. KSP/Bumped Specular)
Rebuild button | Reconstructs the Blender node tree to match the selected KSP shader


<hr>
<h2>Workflow</h2>
<ol>
<li>Select your mesh object and go to <strong>Material Properties</strong></li>
<li>Create or select a material</li>
<li>Open the <strong>Mu Shader</strong> panel</li>
<li>Select a preset from the <strong>Shader Presets</strong> dropdown (requires [[Preferences#installing-presets|preset installation]])</li>
<li>Adjust shader name, textures, and colors as needed</li>
<li>Export the part with [[Exporting|Export Mu]]</li>
</ol>
<blockquote>
<p><strong>Note:</strong> The Blender material node tree is rebuilt automatically when you apply a preset or click the <strong>Rebuild</strong> button. The node tree is for preview only — what actually gets written to the <code>.mu</code> is the KSP shader configuration in the Mu Shader panel.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>