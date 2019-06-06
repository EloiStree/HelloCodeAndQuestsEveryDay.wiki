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


[![Default Alt](https://img.youtube.com/vi/GT3T2bEklkY/maxresdefault.jpg)](https://youtu.be/GT3T2bEklkY)  
https://youtu.be/GT3T2bEklkY
adb shell setprop debug.oculus.textureWidth 512 
adb shell setprop debug.oculus.textureHeight 512 
512 768 1280 1536 2048 2560 3072

 Default video capture bitrate (5Mbps)
ECHO 9.  Triple video capture bitrate (15Mbps)
adb shell setprop debug.oculus.videoBitrate 5000000
5000000  - 15000000  -  25000000

Chromatic Aberration on off
adb shell setprop debug.oculus.forceChroma 1
adb shell setprop debug.oculus.forceChroma 0

Chromatic Aberration level
adb shell setprop debug.oculus.foveation.level 1
adb shell setprop debug.oculus.foveation.level 2
adb shell setprop debug.oculus.foveation.level 3
adb shell setprop debug.oculus.foveation.level 0

adb shell input keyevent KEYCODE_HOME

kill all processus  
adb shell am kill-all
adb stop com.my.app.package
adb shell am force-stop com.my.app.package


Reboot to default
adb shell reboot -p

Default setting
adb shell setprop debug.oculus.videoResolution 1536
adb shell setprop debug.oculus.videoResolution 1024

adb shell screencap -p /sdcard/screen_%date:~-4,4%%date:~-7,2%%date:~-10,2%%time:~-10,10%.png

------------------------------------------------------ 
## Multi device
Good link: https://gist.github.com/teocci/67b0771fc0faa4282c45db8e2fd4c107
adb -s emulator-5555 install helloWorld.apk
-s [serial number] | specific device
-d  | To all USB
-e  | To all remote
-L Specific


For go scrcpy -c 1200:1000:10:240

PS: adb connect iphost:port can only connect in one to one.


------------
Launch application: 
- Stack post on it: https://stackoverflow.com/questions/6613889/how-to-start-an-android-application-from-the-command-line
adb shell monkey -p com.package.name -c android.intent.category.LAUNCHER 1

- Shutdown adb shell reboot -p

- Sleep mode ? https://stackoverflow.com/questions/16014387/send-android-device-to-sleep-mode
  - adb shell input keyevent 26


- [adb shell am start -a android.intent.action.VIEW -d file:///storage/sdcard0/test.wav -t audio/wav](https://stackoverflow.com/questions/30437599/how-to-play-one-audio-file-in-android-using-adb-command)
  - adb shell stagefright -a -o file.mp3
  - adb shell tinyplay file.wav