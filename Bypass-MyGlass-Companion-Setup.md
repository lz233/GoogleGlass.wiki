1. Connect your phone via adb, then execute following commands.
   ```shell
   am broadcast -a com.google.glass.companion.ACTION_DEBUG -e account "your google account"
   am broadcast -a com.google.glass.companion.GLASS_SETUP_COMPLETE -e status 1
   ```