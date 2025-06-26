### `Render.init`

```lua
void Render.init(int w, int h, u32 color)
```
Init 3D Rendering.

**Sample usage:**
```lua
Render.init(400, 240, Color.new(255,255,255))
```

---

### `Render.term`

```lua
void Render.term()
```
Term 3D Rendering.

**Sample usage:**
```lua
Render.term()
```

---

### `Render.createVertex`

```lua
vertex_id Render.createVertex(float x, float y, float z, float tex_x, float tex_y, float norm_x, float norm_y, float norm_z)
```
Creates a vertex.

**Sample usage:**
```lua
vertex = Render.createVertex(1.0, 0.0, 0.0, 1.0, 0.0, 1.0, 0.0, 0.0)
```

---

### `Render.loadModel`

```lua
u32 Render.loadModel(table vertex_table, string texture, color_id ambient, color_id diffuse, color_id specular, float shininess)
```
Load a model from a vertex table.

**Sample usage:**
```lua
my_model = Render.loadModel(vertex_table, "/cube.png", ambient_val, diffuse_val, specular_val, shininess_val)
```

---

### `Render.loadObject`

```lua
u32 Render.loadObject(string filename, string texture, color_id ambient, color_id diffuse, color_id specular, float shininess)
```
Load a model from a obj file.

**Sample usage:**
```lua
my_model = Render.loadObject("/cube.obj", "/cube.png", ambient_val, diffuse_val, specular_val, shininess_val)
```

---

### `Render.unloadModel`

```lua
void Render.unloadModel(u32 model_id)
```
Free a loaded model.

**Sample usage:**
```lua
Render.unloadModel(my_model)
```

---

### `Render.initBlend`

```lua
void Render.initBlend(screen_id screen, [eye_id eye])
```
Init blending phase.

**Sample usage:**
```lua
Render.initBlend(TOP_SCREEN, LEFT_EYE)
```

---

### `Render.termBlend`

```lua
void Render.termBlend()
```
Term blending phase.

**Sample usage:**
```lua
Render.termBlend()
```

---

### `Render.drawModel`

```lua
void Render.drawModel(u32 model_id, float x, float y, float z, float angle_x, float angle_y)
```
Draws a loaded model.

**Sample usage:**
```lua
Render.drawModel(my_model, 0.5, 0.5, -2.0, 1.0, 1.0)
```

---

### `Render.createColor`

```lua
color_id Render.createColor(float r, float g, float b, float a)
```
Create a Render color.

**Sample usage:**
```lua
my_color = Render.createColor(1.0, 1.0, 1.0, 1.0)
```

---

### `Render.convertColorFrom`

```lua
color_id Render.convertColorFrom(u32 color)
```
Convert a Color module color to a Render one.

**Sample usage:**
```lua
my_color = Render.convertColorFrom(Color.new(255,255,255))
```

---

### `Render.setLightColor`

```lua
void Render.setLightColor(color_id color)
```
Set vertex shader light color.

**Sample usage:**
```lua
Render.setLightColor(my_color)
```

---

### `Render.setLightSource`

```lua
void Render.setLightSource(float x, float y, float z)
```
Set vertex shader light position.

**Sample usage:**
```lua
Render.setLightSource(0.0, -1.0, 0.0)
```

---

### `Render.useMaterial`

```lua
void Render.useMaterial(u32 model, color_id ambient, color_id diffuse, color_id specular, float shininess)
```
Set material attributes for a loaded model.

**Sample usage:**
```lua
Render.useMaterial(model, ambient_val, diffuse_val, specular_val, shininess_val)
```

---

### `Render.useTexture`

```lua
void Render.useTexture(u32 model, string texture)
```
Set a texture for a loaded model.

**Sample usage:**
```lua
Render.useTexture(model, "/texture.png")