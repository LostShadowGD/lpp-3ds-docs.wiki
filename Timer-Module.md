### `Timer.new`

```lua
u32 Timer.new(void)
```
Create a new timer.

**Sample usage:**
```lua
timer = Timer.new()
```

---

### `Timer.getTime`

```lua
u32 Timer.getTime(u32 timer)
```
Returns time in milliseconds of timer object.

**Sample usage:**
```lua
time = Timer.getTime(timer)
```

---

### `Timer.destroy`

```lua
void Timer.destroy(u32 timer)
```
Free a timer object.

**Sample usage:**
```lua
Timer.destroy(timer)
```

---

### `Timer.reset`

```lua
void Timer.reset(u32 timer)
```
Reset time of a timer object.

**Sample usage:**
```lua
Timer.reset(timer)
```

---

### `Timer.pause`

```lua
void Timer.pause(u32 timer)
```
Pause a timer object.

**Sample usage:**
```lua
Timer.pause(timer)
```

---

### `Timer.resume`

```lua
void Timer.resume(u32 timer)
```
Resume a timer object.

**Sample usage:**
```lua
Timer.resume(timer)
```

---

### `Timer.isPlaying`

```lua
bool Timer.isPlaying(u32 timer)
```
Check if a timer is paused or not.

**Sample usage:**
```lua
if Timer.isPlaying(timer) then
  --