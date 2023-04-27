1. In setup activity, alter finger count on touchpad in 500ms, from one finger to two fingers, then Glass will open adb service.

   https://user-images.githubusercontent.com/32504382/234868330-cf1c8e43-0b59-4dc0-86e6-f5894569e460.mp4

2. Execute following commands.

   ```shell
   adb shell
   settings put global device_provisioned 1
   pm disable com.google.glass.setup/.SetupActivity
   pm disable-user com.google.glass.setup
   ```