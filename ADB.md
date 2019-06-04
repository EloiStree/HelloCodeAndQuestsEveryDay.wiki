## Required
- Enable Developer mode first.
  - Go to Settings > About Phone > Build number.
  - Tap on build number until you get the message “You’re now a developer!”
- Enable USB Debugging Options.
  - Go to Settings > Additional Settings > Developer option.
Enable the USB Debugging option.

## Commands

Tutorial for ADB: 
- https://developer.android.com/studio/command-line/adb.html#Enabling
- https://android.tutorials.how/adb-commands/
Tutorial ADB Shell: 
- http://adbshell.com/
Tutorial for SCRCPY: 

CMD | Details
:- | -:
adb devices |  List of connected devices
adb shell pm list packages |  List of application install
adb shell pm path com.example.someapp |  Get Path of the application on the device
adb pull /data/app/com.example.someapp.apk path/to/desired/destination | Extract apk to the path location
adb install pathofthe.apk | Install the application at the following path
adb shell am start -a android.settings.BLUETOOTH_SETTINGS | Launch Bluetooth setting
adb tcpip 5555 | Set the port of the tcp ip
adb connect 192.168.1.113:5555 | Set the device as contactable at this ip
adb kill-server |  reset your adb host
scrcpy -c 1360:680:10:240 | Steam the screen with a crop on the 
scrcpy -f | Just stream the screen
adb install btsettingslauncher.apk | Install the Bluetooth app to set setting from the device.
adb uninstall btsettingslauncher.apk | Uninstall the Bluetooth app to set setting from the device.
adb push local remote | Send file to the Android  (ex: /sdcard/foo.txt)
adb pull remote local | Received file fro the android (ex: /sdcard/foo.txt)
adb shell ls | List of files 
adb reboot | Reset devices

## SCRCPY
- The Android part requires at least API 21 (Android 5.0).
original Git :https://github.com/Genymobile/scrcpy

--max-size  or -m = maximum size allow for performance    
--bit-rate 2M or -b 2M = set the bitrate  ([Bitrate ?](https://youtu.be/QOn-9anLFxA))    
--crop 1224:1440:0:0 or -c 1224:1440:0:0 = crop to at 0,0 for 1224 width and 1440 height    
--no-display = no mirroring   
-- record path.mp4  = record while mirroring or not (ctrl+c in terminal to stop)   
--fullscreen or -f = use fullscreen option   
--always-on-top or T = ???    
--show-touches or  -t  = show touches on the devices ???   

## To Try
- adb shell screencap /sdcard/screen.png
  - adb pull /sdcard/screen.png

------------------------------------------------------
## Multi device
Good link: https://gist.github.com/teocci/67b0771fc0faa4282c45db8e2fd4c107
adb -s emulator-5555 install helloWorld.apk
-s [serial number] | specific device
-d  | To all USB
-e  | To all remote
-L Specific