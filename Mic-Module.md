### `Mic.start`

```lua
void Mic.start(int seconds, int samplerate)
```
Start recording with microphone.

**Sample usage:**
```lua
Mic.start(10, 32730)
```

---

### `Mic.stop`

```lua
wav_id Mic.stop(void)
```
Stop recording and get recorded sound.

**Sample usage:**
```lua
sound = Mic.stop()
```

---

### `Mic.isRecording`

```lua
bool Mic.isRecording(void)
```
Check if microphone is still recording.

**Sample usage:**
```lua
if Mic.isRecording() then
  -- ...
end
```

---

### `Mic.pause`

```lua
void Mic.pause(void)
```
Pause microphone.

**Sample usage:**
```lua
Mic.pause()
```

---

### `Mic.resume`

```lua
void Mic.resume(void)
```
Resume microphone.

**Sample usage:**