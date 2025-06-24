### `Color.new`

```lua
u32 Color.new(int r, int g, int b, [int a])
```
Create a new RGB or RGBA color.

**Sample usage:**
```lua
red = Color.new(255, 0, 0)
```

---

### `Color.getR`

```lua
int Color.getR(u32 color)
```
Get R value of a color.

**Sample usage:**
```lua
red_value = Color.getR(Color.new(255, 0, 0))
```

---

### `Color.getG`

```lua
int Color.getG(u32 color)
```
Get G value of a color.

**Sample usage:**
```lua
green_value = Color.getG(Color.new(255, 0, 0))
```

---

### `Color.getB`

```lua
int Color.getB(u32 color)
```
Get B value of a color.

**Sample usage:**
```lua
blue_value = Color.getB(Color.new(255, 0, 0))
```

---

### `Color.getA`

```lua
int Color.getA(u32 color)
```
Get A value of a color.

**Sample usage:**
```lua
alpha_value = Color.getA(Color.new(255, 0, 0))
```

---

### `Color.convertFrom`

```lua
int Color.convertFrom(color_id color)
```
Convert a Render color to a Color one.

**Sample usage:**
```lua
clr = Color.convertFrom(Render.createColor(1.0, 1.0, 1.0, 1.0))