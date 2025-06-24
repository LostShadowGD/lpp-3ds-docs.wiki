### `Network.isWifiEnabled`

```lua
bool Network.isWifiEnabled(void)
```
Check if WiFi is enabled.

**Sample usage:**
```lua
if (Network.isWifiEnabled()) then
  -- ...
end
```

---

### `Network.getMacAddress`

```lua
string Network.getMacAddress(void)
```
Get console MAC address.

**Sample usage:**
```lua
mac = Network.getMacAddress()
```

---

### `Network.getIPAddress`

```lua
string Network.getIPAddress(void)
```
Get LAN IP address.

**Sample usage:**
```lua
mac = Network.getIPAddress()
```

---

### `Network.updateFTP`

```lua
string Network.updateFTP(void)
```
Sets up an FTP server and get last received command.

**Sample usage:**
```lua
cmd = Network.updateFTP()
```

---

### `Network.downloadFile`

```lua
void Network.downloadFile(string url, string filename, [string user_agent], [u8 method], [string post_data])
```
Download a file via HTTP protocol.

**Sample usage:**
```lua
Network.downloadFile("http://rinnegatamante.netsons.org/3DSBriscola.rar", "/3DSBriscola.rar")
```

---

### `Network.requestString`

```lua
string Network.requestString(string url, [string user_agent], [u8 method], [string post_data])
```
Request a string via HTTP protocol.

**Sample usage:**
```lua
string = Network.requestString("http://rinnegatamante.netsons.org/ORGANIZ3D.txt")
```

---

### `Network.sendMail`

```lua
bool Network.sendMail(string to, string subject, string body)
```
Send a mail via HTTP protocol.

**Sample usage:**
```lua
is_mail_sent = Network.sendMail("user@example.com", "Sample e-mail", "This is a sample e-mail.")
```

---

### `Network.getWifiLevel`

```lua
int Network.getWifiLevel(void)
```
Return power level of your WiFi connection (1 to 3).

**Sample usage:**
```lua
lv = Network.getWifiLevel()
```

---

### `Network.addCertificate`

```lua
int Network.addCertificate(string filename)
```
Add a certificate to SSL context.

**Sample usage:**
```lua
Network.addCertificate("/certificate.der")
```