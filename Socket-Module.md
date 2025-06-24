### `Socket.init`

```lua
void Socket.init(void)
```
Init socketing system.

**Sample usage:**
```lua
Socket.init()
```

---

### `Socket.term`

```lua
void Socket.term(void)
```
Term socketing system.

**Sample usage:**
```lua
Socket.term()
```

---

### `Socket.createServerSocket`

```lua
int Socket.createServerSocket(int port)
```
Create a server socket.

**Sample usage:**
```lua
server_id = Socket.createServerSocket(5000)
```

---

### `Socket.connect`

```lua
int Socket.connect(string host, int port, [bool use_ssl])
```
Create a client socket and connect it to the host.

**Sample usage:**
```lua
client_id = Socket.connect("192.168.1.71", 5000)
```

---

### `Socket.send`

```lua
void Socket.send(int sock_id, string text)
```
Send a message.

**Sample usage:**
```lua
Socket.send(client_id, "Hello Network World!")
```

---

### `Socket.receive`

```lua
string Socket.receive(int sock_id, int size)
```
Receive a message.

**Sample usage:**
```lua
msg = Socket.receive(client_id, 256)
```

---

### `Socket.accept`

```lua
int Socket.accept(int sock_id)
```
Search for connections (Server sockets).

**Sample usage:**
```lua
client_id = Socket.accept(server_id)
```

---

### `Socket.close`

```lua
void Socket.close(int sock_id)
```
Close a socket.

**Sample usage:**
```lua