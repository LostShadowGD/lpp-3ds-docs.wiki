### `Controls.read`

```lua
u32 Controls.read(void)
```
Read controls input.

**Sample usage:**
```lua
pad = Controls.read()
```

---

### `Controls.check`

```lua
bool Controls.check(u32 controls, u32 button)
```
Check if a button is pressed.

**Sample usage:**
```lua
if (Controls.check(Controls.read(), KEY_A)) then
  -- ...
end
```

---

### `Controls.readCirclePad`

```lua
int, int Controls.readCirclePad(void)
```
Get X, Y position of Circle Pad.

**Sample usage:**
```lua
x, y = Controls.readCirclePad()
```

---

### `Controls.readCstickPad`

```lua
int, int Controls.readCstickPad(void)
```
Get X, Y position of Circle Pad Pro.

**Sample usage:**
```lua
x, y = Controls.readCstickPad()
```

---

### `Controls.readTouch`

```lua
int, int Controls.readTouch(void)
```
Get X, Y position of touchscreen pixel.

**Sample usage:**
```lua
x, y = Controls.readTouch()
```

---

### `Controls.getVolume`

```lua
int Controls.getVolume(void)
```
Get current console volume.

**Sample usage:**
```lua
vol = Controls.getVolume()
```

---

### `Controls.headsetStatus`

```lua
bool Controls.headsetStatus(void)
```
Check if headset is inserted.

**Sample usage:**
```lua
if Controls.headsetStatus() then
  -- ...
end
```

---

### `Controls.shellStatus`

```lua
bool Controls.shellStatus(void)
```
Check if shell is opened.

**Sample usage:**
```lua
if Controls.shellStatus() then
  -- ...
end
```

---

### `Controls.enableScreen`

```lua
void Controls.enableScreen(screen_id screen)
```
Power on a screen.

**Sample usage:**
```lua
Controls.enableScreen(TOP_SCREEN)
```

---

### `Controls.disableScreen`

```lua
void Controls.disableScreen(screen_id screen)
```
Power off a screen.

**Sample usage:**
```lua
Controls.disableScreen(TOP_SCREEN)
```

---

### `Controls.enableGyro`

```lua
void Controls.enableGyro(void)
```
Enable Gyroscope.

**Sample usage:**
```lua
Controls.enableGyro()
```

---

### `Controls.disableGyro`

```lua
void Controls.disableGyro(void)
```
Disable Gyroscope.

**Sample usage:**
```lua
Controls.disableGyro()
```

---

### `Controls.enableAccel`

```lua
void Controls.enableAccel(void)
```
Enable Accelerometer.

**Sample usage:**
```lua
Controls.enableAccel()
```

---

### `Controls.disableAccel`

```lua
void Controls.disableAccel(void)
```
Disable Accelerometer.

**Sample usage:**
```lua
Controls.disableAccel()
```

---

### `Controls.readGyro`

```lua
int, int, int Controls.readGyro(void)
```
Reads Gyroscope status.

**Sample usage:**
```lua
x, y, z = Controls.readGyro()
```

---

### `Controls.readAccel`

```lua
int, int, int Controls.readAccel(void)
```
Reads Accelerometer status.

**Sample usage:**
```lua
x, y, z = Controls.readAccel()