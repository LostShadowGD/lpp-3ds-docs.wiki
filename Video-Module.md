### `JPGV.load`

```lua
jpgv_id JPGV.load(string filename)
```
Load a JPGV file.

**Sample usage:**
```lua
jpgv = JPGV.load("/file.jpgv")
```

---

### `JPGV.start`

```lua
void JPGV.start(jpgv_id jpgv, int loop)
```
Start a JPGV video.

**Sample usage:**
```lua
JPGV.start(jpgv, NO_LOOP)
```

---

### `JPGV.draw`

```lua
void JPGV.draw(int x, int y, jpgv_id jpgv, int screen, [bool use3D])
```
Draw JPGV current frame.

**Sample usage:**
```lua
JPGV.draw(0, 0, jpgv, TOP_SCREEN)
```

---

### `JPGV.drawFast`

```lua
void JPGV.drawFast(jpgv_id jpgv, int screen, [bool use3D])
```
Draw fullscreen JPGV current frame in fast mode.

**Sample usage:**
```lua
JPGV.drawFast(jpgv, TOP_SCREEN)
```

---

### `JPGV.unload`

```lua
void JPGV.unload(jpgv_id jpgv)
```
Unload a JPGV file.

**Sample usage:**
```lua
JPGV.unload(jpgv)
```

---

### `JPGV.getFPS`

```lua
u32 JPGV.getFPS(jpgv_id jpgv)
```
Get JPGV framerate.

**Sample usage:**
```lua
fps = JPGV.getFPS(jpgv)
```

---

### `JPGV.getFrame`

```lua
u32 JPGV.getFrame(jpgv_id jpgv)
```
Get JPGV current frame number.

**Sample usage:**
```lua
cur = JPGV.getFrame(jpgv)
```

---

### `JPGV.showFrame`

```lua
void JPGV.showFrame(int x, int y, jpgv_id jpgv, int frame_number, int screen, [Eye_Id] eye)
```
Show a selected frame from JPGV file.

**Sample usage:**
```lua
JPGV.showFrame(0, 0, jpgv, 50, TOP_SCREEN)
```

---

### `JPGV.getSrate`

```lua
u32 JPGV.getSrate(jpgv_id jpgv)
```
Get JPGV audio samplerate.

**Sample usage:**
```lua
samplerate = JPGV.getSrate(jpgv)
```

---

### `JPGV.getSize`

```lua
u32 JPGV.getSize(jpgv_id jpgv)
```
Get JPGV total frame number.

**Sample usage:**
```lua
tot = JPGV.getSize(jpgv)
```

---

### `JPGV.isPlaying`

```lua
bool JPGV.isPlaying(jpgv_id jpgv)
```
Get JPGV playback state.

**Sample usage:**
```lua
if (JPGV.isPlaying(jpgv)) then
  -- ...
end
```

---

### `JPGV.stop`

```lua
void JPGV.stop(jpgv_id jpgv)
```
Stop a JPGV video.

**Sample usage:**
```lua
JPGV.stop(jpgv)
```

---

### `JPGV.pause`

```lua
void JPGV.pause(jpgv_id jpgv)
```
Pause a JPGV video.

**Sample usage:**
```lua
JPGV.pause(jpgv)
```

---

### `JPGV.resume`

```lua
void JPGV.resume(jpgv_id jpgv)
```
Resume a JPGV video.

**Sample usage:**
```lua
JPGV.resume(jpgv)
```