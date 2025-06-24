### `Graphics.init`

```lua
void Graphics.init(void)
```
Init GPU.

**Sample usage:**
```lua
Graphics.init()
```

---

### `Graphics.term`

```lua
void Graphics.term(void)
```
Term GPU.

**Sample usage:**
```lua
Graphics.term()
```

---

### `Graphics.initBlend`

```lua
void Graphics.initBlend(int screen, [int side])
```
Init GPU blending.

**Sample usage:**
```lua
Graphics.initBlend(TOP_SCREEN)
```

---

### `Graphics.termBlend`

```lua
void Graphics.termBlend(void)
```
Term GPU blending.

**Sample usage:**
```lua
Graphics.termBlend()
```

---

### `Graphics.loadImage`

```lua
u32 Graphics.loadImage(string filename)
```
Load an image as GPU texture.

**Sample usage:**
```lua
texture = Graphics.loadImage("/file.png")
```

---

### `Graphics.freeImage`

```lua
void Graphics.freeImage(u32 texture)
```
Free a GPU texture.

**Sample usage:**
```lua
Graphics.freeImage(texture)
```

---

### `Graphics.flip`

```lua
void Graphics.flip()
```
Swap GPU screens.

**Sample usage:**
```lua
Graphics.flip()
```

---

### `Graphics.drawImage`

```lua
void Graphics.drawImage(float x, float y, int texture, [u32 color])
```
Blit a GPU texture.

**Sample usage:**
```lua
Graphics.drawImage(5, 5, texture)
```

---

### `Graphics.drawPartialImage`

```lua
void Graphics.drawPartialImage(float x, float y, int img_x, int img_y, float width, float height, int texture, [u32 color])
```
Blit a part of a GPU texture.

**Sample usage:**
```lua
Graphics.drawPartialImage(5, 5, 0, 10, 100, 100, texture)
```

---

### `Graphics.drawRotateImage`

```lua
void Graphics.drawRotateImage(float x, float y, int texture, float radius, [u32 color])
```
Blit a rotated GPU texture.

**Sample usage:**
```lua
Graphics.drawRotateImage(5, 5, texture, 0.5)
```

---

### `Graphics.drawScaleImage`

```lua
void Graphics.drawScaleImage(float x, float y, int texture, float scale_x, float scale_y, [u32 color])
```
Blit a scaled GPU texture.

**Sample usage:**
```lua
Graphics.drawScaleImage(5, 5, texture, 0.5, 0.6)
```

---

### `Graphics.drawImageExtended`

```lua
void Graphics.drawImageExtended(float x, float y, int img_x, int img_y, float width, float height, float radius, float scale_x, float scale_y, int texture, [u32 color])
```
Blit a GPU texture with custom settings.

**Sample usage:**
```lua
Graphics.drawImageExtended(5, 10, 0, 0, 100, 150, 0.8, 0.9, 0.97, texture)
```

---

### `Graphics.fillRect`

```lua
void Graphics.fillRect(float x1, float x2, float y1, float y2, u32 color)
```
Blit a rectangle using GPU.

**Sample usage:**
```lua
Graphics.fillRect(0, 10, 0, 10, Color.new(255,255,255))
```

---

### `Graphics.fillEmptyRect`

```lua
void Graphics.fillEmptyRect(float x1, float x2, float y1, float y2, u32 color)
```
Blit an empty rectangle using GPU.

**Sample usage:**
```lua
Graphics.fillEmptyRect(0, 10, 0, 10, Color.new(255,255,255))
```

---

### `Graphics.drawLine`

```lua
void Graphics.drawLine(float x1, float x2, float y1, float y2, u32 color)
```
Blit a line using GPU.

**Sample usage:**
```lua
Graphics.drawLine(0, 10, 0, 10, Color.new(255,255,255))
```

---

### `Graphics.drawCircle`

```lua
void Graphics.drawCircle(float x1, float x2, int radius, u32 color)
```
Blit a circle using GPU.

**Sample usage:**
```lua
Graphics.drawCircle(0, 10, 1, Color.new(255,255,255))
```

---

### `Graphics.getImageWidth`

```lua
int Graphics.getImageWidth(int texture)
```
Returns width of a loaded GPU texture.

**Sample usage:**
```lua
width = Graphics.getImageWidth(texture)
```

---

### `Graphics.getImageHeight`

```lua
int Graphics.getImageHeight(int texture)
```
Returns height of a loaded GPU texture.

**Sample usage:**
```lua
width = Graphics.getImageHeight(texture)
```

---

### `Graphics.convertFrom`

```lua
int Graphics.convertFrom(int image)
```
Convert a CPU image to a GPU texture.

**Sample usage:**
```lua
gpu_text = Graphics.convertFrom(my_img)
```

---

### `Graphics.getPixel`

```lua
u32 Graphics.getPixel(int x, int y, int texture)
```
Get the color of a pixel.

**Sample usage:**
```lua
Graphics.getPixel(5, 5, my_img)
```

---

### `Graphics.setViewport`

```lua
u32 Graphics.setViewport(int x, int y, int w, int h, view_id viewmode)
```
Set GPU scene viewport.

**Sample usage:**
```lua
Graphics.setViewport(5, 5, 310, 230,