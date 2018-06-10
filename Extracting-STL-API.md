# Extracting STL API
This module helps extracting Unity object as STL file.  
You can find <code>STLExporter</code> script in <code>0_Scripts/Exporting</code>  
Set parent to all meshes you want combine, then call <code>ExportMesh()</code>  
  
Or you can use <code>MeshToFile</code> directly.
<pre><code>public void OnClick(){
    // Export mesh to STL file
    Mesh mesh = GetComponent&lt;MeshFilter&gt;().mesh;
    GetComponent&lt;STLExporter&gt;().MeshToFile(mesh, "AmazingModel.stl");
}
</code></pre>  

<b>And beware of coordinate system;</b> most of 3D viewer application uses right-handed coordinate system,  
while Unity uses left-handed. If you want avoid this reversing, you have to change coordinate system.  
  
This can be achieved easy by reverse Z axis.  
<pre><code>// Have to modify all of them
writer.Write(-v[a].z);
writer.Write(v[a].x);
writer.Write(v[a].y);

writer.Write(-v[b].z);
writer.Write(v[b].x);
writer.Write(v[b].y);</code></pre>
