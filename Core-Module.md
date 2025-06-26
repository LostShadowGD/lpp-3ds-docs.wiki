### `Core.checkService`

```lua
bool Core.checkService(string service)
```
Check if a service is accessible or not.

**Sample usage:**
```lua
if Core.checkService("am:u") then
  -- ...
end
```

---

### `Core.execCall`

```lua
int Core.execCall(string syscall, ...)
```
Exec a C syscall.  
[List of available syscalls](https://web.archive.org/web/20230208115154/https://github.com/Rinnegatamante/lpp-3ds/blob/master/source/luaCore.cpp#L73-L109)

**Sample usage:**
```lua
Core.execCall("amInit")
```

---

### `Core.getHandle`

```lua
u32 Core.getHandle(u32 handle)
```
Get an lpp-3ds filehandle starting from a C filehandle.

**Sample usage:**
```lua
file_to_edit = Core.getHandle(my_handle)
```

---

### `Core.readWord`

```lua
u32 Core.readWord(u32 offset)
```
Read 4 bytes from specified offset.

**Sample usage:**
```lua
bytes = Core.readWord(0x800000)
```

---

### `Core.storeWord`

```lua
void Core.storeWord(u32 offset, u32 word)
```
Store 4 bytes to specified offset.

**Sample usage:**
```lua
Core.storeWord(0x800000, 0xDEADBEEF)
```

---

### `Core.alloc`

```lua
void Core.alloc(u32 size)
```
Allocate a memory block.

**Sample usage:**
```lua
Core.alloc(512)
```

---

### `Core.linearAlloc`

```lua
void Core.linearAlloc(u32 size)
```
Allocate a memory block on linear heap.

**Sample usage:**
```lua
Core.linearAlloc(512)
```

---

### `Core.free`

```lua
void Core.free(u32 offset)
```
Frees an allocated memory block.

**Sample usage:**
```lua
Core.free(0x800000)
```

---

### `Core.linearFree`

```lua
void Core.linearFree(u32 offset)
```
Frees an allocated memory block on linear heap.

**Sample usage:**
```lua
Core.linearFree(0x800000)
```