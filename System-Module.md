# System Module

| Function | Description | Sample Usage |
|---|---|---|
| **void System.exit(void)** | Exit homebrew and returns to Homebrew Menu. | `System.exit()` |
| **u8,u8,u8 System.getFirmware(void)** | Returns firmware version. | `major,minor,revision = System.getFirmware()` |
| **u8,u8,u8 System.getKernel(void)** | Returns kernel version. | `major,minor,revision = System.getKernel()` |
| **int System.getRegion(void)** | Get console region (1 = USA, 2 = EUR, Other = JPN). | `reg = System.getRegion()` |
| **string System.getUsername(void)** | Returns console user username. | `user = System.getUsername()` |
| **u8, u8 System.getBirthday(void)** | Returns console user birthday. | `day, month = System.getBirthday()` |
| **void System.takeScreenshot(string filename,[bool jpg_compression])** | Take a screenshot in BMP/JPG format. | `System.takeScreenshot("/file.bmp",false)` |
| **int System.checkBuild(void)** | Check current working lpp-3ds build type. [0 = NH1, 1 = 3DS/CIA, 2 = NH2] | `build = System.checkBuild()` |
| **[string] System.currentDirectory([string path])** | Get or set current directory. | `dir = System.currentDirectory()`<br>`System.currentDirectory("/lpp-3ds/")` |
| **void System.deleteFile(string path, [u32 extdata_archive])** | Delete a file. | `System.deleteFile("/file.txt")` |
| **void System.deleteDirectory(string path, [u32 extdata_archive])** | Delete a directory. | `System.deleteDirectory("/dir")` |
| **void System.renameDirectory(string path,string path2)** | Move or rename a directory. | `System.renameDirectory("/path","/path2")` |
| **void System.renameFile(string path,string path2)** | Move or rename a file. | `System.renameFile("/file.txt","/file.sh")` |
| **void System.createDirectory(string path, [u32 extdata_archive])** | Create a directory. | `System.createDirectory("/test_dir")` |
| **bool System.doesFileExist(string path)** | Check if a file exists. | `if System.doesFileExist("/file.txt") then ... end` |
| **table System.listDirectory(string path)** | List a directory. | `list_dir = System.listDirectory("/test_dir/")` |
| **bool System.isBatteryCharging(void)** | Check if battery is in charging. | `if (System.isBatteryCharging()) then ... end` |
| **int System.getBatteryLife(void)** | Get battery life. | `life_battery = System.getBatteryLife()` |
| **int System.getModel(void)** | Get 3DS Model. [Return values: [See here](https://web.archive.org/web/20230208115154/http://3dbrew.org/wiki/Cfg:GetSystemModel)] | `model = System.getModel()` |
| **int System.getLanguage(void)** | Get 3DS system language. | `language = System.getLanguage()` |
| **void System.launch3DSX(string filename)** | Launch a 3DSX homebrew. | `System.launch3DSX("/boot.3dsx")` |
| **void System.launchPayload(string filename, u32 offset)** | Launch an ARM9 payload. | `System.launchPayload("/boot.bin", 0x200)` |
| **void System.launchCIA(u32 unique_id,u32 mediatype)** | Launch an imported CIA. | `System.launchCIA(0x00133700, SDMC)` |
| **table System.extractSMDH(string filename)** | Extract title, desc, author and icon from a SMDH file. | `smdh = System.extractSMDH("/file.smdh")`<br>`[smdh.title, smdh.desc, smdh.author, smdh.icon]` |
| **table System.listExtdataDir(string path,u64 archive)** | List a folder in extdata. | `banner = System.listExtdataDir("/ExBanner",0x227)` |
| **table System.scanExtdata(void)** | List all extdata folders and files. | `extdata_dir = System.scanExtdata()` |
| **table System.listCIA(void)** | List all imported CIA files. | `cia_table = System.listCIA()`<br>`[access_id, unique_id, mediatype, platform, product_id, version, size, category]` |
| **void System.installCIA(string filename, u32 mediatype)** | Install a CIA file. | `System.installCIA("/file.cia", SDMC)` |
| **void System.uninstallCIA(u32 delete_id,u32 mediatype)** | Uninstall a CIA file. | `System.uninstallCIA(1, SDMC)` |
| **void System.extractFromZIP(string zip_file,string file,string path_to_extract,[string password])** | Extract a file from a ZIP file. | `System.extractFromZIP("/file.zip","image.jpg","/file")` |
| **void System.extractZIP(string file,string path_to_extract,[string password])** | Extract a ZIP file. | `System.extractZIP("/file.zip","/file")` |
| **void System.extractCIA(string file)** | Extract ProductCode and UniqueID from a CIA file. | `cia_info = System.extractCIA("/file.cia")`<br>`[unique_id , title, install_size, name, author, desc, icon, version]` |
| **u8 System.checkStatus(void)** | Check homebrew status (Like APP_EXITING). | `status = System.checkStatus()` |
| **void System.showHomeMenu(void)** | Sets up necessary syscall for Home/Power buttons support. | `System.showHomeMenu()` |
| **void System.reboot(void)** | Reboot Nintendo 3DS. | `System.reboot()` |
| **void System.launchGamecard(void)** | Launch inserted game cartridge. | `System.launchGamecard()` |
| **u64 System.getFreeSpace(void)** | Get SD card free space. | `free_space = System.getFreeSpace(void)` |
| **int,int,int System.getTime(void)** | Get console time. | `h,m,s = System.getTime()` |
| **int,int,int,int System.getDate(void)** | Get console date. [day_value: 5 = Friday, 6 = Saturday...] | `day_value,day,month,year = System.getDate()` |
| **string System.getGWRomID(void)** | Get Product ID for current loaded rom on a Gateway/Mt Card. | `product_id = System.getGWRomID()` |
| **void System.addNews(string title, string text,image_id/string image,bool is_file)** | Add a news to official Nintendo News applet. | `System.addNews("Congrats!", "You installed lpp-3ds successfully!", "/file.jpg", true)` |
| **table System.listNews()** | List all news from official Nintendo News applet. | `n = System.listNews()`<br>`[n.id , n.hasImage , n.unread , n.isSpotPass , n.title]` |
| **string System.getNews(u32 news_id)** | Get text from a News. | `text = System.getNews(1)` |
| **void System.eraseNews(u32 news_id)** | Erase a News. | `System.eraseNews(1)` |
| **bool System.checkSDMC()** | Check if SD is inserted. | `if System.checkSDMC() then ... end` |
| **void System.setCpuSpeed(int value)** | Sets CPU frequency. | `System.setCpuSpeed(NEW_3DS_CLOCK)` |
| **int System.getCpuSpeed()** | Gets CPU frequency. | `freq = System.getCpuSpeed()` |
| **int System.fork(int mem_block)** | Duplicate a generic memory block. | `model2 = System.fork(model)` |