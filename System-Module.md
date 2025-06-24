### `System.exit`

```lua
void System.exit(void)
```
Exit homebrew and returns to Homebrew Menu.

**Sample usage:**
```lua
System.exit()
```

---

### `System.getFirmware`

```lua
u8, u8, u8 System.getFirmware(void)
```
Returns firmware version.

**Sample usage:**
```lua
major, minor, revision = System.getFirmware()
```

---

### `System.getKernel`

```lua
u8, u8, u8 System.getKernel(void)
```
Returns kernel version.

**Sample usage:**
```lua
major, minor, revision = System.getKernel()
```

---

### `System.getRegion`

```lua
int System.getRegion(void)
```
Get console region (1 = USA, 2 = EUR, Other = JPN).

**Sample usage:**
```lua
reg = System.getRegion()
```

---

### `System.getUsername`

```lua
string System.getUsername(void)
```
Returns console user username.

**Sample usage:**
```lua
user = System.getUsername()
```

---

### `System.getBirthday`

```lua
u8, u8 System.getBirthday(void)
```
Returns console user birthday.

**Sample usage:**
```lua
day, month = System.getBirthday()
```

---

### `System.takeScreenshot`

```lua
void System.takeScreenshot(string filename, [bool jpg_compression])
```
Take a screenshot in BMP/JPG format.

**Sample usage:**
```lua
System.takeScreenshot("/file.bmp", false)
```

---

### `System.checkBuild`

```lua
int System.checkBuild(void)
```
Check current working lpp-3ds build type. [0 = NH1, 1 = 3DS/CIA, 2 = NH2]

**Sample usage:**
```lua
build = System.checkBuild()
```

---

### `System.currentDirectory`

```lua
[string] System.currentDirectory([string path])
```
Get or set current directory.

**Sample usage:**
```lua
dir = System.currentDirectory()
System.currentDirectory("/lpp-3ds/")
```

---

### `System.deleteFile`

```lua
void System.deleteFile(string path, [u32 extdata_archive])
```
Delete a file.

**Sample usage:**
```lua
System.deleteFile("/file.txt")
```

---

### `System.deleteDirectory`

```lua
void System.deleteDirectory(string path, [u32 extdata_archive])
```
Delete a directory.

**Sample usage:**
```lua
System.deleteDirectory("/dir")
```

---

### `System.renameDirectory`

```lua
void System.renameDirectory(string path, string path2)
```
Move or rename a directory.

**Sample usage:**
```lua
System.renameDirectory("/path", "/path2")
```

---

### `System.renameFile`

```lua
void System.renameFile(string path, string path2)
```
Move or rename a file.

**Sample usage:**
```lua
System.renameFile("/file.txt", "/file.sh")
```

---

### `System.createDirectory`

```lua
void System.createDirectory(string path, [u32 extdata_archive])
```
Create a directory.

**Sample usage:**
```lua
System.createDirectory("/test_dir")
```

---

### `System.doesFileExist`

```lua
bool System.doesFileExist(string path)
```
Check if a file exists.

**Sample usage:**
```lua
if System.doesFileExist("/file.txt") then
  -- ...
end
```

---

### `System.listDirectory`

```lua
table System.listDirectory(string path)
```
List a directory.

**Sample usage:**
```lua
list_dir = System.listDirectory("/test_dir/")
```

---

### `System.isBatteryCharging`

```lua
bool System.isBatteryCharging(void)
```
Check if battery is charging.

**Sample usage:**
```lua
if System.isBatteryCharging() then
  -- ...
end
```

---

### `System.getBatteryLife`

```lua
int System.getBatteryLife(void)
```
Get battery life.

**Sample usage:**
```lua
life_battery = System.getBatteryLife()
```

---

### `System.getModel`

