### `Console.new`

```lua
u32 Console.new(Image_id screen)
```
Create a new console.

**Sample usage:**
```lua
console = Console.new(TOP_SCREEN)
```

---

### `Console.clear`

```lua
void Console.clear(u32 console)
```
Clear a console.

**Sample usage:**
```lua
Console.clear(console)
```

---

### `Console.show`

```lua
int Console.show(u32 console)
```
Print content of a console.

**Sample usage:**
```lua
real_wrote_characters = Console.show(console)
```

---

### `Console.append`

```lua
void Console.append(u32 console, string text)
```
Append a text to a console.

**Sample usage:**
```lua
Console.append(console, "Hello world!\n")
```

---

### `Console.destroy`

```lua
void Console.destroy(u32 console)
```
Free a console.

**Sample usage:**
```lua
Console.destroy(console