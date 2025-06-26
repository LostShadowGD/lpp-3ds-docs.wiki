### `Sound.init`

```lua
void Sound.init(void)
```
Initialize sound system.

**Sample usage:**
```lua
Sound.init()
```

---

### `Sound.term`

```lua
void Sound.term(void)
```
Terminate sound system.

**Sample usage:**
```lua
Sound.term()
```

---

### `Sound.openWav`

```lua
wav_id Sound.openWav(string filename, [bool use_streaming])
```
Open a WAV file.

**Sample usage:**
```lua
wav = Sound.openWav("/file.wav", false)
```

---

### `Sound.openAiff`

```lua
wav_id Sound.openAiff(string filename, [bool use_streaming])
```
Open an AIFF/AIF file.

**Sample usage:**
```lua
aiff = Sound.openAiff("/file.aiff", true)
```

---

### `Sound.openOgg`

```lua
wav_id Sound.openOgg(string filename, [bool use_streaming])
```
Open an OGG file.

**Sample usage:**
```lua
wav = Sound.openOgg("/file.ogg", true)
```

---

### `Sound.updateStream`

```lua
void Sound.updateStream()
```
Update buffer for a sound stream.

**Sample usage:**
```lua
Sound.updateStream()
```

---

### `Sound.isPlaying`

```lua
bool Sound.isPlaying(wav_id wav_file)
```
Get sound playing state.

**Sample usage:**
```lua
if Sound.isPlaying(wav) then
  -- ...
end
```

---

### `Sound.play`

```lua
void Sound.play(wav_id wav_file, int loop)
```
Play a loaded sound.

**Sample usage:**
```lua
Sound.play(wav, NO_LOOP)
```

---

### `Sound.close`

```lua
void Sound.close(wav_id wav_file)
```
Close and free a loaded sound.

**Sample usage:**
```lua
Sound.close(wav)
```

---

### `Sound.pause`

```lua
void Sound.pause(wav_id wav_file)
```
Pause a sound.

**Sample usage:**
```lua
Sound.pause(wav)
```

---

### `Sound.resume`

```lua
void Sound.resume(wav_id wav_file)
```
Resume a sound.

**Sample usage:**
```lua
Sound.resume(wav)
```

---

### `Sound.saveWav`

```lua
void Sound.saveWav(wav_id wav_file, string filename)
```
Save a sound as WAV file.

**Sample usage:**
```lua
Sound.saveWav(sound, "/test.wav")
```

---

### `Sound.getTotalTime`

```lua
int Sound.getTotalTime(wav_id wav_file)
```
Get total time of a sound.

**Sample usage:**
```lua
time = Sound.getTotalTime(wav_file)
```

---

### `Sound.getTime`

```lua
int Sound.getTime(wav_id wav_file)
```
Get current time of a sound.

**Sample usage:**
```lua
time = Sound.getTime(wav_file)
```

---

### `Sound.getSrate`

```lua
int Sound.getSrate(wav_id wav_file)
```
Get samplerate of a sound.

**Sample usage:**
```lua
samplerate = Sound.getSrate(wav_file)
```

---

### `Sound.getTitle`

```lua
string Sound.getTitle(wav_id wav_file)
```
Get title of a sound.

**Sample usage:**
```lua
title = Sound.getTitle(wav_file)
```

---

### `Sound.getAuthor`

```lua
string Sound.getAuthor(wav_id wav_file)
```
Get author of a sound.

**Sample usage:**
```lua
author = Sound.getAuthor(wav_file)
```

---

### `Sound.getType`

```lua
int Sound.getType(wav_id wav_file)
```
Get audiotype of a sound. (1 = Mono, 2 = Stereo)

**Sample usage:**
```lua
atype = Sound.getType(wav_file)
```

---

### `Sound.getService`

```lua
string Sound.getService(void)
```
Returns used audio service.

**Sample usage:**
```lua
srv = Sound.getService()
```