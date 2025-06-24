## I/O Module

### `io.open`

```lua
s64 io.open(string file, int attribute, [u64 extdata_archive], [u32 filesize])
```
Open a file.

**Sample usage:**
```lua
fileStream = io.open("/file.txt", FCREATE)
```

---

### `io.read`

```lua
string io.read(s64 filestream, u64 offset, u64 size)
```
Read from an opened file.

**Sample usage:**
```lua
text = io.read(fileStream, 0, 10)
```

---

### `io.write`

```lua
void io.write(s64 filestream, u64 offset, string text, u64 size)
```
Write a text in an opened file.

**Sample usage:**
```lua
io.write(fileStream, 0, "Text written with LPP", 21)
```

---

### `io.size`

```lua
u64 io.size(s64 filestream)
```
Get size of an opened file.

**Sample usage:**
```lua
size = io.size(fileStream)
```

---

### `io.close`

```lua
void io.close(s64 filestream, [bool extdata_file])
```
Close an opened file.

**Sample usage:**
```lua
io.close(fileStream)
```

---