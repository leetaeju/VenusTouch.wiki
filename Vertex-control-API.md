# Vertex control API
Vertex controlling scripts are in <code>0_Scripts/Editable</code>  
Before use them, you need Editable tag and layer in Unity editor.  
<pre><code>EditableThing
└─ EditableVertex
└─ EditableLine
EditableObject
IUpdatable</pre></code>

<code>EditableThing</code> is abstract parent of <code>EditableVertex</code>, <code>EditableLine</code>  
<code>EditableVertex</code> and <code>EditableLine</code> actually represent controllable elements.  
<code>EditableObject</code> is object that contains editable vertices and lines.  
And through <code>IUpdatable</code>, rendering information is updated.  
  
You don't need to create <code>EditableVertex</code> and <code>EditableLine</code> your own.  
Just put <code>EditableObject</code> script to whatever you want control.  
After that, call <code>Init()</code> of <code>EditableObject</code>. Thats all.  

<pre><code>private void Awake(){
    EditableObject eObject = addComponent&lt;EditableObject&gt;();
    eObject.Init();
}</code></pre>