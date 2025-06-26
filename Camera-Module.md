### `Camera.init`

```lua
void Camera.init(screen_id screen, cam_id camera, photo_id photo_mode, [bool is3D])
```
Initialize camera.

**Sample usage:**
```lua
Camera.init(TOP_SCREEN, OUTER_CAM, PHOTO_MODE_NORMAL, false)
```

---

### `Camera.getOutput`

```lua
void Camera.getOutput(void)
```
Print camera output on screen.

**Sample usage:**
```lua
Camera.getOutput()
```

---

### `Camera.takePhoto`

```lua
void Camera.takePhoto(string filename, res_value resolution, [bool jpg_compression])
```
Take a photo with the camera.

**Sample usage:**
```lua
Camera.takePhoto("/file.jpg", VGA_RES, true)
```

---

### `Camera.takeImage`

```lua
u32 Camera.takeImage()
```
Take an image with the camera.

**Sample usage:**
```lua
my_img = Camera.takeImage()
```

---

### `Camera.term`

```lua
void Camera.term()
```
Terminate camera.

**Sample usage:**
```lua
Camera.term()