### `Screen.waitVblankStart`

```lua
void Screen.waitVblankStart(void)
```
Wait Screen Refresh.

**Sample usage:**
```lua
Screen.waitVblankStart()
```

---

### `Screen.flip`

```lua
void Screen.flip(void)
```
Flip screen (Needed for every Screen function).

**Sample usage:**
```lua
Screen.flip()
```

---

### `Screen.debugPrint`

```lua
void Screen.debugPrint(int x, int y, string text, u32 color, Image_id screen_id, [Eye_id] eye)
```
Write a string on screen or image.

**Sample usage:**
```lua
Screen.debugPrint(0, 0, "Hello World", Color.new(255,255,255), TOP_SCREEN)
```

---

### `Screen.refresh`

```lua
void Screen.refresh(void)
```
Refresh screen buffers.

**Sample usage:**
```lua
Screen.refresh()
```

---

### `Screen.clear`

```lua
void Screen.clear(Image_id screen_id)
```
Clear screen.

**Sample usage:**
```lua
Screen.clear(TOP_SCREEN)
```

---

### `Screen.fillRect`

```lua
void Screen.fillRect(int x1, int x2, int y1, int y2, u32 color, Image_id screen_id, [Eye_id] eye)
```
Draw a rectangle.

**Sample usage:**
```lua
Screen.fillRect(5, 20, 5, 40, Color.new(255,0,0), BOTTOM_SCREEN)
```

---

### `Screen.fillEmptyRect`

```lua
void Screen.fillEmptyRect(int x1, int x2, int y1, int y2, u32 color, Image_id screen_id, [Eye_id] eye)
```
Draw a rectangular box.

**Sample usage:**
```lua
Screen.fillEmptyRect(5, 20, 5, 40, Color.new(255,0,0), BOTTOM_SCREEN)
```

---

### `Screen.drawLine`

```lua
void Screen.drawLine(int x1, int x2, int y1, int y2, u32 color, Image_id screen_id, [Eye_id] eye)
```
Draw a line.

**Sample usage:**
```lua
Screen.drawLine(5, 20, 5, 40, Color.new(255,0,0), BOTTOM_SCREEN)
```

---

### `Screen.drawPixel`

```lua
void Screen.drawPixel(int x, int y, u32 color, Image_id screen_id, [Eye_id] eye)
```
Draw a pixel.

**Sample usage:**
```lua
Screen.drawPixel(5, 5, Color.new(255,0,0), BOTTOM_SCREEN)
```

---

### `Screen.getPixel`

```lua
u32 Screen.getPixel(int x, int y, Image_id screen_id, [Eye_id] eye)
```
Get the color of a pixel.

**Sample usage:**
```lua
Screen.getPixel(5, 5, BOTTOM_SCREEN)
```

---

### `Screen.loadImage`

```lua
Image_id Screen.loadImage(string filename)
```
Load a BMP, PNG or JPG image file.

**Sample usage:**
```lua
bitmap = Screen.loadImage("/file.bmp")
```

---

### `Screen.drawImage`

```lua
void Screen.drawImage(int x, int y, Image_id image, Image_id screen_id, [Eye_id] eye)
```
Draw an image.

**Sample usage:**
```lua
Screen.drawImage(10, 20, bitmap, TOP_SCREEN)
```

---

### `Screen.drawPartialImage`

```lua
void Screen.drawPartialImage(int x, int y, int image_x, int image_y, int width, int height, Image_id image, Image_id screen_id, [Eye_id] eye)
```
Draw a part of an image.

**Sample usage:**
```lua
Screen.drawPartialImage(10, 20, 0, 0, 100, 100, bitmap, BOTTOM_SCREEN)
```

---

### `Screen.getImageWidth`

```lua
int Screen.getImageWidth(Image_id image)
```
Get width of an image.

**Sample usage:**
```lua
width = Screen.getImageWidth(bitmap_file)
```

---

### `Screen.getImageHeight`

```lua
int Screen.getImageHeight(Image_id image)
```
Get height of an image.

**Sample usage:**
```lua
height = Screen.getImageHeight(bitmap_file)
```

---

### `Screen.flipImage`

```lua
void Screen.flipImage(Image_id source, Image_id destination)
```
Flip an image.

**Sample usage:**
```lua
Screen.flipImage(image, flipped_image)
```

---

### `Screen.createImage`

```lua
Image_id Screen.createImage(int width, int height, u32 color)
```
Create an empty image.

**Sample usage:**
```lua
image = Screen.createImage(10, 10, Color.new(255,255,255))
```

---

### `Screen.freeImage`

```lua
void Screen.freeImage(Image_id image)
```
Delete an image from memory.

**Sample usage:**
```lua
Screen.freeImage(image)
```

---

### `Screen.saveImage`

```lua
void Screen.saveImage(Image_id image, string file, bool jpg_compression)
```
Save an image as BMP/JPG file.

**Sample usage:**
```lua
Screen.saveImage(image, "/file.bmp", false)
```

---

### `Screen.enable3D`

```lua
void Screen.enable3D(void)
```
Enable stereoscopic 3D.

**Sample usage:**
```lua
Screen.enable3D()
```

---

### `Screen.disable3D`

```lua
void Screen.disable3D(void)
```
Disable stereoscopic 3D.

**Sample usage:**
```lua
Screen.disable3D()
```

---

### `Screen.get3DLevel`

```lua
float Screen.get3DLevel(void)
```
Get current stereoscopic 3D slide level.

**Sample usage:**
```lua
lvl_3d = Screen.get3DLevel()
```