```lua
int System.getModel(void)
```
Get 3DS Model. [Return values: [See here](https://web.archive.org/web/20230208115154/http://3dbrew.org/wiki/Cfg:GetSystemModel)]

**Sample usage:**
```lua
model = System.getModel()
```

---

### `System.getLanguage`

```lua
int System.getLanguage(void)
```
Get 3DS system language.

**Sample usage:**
```lua
language = System.getLanguage()
```

---

### `System.launch3DSX`

```lua
void System.launch3DSX(string filename)
```
Launch a 3DSX homebrew.

**Sample usage:**
```lua
System.launch3DSX("/boot.3dsx")
```

---

### `System.launchPayload`

```lua
void System.launchPayload(string filename, u32 offset)
```
Launch an ARM9 payload.

**Sample usage:**
```lua
System.launchPayload("/boot.bin", 0x200)
```

---

### `System.launchCIA`

```lua
void System.launchCIA(u32 unique_id, u32 mediatype)
```
Launch an imported CIA.

**Sample usage:**
```lua
System.launchCIA(0x00133700, SDMC)
```

---

### `System.extractSMDH`

```lua
table System.extractSMDH(string filename)
```
Extract title, desc, author and icon from a SMDH file.

**Sample usage:**
```lua
smdh = System.extractSMDH("/file.smdh")
-- smdh.title, smdh.desc, smdh.author, smdh.icon
```

---

### `System.listExtdataDir`

```lua
table System.listExtdataDir(string path, u64 archive)
```
List a folder in extdata.

**Sample usage:**
```lua
banner = System.listExtdataDir("/ExBanner", 0x227)
```

---

### `System.scanExtdata`

```lua
table System.scanExtdata(void)
```
List all extdata folders and files.

**Sample usage:**
```lua
extdata_dir = System.scanExtdata()
```

---

### `System.listCIA`

```lua
table System.listCIA(void)
```
List all imported CIA files.

**Sample usage:**
```lua
cia_table = System.listCIA()
-- access_id, unique_id, mediatype, platform, product_id, version, size, category
```

---

### `System.installCIA`

```lua
void System.installCIA(string filename, u32 mediatype)
```
Install a CIA file.

**Sample usage:**
```lua
System.installCIA("/file.cia", SDMC)
```

---

### `System.uninstallCIA`

```lua
void System.uninstallCIA(u32 delete_id, u32 mediatype)
```
Uninstall a CIA file.

**Sample usage:**
```lua
System.uninstallCIA(1, SDMC)
```

---

### `System.extractFromZIP`

```lua
void System.extractFromZIP(string zip_file, string file, string path_to_extract, [string password])
```
Extract a file from a ZIP file.

**Sample usage:**
```lua
System.extractFromZIP("/file.zip", "image.jpg", "/file")
```

---

### `System.extractZIP`

```lua
void System.extractZIP(string file, string path_to_extract, [string password])
```
Extract a ZIP file.

**Sample usage:**
```lua
System.extractZIP("/file.zip", "/file")
```

---

### `System.extractCIA`

```lua
void System.extractCIA(string file)
```
Extract ProductCode and UniqueID from a CIA file.

**Sample usage:**
```lua
cia_info = System.extractCIA("/file.cia")
-- unique_id, title, install_size, name, author, desc, icon, version
```

---

### `System.checkStatus`

```lua
u8 System.checkStatus(void)
```
Check homebrew status (Like APP_EXITING).

**Sample usage:**
```lua
status = System.checkStatus()
```

---

### `System.showHomeMenu`

```lua
void System.showHomeMenu(void)
```
Sets up necessary syscall for Home/Power buttons support.

**Sample usage:**
```lua
System.showHomeMenu()
```

---

### `System.reboot`

```lua
void System.reboot(void)
```
Reboot Nintendo 3DS.

**Sample usage:**
```lua
System.reboot()
```

---

### `System.launchGamecard`

```lua
void System.launchGamecard(void)
```
Launch inserted game cartridge.

**Sample usage:**
```lua
System.launchGamecard()
```

---

### `System.getFreeSpace`

```lua
u64 System.getFreeSpace(void)
```
Get SD card free space.

**Sample usage:**
```lua
free_space = System.getFreeSpace()
```

---

### `System.getTime`

```lua
int, int, int System.getTime(void)
```
Get console time.

**Sample usage:**
```lua
h, m, s = System.getTime()
```

---

### `System.getDate`

```lua
int, int, int, int System.getDate(void)
```
Get console date. (day_value: 5 = Friday, 6 = Saturday...)

**Sample usage:**
```lua
day_value, day, month, year = System.getDate()
```

---

### `System.getGWRomID`

```lua
string System.getGWRomID(void)
```
Get Product ID for current loaded rom on a Gateway/Mt Card.

**Sample usage:**
```lua
product_id = System.getGWRomID()
```

---

### `System.addNews`

```lua
void System.addNews(string title, string text, image_id/string image, bool is_file)
```
Add a news to official Nintendo News applet.

**Sample usage:**
```lua
System.addNews("Congrats!", "You installed lpp-3ds successfully!", "/file.jpg", true)
```

---

### `System.listNews`

```lua
table System.listNews()
```
List all news from official Nintendo News applet.

**Sample usage:**
```lua
n = System.listNews()
-- n.id, n.hasImage, n.unread, n.isSpotPass, n.title
```

---

### `System.getNews`

```lua
string System.getNews(u32 news_id)
```
Get text from a News.

**Sample usage:**
```lua
text = System.getNews(1)
```

---

### `System.eraseNews`

```lua
void System.eraseNews(u32 news_id)
```
Erase a News.

**Sample usage:**
```lua
System.eraseNews(1)
```

---

### `System.checkSDMC`

```lua
bool System.checkSDMC()
```
Check if SD is inserted.

**Sample usage:**
```lua
if System.checkSDMC() then
  -- ...
end
```

---

### `System.setCpuSpeed`

```lua
void System.setCpuSpeed(int value)
```
Sets CPU frequency.

**Sample usage:**
```lua
System.setCpuSpeed(NEW_3DS_CLOCK)
```

---

### `System.getCpuSpeed`

```lua
int System.getCpuSpeed()
```
Gets CPU frequency.

**Sample usage:**
```lua
freq = System.getCpuSpeed()
```

---

### `System.fork`

```lua
int System.fork(int mem_block)
```
Duplicate a generic memory block.

**Sample usage:**
```lua
model2 =