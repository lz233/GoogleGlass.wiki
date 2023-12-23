Tested on Fedora 38, Windows and macOS might not work due to Google Glass is an old product.

1. Download firmware on [this page](https://developers.google.com/glass/tools-downloads/system) and decompress it.

2. [Enter Bootloader Mode](./Enter-Recovery-Bootloader).

3. 
```shell
fastboot oem unlock  # if your device has not unlocked yet
fastboot flash:raw boot [boot.img]
fastboot flash system [system.img]
fastboot flash recovery [recovery.img]
fastboot erase cache
fastboot erase userdata  # optional, erase the cache and userdata partition
```

Notice that for switch version between XE23 and XE24, you are **no need** to erase the cache and userdata partition unless you want.

AOSP 5.1.1 for Google Glass can be found on [this page](https://forum.xda-developers.com/t/rom-aosp-5-1-1-aosp-for-google-glass.3356234).